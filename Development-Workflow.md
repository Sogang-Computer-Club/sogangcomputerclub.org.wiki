# Development Workflow

개발 워크플로우, 브랜치 전략, 테스트, 코드 리뷰 프로세스를 설명합니다.

## 목차

- [브랜치 전략](#브랜치-전략)
- [로컬 개발](#로컬-개발)
- [테스트](#테스트)
- [커밋 가이드라인](#커밋-가이드라인)
- [Pull Request 프로세스](#pull-request-프로세스)
- [코드 리뷰](#코드-리뷰)

## 브랜치 전략

이 프로젝트는 **GitHub Flow**를 사용합니다.

### 메인 브랜치

- `master`: 프로덕션 배포 브랜치
  - 항상 배포 가능한 상태 유지
  - 직접 푸시 금지, PR을 통해서만 병합
  - `master`에 푸시 시 자동으로 프로덕션 배포

### 작업 브랜치

새로운 작업은 항상 `master`에서 브랜치를 생성합니다.

#### 브랜치 명명 규칙

```
<type>/<description>
```

**타입:**
- `feature/` - 새로운 기능 개발
- `bugfix/` 또는 `fix/` - 버그 수정
- `hotfix/` - 긴급 프로덕션 수정
- `docs/` - 문서 변경
- `refactor/` - 코드 리팩토링
- `test/` - 테스트 추가/수정
- `chore/` - 빌드, 설정 등 유지보수

**예시:**
```bash
feature/user-authentication
bugfix/memo-save-error
hotfix/critical-security-patch
docs/update-api-documentation
refactor/database-queries
test/add-integration-tests
chore/update-dependencies
```

### 브랜치 생성 및 작업

```bash
# 최신 master로 동기화
git checkout master
git pull origin master

# 새 브랜치 생성
git checkout -b feature/your-feature-name

# 작업 후 커밋
git add .
git commit -m "feat: add user authentication"

# 원격 저장소에 푸시
git push origin feature/your-feature-name
```

## 로컬 개발

### Backend 개발

#### 개발 서버 실행

```bash
# uv를 사용한 실행 (권장)
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# 가상환경 활성화 후 실행
source .venv/bin/activate
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

**옵션 설명:**
- `--reload`: 코드 변경 시 자동 재시작
- `--host 0.0.0.0`: 모든 인터페이스에서 접근 가능
- `--port 8000`: 포트 지정

#### API 문서 확인

개발 서버 실행 후:
- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc

#### 코드 스타일 검사

```bash
# Ruff로 린팅 (자동 설치됨)
uv run ruff check .

# 자동 수정
uv run ruff check --fix .
```

### Frontend 개발

#### 개발 서버 실행

```bash
cd frontend

# 개발 서버 시작
npm run dev

# 특정 포트로 실행
npm run dev -- --port 5174
```

접속: http://localhost:5173

**자동 프록시 설정:**
- API 요청은 자동으로 `http://localhost:8000`으로 프록시됨
- `vite.config.ts`에서 설정 확인 가능

#### 타입 체크

```bash
# Svelte 컴포넌트 타입 체크
npm run check

# TypeScript 타입 체크 (watch 모드)
npm run check:watch
```

#### 빌드 테스트

```bash
# 프로덕션 빌드
npm run build

# 빌드된 앱 미리보기
npm run preview
```

### Docker Compose 사용

전체 스택을 프로덕션과 유사하게 실행:

```bash
# 전체 서비스 시작
docker-compose up -d

# 특정 서비스만 재시작
docker-compose restart backend
docker-compose restart frontend

# 로그 실시간 확인
docker-compose logs -f backend
docker-compose logs -f frontend

# 서비스 중지
docker-compose down
```

## 테스트

### Backend 테스트

#### 단위 테스트

```bash
# 모든 테스트 실행
uv run pytest tests/ -v

# 특정 파일만 테스트
uv run pytest tests/test_memos.py -v

# 특정 테스트 함수만 실행
uv run pytest tests/test_memos.py::test_create_memo -v

# 커버리지 측정
uv run pytest tests/ --cov=app --cov-report=html

# 커버리지 리포트 확인
open htmlcov/index.html
```

#### 통합 테스트

Docker 서비스가 실행 중이어야 합니다:

```bash
# Docker 서비스 시작
docker-compose up -d

# 서비스 준비 대기 (약 30초)
sleep 30

# 통합 테스트 실행
uv run pytest tests/integration/ -v

# 개별 통합 테스트
uv run pytest tests/integration/test_database.py -v
uv run pytest tests/integration/test_redis.py -v
uv run pytest tests/integration/test_kafka.py -v
uv run pytest tests/integration/test_api_e2e.py -v
```

#### 부하 테스트

```bash
# Locust CLI 모드
uv run locust -f tests/load/locustfile.py --host=http://localhost:8000

# Locust Web UI 모드
uv run locust -f tests/load/locustfile.py --host=http://localhost:8000 --web-host=0.0.0.0

# 브라우저에서 http://localhost:8089 접속

# Headless 모드 (자동 실행)
uv run locust -f tests/load/locustfile.py --host=http://localhost:8000 \
  --users 100 --spawn-rate 10 --run-time 1m --headless

# 간단한 성능 측정
uv run python tests/load/performance_test.py
```

### Frontend 테스트

```bash
cd frontend

# 모든 테스트 실행
npm run test

# Watch 모드
npm run test:watch

# UI 모드
npm run test:ui

# 커버리지 측정
npm run test:coverage
```

**테스트 범위:**
- 컴포넌트 테스트 (27개)
- 유틸리티 함수 테스트 (9개)
- 페이지 라우트 테스트 (4개)

### 테스트 작성 가이드

#### Backend 테스트 예시

```python
# tests/test_example.py
import pytest
from httpx import AsyncClient

@pytest.mark.asyncio
async def test_create_item(client: AsyncClient):
    response = await client.post(
        "/api/items",
        json={"name": "Test Item", "description": "Test"}
    )
    assert response.status_code == 201
    data = response.json()
    assert data["name"] == "Test Item"
```

#### Frontend 테스트 예시

```typescript
// frontend/src/__tests__/components/Example.test.ts
import { render, screen } from '@testing-library/svelte';
import Example from '$lib/components/Example.svelte';

test('renders component', () => {
  render(Example, { props: { title: 'Test' } });
  expect(screen.getByText('Test')).toBeInTheDocument();
});
```

## 커밋 가이드라인

### 커밋 메시지 형식

```
<type>: <subject>

<body>

<footer>
```

#### Type

- `feat`: 새로운 기능
- `fix`: 버그 수정
- `docs`: 문서 변경
- `style`: 코드 포맷팅 (기능 변경 없음)
- `refactor`: 리팩토링
- `test`: 테스트 추가/수정
- `chore`: 빌드, 설정 등 유지보수
- `perf`: 성능 개선

#### 예시

```bash
# 간단한 커밋
git commit -m "feat: add user login endpoint"

# 상세한 커밋
git commit -m "fix: resolve database connection timeout

- Increase connection pool size to 20
- Add retry logic for failed connections
- Update error handling for timeout scenarios

Fixes #123"
```

### 커밋 모범 사례

- 작고 논리적인 단위로 커밋
- 명확하고 설명적인 메시지 작성
- 관련 이슈 번호 참조 (`#123`)
- 과거형 대신 현재형 사용 ("added" X, "add" O)
- 제목은 50자 이하, 본문은 72자마다 줄바꿈

## Pull Request 프로세스

### 1. PR 생성 전 체크리스트

```bash
# 최신 master와 동기화
git checkout master
git pull origin master
git checkout your-branch
git rebase master

# 충돌 해결 후
git push origin your-branch --force-with-lease

# 테스트 통과 확인
uv run pytest tests/
cd frontend && npm run test

# 코드 스타일 확인
uv run ruff check .
cd frontend && npm run check
```

### 2. PR 생성

GitHub에서 Pull Request 생성:

1. **제목**: 명확하고 간결하게
   - 예: `feat: add user authentication system`
   - 예: `fix: resolve memo save error on mobile`

2. **설명**: 다음 내용 포함
   - 변경 사항 요약
   - 변경 이유
   - 테스트 방법
   - 스크린샷 (UI 변경 시)
   - 관련 이슈 번호

**템플릿 예시:**
```markdown
## 변경 사항
- 사용자 인증 시스템 추가
- JWT 토큰 기반 인증 구현
- 로그인/로그아웃 API 엔드포인트

## 변경 이유
사용자별 메모 관리를 위해 인증 시스템 필요

## 테스트
- [ ] 단위 테스트 통과
- [ ] 통합 테스트 통과
- [ ] 수동 테스트 완료

## 관련 이슈
Closes #42
```

### 3. 자동 검사

PR 생성 시 자동으로 실행되는 워크플로우:
- `pr-validation.yml`: PR 제목, 설명, 충돌 검증
- `backend-ci.yml`: Backend 테스트
- `frontend-ci.yml`: Frontend 테스트
- `integration-tests.yml`: 통합 테스트
- `security-scan.yml`: 보안 스캔
- `pr-labeler.yml`: 자동 레이블 지정
- `pr-auto-assign.yml`: 리뷰어 자동 할당

모든 검사가 통과해야 병합 가능합니다.

### 4. 리뷰 대응

리뷰어 피드백에 따라:

```bash
# 변경 사항 추가
git add .
git commit -m "fix: address review comments"
git push origin your-branch

# 또는 이전 커밋에 추가 (아직 병합 전)
git add .
git commit --amend --no-edit
git push origin your-branch --force-with-lease
```

### 5. 병합

메인테이너가 승인 후:
- **Squash and Merge** (기본, 권장)
- **Merge Commit** (대규모 기능)
- **Rebase and Merge** (선형 히스토리 유지)

## 코드 리뷰

### 리뷰어를 위한 체크리스트

- [ ] 코드가 의도한 대로 작동하는가?
- [ ] 테스트가 충분한가?
- [ ] 보안 문제가 없는가?
- [ ] 성능 저하가 없는가?
- [ ] 코드가 읽기 쉽고 유지보수 가능한가?
- [ ] 문서가 업데이트되었는가?
- [ ] Breaking change가 있다면 문서화되었는가?

### 리뷰 코멘트 작성 가이드

**좋은 예:**
```
제안: 여기서 캐싱을 추가하면 성능이 개선될 것 같습니다.
Redis를 사용해보는 건 어떨까요?

example:
cache_key = f"memo:{memo_id}"
cached = await redis.get(cache_key)
```

**나쁜 예:**
```
이거 느려요.
```

## 개발 도구

### 추천 IDE 설정

#### VS Code

추천 확장:
- Python (Microsoft)
- Pylance
- Svelte for VS Code
- ESLint
- Prettier
- Docker

`.vscode/settings.json`:
```json
{
  "python.defaultInterpreterPath": ".venv/bin/python",
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  }
}
```

### Git Hooks

Pre-commit hooks 설정 (선택사항):

```bash
# pre-commit 설치
pip install pre-commit

# hooks 설치
pre-commit install

# 수동 실행
pre-commit run --all-files
```

## 다음 단계

- [Deployment Guide](Deployment-Guide) - 배포 프로세스
- [GitHub Actions Workflows](GitHub-Actions-Workflows) - CI/CD 상세 설명
- [Troubleshooting](Troubleshooting) - 문제 해결

## 참고 자료

- [CONTRIBUTING.md](https://github.com/Sogang-Computer-Club/sogangcomputerclub.org/blob/master/CONTRIBUTING.md)
- [MAINTAINER_GUIDE.md](https://github.com/Sogang-Computer-Club/sogangcomputerclub.org/blob/master/MAINTAINER_GUIDE.md)
