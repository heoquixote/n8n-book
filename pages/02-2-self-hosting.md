# 2-2. 자체 호스팅 방법

`n8n`을 자체 호스팅하는 대표적인 방법은 `npm` 방식과 `Docker` 방식입니다.

둘 다 직접 실행 환경을 통제할 수 있다는 공통점이 있지만, 실제 운영 편의성과 환경 일관성 측면에서는 차이가 있습니다.  
학습 단계에서는 빠르게 실행해보는 것이 중요하고, 운영 단계에서는 재현 가능성과 유지보수 용이성이 더 중요해집니다.

## 1. npm

- `npm`은 로컬 머신에서 n8n을 가장 빠르게 시작하는 방법입니다.
- `Node.js`가 설치되어 있어야 합니다.
- n8n은 `Node.js 18` 이상이 필요합니다.

> `npm`은 Node.js 환경에서 사용하는 패키지 관리 도구입니다.
> 필요한 라이브러리와 프로그램을 설치, 업데이트, 관리하는 앱스토어 같은 도구라고 이해하시면 됩니다.

## 최신 및 차기 버전

n8n은 대부분의 주에 새로운 마이너 버전을 출시합니다.

- `latest`: 프로덕션 환경에서 사용하도록 설계된 안정적인 버전
- `next`: 가장 최근에 공개된 버전으로, 베타 성격이 강하며 불안정할 수 있는 버전

본문 기준 예시:

- 현재 `latest`: `1.77.3`
- 현재 `next`: `1.78.0`

실제 집필 시점에서는 이 버전 정보가 달라질 수 있으므로, 책 최종 정리 단계에서 한 번 더 최신 값으로 점검하는 것이 좋습니다.

## npx로 n8n 사용해보기

`npx`를 사용하면 전역 설치 없이도 n8n을 바로 실행해볼 수 있습니다.

```bash
npx n8n
```

이 명령은 n8n 실행에 필요한 요소를 임시로 내려받아 바로 실행합니다.  
실행 후 브라우저에서 [http://localhost:5678](http://localhost:5678) 로 접속하면 n8n 화면을 확인할 수 있습니다.

이 방식은 다음과 같은 상황에 특히 적합합니다.

- 설치 없이 빠르게 체험하고 싶을 때
- 학습용으로 동작만 먼저 확인하고 싶을 때
- 로컬 환경에서 가볍게 테스트하고 싶을 때

## npm으로 전역 설치하기

n8n을 전역 설치하려면 다음 명령을 사용합니다.

```bash
npm install n8n -g
```

특정 버전을 설치하거나 업데이트하려면 `@버전` 문법을 사용합니다.

예를 들어:

```bash
npm install -g n8n@0.126.1
```

`next` 버전을 설치하려면:

```bash
npm install -g n8n@next
```

설치 후 n8n을 시작하려면 다음을 실행합니다.

```bash
n8n
# 또는
n8n start
```

## Windows 사용자 유의사항

Windows에서는 `n8n start` 실행 전에 홈 폴더의 `.n8n` 디렉토리(`~/.n8n`)로 이동해야 하는 경우가 있습니다.

## npm 방식 업데이트

`latest` 버전으로 업데이트하려면 다음을 실행합니다.

```bash
npm update -g n8n
```

`next` 버전으로 설치하려면 다음을 사용합니다.

```bash
npm install -g n8n@next
```

## 2. Docker

Docker는 n8n을 보다 일관되고 안정적으로 실행할 수 있게 해주는 대표적인 방식입니다.

Docker 방식의 장점은 다음과 같습니다.

- 깨끗한 환경에서 n8n을 설치할 수 있습니다.
- 데이터베이스와 볼륨 설정이 더 명확합니다.
- 운영체제 차이로 발생하는 환경 문제를 줄일 수 있습니다.

> Docker는 애플리케이션과 실행 환경을 함께 묶어 컨테이너 형태로 배포하는 플랫폼입니다.
> 즉, "어디서 실행해도 똑같이 돌아가는 환경"을 만드는 데 강점이 있습니다.

Docker Compose를 사용하면 n8n뿐 아니라 Postgres, reverse proxy 같은 부가 구성까지 함께 관리할 수 있습니다.

## 필수 사항

진행 전에 `Docker Desktop`을 설치해야 합니다.

리눅스 사용자는 `Docker Desktop` 대신 배포판에 맞는 `Docker Engine`과 `Docker Compose`를 개별적으로 설치해야 합니다.

## 자체 호스팅 사전 요구 사항

n8n을 자체 호스팅하려면 다음과 같은 기술적 이해가 필요합니다.

- 서버 및 컨테이너 설정과 구성
- 애플리케이션 리소스 관리 및 확장
- 서버 및 애플리케이션 보안 강화
- n8n 환경 변수 및 구성 방식 이해

n8n은 기본적으로 어느 정도 숙련된 사용자의 자체 호스팅을 권장합니다.  
설정 실수는 데이터 손실, 보안 문제, 서비스 중단으로 이어질 수 있습니다.  
서버 운영 경험이 부족하다면 우선 `n8n Cloud`로 시작하는 것이 더 안전할 수 있습니다.

## Docker로 n8n 시작하기

다음 명령으로 기본 n8n 컨테이너를 실행할 수 있습니다.

```bash
docker volume create n8n_data

docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

이 명령은 다음을 수행합니다.

- n8n 이미지를 내려받습니다.
- 컨테이너를 시작합니다.
- `5678` 포트를 외부에 노출합니다.
- `n8n_data` 볼륨에 사용자 데이터를 저장합니다.

실행 후 [http://localhost:5678](http://localhost:5678) 에 접속하면 n8n을 사용할 수 있습니다.

## 대체 데이터베이스 사용

기본적으로 n8n은 다음 데이터를 저장하기 위해 `SQLite`를 사용합니다.

- credentials
- 이전 실행 기록
- 워크플로우 정의

하지만 환경 변수를 통해 `Postgres`를 사용할 수도 있습니다.

중요한 점은 `/home/node/.n8n` 디렉토리를 지속적으로 저장하는 것입니다.  
이 디렉토리에는 사용자 데이터와 함께, 자격 증명을 암호화하는 키 같은 중요한 정보가 포함됩니다.

이 디렉토리가 유지되지 않으면 기존 자격 증명을 더 이상 복호화하지 못할 수 있습니다.

### PostgresDB 예시

```bash
docker volume create n8n_data

docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -e DB_TYPE=postgresdb \
  -e DB_POSTGRESDB_DATABASE=<POSTGRES_DATABASE> \
  -e DB_POSTGRESDB_HOST=<POSTGRES_HOST> \
  -e DB_POSTGRESDB_PORT=<POSTGRES_PORT> \
  -e DB_POSTGRESDB_USER=<POSTGRES_USER> \
  -e DB_POSTGRESDB_SCHEMA=<POSTGRES_SCHEMA> \
  -e DB_POSTGRESDB_PASSWORD=<POSTGRES_PASSWORD> \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

전체 Docker Compose 예시는 아래 저장소를 참고할 수 있습니다.

[n8n-hosting withPostgres 예시](https://github.com/n8n-io/n8n-hosting/tree/main/docker-compose/withPostgres)

## 시간대 설정

스케줄 기반 노드가 올바르게 동작하도록 환경 변수 `GENERIC_TIMEZONE`을 설정할 수 있습니다.  
시스템 시간대까지 함께 맞추려면 `TZ`도 같이 지정합니다.

예시:

```bash
docker volume create n8n_data

docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -e GENERIC_TIMEZONE="Europe/Berlin" \
  -e TZ="Europe/Berlin" \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

## Docker 업데이트

최신 버전 이미지를 내려받으려면 다음 명령을 사용할 수 있습니다.

```bash
# 최신 안정 버전
docker pull docker.n8n.io/n8nio/n8n

# 특정 버전
docker pull docker.n8n.io/n8nio/n8n:0.220.1

# next 버전
docker pull docker.n8n.io/n8nio/n8n:next
```

컨테이너를 중지하고 다시 시작하는 기본 흐름은 다음과 같습니다.

```bash
# 컨테이너 목록 확인
docker ps -a

# 컨테이너 중지
docker stop [container_id]

# 컨테이너 제거
docker rm [container_id]

# 새 컨테이너 시작
docker run --name=[container_name] [options] -d docker.n8n.io/n8nio/n8n
```

## Docker Compose 사용 시 업데이트

Docker Compose로 실행 중이라면 다음 순서로 업데이트할 수 있습니다.

```bash
docker compose pull
docker compose down
docker compose up -d
```

## 어떤 방식을 먼저 추천할까?

학습 기준으로는 다음처럼 정리할 수 있습니다.

- **빠르게 체험**하고 싶다면 `npx`
- **로컬에서 가볍게 익히고 싶다면** `npm`
- **장기 운영과 재현 가능성까지 고려한다면** `Docker`

즉, 처음 시작은 가장 단순한 방식으로 하고,  
실제 운영 단계에서는 Docker 또는 Docker Compose 기반으로 넘어가는 전략이 가장 현실적입니다.
