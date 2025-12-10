# Troubleshooting

일반적인 문제와 해결 방법을 정리한 가이드입니다.

## 목차

- [Docker 문제](#docker-문제)
- [데이터베이스 문제](#데이터베이스-문제)
- [네트워크 문제](#네트워크-문제)
- [배포 문제](#배포-문제)
- [성능 문제](#성능-문제)
- [CI/CD 문제](#cicd-문제)
- [도움 받기](#도움-받기)

## Docker 문제

### 컨테이너가 시작되지 않음

**증상:**
```bash
docker-compose ps
# 컨테이너가 "Exit" 또는 "Restarting" 상태
```

**해결 방법:**

1. 로그 확인

```bash
# 전체 로그
docker-compose logs

# 특정 서비스
docker-compose logs backend
docker-compose logs postgres
```

2. 컨테이너 재시작

```bash
# 개별 서비스
docker-compose restart backend

# 전체 재시작
docker-compose down
docker-compose up -d
```

3. 이미지 재빌드

```bash
# 캐시 없이 빌드
docker-compose build --no-cache

# 재시작
docker-compose up -d
```

### 포트 충돌

**증상:**
```
Error: bind: address already in use
```

**해결 방법:**

1. 사용 중인 프로세스 확인

```bash
# 포트 8000
sudo ss -tlnp | grep :8000

# 또는
sudo lsof -i :8000
```

2. 프로세스 종료

```bash
# PID 확인 후
sudo kill -9 <PID>
```

3. 또는 포트 변경

```yaml
# docker-compose.yml
services:
  fastapi:
    ports:
      - "8001:8000"  # 호스트 포트 변경
```

### 디스크 공간 부족

**증상:**
```
no space left on device
```

**해결 방법:**

1. 디스크 사용량 확인

```bash
df -h
docker system df
```

2. Docker 정리

```bash
# 미사용 리소스 정리
docker system prune -a -f

# 볼륨 포함 (주의!)
docker system prune -a -f --volumes

# 특정 항목만
docker container prune -f
docker image prune -a -f
docker volume prune -f
```

3. 로그 파일 정리

```bash
# Docker 로그
sudo truncate -s 0 /var/lib/docker/containers/*/*-json.log

# 시스템 로그
sudo journalctl --vacuum-time=7d
```

### 네트워크 연결 실패

**증상:**
```
network not found
```

**해결 방법:**

```bash
# 네트워크 재생성
docker-compose down
docker network prune -f
docker-compose up -d

# 수동 생성
docker network create sogangcomputercluborg_default
```

## 데이터베이스 문제

### 연결 실패

**증상:**
```
could not connect to server
FATAL: password authentication failed
```

**해결 방법:**

1. PostgreSQL 상태 확인

```bash
# 컨테이너 상태
docker-compose ps postgres

# 로그
docker-compose logs postgres
```

2. 환경 변수 확인

```bash
# .env 파일 확인
cat .env | grep POSTGRES

# 컨테이너 내 환경 변수
docker-compose exec backend env | grep DATABASE
```

3. 네트워크 연결 테스트

```bash
# Ping 테스트
docker-compose exec backend ping postgres

# 포트 테스트
docker-compose exec backend nc -zv postgres 5432
```

4. 비밀번호 재설정

```sql
-- PostgreSQL 컨테이너에서
docker-compose exec postgres psql -U postgres

-- psql에서
ALTER USER memo_user WITH PASSWORD 'new_password';
```

### 데이터 손실 또는 불일치

**해결 방법:**

1. 백업에서 복구

```bash
# 최신 백업 찾기
ls -lth backups/

# 복구
./scripts/restore-database.sh backups/memo_app_backup_YYYYMMDD_HHMMSS.sql.gz
```

2. Sequence 수정

```bash
uv run python scripts/fix_sequence.py
```

### 성능 저하

**해결 방법:**

1. 통계 갱신

```sql
ANALYZE;
```

2. VACUUM 실행

```sql
VACUUM ANALYZE;
```

3. 인덱스 재구성

```sql
REINDEX TABLE memos;
```

## 네트워크 문제

### API 접근 불가

**증상:**
```bash
curl http://localhost:8000/health
# Connection refused 또는 timeout
```

**해결 방법:**

1. 서비스 상태 확인

```bash
docker-compose ps backend
```

2. 헬스 체크

```bash
# 컨테이너 내부에서
docker-compose exec backend curl localhost:8000/health
```

3. 네트워크 확인

```bash
# 네트워크 목록
docker network ls

# 네트워크 상세
docker network inspect sogangcomputercluborg_default
```

4. 방화벽 확인

```bash
# UFW 상태
sudo ufw status

# 포트 허용
sudo ufw allow 8000/tcp
```

### CORS 오류

**증상:**
브라우저 콘솔에 CORS 에러

**해결 방법:**

`app/main.py` 확인:

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000", "http://localhost:5173"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

### SSL 인증서 오류

**증상:**
```
certificate verify failed
```

**해결 방법:**

1. 인증서 확인

```bash
docker-compose exec certbot certbot certificates
```

2. 인증서 갱신

```bash
docker-compose exec certbot certbot renew
docker-compose restart nginx
```

## 배포 문제

### GitHub Actions 배포 실패

**증상:**
Deploy Production 워크플로우 실패

**해결 방법:**

1. Actions 로그 확인

```bash
# gh CLI로
gh run list --workflow=deploy-production.yml
gh run view <run-id> --log
```

2. SSH 연결 테스트

```bash
# 로컬에서
ssh -i ~/.ssh/key user@server "echo 'Connection OK'"
```

3. Secrets 확인

```bash
# Secret 목록
gh secret list

# 누락된 Secret 추가
gh secret set MISSING_SECRET
```

### 이미지 Pull 실패

**증상:**
```
Error response from daemon: pull access denied
```

**해결 방법:**

1. GHCR 로그인

```bash
echo $GITHUB_TOKEN | docker login ghcr.io -u YOUR_USERNAME --password-stdin
```

2. 이미지 권한 확인

Package settings에서 visibility 확인

3. 수동 Pull

```bash
docker pull ghcr.io/sogang-computer-club/sogangcomputerclub.org/backend:latest
```

### 배포 후 서비스 다운

**해결 방법:**

1. 즉시 롤백

```bash
# 서버에서
cd /opt/sogangcomputerclub.org

# 이전 커밋으로
git log --oneline -5
git checkout <previous-commit>

# 재배포
docker-compose -f docker-compose.prod.yml down
docker-compose -f docker-compose.prod.yml up -d
```

2. 로그 확인

```bash
docker-compose logs -f --tail=100
```

## 성능 문제

### 느린 응답 시간

**진단:**

1. API 응답 시간 측정

```bash
curl -w "@curl-format.txt" -o /dev/null -s http://localhost:8000/api/memos

# curl-format.txt:
# time_total: %{time_total}s
```

2. 데이터베이스 쿼리 분석

```sql
EXPLAIN ANALYZE SELECT * FROM memos WHERE created_at > NOW() - INTERVAL '7 days';
```

3. 리소스 사용량 확인

```bash
docker stats --no-stream
```

**해결 방법:**

1. 인덱스 추가

```sql
CREATE INDEX idx_memos_created_at ON memos(created_at);
```

2. 쿼리 최적화

```python
# SELECT 컬럼 명시
session.execute(select(Memo.id, Memo.title))  # 필요한 컬럼만

# 대신에
session.execute(select(Memo))  # 전체 컬럼
```

3. 연결 풀 증가

```python
# app/main.py
engine = create_async_engine(
    DATABASE_URL,
    pool_size=20,  # 기본값에서 증가
    max_overflow=10,
)
```

### 메모리 부족

**증상:**
```
Out of memory
```

**해결 방법:**

1. 메모리 사용량 확인

```bash
docker stats
free -h
```

2. 컨테이너 재시작

```bash
docker-compose restart
```

3. 메모리 제한 설정

```yaml
# docker-compose.yml
services:
  fastapi:
    mem_limit: 512m
    memswap_limit: 512m
```

## CI/CD 문제

### 테스트 실패

**해결 방법:**

1. 로컬에서 재현

```bash
# Backend
uv run pytest tests/ -v

# Frontend
cd frontend && npm run test
```

2. 특정 테스트만 실행

```bash
# 실패한 테스트만
uv run pytest tests/test_memos.py::test_create_memo -v
```

3. 환경 차이 확인

```bash
# Python 버전
python --version

# 패키지 버전
uv pip list
```

### 워크플로우 타임아웃

**해결 방법:**

`.github/workflows/xxx.yml`:

```yaml
jobs:
  test:
    timeout-minutes: 30  # 기본값 증가
```

### 캐시 문제

**해결 방법:**

워크플로우에서 캐시 무효화:

```bash
# gh CLI로 워크플로우 재실행
gh run rerun <run-id>
```

또는 `.github/workflows/xxx.yml`에서 캐시 키 변경:

```yaml
- uses: actions/cache@v3
  with:
    path: ~/.cache/uv
    key: ${{ runner.os }}-uv-v2-${{ hashFiles('pyproject.toml') }}  # v2로 변경
```

## 일반적인 명령어

### 서비스 재시작

```bash
# 전체
docker-compose restart

# 특정 서비스
docker-compose restart backend frontend

# 완전 재시작 (이미지 재빌드)
docker-compose down
docker-compose build
docker-compose up -d
```

### 로그 확인

```bash
# 실시간
docker-compose logs -f

# 최근 N줄
docker-compose logs --tail=100

# 특정 시간 이후
docker-compose logs --since 1h

# 에러만
docker-compose logs | grep -i error
```

### 상태 확인

```bash
# 컨테이너 상태
docker-compose ps

# 리소스 사용량
docker stats

# 디스크 사용량
docker system df

# 네트워크
docker network ls
```

## 도움 받기

### 문서 참조

- [README.md](https://github.com/Sogang-Computer-Club/sogangcomputerclub.org/blob/master/README.md)
- [CONTRIBUTING.md](https://github.com/Sogang-Computer-Club/sogangcomputerclub.org/blob/master/CONTRIBUTING.md)
- [MAINTAINER_GUIDE.md](https://github.com/Sogang-Computer-Club/sogangcomputerclub.org/blob/master/MAINTAINER_GUIDE.md)

### 로그 수집

문제를 보고할 때 다음 정보를 포함하세요:

```bash
# 시스템 정보
uname -a
docker --version
docker-compose --version

# 서비스 상태
docker-compose ps

# 로그 (최근 100줄)
docker-compose logs --tail=100 > logs.txt

# 환경 변수 (비밀번호 제외)
env | grep -v PASSWORD
```

### 이슈 생성

GitHub Issues에서:

1. 문제 제목을 명확하게 작성
2. 재현 방법 설명
3. 예상 동작 vs 실제 동작
4. 로그 및 스크린샷 첨부
5. 환경 정보 제공

## 다음 단계

- [Maintenance Guide](Maintenance-Guide) - 정기 유지보수
- [Database Management](Database-Management) - 데이터베이스 관리
- [Deployment Guide](Deployment-Guide) - 배포 가이드

## 참고 자료

- [Docker Troubleshooting](https://docs.docker.com/config/containers/logging/)
- [PostgreSQL FAQ](https://www.postgresql.org/docs/faq/)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
