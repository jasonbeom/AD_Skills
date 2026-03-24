---
name: ad-gstack-update
version: 1.0.0
description: |
  gstack 업데이트 확인 및 적용 스킬. gstack 최신 버전 체크, 업데이트, 스킬 재빌드.
  "gstack 업데이트", "스킬 업데이트", "gstack update", "최신 스킬 확인" 요청 시 사용.
allowed-tools:
  - Bash
  - Read
  - Write
  - WebSearch
---

# gstack 업데이트 관리

gstack (https://github.com/garrytan/gstack.git) 최신 버전을 체크하고 업데이트합니다.

## Step 1: 현재 버전 확인

```bash
GSTACK_DIR=""
[ -d ~/.claude/skills/gstack ] && GSTACK_DIR=~/.claude/skills/gstack
[ -z "$GSTACK_DIR" ] && [ -d .claude/skills/gstack ] && GSTACK_DIR=.claude/skills/gstack

if [ -n "$GSTACK_DIR" ]; then
  echo "gstack 경로: $GSTACK_DIR"
  cat "$GSTACK_DIR/VERSION" 2>/dev/null || echo "VERSION 파일 없음"
  cd "$GSTACK_DIR" && git log --oneline -1 2>/dev/null
else
  echo "gstack 미설치"
fi
```

## Step 2: 원격 최신 버전 확인

```bash
if [ -n "$GSTACK_DIR" ]; then
  cd "$GSTACK_DIR"
  git fetch origin main --quiet 2>/dev/null
  LOCAL=$(git rev-parse HEAD 2>/dev/null)
  REMOTE=$(git rev-parse origin/main 2>/dev/null)
  if [ "$LOCAL" = "$REMOTE" ]; then
    echo "최신 버전입니다."
  else
    echo "업데이트 가능"
    echo "현재: $(cat VERSION 2>/dev/null)"
    git log HEAD..origin/main --oneline | head -10
  fi
fi
```

## Step 3: 업데이트 적용 (사용자 확인 후)

```bash
cd "$GSTACK_DIR"
git pull origin main
./setup
echo "gstack 업데이트 완료: $(cat VERSION)"
```

## 최초 설치 (미설치 시)

```bash
git clone https://github.com/garrytan/gstack.git ~/.claude/skills/gstack
cd ~/.claude/skills/gstack && ./setup
```
