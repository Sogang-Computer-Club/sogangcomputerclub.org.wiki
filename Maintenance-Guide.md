# Maintenance Guide

레포지토리와 시스템의 정기 유지보수 절차를 설명합니다.

## 목차

- [일일 점검](#일일-점검)
- [주간 점검](#주간-점검)
- [월간 점검](#월간-점검)
- [Docker 관리](#docker-관리)
- [의존성 관리](#의존성-관리)
- [보안 업데이트](#보안-업데이트)
- [디스크 공간 관리](#디스크-공간-관리)

## 일일 점검

### 서비스 상태 확인

```bash
# 모든 컨테이너 상태
docker-compose ps

# 예상: 모든 서비스가 "Up" 상태
```

### 로그 확인

```bash
# 최근 에러 확인
docker-compose logs --tail=100 | grep -i error

# 각 서비스별 로그
docker-compose logs --tail=50 backend
docker-compose logs --tail=50 frontend
docker-compose logs --tail=50 postgres
```

### 헬스 체크

```bash
# Backend
curl http://localhost:8000/health

# Frontend
curl -I http://localhost:3000

# PostgreSQL
docker-compose exec postgres pg_isready -U memo_user

# Redis
docker-compose exec redis redis-cli PING
```

### 디스크 사용량 확인

```bash
# 전체 디스크
df -h

# Docker 디스크 사용량
docker system df
```

## 주간 점검

### 로그 검토

```bash
# 에러 패턴 분석
docker-compose logs --since 7d | grep -i error | sort | uniq -c | sort -nr

# 경고 메시지 확인
docker-compose logs --since 7d | grep -i warn
```

### 백업 확인

```bash
# 최근 백업 목록
ls -lth backups/ | head -n 10

# 백업 파일 무결성 검증
gzip -t backups/memo_app_backup_*.sql.gz

# 디스크 공간 확인
du -sh backups/
```

### 성능 모니터링

```bash
# Docker 컨테이너 리소스 사용량
docker stats --no-stream

# 데이터베이스 성능
docker-compose exec postgres psql -U memo_user -d memo_app -c "
SELECT 
  schemaname,
  tablename,
  pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC
LIMIT 5;"
```

### CI/CD 워크플로우 검토

GitHub Actions에서:
- 실패한 워크플로우 확인
- 보안 스캔 결과 검토
- 배포 성공률 확인

## 월간 점검

### 의존성 업데이트

#### Backend (Python)

```bash
# 업데이트 가능한 패키지 확인
uv pip list --outdated

# pyproject.toml 업데이트
nano pyproject.toml

# 의존성 업데이트
uv sync

# 테스트 실행
uv run pytest tests/ -v
```

#### Frontend (Node.js)

```bash
cd frontend

# 업데이트 가능한 패키지 확인
npm outdated

# 패키지 업데이트
npm update

# 또는 특정 패키지만
npm update svelte vite

# 테스트 실행
npm run test
npm run build
```

### 보안 스캔

```bash
# Backend 취약점 스캔
uv pip check

# Frontend 취약점 스캔
cd frontend
npm audit

# 자동 수정 가능한 경우
npm audit fix

# Docker 이미지 스캔
docker scout quickview
```

### 데이터베이스 유지보수

```bash
# VACUUM 및 ANALYZE
docker-compose exec postgres psql -U memo_user -d memo_app -c "VACUUM ANALYZE;"

# 연결 수 확인
docker-compose exec postgres psql -U memo_user -d memo_app -c "
SELECT count(*) as connections 
FROM pg_stat_activity;"

# Dead tuples 확인
docker-compose exec postgres psql -U memo_user -d memo_app -c "
SELECT 
  relname,
  n_dead_tup,
  n_live_tup,
  round(n_dead_tup::float / NULLIF(n_live_tup, 0) * 100, 2) as dead_ratio
FROM pg_stat_user_tables
WHERE n_dead_tup > 0
ORDER BY n_dead_tup DESC
LIMIT 10;"
```

### 백업 검증

```bash
# 랜덤 백업 파일 복구 테스트 (테스트 환경에서)
BACKUP_FILE=$(ls -t backups/*.sql.gz | head -n 1)
echo "Testing backup: $BACKUP_FILE"

# 테스트 데이터베이스에 복구
# (프로덕션 데이터베이스 건드리지 않기!)
```

### SSL 인증서 확인

```bash
# 인증서 만료일 확인
docker-compose exec certbot certbot certificates

# 또는
echo | openssl s_client -servername sogangcomputerclub.org \
  -connect sogangcomputerclub.org:443 2>/dev/null | \
  openssl x509 -noout -dates
```

## Docker 관리

### 이미지 업데이트

```bash
# 최신 이미지 Pull
docker-compose pull

# 서비스 재시작
docker-compose up -d

# 또는 특정 서비스만
docker-compose pull backend
docker-compose up -d backend
```

### 미사용 리소스 정리

```bash
# 중지된 컨테이너 삭제
docker container prune -f

# 미사용 이미지 삭제
docker image prune -a -f

# 미사용 볼륨 삭제 (주의!)
docker volume prune -f

# 미사용 네트워크 삭제
docker network prune -f

# 모든 미사용 리소스 정리
docker system prune -a -f --volumes
```

**주의**: `--volumes` 플래그는 미사용 볼륨도 삭제하므로 중요한 데이터가 없는지 확인 후 사용하세요.

### Docker 로그 정리

```bash
# 모든 컨테이너 로그 파일 크기 확인
sudo du -sh /var/lib/docker/containers/*/*-json.log

# 로그 파일 정리 (Docker 재시작 필요)
sudo truncate -s 0 /var/lib/docker/containers/*/*-json.log

# 또는 Docker 로그 드라이버 설정 (docker-compose.yml)
services:
  fastapi:
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

### 컨테이너 재시작

정기적인 재시작으로 메모리 누수 방지:

```bash
# 전체 재시작
docker-compose restart

# 특정 서비스만
docker-compose restart backend frontend

# 롤링 재시작 (다운타임 최소화)
docker-compose up -d --no-deps --build backend
docker-compose up -d --no-deps --build frontend
```

## 의존성 관리

### Backend 의존성

#### 업데이트 프로세스

```bash
# 1. 현재 버전 확인
uv pip list

# 2. 업데이트 가능 확인
uv pip list --outdated

# 3. pyproject.toml 수정
nano pyproject.toml

# 4. 의존성 재설치
uv sync

# 5. 테스트
uv run pytest tests/

# 6. 커밋
git add pyproject.toml uv.lock
git commit -m "chore: update dependencies"
```

#### 주요 의존성

- `backend`: 웹 프레임워크
- `uvicorn`: ASGI 서버
- `sqlalchemy`: ORM
- `asyncpg`: PostgreSQL 드라이버
- `pytest`: 테스트 프레임워크

### Frontend 의존성

#### 업데이트 프로세스

```bash
cd frontend

# 1. 업데이트 확인
npm outdated

# 2. 패키지 업데이트
npm update

# 3. 메이저 버전 업데이트 (필요시)
npm install svelte@latest

# 4. 테스트
npm run test
npm run build

# 5. 커밋
git add package.json package-lock.json
git commit -m "chore: update frontend dependencies"
```

#### 주요 의존성

- `svelte`: UI 프레임워크
- `@sveltejs/kit`: 애플리케이션 프레임워크
- `vite`: 빌드 도구
- `typescript`: 타입 시스템
- `vitest`: 테스트 프레임워크

### 보안 취약점 대응

```bash
# Backend
uv pip check

# Frontend
cd frontend
npm audit

# 심각한 취약점만 확인
npm audit --only=prod --audit-level=high

# 자동 수정
npm audit fix

# Breaking changes 포함 수정
npm audit fix --force
```

## 보안 업데이트

### 시스템 패키지 업데이트

프로덕션 서버에서:

```bash
# 패키지 목록 업데이트
sudo apt-get update

# 업그레이드 가능한 패키지 확인
apt list --upgradable

# 보안 업데이트만
sudo apt-get upgrade -y

# 전체 업그레이드 (주의!)
sudo apt-get dist-upgrade -y

# 불필요한 패키지 정리
sudo apt-get autoremove -y
sudo apt-get autoclean
```

### Docker 업데이트

```bash
# Docker 버전 확인
docker --version
docker-compose --version

# 최신 버전 설치
curl -fsSL https://get.docker.com | sh
sudo apt-get install -y docker-compose-plugin

# 재시작
sudo systemctl restart docker
```

### GitHub Secrets 갱신

정기적으로 (최소 6개월마다):
1. 데이터베이스 비밀번호 변경
2. SSH 키 재생성
3. API 토큰 갱신
4. Grafana 관리자 비밀번호 변경

## 디스크 공간 관리

### 공간 사용량 확인

```bash
# 전체 디스크
df -h

# 디렉토리별 사용량
du -sh */ | sort -hr | head -n 10

# Docker 사용량
docker system df -v

# 백업 디렉토리
du -sh backups/
ls -lh backups/ | wc -l
```

### 공간 확보

```bash
# 1. Docker 정리
docker system prune -a -f

# 2. 오래된 백업 삭제 (30일 이상)
find backups/ -name "*.sql.gz" -mtime +30 -delete

# 3. 로그 파일 정리
sudo truncate -s 0 /var/log/*.log

# 4. 시스템 캐시 정리
sudo apt-get clean
sudo apt-get autoclean
```

### 디스크 모니터링

알림 설정 (예: 80% 사용 시):

```bash
# Cron 작업 추가
crontab -e

# 매시간 실행
0 * * * * df -h | awk '$5 >= 80 {print $0}' | mail -s "Disk Usage Alert" your-email@example.com
```

## 정기 점검 체크리스트

### 일일

- [ ] 모든 서비스 상태 확인
- [ ] 에러 로그 검토
- [ ] 헬스 체크 수행
- [ ] 디스크 공간 확인

### 주간

- [ ] 백업 파일 확인
- [ ] 성능 메트릭 검토
- [ ] CI/CD 워크플로우 검토
- [ ] 보안 스캔 결과 확인

### 월간

- [ ] 의존성 업데이트
- [ ] 데이터베이스 VACUUM
- [ ] SSL 인증서 확인
- [ ] Docker 이미지 업데이트
- [ ] 백업 복구 테스트
- [ ] 보안 업데이트 적용

## 자동화 스크립트

### 정기 유지보수 스크립트

`scripts/maintenance.sh` (생성 권장):

```bash
#!/bin/bash
# 주간 유지보수 스크립트

echo "=== Weekly Maintenance ==="
date

# 1. 백업
echo "Creating backup..."
./scripts/backup-database.sh

# 2. Docker 정리
echo "Cleaning Docker resources..."
docker system prune -f

# 3. 로그 확인
echo "Checking for errors..."
docker-compose logs --since 7d | grep -i error > /tmp/errors.log
if [ -s /tmp/errors.log ]; then
    echo "Errors found! Check /tmp/errors.log"
fi

# 4. 디스크 공간
echo "Disk usage:"
df -h /

echo "=== Maintenance Complete ==="
```

### Cron 설정

```bash
# 매주 일요일 새벽 4시
0 4 * * 0 cd /opt/sogangcomputerclub.org && ./scripts/maintenance.sh >> /var/log/maintenance.log 2>&1
```

## 다음 단계

- [Monitoring Operations](Monitoring-Operations) - 모니터링 설정
- [Database Management](Database-Management) - 데이터베이스 관리
- [Troubleshooting](Troubleshooting) - 문제 해결

## 참고 자료

- [Docker 정리 가이드](https://docs.docker.com/config/pruning/)
- [PostgreSQL 유지보수](https://www.postgresql.org/docs/current/maintenance.html)
- [시스템 모니터링 모범 사례](https://www.digitalocean.com/community/tutorials)
