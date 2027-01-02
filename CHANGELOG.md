# 개발 컨벤션 변경 이력

## 미배포 · API 계약

- [오류 코드 사전](docs/errors/README.md)에 [Back-End #6](https://github.com/KungLog/Back-End/issues/6)에서 확정한 인증·약관·탈퇴·멱등 처리·백업·복원 오류 19개의 HTTP 상태와 대응 방법을 추가했다.

- [삭제 이력 보존 기준](docs/policies/storage.md)을 확정했다. 현재 백업 세대 동안 본문 없는 이력을 유지하고 이전 세대 요청 차단이 보장되거나 회원이 탈퇴하면 해당 이력을 정리한다. [Back-End #6](https://github.com/KungLog/Back-End/issues/6)

- [기록 PUT 충돌](docs/errors/README.md)을 BACKUP_VERSION_STALE(과거 버전)과 BACKUP_VERSION_CONFLICT(동일 버전의 다른 본문)로 구분했다. BACKUP_002는 일반 충돌로 유지한다. [Back-End #6](https://github.com/KungLog/Back-End/issues/6)

- [B2 보안 규칙](docs/conventions/security.md)에 이전 기기의 탈퇴 확인을 위한 상태 전용 자격 보관 예외와 만료·철회·최소 이력 정리 기준을 반영했다.

- [보안 규칙](docs/conventions/security.md)에 오프라인 로그아웃 시 발급 당시 세션만 종료할 수 있는 자격의 보관 예외와 정리 조건을 명시했다. [Back-End #6](https://github.com/KungLog/Back-End/issues/6) B1-10에 적용한다.

- [공통 오류](docs/conventions/api.md)에 서버 발급 요청 ID, 필드 오류 제공 조건과 FE 분기를 명시했다. 명세 작성자가 [성공 응답 C1~C3](https://github.com/KungLog/Convention/issues/2)를 확정했다. 성공 DTO 직접 반환, 일반 빈 목록의 200과 `[]`, 커서 목록의 필수 `nextCursor`와 종료 시 `null`을 적용한다.

## v1.9 · 2027-01-01 · 개발 팀장 승인

- [GitHub 팀 및 브랜치 정책](docs/conventions/git.md)을 확정했다. 개발 저장소는 전원 Write 이상, 담당 파트 리뷰 필수다. `develop`은 1명, `main`은 2명 승인하며 Convention은 두 브랜치 모두 1명 승인한다.

- [ADR-011](docs/decisions/ADR-011-relative-and-restore.md)에 따라 소음계 검증 전 앱 상대 판정과 참고 안내를 적용한다. 유효한 저장 결과를 성장·리포트에 반영한다. 상대 구간 수치는 PoC에서 정한다.
- 자동 백업 기본 켜짐과 최초 확인을 유지한다. 동일 계정·빈 DB 최소 복원을 A108의 MVP 범위에 넣었다. 병합·충돌 해결은 후속이다.
- 기능 명세와 요구사항은 v0.4로 갱신했다. 기존 ID와 우선순위를 유지하며 구현 전이라 데이터 전환은 없다.

## v1.8 · 2026-12-30 · 개발 팀장 승인

- [ADR-010](docs/decisions/ADR-010-measurement-and-reports.md)으로 D-01·02·06·07의 12개 항목을 승인했다. 승인 시기 입력을 보정 대상 직접 선택으로 변경하고 종류 선택 후 참고 판정, 체감 강도 수정과 변경 버전 백업을 적용한다.
- 주당 최대 한 건의 리포트, 과거 기간 재계산, 기간별 PDF와 30분 묶음, P2 로컬 알림을 [기능 명세서](docs/specifications/functional-specification.md)와 [요구사항 정의서](docs/specifications/requirements.md) v0.3에 반영했다. 기존 구현 전환은 없다.
- 참고 기준과 실제 음압 검증은 구분한다. 기종 보정·주변 소리 경고 수치와 양 OS 동작은 검증 전이다.

## v1.7 · 2026-12-30 · 개발 팀장 승인

- [ADR-009](docs/decisions/ADR-009-backup-session-deletion.md)에서 D-03~05의 10개 항목을 확정했다. 백업 해제와 서버 사본 전체 삭제를 분리하고, 전환 감지 시 이전 기기는 잠그며, 탈퇴 확인 시 해당 계정 데이터를 삭제한다.
- JWT와 DB 세션 검증, 리프레시 회전 및 30일 슬라이딩 만료, 탈퇴 실패 재처리를 [저장 정책](docs/policies/storage.md)과 연동·검증 규칙에 반영했다. 기존 구현 전환은 없다.
- [기능 명세서](docs/specifications/functional-specification.md)와 [요구사항 정의서](docs/specifications/requirements.md)를 v0.2로 갱신했다. D-01·02·06·07은 미결이다.

## 2026-12-29 · PoC 진행 방식 확정

- 개발 팀장이 [소음 측정 PoC](docs/poc/noise-measurement.md)의 진행 순서와 분담 방식을 확정했다. 컨벤션과 API 등 설계를 마친 뒤 별도 요청으로 독립 Flutter 프로젝트에서 구현한다. 실험 조건은 초안이며 컨벤션 버전은 v1.6을 유지한다.

## v1.6 · 2026-12-28 · 개발 팀장 승인

- 양쪽 모바일 환경을 맞추기 위해 [ADR-008](docs/decisions/ADR-008-flutter-stack.md)에서 10개 항목을 승인했다. Flutter 3.50.4, Dart 3.14.4, Android API 24 이상과 iOS 15.0 이상을 초기 앱부터 적용한다. 관련 이슈는 미등록이다.
- [Flutter 기술 스택](docs/architecture/flutter-stack.md)에 빌드 도구, 외부 패키지 18개의 버전·역할과 검증 절차를 기록했다. SDK 릴리스와 패키지 등록 정보를 대조했다. 전체 의존성 해결과 실기기 빌드는 미검증이다.
- record, audio_session, wakelock_plus는 실기기 검증 조건부다. [B202·B203 PoC 설계안](docs/poc/noise-measurement.md)은 별도 초안이며 측정 정책이나 정확도 기준을 변경하지 않는다.

## v1.5 · 2026-12-28 · 개발 팀장 승인

- [ADR-007](docs/decisions/ADR-007-device-storage.md)에서 미정이던 기기 DB 암호화와 다른 기기 로그인 절차를 확정했다. Flutter는 기기·계정별 독립 키로 SQLCipher DB를 보호한다. Spring은 새 기기에서 사용자 확인 후 서버 세션을 전환한다.
- [로그인과 백업](docs/policies/storage.md), [키 관리](docs/conventions/security.md), [검증 기준](docs/conventions/testing.md)을 갱신했다. 기기 변경·재설치 복원은 기존대로 MVP 이후다. 초기 구현부터 적용하며 실제 기기와 서버 연동은 검증 전이다.

## v1.4 · 2026-12-28 · 개발 팀장 승인

- [ADR-006](docs/decisions/ADR-006-authentication.md)에서 Flutter 소셜 SDK와 Spring 자체 인증, 플랫폼별 로그인 수단, 액세스 30분·리프레시 30일, MVP 계정당 한 기기 서버 세션을 확정했다.
- [로그인 정책](docs/policies/storage.md)과 [테스트 기준](docs/conventions/testing.md)을 갱신했다. 두 번째 기기 로그인 처리와 기기 DB 암호화 방식은 미정이다. 실제 구현 및 연동 검증 전이다.

## v1.3 · 2026-12-27 · 개발 팀장 승인

- [ADR-005](docs/decisions/ADR-005-backend-stack.md)에서 미정이던 서버 버전과 라이브러리 선정 기준을 확정했다. 초기 구현부터 Temurin 21, Spring Boot 4.2.1, Gradle 9.9.4와 PostgreSQL 18.7을 적용한다. 관련 이슈는 미등록이다.
- [백엔드 기술 스택](docs/architecture/backend-stack.md)에 BOM 관리, Flyway, Actuator, Lombok과 DTO, 테스트 도구, ARM64 배포 검증을 정리했다. 문서와 공식 버전 정보를 대조했으며 실제 빌드와 기기 검증은 초기 프로젝트 구성 후 진행한다.

## v1.2 · 2026-12-27 · 개발 팀장 승인

- UMC 데모데이까지 비용을 줄이기 위해 미정이던 개발·시연 인프라를 [Raspberry Pi 4 기반 구성](docs/decisions/ADR-004-demo-server.md)으로 확정했다. 관련 이슈는 미등록이다.
- 서버는 JDK 21, Gradle, Spring Boot, Spring Data JPA와 PostgreSQL을 사용한다. Docker Compose와 Cloudflare Tunnel을 적용하고 GitHub Actions로 CI/CD를 구성할 예정이다.
- [장비와 도메인 현황](docs/references/development.md), [환경 분리](docs/conventions/security.md), [배포 검증](docs/conventions/ci-cd.md)을 갱신했다. 기존 서비스 정리와 설치·배포는 별도 작업이다. 실제 서버 성능과 연동은 미검증이다.

## v1.1 · 2026-12-27 · 개발 팀장 승인

- Flutter와 Spring의 병렬 개발을 위해 공통 이슈 본문을 명세로 쓰던 임시 규칙을 [API First](docs/decisions/ADR-003-api-first.md)로 대체했다. 담당자는 BE 초안 작성자와 FE 검토자이며 관련 이슈는 미등록이다.
- 신규·변경 API는 Back-End의 `docs/api/openapi.yaml`에 먼저 작성한다. 이슈에만 있는 계약은 옮긴 뒤 링크로 연결한다. [작성·검토·Prism 검증과 실제 연동 절차](docs/conventions/api.md)를 양쪽에 적용한다.
- 문서의 내부 링크와 규칙 일관성을 확인했다. 도구 설치, 명세 파일 생성, 앱·서버 구현과 연동 검증은 이번 변경에 포함하지 않았다.

## 협업 절차와 참고 자료

- 팀장 승인으로 [버그 접수와 재검증](docs/conventions/collaboration.md#버그-접수와-재검증) 절차를 추가했다. 개발자가 제보를 대신 등록하고 Notion 리포트와 GitHub 이슈를 연결해 재검증 결과까지 기록할 수 있다.

- [협업 도구와 링크](docs/references/README.md)에 개발 팀장이 공유한 KungLog 조직과 Flutter 앱·Spring 서버 저장소 주소를 등록했다.
- 팀장 승인으로 [협업 도구와 링크](docs/references/README.md)와 [개발·테스트 환경](docs/references/development.md)을 추가했다. 기존 정책과 컨벤션 버전은 유지한다.

## v1.0 · 2026-12-27 · 확정

- 승인 및 결정 책임자는 쿵로그 개발 팀장이다. 이전 협업 초안을 첫 공식 문서 버전으로 확정했다. [보완 항목 12개](README.md)를 포함한다.
- 기존에 파트별로 흩어진 검사 예시를 PR 병합 전 필수 검사와 기능 완료 전 QA로 나눴다. AI는 동일 원인의 오류가 반복되면 근거를 다시 확인하고 공유 파일 변경을 조율한다.
- API 예시에 버전 경로와 에러 사전 코드를 적용했다. 기존 예시 AUTH_REQUIRED와 TEMPORARILY_UNAVAILABLE은 각각 AUTH_001과 SERVER_002로 대체했다. 실제 배포된 API 변경 이력은 아니다.
- [기능별 기록과 세션 전환](docs/conventions/ai-workflow.md), [서비스 정책](docs/policies/README.md), [설계 결정](docs/decisions/ADR-002-record-lifecycle.md)을 유지한다.
- 이후 신규 작업에 적용한다. 앱·서버·CI 구현이나 배포를 포함하지 않는다. 미정인 환경 버전과 기술 검증, 개발팀 잠정 정책은 각 원문에 표시한 상태를 유지한다.

다음 개정은 버전, 적용일, 담당자·승인자, 관련 이슈, 이전 기준과 새 기준, 변경 이유, 적용 범위, 전환 방법, 폐기·대체 규칙과 검증 결과를 기록한다.
