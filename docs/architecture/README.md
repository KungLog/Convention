# 아키텍처와 개발 환경

## 설계 기준

양쪽 모두 기능을 먼저 나누고 기능 안에서 책임을 분리한다. 아래 경로는 모듈 루트 기준이므로 저장소를 분리해도 동일하게 사용한다. 실제 구현이 필요한 폴더만 생성한다.

| 영역 | 팀 설계 | 상세 기준 |
| --- | --- | --- |
| BE | Spring Boot(Java), 기능별 패키지 안의 3계층 | [패키지와 클래스 배치](../conventions/backend.md) |
| 개발·시연 서버 | Raspberry Pi 4 · Docker Compose · Cloudflare Tunnel | [서버 구성과 적용 범위](../decisions/ADR-004-demo-server.md) |
| FE | Flutter, 기능별 MVVM과 Repository | [화면과 위젯 분리](../conventions/frontend.md) |
| FE 상태 관리 | Riverpod, 초기 코드 생성 미사용 | [상태별 선택 기준](../conventions/frontend.md) |
| FE 기기 저장 | SQLCipher 기반 SQLite · 기기와 계정마다 독립된 DB와 키 | [키 관리](../conventions/security.md) · [기기 전환](../policies/storage.md) |
| API First | `KungLog/Back-End`의 `docs/api/openapi.yaml` | [명세 작성과 병렬 개발](../conventions/api.md) |

[설계 결정과 근거](../decisions/ADR-001-feature-structure.md)

## 쿵로그의 기기 저장 경로

측정·기록은 ViewModel → Repository → 기기 저장소 순으로 처리한다. [백업 조건](../policies/storage.md)이 맞으면 별도로 Spring API와 동기화한다. [저장 시점](../policies/measurement.md)과 [화면별 상태](../policies/screens.md)를 먼저 확인한다.

| Flutter 기능 루트 | 책임 |
| --- | --- |
| auth, onboarding, household | 계정, 동의 및 진행 단계, 주거 조건과 적용 시점 |
| home, measurement, judgment | 홈, 마이크·세션 종료, 기준별 참고 판정 |
| record, growth | 기기 기록 관리, 7일 성장 정책과 중복 집계 |
| relief | 때리기·심호흡·털어놓기를 하위 기능으로 분리 |
| report, incident_log | 리포트 계산과 지난 결과, 기기 내 발생일지 PDF |
| backup, notification, settings | 백업 대기열, 알림, 설정과 계정 관리 |

각 기능은 필요할 때 생성한다. 측정·판정·성장·발생일지 집계는 위젯과 독립적으로 테스트할 수 있도록 계산과 정책을 분리한다. 다른 기능의 화면에 의존하지 않는다. Spring은 인증·계정과 기록 백업을 담당한다. 기기 변경·재설치 후 같은 계정으로 온라인 로그인하고 해당 계정의 기기 기록 DB가 비어 있을 때만 서버에 백업된 기록을 불러온다. 기존 기록 병합과 충돌 해결은 MVP 이후다.

## 참조 구현(Reference Implementation)

첫 참조 구현은 **소음 측정 → 판정 → 기기 저장 → 목록 조회**다. 기존 프로필 예시는 폴더 배치 설명에만 사용한다. 실제 앱 코드와 PR은 아직 등록되지 않았다.

| 시나리오 | Flutter | Spring |
| --- | --- | --- |
| 오프라인 측정 | 수집 종료 후 판정과 저장을 분리한다. | 측정 중 요청 없음 |
| 저장 완료 | 정상·중단·수동 유형을 보존하고 목록과 성장을 갱신한다. | 기기 저장에 관여하지 않는다. |
| 백업 | 전송 조건을 확인하고 기록 ID로 재시도한다. | 소유자·중복·수정 순서를 검사하고 결과를 반환한다. |
| 발생일지 | 저장한 기록에서 출력 행을 만들고 한 파일로 내보낸다. | 신청인 정보와 PDF를 받지 않는다. |

### 참조 코드 등록과 사용

1. 첫 구현 전에는 각 파트의 폴더 예시를 기준으로 삼는다. 예시 파일을 실제로 읽었다고 보고하지 않는다.
2. 정상 조회, 저장 성공, 잘못된 입력, 권한 실패, 중복 입력 방지와 실패 후 재시도를 검증한다. 테스트와 실제 연동 결과를 이슈에 남긴다.
3. 리뷰와 연동 검증을 마친 후 아래 표에 실제 경로와 링크를 등록한다. 후속 기능은 등록된 명명법, 상태 처리, API 오류 처리와 테스트 구성을 먼저 확인한다.

| 참조 대상 | 실제 경로 또는 링크 |
| --- | --- |
| Spring 구현과 테스트 | 미등록 |
| Flutter 구현과 테스트 | 미등록 |
| 이슈, API 계약과 검증 결과 | 미등록 |

## 환경 기록표

| 항목 | 팀 기준 버전 | 결정 또는 설정 근거 |
| --- | --- | --- |
| JDK | Eclipse Temurin 21 LTS · 21.0.13.1+2 | [ADR-005](../decisions/ADR-005-backend-stack.md) |
| 서버 Gradle | 9.9.4 · Wrapper · Groovy DSL | [빌드 기준](backend-stack.md) |
| Spring Boot · Spring Data JPA | Boot 4.2.1 · JPA는 Boot BOM 적용 | [의존성 관리](backend-stack.md#의존성-관리) |
| PostgreSQL | 18.7 | [서버 DB 기준](../conventions/database.md) |
| Docker · Docker Compose · cloudflared | 버전 미정 | [서버 환경](../references/development.md) |
| Flutter SDK | 3.50.4 Stable | [ADR-008](../decisions/ADR-008-flutter-stack.md) |
| Dart SDK | 3.14.4 | Flutter 번들 |
| flutter_riverpod | 3.5.0 · 수동 선언 | [패키지 버전표](flutter-stack.md) |
| Android | 최소 API 24 · Gradle 9.5.0 · AGP 9.3.1 | [Flutter 빌드 기준](flutter-stack.md#개발-환경) |
| iOS | 최소 15.0 | [Flutter 빌드 기준](flutter-stack.md#개발-환경) |

## 구조 기록 양식

- 기능 또는 모듈과 담당 범위
- 디렉터리별 책임과 의존 방향
- 입력부터 화면 갱신 또는 HTTP 응답까지의 데이터 흐름
- 대표 구현 경로, 관련 이슈와 [결정 기록](../decisions/README.md)
