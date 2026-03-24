---
name: ad-browse
version: 1.0.0
description: |
  헤드리스 브라우저 QA 스킬. URL 접속, 요소 클릭, 페이지 상태 확인, 스크린샷, 반응형 테스트.
  Playwright 기반 ~100ms/명령. "브라우저 열어", "사이트 테스트", "스크린샷", "dogfood" 요청 시 사용.
  gstack browse 바이너리가 필요합니다. 없으면 Claude in Chrome으로 대체.
allowed-tools:
  - Bash
  - Read
  - Write
  - Glob
  - Grep
  - WebSearch
---

# 헤드리스 브라우저 QA

## 사전 조건

gstack browse 바이너리 확인:
```bash
B=""
_ROOT=$(git rev-parse --show-toplevel 2>/dev/null)
[ -n "$_ROOT" ] && [ -x "$_ROOT/.claude/skills/gstack/browse/dist/browse" ] && B="$_ROOT/.claude/skills/gstack/browse/dist/browse"
[ -z "$B" ] && [ -x ~/.claude/skills/gstack/browse/dist/browse ] && B=~/.claude/skills/gstack/browse/dist/browse
[ -x "$B" ] && echo "READY: $B" || echo "NOT_INSTALLED"
```

미설치 시: `Claude in Chrome` MCP 도구로 대체하거나, gstack 설치:
```bash
git clone https://github.com/garrytan/gstack.git ~/.claude/skills/gstack
cd ~/.claude/skills/gstack && ./setup
```

## 명령어 (gstack browse)

```bash
$B goto <URL>                    # URL 접속
$B snapshot                      # 현재 페이지 스냅샷 (텍스트 + 구조)
$B snapshot -i                   # 인터랙티브 요소만
$B screenshot                    # 스크린샷 캡처
$B click <selector>              # 요소 클릭
$B type <selector> <text>        # 텍스트 입력
$B select <selector> <value>     # 드롭다운 선택
$B scroll <direction>            # 스크롤 (up/down)
$B wait <selector>               # 요소 대기
$B js <expression>               # JavaScript 실행
$B resize <width> <height>       # 뷰포트 리사이즈
$B tabs                          # 탭 목록
$B diff <before> <after>         # 전후 비교
```

## Claude in Chrome 대체 (browse 미설치 시)

gstack browse가 없으면 아래 MCP 도구를 사용:
- `mcp__Claude_in_Chrome__navigate` — URL 접속
- `mcp__Claude_in_Chrome__read_page` — 페이지 읽기
- `mcp__Claude_in_Chrome__computer` — 클릭/스크롤
- `mcp__Claude_in_Chrome__form_input` — 폼 입력
- `mcp__Claude_in_Chrome__get_page_text` — 텍스트 추출
- `mcp__Claude_in_Chrome__javascript_tool` — JS 실행

## QA 워크플로우

1. **접속**: URL로 이동
2. **탐색**: 전체 구조 스냅샷
3. **인터랙션**: 버튼/폼/링크 테스트
4. **반응형**: 모바일(375px), 태블릿(768px), 데스크톱(1440px) 리사이즈
5. **증거**: 스크린샷 + 콘솔 에러 수집
6. **보고**: 발견 사항 구조화 보고서
