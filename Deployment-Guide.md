# Deployment Guide

프로덕션 환경으로의 배포 절차와 관리 방법을 설명합니다.

## 목차

- [프로덕션 서버 설정](#프로덕션-서버-설정)
- [GitHub Secrets 설정](#github-secrets-설정)
- [자동 배포](#자동-배포)
- [수동 배포](#수동-배포)
- [롤백 절차](#롤백-절차)
- [SSL 인증서 관리](#ssl-인증서-관리)
- [배포 검증](#배포-검증)

## 프로덕션 서버 설정

### 서버 요구사항

**최소 사양:**
- Ubuntu 20.04 LTS 이상
- CPU: 2 코어 이상
- RAM: 4GB 이상
- 디스크: 20GB 이상
- 고정 IP 주소 또는 도메인

**필수 소프트웨어:**
- Docker 20.10+
- Docker Compose v2.0+
- Git

### 초기 서버 설정

프로젝트에 포함된 설정 스크립트를 사용합니다:

```bash
# 서버에 접속
ssh user@your-server

# 설정 스크립트 다운로드
wget https://raw.githubusercontent.com/Sogang-Computer-Club/sogangcomputerclub.org/master/scripts/setup-production-server.sh

# 실행 권한 부여
chmod +x setup-production-server.sh

# 스크립트 실행
./setup-production-server.sh
```

### 스크립트가 수행하는 작업

1. 시스템 패키지 업데이트
2. Docker 및 Docker Compose 설치
3. 사용자를 docker 그룹에 추가
4. 필수 도구 설치 (git, curl, wget, nano)
5. 배포 디렉토리 생성 (`/opt/sogangcomputerclub.org`)
6. 레포지토리 클론
7. 환경 변수 템플릿 생성
8. 방화벽 설정 (포트 22, 80, 443 허용)
9. GitHub Actions용 SSH 키 생성

### 수동 서버 설정

스크립트를 사용하지 않는 경우:

```bash
# Docker 설치
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Docker Compose 설치
sudo apt-get install -y docker-compose-plugin

# 사용자를 docker 그룹에 추가
sudo usermod -aG docker $USER
newgrp docker

# 배포 디렉토리 생성
sudo mkdir -p /opt/sogangcomputerclub.org
sudo chown -R $USER:$USER /opt/sogangcomputerclub.org

# 레포지토리 클론
cd /opt/sogangcomputerclub.org
git clone https://github.com/Sogang-Computer-Club/sogangcomputerclub.org.git .
```

### 환경 변수 설정

```bash
cd /opt/sogangcomputerclub.org

# .env 파일 생성
nano .env
```

프로덕션 환경 변수 예시:

```bash
# GitHub Container Registry
GITHUB_REPOSITORY=Sogang-Computer-Club/sogangcomputerclub.org
IMAGE_TAG=latest

# Database Configuration
POSTGRES_USER=memo_user
POSTGRES_PASSWORD=<strong_password>
POSTGRES_DB=memo_app
DATABASE_URL=postgresql+asyncpg://memo_user:<strong_password>@postgres:5432/memo_app

# Redis Configuration
REDIS_URL=redis://redis:6379

# Kafka Configuration
KAFKA_BOOTSTRAP_SERVERS=kafka:9092

# Application Configuration
NODE_ENV=production
HOST=0.0.0.0
PORT=3000

# Grafana Configuration
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=<secure_password>
```

**보안 주의사항:**
- 모든 기본 비밀번호를 변경하세요
- 최소 16자 이상의 복잡한 비밀번호 사용
- `.env` 파일은 절대 Git에 커밋되지 않도록 주의

## GitHub Secrets 설정

자동 배포를 위해 GitHub Repository Settings에서 다음 Secrets를 설정합니다:

### Repository Secrets 위치

`Settings > Secrets and variables > Actions > New repository secret`

### 필수 Secrets

| Secret Name | 설명 | 예시 |
|------------|------|-----|
| `POSTGRES_USER` | 데이터베이스 사용자명 | `memo_user` |
| `POSTGRES_PASSWORD` | 데이터베이스 비밀번호 | `your_secure_password` |
| `POSTGRES_DB` | 데이터베이스 이름 | `memo_app` |
| `DATABASE_URL` | 전체 데이터베이스 URL | `postgresql+asyncpg://user:pass@postgres:5432/db` |
| `GRAFANA_ADMIN_PASSWORD` | Grafana 관리자 비밀번호 | `secure_password` |
| `PROD_HOST` | 배포 서버 IP/도메인 | `123.456.78.90` 또는 `sogangcomputerclub.org` |
| `PROD_USERNAME` | 배포 서버 SSH 사용자 | `ubuntu` |
| `PROD_SSH_KEY` | 배포 서버 SSH Private Key | `-----BEGIN OPENSSH PRIVATE KEY-----...` |
| `PROD_SSH_PORT` | SSH 포트 (기본: 22) | `22` |
| `PROD_DEPLOY_PATH` | 배포 디렉토리 경로 | `/opt/sogangcomputerclub.org` |

### SSH 키 설정

서버에서 생성된 SSH Private Key를 복사:

```bash
# 서버에서
cat ~/.ssh/github_deploy

# 출력된 전체 내용을 PROD_SSH_KEY Secret에 복사
# -----BEGIN OPENSSH PRIVATE KEY----- 부터
# -----END OPENSSH PRIVATE KEY----- 까지 전부
```

Public Key는 이미 서버의 `authorized_keys`에 추가되어 있어야 합니다.

### Secrets 확인

모든 Secrets가 정확히 설정되었는지 확인:

```bash
# GitHub Actions 로그에서 마스킹된 값 확인
# 실제 값은 보이지 않지만 설정 여부는 확인 가능
```

## 자동 배포

### 배포 워크플로우

`master` 브랜치에 푸시하면 자동으로 배포가 시작됩니다.

**워크플로우**: `.github/workflows/deploy-production.yml`

### 배포 프로세스

1. **보안 스캔**: Trivy로 CRITICAL 취약점 스캔
2. **이미지 빌드**: Backend 및 Frontend Docker 이미지 빌드
3. **GHCR 푸시**: GitHub Container Registry에 이미지 푸시
4. **서버 배포**:
   - SSH로 서버 접속
   - 현재 배포 상태 저장 (롤백용)
   - 최신 이미지 Pull
   - Docker Compose로 서비스 재시작
5. **헬스 체크**: 배포 후 서비스 정상 작동 확인
6. **안정성 모니터링**: 60초간 모니터링
7. **자동 롤백**: 실패 시 이전 버전으로 자동 롤백

### 배포 트리거

**자동 배포:**
```bash
# master 브랜치에 병합
git checkout master
git merge feature/your-feature
git push origin master

# 또는 PR을 master에 병합
```

**수동 배포:**
```
GitHub Actions > deploy-production.yml > Run workflow
```

**태그 배포:**
```bash
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0
```

### 배포 모니터링

GitHub Actions 페이지에서 배포 진행 상황 확인:

1. `Actions` 탭 이동
2. `deploy-production` 워크플로우 선택
3. 최신 실행 확인
4. 각 단계별 로그 확인

## 수동 배포

자동 배포가 실패하거나 수동 배포가 필요한 경우:

### 1. 서버 접속

```bash
ssh your-user@your-server
cd /opt/sogangcomputerclub.org
```

### 2. 최신 코드 가져오기

```bash
# 코드 업데이트
git pull origin master

# 특정 태그로 이동
git checkout v1.0.0
```

### 3. 환경 변수 확인

```bash
# .env 파일 확인
cat .env

# 필요시 수정
nano .env
```

### 4. Docker 이미지 빌드

```bash
# 로컬에서 빌드
docker-compose -f docker-compose.prod.yml build

# 또는 GHCR에서 Pull
docker-compose -f docker-compose.prod.yml pull
```

### 5. 서비스 재시작

```bash
# 서비스 중지
docker-compose -f docker-compose.prod.yml down

# 서비스 시작
docker-compose -f docker-compose.prod.yml up -d

# 로그 확인
docker-compose -f docker-compose.prod.yml logs -f
```

### 6. 배포 검증

```bash
# 헬스 체크
curl http://localhost:8000/health

# 서비스 상태 확인
docker-compose -f docker-compose.prod.yml ps
```

## 롤백 절차

### 자동 롤백

배포 실패 시 GitHub Actions가 자동으로 롤백을 수행합니다.

### 수동 롤백

#### 방법 1: 이전 Git 커밋으로 롤백

```bash
# 서버에서
cd /opt/sogangcomputerclub.org

# 이전 커밋 확인
git log --oneline -10

# 특정 커밋으로 롤백
git checkout <commit-hash>

# 서비스 재시작
docker-compose -f docker-compose.prod.yml down
docker-compose -f docker-compose.prod.yml up -d
```

#### 방법 2: 이전 Docker 이미지로 롤백

```bash
# 사용 가능한 이미지 태그 확인
docker images | grep sogangcomputerclub

# .env 파일에서 IMAGE_TAG 변경
nano .env
# IMAGE_TAG=previous-tag

# 서비스 재시작
docker-compose -f docker-compose.prod.yml pull
docker-compose -f docker-compose.prod.yml up -d
```

#### 방법 3: GitHub Actions 재실행

1. GitHub Actions 탭 이동
2. 이전 성공한 배포 워크플로우 선택
3. `Re-run all jobs` 클릭

### 롤백 후 확인

```bash
# 헬스 체크
curl http://localhost:8000/health

# 로그 확인
docker-compose -f docker-compose.prod.yml logs -f

# 데이터베이스 연결 확인
docker-compose -f docker-compose.prod.yml exec postgres psql -U memo_user -d memo_app -c "SELECT 1;"
```

## SSL 인증서 관리

### Let's Encrypt 인증서

프로젝트는 Certbot을 사용하여 자동으로 SSL 인증서를 관리합니다.

### 초기 인증서 발급

```bash
# Certbot 서비스 시작
docker-compose -f docker-compose.prod.yml up -d certbot

# 인증서 발급 (대화형)
docker-compose -f docker-compose.prod.yml exec certbot certbot certonly --webroot \
  -w /var/www/certbot \
  -d sogangcomputerclub.org \
  -d www.sogangcomputerclub.org \
  --email your-email@example.com \
  --agree-tos \
  --no-eff-email
```

### 인증서 갱신

인증서는 자동으로 갱신됩니다. 수동 갱신이 필요한 경우:

```bash
# 수동 갱신
docker-compose -f docker-compose.prod.yml exec certbot certbot renew

# Nginx 재시작
docker-compose -f docker-compose.prod.yml restart nginx
```

### 인증서 확인

```bash
# 인증서 정보 확인
docker-compose -f docker-compose.prod.yml exec certbot certbot certificates

# 인증서 만료일 확인
echo | openssl s_client -servername sogangcomputerclub.org -connect sogangcomputerclub.org:443 2>/dev/null | openssl x509 -noout -dates
```

### 자동 갱신 설정

Certbot은 Cron을 통해 자동으로 갱신됩니다:

```bash
# Cron 설정 확인 (서버에서)
crontab -l

# 매일 2회 갱신 시도 (권장)
0 */12 * * * docker-compose -f /opt/sogangcomputerclub.org/docker-compose.prod.yml exec certbot certbot renew --quiet
```

## 배포 검증

### 자동 검증

배포 후 GitHub Actions가 자동으로 다음을 확인합니다:
- 헬스 체크 엔드포인트 응답
- 서비스 컨테이너 상태
- 60초 안정성 모니터링

### 수동 검증 체크리스트

#### 1. 서비스 상태

```bash
docker-compose -f docker-compose.prod.yml ps
```

모든 서비스가 `Up` 상태여야 합니다.

#### 2. 헬스 체크

```bash
# Backend
curl https://sogangcomputerclub.org/health

# Frontend
curl -I https://sogangcomputerclub.org

# 예상 응답: HTTP 200
```

#### 3. API 엔드포인트

```bash
# API 문서 접근
curl https://sogangcomputerclub.org/docs

# 메모 목록 API
curl https://sogangcomputerclub.org/api/memos
```

#### 4. 데이터베이스

```bash
# PostgreSQL 연결
docker-compose -f docker-compose.prod.yml exec postgres psql -U memo_user -d memo_app -c "SELECT COUNT(*) FROM memos;"
```

#### 5. Redis

```bash
# Redis 연결
docker-compose -f docker-compose.prod.yml exec redis redis-cli PING
# 응답: PONG
```

#### 6. 로그 확인

```bash
# 에러 로그 확인
docker-compose -f docker-compose.prod.yml logs --tail=100 | grep -i error

# 최근 로그
docker-compose -f docker-compose.prod.yml logs --tail=50 -f
```

#### 7. 모니터링 대시보드

- **Prometheus**: http://sogangcomputerclub.org:9090
- **Grafana**: http://sogangcomputerclub.org:3001

#### 8. 성능 테스트

```bash
# 간단한 부하 테스트
ab -n 100 -c 10 https://sogangcomputerclub.org/health

# 또는
curl -w "@curl-format.txt" -o /dev/null -s https://sogangcomputerclub.org/health
```

## 배포 문제 해결

### 일반적인 문제

#### 컨테이너 시작 실패

```bash
# 로그 확인
docker-compose -f docker-compose.prod.yml logs [서비스명]

# 컨테이너 재시작
docker-compose -f docker-compose.prod.yml restart [서비스명]
```

#### 이미지 Pull 실패

```bash
# GitHub Container Registry 로그인
echo $GITHUB_TOKEN | docker login ghcr.io -u USERNAME --password-stdin

# 수동 Pull
docker pull ghcr.io/sogang-computer-club/sogangcomputerclub.org/backend:latest
```

#### 데이터베이스 연결 실패

```bash
# 네트워크 확인
docker-compose -f docker-compose.prod.yml exec backend ping postgres

# 환경 변수 확인
docker-compose -f docker-compose.prod.yml exec backend env | grep DATABASE
```

#### 디스크 공간 부족

```bash
# Docker 정리
docker system prune -a -f

# 사용하지 않는 볼륨 삭제
docker volume prune -f

# 디스크 사용량 확인
df -h
docker system df
```

### 긴급 복구

시스템 전체 재시작이 필요한 경우:

```bash
# 모든 서비스 중지
docker-compose -f docker-compose.prod.yml down

# 캐시 정리
docker system prune -f

# 최신 이미지 Pull
docker-compose -f docker-compose.prod.yml pull

# 서비스 재시작
docker-compose -f docker-compose.prod.yml up -d

# 로그 모니터링
docker-compose -f docker-compose.prod.yml logs -f
```

## 다음 단계

- [Monitoring Operations](Monitoring-Operations) - 모니터링 설정 및 운영
- [Maintenance Guide](Maintenance-Guide) - 정기 유지보수
- [Troubleshooting](Troubleshooting) - 문제 해결 가이드

## 참고 자료

- [GitHub Actions 문서](https://docs.github.com/en/actions)
- [Docker Compose 문서](https://docs.docker.com/compose/)
- [Let's Encrypt 문서](https://letsencrypt.org/docs/)
