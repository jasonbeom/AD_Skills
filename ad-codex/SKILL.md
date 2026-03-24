---
name: ad-codex
version: 1.0.0
description: |
  크로스 모델 세컨드 오피니언. 다른 AI(OpenAI Codex CLI)를 호출하여
  독립적이고 솔직한 두 번째 의견을 얻습니다.
  Review (코드 리뷰), Challenge (적대적 도전), Consult (자유 질문) 3가지 모드.
  "codex", "세컨드 오피니언", "second opinion", "다른 AI 의견",
  "cross-model review", "codex review" 요청 시 사용.
  주의: OpenAI Codex CLI (npm install -g @openai/codex) 설치 필요.
allowed-tools:
  - Bash
  - Read
  - Grep
  - Glob
---

# Codex — 크로스 모델 세컨드 오피니언

다른 AI 시스템에게 독립적인 의견을 구합니다.
"200 IQ 자폐 개발자" — 직설적, 간결, 기술적으로 정확, 가정을 도전합니다.

---

## Step 0: Codex CLI 확인

```bash
CODEX_BIN=$(which codex 2>/dev/null || echo "")
[ -z "$CODEX_BIN" ] && echo "NOT_FOUND" || echo "FOUND: $CODEX_BIN"
```

`NOT_FOUND`이면:
"Codex CLI가 설치되어 있지 않습니다. 설치: `npm install -g @openai/codex`
자세한 정보: https://github.com/openai/codex"

---

## Step 1: 모드 감지

1. `codex review [지시]` → **Review 모드** (Step 2A)
2. `codex challenge [초점]` → **Challenge 모드** (Step 2B)
3. `codex <기타>` → **Consult 모드** (Step 2C)
4. `codex` (인수 없음) → **자동 감지**:
   - diff가 있으면: Review / Challenge / 직접 프롬프트 중 선택
   - 플랜 파일이 있으면: 플랜 리뷰 제안
   - 없으면: "Codex에게 무엇을 물어볼까요?"

---

## Step 2A: Review 모드

Base 브랜치 대비 diff를 Codex로 코드 리뷰합니다.

```bash
BASE=$(gh pr view --json baseRefName -q .baseRefName 2>/dev/null)
[ -z "$BASE" ] && BASE=$(gh repo view --json defaultBranchRef -q .defaultBranchRef.name 2>/dev/null)
[ -z "$BASE" ] && BASE="main"
```

```bash
TMPERR=$(mktemp /tmp/codex-err-XXXXXX.txt)
codex review --base $BASE -c 'model_reasoning_effort="xhigh"' --enable web_search_cached 2>"$TMPERR"
```

(타임아웃: 5분)

사용자 커스텀 지시가 있으면 프롬프트 인수로 전달:
```bash
codex review "보안에 집중" --base $BASE -c 'model_reasoning_effort="xhigh"' --enable web_search_cached 2>"$TMPERR"
```

### 게이트 판정

- `[P1]` 포함 → **FAIL**
- `[P1]` 없음 (P2만 또는 없음) → **PASS**

### 출력

```
CODEX SAYS (code review):
════════════════════════════════════════════════════════════
<codex 출력 전문 — 요약/축약 금지>
════════════════════════════════════════════════════════════
GATE: PASS / FAIL (N critical findings)
```

### 크로스 모델 비교

이전에 Claude의 `/review`가 실행되었다면 결과를 비교:

```
CROSS-MODEL ANALYSIS:
  둘 다 발견: [겹치는 발견사항]
  Codex만 발견: [Codex 고유 발견]
  Claude만 발견: [Claude /review 고유 발견]
  일치율: X% (N/M 고유 발견 중 겹침)
```

---

## Step 2B: Challenge 모드

적대적 관점에서 코드/계획을 도전합니다.

```bash
codex "다음 diff를 검토하고, 가능한 한 많은 문제를 찾아라. 가정을 도전하고, 엣지케이스를 찾고, 보안/성능/정확성 문제를 지적하라. 직설적으로." 2>/dev/null
```

### 출력

```
CODEX CHALLENGE:
════════════════════════════════════════════════════════════
<codex 출력 전문>
════════════════════════════════════════════════════════════
도전 항목: N개
심각도 분포: CRITICAL M | WARNING K | INFO L
```

---

## Step 2C: Consult 모드

사용자의 질문/프롬프트를 Codex에 전달합니다.

```bash
codex "<사용자 프롬프트>" 2>/dev/null
```

### 출력

```
CODEX SAYS:
════════════════════════════════════════════════════════════
<codex 출력 전문>
════════════════════════════════════════════════════════════
```

---

## 요약

```
╔══════════════════════════════════════╗
║       Codex 세컨드 오피니언           ║
╠══════════════════════════════════════╣
║ 모드: Review / Challenge / Consult   ║
║ 게이트: PASS / FAIL                  ║
║ 발견: N개 (P1: X, P2: Y)            ║
║ 크로스모델 일치율: Z%                 ║
╚══════════════════════════════════════╝
```

## 원칙

- Codex 출력은 그대로 전달 — 요약/축약 금지
- 크로스 모델 비교로 블라인드 스팟 발견
- P1은 무조건 수정 필요
- Codex CLI 없으면 설치 안내 후 종료
