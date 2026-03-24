---
name: ad-benchmark
version: 1.0.0
description: |
  성능 벤치마크 스킬. 페이지 로드 시간, Core Web Vitals, 리소스 크기 측정.
  PR별 전후 비교, 성능 추세 추적. "성능", "벤치마크", "페이지 속도", "번들 사이즈" 요청 시 사용.
allowed-tools:
  - Bash
  - Read
  - Write
  - WebSearch
---

# 성능 벤치마크

## Step 1: 베이스라인 측정

```bash
URL="${1:-https://dhicc.com}"  # DHICC 기본 URL

# HTTP 응답 시간
curl -s -o /dev/null -w "DNS: %{time_namelookup}s\nConnect: %{time_connect}s\nTTFB: %{time_starttransfer}s\nTotal: %{time_total}s\nSize: %{size_download}B" "$URL"

# 번들 크기 (Node.js 프로젝트)
[ -d dist ] && du -sh dist/
[ -d .next ] && du -sh .next/
[ -d build ] && du -sh build/

# 의존성 크기
[ -f package.json ] && npx bundlephobia-cli 2>/dev/null || true
```

## Step 2: Core Web Vitals (브라우저 사용 시)

```bash
# gstack browse 또는 Lighthouse
$B goto "$URL"
$B js "JSON.stringify(performance.getEntriesByType('navigation')[0])"
$B js "new PerformanceObserver(l=>{l.getEntries().forEach(e=>console.log(e.name,e.startTime))}).observe({type:'largest-contentful-paint',buffered:true})"
```

## Step 3: 전후 비교

| 메트릭 | Before | After | 변화 |
|--------|--------|-------|------|
| TTFB | Xs | Ys | ±% |
| LCP | Xs | Ys | ±% |
| Bundle Size | XKB | YKB | ±% |
| Total Load | Xs | Ys | ±% |

## Step 4: 보고서

```
╔══════════════════════════════════════╗
║       성능 벤치마크 보고서            ║
╠══════════════════════════════════════╣
║ TTFB:        Xs (±N%)              ║
║ LCP:         Xs (±N%)              ║
║ Bundle:      XKB (±N%)             ║
║ Total Load:  Xs (±N%)              ║
╠══════════════════════════════════════╣
║ 판정: PASS ✅ / REGRESSION ⚠️       ║
╚══════════════════════════════════════╝
```

회귀 기준: TTFB +20%, LCP +25%, Bundle +10% 이상 증가 시 경고.
