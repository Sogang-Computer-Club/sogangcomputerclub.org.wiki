# Repository Setup

레포지토리를 처음 설정하고 로컬 개발 환경을 구축하는 방법을 설명합니다.

## 목차

- [필수 요구사항](#필수-요구사항)
- [레포지토리 클론](#레포지토리-클론)
- [개발 환경 설정](#개발-환경-설정)
- [환경 변수 설정](#환경-변수-설정)
- [서비스 실행](#서비스-실행)
- [설치 확인](#설치-확인)

## 필수 요구사항

레포지토리를 실행하기 위해 다음 소프트웨어가 필요합니다:

### 필수 항목

- **Git**: 버전 관리
- **Docker**: 컨테이너 실행 (20.10 이상 권장)
- **Docker Compose**: 멀티 컨테이너 관리 (v2.0 이상 권장)

### 로컬 개발용 (선택사항)

Docker 없이 로컬에서 직접 개발하려는 경우:

- **Python 3.13**: 백엔드 개발
- **uv**: Python 패키지 관리자
- **Node.js 20.x**: 프론트엔드 개발
- **npm**: Node.js 패키지 관리자

### 설치 확인

```bash
# 버전 확인
git --version
docker --version
docker-compose --version

# 선택사항
python --version
uv --version
node --version
npm --version
```

## 레포지토리 클론

### 1. 레포지토리 클론

```bash
# HTTPS 사용
git clone https://github.com/Sogang-Computer-Club/sogangcomputerclub.org.git
cd sogangcomputerclub.org

# 또는 SSH 사용
git clone git@github.com:Sogang-Computer-Club/sogangcomputerclub.org.git
cd sogangcomputerclub.org
```

### 2. Wiki 레포지토리 클론 (선택사항)

Wiki를 수정해야 하는 경우:

```bash
cd sogangcomputerclub.org
git clone https://github.com/Sogang-Computer-Club/sogangcomputerclub.org.wiki.git
```

## 개발 환경 설정

### Python 백엔드 설정

#### uv 설치

```bash
# Linux/macOS
curl -LsSf https://astral.sh/uv/install.sh | sh

# 설치 확인
uv --version
```

#### 의존성 설치

```bash
# 가상환경 생성 및 의존성 설치
uv sync

# 가상환경 활성화 (필요한 경우)
source .venv/bin/activate
```

### Node.js 프론트엔드 설정

```bash
cd frontend

# 의존성 설치
npm install

# npm 설치 확인
npm list --depth=0
```

## 환경 변수 설정

### 1. 환경 변수 파일 생성

```bash
# 프로젝트 루트 디렉토리에서
cp .env.example .env
```

### 2. 환경 변수 편집

`.env` 파일을 열어 다음 항목들을 설정합니다:

```bash
# Database Configuration
POSTGRES_USER=memo_user
POSTGRES_PASSWORD=your_secure_password_here    # 반드시 변경하세요!
POSTGRES_DB=memo_app

# Database URL for FastAPI
DATABASE_URL=postgresql+asyncpg://memo_user:your_secure_password_here@postgres:5432/memo_app

# Redis Configuration
REDIS_URL=redis://redis:6379

# Kafka Configuration
KAFKA_BOOTSTRAP_SERVERS=kafka:9092

# Backup Configuration
BACKUP_DIR=./backups
CONTAINER_NAME_PREFIX=sogangcomputercluborg

# Node Environment
NODE_ENV=production
HOST=0.0.0.0
PORT=3000

# Grafana (선택사항)
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=admin    # 변경 권장
```

### 보안 주의사항

- `.env` 파일은 절대 Git에 커밋하지 마세요 (이미 `.gitignore`에 포함됨)
- `POSTGRES_PASSWORD`는 반드시 강력한 비밀번호로 변경하세요
- 프로덕션 환경에서는 최소 16자 이상의 복잡한 비밀번호를 사용하세요
- `DATABASE_URL`의 비밀번호 부분도 `POSTGRES_PASSWORD`와 동일하게 변경하세요

## 서비스 실행

### Docker Compose로 전체 스택 실행

이 방법은 프로덕션과 유사한 환경을 제공하며, 가장 권장되는 방법입니다.

```bash
# 백그라운드에서 모든 서비스 시작
docker-compose up -d

# 로그 확인
docker-compose logs -f

# 특정 서비스만 로그 확인
docker-compose logs -f backend
docker-compose logs -f frontend
```

### 서비스 시작 순서

Docker Compose는 자동으로 의존성 순서에 따라 서비스를 시작합니다:

1. PostgreSQL
2. Redis
3. Zookeeper
4. Kafka
5. Backend (FastAPI)
6. Frontend (SvelteKit)
7. Nginx
8. Prometheus
9. Grafana

### 개별 로컬 개발 (Docker 없이)

#### Backend 단독 실행

```bash
# 터미널 1
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

**참고**: 이 방법을 사용하려면 PostgreSQL, Redis, Kafka가 로컬에 설치되어 있어야 하며, `.env` 파일의 호스트를 `localhost`로 변경해야 합니다.

#### Frontend 단독 실행

```bash
# 터미널 2
cd frontend
npm run dev
```

프론트엔드 개발 서버는 기본적으로 `http://localhost:5173`에서 실행되며, API 요청은 자동으로 `http://localhost:8000`으로 프록시됩니다.

## 설치 확인

### 1. 서비스 상태 확인

```bash
# 모든 컨테이너 상태 확인
docker-compose ps

# 모든 서비스가 "Up" 상태여야 합니다
```

예상 출력:
```
NAME                      STATUS    PORTS
sgcc-frontend             Up        0.0.0.0:3000->3000/tcp
sgcc-backend              Up        0.0.0.0:8000->8000/tcp
sgcc-postgres             Up        0.0.0.0:5433->5432/tcp
sgcc-redis                Up        0.0.0.0:6381->6379/tcp
sgcc-kafka                Up        0.0.0.0:9092->9092/tcp
sgcc-zookeeper            Up        2181/tcp
sgcc-nginx                Up        0.0.0.0:80->80/tcp
sgcc-prometheus           Up        0.0.0.0:9090->9090/tcp
sgcc-grafana              Up        0.0.0.0:3001->3000/tcp
```

### 2. 엔드포인트 접속 테스트

브라우저나 curl을 사용하여 다음 엔드포인트를 확인합니다:

```bash
# Health check
curl http://localhost:8000/health

# 예상 응답: {"status":"healthy"}
```

**브라우저에서 접속:**
- **프론트엔드**: http://localhost:3000
- **백엔드 API 문서**: http://localhost:8000/docs
- **Prometheus**: http://localhost:9090
- **Grafana**: http://localhost:3001 (admin/admin)

### 3. 데이터베이스 연결 확인

```bash
# PostgreSQL 접속 (Docker 내부)
docker-compose exec postgres psql -U memo_user -d memo_app

# psql 프롬프트에서
\dt    # 테이블 목록 확인
\q     # 종료
```

### 4. Redis 연결 확인

```bash
# Redis CLI 접속
docker-compose exec redis redis-cli

# Redis 프롬프트에서
PING    # 응답: PONG
QUIT    # 종료
```

### 5. Kafka 연결 확인

```bash
# Kafka 토픽 목록 확인
docker-compose exec kafka kafka-topics --list --bootstrap-server localhost:9092
```

## 문제 해결

### 포트 충돌

만약 포트가 이미 사용 중이라는 오류가 발생하면:

```bash
# 포트 사용 중인 프로세스 확인
sudo ss -tlnp | grep :8000
sudo ss -tlnp | grep :3000

# 해당 프로세스를 종료하거나 docker-compose.yml에서 포트 번호 변경
```

### 컨테이너 시작 실패

```bash
# 컨테이너 로그 확인
docker-compose logs [서비스명]

# 컨테이너 재시작
docker-compose restart [서비스명]

# 전체 재시작 (볼륨 유지)
docker-compose down
docker-compose up -d

# 완전 초기화 (볼륨 삭제 - 주의!)
docker-compose down -v
docker-compose up -d
```

### 의존성 설치 오류

**Backend (Python):**
```bash
# uv 캐시 정리
uv cache clean

# 재설치
rm -rf .venv
uv sync
```

**Frontend (Node.js):**
```bash
# npm 캐시 정리
npm cache clean --force

# 재설치
rm -rf node_modules package-lock.json
npm install
```

## 다음 단계

설치가 완료되었다면:
- [Development Workflow](Development-Workflow) - 개발 워크플로우 학습
- [Database Management](Database-Management) - 데이터베이스 관리 방법
- [Monitoring Operations](Monitoring-Operations) - 모니터링 설정

## 참고 자료

- [Docker Compose 공식 문서](https://docs.docker.com/compose/)
- [FastAPI 공식 문서](https://fastapi.tiangolo.com/)
- [SvelteKit 공식 문서](https://kit.svelte.dev/)
