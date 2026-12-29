# ADR-008 · Flutter 버전과 모바일 라이브러리

2026-12-28 · 승인 · 승인자 개발 팀장 · 작성 Codex · 관련 이슈 미등록

개발 팀장이 Android와 iOS 공동 개발을 위한 아래 10개 항목을 승인했다. [기능별 구조](ADR-001-feature-structure.md), [인증](ADR-006-authentication.md), [기기별 독립 키](ADR-007-device-storage.md)를 구현할 때 [버전표와 검증 절차](../architecture/flutter-stack.md)를 적용한다.

## 결정

1. Flutter 3.50.4 Stable과 번들 Dart 3.14.4를 사용한다.
2. 최소 지원 범위는 Android API 24, iOS 15.0으로 정한다.
3. Flutter 템플릿의 Android 빌드 도구 버전을 유지한다.
4. flutter_riverpod 3.5.0을 수동 선언하고 go_router 18.2.1로 화면 이동을 관리한다.
5. dio 5.11.1로 HTTP 통신과 인증 오류 처리를 통합한다.
6. sqflite_sqlcipher와 flutter_secure_storage로 DB와 키를 분리한다.
7. kakao_flutter_sdk_user와 sign_in_with_apple로 플랫폼별 로그인 정책을 구현한다.
8. record, audio_session, wakelock_plus는 [실기기 PoC](../poc/noise-measurement.md) 통과를 조건으로 선정한다.
9. pdf와 printing으로 기기에서 발생일지를 생성하고 표시한다.
10. SDK 테스트 도구와 mocktail, flutter_lints를 사용한다. 날짜·ID·경로·SVG 처리는 버전표의 유틸리티를 사용한다.

## 대안과 적용 범위

- 상태 관리와 의존성 주입이 겹치는 get, get_it, flutter_bloc은 보류한다. 초기 수동 선언 원칙에 따라 riverpod_generator, riverpod_annotation, build_runner, freezed, json_serializable, retrofit도 보류한다.
- 일반 sqflite는 iOS의 SQLCipher 의존성과 충돌할 수 있다. 로그인은 Spring 검증을 유지하므로 firebase_auth 도입을 보류한다.
- 마이크 권한은 record로, PDF 공유는 printing으로 시작한다. permission_handler와 share_plus는 추가 요구가 있을 때 검토한다. 연결 여부는 실제 요청 결과를 기준으로 판단해 connectivity_plus를 보류한다.
- noise_meter 도입은 보류하고 PCM 입력부터 기기별 차이를 검증한다. 기본 플러그인만으로 즉시 중단을 보장할 수 있는지는 미확인이다.

기존 구현의 전환 작업은 없다. 초기 프로젝트 생성 후 양쪽 빌드와 기기 테스트 결과를 기록한다. 조건부 패키지가 정책을 충족하지 못하면 실패 사례를 근거로 대안을 검토하며 서비스 정책을 임의로 바꾸지 않는다.
