# Database Management

데이터베이스 관리, 백업, 복구 및 유지보수 방법을 설명합니다.

## 목차

- [데이터베이스 개요](#데이터베이스-개요)
- [데이터베이스 접속](#데이터베이스-접속)
- [백업 및 복구](#백업-및-복구)
- [데이터베이스 마이그레이션](#데이터베이스-마이그레이션)
- [일반 작업](#일반-작업)
- [성능 최적화](#성능-최적화)
- [문제 해결](#문제-해결)

## 데이터베이스 개요

### 사용 중인 데이터베이스

- **DBMS**: PostgreSQL
- **버전**: 최신 안정 버전
- **포트**: 5432 (컨테이너), 5433 (호스트)
- **데이터베이스명**: `memo_app`
- **사용자명**: `memo_user` (기본값)

### 데이터 모델

주요 테이블:
- `memos`: 메모 데이터 저장
- 기타 애플리케이션 테이블

SQLAlchemy ORM을 사용하여 스키마 관리.

## 데이터베이스 접속

### Docker Compose 환경에서 접속

```bash
# psql 실행
docker-compose exec postgres psql -U memo_user -d memo_app

# 또는 비밀번호 포함
docker-compose exec -e PGPASSWORD=your_password postgres psql -U memo_user -d memo_app
```

### 프로덕션 환경에서 접속

```bash
# 서버에 SSH 접속 후
cd /opt/sogangcomputerclub.org
docker-compose -f docker-compose.prod.yml exec postgres psql -U memo_user -d memo_app
```

### 외부 클라이언트에서 접속

로컬 개발 환경:

```bash
# psql 설치 후
psql -h localhost -p 5433 -U memo_user -d memo_app

# 또는 GUI 도구 사용
# - pgAdmin: https://www.pgadmin.org/
# - DBeaver: https://dbeaver.io/
# - TablePlus: https://tableplus.com/
```

연결 정보:
- Host: `localhost` (또는 서버 IP)
- Port: `5433` (Docker Compose 사용 시) 또는 `5432` (직접 실행 시)
- Database: `memo_app`
- Username: `memo_user`
- Password: `.env` 파일의 `POSTGRES_PASSWORD`

## 백업 및 복구

### 자동 백업 설정

프로젝트에는 자동 백업 스크립트가 포함되어 있습니다.

#### Cron 설정

```bash
# crontab 편집
crontab -e

# 매일 새벽 3시에 백업
0 3 * * * cd /opt/sogangcomputerclub.org && ./scripts/backup-database.sh >> ./backups/backup.log 2>&1
```

#### 백업 로그 확인

```bash
tail -f ./backups/backup.log
```

### 수동 백업

#### 백업 스크립트 사용

```bash
# 프로젝트 루트에서
./scripts/backup-database.sh
```

**스크립트 동작:**
1. 현재 시간으로 타임스탬프 생성
2. `pg_dump`로 데이터베이스 덤프
3. gzip으로 압축
4. `backups/` 디렉토리에 저장
5. 최근 30개 백업만 유지 (오래된 것은 자동 삭제)

**백업 파일 형식:**
```
backups/memo_app_backup_YYYYMMDD_HHMMSS.sql.gz
```

#### 수동 pg_dump

```bash
# 압축 없이
docker exec -e PGPASSWORD=your_password sogangcomputercluborg-postgres-1 \
  pg_dump -U memo_user memo_app > backup.sql

# 압축 포함
docker exec -e PGPASSWORD=your_password sogangcomputercluborg-postgres-1 \
  pg_dump -U memo_user memo_app | gzip > backup.sql.gz

# 커스텀 포맷 (더 빠르고 유연)
docker exec -e PGPASSWORD=your_password sogangcomputercluborg-postgres-1 \
  pg_dump -U memo_user -Fc memo_app > backup.dump
```

### 백업 확인

```bash
# 백업 파일 목록
ls -lh backups/

# 백업 파일 내용 미리보기 (압축된 경우)
zcat backups/memo_app_backup_20250101_030000.sql.gz | head -n 50
```

### 데이터베이스 복구

#### 복구 스크립트 사용

```bash
# 사용 가능한 백업 확인
./scripts/restore-database.sh

# 특정 백업으로 복구
./scripts/restore-database.sh backups/memo_app_backup_20250101_030000.sql.gz
```

**경고 메시지:**
```
WARNING: This will replace all data in the memo_app database!
Are you sure you want to continue? (yes/no):
```

`yes` 입력 후 진행.

#### 수동 복구

```bash
# .sql 파일 복구
cat backup.sql | docker exec -i -e PGPASSWORD=your_password \
  sogangcomputercluborg-postgres-1 psql -U memo_user -d memo_app

# .sql.gz 파일 복구
zcat backup.sql.gz | docker exec -i -e PGPASSWORD=your_password \
  sogangcomputercluborg-postgres-1 psql -U memo_user -d memo_app

# 커스텀 포맷 복구
docker exec -i sogangcomputercluborg-postgres-1 \
  pg_restore -U memo_user -d memo_app -v backup.dump
```

### 백업 전략

**권장 백업 주기:**
- 일일 백업: 매일 새벽 3시
- 주간 백업: 매주 일요일 보관
- 월간 백업: 매월 1일 장기 보관

**백업 보관 기간:**
- 일일 백업: 30일
- 주간 백업: 3개월
- 월간 백업: 1년

## 데이터베이스 마이그레이션

### 스키마 변경

SQLAlchemy 모델을 변경한 후:

```bash
# 개발 환경
uv run alembic revision --autogenerate -m "Add new column"
uv run alembic upgrade head

# 또는 스크립트 사용
uv run python scripts/migrate_db.py
```

### 마이그레이션 스크립트

`scripts/migrate_db.py` 참조:

```python
# 마이그레이션 실행
uv run python scripts/migrate_db.py
```

### 프로덕션 마이그레이션

**주의사항:**
1. 항상 백업 먼저!
2. 점검 시간대에 진행
3. 테스트 환경에서 먼저 검증

```bash
# 1. 백업
./scripts/backup-database.sh

# 2. 서비스 중지 (필요시)
docker-compose -f docker-compose.prod.yml stop backend

# 3. 마이그레이션 실행
docker-compose -f docker-compose.prod.yml exec backend \
  uv run alembic upgrade head

# 4. 서비스 재시작
docker-compose -f docker-compose.prod.yml start backend
```

## 일반 작업

### 테이블 조회

```sql
-- psql에서
\dt                    -- 테이블 목록
\d memos              -- 테이블 구조
\du                   -- 사용자 목록
\l                    -- 데이터베이스 목록
```

### 데이터 조회

```sql
-- 메모 개수
SELECT COUNT(*) FROM memos;

-- 최근 메모 10개
SELECT id, title, created_at FROM memos 
ORDER BY created_at DESC 
LIMIT 10;

-- 데이터베이스 크기
SELECT pg_size_pretty(pg_database_size('memo_app'));

-- 테이블별 크기
SELECT 
  relname AS table_name,
  pg_size_pretty(pg_total_relation_size(relid)) AS size
FROM pg_catalog.pg_statio_user_tables
ORDER BY pg_total_relation_size(relid) DESC;
```

### 사용자 관리

```sql
-- 사용자 목록
\du

-- 새 사용자 생성
CREATE USER new_user WITH PASSWORD 'password';

-- 권한 부여
GRANT ALL PRIVILEGES ON DATABASE memo_app TO new_user;
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO new_user;

-- 읽기 전용 사용자
GRANT CONNECT ON DATABASE memo_app TO readonly_user;
GRANT USAGE ON SCHEMA public TO readonly_user;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO readonly_user;
```

### 데이터 정리

```sql
-- 오래된 데이터 삭제 (예: 1년 이상)
DELETE FROM memos WHERE created_at < NOW() - INTERVAL '1 year';

-- VACUUM (디스크 공간 회수)
VACUUM FULL memos;

-- ANALYZE (통계 업데이트)
ANALYZE memos;
```

## 성능 최적화

### 인덱스 관리

```sql
-- 인덱스 목록
SELECT * FROM pg_indexes WHERE tablename = 'memos';

-- 인덱스 생성
CREATE INDEX idx_memos_created_at ON memos(created_at);
CREATE INDEX idx_memos_user_id ON memos(user_id);

-- 인덱스 삭제
DROP INDEX idx_memos_created_at;
```

### 쿼리 성능 분석

```sql
-- EXPLAIN 사용
EXPLAIN ANALYZE SELECT * FROM memos WHERE created_at > '2024-01-01';

-- 느린 쿼리 찾기 (pg_stat_statements 확장 필요)
SELECT 
  query,
  calls,
  total_exec_time,
  mean_exec_time,
  max_exec_time
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 10;
```

### 연결 풀 설정

SQLAlchemy 엔진 설정 (`app/main.py`):

```python
from sqlalchemy.ext.asyncio import create_async_engine

engine = create_async_engine(
    DATABASE_URL,
    pool_size=20,           # 기본 연결 수
    max_overflow=10,        # 추가 가능한 연결 수
    pool_pre_ping=True,     # 연결 유효성 검사
    pool_recycle=3600,      # 1시간마다 연결 재생성
)
```

### 연결 수 모니터링

```sql
-- 현재 연결 수
SELECT count(*) FROM pg_stat_activity;

-- 연결 상태별 개수
SELECT state, count(*) 
FROM pg_stat_activity 
GROUP BY state;

-- 유휴 연결 확인
SELECT pid, usename, application_name, state, state_change
FROM pg_stat_activity
WHERE state = 'idle';
```

## 문제 해결

### 연결 실패

```bash
# 컨테이너 상태 확인
docker-compose ps postgres

# PostgreSQL 로그 확인
docker-compose logs postgres

# 네트워크 연결 테스트
docker-compose exec backend ping postgres
docker-compose exec backend nc -zv postgres 5432
```

### 디스크 공간 부족

```sql
-- 데이터베이스 크기 확인
SELECT pg_size_pretty(pg_database_size('memo_app'));

-- 큰 테이블 찾기
SELECT 
  schemaname,
  tablename,
  pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
FROM pg_tables
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC
LIMIT 10;

-- VACUUM으로 공간 회수
VACUUM FULL;
```

### 성능 저하

```sql
-- 캐시 히트율 확인 (높을수록 좋음)
SELECT 
  sum(heap_blks_read) as heap_read,
  sum(heap_blks_hit) as heap_hit,
  sum(heap_blks_hit) / (sum(heap_blks_hit) + sum(heap_blks_read)) as ratio
FROM pg_statio_user_tables;

-- 통계 갱신
ANALYZE;

-- 인덱스 재구성
REINDEX TABLE memos;
```

### Lock 문제

```sql
-- Lock 확인
SELECT * FROM pg_locks WHERE NOT granted;

-- Blocking 쿼리 찾기
SELECT 
  pid,
  usename,
  pg_blocking_pids(pid) as blocked_by,
  query
FROM pg_stat_activity
WHERE cardinality(pg_blocking_pids(pid)) > 0;

-- 프로세스 종료 (주의!)
SELECT pg_terminate_backend(pid);
```

### 데이터 불일치

```bash
# Sequence 수정 스크립트
uv run python scripts/fix_sequence.py

# 또는 수동으로
docker-compose exec postgres psql -U memo_user -d memo_app
```

```sql
-- Sequence 현재 값 확인
SELECT last_value FROM memos_id_seq;

-- Sequence 재설정
SELECT setval('memos_id_seq', (SELECT MAX(id) FROM memos));
```

## 보안

### 비밀번호 변경

```sql
-- psql에서
ALTER USER memo_user WITH PASSWORD 'new_secure_password';
```

**주의**: `.env` 파일과 `DATABASE_URL`도 함께 업데이트해야 합니다.

### 접근 제어

PostgreSQL은 기본적으로 컨테이너 내부에서만 접근 가능합니다.

외부 접근이 필요한 경우 방화벽 규칙 추가:

```bash
# UFW 사용 시
sudo ufw allow from trusted_ip to any port 5432
```

## 다음 단계

- [Maintenance Guide](Maintenance-Guide) - 정기 유지보수 전체 절차
- [Monitoring Operations](Monitoring-Operations) - 데이터베이스 모니터링
- [Troubleshooting](Troubleshooting) - 데이터베이스 문제 해결

## 참고 자료

- [PostgreSQL 공식 문서](https://www.postgresql.org/docs/)
- [SQLAlchemy 문서](https://docs.sqlalchemy.org/)
- [Alembic 문서](https://alembic.sqlalchemy.org/)
