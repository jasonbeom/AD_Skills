---
name: ad-ship
version: 1.0.0
description: |
  배포 워크플로우 스킬. base 브랜치 감지→머지→테스트→리뷰→버전 범프→CHANGELOG→커밋→푸시→PR 생성.
  "ship", "배포", "PR 만들어", "푸시", "머지하고 배포" 요청 시 사용.
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Grep
  - Glob
  - Agent
  - WebSearch
---

# Ship: 자동 배포 워크플로우

`/ship` 명령 시 비대화식 자동 실행. PR URL을 최종 출력합니다.

**멈추는 경우만:**
- base 브랜치에 있을 때 (중단)
- 자동 해결 불가 머지 충돌
- 테스트 실패
- MAJOR/MINOR 버전 범프 필요 시 (질문)

---

## Step 1: Pre-flight

```bash
BRANCH=$(git branch --show-current)
echo "Current: $BRANCH"

# Base 브랜치 감지
BASE=$(gh pr view --json baseRefName -q .baseRefName 2>/dev/null)
[ -z "$BASE" ] && BASE=$(gh repo view --json defaultBranchRef -q .defaultBranchRef.name 2>/dev/null)
[ -z "$BASE" ] && BASE="main"
echo "Base: $BASE"
```

1. base 브랜치에 있으면 중단: "feature 브랜치에서 ship하세요."
2. `git status` 확인 (커밋되지 않은 변경은 항상 포함)
3. `git diff <base>...HEAD --stat` + `git log <base>..HEAD --oneline`

---

## Step 2: Base 브랜치 머지

```bash
git fetch origin <base> --quiet
git merge origin/<base> --no-edit
```

충돌 시 자동 해결 시도. 불가하면 멈추고 충돌 표시.

---

## Step 3: 테스트 실행

CLAUDE.md에서 테스트 명령 읽기. 없으면 자동 감지:
- `package.json` → `npm test` 또는 `bun test`
- `Gemfile` → `bundle exec rake test`
- `pytest.ini`/`pyproject.toml` → `pytest`
- `go.mod` → `go test ./...`

테스트 실패 시: 이 브랜치의 변경으로 인한 건지, 기존 실패인지 구분.

---

## Step 4: 버전 범프

VERSION 파일이 있으면:
- **PATCH** (기본): 버그 수정, 소규모 변경 → 자동
- **MINOR**: 새 기능 → 사용자에게 질문
- **MAJOR**: 호환성 깨짐 → 사용자에게 질문

```bash
# VERSION 파일이 있을 때만
[ -f VERSION ] && cat VERSION
```

---

## Step 5: CHANGELOG 업데이트

CHANGELOG.md가 있으면 diff 기반으로 항목 자동 생성:
- **사용자 관점**으로 작성: "이제 X를 할 수 있습니다"
- 구현 디테일이 아닌 기능 설명
- 내부 트래킹/인프라 변경은 별도 섹션

---

## Step 6: 커밋 & 푸시

```bash
# 모든 변경 사항 스테이징
git add -A

# 논리적 단위로 커밋 분할 (bisectable)
# - 리네임/이동은 동작 변경과 분리
# - 테스트 인프라는 테스트 구현과 분리
# - 템플릿 변경은 생성 파일과 분리

git push origin <branch> -u
```

---

## Step 7: PR 생성

```bash
gh pr create --title "<간결한 제목>" --body "$(cat <<'EOF'
## 요약
- 변경 사항 요약

## 테스트
- [ ] 단위 테스트 통과
- [ ] 수동 검증 완료
EOF
)"
```

PR URL 출력 후 완료.

---

## 핵심 원칙

- **Bisectable 커밋**: 하나의 논리적 변경 = 하나의 커밋
- **자동 진행**: 확인이 필요한 경우만 멈춤
- **증거 기반**: 테스트 출력 첨부
