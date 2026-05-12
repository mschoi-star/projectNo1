# 09. Clean Architecture Guide

## 핵심 개념

통합웹시스템은 장기적으로 커질 가능성이 높기 때문에, 바이브코딩 속도와 별개로 의존성 방향을 고정해야 한다.

```text
Domain -> Application / Use Case -> Adapters -> Infrastructure / Framework
```

## Domain

비즈니스 규칙이 들어간다.

예시:

- 요청 상태 전이 규칙
- 승인 가능 조건
- 권한 정책
- 사용자 역할 규칙

금지:

- DB client import
- HTTP request/response import
- framework import
- 환경변수 직접 접근
- 외부 SDK 직접 접근

## Application / Use Case

사용자의 행동을 하나의 유스케이스로 표현한다.

예시:

```text
CreateRequestUseCase
SubmitRequestUseCase
ApproveRequestUseCase
RejectRequestUseCase
AssignRequestUseCase
```

원칙:

- 도메인 규칙을 호출한다.
- Port/interface를 통해 저장소나 외부 시스템을 사용한다.
- 구체 DB client를 직접 import하지 않는다.

## Adapters

외부 세계와 내부 유스케이스를 연결한다.

예시:

- API Controller
- Repository 구현체
- Presenter
- 외부 API Client

## Infrastructure

실제 기술 구현과 런타임 설정이 들어간다.

예시:

- DB 연결
- ORM Client
- 인증 라이브러리
- 파일 스토리지
- 환경변수
- 배포 설정

## Feature Slice 개발 단위

예시: 요청 승인 기능

```text
Feature Slice: Approve Request

1. Domain
   - 승인 가능한 상태인지 검사
   - 승인자 권한 검사
   - 승인 후 상태 변경 규칙

2. Port / Interface
   - RequestRepository
   - AuditLogRepository
   - NotificationPort

3. Use Case
   - ApproveRequestUseCase

4. Adapter
   - API Controller
   - Repository 구현체

5. Infrastructure
   - DB Client 연결
   - 인증 정보 주입

6. Tests
   - Domain unit test
   - Use case test
   - API integration test
   - Architecture boundary test
```
