---
name: ad-guard
version: 1.0.0
description: |
  안전 모드 스킬. 파괴적 명령 경고 + 디렉토리 범위 편집 제한을 결합합니다.
  4가지 모드: CAREFUL (파괴적 명령 경고), FREEZE (디렉토리 편집 제한),
  GUARD (둘 다), UNFREEZE (제한 해제).
  "안전 모드", "careful mode", "guard", "freeze", "prod 모드",
  "be careful", "safety mode", "lock it down" 요청 시 사용.
allowed-tools:
  - Bash
  - Read
---

# Guard — 안전 모드

프로덕션 환경, 공유 환경, 라이브 디버깅 시 실수를 방지하는 안전 장치입니다.

---

## 모드 선택

사용자에게 모드 질문:

> 어떤 안전 모드를 활성화할까요?
> A) CAREFUL — 파괴적 명령 실행 전 경고 (rm -rf, DROP TABLE, force-push 등)
> B) FREEZE — 특정 디렉토리 외 파일 편집 차단
> C) GUARD — A + B 모두 활성화 (최대 안전)
> D) UNFREEZE — 편집 제한 해제

---

## MODE A: CAREFUL — 파괴적 명령 경고

### 보호 패턴

| 패턴 | 예시 | 위험 |
|------|------|------|
| `rm -rf` / `rm -r` | `rm -rf /var/data` | 재귀 삭제 |
| `DROP TABLE` / `DROP DATABASE` | `DROP TABLE users;` | 데이터 손실 |
| `TRUNCATE` | `TRUNCATE orders;` | 데이터 손실 |
| `git push --force` / `-f` | `git push -f origin main` | 히스토리 재작성 |
| `git reset --hard` | `git reset --hard HEAD~3` | 미커밋 작업 손실 |
| `git checkout .` / `git restore .` | `git checkout .` | 미커밋 작업 손실 |
| `kubectl delete` | `kubectl delete pod` | 프로덕션 영향 |
| `docker rm -f` / `docker system prune` | `docker system prune -a` | 컨테이너/이미지 손실 |

### 안전 예외 (경고 없음)

- `rm -rf node_modules` / `.next` / `dist` / `__pycache__` / `.cache` / `build` / `.turbo` / `coverage`

### 작동 방식

모든 Bash 명령 실행 전, 위 패턴과 매칭합니다.
매칭되면 경고를 표시하고 진행/취소를 묻습니다.

```
⚠️  파괴적 명령 감지: rm -rf /important/data
위험: 재귀 삭제 — 복구 불가
진행하시겠습니까? (y/n)
```

---

## MODE B: FREEZE — 디렉토리 편집 제한

사용자에게 편집을 허용할 디렉토리 경로를 입력받습니다.

```bash
# 사용자가 제공한 경로를 절대 경로로 변환
FREEZE_DIR=$(cd "<user-path>" 2>/dev/null && pwd)
echo "편집 범위: $FREEZE_DIR/"
```

활성화 후:
- Edit/Write 도구가 해당 디렉토리 밖 파일에 접근 시 **차단**
- Read, Bash, Glob, Grep는 영향 없음

```
🔒 편집 차단: /other/path/file.ts
이유: 편집 범위 밖 (허용: /src/feature/)
```

---

## MODE C: GUARD — 통합 안전

CAREFUL + FREEZE 둘 다 활성화:
1. 파괴적 명령 경고
2. 디렉토리 외 편집 차단

---

## MODE D: UNFREEZE — 제한 해제

편집 제한을 해제하여 모든 디렉토리에 다시 편집 가능하게 합니다.
파괴적 명령 경고(CAREFUL)는 세션 종료까지 유지됩니다.

---

## 사용 시나리오

- **프로덕션 디버깅**: GUARD 모드로 실수 방지
- **한 모듈 집중**: FREEZE로 다른 코드 건드리기 방지
- **위험 작업**: CAREFUL로 파괴적 명령 이중 확인
- **범위 해제**: UNFREEZE로 정상 모드 복귀

## 원칙

- 안전 > 편의
- 경고는 무시 가능 — 차단은 무시 불가
- 세션 스코프 — 새 세션에서는 리셋
- 빌드 아티팩트 삭제는 항상 안전
