# ADR-003 · OpenAPI 명세를 먼저 합의하는 병렬 개발

2026-12-27 · 승인 · 승인자 개발 팀장 · 작성 Codex · 관련 이슈 미등록

개발 팀장이 Flutter와 Spring의 동시 개발을 요청하고 API First 구성과 저장 위치를 승인했다.

## 결정과 근거

서버 구현이 끝나기 전에 Flutter에서 HTTP 요청과 응답을 검증할 수 있도록 [Back-End 저장소](https://github.com/KungLog/Back-End)의 `docs/api/openapi.yaml`을 원본으로 정했다. BE가 Swagger Editor로 작성하고 양쪽이 Swagger UI로 검토한다. FE는 Prism으로 모의 응답을 받아 개발한다.

Spring 코드에서 명세를 생성하면 구현 결과를 문서화하기 쉽지만 초기 계약을 미리 공유하기 어렵다. 전용 저장소는 양쪽이 독립적으로 검토하기 쉽지만 별도 저장소를 관리해야 한다. 기존 서버 저장소를 사용하므로 FE도 명세와 변경 내역을 열람할 수 있어야 한다.

## 적용과 검증

기존 공통 이슈 본문을 명세로 쓰던 임시 규칙을 대체한다. 이슈에만 있는 계약은 구현 전에 OpenAPI로 옮기고 이슈에서 합의한 버전을 연결한다. 실제 명세 파일과 도구 환경은 초기 구현 때 구성한다.

[API 작성 절차](../conventions/api.md)에 따라 모의 응답과 실제 서버 결과를 각각 확인한다. [기능별 구조](ADR-001-feature-structure.md)와 [기기 저장 정책](ADR-002-record-lifecycle.md)은 유지한다.
