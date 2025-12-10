# Security Management

보안 관리, Secrets 관리, 접근 제어 및 보안 모범 사례를 설명합니다.

## 목차

- [보안 원칙](#보안-원칙)
- [GitHub Secrets 관리](#github-secrets-관리)
- [환경 변수 보안](#환경-변수-보안)
- [접근 제어](#접근-제어)
- [보안 스캔](#보안-스캔)
- [취약점 대응](#취약점-대응)
- [보안 모범 사례](#보안-모범-사례)

## 보안 원칙

### 기본 원칙

1. **최소 권한 원칙**: 필요한 최소한의 권한만 부여
2. **심층 방어**: 여러 보안 계층 구축
3. **비밀 정보 분리**: 코드와 설정 분리
4. **정기 감사**: 주기적인 보안 점검
5. **빠른 대응**: 취약점 발견 시 즉시 조치

### 보안 책임

**관리자:**
- Secrets 관리
- 접근 권한 관리
- 보안 업데이트 적용
- 보안 스캔 결과 검토

**개발자:**
- 안전한 코딩 실천
- 의존성 업데이트
- 코드 리뷰 참여
- 보안 이슈 보고

## GitHub Secrets 관리

### Secrets 위치

`Repository Settings > Secrets and variables > Actions`

### 필수 Secrets

#### 데이터베이스

```
POSTGRES_USER=memo_user
POSTGRES_PASSWORD=<strong_password>
POSTGRES_DB=memo_app
DATABASE_URL=postgresql+asyncpg://user:pass@postgres:5432/db
```

**요구사항:**
- 최소 16자 이상
- 대소문자, 숫자, 특수문자 조합
- 기본값 사용 금지

#### 배포 서버

```
PROD_HOST=123.456.78.90 또는 sogangcomputerclub.org
PROD_USERNAME=ubuntu
PROD_SSH_KEY=<SSH Private Key 전체 내용>
PROD_SSH_PORT=22
PROD_DEPLOY_PATH=/opt/sogangcomputerclub.org
```

#### 모니터링

```
GRAFANA_ADMIN_PASSWORD=<secure_password>
```

### Secret 추가/수정

#### GitHub UI에서

1. Repository > Settings > Secrets and variables > Actions
2. `New repository secret` 클릭
3. Name과 Value 입력
4. `Add secret` 클릭

#### gh CLI로

```bash
# Secret 추가
gh secret set SECRET_NAME

# 파일에서
gh secret set SSH_KEY < ~/.ssh/id_rsa

# 값 직접 입력
echo "secret_value" | gh secret set SECRET_NAME
```

### Secret 로테이션

정기적으로 (최소 6개월마다) 비밀번호를 변경하세요:

#### 1. 데이터베이스 비밀번호 변경

```sql
-- PostgreSQL 컨테이너에서
ALTER USER memo_user WITH PASSWORD 'new_password';
```

```bash
# .env 파일 업데이트
nano .env
# POSTGRES_PASSWORD=new_password
# DATABASE_URL도 업데이트

# GitHub Secrets 업데이트
gh secret set POSTGRES_PASSWORD
gh secret set DATABASE_URL

# 서비스 재시작
docker-compose restart
```

#### 2. SSH 키 재생성

```bash
# 서버에서
ssh-keygen -t ed25519 -C "github-deploy-new" -f ~/.ssh/github_deploy_new

# Public key를 authorized_keys에 추가
cat ~/.ssh/github_deploy_new.pub >> ~/.ssh/authorized_keys

# Private key를 GitHub Secret으로
cat ~/.ssh/github_deploy_new | gh secret set PROD_SSH_KEY

# 테스트 후 이전 키 삭제
rm ~/.ssh/github_deploy
```

### Secret 보안

**절대 하지 말 것:**
- Secret을 코드에 하드코딩
- Secret을 Git에 커밋
- Secret을 로그에 출력
- Secret을 일반 텍스트로 저장

**권장 사항:**
- GitHub Secrets 사용
- 환경 변수로 주입
- 필요한 곳에서만 접근
- 정기적으로 로테이션

## 환경 변수 보안

### 로컬 개발

`.env` 파일 사용:

```bash
# .env 파일 생성
cp .env.example .env

# 편집
nano .env
```

**중요**: `.env` 파일은 `.gitignore`에 포함되어 있어 Git에 커밋되지 않습니다.

### 프로덕션

GitHub Secrets에서 환경 변수를 주입합니다.

`docker-compose.prod.yml`:

```yaml
services:
  fastapi:
    environment:
      DATABASE_URL: ${DATABASE_URL}
      REDIS_URL: ${REDIS_URL}
```

배포 시 Secrets가 자동으로 주입됩니다.

### 환경 변수 검증

```bash
# 로컬에서
docker-compose exec fastapi env | grep -E '^(DATABASE_URL|POSTGRES_)'

# 비밀번호는 표시하지 않기
docker-compose exec fastapi env | grep DATABASE_URL | sed 's/:[^@]*@/:***@/'
```

## 접근 제어

### GitHub 레포지토리

#### 권한 레벨

- **Admin**: 전체 제어 (설정 변경 가능)
- **Maintain**: 레포지토리 관리 (설정 제외)
- **Write**: 코드 푸시 가능
- **Triage**: 이슈/PR 관리
- **Read**: 읽기 전용

#### 브랜치 보호

`master` 브랜치 보호 규칙:

1. Settings > Branches > Add rule
2. Branch name pattern: `master`
3. 설정:
   - Require pull request before merging
   - Require approvals: 1
   - Require status checks to pass
   - Require branches to be up to date
   - Do not allow bypassing the above settings

### 서버 접근

#### SSH 키 기반 인증

비밀번호 인증 비활성화:

```bash
# /etc/ssh/sshd_config 편집
sudo nano /etc/ssh/sshd_config

# 다음 설정 확인
PasswordAuthentication no
PubkeyAuthentication yes
PermitRootLogin no

# SSH 재시작
sudo systemctl restart sshd
```

#### 방화벽 설정

```bash
# UFW 활성화
sudo ufw enable

# 필수 포트만 허용
sudo ufw allow 22/tcp   # SSH
sudo ufw allow 80/tcp   # HTTP
sudo ufw allow 443/tcp  # HTTPS

# 상태 확인
sudo ufw status
```

### Docker 보안

#### 컨테이너 격리

```yaml
# docker-compose.yml
services:
  postgres:
    networks:
      - backend
    # 외부 접근 차단 (포트 노출 안함)
 
  fastapi:
    networks:
      - backend
      - frontend
```

#### 비root 사용자

```dockerfile
# Dockerfile
RUN adduser --disabled-password --gecos '' appuser
USER appuser
```

## 보안 스캔

### 자동 스캔

GitHub Actions가 자동으로 실행:

1. **Trivy**: 파일시스템, 설정, 이미지 스캔
2. **CodeQL**: 코드 보안 분석
3. **TruffleHog**: Secret 누출 탐지
4. **Dependency Review**: 의존성 취약점

### 수동 스캔

#### Trivy

```bash
# 파일시스템 스캔
docker run --rm -v $(pwd):/workspace aquasec/trivy fs /workspace

# Docker 이미지 스캔
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image sogangcomputerclub/backend:latest

# CRITICAL만
trivy image --severity CRITICAL sogangcomputerclub/backend:latest
```

#### npm audit

```bash
cd frontend

# 취약점 확인
npm audit

# 심각도별
npm audit --audit-level=moderate

# 자동 수정
npm audit fix
```

#### pip vulnerabilities

```bash
# Safety 사용
uv run pip install safety
uv run safety check

# 또는
uv pip check
```

### 스캔 결과 확인

GitHub UI:
- `Security` 탭
- `Dependabot alerts`
- `Code scanning alerts`
- `Secret scanning alerts`

## 취약점 대응

### 취약점 발견 시

1. **평가**
   - 심각도 확인 (CRITICAL, HIGH, MEDIUM, LOW)
   - 영향 범위 파악
   - 악용 가능성 검토

2. **우선순위 결정**
   - CRITICAL: 즉시 대응 (24시간 이내)
   - HIGH: 긴급 대응 (1주일 이내)
   - MEDIUM: 계획된 대응 (1개월 이내)
   - LOW: 일반 유지보수 주기

3. **조치**
   - 패치 적용
   - 업데이트 배포
   - 영향 받은 시스템 확인

4. **검증**
   - 취약점 해결 확인
   - 회귀 테스트
   - 재스캔

### Dependabot

자동 의존성 업데이트:

`.github/dependabot.yml`:

```yaml
version: 2
updates:
  - package-ecosystem: "pip"
    directory: "/"
    schedule:
      interval: "weekly"
  
  - package-ecosystem: "npm"
    directory: "/frontend"
    schedule:
      interval: "weekly"
```

Dependabot PR 검토 및 병합.

### 보안 이슈 보고

**외부에서 취약점을 발견한 경우:**

1. `SECURITY.md` 참조
2. 비공개 채널로 보고
3. 세부사항 제공:
   - 취약점 설명
   - 재현 방법
   - 영향 범위
   - 제안 해결책

## 보안 모범 사례

### 코드 보안

#### 입력 검증

```python
# FastAPI에서
from pydantic import BaseModel, validator

class MemoCreate(BaseModel):
    title: str
    content: str
    
    @validator('title')
    def title_must_not_be_empty(cls, v):
        if not v.strip():
            raise ValueError('Title cannot be empty')
        return v
```

#### SQL Injection 방지

```python
# SQLAlchemy ORM 사용 (권장)
memos = await session.execute(
    select(Memo).where(Memo.id == memo_id)
)

# 절대 사용하지 말 것
# query = f"SELECT * FROM memos WHERE id = {user_input}"
```

#### XSS 방지

```javascript
// Svelte는 기본적으로 escape
<p>{userInput}</p>  // 안전

// HTML 직접 삽입 시 주의
<p>{@html sanitizedHtml}</p>  // sanitize 필수
```

### 네트워크 보안

#### HTTPS 강제

Nginx 설정:

```nginx
server {
    listen 80;
    server_name sogangcomputerclub.org;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    server_name sogangcomputerclub.org;
    # SSL 설정...
}
```

#### CORS 설정

```python
# FastAPI main.py
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://sogangcomputerclub.org"],
    allow_credentials=True,
    allow_methods=["GET", "POST"],
    allow_headers=["*"],
)
```

### 데이터 보안

#### 비밀번호 해싱

```python
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

# 해싱
hashed = pwd_context.hash("password")

# 검증
pwd_context.verify("password", hashed)
```

#### 민감 데이터 로깅 금지

```python
import logging

logger = logging.getLogger(__name__)

# 비밀번호 로깅 금지
logger.info(f"User login: {username}")  # OK
logger.info(f"Password: {password}")     # 절대 금지!
```

## 보안 체크리스트

### 일일

- [ ] 보안 알림 확인
- [ ] 로그에서 의심스러운 활동 검토

### 주간

- [ ] Dependabot PR 검토
- [ ] 보안 스캔 결과 확인
- [ ] 접근 로그 분석

### 월간

- [ ] 의존성 업데이트
- [ ] Secret 로테이션
- [ ] 보안 정책 검토
- [ ] 백업 무결성 검증

### 분기별

- [ ] 전체 보안 감사
- [ ] 침투 테스트 (선택)
- [ ] 보안 교육
- [ ] 재해 복구 훈련

## 다음 단계

- [GitHub Actions Workflows](GitHub-Actions-Workflows) - CI/CD 보안
- [Deployment Guide](Deployment-Guide) - 안전한 배포
- [Troubleshooting](Troubleshooting) - 보안 사고 대응

## 참고 자료

- [SECURITY.md](https://github.com/Sogang-Computer-Club/sogangcomputerclub.org/blob/master/SECURITY.md)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [GitHub Security Best Practices](https://docs.github.com/en/code-security)
