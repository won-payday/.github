<div align="center">

# PAYDAY · Team WLP

<img src="profile/assets/payday-hero.svg" alt="우리WON 페이데이 소개 배너" width="100%" />

**월급날, 세 친구와 함께.**

우리WON 청년 IT 아카데미 · B반 2팀 · 2026 최종 프로젝트

[프로젝트 소개](https://github.com/won-payday) · [공개 Mock 체험](https://payday-intro.vercel.app/demo/payday/intro) · [서비스 주소](https://wonpayday.site/)

</div>

---

## About this repository

우리WON 페이데이(PAYDAY)는 2030 직장인을 위한 AI 기반 개인화 월급 배분 서비스입니다. 금융 계산과 검증은 Java 백엔드가 담당하고, 세 성향의 AI 친구가 검증된 금융 사실을 바탕으로 전략을 비교·설명합니다.

이 저장소는 **조직 공통 개발·협업 규칙의 기준점**입니다. 서비스의 상세 소개, 아키텍처 및 팀원별 역할은 [조직 프로필](profile/README.md)에서 확인할 수 있습니다.

> 교육용 금융 서비스 프로토타입입니다. 합성 고객 데이터와 모의 거래를 사용하며 실제 금융 거래를 실행하지 않습니다. 공개 Mock 체험은 별도 경로이며 서비스 주소의 현재 운영 가능 여부는 별도 확인이 필요합니다.

## Repositories

| 저장소 | 역할 | 주요 기술 |
| :--- | :--- | :--- |
| [backend](https://github.com/won-payday/backend) | 금융 계산, AI 오케스트레이션, REST API, DB, 모의 거래 | Java 21 · Spring Boot · Spring AI · PostgreSQL |
| [frontend](https://github.com/won-payday/frontend) | 모바일 우선 UI, 월급 배분 사용자 흐름, PWA, 공개 체험 | React · TypeScript · Vite |
| [infra](https://github.com/won-payday/infra) | 개발·운영 환경, 배포, 모니터링 및 복구 설계 | AWS · Docker · Jenkins · Nginx |
| **.github** | 조직 프로필, 공통 개발 규칙 및 협업 템플릿 | Markdown · GitHub |

## Final project & portfolio

[최종 산출물 및 체험 안내](docs/DELIVERABLES.md) · [팀원별 기여와 대표 PR](docs/CONTRIBUTIONS.md) · [기술 설계 및 문제 해결 20개 사례](docs/ENGINEERING.md)

최종 발표 PDF와 서비스 소개 영상은 공개용 검토·게시 후 산출물 안내에 연결합니다. 시연 당시 자료와 현재 개발·운영 상태, 후속 개발 이력을 구분합니다.

## Collaboration

팀 공통 규칙의 원문과 작업별 양식을 한곳에서 확인할 수 있습니다.

| 문서 | 내용 |
| :--- | :--- |
| [개발·협업 컨벤션](CONTRIBUTING.md) | 이슈·브랜치·커밋·PR, 리뷰·병합, 금융·API·DB·AI 개발 규칙 |
| [AI 작업 지침](AGENTS.md) | 작업 범위, 검증, 승인 및 보안 원칙 |
| [Issue 템플릿](.github/ISSUE_TEMPLATE) | 기능·버그·리팩터링·인프라·설정·문서 작업 |
| [PR 템플릿](pull_request_template.md) | 변경 사항, 테스트, AI 사용 범위 및 리뷰 체크리스트 |
| [Claude 작업 지침](CLAUDE.md) · [Copilot 작업 지침](.github/copilot-instructions.md) | 도구별 공통 작업 지침 안내 |

### 개발 흐름

```mermaid
flowchart LR
    I["Issue"] --> B["작업 브랜치"]
    B --> D["구현·검증"]
    D --> P["Pull Request"]
    P --> R["CI·코드 리뷰"]
    R --> M["승인 후 병합"]
```

| 브랜치 | 용도 |
| :--- | :--- |
| `develop` | backend · frontend · infra의 기본 개발 기준 |
| `main` | 애플리케이션 시연·배포 기준 / .github의 기본 브랜치 |
| `feat/#번호-설명`, `fix/`, `docs/` 등 | 이슈 단위 작업 브랜치 |

세부 규칙과 예외, 리뷰 및 릴리스 조건은 [CONTRIBUTING.md](CONTRIBUTING.md)를 따릅니다. main/develop에 직접 push하지 않으며, 조직 공통 문서 변경도 Issue와 PR로 검토합니다.

## Technical documentation

**[PAYDAY 기술 문서 및 문제 해결 사례 통합 인덱스](docs/ENGINEERING.md)** — 백엔드·프론트엔드·인프라 기술 설계와 20개 사례

| 문서 | 확인할 내용 |
| :--- | :--- |
| [백엔드 개발 기준](https://github.com/won-payday/backend/blob/develop/docs/README.md) | 최신 확정 정책, 기능 구현 및 검증 근거 |
| [API 명세](https://github.com/won-payday/backend/blob/develop/docs/api/README.md) | 목표 API 계약과 프론트 연동 가이드 |
| [ERD 관리](https://github.com/won-payday/backend/blob/develop/docs/erd/README.md) | 설계 기준, 변경 이력 및 DB 검증 |
| [프론트엔드 README](https://github.com/won-payday/frontend#readme) | 실행·테스트·화면 개발 안내 |
| [인프라 README](https://github.com/won-payday/infra#readme) | 환경 구성·배포·운영 문서 안내 |

최신 확정 정책, 목표 계약, 실제 코드·PR 병합 및 배포·검증 상태는 서로 구분합니다. 과거 자료를 현행 지침으로 사용하지 않습니다.

## Public repository policy

공개 저장소에 내부 자료의 공유 링크, 비밀값, 내부 접속 정보 및 실제 고객 정보를 게시하지 않습니다. 변경되는 정책과 규칙은 관련 Issue와 PR을 통해 검토하며, 상세 기준은 [개발·협업 컨벤션](CONTRIBUTING.md)을 확인합니다.

---

<div align="center">

[프로젝트 소개로 이동](https://github.com/won-payday) · [조직 공통 규칙](CONTRIBUTING.md)

</div>
