---
name: ad-security
version: 1.0.0
description: |
  보안 감사 스킬 (CSO 모드). OWASP Top 10, STRIDE 위협 모델링, 시크릿 검사,
  의존성 공급망 보안, CI/CD 파이프라인 보안을 검사합니다.
  "보안 감사", "security audit", "OWASP", "위협 모델링", "취약점 점검" 요청 시 사용.
allowed-tools:
  - Bash
  - Read
  - Grep
  - Glob
  - Write
  - Agent
  - WebSearch
---

# CSO — 보안 감사

## 모드

- **Daily (기본):** 제로 노이즈, 8/10 신뢰도 이상만 보고
- **Comprehensive:** 월간 딥스캔, 2/10 이상 모두 보고

---

## Phase 1: 시크릿 검사 (Secrets Archaeology)

```bash
# .env 파일 검색
find . -name '.env*' -not -path './.git/*' 2>/dev/null

# 코드 내 하드코딩된 시크릿 패턴 검색
grep -rn --include='*.{ts,js,py,rb,go,java,cs,vb}' -E \
  '(password|secret|api_key|token|credentials)\s*=\s*["\x27][^"\x27]{8,}' . 2>/dev/null | head -20

# git 히스토리에서 시크릿 유출 확인
git log --all --diff-filter=A --name-only --format="" | grep -iE '\.env|secret|credential|\.pem|\.key' | head -10

# .gitignore에 시크릿 파일 포함 여부
grep -E '\.env|secret|credential|\.pem|\.key' .gitignore 2>/dev/null || echo "WARNING: .gitignore에 시크릿 패턴 없음"
```

---

## Phase 2: 의존성 공급망 보안

```bash
# npm 감사 (Node.js)
[ -f package-lock.json ] && npm audit --json 2>/dev/null | head -50
[ -f yarn.lock ] && yarn audit --json 2>/dev/null | head -50

# pip 감사 (Python)
[ -f requirements.txt ] && pip audit 2>/dev/null || true

# NuGet 감사 (.NET)
[ -f "*.csproj" ] && dotnet list package --vulnerable 2>/dev/null || true

# 오래된 의존성 확인
[ -f package.json ] && npm outdated 2>/dev/null | head -20
```

---

## Phase 3: OWASP Top 10 체크리스트

| # | 카테고리 | 점검 항목 |
|---|---------|----------|
| A01 | 접근 제어 취약 | 인증 없는 엔드포인트, IDOR, 권한 에스컬레이션 |
| A02 | 암호화 실패 | 평문 전송, 약한 해시, 하드코딩 키 |
| A03 | 인젝션 | SQL/NoSQL/OS 인젝션, XSS, SSTI |
| A04 | 불안전한 설계 | 비즈니스 로직 결함, 속도 제한 없음 |
| A05 | 보안 설정 오류 | 디버그 모드, 기본 자격증명, 불필요 노출 |
| A06 | 취약 컴포넌트 | 알려진 CVE 의존성 |
| A07 | 인증 실패 | 세션 관리 약점, 무차별 대입 미방어 |
| A08 | 데이터 무결성 | 검증 없는 역직렬화, CI/CD 변조 |
| A09 | 로깅 실패 | 보안 이벤트 미기록, 로그 인젝션 |
| A10 | SSRF | 사용자 입력 기반 내부 요청 |

---

## Phase 4: STRIDE 위협 모델링

각 주요 컴포넌트에 대해:

| 위협 | 질문 | 확인 |
|------|------|------|
| **S**poofing | 인증을 우회할 수 있는가? | |
| **T**ampering | 데이터를 변조할 수 있는가? | |
| **R**epudiation | 행위를 부인할 수 있는가? | |
| **I**nfo Disclosure | 민감 정보가 노출되는가? | |
| **D**enial of Service | 서비스를 마비시킬 수 있는가? | |
| **E**levation | 권한을 높일 수 있는가? | |

---

## Phase 5: 보고서

```
╔══════════════════════════════════════════╗
║          보안 감사 보고서                 ║
╠══════════════════════════════════════════╣
║ 🔴 CRITICAL: N건                        ║
║ 🟡 HIGH: N건                            ║
║ 🟢 MEDIUM: N건                          ║
║ 📋 LOW: N건                             ║
╠══════════════════════════════════════════╣
║ 시크릿 유출: N건                         ║
║ 취약 의존성: N건                         ║
║ OWASP 위반: N건                         ║
║ STRIDE 위협: N건                        ║
╚══════════════════════════════════════════╝
```

각 발견에 대해:
```
[CRITICAL|HIGH|MEDIUM|LOW] 제목
파일: path:line
설명: 구체적 위협 시나리오
수정안: 권장 수정 방법
신뢰도: N/10
```
