# PAYDAY · 최종 산출물 및 포트폴리오 안내

[조직 프로필](../profile/README.md) · [팀원별 기여](CONTRIBUTIONS.md) · [기술 문서](ENGINEERING.md)

최종 발표: 2026-12-10 · 우리WON 청년 IT 아카데미 B반 2팀 WLP

## 서비스 및 발표

| 산출물 | 접근 및 범위 |
| --- | --- |
| 서버 연동 서비스 | [서비스 주소](https://wonpayday.site/) — 현재 운영·접근 가능 여부 별도 확인 |
| 공개 Mock | [체험하기](https://payday-intro.vercel.app/demo/payday/intro) — 고정 합성 데이터·사전 구성 응답, 실제 금융 API 및 푸시 미호출 |
| 최종 발표 PDF (공개본) | 원본 HTML의 공개 검토 및 PDF 변환, 행사 QR·운영 콘솔·비밀정보 제외 후 별도 게시 예정. 현재 게시 링크 미등록 |
| 서비스 소개 영상 | 2026 최종 제출 소개 영상 공개 예정. 실제 업로드와 공개 링크 확인 후 연결. 발표 시연 GIF와 별개 |
| 시연 화면 | [화면 요약](https://github.com/won-payday/frontend/blob/develop/docs/images/service-journey.jpg) · [시연 GIF](https://github.com/won-payday/frontend/blob/develop/docs/images/service-demo.gif) — 발표 자료 발췌 |

## 개발 산출물 탐색

| 구분 | 공개 가능한 근거 |
| --- | --- |
| 요구사항 및 기능 | [서비스 흐름](../profile/README.md#02-서비스-흐름) · [백엔드 개발 기준](https://github.com/won-payday/backend/blob/develop/docs/README.md) · [프론트 README](https://github.com/won-payday/frontend#readme) |
| 시스템·소프트웨어 구조 | [BE 설계](https://github.com/won-payday/backend/blob/develop/docs/engineering/README.md) · [Infra 설계](https://github.com/won-payday/infra/blob/develop/docs/engineering/README.md) |
| REST API | [API 계약](https://github.com/won-payday/backend/blob/develop/docs/api/README.md) · [OpenAPI](https://github.com/won-payday/backend/blob/develop/docs/api/openapi.yaml) |
| DB 및 검산 | [ERD](https://github.com/won-payday/backend/blob/develop/docs/erd/README.md) · [Seed](https://github.com/won-payday/backend/blob/develop/docs/seed/v2.1/README.md) · [독립 기대값](https://github.com/won-payday/backend/blob/develop/src/test/resources/fixtures/verification/v2.1/selected-principal-remaining-expected.json) |
| AI 설계 | [AI 계약](https://github.com/won-payday/backend/blob/develop/docs/ai/personas-v5/README.md) · [LLM 분리](https://github.com/won-payday/backend/blob/develop/docs/architecture/LLM_PORTABILITY.md) |
| 테스트 및 운영 | [기술 사례 통합 인덱스](ENGINEERING.md) · [BE 제출 기록](https://github.com/won-payday/backend/blob/develop/docs/FINAL_DELIVERY.md) · [FE 테스트](https://github.com/won-payday/frontend/blob/develop/docs/testing.md) |
| 협업과 기여 | [공통 컨벤션](../CONTRIBUTING.md) · [기여 근거](CONTRIBUTIONS.md) |

내부 요구사항·BP·단계별 기능·테스트 시트는 팀 내부 원본을 보존합니다. 이 안내는 원본의 모든 행을 공개하거나 최신 운영 인수를 보증하는 문서가 아닙니다.

## 최종 발표와 후속 개발 구분

- **발표 기준**: 12/10 발표 자료 및 시연용 main의 코드/검증 기록. 실제 운영 이미지 digest와 배포 SHA 확인 전 새로운 발표 태그를 확정하지 않습니다.
- **현재 개발 기준**: develop의 코드와 문서. 발표용 main의 별도 hotfix 및 미병합 PR이 모두 반영됐다고 가정하지 않습니다.
- **후속 개발**: 미완료 기능, 재현 미확정 장애, main→develop 동기화, 실제 운영 검증 등은 기존 Issue/PR과 자료를 보존하여 별도 후속 작업으로 관리합니다. 일괄 종료하지 않으며 담당·완료 기준·근거를 확인합니다.
- **공개 제한**: 행사 전용 접속 주소·QR, 내부 업무 링크, 운영자 인증정보, 실제 고객 정보는 공개 PDF·영상·README에 포함하지 않습니다. 현재 실제 배포·모델 가용성·운영 비용은 별도 증빙으로 확인합니다.
