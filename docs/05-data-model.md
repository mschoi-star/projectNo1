# 05. Data Model

## 핵심 엔티티

```text
User
Organization
Role
Permission
Project
Request
Approval
Attachment
Comment
Notification
AuditLog
```

## User

```text
id
ame
email
status
organization_id
created_at
updated_at
```

## Organization

```text
id
name
parent_id
created_at
updated_at
```

## Role

```text
id
name
description
created_at
updated_at
```

## Permission

```text
id
action
resource
scope
created_at
updated_at
```

## Request

```text
id
title
description
status
requester_id
assignee_id
organization_id
created_at
updated_at
```

## Approval

```text
id
request_id
approver_id
status
comment
created_at
updated_at
```

## AuditLog

```text
id
actor_id
action
target_type
target_id
before_value
after_value
ip_address
created_at
```

## 관계 초안

- User는 하나의 Organization에 속한다.
- User는 여러 Role을 가질 수 있다.
- Role은 여러 Permission을 가질 수 있다.
- Request는 requester와 assignee를 가진다.
- Request는 여러 Approval, Attachment, Comment, AuditLog와 연결될 수 있다.
