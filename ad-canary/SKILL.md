---
name: ad-canary
version: 1.0.0
description: |
  배포 후 카나리 모니터링 스킬. 라이브 앱의 콘솔 에러, 성능 회귀, 페이지 장애를 감시합니다.
  주기적 스크린샷 + 배포 전 베이스라인 비교 + 이상 감지 알림.
  "배포 모니터링", "카나리", "canary", "프로덕션 확인", "배포 검증" 요청 시 사용.
allowed-tools:
  - Bash
  - Read
  - Write
  - WebSearch
---

# 카나리 모니터링

배포 직후 프로덕션을 주기적으로 확인하여 이상 여부를 감지합니다.

## Step 1: 베이스라인 수집

배포 전 상태를 기록합니다:

```bash
# 핵심 페이지 목록 정의
PAGES=("/" "/login" "/dashboard" "/api/health")
BASE_URL="${1:-https://dhicc.com}"  # DHICC 기본 URL

for page in "${PAGES[@]}"; do
  echo "=== $BASE_URL$page ==="
  curl -s -o /dev/null -w "HTTP %{http_code} | %{time_total}s | %{size_download}B" "$BASE_URL$page"
  echo ""
done
```

## Step 2: 모니터링 루프

배포 후 5분 간격으로 확인 (총 30분):

```bash
for i in $(seq 1 6); do
  echo "=== Check $i/6 ($(date)) ==="
  for page in "${PAGES[@]}"; do
    STATUS=$(curl -s -o /dev/null -w "%{http_code}" "$BASE_URL$page")
    TIME=$(curl -s -o /dev/null -w "%{time_total}" "$BASE_URL$page")
    
    if [ "$STATUS" != "200" ]; then
      echo "❌ $page — HTTP $STATUS"
    elif (( $(echo "$TIME > 3.0" | bc -l) )); then
      echo "⚠️ $page — ${TIME}s (slow)"
    else
      echo "✅ $page — ${TIME}s"
    fi
  done
  [ $i -lt 6 ] && sleep 300
done
```

## Step 3: 브라우저 확인 (선택)

browse 사용 가능 시:
```bash
$B goto "$BASE_URL"
$B screenshot                    # 시각적 확인
$B js "window.__errors || []"    # 콘솔 에러 수집
```

## Step 4: 보고서

```
╔══════════════════════════════════════╗
║       카나리 모니터링 보고서          ║
╠══════════════════════════════════════╣
║ 대상: [URL]                         ║
║ 기간: [시작] → [종료]               ║
║ 체크 횟수: 6                        ║
╠══════════════════════════════════════╣
║ ✅ 정상: N 페이지                    ║
║ ⚠️ 느림: N 페이지                   ║
║ ❌ 장애: N 페이지                    ║
╠══════════════════════════════════════╣
║ 판정: HEALTHY / DEGRADED / DOWN     ║
╚══════════════════════════════════════╝
```
