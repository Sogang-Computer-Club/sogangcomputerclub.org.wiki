# GitHub Actions Workflows

CI/CD 파이프라인과 자동화 워크플로우에 대한 상세 설명입니다.

## 목차

- [워크플로우 개요](#워크플로우-개요)
- [CI 워크플로우](#ci-워크플로우)
- [배포 워크플로우](#배포-워크플로우)
- [보안 워크플로우](#보안-워크플로우)
- [PR 자동화](#pr-자동화)
- [유지보수 워크플로우](#유지보수-워크플로우)
- [워크플로우 관리](#워크플로우-관리)

## 워크플로우 개요

모든 워크플로우는 `.github/workflows/` 디렉토리에 위치합니다.

### 워크플로우 목록

| 워크플로우 | 파일 | 용도 |
|-----------|------|------|
| Backend CI | `backend-ci.yml` | Backend 테스트 및 린팅 |
| Frontend CI | `frontend-ci.yml` | Frontend 테스트 및 빌드 |
| Integration Tests | `integration-tests.yml` | 통합 테스트 |
| Docker Build | `docker-build.yml` | Docker 이미지 빌드/푸시 |
| Deploy Production | `deploy-production.yml` | 프로덕션 배포 |
| Security Scan | `security-scan.yml` | 보안 취약점 스캔 |
| CodeQL | `codeql.yml` | 코드 보안 분석 |
| PR Validation | `pr-validation.yml` | PR 검증 |
| PR Labeler | `pr-labeler.yml` | PR 자동 레이블링 |
| PR Auto Assign | `pr-auto-assign.yml` | 리뷰어 자동 할당 |
| Auto Merge | `auto-merge.yml` | PR 자동 병합 |
| Stale | `stale.yml` | 오래된 이슈/PR 관리 |
| Release | `release.yml` | 릴리스 생성 |

## CI 워크플로우

### Backend CI

**파일**: `.github/workflows/backend-ci.yml`

**트리거:**
```yaml
on:
  push:
    branches: [master, main, develop, 'feature/backend-*']
    paths:
      - 'app/**'
      - 'tests/**'
      - 'pyproject.toml'
      - 'uv.lock'
  pull_request:
    branches: [master, main, develop]
```

**작업 내용:**
1. Python 3.13 설정
2. uv로 의존성 설치
3. Ruff로 코드 린팅
4. pytest로 단위 테스트 실행
5. 코드 커버리지 측정
6. Codecov에 커버리지 업로드

**수동 실행:**
```bash
# GitHub UI에서
Actions > Backend CI > Run workflow

# 또는 gh CLI
gh workflow run backend-ci.yml
```

### Frontend CI

**파일**: `.github/workflows/frontend-ci.yml`

**트리거:**
```yaml
on:
  push:
    branches: [master, main, develop, 'feature/frontend-*']
    paths:
      - 'frontend/**'
  pull_request:
    branches: [master, main, develop]
```

**작업 내용:**
1. Node.js 20.x 설정
2. npm 의존성 설치
3. TypeScript 타입 체크
4. Vitest로 테스트 실행
5. 프로덕션 빌드
6. 빌드 아티팩트 업로드

### Integration Tests

**파일**: `.github/workflows/integration-tests.yml`

**트리거:**
```yaml
on:
  push:
    branches: [master, main, develop]
  pull_request:
  schedule:
    - cron: '0 2 * * *'  # 매일 새벽 2시 UTC
```

**작업 내용:**
1. PostgreSQL 및 Redis 서비스 컨테이너 시작
2. 데이터베이스 스키마 초기화
3. 통합 테스트 실행
   - 데이터베이스 연결
   - Redis 연결
   - API E2E 테스트
4. 테스트 결과 아티팩트 업로드

## 배포 워크플로우

### Docker Build

**파일**: `.github/workflows/docker-build.yml`

**트리거:**
```yaml
on:
  push:
    branches: [master, main]
    tags: ['v*.*.*']
```

**작업 내용:**
1. Docker Buildx 설정
2. GitHub Container Registry(GHCR) 로그인
3. Backend 이미지 빌드 및 푸시
4. Frontend 이미지 빌드 및 푸시
5. 이미지 태그 전략:
   - `latest` (master 브랜치)
   - `v1.0.0` (태그)
   - `sha-<git-sha>` (커밋 해시)

**이미지 위치:**
```
ghcr.io/sogang-computer-club/sogangcomputerclub.org/backend:latest
ghcr.io/sogang-computer-club/sogangcomputerclub.org/frontend:latest
```

### Deploy Production

**파일**: `.github/workflows/deploy-production.yml`

**트리거:**
```yaml
on:
  push:
    branches: [master]
    tags: ['v*.*.*']
  workflow_dispatch:  # 수동 트리거
```

**배포 단계:**

1. **보안 스캔**: Trivy로 CRITICAL 취약점 검사
2. **빌드 & 푸시**: Docker 이미지 빌드 및 GHCR 푸시
   - SBOM (Software Bill of Materials) 생성
   - Provenance 생성
3. **이미지 스캔**: 빌드된 이미지 보안 재검사
4. **서버 배포**:
   - SSH로 프로덕션 서버 접속
   - 현재 배포 상태 저장 (롤백용)
   - `.env` 파일에 이미지 태그 업데이트
   - 최신 이미지 Pull
   - Docker Compose로 서비스 재시작
   - 배포 롤아웃 대기
5. **헬스 체크**: 배포 후 서비스 정상 작동 확인
6. **안정성 모니터링**: 60초간 모니터링
7. **자동 롤백**: 실패 시 이전 버전으로 복구
8. **알림**: 배포 결과 알림 (성공/실패)

**필요한 Secrets:**
- `PROD_HOST`: 서버 IP/도메인
- `PROD_USERNAME`: SSH 사용자
- `PROD_SSH_KEY`: SSH Private Key
- `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`
- `DATABASE_URL`
- `GRAFANA_ADMIN_PASSWORD`

**수동 배포:**
```bash
# GitHub UI에서
Actions > Deploy Production > Run workflow

# 또는
gh workflow run deploy-production.yml
```

## 보안 워크플로우

### Security Scan

**파일**: `.github/workflows/security-scan.yml`

**트리거:**
```yaml
on:
  push:
    branches: [master, develop, staging]
  pull_request:
  schedule:
    - cron: '0 2 * * *'  # 매일 새벽 2시
  workflow_dispatch:
```

**스캔 도구:**

1. **Trivy**:
   - Filesystem 스캔
   - Config 파일 스캔
   - Docker 이미지 스캔

2. **CodeQL**:
   - Python 코드 분석
   - JavaScript/TypeScript 분석

3. **TruffleHog**:
   - Git 히스토리에서 Secret 검색
   - 노출된 API 키, 비밀번호 탐지

4. **Dependency Review**:
   - PR의 의존성 변경 검토
   - 알려진 취약점 검사

**결과 확인:**
- GitHub Security 탭
- Pull Request 체크
- Actions 로그

### CodeQL

**파일**: `.github/workflows/codeql.yml`

**언어:**
- Python (Backend)
- JavaScript/TypeScript (Frontend)

**분석 항목:**
- SQL Injection
- XSS (Cross-Site Scripting)
- Path Traversal
- 코드 품질 이슈

## PR 자동화

### PR Validation

**파일**: `.github/workflows/pr-validation.yml`

**검증 항목:**
1. PR 제목 형식 확인
   - `feat:`, `fix:`, `docs:` 등 prefix
2. PR 설명 존재 확인
3. 병합 충돌 확인
4. 브랜치 이름 유효성 검사

**제목 형식:**
```
<type>: <description>

유효한 type:
- feat, fix, docs, style, refactor, test, chore, perf
```

### PR Labeler

**파일**: `.github/workflows/pr-labeler.yml`

**자동 레이블:**

1. **파일 경로 기반:**
   - `backend`: `app/` 변경
   - `frontend`: `frontend/` 변경
   - `documentation`: `*.md` 변경
   - `ci/cd`: `.github/workflows/` 변경

2. **변경 크기:**
   - `size/xs`: 1-10줄
   - `size/s`: 11-50줄
   - `size/m`: 51-200줄
   - `size/l`: 201-500줄
   - `size/xl`: 500+줄

3. **PR 유형:**
   - 브랜치 이름에서 자동 감지
   - `feature/*` → `type: feature`
   - `bugfix/*` → `type: bug`

### PR Auto Assign

**파일**: `.github/workflows/pr-auto-assign.yml`

**기능:**
1. PR 작성자를 제외한 리뷰어 자동 할당
2. 첫 기여자에게 환영 메시지
3. 외부 기여 레이블 추가 (fork에서 온 PR)

### Auto Merge

**파일**: `.github/workflows/auto-merge.yml`

**조건:**
1. `auto-merge` 레이블이 있어야 함
2. 모든 CI검사 통과
3. 최소 1명의 승인
4. 병합 충돌 없음

**동작:**
- Squash and Merge로 자동 병합
- 브랜치 자동 삭제

**사용법:**
```bash
# PR에 레이블 추가
gh pr edit <PR번호> --add-label "auto-merge"

# 또는 GitHub UI에서
# PR 페이지 > Labels > auto-merge 선택
```

## 유지보수 워크플로우

### Stale

**파일**: `.github/workflows/stale.yml`

**기능:**
- 60일 동안 활동 없는 이슈/PR에 `stale` 레이블
- 7일 더 활동 없으면 자동 닫기

**예외:**
- `pinned`, `security`, `high priority` 레이블
- Draft PR

### Release

**파일**: `.github/workflows/release.yml`

**트리거:**
```yaml
on:
  push:
    tags: ['v*.*.*']
```

**작업:**
1. 태그에서 버전 추출
2. 이전 릴리스 이후 변경사항 수집
3. GitHub Release 생성
4. 변경사항 자동 노트 작성

**릴리스 생성:**
```bash
# 태그 생성 및 푸시
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0

# 자동으로 Release 생성됨
```

## 워크플로우 관리

### 워크플로우 로그 확인

```bash
# gh CLI로
gh run list
gh run view <run-id>
gh run view <run-id> --log

# 실패한 워크플로우만
gh run list --status failure

# 특정 워크플로우
gh run list --workflow=backend-ci.yml
```

### 워크플로우 재실행

```bash
# 실패한 작업만 재실행
gh run rerun <run-id> --failed

# 전체 재실행
gh run rerun <run-id>
```

### 워크플로우 취소

```bash
gh run cancel <run-id>
```

### Actions Secrets 관리

```bash
# Secret 목록
gh secret list

# Secret 추가
gh secret set SECRET_NAME

# Secret 삭제
gh secret delete SECRET_NAME
```

## 워크플로우 트러블슈팅

### 일반적인 문제

#### 1. 의존성 설치 실패

**Backend:**
```yaml
# 캐시 정리
- name: Clear uv cache
  run: uv cache clean
```

**Frontend:**
```yaml
# npm 캐시 정리
- name: Clear npm cache
  run: npm cache clean --force
```

#### 2. 테스트 타임아웃

```yaml
# 타임아웃 증가
jobs:
  test:
    timeout-minutes: 30  # 기본값: 360
```

#### 3. Docker 빌드 실패

```yaml
# 빌드 로그 활성화
- name: Build with verbose
  run: docker build --progress=plain .
```

### 로그 분석

**중요 로그 섹션:**
- `##[error]`: 오류 메시지
- `##[warning]`: 경고 메시지
- `##[debug]`: 디버그 정보 (활성화 필요)

**디버그 로깅 활성화:**
1. Repository Settings > Secrets
2. `ACTIONS_RUNNER_DEBUG` = `true`
3. `ACTIONS_STEP_DEBUG` = `true`

## 워크플로우 모범 사례

### 1. 캐싱 사용

```yaml
# Python 의존성 캐시
- uses: actions/cache@v3
  with:
    path: ~/.cache/uv
    key: ${{ runner.os }}-uv-${{ hashFiles('pyproject.toml') }}

# Node.js 의존성 캐시
- uses: actions/cache@v3
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
```

### 2. 조건부 실행

```yaml
# 특정 파일 변경 시에만
on:
  push:
    paths:
      - 'app/**'
      - '!app/tests/**'  # 제외
```

### 3. 매트릭스 전략

```yaml
strategy:
  matrix:
    python-version: [3.11, 3.12, 3.13]
    os: [ubuntu-latest, macos-latest]
```

### 4. 환경 보호

```yaml
environment:
  name: production
  url: https://sogangcomputerclub.org
```

## 다음 단계

- [Development Workflow](Development-Workflow) - 로컬 개발 가이드
- [Deployment Guide](Deployment-Guide) - 배포 상세 절차
- [Security Management](Security-Management) - 보안 관리

## 참고 자료

- [GitHub Actions 문서](https://docs.github.com/en/actions)
- [워크플로우 구문](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)
- [gh CLI 문서](https://cli.github.com/manual/)
