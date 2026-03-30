# Docker Compose Healthcheck 실습 <br>
### Spring Boot + MySQL 환경에서 컨테이너 의존성과 헬스체크 동작 검증 프로젝트

<br>

Spring Boot 애플리케이션과 MySQL을 Docker Compose로 구성하고, **DB Healthcheck**, **Spring Boot의 MySQL 접속 대기 설정**, **Dockerfile 수정 방법**을 실습합니다.<br>

특히 `depends_on`의 `condition: service_healthy` 설정이 실제로 **MySQL이 준비되기 전 Spring Boot가 기동되는 문제**를 막는지, 그리고 **MySQL이 갑자기 죽었을 때 app 컨테이너가 생성되는지** 여부를 직접 확인하고,**컨테이너 구성 방식**에 대한 이해를 높이는 데 초점을 둡니다.<br>

<br>

## [ 📌 실습 목적 ]
<br>

* **DB Healthcheck** 설정 구조와 동작 원리 이해
* **Spring Boot → MySQL** 접속 healthy 설정 방법 실습
* **Dockerfile 수정**을 통한 ENV, HEALTHCHECK 적용
* **MySQL 중단 시 app 컨테이너 생성 여부** 실험 및 검증
<br>

---

## [ 🗂️ 프로젝트 구조 ]

<br>

```
02/
├── Dockerfile
├── docker-compose.yml
└── *.jar
```

<br>

---

# 📄 핵심 파일 분석

## Dockerfile

```dockerfile
# Base Image 설정
FROM openjdk:17-slim

# curl 설치 (slim 이미지에는 기본적으로 없음)
RUN apt-get update \
 && apt-get install -y curl \
 && apt-get clean \
 && rm -rf /var/lib/apt/lists/*

# 작업 디렉토리 설정
WORKDIR /app

# 애플리케이션 JAR 파일 복사
COPY *.jar app.jar

# 환경 변수 설정 (포트 변경이 용이하도록)
ENV SERVER_PORT=80

# 헬스 체크 설정 (curl을 사용하여 애플리케이션이 정상 작동하는지 확인)
HEALTHCHECK --interval=10s --timeout=30s --retries=3 CMD curl -f http://localhost:${SERVER_PORT}/index.html || exit 1

# 애플리케이션 실행 (exec 방식 사용)
ENTRYPOINT ["java", "-jar", "app.jar"]
```

`openjdk:17-slim`은 기본적으로 `curl`이 포함되어 있지 않기 때문에, **HEALTHCHECK에서 curl을 사용하기 위해 별도로 설치**합니다.<br>
`ENV SERVER_PORT=80`을 지정해 포트를 환경 변수로 관리함으로써, 이후 포트 변경이 필요한 경우 **Dockerfile 수정 없이 환경 변수만 변경**할 수 있습니다.

<br>

## docker-compose.yml

```yaml
services:
  db:
    image: mysql:8.0
    restart: always
    ports:
      - "3306:3306"
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: fisa
      MYSQL_USER: user01
      MYSQL_PASSWORD: user01
    volumes:
      - db_data:/var/lib/mysql
    networks:
      - spring-mysql-net
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h localhost -u root -p$$MYSQL_ROOT_PASSWORD || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 30s

  app:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "80:8080"
    environment:
      MYSQL_HOST: db
      MYSQL_PORT: 3306
      MYSQL_DATABASE: fisa
      MYSQL_USER: user01
      MYSQL_PASSWORD: user01
    depends_on:
      db:
        condition: service_healthy
    networks:
      - spring-mysql-net

volumes:
  db_data:

networks:
  spring-mysql-net:
```

<br>

---

# 1️⃣ DB Healthcheck 설정

## Healthcheck란?

Docker의 HEALTHCHECK는 컨테이너 내부에서 **주기적으로 명령을 실행하여 서비스가 정상 작동하는지 확인**하는 기능입니다.<br>
상태는 `starting` → `healthy` / `unhealthy` 세 가지로 구분되며, 다른 서비스가 이 상태를 기준으로 **기동 순서를 제어**할 수 있습니다.

## DB Healthcheck 구성

```yaml
healthcheck:
  test: ["CMD-SHELL", "mysqladmin ping -h localhost -u root -p$$MYSQL_ROOT_PASSWORD || exit 1"]
  interval: 10s
  timeout: 5s
  retries: 10
  start_period: 30s
```

| 옵션 | 값 | 설명 |
|---|---|---|
| `test` | `mysqladmin ping` | MySQL 서버 응답 여부 확인 |
| `interval` | 10s | 헬스체크 실행 간격 |
| `timeout` | 5s | 응답 대기 제한 시간 |
| `retries` | 10 | 실패 허용 횟수 (초과 시 unhealthy) |
| `start_period` | 30s | 초기 기동 대기 시간 (이 기간의 실패는 retries에 미포함) |

> 💡 `$$MYSQL_ROOT_PASSWORD`에서 `$$`는 docker-compose에서 **환경 변수를 이스케이프**하는 방식입니다. `$`만 쓰면 compose가 먼저 해석해버려서 실제 쉘 변수로 전달되지 않습니다.

<br>

## 검증 방법

```bash
# 컨테이너 상태 확인
docker compose ps

# 헬스체크 상세 로그 확인
docker inspect --format='{{json .State.Health}}' <container_name> | python3 -m json.tool
```

<img width="599" height="516" alt="image" src="https://github.com/user-attachments/assets/b48b1c0d-46b4-4634-8e2a-44db2dfc03a0" />


<br>

---

# 2️⃣ Spring Boot → MySQL 접속 Healthy 설정

## 문제 상황

MySQL 컨테이너가 실행(`running`)되어 있어도, **실제로 쿼리를 받을 준비가 되기까지 수십 초가 소요**됩니다.<br>
이 시간 동안 Spring Boot가 MySQL에 접속을 시도하면 **Connection refused** 오류가 발생하며 앱이 죽을 수 있습니다.

## 해결책: `depends_on` + `condition: service_healthy`

```yaml
app:
  depends_on:
    db:
      condition: service_healthy
```

이 설정을 통해 **db 서비스가 `healthy` 상태가 될 때까지 app 컨테이너 기동을 대기**시킵니다.<br>
단순한 `depends_on: db`는 컨테이너가 **실행되기만 하면 진행**하므로, MySQL 준비 완료를 보장하지 않습니다.

## 동작 흐름

```
docker compose up
    │
    ├─ db 컨테이너 시작
    │   ├─ MySQL 프로세스 기동 (starting)
    │   ├─ mysqladmin ping 재시도 ...
    │   └─ 응답 성공 → healthy ✅
    │
    └─ app 컨테이너 기동 시작 (healthy 확인 후)
        └─ Spring Boot MySQL 접속 성공 ✅
```

<br>

---

# 3️⃣ Dockerfile 수정 방법

## 포트 변경

`ENV SERVER_PORT=80`으로 설정되어 있으므로, **docker-compose.yml의 환경 변수로 오버라이드** 가능합니다.

```yaml
app:
  environment:
    SERVER_PORT: 8080
```

또는 Dockerfile 자체를 수정하는 경우:

```dockerfile
# 기존
ENV SERVER_PORT=80

# 수정
ENV SERVER_PORT=8080
```

## HEALTHCHECK URL 수정

```dockerfile
# 기존: /index.html 경로 체크
HEALTHCHECK --interval=10s --timeout=30s --retries=3 \
  CMD curl -f http://localhost:${SERVER_PORT}/index.html || exit 1

# 수정: Spring Boot Actuator 사용 시
HEALTHCHECK --interval=10s --timeout=30s --retries=3 \
  CMD curl -f http://localhost:${SERVER_PORT}/actuator/health || exit 1
```

## Dockerfile 수정 후 재빌드

Dockerfile을 수정한 경우 반드시 **이미지를 재빌드**해야 변경 사항이 적용됩니다.

```bash
# 이미지 재빌드 후 컨테이너 재시작
docker compose up --build
```

<br>

---

# 4️⃣ 실험: MySQL 중단 시 app 컨테이너 생성 여부

## 실험 설계

> **MySQL이 중단된 상태에서 `docker compose up`을 실행하면 app 컨테이너는 생성될까?**

`depends_on: condition: service_healthy` 설정이 실제로 효과가 있는지 검증합니다.

## 실험 1 - MySQL 정상 기동 후 app 시작 (정상 케이스)

```bash
docker compose up -d
docker compose ps
```

**예상 결과**

| 서비스 | 상태 |
|---|---|
| db | Up (healthy) |
| app | Up |


**결과**
<img width="601" height="120" alt="image" src="https://github.com/user-attachments/assets/daef1016-ee05-40da-abea-e2cc282efe57" />



## 실험 2 - MySQL healthcheck 없이 구성 (`condition: service_healthy` 제거)

```yaml
# 수정된 docker-compose.yml
app:
  depends_on:
    - db  # condition 없이 단순 의존성만
```

```bash
docker compose up -d
docker compose logs app
```


<img width="599" height="609" alt="image" src="https://github.com/user-attachments/assets/db388b5a-21da-4059-b6dd-6e122fee88cb" />


> MySQL이 아직 준비되지 않은 시점에 app이 기동되어 **Connection refused** 또는 **Communications link failure** 오류가 발생할 수 있습니다.

## 실험 3 - MySQL 강제 중단 후 `docker compose up` 재실행

```bash
# db 컨테이너만 강제 중단
docker compose stop db

# app만 다시 올리기 시도
docker compose up app
```

**< 결과 1 (condition: service_healthy 적용 시) >**

db가 `healthy`가 되지 않으므로 **app 컨테이너는 생성되지 않고 대기** 상태가 됩니다.

```
[+] Running 0/1
 ⠇ app Waiting    <<< MySQL healthy 대기 중
```
<img width="603" height="157" alt="image" src="https://github.com/user-attachments/assets/a5b44367-bd75-480e-9b65-19140138e502" />

**< 결과 2 (condition 없을 시) >**

db가 실행 중이기만 하면 app이 기동 시도 → MySQL 미준비로 **Spring Boot 기동 실패**

<img width="596" height="471" alt="image" src="https://github.com/user-attachments/assets/a556c1bb-da27-4292-b6ee-f6b4632e003f" />


<br>

## 📊 실험 결과 정리

| 실험 조건 | app 컨테이너 생성 여부 | 비고 |
|---|---|---|
| MySQL 정상 기동 (healthy) | ✅ 생성됨 | 정상 케이스 |
| MySQL 기동 중 (starting) | ⏳ 대기 후 생성 | healthy 될 때까지 대기 |
| MySQL 중단 상태 (unhealthy) | ❌ 생성 안 됨 | `condition: service_healthy` 효과 |
| `condition` 설정 없는 경우 | ✅ 생성되나 앱 오류 | DB 준비 전 접속 시도 |

<br>

---

## 📊 Insight

<br>

1. `depends_on`의 `condition: service_healthy`는 **컨테이너 실행 여부가 아닌, 서비스 준비 완료 여부**를 기준으로 기동 순서를 제어합니다.<br>
단순한 `depends_on`은 실무 환경에서 **Race Condition을 막지 못하므로**, 반드시 healthcheck와 함께 사용해야 합니다.

2. MySQL의 `start_period: 30s` 설정은 **초기 기동 시간을 충분히 확보**하기 위한 옵션으로, 이 기간 동안의 헬스체크 실패는 `retries`에 포함되지 않습니다.<br>
실무에서는 서버 사양에 따라 이 값을 조정하는 것이 권장됩니다.

3. Dockerfile의 `HEALTHCHECK`는 **컨테이너 자체의 앱 상태를 모니터링**하는 역할로, docker-compose의 db healthcheck와는 별개로 동작합니다.<br>
두 가지를 함께 설정하면 **DB와 앱 각각의 상태를 독립적으로 관리**할 수 있습니다.

<br>


---

## 🛠️ Troubleshooting

<br>

#### [문제 1] 포트 3306 충돌로 db 컨테이너 실행 실패

```
Error response from daemon: failed to bind host port 0.0.0.0:3306/tcp: address already in use
```

#### [원인 및 해결]
`docker compose down`으로 컨테이너를 내렸어도 호스트의 3306 포트가 즉시 해제되지 않는 경우가 있습니다.<br>
이 경우 `docker compose up -d`를 **한 번 더 실행**하면 정상적으로 올라옵니다.

```bash
docker compose up -d   # 첫 번째 시도 → 포트 충돌 오류
docker compose up -d   # 두 번째 시도 → 정상 실행
```

<br>

#### [문제 2] `Error: Unable to access jarfile app.jar`

```
app-1  | Error: Unable to access jarfile app.jar
```

#### [원인 및 해결]
Dockerfile에서 `COPY *.jar app.jar`를 수행하는데, 빌드 컨텍스트 디렉토리에 jar 파일이 없는 경우 발생합니다.<br>
jar 파일을 복사한 후 반드시 `--build` 옵션을 붙여 **이미지를 재빌드**해야 합니다. 단순 `up -d`만 하면 이전 이미지를 그대로 사용합니다.

```bash
cp /home/ubuntu/step04_empApp-0.0.1-SNAPSHOT.jar ~/02.compose/
docker compose down
docker compose up -d --build   # --build 필수
```

<br>


#### [문제 3] `UnknownHostException: mysqldb` - Spring Boot DB 접속 실패

```
Caused by: java.net.UnknownHostException: mysqldb: Temporary failure in name resolution
Communications link failure
Application run failed
```

#### [원인 및 해결]
`application.properties`에 DB 호스트명이 하드코딩되어 있는 경우, docker-compose.yml의 환경변수(`MYSQL_HOST`)를 아무리 바꿔도 앱이 읽지 않습니다.<br>
Docker 네트워크에서 컨테이너 간 통신은 **서비스명을 DNS 호스트명으로 사용**하므로, `application.properties`의 호스트명과 docker-compose.yml의 **서비스명을 일치**시켜야 합니다.

```yaml
# application.properties에 mysqldb로 하드코딩된 경우
services:
  mysqldb:   # ← 서비스명을 앱의 호스트명에 맞춰야 함
    image: mysql:8.0
```

<br>
