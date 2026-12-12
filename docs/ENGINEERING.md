# PAYDAY Engineering · 기술 문서와 문제 해결 사례

[조직 프로필](../profile/README.md) · [공통 저장소 README](../README.md) · [개발 컨벤션](../CONTRIBUTING.md)

> 2026-12-12 정비 기준. 교육용 금융 서비스 PAYDAY의 기술적 설계·구현·문제 해결 근거를 모은 공개 인덱스입니다. 기존 명세의 승인 및 실제 운영 상태를 대체하지 않습니다.

## 1. 기술 문서 지도

| 저장소 | 기술 설계 및 구현 근거 | 문제 해결 사례 | 관련 PR |
| --- | --- | --- | --- |
| [Backend](https://github.com/won-payday/backend) | [금융 계산·AI 검증·DB·트랜잭션·CI·관리자 변경 신호](https://github.com/won-payday/backend/blob/c1388a17dafd40630b1ea2202e1b13705aeb3941/docs/engineering/README.md) | [7개 사례](https://github.com/won-payday/backend/blob/c1388a17dafd40630b1ea2202e1b13705aeb3941/docs/engineering/CASE_STUDIES.md) | [#267](https://github.com/won-payday/backend/pull/267) |
| [Frontend](https://github.com/won-payday/frontend) | [인증·상태 관리·요청 복구·공개 Mock·PWA·SSE·UX](https://github.com/won-payday/frontend/blob/a87dedf394d22134a616f193708fd044a7b9224c/docs/engineering/README.md) | [6개 사례](https://github.com/won-payday/frontend/blob/a87dedf394d22134a616f193708fd044a7b9224c/docs/engineering/CASE_STUDIES.md) | [#334](https://github.com/won-payday/frontend/pull/334) |
| [Infrastructure](https://github.com/won-payday/infra) | [온프레미스·AWS·CI/CD·HA·백업·환경 정합성](https://github.com/won-payday/infra/blob/f54ff56863d5a74cc9aab74b9e9b3b3f86b92aef/docs/engineering/README.md) | [7개 사례](https://github.com/won-payday/infra/blob/f54ff56863d5a74cc9aab74b9e9b3b3f86b92aef/docs/engineering/CASE_STUDIES.md) | [#39](https://github.com/won-payday/infra/pull/39) |

고정 커밋 링크는 위 문서 정비 시점의 내용을 재현하기 위한 것이다. 각 레포 README에서 이후 최신 문서를 탐색할 수 있다. 다른 레포 PR이 아직 기본 브랜치에 병합되지 않았더라도 해당 고정 커밋을 확인할 수 있다.

## 2. 서비스 전체 기술 흐름

```mermaid
flowchart LR
    U["모바일 사용자"] --> FE["Frontend: 입력·세션·상태"]
    FE --> BE["Backend: 금융 검산·AI 판단"]
    BE --> DB["PostgreSQL: 데이터·계획·원장"]
    BE --> LLM["승인된 모델: 전략·설명"]
    DB --> BE
    BE --> FE
    INF["Infra: 배포·접근·복구"] -.-> FE
    INF -.-> BE
    INF -.-> DB
```

금융 계산과 유효성 검증은 Java의 책임이다. AI는 검증된 금융 사실을 기반으로 전략 판단과 설명을 수행한다. 사용자의 계획 적용과 승인, 모의 금융 실행은 별도 단계이며 실제 금융 거래를 실행하지 않는다.

## 3. 교차 영역별 읽는 순서

| 기술 주제 | 읽을 자료 |
| --- | --- |
| 금융 사실과 독립 검산 | [Backend 정책](https://github.com/won-payday/backend/blob/develop/docs/README.md) → Backend BE-02, BE-04 |
| 승인·멱등성·미확정 결과 | Backend BE-03 → Frontend FE-02 → [실행 계약](https://github.com/won-payday/backend/blob/develop/docs/api/EXECUTION_IMPLEMENTATION.md) |
| 브라우저 인증·데이터 격리 | Frontend FE-01, FE-03, FE-04 → [BE 브라우저 인증](https://github.com/won-payday/backend/blob/develop/docs/api/BROWSER_SESSION.md) |
| 다중 WAS 실시간 조회 | Backend BE-07 → Frontend FE-05 → Infrastructure INF-07 |
| DB 정합성과 운영 복구 | Backend BE-01 → Infrastructure INF-06 → [DB 관리 규칙](https://github.com/won-payday/backend/blob/develop/docs/erd/DB_RULES.md) |
| 자동화 및 장애 대응 | Backend BE-06 → Infrastructure INF-01~INF-05 |

사례 ID는 각 레포의 CASE_STUDIES.md에서 찾을 수 있다.

## 4. 실제 검증 결과를 해석하는 방법

| 기록 | 확인된 범위 | 과장하지 말아야 할 부분 |
| --- | --- | --- |
| BE #69 | 초기 39개 테이블·515행, 부정 삽입 18건 거절 및 독립 복원 검증 기록 | 최종 DB 실측치나 운영 복구 성공은 아님 |
| BE #163 | 해당 SHA의 JPA Seed·날짜별 회귀 CI 성공 | 모든 실제 데이터/모델 성공은 아님 |
| BE #150 | 로컬 GPT-5.4-mini P01 READY 약 42초 기록 | 전체 FULL/SECURITY 성공이나 운영 지연은 아님 |
| BE #192 | 고정 Seed와 합성 원안으로 대시보드 500 미재현 | 실모델 경로의 원인 해결로 단정할 수 없음 |
| FE #70 | 제출 브랜치 단위·컴포넌트 114건, Chromium E2E 16건 통과 보고 | 합성 응답 검증; 실제 모델·DEV 통합 별도 |
| Infra #18 | 12/01 Placeholder 장애·DB 승격·S3 복원, 12/02 HTTPS 확인 | 무중단·실서비스 RTO/RPO·최종 배포 증거는 아님 |

근거는 위 사례 문서의 PR·Actions·코드·운영자 기록에 연결되어 있다. 측정값은 해당 날짜, 커밋, 데이터와 환경에만 적용한다.

## 5. 문제 해결 기록 작성 기준

새 사례는 증상과 재현 조건 → 원인(확정/후보) → 검토한 대안 → 실제 조치 → 검증 SHA·테스트·결과 → 재발 방지 및 남은 과제 순서로 작성한다. 수정하지 않은 코드나 미병합 후보를 완료된 작업으로 적지 않는다. 코드 리뷰·CI·실제 배포·실환경 관측을 구분하며, 실패·NOT_RUN·재현 불가도 유효한 조사 기록으로 남긴다.

## 6. 현재 운영 및 인수 경계

- frontend/backend/infra의 기본 개발 브랜치와 발표용 main은 다를 수 있다. 최종 운영 이미지, 설정, 실제 모델 및 서비스 상태는 별도 확인 대상이다.
- 인프라 운영 문서·운영 번들 [#18](https://github.com/won-payday/infra/pull/18)·[#22](https://github.com/won-payday/infra/pull/22)는 기준일 미병합 Draft였다. [#29](https://github.com/won-payday/infra/pull/29)·[#33](https://github.com/won-payday/infra/pull/33)의 후속 설정 역시 별도 적용 검증이 필요하다.
- 내부 기획·산출물의 승인과 현재 데이터 및 실제 고객/운영 증빙은 이 공개 인덱스의 범위 밖이다. 내부 자료 링크·접속 정보·인증 정보는 공개하지 않는다.
