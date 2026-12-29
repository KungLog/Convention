# ADR-005 · 백엔드 버전과 라이브러리 선정

2026-12-27 · 승인 · 승인자 개발 팀장 · 작성 Codex · 관련 이슈 미등록

팀장이 [개발·시연 서버 결정](ADR-004-demo-server.md)에 이어 초기 백엔드 구성 10개 항목을 승인했다. 개발 PC와 CI의 빌드 차이를 줄이고 ARM64 장비에서 실행할 수 있는 구성을 선택했다.

## 결정

1. Eclipse Temurin Java 21 LTS를 사용한다.
2. Spring Boot 4.2.1을 기준으로 구현한다.
3. Gradle 9.9.4 Wrapper와 Groovy DSL로 빌드한다.
4. 서버 DB와 통합 테스트는 PostgreSQL 18.7을 사용한다.
5. 라이브러리별 버전 조정 부담을 줄이기 위해 Spring Boot BOM을 사용한다.
6. Flyway로 스키마 변경 이력을 관리하고 Hibernate는 매핑을 검증한다.
7. Actuator로 서버 상태를 확인한다.
8. DTO는 Java record를 우선 검토하고 Lombok은 용도에 맞춰 제한한다.
9. JUnit Jupiter, Mockito, AssertJ, MockMvc, Spring Security Test와 Testcontainers로 검증한다.
10. 초기 요구사항으로 필요성이 확인되지 않은 도구는 아래와 같이 보류한다.

## 보류한 대안과 적용 범위

- Redis, Kafka, RabbitMQ, Elasticsearch는 캐시·메시지 처리·전문 검색 수요가 확인되면 검토한다. 현재는 한 대의 서버에서 관리할 서비스를 줄인다.
- Kubernetes와 Prometheus·Grafana 도입은 보류한다. 데모 단계는 Docker Compose와 Actuator로 시작한다.
- 복잡한 동적 조회가 필요해지면 QueryDSL을 검토한다. DB 검증은 H2 대신 실제 PostgreSQL을 사용해 SQL과 마이그레이션 동작을 확인한다.
- springdoc-openapi의 코드 기반 명세 생성을 보류한다. [API First](ADR-003-api-first.md)에서 승인한 YAML 원본과 Swagger UI를 유지한다.

## 적용과 검증

초기 프로젝트 생성 시 [백엔드 기술 스택과 검증 절차](../architecture/backend-stack.md)를 적용한다. 현재 전환할 구현은 없다. 실제 빌드·배포, 인증과 소셜 로그인 구조, JVM 메모리 한도, Docker·Compose·cloudflared 버전은 이번 승인 범위에서 제외한다.
