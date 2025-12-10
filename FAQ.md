# FAQ

자주 묻는 질문과 답변입니다.

## 목차

- [일반 질문](#일반-질문)
- [개발 관련](#개발-관련)
- [배포 관련](#배포-관련)
- [운영 관련](#운영-관련)
- [문제 해결](#문제-해결)

## 일반 질문

### Q: 이 프로젝트는 무엇인가요?

A: 서강대학교 중앙컴퓨터동아리 SGCC의 공식 웹사이트입니다. FastAPI 백엔드와 SvelteKit 프론트엔드를 사용하며, Docker 기반 클라우드 네이티브 아키텍처로 구축되어 있습니다.

### Q: 누가 이 프로젝트를 관리하나요?

A: SGCC 동아리원들이 협업하여 관리합니다. 자세한 팀 구성은 [README.md](https://github.com/Sogang-Computer-Club/sogangcomputerclub.org/blob/master/README.md#개발팀)를 참조하세요.

### Q: 기여하고 싶은데 어떻게 시작하나요?

A: [CONTRIBUTING.md](https://github.com/Sogang-Computer-Club/sogangcomputerclub.org/blob/master/CONTRIBUTING.md)를 먼저 읽어보세요. 기본적인 흐름은:

1. 레포지토리 포크
2. 기능 브랜치 생성
3. 변경사항 커밋
4. Pull Request 생성

자세한 내용은 [Development Workflow](Development-Workflow)를 참조하세요.

### Q: 라이선스는 무엇인가요?

A: MIT 라이선스를 따릅니다. [LICENSE](https://github.com/Sogang-Computer-Club/sogangcomputerclub.org/blob/master/LICENSE) 파일을 참조하세요.

## 개발 관련

### Q: 로컬 개발 환경은 어떻게 설정하나요?

A: 두 가지 방법이 있습니다:

**Docker Compose (권장):**
```bash
docker-compose up -d
```

**로컬 직접 실행:**
```bash
# Backend
uv run uvicorn app.main:app --reload

# Frontend
cd frontend && npm run dev
```

자세한 내용은 [Repository Setup](Repository-Setup)을 참조하세요.

### Q: 테스트는 어떻게 실행하나요?

A: 
```bash
# Backend 단위 테스트
uv run pytest tests/ -v

# Frontend 테스트
cd frontend && npm run test

# 통합 테스트 (Docker 필요)
docker-compose up -d
uv run pytest tests/integration/ -v
```

자세한 내용은 [Development Workflow](Development-Workflow#테스트)를 참조하세요.

### Q: 코드 스타일 가이드가 있나요?

A: 네, 다음을 사용합니다:

**Backend:**
- Ruff로 자동 린팅 및 포맷팅
- `uv run ruff check .`

**Frontend:**
- ESLint + Prettier
- TypeScript strict mode

### Q: 새로운 의존성을 어떻게 추가하나요?

A:
**Backend:**
```bash
# pyproject.toml에 추가
nano pyproject.toml

# 의존성 설치
uv sync

# 테스트 및 커밋
uv run pytest tests/
git add pyproject.toml uv.lock
git commit -m "chore: add new dependency"
```

**Frontend:**
```bash
cd frontend
npm install <package-name>
git add package.json package-lock.json
git commit -m "chore: add new dependency"
```

### Q: API 엔드포인트는 어디서 확인하나요?

A: 
- 로컬: http://localhost:8000/docs (Swagger UI)
- 로컬: http://localhost:8000/redoc (ReDoc)

## 배포 관련

### Q: 프로덕션 배포는 어떻게 이루어지나요?

A: `master` 브랜치에 푸시하면 GitHub Actions가 자동으로 배포합니다. 단계:

1. 보안 스캔
2. Docker 이미지 빌드 및 푸시
3. 서버 배포
4. 헬스 체크
5. 실패 시 자동 롤백

자세한 내용은 [Deployment Guide](Deployment-Guide)를 참조하세요.

### Q: 수동 배포가 필요한 경우는?

A: 서버에 SSH 접속 후:

```bash
cd /opt/sogangcomputerclub.org
git pull origin master
docker-compose -f docker-compose.prod.yml pull
docker-compose -f docker-compose.prod.yml up -d
```

### Q: 배포 상태는 어떻게 확인하나요?

A:
- GitHub Actions 페이지에서 워크플로우 실행 확인
- 프로덕션 헬스 체크: `curl https://sogangcomputerclub.org/health`
- Grafana 대시보드: http://sogangcomputerclub.org:3001

### Q: 롤백은 어떻게 하나요?

A: 
**자동 롤백:**
배포 실패 시 GitHub Actions가 자동으로 이전 버전으로 롤백

**수동 롤백:**
```bash
# 1. 이전 성공한 GitHub Actions 워크플로우 재실행
# 또는
# 2. 서버에서 수동 롤백
cd /opt/sogangcomputerclub.org
git checkout <previous-commit>
docker-compose -f docker-compose.prod.yml up -d
```

자세한 내용은 [Deployment Guide](Deployment-Guide#롤백-절차)를 참조하세요.

### Q: GitHub Secrets은 어떻게 관리하나요?

A:
```bash
# Secret 추가
gh secret set SECRET_NAME

# Secret 목록
gh secret list

# Secret 삭제
gh secret delete SECRET_NAME
```

자세한 내용은 [Security Management](Security-Management#github-secrets-관리)를 참조하세요.

## 운영 관련

### Q: 데이터베이스 백업은 어떻게 하나요?

A:
```bash
# 자동 백업 (매일 새벽 3시)
# crontab에 설정됨

# 수동 백업
./scripts/backup-database.sh

# 백업 확인
ls -lh backups/
```

자세한 내용은 [Database Management](Database-Management#백업-및-복구)를 참조하세요.

### Q: 백업에서 복구는 어떻게 하나요?

A:
```bash
./scripts/restore-database.sh backups/memo_app_backup_YYYYMMDD_HHMMSS.sql.gz
```

경고 메시지를 확인하고 `yes`로 진행하세요.

### Q: 로그는 어디서 확인하나요?

A:
```bash
# 실시간 로그
docker-compose logs -f

# 특정 서비스
docker-compose logs -f backend
docker-compose logs -f frontend

# 에러만
docker-compose logs | grep -i error
```

### Q: 모니터링은 어떻게 하나요?

A:
- **Prometheus**: http://localhost:9090
- **Grafana**: http://localhost:3001 (admin/admin)

주요 메트릭:
- `fastapi_requests_total`: 총 요청 수
- `fastapi_request_duration_seconds`: 응답 시간
- `memo_total`: 메모 개수

자세한 내용은 [Monitoring Operations](Monitoring-Operations)를 참조하세요.

### Q: SSL 인증서는 어떻게 관리하나요?

A:
Certbot이 자동으로 관리합니다.

```bash
# 인증서 확인
docker-compose exec certbot certbot certificates

# 수동 갱신
docker-compose exec certbot certbot renew
docker-compose restart nginx
```

### Q: 디스크 공간이 부족하면?

A:
```bash
# Docker 정리
docker system prune -a -f

# 오래된 백업 삭제
find backups/ -name "*.sql.gz" -mtime +30 -delete

# 로그 정리
sudo truncate -s 0 /var/lib/docker/containers/*/*-json.log
```

## 문제 해결

### Q: 컨테이너가 계속 재시작됩니다

A:
```bash
# 로그 확인
docker-compose logs <service-name>

# 일반적인 원인:
# 1. 환경 변수 오류 (.env 파일 확인)
# 2. 포트 충돌 (다른 서비스 종료 또는 포트 변경)
# 3. 메모리 부족 (docker stats로 확인)
```

자세한 내용은 [Troubleshooting](Troubleshooting#docker-문제)를 참조하세요.

### Q: 데이터베이스 연결이 안됩니다

A:
```bash
# 1. PostgreSQL 상태 확인
docker-compose ps postgres

# 2. 환경 변수 확인
cat .env | grep POSTGRES
cat .env | grep DATABASE_URL

# 3. 비밀번호 확인
# DATABASE_URL의 비밀번호와 POSTGRES_PASSWORD가 일치해야 함
```

### Q: API 응답이 느립니다

A:
```bash
# 1. 리소스 사용량 확인
docker stats

# 2. 데이터베이스 쿼리 분석
docker-compose exec postgres psql -U memo_user -d memo_app
# EXPLAIN ANALYZE <query>;

# 3. 인덱스 추가 고려
```

자세한 내용은 [Troubleshooting](Troubleshooting#성능-문제)를 참조하세요.

### Q: GitHub Actions 워크플로우가 실패합니다

A:
```bash
# 1. 로그 확인
gh run view <run-id> --log

# 2. 실패한 작업만 재실행
gh run rerun <run-id> --failed

# 3. 일반적인 원인:
# - 테스트 실패 (로컬에서 재현)
# - Secrets 누락 (gh secret list로 확인)
# - 타임아웃 (워크플로우에서 timeout-minutes 증가)
```

## 빠른 명령어 참조

### 서비스 관리

```bash
# 시작
docker-compose up -d

# 중지
docker-compose down

# 재시작
docker-compose restart

# 상태 확인
docker-compose ps

# 로그
docker-compose logs -f
```

### 테스트

```bash
# Backend
uv run pytest tests/ -v

# Frontend
cd frontend && npm run test

# 통합
docker-compose up -d
uv run pytest tests/integration/ -v
```

### 배포

```bash
# 자동 (master에 푸시)
git push origin master

# 수동
gh workflow run deploy-production.yml
```

### 백업/복구

```bash
# 백업
./scripts/backup-database.sh

# 복구
./scripts/restore-database.sh backups/<파일명>
```

## 추가 리소스

### 문서

- [Home](Home) - Wiki 홈페이지
- [Repository Setup](Repository-Setup) - 초기 설정
- [Development Workflow](Development-Workflow) - 개발 가이드
- [Deployment Guide](Deployment-Guide) - 배포 가이드
- [Troubleshooting](Troubleshooting) - 문제 해결

### 외부 참고 자료

**기술 스택:**
- [FastAPI](https://fastapi.tiangolo.com/)
- [SvelteKit](https://kit.svelte.dev/)
- [PostgreSQL](https://www.postgresql.org/docs/)
- [Docker](https://docs.docker.com/)

**도구:**
- [GitHub Actions](https://docs.github.com/en/actions)
- [Prometheus](https://prometheus.io/docs/)
- [Grafana](https://grafana.com/docs/)

### 도움 받기

**질문이나 문제가 있으면:**
1. 이 Wiki 검색
2. [Issues](https://github.com/Sogang-Computer-Club/sogangcomputerclub.org/issues) 검색
3. 새 Issue 생성

**보안 취약점 발견 시:**
- [SECURITY.md](https://github.com/Sogang-Computer-Club/sogangcomputerclub.org/blob/master/SECURITY.md) 참조
- 비공개로 보고
