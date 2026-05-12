# 10. Testing and CI Guide

## 검증 원칙

AI가 만든 결과를 그대로 신뢰하지 않는다. 검증 장치를 신뢰한다.

권장 검증 순서:

```text
format -> lint -> typecheck -> unit -> integration -> architecture -> e2e
```

## 테스트 우선순위

- 권한 테스트
- 상태 전이 테스트
- 입력 검증 테스트
- 유스케이스 테스트
- API 응답 테스트
- 주요 화면 E2E 테스트

## TDD 흐름

```text
1. 실패하는 테스트를 작성한다.
2. 예상한 이유로 실패하는지 확인한다.
3. 가장 작은 구현으로 통과시킨다.
4. 관련 테스트를 실행한다.
5. 통과 후 필요한 만큼만 리팩터링한다.
```

## 아키텍처 검증

가능하면 자동화한다.

검증 예시:

- Domain이 infrastructure를 import하지 않는지 확인
- Application이 concrete DB client를 import하지 않는지 확인
- Controller에 비즈니스 로직이 과도하게 들어가지 않는지 확인
- Use Case 단위 테스트가 존재하는지 확인

## CI 초안

```text
on: pull_request / push

jobs:
  verify:
    steps:
      - checkout
      - install dependencies
      - format check
      - lint
      - typecheck
      - unit tests
      - integration tests
      - architecture boundary checks
```

## 완료 조건

작업 완료 보고에는 반드시 실행한 검증 명령과 결과를 포함한다.

```text
Verification:
- npm run lint -> passed
- npm run typecheck -> passed
- npm test -> passed
```

아직 프로젝트 스택이 정해지지 않았다면, 문서 변경은 git status와 원격 파일 확인으로 검증한다.
