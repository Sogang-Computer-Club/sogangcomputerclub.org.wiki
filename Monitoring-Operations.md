# Monitoring Operations

시스템 모니터링, 로그 관리, 성능 추적 방법을 설명합니다.

## 목차

- [모니터링 스택 개요](#모니터링-스택-개요)
- [Prometheus 설정](#prometheus-설정)
- [Grafana 대시보드](#grafana-대시보드)
- [로그 관리](#로그-관리)
- [메트릭 수집](#메트릭-수집)
- [알림 설정](#알림-설정)
- [성능 모니터링](#성능-모니터링)

## 모니터링 스택 개요

### 아키텍처

```
FastAPI App (/metrics) -> Prometheus (수집) -> Grafana (시각화) -> 사용자 대시보드
```

### 구성 요소

- **Prometheus**: 메트릭 수집 및 저장
- **Grafana**: 메트릭 시각화 및 대시보드
- **FastAPI Instrumentation**: 애플리케이션 메트릭 노출

### 서비스 및 포트

| 서비스 | 호스트 포트 | 컨테이너 포트 | 용도 |
|--------|------------|--------------|------|
| Prometheus | 9090 | 9090 | 메트릭 수집 및 쿼리 |
| Grafana | 3001 | 3000 | 대시보드 및 시각화 |
| FastAPI | 8000 | 8000 | 애플리케이션 및 메트릭 |
| PostgreSQL | 5432 | 5432 | 데이터베이스 |
| Redis | 6381 | 6379 | 캐시 |

## Prometheus 설정

### 접속

- **URL**: http://localhost:9090 (로컬)
- **프로덕션**: http://sogangcomputerclub.org:9090

### 설정 파일

`prometheus.yml`:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'backend'
    scrape_interval: 5s
    static_configs:
      - targets: ['backend:8000']
    metrics_path: '/metrics'
```

### Targets 확인

Prometheus UI에서:
1. `Status` > `Targets` 이동
2. 모든 타겟이 `UP` 상태인지 확인

```bash
# 커맨드라인에서 확인
curl http://localhost:9090/api/v1/targets | jq '.data.activeTargets[] | {job:.labels.job, health:.health}'
```

### 유용한 쿼리

```promql
# 초당 요청 수
rate(fastapi_requests_total[5m])

# 95번째 백분위수 응답 시간
histogram_quantile(0.95, rate(fastapi_request_duration_seconds_bucket[5m]))

# 에러율
rate(fastapi_requests_total{status_code=~"5.."}[5m])

# 활성 연결 수
fastapi_active_connections

# 메모 총 개수
memo_total
```

## Grafana 대시보드

### 접속 및 로그인

- **URL**: http://localhost:3001 (로컬)
- **프로덕션**: http://sogangcomputerclub.org:3001
- **기본 자격증명**: `admin` / `admin`

**보안 주의**: 프로덕션 환경에서는 반드시 비밀번호를 변경하세요.

### 비밀번호 변경

```bash
# .env 파일에서
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=your_secure_password

# 또는 Grafana UI에서
# Configuration > Admin > Change Password
```

### 데이터 소스 설정

사전 구성된 Prometheus 데이터 소스가 있습니다.

**경로**: `grafana/provisioning/datasources/prometheus.yml`

수동 추가가 필요한 경우:
1. `Configuration` > `Data Sources` > `Add data source`
2. `Prometheus` 선택
3. URL: `http://prometheus:9090`
4. `Save & Test`

### 사전 구성된 대시보드

**FastAPI Application Metrics** 대시보드:

**패널:**
1. **Request Rate**: 시간별 초당 요청 수
2. **Request Duration**: p95 및 p50 지연 시간
3. **Total Requests per Second**: 현재 RPS
4. **Response Status Codes**: 상태 코드별 분포
5. **Requests by Endpoint**: 엔드포인트별 트래픽

**대시보드 경로**: `grafana/provisioning/dashboards/fastapi-dashboard.json`

### 대시보드 가져오기

추가 대시보드가 필요한 경우:

1. `+` > `Import`
2. Grafana.com 대시보드 ID 입력 또는 JSON 업로드
3. 데이터 소스 선택
4. `Load`

**추천 대시보드:**
- Docker Container Metrics: 893
- Node Exporter Full: 1860
- PostgreSQL Database: 9628

## 로그 관리

### Docker Compose 로그

#### 전체 로그 확인

```bash
# 모든 서비스 로그
docker-compose logs -f

# 특정 서비스만
docker-compose logs -f backend
docker-compose logs -f frontend
docker-compose logs -f nginx

# 최근 N줄만 보기
docker-compose logs --tail=100 backend

# 타임스탬프 포함
docker-compose logs -t backend
```

#### 로그 필터링

```bash
# 에러만 검색
docker-compose logs backend | grep -i error

# 특정 시간대
docker-compose logs --since 2024-01-01T00:00:00 backend

# 최근 1시간
docker-compose logs --since 1h backend
```

### 로그 레벨 설정

#### Backend (FastAPI)

`app/main.py`:

```python
import logging

logging.basicConfig(
    level=logging.INFO,  # DEBUG, INFO, WARNING, ERROR, CRITICAL
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
```

환경 변수로 설정:

```bash
# .env 파일
LOG_LEVEL=INFO
```

#### Frontend (SvelteKit)

개발 모드에서는 자동으로 상세 로그가 출력됩니다.

프로덕션 로그는 Docker Compose로 확인:

```bash
docker-compose logs -f frontend
```

### 로그 저장

로그를 파일로 저장:

```bash
# 모든 로그를 파일로
docker-compose logs > logs/all-services.log

# 특정 서비스만
docker-compose logs backend > logs/backend-$(date +%Y%m%d).log

# 실시간 로그를 파일에 추가
docker-compose logs -f backend >> logs/backend.log
```

### 로그 로테이션

Docker는 자동으로 로그 로테이션을 수행합니다.

`docker-compose.yml`에서 설정:

```yaml
services:
  fastapi:
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

## 메트릭 수집

### 사용 가능한 메트릭

#### 애플리케이션 메트릭

**FastAPI:**
- `fastapi_requests_total`: 총 요청 카운터 (method, endpoint, status_code)
- `fastapi_request_duration_seconds`: 요청 지속 시간 히스토그램
- `memo_total`: 데이터베이스의 총 메모 수
- `fastapi_active_connections`: 활성 데이터베이스 연결

**Python 런타임:**
- `python_gc_*`: 가비지 컬렉션 통계
- `process_*`: 프로세스 메모리, CPU 사용량

### 메트릭 엔드포인트

```bash
# FastAPI 메트릭
curl http://localhost:8000/metrics

# Prometheus 자체 메트릭
curl http://localhost:9090/metrics
```

### 커스텀 메트릭 추가

`app/main.py`에서:

```python
from prometheus_client import Counter, Histogram, Gauge

# Counter 정의
user_login_total = Counter(
    'user_login_total',
    'Total user logins',
    ['method', 'status']
)

# 사용
user_login_total.labels(method='password', status='success').inc()

# Gauge 정의
active_users = Gauge('active_users', 'Number of active users')
active_users.set(42)

# Histogram 정의
request_duration = Histogram(
    'request_duration_seconds',
    'Request duration in seconds',
    buckets=(0.1, 0.5, 1.0, 2.0, 5.0)
)

# 사용
with request_duration.time():
    # 작업 수행
    pass
```

메트릭은 `/metrics` 엔드포인트에 자동으로 노출됩니다.

## 알림 설정

### Prometheus Alertmanager (고급)

향후 구현 예정. 현재는 Grafana 알림을 사용합니다.

### Grafana 알림

#### 알림 채널 설정

1. `Alerting` > `Notification channels` > `New channel`
2. 채널 유형 선택 (Email, Slack, Webhook 등)
3. 설정 입력 및 테스트
4. `Save`

#### 알림 규칙 생성

대시보드 패널에서:

1. 패널 편집
2. `Alert` 탭
3. `Create Alert` 클릭
4. 조건 설정:
   - `WHEN`: 쿼리 결과가
   - `IS ABOVE`: 임계값 초과 시
   - `FOR`: 지속 시간
5. 알림 채널 선택
6. 메시지 작성
7. `Save`

**예시 알림:**

```
Name: High Error Rate
Condition: WHEN avg() OF query(A, 5m, now) IS ABOVE 10
Message: Error rate is above 10 per second!
Send to: Slack Channel
```

## 성능 모니터링

### 시스템 리소스

#### CPU 및 메모리

```bash
# Docker 컨테이너 리소스 사용량
docker stats

# 특정 컨테이너만
docker stats sgcc-backend sgcc-frontend

# 한 번만 출력
docker stats --no-stream
```

#### 디스크 사용량

```bash
# 전체 시스템
df -h

# Docker 디스크 사용량
docker system df

# 상세 정보
docker system df -v
```

### 데이터베이스 성능

#### PostgreSQL

```bash
# 느린 쿼리 로그 확인
docker-compose exec postgres psql -U memo_user -d memo_app

# psql에서
SELECT * FROM pg_stat_statements 
ORDER BY total_exec_time DESC 
LIMIT 10;

# 연결 수
SELECT count(*) FROM pg_stat_activity;

# 데이터베이스 크기
SELECT pg_size_pretty(pg_database_size('memo_app'));
```

#### Redis

```bash
# Redis 통계
docker-compose exec redis redis-cli INFO

# 메모리 사용량
docker-compose exec redis redis-cli INFO memory

# 키 개수
docker-compose exec redis redis-cli DBSIZE
```

### 애플리케이션 성능

#### 응답 시간 측정

```bash
# curl로 측정
curl -w "@curl-format.txt" -o /dev/null -s https://sogangcomputerclub.org/health

# curl-format.txt 내용:
# time_total: %{time_total}s
```

#### 부하 테스트

Locust 사용:

```bash
# 웹 UI 모드
uv run locust -f tests/load/locustfile.py --host=http://localhost:8000 --web-host=0.0.0.0

# Headless 모드
uv run locust -f tests/load/locustfile.py --host=http://localhost:8000 \
  --users 100 --spawn-rate 10 --run-time 1m --headless
```

## 헬스 체크

### 서비스 상태 확인

```bash
# FastAPI
curl http://localhost:8000/health
# 응답: {"status":"healthy"}

# Prometheus
curl http://localhost:9090/-/healthy
# 응답: Prometheus is Healthy.

# Grafana
curl http://localhost:3001/api/health
# 응답: {"commit":"...","database":"ok","version":"..."}

# Redis
docker-compose exec redis redis-cli PING
# 응답: PONG
```

### 자동 헬스 체크

Docker Compose는 헬스 체크를 자동으로 수행합니다.

`docker-compose.yml`:

```yaml
services:
  fastapi:
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

상태 확인:

```bash
docker-compose ps
# HEALTHCHECK 컬럼에서 상태 확인
```

## 데이터 백업

### Prometheus 데이터

```bash
# 볼륨 백업
docker run --rm \
  -v sogangcomputercluborg_prometheus_data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/prometheus-backup.tar.gz /data
```

### Grafana 대시보드

```bash
# 볼륨 백업
docker run --rm \
  -v sogangcomputercluborg_grafana_data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/grafana-backup.tar.gz /data
```

## 향후 개선 사항

추가 가능한 익스포터:

- **Redis Exporter**: Redis 메트릭 수집
- **Postgres Exporter**: PostgreSQL 메트릭 수집
- **Nginx Exporter**: Nginx 메트릭 수집
- **Node Exporter**: 호스트 시스템 메트릭 수집

이들은 `prometheus.yml`에 사전 구성되어 있지만 아직 배포되지 않았습니다.

## 문제 해결

### Grafana에서 데이터가 보이지 않음

```bash
# 1. Prometheus 타겟 확인
curl http://localhost:9090/api/v1/targets

# 2. Prometheus에 데이터 있는지 확인
curl 'http://localhost:9090/api/v1/query?query=up'

# 3. Grafana 데이터 소스 테스트
# Grafana UI > Configuration > Data Sources > Test
```

### Prometheus가 메트릭을 수집하지 못함

```bash
# FastAPI 메트릭 엔드포인트 확인
curl http://localhost:8000/metrics

# 네트워크 연결 확인
docker-compose exec prometheus wget -O- http://backend:8000/metrics
```

## 다음 단계

- [Maintenance Guide](Maintenance-Guide) - 정기 유지보수
- [Deployment Guide](Deployment-Guide) - 배포 관련 모니터링
- [Troubleshooting](Troubleshooting) - 문제 해결

## 참고 자료

- [MONITORING.md](https://github.com/Sogang-Computer-Club/sogangcomputerclub.org/blob/master/MONITORING.md)
- [Prometheus 공식 문서](https://prometheus.io/docs/)
- [Grafana 공식 문서](https://grafana.com/docs/)
