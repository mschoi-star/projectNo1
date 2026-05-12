# projectNo1

바이브코딩 기반 통합웹시스템을 준비하고 구현하기 위한 프로젝트 저장소입니다.

## 목표

여러 사용자, 조직, 업무 데이터, 승인 흐름, 통계/리포트를 하나의 웹시스템에서 관리할 수 있는 통합웹시스템을 만든다.

## 개발 원칙

이 저장소의 모든 AI-assisted coding 작업은 루트의 [`AGENTS.md`](./AGENTS.md)를 기준으로 진행합니다.

핵심 원칙:

- Think Before Coding: 가정과 불확실성을 먼저 드러낸다.
- Simplicity First: 요청 범위 안에서 가장 단순하게 구현한다.
- Surgical Changes: 필요한 파일과 라인만 수정한다.
- Goal-Driven Execution: 검증 가능한 목표와 테스트로 진행한다.
- Clean Architecture: Domain → Application/Use Case → Adapters → Infrastructure 의존 방향을 지킨다.
- Verification: format, lint, typecheck, test, architecture check를 신뢰한다.

## 문서 구조

```text
docs/
  01-product-brief.md
  02-user-roles-permissions.md
  03-workflows.md
  04-menu-structure.md
  05-data-model.md
  06-api-design.md
  07-ui-screen-spec.md
  08-ai-coding-rules.md
  09-clean-architecture-guide.md
  10-testing-and-ci-guide.md
```

## 추천 진행 순서

1. `docs/01-product-brief.md`에서 시스템 목표와 MVP 범위를 확정한다.
2. `docs/02-user-roles-permissions.md`에서 사용자 역할과 권한을 정의한다.
3. `docs/03-workflows.md`에서 핵심 업무 흐름과 상태값을 정리한다.
4. `docs/05-data-model.md`에서 데이터 모델 초안을 작성한다.
5. `docs/09-clean-architecture-guide.md` 기준으로 프로젝트 구조를 만든다.
6. 작은 Feature Slice 단위로 테스트와 함께 구현한다.
