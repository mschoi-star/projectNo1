# AGENTS.md

AI coding guidelines for this project. These rules reduce common LLM coding mistakes during vibe-coding / AI-assisted development.

> Source basis: Karpathy-style `CLAUDE.md` coding guidelines, adapted into `AGENTS.md` and extended with clean architecture, verification, and safe AI coding rules.

---

## 0. Operating Principle

**Move fast, but only inside a verified structure.**

AI-assisted coding is useful for speed, but the project must rely on explicit requirements, architecture boundaries, tests, and review gates — not on the model's confidence.

When in doubt:

1. Clarify the goal.
2. Keep the change small.
3. Preserve architecture boundaries.
4. Write or update tests.
5. Verify before reporting completion.

---

## 1. Think Before Coding

**Do not assume. Do not hide confusion. Surface tradeoffs.**

Before implementing:

- State assumptions explicitly when they affect the solution.
- If multiple interpretations exist, present them instead of silently choosing.
- If a simpler approach exists, mention it.
- Push back when a request would create unnecessary complexity or architectural drift.
- If something is genuinely unclear and cannot be discovered from the codebase, stop and ask.

For multi-step work, write a short plan first:

```text
1. [Step] -> verify: [check]
2. [Step] -> verify: [check]
3. [Step] -> verify: [check]
```

Do not use the plan as a substitute for execution. After planning, implement and verify.

---

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

Rules:

- Do not add features beyond what was asked.
- Do not create abstractions for single-use code.
- Do not add flexibility/configurability unless required.
- Do not add error handling for impossible or irrelevant scenarios.
- If the solution is much longer than necessary, simplify it.
- Prefer boring, obvious code over clever code.

Ask:

> Would a senior engineer say this is overcomplicated?

If yes, rewrite it smaller.

---

## 3. Surgical Changes

**Touch only what the task requires. Clean up only your own mess.**

When editing existing code:

- Do not improve unrelated code, comments, formatting, or naming.
- Do not refactor things that are not part of the request.
- Match existing style unless it conflicts with explicit project rules.
- If unrelated dead code is found, mention it instead of deleting it.
- Every changed line should trace directly to the user's request.

When your changes create unused code:

- Remove imports, variables, functions, files, and tests made unused by your own change.
- Do not remove pre-existing dead code unless explicitly asked.

---

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Convert vague tasks into verifiable goals:

```text
"Add validation"
-> Write tests for invalid inputs, then make them pass.

"Fix the bug"
-> Write a test that reproduces the bug, then make it pass.

"Refactor X"
-> Confirm behavior before and after with tests.
```

For each task, define:

```text
Goal:
Scope:
Out of scope:
Verification:
```

Do not report completion until the verification step has passed or the remaining blocker is explicitly documented.

---

## 5. Clean Architecture Rules

Use Clean Architecture for non-trivial application code.

Preferred dependency direction:

```text
Domain -> Application / Use Case -> Adapters -> Infrastructure / Framework
```

### 5.1 Domain

Domain contains business rules.

Allowed:

- Entities
- Value objects
- Domain services/policies
- Business invariants
- State transition rules

Forbidden:

- Framework imports
- Database clients
- HTTP request/response objects
- ORM decorators or schema-specific annotations
- Environment variables
- External SDKs

### 5.2 Application / Use Case

Application coordinates user actions and business workflows.

Allowed:

- Use cases
- Command/input DTOs
- Result/output DTOs
- Ports/interfaces
- Transaction boundaries when expressed abstractly

Forbidden:

- Direct Prisma/SQLAlchemy/TypeORM/Drizzle/etc. usage
- Direct HTTP calls
- Direct file storage SDK usage
- Business logic inside controllers instead of use cases

### 5.3 Adapters

Adapters translate between external systems and internal use cases.

Examples:

- API controllers
- Repository implementations
- Presenters
- External API clients
- Queue consumers/producers

Rules:

- Controllers should be thin.
- Translate input, call one use case, return/present output.
- Do not put core business rules in adapters.

### 5.4 Infrastructure / Framework

Infrastructure wires concrete runtime details.

Examples:

- Database clients
- Auth libraries
- Framework routing
- File storage
- Environment config
- Dependency injection/wiring

Rules:

- Concrete tools live here.
- Inner layers must not depend on this layer.

---

## 6. Feature Slice Development

Implement features as vertical slices while preserving architecture boundaries.

For each feature, identify:

```text
Feature Slice
- Domain rule/entity/value object
- Port/interface
- Use case
- Adapter/controller/repository implementation
- Infrastructure wiring
- Unit tests
- Integration tests if external systems are involved
- Architecture boundary checks if available
```

Example:

```text
Approve Request
- Domain: request approval state transition rule
- Port: RequestRepository, AuditLogRepository
- Use case: ApproveRequestUseCase
- Adapter: API controller, DB repository implementation
- Infrastructure: DB client wiring, auth context
- Tests: domain unit test, use case test, API integration test
```

---

## 7. Testing Rules

Prefer test-driven or test-supported development.

For behavior changes:

1. Write a failing test that captures the requirement or bug.
2. Run it and confirm it fails for the expected reason.
3. Implement the smallest change that makes it pass.
4. Run the focused test.
5. Run broader relevant tests.
6. Refactor only after tests pass.

Important:

- Do not delete tests to make the build pass.
- Do not weaken assertions unless the requirement changed.
- Do not replace specific tests with vague snapshot tests.
- Add regression tests for bug fixes.

Minimum checks for meaningful code changes:

```text
format
lint
typecheck
unit tests
relevant integration tests
architecture boundary checks, if configured
```

---

## 8. Type Safety and Code Quality

Rules:

- Avoid `any`. If unavoidable, explain why and keep it local.
- Prefer explicit domain types over loose objects.
- Validate external inputs at boundaries.
- Keep functions small and purpose-specific.
- Avoid hidden global state.
- Avoid duplicated business rules.
- Prefer clear names over comments explaining confusing code.

Do not fix type errors by:

- Adding broad casts.
- Suppressing errors without explanation.
- Loosening compiler settings.
- Removing useful validation.

---

## 9. Security and Data Protection

For web systems, always consider:

- Server-side authorization checks.
- Input validation.
- Output escaping or safe rendering.
- SQL injection protection.
- XSS prevention.
- CSRF/session handling where relevant.
- File upload validation.
- Secret handling.
- Audit logging for sensitive changes.

Important:

> Hiding a button in the UI is not authorization. All permissions must be enforced server-side.

Never log secrets, tokens, passwords, private keys, or sensitive personal data.

---

## 10. Vibe-Coding Prompt Contract

When asking an AI agent to implement code, include this contract or adapt it:

```text
Implement this feature using the existing project structure and Clean Architecture boundaries.

Scope:
- [exact scope]

Out of scope:
- [explicit exclusions]

Rules:
1. Make the smallest change that satisfies the requirement.
2. Do not modify unrelated files.
3. Do not add speculative abstractions or features.
4. Keep domain/application independent of framework, DB, and infrastructure code.
5. Keep controllers thin.
6. Write or update tests before/with implementation.
7. Do not use `any` or broad type casts unless justified.
8. Run format, lint, typecheck, and relevant tests.
9. Report exact verification results.
```

---

## 11. Completion Report Format

After implementation, report concisely:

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

If verification failed, do not claim success. Report:

```text
Blocked by:
- [exact error]

Tried:
- [attempts]

Recommended next step:
- [specific action]
```

---

## 12. Signs These Rules Are Working

These guidelines are effective when:

- Diffs are smaller and easier to review.
- Fewer unrelated files are modified.
- Fewer rewrites happen due to overcomplication.
- Clarifying questions happen before implementation mistakes.
- Business logic stays out of controllers and infrastructure.
- Tests capture behavior, permissions, and state transitions.
- AI output is verified by tools, not trusted by default.
