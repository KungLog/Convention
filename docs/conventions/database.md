# 데이터베이스 설계와 변경

아래 설계 규칙은 Spring 서버와 Flutter 기기 저장소에 공통으로 적용한다. [서버 구성 결정](../decisions/ADR-004-demo-server.md)에 따라 Spring은 PostgreSQL과 Spring Data JPA를 사용한다. Flutter는 [SQLCipher 기반 SQLite](../decisions/ADR-007-device-storage.md)를 사용하고 DB 파일과 키를 기기·계정별로 분리한다. [Flutter 버전표](../architecture/flutter-stack.md)에 따라 sqflite_sqlcipher와 flutter_secure_storage를 사용한다.

| 대상 | 규칙 | 예시 |
| --- | --- | --- |
| 테이블 | 복수형 snake_case | `measurement_records` |
| 컬럼 | snake_case | `measured_at` |
| 기본키 | `id` | 기기에서 발급한 기록 ID |
| 외래키 | 참조 대상 단수형 + `_id` | `user_id` |
| 시각 | 생성·수정·발생 구분 | `created_at`, `updated_at`, `occurred_at` |
| 참·거짓 | `is_` 또는 `has_` | `is_backup_enabled` |
| 인덱스 | `idx_테이블_컬럼` | `idx_records_occurred_at` |
| 고유 제약 | `uk_테이블_컬럼` | `uk_accounts_provider_subject` |

## 스키마 리뷰

서버는 [Flyway와 PostgreSQL](../architecture/backend-stack.md)로 변경 이력을 관리한다. `src/main/resources/db/migration/`에 `V1__create_users.sql` 형식의 버전별 SQL을 둔다. 파일명은 예시다. `spring.flyway.enabled=true`로 마이그레이션을 적용하고 `spring.jpa.hibernate.ddl-auto=validate`로 엔티티 매핑을 검증한다. Flutter 기기 DB의 마이그레이션 도구는 미정이다.

- ERD 또는 이슈에 각 컬럼의 타입, 단위, 기본값, null 허용 여부, 값 범위, 키와 보관 위치를 기록한다. 관계별로 부모 삭제 시 차단·연쇄 삭제·참조 해제 중 적용할 동작을 명시한다.
- 고유 제약과 소유권 검사를 함께 설계한다. 재전송한 기록 ID는 동일 소유자의 기존 기록과 대조한다. 다른 소유자의 ID와 충돌해도 덮어쓰지 않는다.
- 추가 인덱스는 실제 조회 조건·정렬 순서와 예상 쓰기 비용을 설명한다. 관측한 성능과 추정치를 구분한다.

## v1.7 데이터 수명 주기

[ADR-009](../decisions/ADR-009-backup-session-deletion.md)를 따른다. 기기에서 recordId를 생성하고 version, createdAt, updatedAt과 로컬 syncStatus를 관리한다. 서버는 인증된 소유자·기록 ID·버전으로 중복과 순서를 검사한다. 삭제 이력에는 측정값과 메모를 남기지 않는다. 활성 세션과 탈퇴 실패 작업은 DB에서 관리한다.

## 로컬과 서버 대응 예시

| 의미 | 기기 / JSON / 서버 | 검증 |
| --- | --- | --- |
| 발생 시각 | UTC 시각 / `occurredAt` 문자열 / UTC 시각 | 시간대 변환 후 같은 시점 |
| 유효 측정 시간 | 정수 ms / `durationMs` / 정수 ms | 9,999와 10,000 보존 |
| 1분 평균 | 선택 수치 / `averageDb` / nullable 수치 | 중단 시 null, 0과 구분 |
| 털어놓기 | 기기 전용 / 전송 없음 / 저장 없음 | 백업 DTO에서 제외 |

테이블 생성·변경은 버전이 있는 마이그레이션으로 기록한다. 적용된 파일은 보존한다. PR에 구버전 데이터 변환, 배포 순서, 실패 시 복구, 삭제 영향과 검증 결과를 적는다. 새 설치와 기존 데이터 업그레이드를 모두 시험한다. [기록 정책](../policies/storage.md)을 기준으로 오프라인 대기 기록도 보존한다.

## v1.9 · 최소 복원과 판정 이력

[저장 정책](../policies/storage.md)에 따라 복원 시 소유자와 기록 ID·버전, 판정 방식·단위·당시 기준을 유지한다. 쓰기 직전에도 해당 계정의 기록이 비어 있는지 확인한다. 기존 로컬 기록이나 삭제 대기를 덮어쓰지 않고 실패 시 부분 반영을 남기지 않는다.
