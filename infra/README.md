# infra: Docker Compose (로컬 개발 · 배포)

| 파일 | 용도 |
| --- | --- |
| `docker-compose.yml` | 로컬 개발용. PostgreSQL·Redis·Kafka만 띄우고, 메인 서버·수집기·AI 서버·화면은 각자 PC에서 실행 |
| `docker-compose.prod.yml` | 배포용(EC2). 전체 서비스를 컨테이너로 띄움 ([배포](#배포-ec2) 참고) |
| `nginx/` | 배포용 화면 빌드와 프록시 설정 |
| `.env.example` | 두 compose와 각 서버가 읽는 `infra/.env`의 예시 |

로컬에서는 Compose 파일 하나로 팀원 모두 같은 버전의 DB와 Kafka를 띄웁니다.
각자 PC에 PostgreSQL·Redis·Kafka를 따로 설치하지 않습니다.

| 서비스 | 이미지 | 내 PC에서 접속 | 컨테이너끼리 접속 |
| --- | --- | --- | --- |
| PostgreSQL | `postgres:15.19` | `localhost:5432` | `postgres:5432` |
| Redis | `redis:7.2.17` | `localhost:6379` | `redis:6379` |
| Kafka (KRaft, 브로커 1대) | `apache/kafka:3.7.2` | `localhost:9092` | `kafka:29092` |
| Kafka UI (선택) | `provectuslabs/kafka-ui:v0.7.2` | http://localhost:8085 | - |

- 포트는 모두 `127.0.0.1`에만 열려 있어서 같은 네트워크의 다른 PC에서는 접속할 수 없습니다.
- Kafka 토픽은 `market.tick` 하나(파티션 3개, 메시지 24시간 보관)이고, 처음 실행할 때 `kafka-init`이 자동으로 만듭니다.
- Kafka는 실시간 시세 전달에만 씁니다. 로그인·주문·출금에는 쓰지 않습니다.

## 처음 한 번만

저장소 최상위 폴더(`stockshield/`)에서 실행합니다.

```bash
cp infra/.env.example infra/.env
```

`infra/.env`를 열어 `change-me-...` 비밀번호를 바꿉니다. 팀이 같은 값을 쓰려면 팀장에게 개인 메시지로 받으세요.
`infra/.env`는 `.gitignore`에 등록되어 있어 Git에 올라가지 않습니다.

- `DB_APP_PASSWORD`는 메인 서버가 앱 DB 계정(`stockshield_app`)으로 접속할 때 씁니다. 계정은 백엔드가 처음 실행될 때 Flyway가 만듭니다. 비워 두면 메인 서버가 시작되지 않습니다.
- 메일·JWT·내부 토큰 값은 담당자에게 개인 메시지로 받아 채웁니다. 비워 두어도 인프라와 테스트는 동작합니다.

## 실행 · 확인 · 종료

```bash
docker compose -f infra/docker-compose.yml up -d
```

```bash
docker compose -f infra/docker-compose.yml ps
```

`postgres`, `redis`, `kafka`가 모두 `healthy`면 준비 완료입니다. `kafka-init`은 토픽을 만들고 `Exited (0)`으로 끝나는 것이 정상입니다.

```bash
docker compose -f infra/docker-compose.yml stop
```

| 하고 싶은 것 | 명령어 |
| --- | --- |
| 멈추기 (데이터 유지) | `docker compose -f infra/docker-compose.yml stop` |
| 컨테이너 삭제 (DB·Redis 데이터는 유지, Kafka 메시지는 삭제) | `docker compose -f infra/docker-compose.yml down` |
| 데이터까지 모두 초기화 | `docker compose -f infra/docker-compose.yml down -v` |
| Kafka UI 같이 띄우기 | `docker compose -f infra/docker-compose.yml --profile tools up -d` |
| 로그 보기 | `docker compose -f infra/docker-compose.yml logs -f kafka` |

## DBeaver 접속 정보

새 연결 → PostgreSQL

| 항목 | 값 |
| --- | --- |
| Host | `localhost` |
| Port | `5432` |
| Database | `infra/.env`의 `POSTGRES_DB` (기본 `stockshield`) |
| Username | `infra/.env`의 `POSTGRES_USER` (기본 `stockshield`) |
| Password | `infra/.env`의 `POSTGRES_PASSWORD` |

처음 연결할 때 DBeaver가 PostgreSQL 드라이버를 내려받겠냐고 물으면 **Download**를 누릅니다.
테이블은 여기서 만들지 않습니다. 백엔드가 처음 실행될 때 Flyway(`backend/src/main/resources/db/migration`)가 만듭니다.

## 앱에서 쓰는 접속 설정

메인 서버는 `backend/src/main/resources/application.yml`이 `infra/.env`를 직접 읽습니다. 따로 설정을 적지 않습니다.

| 대상 | 내 PC에서 실행할 때 | 같은 Compose 안의 컨테이너일 때 |
| --- | --- | --- |
| PostgreSQL | `localhost:5432` | `postgres:5432` |
| Redis | `localhost:6379` | `redis:6379` |
| Kafka | `localhost:9092` | `kafka:29092` |

## Kafka 동작 확인

> **Git Bash를 쓴다면** 아래 `docker exec` 명령 앞에 `MSYS_NO_PATHCONV=1 `을 붙이세요.
> Git Bash가 `/opt/kafka/...` 경로를 `C:/Program Files/Git/opt/...`로 바꿔서 `no such file or directory` 오류가 납니다.
> PowerShell에서는 그대로 실행하면 됩니다.

토픽 목록:

```bash
docker exec stockshield-kafka /opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:29092 --list
```

`market.tick`에 들어오는 메시지 실시간 보기 (Ctrl+C로 종료):

```bash
docker exec -it stockshield-kafka /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server localhost:29092 --topic market.tick --property print.key=true
```

시험 메시지 보내기 (`종목코드:내용` 형식으로 입력, Ctrl+C로 종료):

```bash
docker exec -it stockshield-kafka /opt/kafka/bin/kafka-console-producer.sh --bootstrap-server localhost:29092 --topic market.tick --property parse.key=true --property key.separator=:
```

## 문제가 생겼을 때

| 증상 | 원인과 해결 |
| --- | --- |
| `POSTGRES_PASSWORD 를 설정하세요` 오류 | `infra/.env`가 없습니다. "처음 한 번만"을 먼저 하세요 |
| `port is already allocated` | 그 포트를 다른 프로그램이 쓰고 있습니다. `infra/.env`에서 `POSTGRES_PORT` 등을 바꾸세요 (예: 5433) |
| Docker Desktop에 `Engine stopped` | Docker Desktop을 실행하고 왼쪽 아래 `Engine running`을 확인하세요 |
| 비밀번호를 바꿨는데 DB 접속이 안 됨 | PostgreSQL 비밀번호는 처음 만들 때만 적용됩니다. `down -v`로 초기화한 뒤 다시 실행하세요 (데이터가 지워집니다) |
| `docker exec` 실행 시 `C:/Program Files/Git/opt/...: no such file or directory` | Git Bash의 경로 자동 변환 때문입니다. 명령 앞에 `MSYS_NO_PATHCONV=1 `을 붙이거나 PowerShell에서 실행하세요 |
| Kafka가 `unhealthy` | `logs -f kafka`로 오류를 확인하세요. 메모리가 부족하면 Docker Desktop 설정에서 메모리를 늘리세요 |


## 배포 (EC2)

> **운영 종료(2026-12-08):** 발표(2026-12-03)가 끝나 EC2 인스턴스(디스크 포함)를 종료하고, 탄력적 IP `13.55.65.203`을 해제하고, EventBridge 자동 켜기·끄기 일정 2개를 삭제했습니다. 지금은 사이트가 열리지 않고 AWS 요금도 나가지 않습니다. 아래는 운영할 때의 구성과 절차를 기록으로 남긴 것입니다. 다시 띄우려면 새 인스턴스를 만들어 같은 절차로 배포하면 되고, 주소(탄력적 IP)는 새로 받습니다.

배포는 `infra/docker-compose.prod.yml` 하나로 전체 서비스를 띄웁니다.

| 항목 | 값 |
|---|---|
| 서버 | AWS EC2 m7i-flex.large (시드니 ap-southeast-2), Ubuntu 24.04, Docker + compose |
| 주소 | `http://13.55.65.203` (탄력적 IP, 서버를 중지했다 켜도 같았음. 2026-12-08 해제) |
| 바깥에 여는 포트 | nginx 80 하나. SSH 22는 보안 그룹에 등록한 IP에서만 |
| docker 네트워크 | `172.28.0.0/16` 고정, nginx는 `172.28.0.10` 고정 (메인 서버가 믿는 프록시 주소) |

### 서비스

| 서비스 | 내용 | 컨테이너끼리 주소 |
|---|---|---|
| `postgres` | PostgreSQL 15.19 (`postgres-data` 볼륨) | `postgres:5432` |
| `redis` | Redis 7.2.17 (`redis-data` 볼륨) | `redis:6379` |
| `kafka`, `kafka-init` | Kafka 3.7.2. `kafka-init`은 `market.tick` 토픽을 만들고 끝남 | `kafka:29092` |
| `ai-server` | AI 서버 (`ai-server/`) | `ai-server:8000` |
| `backend` | 메인 서버 (`backend/`). 원장·FDS·시세 조회·WebSocket·뉴스 수집 | `backend:8080` |
| `collector` | 시세 수집기 (`collector/`, 기록 파일은 `collector-data` 볼륨) | - |
| `nginx` | 화면(`frontend/`) 빌드 결과 + `/api`·`/ws` 프록시 | 바깥 80 |

nginx가 화면 빌드 파일을 내보내고 `/api`·`/ws`를 메인 서버로 넘깁니다. `/ws`에는 WebSocket 업그레이드 헤더(Upgrade, Connection)를, 모든 요청에는 nginx가 직접 본 사용자 주소를 `X-Forwarded-For`로 넘깁니다(화면이 보낸 값은 버림).
Kafka UI는 배포에 넣지 않습니다.

### 서버의 .env

서버의 `~/stockshield/infra/.env`에 둡니다(권한 600, Git에 올리지 않음). 이름은 `infra/.env.example`과 같고, 배포에서 다른 점은 아래와 같습니다.

- `POSTGRES_PASSWORD`·`DB_APP_PASSWORD`·`REDIS_PASSWORD`·`JWT_SECRET`·`INTERNAL_TOKEN`: 예시값이 아닌 새 무작위 값
- `CORS_ALLOWED_ORIGINS=http://<서버 주소>` (브라우저 주소창과 글자 그대로 같게)
- `ADMIN_LGN_ID`·`ADMIN_EML_ADDR`·`ADMIN_PWD_HASH`: prod 프로필에서 비어 있으면 서버가 뜨지 않음. 해시는 작은따옴표로 감쌈(backend/README)
- `MAIL_*`, `KIS_APP_KEY`·`KIS_APP_SECRET`, `GEMINI_API_KEY`, `FINLIGHT_API_KEY`: 각 담당자에게 받거나 발급
- `COLLECTOR_MODE`: 기본 `KIS`. 같은 KIS 키로 노트북 수집기와 동시에 띄우지 않음
- `SPRING_PROFILES_ACTIVE`: 기본 `prod`. 관리자 값 없이 시험할 때만 `default`로 두고, 시험 뒤 `down -v`로 DB를 비움(V4는 한 번만 실행되기 때문)
- DB·Redis·Kafka·AI 서버 주소는 compose가 서비스 이름(postgres, redis, kafka:29092, ai-server:8000)으로 넣으므로 .env에 쓰지 않음

### 새 코드 올리기

내 PC(저장소 최상위 폴더)에서 배포할 커밋을 묶어 서버로 보냅니다. 압축 파일에는 `infra/.env`가 없으므로 풀어도 서버의 `.env`는 그대로 남습니다.

```bash
git fetch origin
git -c core.autocrlf=false archive --format=tar.gz -o deploy.tgz origin/develop
scp -i <내 SSH 키> deploy.tgz ubuntu@<서버 주소>:~/
```

서버에서 풀고 바뀐 서비스만 다시 빌드합니다.

```bash
cd ~/stockshield
cp infra/.env ~/env.backup              # 만일을 위한 백업
tar xzf ~/deploy.tgz
docker compose -f infra/docker-compose.prod.yml --env-file infra/.env up -d --build backend   # 화면만 바뀌었으면 nginx
```

| 바뀐 폴더 | 다시 빌드할 서비스 |
|---|---|
| `backend/` | `backend` |
| `frontend/`, `infra/nginx/` | `nginx` |
| `collector/` | `collector` |
| `ai-server/` | `ai-server` |

화면 CI는 빌드만 확인하므로, 화면을 배포한 뒤에는 브라우저로 사이트를 열어 오류가 없는지 꼭 봅니다.

### 실행 · 확인 · 종료 (서버에서)

```bash
cd ~/stockshield
docker compose -f infra/docker-compose.prod.yml --env-file infra/.env up -d --build
docker compose -f infra/docker-compose.prod.yml ps
docker compose -f infra/docker-compose.prod.yml logs -f backend
docker compose -f infra/docker-compose.prod.yml down        # 데이터(볼륨)는 남김
```

수집기 녹화 파일은 `collector-data` 볼륨에 남습니다. 꺼내려면 `docker compose -f infra/docker-compose.prod.yml cp collector:/app/data ./data`를 씁니다.

### 자동 켜기 · 끄기와 정기 작업

운영할 때 서버는 AWS EventBridge Scheduler(시드니)가 평일에만 켜고 껐습니다. 이 시간 밖에는 사이트가 열리지 않아, 필요하면 EC2 콘솔에서 직접 켰습니다(**인스턴스 상태 → 인스턴스 시작**). 두 일정은 2026-12-08에 삭제했습니다.

| 시각 (한국, 평일) | 하는 일 | 어디서 |
|---|---|---|
| 08:40 | 서버 켜기 (`stockshield-start`) | EventBridge Scheduler |
| 08:50 | 전날 대사 결과 확인 (서버가 꺼져 있었으면 건너뜀) | GitHub Actions `reconcile.yml` |
| 09:00~15:30 | 실시간 시세 수집, 주문은 15:20까지 | collector, backend |
| 16:00 | 원장 대사 | backend |
| 16:10 | 공식 일봉 저장 (빠진 날은 다음 실행 때 채움) | backend |
| 16:20 | 당일 대사 결과 확인 (실패하면 날짜별 이슈 생성) | GitHub Actions `reconcile.yml` |
| 16:30 | 서버 끄기 (`stockshield-stop`) | EventBridge Scheduler |

- GitHub Actions 예약 실행은 몇 시간 늦게 돌 수 있습니다. 그때 서버가 꺼져 있으면 '서버 꺼짐, 확인 못 함'으로 끝나고 다음 실행이 다시 확인합니다.
- 수능처럼 개장 시각이 바뀌는 날은 코드가 따로 처리하지 않습니다.
- 운영 종료 뒤 `reconcile.yml`을 꺼 두었습니다. 해제한 탄력적 IP는 다른 사용자에게 다시 배정될 수 있어 그 주소로 내부 토큰을 보내지 않기 위해서입니다. 다시 운영할 때는 새 주소로 `DEPLOY_BASE_URL` 변수를 등록한 뒤 워크플로를 다시 켭니다.

### 비용

크레딧(무료 플랜)에서 서버가 켜져 있는 시간당 약 $0.12가 빠졌고, 꺼져 있어도 디스크·고정 IP 요금이 조금 나갔습니다. 쓰지 않는 기간에는 일정을 끄거나 인스턴스를 **중지**했습니다(설정·데이터·고정 IP 유지). 발표가 끝난 뒤 2026-12-08에 인스턴스를 종료하고 탄력적 IP를 해제해, 지금은 요금이 나가지 않습니다.
