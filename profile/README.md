<div align="center">

# 우리WON 페이데이 · PAYDAY

<img src="assets/payday-hero.svg" alt="월급날, 세 친구와 함께 — PAYDAY 서비스와 푸딩, 위비, 두지" width="100%" />

**월급날, 세 친구와 함께.**

이번 월급에서 얼마를 남기고, 얼마를 어디로 옮길까?

2030 직장인을 위한 AI 기반 개인화 월급 배분 서비스

[서비스 주소](https://wonpayday.site/) · [공개 Mock 체험](https://payday-intro.vercel.app/demo/payday/intro) · [Backend](https://github.com/won-payday/backend) · [Frontend](https://github.com/won-payday/frontend) · [Infrastructure](https://github.com/won-payday/infra)

우리WON 청년 IT 아카데미 · B반 2팀 WLP · 최종 프로젝트 (2026)

</div>

> 본 프로젝트는 교육용 금융 서비스 프로토타입입니다. 합성 고객 데이터와 모의 금융기관·거래를 사용하며 실제 금융 거래를 실행하지 않습니다. 공개 Mock 체험은 고정된 데이터와 AI 응답을 사용하는 별도 체험 경로입니다. 서비스 주소의 현재 운영 가능 여부는 별도 확인이 필요합니다.

## 01. 우리가 해결하려는 문제

월급은 한 번 들어오지만 생활비, 대출 상환, 저축, 투자 등 지출과 금융 목표는 여러 날짜에 걸쳐 발생합니다. PAYDAY는 고객의 급여와 정기지출, 보유 금융상품 및 약정을 함께 고려하여 이번 월급의 선택한 금액을 배분할 수 있도록 돕습니다.

### 세 친구가 제안하는 서로 다른 전략

| 푸딩 · 안전 | 위비 · 균형 | 두지 · 성장 |
| :--- | :--- | :--- |
| 안정적인 생활과 필수 지출을 우선 고려 | 생활 안정과 자산 형성의 균형 고려 | 장기적인 자산 성장 기회를 고려 |

세 캐릭터는 동일한 금융 사실을 바탕으로 서로 다른 우선순위의 전략을 제안합니다. 사용자는 후보를 비교하고 선택·수정한 뒤 모의 실행을 진행합니다.

## 02. 서비스 흐름

![최종 발표 영상 발췌 — 자산 조회, 월급 확인, 배분안 비교, 모의 실행, 대시보드](assets/service-journey.jpg)

> 최종 발표 자료에서 발췌한 합성 금융 데이터·모의 거래 화면입니다. 현재 배포 화면과는 차이가 있을 수 있습니다.

```mermaid
flowchart LR
    A["금융정보 동의·기관 연결"] --> B["자산 조회·급여 및 정기지출 설정"]
    B --> C["월급 입금·배분 원금 선택"]
    C --> D["공통 분석·세 친구의 회의"]
    D --> E["배분안 비교·선택·수정"]
    E --> F["승인·모의 실행"]
    F --> G["대시보드·금융 캘린더"]
```

## 03. 기술적 특징

| 설계 원칙 | 구현 방향 |
| --- | --- |
| 금융 계산과 AI의 책임 분리 | Java가 금융 조건·원화 금액·합계·한도를 계산하고 검증합니다. AI는 검증된 사실을 바탕으로 전략을 비교하고 설명합니다. |
| 현실적인 금융 데이터 | 금융상품 공시 정보와 약정을 조사하여 상품·고객 계약·거래 데이터를 구분하고 합성 고객 시나리오를 구축했습니다. |
| 독립 검산 | 구현 결과와 별도로 작성한 금융 기대값 및 날짜별 시나리오를 사용해 계산 결과를 검증합니다. |
| 안전한 모의 실행 | 승인 버전, 소유권, 실행 요청의 멱등성 및 거래 원장 관리를 통해 중복 실행과 데이터 불일치를 방지하는 구조입니다. |
| 운영 및 협업 | GitHub Actions, 코드 리뷰, Jenkins 기반 배포 설계 및 AWS 이중화·장애 복구 구성을 활용했습니다. |

### 최종 발표에서 소개한 기술 성과

| **1,790개** | **99.68%** | **18/18건** | **2개 AZ** |
| :---: | :---: | :---: | :---: |
| 합성 데이터 정적 검증 시나리오 | 공통 분석 출력 토큰 감소 | 초기 DB 부정 삽입 거절 | AWS 운영 설계 |

고객 유형 5종 × 358일의 정적 검증 범위, 개별 공통 분석 호출(15,518 → 49 출력 토큰), 12/02 초기 ERD v2.1 부정 데이터 검증, 비용을 고려한 AWS Multi-AZ 설계입니다. 실모델 전체 분석·운영 성능·실제 배포 가용성을 보장하는 수치가 아닙니다. [백엔드 기술 사례](https://github.com/won-payday/backend/blob/develop/docs/engineering/CASE_STUDIES.md) · [인프라 검증 범위](https://github.com/won-payday/infra#05-validation--evidence)

## 04. 시스템 구성

```mermaid
flowchart TD
    U["사용자 · 모바일 PWA"] --> W["React · TypeScript"]
    W --> B["Spring Boot REST API"]
    B --> J["Java 금융 계산·검증"]
    B --> A["AI 오케스트레이션"]
    A --> L["LLM 공급자"]
    A --> J
    B --> P[("PostgreSQL")]
    B --> M["모의 금융기관 데이터"]
    C["GitHub Actions · Jenkins · Docker"] -.-> W
    C -.-> B
```

위 그림은 애플리케이션 책임을 나타내는 개념도이며 실제 배포 토폴로지나 현재 운영 상태를 나타내지 않습니다.

| 영역 | 기술 |
| --- | --- |
| Frontend | React, TypeScript, Vite, TanStack Query, PWA |
| Backend | Java 21, Spring Boot, Spring AI, Spring Data JPA, Spring Security |
| Database | PostgreSQL |
| AI | LLM 공급자 추상화, 구조화된 응답 계약, Java 검증 |
| Test & Collaboration | JUnit, Vitest, Playwright, GitHub Actions, CodeRabbit |
| Infrastructure | Docker, Jenkins, Nginx, AWS, CloudFormation |

## 05. 저장소 및 기술 문서

**[최종 산출물 및 서비스 체험](../docs/DELIVERABLES.md) · [팀원별 기여와 대표 PR](../docs/CONTRIBUTIONS.md)**

**[기술 설계와 트러블슈팅 20개 사례](../docs/ENGINEERING.md)** — 실제 코드·PR·검증 기록을 연결한 기술 문서 인덱스

| Repository | 주요 내용 |
| --- | --- |
| [backend](https://github.com/won-payday/backend) | REST API, 금융 계산, AI 분석, DB 및 거래 실행 |
| [frontend](https://github.com/won-payday/frontend) | 모바일 우선 화면, 사용자 흐름, PWA, 공개 체험 |
| [infra](https://github.com/won-payday/infra) | 개발·운영 환경, CI/CD, 시스템 구성 및 복구 설계 |
| [.github](https://github.com/won-payday/.github) | 조직 공통 개발 규칙, 이슈·PR 템플릿 |

- [백엔드 개발 문서](https://github.com/won-payday/backend/blob/develop/docs/README.md)
- [API 문서](https://github.com/won-payday/backend/blob/develop/docs/api/README.md)
- [ERD 관리 문서](https://github.com/won-payday/backend/blob/develop/docs/erd/README.md)
- [조직 개발·협업 컨벤션](https://github.com/won-payday/.github/blob/main/CONTRIBUTING.md)

`develop`은 개발 기준, `main`은 시연·배포 기준 브랜치입니다. 코드 병합 상태, 실제 운영 배포 및 검증 상태는 서로 구분합니다.

## 06. Team WLP

| 팀원 | 역할 | 주요 기여 |
| --- | --- | --- |
| [이채원](https://github.com/cheiwonlee) | PL · Backend · AI & Data Engineering | 금융상품 리서치 및 데이터 구축, DB·API 설계, Java 금융 계산, AI 오케스트레이션·검증, 독립 검산, 모의 실행, 개발 산출물·협업 체계 및 관리자·시연 기능 |
| [최낙준](https://github.com/nakknock2) | PM · Service Planning · Frontend | 프로젝트 관리, 서비스 기획·리서치, 요구사항·BP·기능 명세, 핵심 월급 배분 화면 및 API 연동, 발표·시연 기획 |
| [성루비](https://github.com/quipu1) | Infrastructure · DevOps · Full-stack | DEV·AWS 인프라, CI/CD, 이중화·복구, 모니터링, 인증·AI 운영, FE/BE 연동·안정화, PWA 및 기술 발표 |
| [박은비](https://github.com/eunbii0) | UI/UX Design · Frontend | UI/UX 및 프로토타입, 금융기관 연결·자산 조회·최초 설정·대시보드·캘린더·회원가입 화면, 초기 DB 모델링·AI 기술 조사 |
| [박신영](https://github.com/psy0314) | Frontend | 마이데이터·금융 API 조사, 로그인·홈·메뉴·금융정보 동의 초기 화면, 금액 입력 및 화면 사용성 개선 |

기획 변경과 개발 상황에 따라 담당 범위를 조정하며 코드 리뷰, 기능 연동 및 테스트를 통해 협업했습니다. [기능 영역별 협업 및 팀원별 대표 PR](../docs/CONTRIBUTIONS.md)에서 근거를 확인할 수 있습니다. PR 수를 기여도 순위로 해석하지 않습니다.
