# 쿵로그 백엔드 기술 스택

개발 팀장이 승인한 v1.3 초기 구현 기준이다. [ADR-005](../decisions/ADR-005-backend-stack.md)에 선정 이유와 보류 범위를 기록했다. 아래 버전은 설치 계획이며 빌드·배포 결과는 아직 없다.

## 빌드와 실행 환경

| 항목 | 기준 | 적용 위치 |
| --- | --- | --- |
| Java | Eclipse Temurin 21 LTS, 초기 기준 21.0.13.1+2 | 개발 PC와 CI는 JDK, 서버 실행 이미지는 JRE |
| Spring Boot | 4.2.1 | `org.springframework.boot` 플러그인과 같은 버전의 BOM |
| Gradle | 9.9.4 · Groovy DSL | `build.gradle`과 Gradle Wrapper 사용 |
| PostgreSQL | 18.7 | 개발·시연 서버와 통합 테스트에서 같은 버전 사용 |

[Spring Boot 4.2.1 요구사항](https://github.com/spring-projects/spring-boot/blob/v4.2.1/documentation/spring-boot-docs/src/docs/antora/modules/ROOT/pages/system-requirements.adoc)과 [Gradle 호환 표](https://docs.gradle.org/current/userguide/compatibility.html)를 기준으로 Java 21과 Gradle 9.x 조합을 선정했다. [PostgreSQL 지원 정책](https://www.postgresql.org/support/versioning/)과 [Flyway의 PostgreSQL 지원 범위](https://documentation.red-gate.com/fd/postgresql-database-277579325.html)를 함께 확인한다.

## 의존성 관리

BOM(Bill of Materials)은 연관된 라이브러리에 적용할 버전을 모은 목록이다. Gradle에서 [Spring Boot BOM](https://docs.spring.io/spring-boot/gradle-plugin/managing-dependencies.html)을 적용하고 관리 대상의 버전을 개별 선언하지 않는다. 아래 숫자는 Boot 4.2.1의 [의존성 정의](https://github.com/spring-projects/spring-boot/blob/v4.2.1/platform/spring-boot-dependencies/build.gradle)와 [버전 속성](https://github.com/spring-projects/spring-boot/blob/v4.2.1/gradle.properties)을 대조하기 위한 값이다. Boot 변경 시 실제로 선택된 버전을 다시 확인한다.

| 역할 | Gradle 의존성 | 버전과 적용 기준 |
| --- | --- | --- |
| REST API와 요청 검증 | `spring-boot-starter-webmvc`, `spring-boot-starter-validation` | Spring Framework 7.1.1. 요청 DTO의 필수값과 길이를 검증한다. |
| 인증·인가 기반 | `spring-boot-starter-security` | Spring Security 7.2.1. [소셜 로그인과 세션 결정](../decisions/ADR-006-authentication.md)을 적용한다. [ADR-009](../decisions/ADR-009-backup-session-deletion.md)에 따라 JWT·회전형 리프레시 토큰과 DB 세션을 사용한다. |
| 영속성 | `spring-boot-starter-data-jpa` | Spring Data BOM 2026.1.1, Hibernate 7.4.18.Final, HikariCP 7.1.0 |
| DB 연결 | `org.postgresql:postgresql` | 42.7.15 · 런타임 드라이버 |
| DB 변경 | `spring-boot-starter-flyway`, `org.flywaydb:flyway-database-postgresql` | Flyway 12.11.0 · [마이그레이션 규칙](../conventions/database.md) |
| 상태 확인 | `spring-boot-starter-actuator` | [Actuator](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)로 상태를 확인한다. 외부에는 상세 정보와 관리 지표를 공개하지 않는다. |
| 반복 코드 감소 | `org.projectlombok:lombok` | 1.18.48 · `compileOnly`와 `annotationProcessor`에 적용. [사용 범위](../conventions/backend.md) 참조 |

표에서 `spring-boot-starter-`로 시작하는 의존성의 그룹은 `org.springframework.boot`다. 각 스타터가 가져오는 구현체를 버전 고정 목적으로 중복 추가하지 않는다.

## 테스트 구성

| 검증 범위 | 도구 | 쿵로그 검증 예시 |
| --- | --- | --- |
| 단위 테스트 | JUnit Jupiter 6.1.3, Mockito 5.24.0, AssertJ 3.27.7 | 오래된 백업 요청이 최신 기록을 덮어쓰지 않는지 검증 |
| HTTP 계약과 권한 | MockMvc, Spring Security Test | 합의된 상태 코드와 오류 본문, 다른 계정의 기록 접근 거부 확인 |
| DB 통합 | [Testcontainers 2.0.5](https://java.testcontainers.org/modules/databases/postgres/)의 `org.testcontainers:testcontainers-postgresql` | PostgreSQL 18.7에서 Flyway 적용, 중복 저장 방지와 삭제 후 재전송 확인 |

테스트 의존성은 테스트 범위에만 둔다. Docker를 사용할 수 있는 개발 PC와 CI에서 통합 테스트를 실행하고, Raspberry Pi에서는 배포한 서버와 앱의 실제 연동을 검증한다.

## ARM64 배포 검증

[Temurin 이미지 목록](https://github.com/docker-library/official-images/blob/master/library/eclipse-temurin)과 [PostgreSQL 이미지 목록](https://github.com/docker-library/official-images/blob/master/library/postgres)의 `arm64v8` 지원을 기준으로 다음 태그를 선정했다.

| 용도 | 이미지 |
| --- | --- |
| 컨테이너에서 빌드하는 경우 | `eclipse-temurin:21.0.13.1_2-jdk-noble` |
| Spring Boot 실행 | `eclipse-temurin:21.0.13.1_2-jre-noble` |
| 서버 DB | `postgres:18.7-bookworm` |

1. 개발 PC와 CI에서 `java -version`과 Wrapper의 `--version`을 [환경 기록표](README.md#환경-기록표)와 대조한다. `dependencies --configuration runtimeClasspath`와 `dependencies --configuration testRuntimeClasspath`를 Wrapper로 실행해 실제 의존성을 기록한다.
2. Raspberry Pi에서 `uname -m`과 `/etc/os-release`로 ARM64와 OS 릴리스를 확인한다. [Docker 설치 기준](https://docs.docker.com/engine/install/raspberry-pi-os/)에 따라 Debian arm64 지원 여부를 대조한다.
3. 배포할 앱·DB·터널 이미지에 `linux/arm64`가 있는지 확인한다. Compose로 실행한 뒤 Flyway 적용과 Hibernate 검증, `/actuator/health` 응답을 내부에서 확인한다.
4. [PostgreSQL 18 공식 이미지 안내](https://hub.docker.com/_/postgres)에 따라 데이터 볼륨을 `/var/lib/postgresql`에 연결한다. 테스트 기록을 저장하고 볼륨을 유지한 채 컨테이너를 재생성해 기록이 남는지 확인한다.
5. [배포 검증](../conventions/ci-cd.md)에 따라 실제 로그인과 백업, 개발·시연 데이터 분리, 메모리와 저장 공간을 점검한다. 이미지 제공 여부와 실기기 실행 결과를 별도로 기록한다.
