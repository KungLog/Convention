# 쿵로그 개발 컨벤션 v1.9

**확정일 2027-01-01 · 승인자 개발 팀장**
Spring(Java)과 Flutter 팀의 개발·협업 기준이다. [변경 이력](CHANGELOG.md)에서 적용 범위와 미확정 항목을 확인한다.

## 시작하기

- [저장소 권한과 리뷰 기준](docs/conventions/git.md)을 확인한다. 개발자는 두 개발 저장소에서 모두 작업할 수 있다. 기능 PR은 `develop`으로, 배포·공통 기준 반영 PR은 `main`으로 보낸다.

- [ADR-011 · 검증 전 참고 판정과 최소 복원](docs/decisions/ADR-011-relative-and-restore.md)에 따라 상대 판정도 성장·리포트에 반영한다. 백업 기본값은 켜짐이며 최초 확인 전에는 업로드하지 않는다.

- [ADR-010](docs/decisions/ADR-010-measurement-and-reports.md)에서 D-01·02·06·07의 12개 정책을 확정했다. 전체 D-01~07 결정은 완료했으며 측정 정확도와 보정·주변 소리 경고 수치는 검증 전이다.

- [전체 기능 명세서](docs/specifications/functional-specification.md)와 [요구사항 정의서](docs/specifications/requirements.md)에서 기능과 수용 조건을 확인한다. D-03~05는 [ADR-009 백업·세션·탈퇴](docs/decisions/ADR-009-backup-session-deletion.md)에 따라 확정했다.

- Flutter 개발은 [모바일 기술 스택](docs/architecture/flutter-stack.md)과 [ADR-008](docs/decisions/ADR-008-flutter-stack.md)을 따른다. 측정용 패키지는 [소음 측정 PoC 설계안](docs/poc/noise-measurement.md)에 따라 검증할 예정이다.
- [기기 독립 키와 로그인 기기 전환](docs/decisions/ADR-007-device-storage.md)을 적용한다. 기기 변경·재설치 후 같은 계정으로 온라인 로그인하고 해당 계정의 기기 기록 DB가 비어 있을 때만 서버에 백업된 기록을 불러온다. 기존 기록 병합과 충돌 해결은 MVP 이후다.
- [소셜 로그인과 MVP 서버 세션](docs/decisions/ADR-006-authentication.md)에서 플랫폼별 로그인 수단과 토큰 유효기간을 확인한다.
- 서버 구현 전 [백엔드 기술 스택과 ARM64 검증 절차](docs/architecture/backend-stack.md)에서 버전과 사용 범위를 확인한다. [선정 이유와 보류한 도구](docs/decisions/ADR-005-backend-stack.md)
- UMC 데모데이까지 [Raspberry Pi 개발·시연 서버 구성](docs/decisions/ADR-004-demo-server.md)과 [환경별 데이터 분리 기준](docs/conventions/security.md)을 적용한다. 출시 후 운영 환경은 미정이다.
- 앱과 서버가 통신하는 기능은 [API First 절차](docs/conventions/api.md)에 따라 OpenAPI 명세를 합의한 뒤 병렬 개발한다. [설계 결정](docs/decisions/ADR-003-api-first.md)
- [협업 도구와 링크](docs/references/README.md)에서 팀 자료를 찾고 [개발·테스트 환경](docs/references/development.md)에서 실기기와 측정 검증 상태를 확인한다.
- [Codex](AGENTS.md) 또는 [Claude Code](CLAUDE.md) 지침을 읽고 [공통 규칙](docs/conventions/common.md), [AI 작업 절차](docs/conventions/ai-workflow.md), [Git과 리뷰](docs/conventions/git.md)를 적용한다.
- [아키텍처](docs/architecture/README.md), [Spring](docs/conventions/backend.md), [Flutter](docs/conventions/frontend.md), [서비스 정책](docs/policies/README.md)에서 대상 기능의 기준을 확인한다.
- 기능 구현 전 개발 의도를 확인하고 [기능별 Docs](docs/conventions/feature-docs.md)를 작성한다. 장기 작업은 [인수인계](docs/handover/README.md)를 사용한다.

## v1.0 보완 항목

| 번호 | 규칙 | 적용 위치 |
| --- | --- | --- |
| 01 | DB 네이밍·설계·마이그레이션 | [데이터베이스](docs/conventions/database.md) |
| 02 | REST API·멱등성·버전 | [API](docs/conventions/api.md) |
| 03 | 환경과 비밀 관리 | [보안](docs/conventions/security.md) |
| 04 | 자동 검사·병합·배포 | [CI/CD](docs/conventions/ci-cd.md) |
| 05 | Notion·GitHub·Figma 연계 | [협업](docs/conventions/collaboration.md) |
| 06 | 복잡도 검토 | [코드 품질](docs/conventions/code-quality.md) |
| 07 | 주석·문서화 | [코드 품질](docs/conventions/code-quality.md) |
| 08 | 반복 오류 대응 | [AI 작업 절차](docs/conventions/ai-workflow.md) |
| 09 | 에이전트 간 충돌 방지 | [협업](docs/conventions/collaboration.md) |
| 10 | 테스트·QA·완료 조건 | [검증](docs/conventions/testing.md) |
| 11 | 오류 분류와 대응 | [에러 코드](docs/errors/README.md) |
| 12 | 컨벤션 변경 관리 | 아래 절차와 [변경 이력](CHANGELOG.md) |

표의 번호는 이번 보완안의 순번이다. 본문에 남아 있는 기존 01~15 규칙과 구분한다.

## 결정 우선순위와 변경 관리

1. 개발 팀장이 확인한 최신 결정과 그 근거
2. 확정된 서비스 정책
3. 공통 컨벤션과 승인된 [기술 결정](docs/decisions/README.md)
4. Figma와 Notion 기획 자료
5. 검증된 참조 구현
6. 에이전트의 제안

초안은 확정 사항을 덮어쓰지 않는다. 서로 다른 지시가 충돌하면 차이와 영향을 팀장에게 보고하고 해당 결정에 의존하는 변경만 보류한다. 제안은 승인 전 적용하지 않는다.

변경 담당자는 이슈에 변경 전후, 이유, 영향받는 화면·API·데이터, 이전 구현 전환 방법을 기록한다. 구조와 공통 정책의 변경은 ADR에 연결한다. 팀장 승인 후 관련 문서·예시·테스트와 CHANGELOG를 같은 변경 단위로 갱신한다. 폐기된 규칙에는 대체 기준과 적용일을 남긴다. 호환되는 보완은 부 버전, 기존 구현 변경이 필요한 비호환 개정은 주 버전을 올린다.
