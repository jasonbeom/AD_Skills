---
name: ad-document-release
version: 1.0.0
description: |
  배포 후 문서 업데이트. 모든 프로젝트 문서를 읽고, diff와 대조하여
  README/ARCHITECTURE/CONTRIBUTING/CLAUDE.md를 실제 코드와 일치시킵니다.
  CHANGELOG 문체 교정, TODO 정리, 버전 범프(선택).
  "문서 업데이트", "docs 정리", "sync documentation", "post-ship docs",
  "릴리즈 문서", "document-release" 요청 시 사용.
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Grep
  - Glob
---

# Document Release — 배포 후 문서 업데이트

코드 변경(ship) 후, PR 머지 전에 실행합니다.
모든 문서 파일이 정확하고 최신 상태인지 확인합니다.

---

## 자동 vs 수동 결정

**자동 수정 (묻지 않고 진행):**
- diff에서 명확한 팩트 수정
- 테이블/리스트에 항목 추가
- 경로, 수량, 버전 번호 업데이트
- 오래된 교차 참조 수정
- CHANGELOG 문체 미세 조정
- TODOS에서 완료 항목 표시
- 문서 간 팩트 불일치 (예: 버전 번호 미스매치)

**사용자에게 질문:**
- 내러티브, 철학, 보안 관련 변경
- 대규모 재작성
- 새로운 TODO 항목 추가
- VERSION 범프 결정
- 주관적 판단이 필요한 교차 문서 모순

**절대 하지 않는 것:**
- CHANGELOG 엔트리 덮어쓰기/재생성 — 문체만 교정, 내용 보존
- 묻지 않고 VERSION 범프
- CHANGELOG.md에 Write 도구 사용 — 항상 Edit으로 정확한 old_string 매칭

---

## Step 1: 사전 점검 & Diff 분석

```bash
BRANCH=$(git branch --show-current)
echo "현재 브랜치: $BRANCH"
```

```bash
BASE=$(gh pr view --json baseRefName -q .baseRefName 2>/dev/null)
[ -z "$BASE" ] && BASE=$(gh repo view --json defaultBranchRef -q .defaultBranchRef.name 2>/dev/null)
[ -z "$BASE" ] && BASE="main"
echo "Base: $BASE"
```

```bash
git diff $BASE...HEAD --stat
git log $BASE..HEAD --oneline
git diff $BASE...HEAD --name-only
```

### 문서 파일 탐색

```bash
find . -maxdepth 2 -name "*.md" -not -path "./.git/*" -not -path "./node_modules/*" | sort
```

### 변경 분류

- **신규 기능** — 새 파일, 새 명령, 새 기능
- **변경 동작** — 수정된 서비스, 업데이트된 API, 설정 변경
- **삭제 기능** — 삭제된 파일, 제거된 명령
- **인프라** — 빌드, 테스트, CI

---

## Step 2: 파일별 문서 감사

각 문서 파일을 읽고 diff와 대조:

### README.md
- 모든 기능/능력이 diff에 반영되었는가?
- 설치/설정 지침이 일관적인가?
- 예시, 데모, 사용법이 유효한가?
- 트러블슈팅이 정확한가?

### ARCHITECTURE.md
- ASCII 다이어그램과 컴포넌트 설명이 현재 코드와 일치하는가?
- 디자인 결정과 "why" 설명이 정확한가?
- 보수적으로 — diff에서 명확히 모순된 것만 수정

### CONTRIBUTING.md
- 개발 설정 단계가 실제 작동하는가?
- 테스트 명령이 정확한가?
- PR 프로세스 설명이 현재와 일치하는가?

### CLAUDE.md
- 프로젝트 구조 설명이 정확한가?
- 명령어/도구 참조가 최신인가?
- 컨벤션 설명이 코드와 일치하는가?

### CHANGELOG.md
- 최신 엔트리가 실제 변경사항을 반영하는가?
- 문체가 일관적인가 (사용자 관점, 간결)
- 날짜 형식 일관성
- **주의: 내용 절대 삭제 금지, 문체만 교정**

### TODOS.md
- 완료된 항목 체크 표시
- diff로 완료된 것 자동 감지
- 새로운 TODO가 필요한가? (사용자에게 질문)

---

## Step 3: VERSION 범프 (선택)

```bash
cat VERSION 2>/dev/null || cat package.json 2>/dev/null | grep '"version"' | head -1
```

아직 범프되지 않았다면 사용자에게 질문:
- Patch (버그 픽스)
- Minor (새 기능, 하위 호환)
- Major (브레이킹 체인지)
- Skip (범프 안 함)

---

## Step 4: 요약

```
╔══════════════════════════════════════╗
║       문서 업데이트 요약              ║
╠══════════════════════════════════════╣
║ 검사한 문서: N개 파일                 ║
║ 자동 수정: M개                       ║
║ 사용자 결정: K개                      ║
║ VERSION: [변경 / 유지]               ║
║ 판정: DOCS UP TO DATE ✅             ║
╚══════════════════════════════════════╝
```

## 원칙

- 팩트 기반 — diff에서 증거 찾기
- 보수적 — 명확하지 않으면 묻기
- CHANGELOG 보존 — 절대 내용 삭제 금지
- 최소 개입 — 필요한 것만 수정
