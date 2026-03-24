---
name: ad-review
version: 1.0.0
description: |
  코드 리뷰 스킬. git diff 기반으로 현재 브랜치의 변경사항을 분석하여 구조적 이슈를 찾아냅니다.
  SQL 안전성, 동시성 문제, LLM 신뢰 경계, 열거형 완전성, 조건부 부작용, 매직넘버, 데드코드,
  테스트 갭, 프론트엔드, 성능 등을 체크합니다.
  "코드 리뷰", "PR 리뷰", "review", "diff 확인", "머지 전 확인" 요청 시 사용.
allowed-tools:
  - Bash
  - Read
  - Edit
  - Write
  - Grep
  - Glob
  - Agent
  - WebSearch
---

# Pre-Landing PR Review

현재 브랜치의 diff를 base 브랜치 대비 분석하여 테스트로 잡히지 않는 구조적 이슈를 찾습니다.

## Step 0: Base 브랜치 감지

```bash
BASE=$(gh pr view --json baseRefName -q .baseRefName 2>/dev/null)
[ -z "$BASE" ] && BASE=$(gh repo view --json defaultBranchRef -q .defaultBranchRef.name 2>/dev/null)
[ -z "$BASE" ] && BASE="main"
echo "Base branch: $BASE"
```

---

## Step 1: 브랜치 확인

1. `git branch --show-current`로 현재 브랜치 확인
2. base 브랜치에 있으면 종료
3. `git fetch origin <base> --quiet && git diff origin/<base> --stat`으로 diff 유무 확인

---

## Step 1.5: 스코프 드리프트 감지

코드 품질 리뷰 전, 의도한 것만 변경했는지 확인합니다.

1. 커밋 메시지: `git log origin/<base>..HEAD --oneline`
2. **SCOPE CREEP**: 의도와 무관한 파일 변경, 미언급 리팩토링
3. **MISSING**: 계획에 있으나 diff에 없는 항목

```
스코프 점검: [CLEAN / DRIFT / MISSING]
의도: <1줄>
전달: <1줄>
```

---

## Step 2: Diff 가져오기

```bash
git fetch origin <base> --quiet
git diff origin/<base>
```

---

## Step 3: 2-Pass 리뷰

### Pass 1 — CRITICAL

| 카테고리 | 점검 |
|---------|------|
| SQL & 데이터 안전성 | SQL 인젝션, 트랜잭션 미사용, WHERE 없는 DELETE/UPDATE |
| 경쟁 조건 & 동시성 | 공유 상태 무잠금 접근, 비원자적 read-modify-write |
| LLM 신뢰 경계 | LLM 출력을 검증 없이 exec/eval/쿼리에 사용 |
| 열거형 완전성 | 새 enum/status 추가 시 모든 switch/case 처리 여부 (Grep으로 전체 검색) |

### Pass 2 — INFORMATIONAL

| 카테고리 | 점검 |
|---------|------|
| 조건부 부작용 | if 안 상태 변경, 빈 catch |
| 매직 넘버 | 하드코딩 URL/포트/임계값 |
| 데드 코드 | 미사용 import, 주석 블록 |
| 테스트 갭 | 변경 코드의 커버리지 부족 |
| 프론트엔드 | a11y, 반응형, XSS |
| 성능 | N+1 쿼리, 불필요 리렌더링 |

---

## Step 4: 출력 형식

```
[CRITICAL|INFO] 카테고리
파일: path/to/file.ts:42
문제: 설명
수정안: 권장 수정
```

---

## Step 5: 요약

```
╔══════════════════════════════════════╗
║       코드 리뷰 요약 보고서          ║
╠══════════════════════════════════════╣
║ 브랜치: feature → base              ║
║ 변경: N files, +XXX / -YYY         ║
║ CRITICAL: N  |  INFO: M            ║
║ 스코프: CLEAN / DRIFT               ║
║ 판정: SHIP ✅ / FIX REQUIRED ❌     ║
╚══════════════════════════════════════╝
```

## 원칙

- 증거 기반 — 추측 금지, 코드 읽고 증거 제시
- 최소 범위 — diff 내에서만 판단
- 자동 수정 가능한 건 직접 제안 (데드 코드, N+1 등)
- 3회 시도 실패 시 에스컬레이션
