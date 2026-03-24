---
name: ad-land-deploy
version: 1.0.0
description: |
  머지→배포→카나리 검증 워크플로우. /ship으로 PR 생성 후 이어서 실행.
  PR 머지, CI 대기, 프로덕션 배포 확인, 카나리 모니터링까지 한번에 처리.
  "머지", "랜드", "deploy", "프로덕션 배포", "머지하고 확인" 요청 시 사용.
allowed-tools:
  - Bash
  - Read
  - Write
  - WebSearch
---

# Land & Deploy

## Step 1: PR 상태 확인

```bash
# 현재 브랜치의 PR 찾기
gh pr view --json number,state,mergeable,statusCheckRollup \
  --jq '{number, state, mergeable, checks: [.statusCheckRollup[] | {name: .name, status: .status, conclusion: .conclusion}]}'
```

## Step 2: CI 대기

```bash
# CI 통과 대기
gh pr checks --watch
```

모든 체크 통과 시 진행. 실패 시 멈추고 보고.

## Step 3: PR 머지

```bash
gh pr merge --squash --delete-branch
```

머지 방식:
- **squash (기본)**: 깔끔한 히스토리
- **merge**: 커밋 이력 보존 필요 시
- **rebase**: 선형 히스토리 선호 시

## Step 4: 배포 확인

CI/CD 파이프라인이 자동 배포하는 경우:
```bash
# GitHub Actions 배포 워크플로우 대기
gh run list --branch main --limit 1 --json status,conclusion,name
```

수동 배포 필요 시 사용자에게 안내.

## Step 5: 카나리 모니터링

배포 완료 후 `/ad-canary` 스킬 실행하여 프로덕션 상태 확인.

## Step 6: 보고서

```
╔══════════════════════════════════════╗
║       Land & Deploy 보고서           ║
╠══════════════════════════════════════╣
║ PR: #N — [제목]                     ║
║ 머지: ✅ squash merge               ║
║ CI: ✅ all checks passed            ║
║ 배포: ✅ / ⏳ / ❌                   ║
║ 카나리: HEALTHY / DEGRADED          ║
╠══════════════════════════════════════╣
║ 판정: LANDED ✅ / ROLLBACK ❌       ║
╚══════════════════════════════════════╝
```
