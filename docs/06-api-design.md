# 06. API Design

## 인증/사용자

```text
POST /api/auth/login
POST /api/auth/logout
GET /api/me
```

## 사용자 관리

```text
GET /api/users
POST /api/users
GET /api/users/:id
PATCH /api/users/:id
DELETE /api/users/:id
```

## 권한/역할

```text
GET /api/roles
POST /api/roles
PATCH /api/roles/:id
GET /api/permissions
POST /api/roles/:id/permissions
DELETE /api/roles/:id/permissions/:permissionId
```

## 요청 관리

```text
GET /api/requests
POST /api/requests
GET /api/requests/:id
PATCH /api/requests/:id
POST /api/requests/:id/submit
POST /api/requests/:id/approve
POST /api/requests/:id/reject
POST /api/requests/:id/assign
POST /api/requests/:id/complete
```

## 대시보드/로그

```text
GET /api/dashboard/summary
GET /api/audit-logs
```

## API 설계 원칙

- API route/controller는 얇게 유지한다.
- 입력 검증 후 Use Case를 호출한다.
- 비즈니스 규칙은 Domain 또는 Application 계층에 둔다.
- 권한 검증은 서버에서 수행한다.
- 민감 액션은 AuditLog를 남긴다.
