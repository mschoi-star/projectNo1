# 08. AI Coding Rules

이 문서는 `AGENTS.md`의 프로젝트 적용 요약입니다. 실제 작업 규칙의 원본은 루트 `AGENTS.md`를 따릅니다.

## 작업 전 규칙

```text
Goal:
Scope:
Out of scope:
Verification:
```

위 네 가지를 먼저 정리한다.

## 작업 중 규칙

- 요청 범위를 벗어난 기능을 구현하지 않는다.
- 기존 폴더 구조를 임의로 바꾸지 않는다.
- 관련 없는 리팩터링을 하지 않는다.
- 단일 사용처를 위한 과한 추상화를 만들지 않는다.
- `any` 또는 광범위한 type cast를 피한다.
- 비즈니스 규칙을 UI나 controller에 몰아넣지 않는다.

## 클린 아키텍처 규칙

```text
Domain -> Application / Use Case -> Adapters -> Infrastructure
```

- Domain은 DB, HTTP, Framework를 모른다.
- Application은 구체 DB client를 직접 import하지 않는다.
- Adapter는 외부 세계와 내부 Use Case를 변환한다.
- Infrastructure는 런타임, DB, Auth, 외부 SDK를 연결한다.

## 완료 보고 형식

```text
Summary:
- [what changed]

Files changed:
- [path]: [reason]

Verification:
- [command] -> [result]

Notes / follow-ups:
- [only if relevant]
```
