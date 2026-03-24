# AD Skills — DHICC 개발팀 전용 스킬 패키지

(주)대흥정보 개발팀을 위한 Claude Code 스킬 모음. 코드 리뷰부터 배포, 보안 감사, QA, 디자인 시스템, 프리미엄 랜딩페이지 생성까지 22개 스킬을 포함합니다.

## 스킬 목록

### 개발 워크플로우 (18개)

| 스킬 | 설명 |
|------|------|
| ad-autoplan | CEO→Design→Eng 자동 리뷰 파이프라인 |
| ad-benchmark | 페이지 로드 시간, Core Web Vitals, 번들 사이즈 측정 |
| ad-browse | 헤드리스 브라우저 QA (Playwright / Claude in Chrome) |
| ad-canary | 배포 후 카나리 모니터링 |
| ad-codex | OpenAI Codex CLI 기반 세컨드 오피니언 |
| ad-design-consultation | 디자인 시스템 컨설테이션 (DHICC 컨텍스트 내장) |
| ad-document-release | 배포 후 문서 업데이트 자동화 |
| ad-gstack-update | gstack 업데이트 확인 및 적용 |
| ad-guard | 안전 모드 (파괴적 명령 경고 + 편집 제한) |
| ad-investigate | 체계적 디버깅 4단계 (Iron Law: 근본 원인 없이 수정 금지) |
| ad-land-deploy | 머지→배포→카나리 검증 워크플로우 |
| ad-office-hours | 제품/아이디어 진단 (Startup / Builder 모드) |
| ad-plan-review | CEO/Eng/Design 3관점 플랜 리뷰 |
| ad-qa | 웹 앱 QA 테스트 3단계 (Quick/Standard/Exhaustive) |
| ad-retro | 주간 엔지니어링 회고 |
| ad-review | git diff 기반 코드 리뷰 |
| ad-security | OWASP Top 10 / STRIDE 보안 감사 |
| ad-ship | 자동 배포 워크플로우 (테스트→리뷰→버전→PR) |

### Supanova 프리미엄 디자인 엔진 (4개)

| 스킬 | 설명 |
|------|------|
| ad-supanova-design | 랜딩페이지 디자인 엔진 (DHICC B2G 기본값 적용) |
| ad-supanova-redesign | 기존 페이지 업그레이드 (AI 제네릭 패턴 제거) |
| ad-supanova-premium | $150k 에이전시 수준 미학 강제 |
| ad-supanova-output | 출력 완전성 강제 (생략/축약 차단) |

## DHICC 맞춤 설정

다음 스킬에 DHICC 회사 컨텍스트가 반영되어 있습니다:

- **ad-design-consultation**: iNERV 제품군, 주요 고객층(지자체), 디자인 원칙, 경쟁사 참조
- **ad-supanova-design**: B2G 맞춤 기본값 (DESIGN_VARIANCE: 5, MOTION_INTENSITY: 4)
- **ad-benchmark / ad-canary**: dhicc.com 기본 URL 설정

## 설치

Claude Code 플러그인으로 설치하거나 `~/.claude/skills/` 에 복사하여 사용할 수 있습니다.

## 크레딧

- 개발 워크플로우 스킬: [gstack](https://github.com/garrytan/gstack) 기반
- Supanova 디자인 엔진: [uxjoseph/supanova-design-skill](https://github.com/uxjoseph/supanova-design-skill) 기반
- DHICC 커스터마이징: AD (ad@dhicc.com)
