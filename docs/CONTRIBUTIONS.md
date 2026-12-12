# PAYDAY · 팀원별 기여와 협업

[조직 프로필](../profile/README.md) · [공통 개발 규칙](../CONTRIBUTING.md) · [기술 사례 20개](ENGINEERING.md)

> 2026-12-10 최종 발표 및 12/13 GitHub 공개 자료 기준. 담당 영역은 팀 역할과 구현 과정에서 확인한 대표 기여입니다. PR 작성자는 해당 변경의 제출자이며 모든 설계·검토·협업 기여를 단독으로 수행했다는 뜻이 아닙니다. 아래는 기여 순위나 전체 PR 목록이 아닙니다.

## 역할 및 대표 기술적 기여

| 팀원 | 팀 역할 및 담당 | 대표 구현·기여 근거 |
| --- | --- | --- |
| [이채원](https://github.com/cheiwonlee) | PL · 백엔드·DB·AI·금융 데이터, 독립 검산, 기술 산출물, 공통 개발 환경 및 시연 지원 | 금융상품·Seed [BE #60](https://github.com/won-payday/backend/pull/60), AI 계약·검증 [BE #52](https://github.com/won-payday/backend/pull/52)·[BE #103](https://github.com/won-payday/backend/pull/103), 독립 검산 [BE #163](https://github.com/won-payday/backend/pull/163), 모의 거래 [BE #118](https://github.com/won-payday/backend/pull/118), 공개 체험 경계 [FE #163](https://github.com/won-payday/frontend/pull/163) |
| [최낙준](https://github.com/nakknock2) | PM · 서비스 기획·요구사항 및 BP, 기능 명세, 핵심 월급 배분·AI 분석·계획·실행 화면 및 통합, 발표 기획 | 화면 통합 [FE #60](https://github.com/won-payday/frontend/pull/60), 동의/금융 조회 [FE #64](https://github.com/won-payday/frontend/pull/64)·[FE #66](https://github.com/won-payday/frontend/pull/66), 분석·배분·실행 연동 [FE #70](https://github.com/won-payday/frontend/pull/70) |
| [성루비](https://github.com/quipu1) | 인프라·DevOps · DEV/AWS 구성, CI/CD, HA·복구, 관측, 인증·AI·FE/BE 통합 안정화 및 기술 발표 | 인프라 협업 [Infra #11](https://github.com/won-payday/infra/pull/11), 운영 설계/검증 [Infra #18](https://github.com/won-payday/infra/pull/18)·운영 코드 [Infra #22](https://github.com/won-payday/infra/pull/22)(미병합 작업본), AI 모델 설정 [BE #218](https://github.com/won-payday/backend/pull/218), 시연 릴리스 [BE #219](https://github.com/won-payday/backend/pull/219), PWA 진입 [FE #296](https://github.com/won-payday/frontend/pull/296) |
| [박은비](https://github.com/eunbii0) | UI/UX 디자인 · 금융기관 연결·자산·최초 설정·대시보드·캘린더·회원가입, 초기 DB 및 AI 조사 | 초기 DB [BE #10](https://github.com/won-payday/backend/pull/10)·[BE #12](https://github.com/won-payday/backend/pull/12) (이전 기획 이력), 대시보드·캘린더 [FE #48](https://github.com/won-payday/frontend/pull/48), 공통 UI [FE #67](https://github.com/won-payday/frontend/pull/67)·[FE #79](https://github.com/won-payday/frontend/pull/79), 회원가입 [FE #85](https://github.com/won-payday/frontend/pull/85) |
| [박신영](https://github.com/psy0314) | 기획·프론트엔드 · 금융 API 조사, 초기 로그인·은행 홈·메뉴·동의 화면, 입력 및 화면 사용성 개선 | 초기 화면 [FE #33](https://github.com/won-payday/frontend/pull/33), 로그인 복귀 [FE #52](https://github.com/won-payday/frontend/pull/52), 금액 입력 [FE #298](https://github.com/won-payday/frontend/pull/298)·[FE #300](https://github.com/won-payday/frontend/pull/300), 로딩 UX [FE #302](https://github.com/won-payday/frontend/pull/302)·[FE #328](https://github.com/won-payday/frontend/pull/328) |

## 기능 영역별 협업

이 표는 담당 및 협업 관계를 요약한 것입니다. 실제 기여는 각 변경 이력과 설계·검증 기록에서 확인할 수 있습니다.

| 기능 영역 | 주요 기여 및 협업 |
| --- | --- |
| 서비스 기획과 요구사항 | 최낙준(PM), 이채원(PL/기술 계약), 박신영·박은비·성루비(리서치·디자인·기술 검토) |
| UI/UX 및 사용자 여정 | 박은비(디자인·주요 화면), 최낙준(핵심 흐름·통합), 박신영(진입·입력), 성루비(디자인·통합 안정화), 이채원(Mock·관리자) |
| 금융 데이터·API·DB·AI | 이채원(주요 구현·검산), 박은비(초기 모델·AI 조사), 성루비(운영·공급자·통합), 최낙준·박신영(FE 연동·금융 리서치) |
| 인프라와 배포·복구 | 성루비(주요 설계·구축), 이채원(DB/BE 연동·시연·리뷰), FE 담당자(통합 검증) |
| 시연과 품질 | 전원. 발표용 main과 개발 develop의 변경, PR CI, 실제 환경 검증은 별도 관리 |

## 해석 원칙

- Squash merge, 공동 작업, 리뷰, 회의, 기획·디자인 산출물의 특성상 커밋·PR 개수로 기여도를 순위화하지 않습니다.
- 초기 Life Planning 설계, PAYDAY 전환 이후 구현, 미병합 운영 작업본을 구분합니다.
- 대표 PR 링크는 공개 가능한 기술 근거이며 내부 회의·스프레드시트·Notion 원본 링크는 공개하지 않습니다.
- 전체 프로젝트의 현재 구현/검증 범위는 각 저장소 README와 [기술 문서](ENGINEERING.md)를 참고합니다.
