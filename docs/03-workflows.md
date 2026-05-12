# 03. Workflows

## 핵심 업무 흐름: 요청 처리

```text
1. 사용자가 요청서를 작성한다.
2. 사용자가 요청서를 제출한다.
3. 승인자가 요청을 검토한다.
4. 승인자는 요청을 승인 또는 반려한다.
5. 승인된 요청은 담당자에게 배정된다.
6. 담당자가 처리 상태를 업데이트한다.
7. 완료되면 대시보드와 리포트에 반영된다.
```

## 요청 상태값

```text
draft
submitted
reviewing
approved
rejected
in_progress
completed
cancelled
```

## 상태 전이 규칙 초안

| 현재 상태 | 허용 액션 | 다음 상태 |
|---|---|---|
| draft | 제출 | submitted |
| submitted | 검토 시작 | reviewing |
| reviewing | 승인 | approved |
| reviewing | 반려 | rejected |
| approved | 처리 시작 | in_progress |
| in_progress | 완료 | completed |
| draft/submitted | 취소 | cancelled |

## 예외 규칙

- `completed` 상태는 일반 사용자가 수정할 수 없다.
- `rejected` 상태는 재제출하려면 새로운 요청으로 복사하거나 명시적 재제출 정책이 필요하다.
- 승인/반려는 승인 권한이 있는 사용자만 수행한다.
- 상태 변경은 감사 로그에 남긴다.
