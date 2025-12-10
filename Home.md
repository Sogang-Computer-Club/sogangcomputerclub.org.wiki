# sogangcomputerclub.org 레포지토리 관리 가이드

서강대학교 중앙컴퓨터동아리 SGCC의 공식 웹사이트 레포지토리 관리를 위한 종합 가이드입니다.

## 프로젝트 개요

이 레포지토리는 FastAPI 백엔드와 SvelteKit 프론트엔드를 기반으로 한 현대적인 웹 애플리케이션입니다. 프로덕션 환경에서는 Docker, PostgreSQL, Redis, Kafka를 포함한 클라우드 네이티브 아키텍처를 사용합니다.

### 기술 스택

**Backend:**
- FastAPI (Python 3.13)
- PostgreSQL (데이터베이스)
- SQLAlchemy (ORM)
- Uvicorn (ASGI 서버)

**Frontend:**
- SvelteKit + TypeScript
- Tailwind CSS
- Vite

**Infrastructure:**
- Docker & Docker Compose
- Nginx (리버스 프록시)
- Redis (캐싱)
- Apache Kafka + Zookeeper (메시지 큐)
- Prometheus & Grafana (모니터링)

## 문서 목차

### 시작하기
- [Repository Setup](Repository-Setup) - 레포지토리 초기 설정 및 환경 구성
- [Development Workflow](Development-Workflow) - 개발 워크플로우 및 코딩 가이드

### 운영 및 배포
- [Deployment Guide](Deployment-Guide) - 프로덕션 배포 가이드
- [Monitoring Operations](Monitoring-Operations) - 시스템 모니터링 및 운영
- [Maintenance Guide](Maintenance-Guide) - 정기 유지보수 절차

### 기술 참고 자료
- [GitHub Actions Workflows](GitHub-Actions-Workflows) - CI/CD 워크플로우 상세 설명
- [Security Management](Security-Management) - 보안 관리 및 시크릿 관리
- [Database Management](Database-Management) - 데이터베이스 관리 및 백업

### 문제 해결
- [Troubleshooting](Troubleshooting) - 일반적인 문제 해결 방법
- [FAQ](FAQ) - 자주 묻는 질문

## 빠른 참조

### 자주 사용하는 명령어

```bash
# 로컬 개발 환경 시작
docker-compose up -d

# 로그 확인
docker-compose logs -f

# 백엔드 테스트
uv run pytest tests/

# 프론트엔드 테스트
cd frontend && npm run test

# 데이터베이스 백업
./scripts/backup-database.sh
```

### 중요한 링크

- **메인 레포지토리**: https://github.com/Sogang-Computer-Club/sogangcomputerclub.org
- **프로덕션 사이트**: https://sogangcomputerclub.org
- **API 문서** (로컬): http://localhost:8000/docs
- **Grafana 대시보드** (로컬): http://localhost:3001

### 주요 파일 및 디렉토리

- `app/` - FastAPI 백엔드 코드
- `frontend/` - SvelteKit 프론트엔드 코드
- `tests/` - 테스트 코드 (단위, 통합, 부하 테스트)
- `.github/workflows/` - GitHub Actions CI/CD 워크플로우
- `scripts/` - 유틸리티 스크립트 (백업, 배포 등)
- `docker-compose.yml` - 로컬 개발 환경 설정
- `docker-compose.prod.yml` - 프로덕션 환경 설정

## 긴급 상황 대응

### 프로덕션 장애 시

1. **헬스 체크 확인**
   ```bash
   curl https://sogangcomputerclub.org/health
   ```

2. **로그 확인**
   ```bash
   docker-compose -f docker-compose.prod.yml logs -f
   ```

3. **롤백 수행**
   - GitHub Actions에서 이전 성공한 워크플로우 재실행
   - 또는 수동 롤백: [Deployment Guide](Deployment-Guide#롤백-절차) 참조

### 데이터베이스 문제

1. **백업 확인**
   ```bash
   ls -lh backups/
   ```

2. **복구 실행**
   ```bash
   ./scripts/restore-database.sh backups/[백업파일명]
   ```

자세한 내용은 [Troubleshooting](Troubleshooting) 페이지를 참조하세요.

## 개발팀

### Infra/Database
- 조준희 (19 중국문화학과)

### Backend
- 김대원 (23 경제학과)
- 조준희 (19 중국문화학과)

### Frontend
- 김대원 (23 경제학과)
- 김주희 (24 미디어 엔터테인먼트)
- 정주원 (24 물리학과)
- 조인영 (25 인문 기반 자율전공)
- 허완 (25 컴퓨터공학과)

## 관련 문서

프로젝트의 다른 중요한 문서들:
- [README.md](https://github.com/Sogang-Computer-Club/sogangcomputerclub.org/blob/master/README.md) - 프로젝트 개요 및 빠른 시작
- [CONTRIBUTING.md](https://github.com/Sogang-Computer-Club/sogangcomputerclub.org/blob/master/CONTRIBUTING.md) - 기여 가이드
- [MAINTAINER_GUIDE.md](https://github.com/Sogang-Computer-Club/sogangcomputerclub.org/blob/master/MAINTAINER_GUIDE.md) - 메인테이너 가이드
- [MONITORING.md](https://github.com/Sogang-Computer-Club/sogangcomputerclub.org/blob/master/MONITORING.md) - 모니터링 스택 문서
- [SECURITY.md](https://github.com/Sogang-Computer-Club/sogangcomputerclub.org/blob/master/SECURITY.md) - 보안 정책
- [CODE_OF_CONDUCT.md](https://github.com/Sogang-Computer-Club/sogangcomputerclub.org/blob/master/CODE_OF_CONDUCT.md) - 행동 강령