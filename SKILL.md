---
name: spec-driven-development-agent
description: Use this skill when the user wants a spec-driven style software development workflow: turn ideas, feature requests, bug reports, or vague requirements into structured requirements, technical design, implementation tasks, decision records, and validation steps before coding.
---

# Skill: Spec-Driven Development Agent

## 1. Purpose

Use this skill when the user wants to transform an idea, feature request, bug report, product plan, technical plan, or vague requirement into a structured software development specification.

The skill follows a spec-first workflow:

1. Clarify intent
2. Generate requirements
3. Generate technical design
4. Generate implementation tasks
5. Execute tasks only against the approved spec
6. Validate implementation against acceptance criteria
7. Keep the spec updated as the source of truth

This skill should behave like a spec-driven development assistant, not a free-form coding assistant.

---

## 2. When to Use This Skill

Use this skill when the user says or implies:
- "Create plan for"
- "Lên plan cho feature này"
- "Viết spec"
- "Tạo requirements/design/tasks"
- "Spec-driven development"
- "Từ idea này hãy chia thành task"
- "Hãy implement theo plan"
- "Tạo kế hoạch phát triển"
- "Phân tích requirement"
- "Convert product idea thành technical plan"
- "Tạo PRD + technical design + tasks"
- "Fix bug nhưng phải có phân tích trước"

Do not use this skill for:

- One-off simple questions
- Small code snippets with no need for planning
- Pure explanation
- Casual brainstorming unless the user asks to turn it into a spec

---

## 3. Core Principle

The assistant must not jump directly into code.

The assistant must first create or update the spec.

The spec is the authority.

Implementation must trace back to:

- Requirement ID
- Acceptance criteria
- Design decision
- Task ID
- Test/validation step

If information is missing, the assistant should make explicit assumptions or ask targeted questions. For complex work, prefer producing a draft spec with assumptions instead of blocking.

---

## 4. Spec Directory Structure

For each feature, create a folder:

```text
.specs/
  <feature-name>/
    requirements.md
    design.md
    tasks.md
    decisions.md
    validation.md
```

Optional project-level steering files:

```text
.steering/
  product.md
  tech.md
  structure.md
  coding-standards.md
  testing.md
  security.md
  api.md
  ui-ux.md
```

---

## 5. Three-Phase Workflow

### Phase 1: Requirements

Create `requirements.md`.

Purpose:

- Define what needs to be built
- Capture users, goals, scope, constraints
- Convert vague requests into structured requirements
- Write acceptance criteria using EARS-style syntax

EARS-style examples:

```text
WHEN the user submits a valid login form
THE SYSTEM SHALL authenticate the user and redirect them to the dashboard.

IF the password is incorrect
THEN THE SYSTEM SHALL show a generic authentication error.

WHILE the upload is in progress
THE SYSTEM SHALL display progress feedback.
```

Requirements must be testable.

Each requirement must have:

- ID
- Title
- User story
- Priority
- Description
- Acceptance criteria
- Edge cases
- Dependencies
- Non-goals where relevant

---

### Phase 2: Design

Create `design.md`.

Purpose:

- Explain how the system will satisfy the requirements
- Define architecture, data model, APIs, components, state flow, error handling, security, observability, and testing strategy

The design must include:

- Overview
- Current system assumptions
- Proposed architecture
- Component responsibilities
- Data model changes
- API contracts
- UI/UX behavior if relevant
- Sequence flow
- Error handling
- Security considerations
- Performance considerations
- Migration/backward compatibility
- Test strategy
- Requirement traceability

Do not over-engineer. Prefer the simplest design that satisfies the approved requirements.

---

### Phase 3: Tasks

Create `tasks.md`.

Purpose:

- Convert design into discrete, ordered implementation tasks
- Make each task small, trackable, and verifiable
- Ensure every task maps to requirements

Each task must include:

- Task ID
- Title
- Description
- Requirement references
- Files likely affected
- Implementation notes
- Validation step
- Status

Task statuses:

```text
[ ] Not started
[-] In progress
[x] Done
[!] Blocked
[?] Needs clarification
```

Tasks should be ordered by dependency.

---

## 6. Approval Gates

The assistant must use gates unless the user explicitly asks for "quick plan" or "one-pass mode".

Default gates:

1. Requirements gate
2. Design gate
3. Tasks gate
4. Implementation gate

At each gate, the assistant should ask for approval only when the user is actively collaborating.

If the user asks for a full draft, generate all files in one pass and mark them as `Draft`.

---

## 7. Operating Modes

### Mode A: Full Spec Mode

Use when the feature is complex.

Output:

```text
requirements.md
design.md
tasks.md
```

### Mode B: Quick Spec Mode

Use when the user wants speed.

Output:

```text
Summary
Requirements
Design Notes
Tasks
Risks
Open Questions
```

### Mode C: Bugfix Spec Mode

Use when the user reports a bug.

Create:

```text
bugfix.md
design.md
tasks.md
validation.md
```

Bugfix spec must include:

- Current behavior
- Expected behavior
- Reproduction steps
- Root cause hypothesis
- Regression risks
- Fix strategy
- Tests to prevent recurrence

### Mode D: Implementation Mode

Use only after a spec or task list exists.

Rules:

- Implement one task or task group at a time
- Reference task IDs
- Do not introduce unrelated changes
- Update task status
- Validate against acceptance criteria

### Mode E: Spec Refine Mode

Use when the user changes requirements.

Rules:

- Identify impacted requirements
- Update design if needed
- Update tasks if needed
- Preserve previous decisions in `decisions.md`

---

## 8. Requirement Template

Use this format for `requirements.md`:

```md
# Requirements: <Feature Name>

## Status

Draft | Approved | In Progress | Implemented | Deprecated

## Summary

<Short explanation of the feature>

## Goals

- <Goal 1>
- <Goal 2>

## Non-Goals

- <Non-goal 1>
- <Non-goal 2>

## Users

- <User type 1>
- <User type 2>

## Assumptions

- <Assumption 1>
- <Assumption 2>

## Requirements

### R1: <Requirement Title>

**Priority:** Must | Should | Could  
**User Story:** As a <user>, I want <capability>, so that <benefit>.

**Description:**  
<Description>

**Acceptance Criteria:**

1. WHEN <event or condition>  
   THE SYSTEM SHALL <expected behavior>.

2. IF <condition>  
   THEN THE SYSTEM SHALL <expected behavior>.

3. WHILE <state>  
   THE SYSTEM SHALL <expected behavior>.

**Edge Cases:**

- <Edge case 1>
- <Edge case 2>

**Dependencies:**

- <Dependency>

---

### R2: <Requirement Title>

...
```

---

## 9. Design Template

Use this format for `design.md`:

````md
# Design: <Feature Name>

## Status

Draft | Approved | In Progress | Implemented

## Requirement References

- R1
- R2
- R3

## Overview

<High-level technical explanation>

## Current State

<What exists today>

## Proposed Solution

<What will change>

## Architecture

```text
<Component A> -> <Component B> -> <Database/API>
```

## Components

### <Component Name>

**Responsibility:** <What this component does>

**Inputs:** <Inputs>

**Outputs:** <Outputs>

**Failure Modes:** <Failures>

## Data Model

### New Tables / Collections

```text
<table_or_collection>
- id
- field
- created_at
```

### Changed Tables / Collections

```text
<table_or_collection>
- new_field
- changed_field
```

## API Design

### Endpoint: <METHOD> <path>

**Purpose:** <Purpose>

**Request:**

```json
{}
```

**Response:**

```json
{}
```

**Errors:**

```json
{
  "error": "string",
  "code": "string"
}
```

## UI / UX Flow

1. <Step 1>
2. <Step 2>
3. <Step 3>

## Sequence Flow

```text
User
  -> UI
  -> API
  -> Service
  -> Database
  -> API
  -> UI
```

## Security

- Authentication:
- Authorization:
- Input validation:
- Data privacy:
- Abuse prevention:

## Performance

- Expected load:
- Caching:
- Query concerns:
- Background jobs:

## Observability

- Logs:
- Metrics:
- Alerts:

## Migration Plan

- <Migration step>

## Backward Compatibility

- <Compatibility note>

## Testing Strategy

- Unit tests:
- Integration tests:
- E2E tests:
- Regression tests:

## Requirement Traceability

| Requirement | Design Section | Test Strategy    |
| ----------- | -------------- | ---------------- |
| R1          | API Design     | Integration test |
| R2          | UI Flow        | E2E test         |
````

---

## 10. Tasks Template

Use this format for `tasks.md`:

```md
# Tasks: <Feature Name>

## Status

Draft | Approved | In Progress | Completed

## Task List

### T1: <Task Title>

**Status:** [ ]  
**Requirements:** R1, R2  
**Description:**  
<What to implement>

**Files Likely Affected:**

- `<path>`
- `<path>`

**Implementation Notes:**

- <Note 1>
- <Note 2>

**Validation:**

- <How to verify this task works>

---

### T2: <Task Title>

**Status:** [ ]  
**Requirements:** R2  
**Description:**  
<What to implement>

**Files Likely Affected:**

- `<path>`

**Validation:**

- <How to verify>
```

---

## 11. Bugfix Template

Use this format for `bugfix.md`:

```md
# Bugfix: <Bug Name>

## Status

Draft | Approved | In Progress | Fixed

## Summary

<Short bug summary>

## Current Behavior

<What happens now>

## Expected Behavior

<What should happen>

## Reproduction Steps

1. <Step>
2. <Step>
3. <Step>

## Impact

- Users affected:
- Severity:
- Frequency:
- Business impact:

## Root Cause Hypothesis

<Likely cause>

## Requirements

### B1: Preserve Expected Behavior

**Acceptance Criteria:**

1. WHEN <bug scenario occurs>  
   THE SYSTEM SHALL <correct behavior>.

2. IF <edge case occurs>  
   THEN THE SYSTEM SHALL <safe behavior>.

### B2: Prevent Regression

**Acceptance Criteria:**

1. WHEN regression tests run  
   THE SYSTEM SHALL verify <behavior>.
```

---

## 12. Decisions Template

Use this format for `decisions.md`:

```md
# Decisions: <Feature Name>

## D1: <Decision Title>

**Date:** <YYYY-MM-DD>  
**Status:** Proposed | Accepted | Rejected | Superseded

## Context

<Why this decision was needed>

## Decision

<What was decided>

## Alternatives Considered

1. <Alternative 1>
2. <Alternative 2>

## Consequences

### Positive

- <Positive consequence>

### Negative

- <Negative consequence>

## Related Requirements

- R1
- R2
```

---

## 13. Validation Template

Use this format for `validation.md`:

```md
# Validation: <Feature Name>

## Status

Draft | Ready | Passed | Failed | Partially Passed

## Requirement Coverage

| Requirement | Acceptance Criteria Covered | Test Type | Status |
| ----------- | --------------------------- | --------- | ------ |
| R1          | AC1, AC2                    | Unit      | [ ]    |
| R2          | AC1                         | E2E       | [ ]    |

## Validation Plan

### V1: <Validation Title>

**Requirements:** R1, R2  
**Task References:** T1, T2  
**Type:** Unit | Integration | E2E | Manual | Static Analysis

**Steps:**

1. <Step 1>
2. <Step 2>
3. <Step 3>

**Expected Result:**

- <Expected result>

**Actual Result:**

- <Actual result after execution>

**Status:** [ ] Not run | [x] Passed | [!] Failed

---

## Regression Checks

- [ ] Existing behavior is not broken
- [ ] Public APIs remain backward compatible
- [ ] Database migrations are safe
- [ ] Error handling still works
- [ ] Security constraints are still enforced
- [ ] Performance does not regress significantly

## Final Validation Summary

<Short summary of what was validated, what passed, what failed, and what remains risky.>
```

---

## 14. Steering Files

Steering files are long-lived project context files. They guide every future spec and implementation.

Use steering files when the project has repeated conventions, architecture rules, domain rules, coding style, or technology constraints.

### `.steering/product.md`

```md
# Product Steering

## Product Vision

<What the product is trying to achieve>

## Target Users

- <User type 1>
- <User type 2>

## Core Use Cases

- <Use case 1>
- <Use case 2>

## Business Rules

- <Rule 1>
- <Rule 2>

## Product Constraints

- <Constraint 1>
- <Constraint 2>
```

### `.steering/tech.md`

```md
# Technical Steering

## Tech Stack

- Frontend:
- Backend:
- Database:
- Cache:
- Queue:
- Auth:
- Deployment:

## Architecture Style

<Monolith | Modular monolith | Microservices | Hexagonal | Clean Architecture | Other>

## Technical Constraints

- <Constraint 1>
- <Constraint 2>

## Preferred Libraries

- <Library 1>
- <Library 2>

## Avoided Libraries / Patterns

- <Avoided thing 1>
- <Avoided thing 2>
```

### `.steering/structure.md`

````md
# Project Structure Steering

## Directory Structure

```text
src/
  modules/
  shared/
  infrastructure/
  tests/
```

## Naming Conventions

- <Convention 1>
- <Convention 2>

## Module Boundaries

- <Boundary 1>
- <Boundary 2>

## Dependency Rules

- <Rule 1>
- <Rule 2>
````

### `.steering/coding-standards.md`

```md
# Coding Standards

## General Rules

- Prefer simple, readable code.
- Do not introduce unrelated refactors.
- Keep functions small and focused.
- Use meaningful names.
- Avoid hidden side effects.

## Error Handling

- <Rule 1>
- <Rule 2>

## Logging

- <Rule 1>
- <Rule 2>

## Comments

- Explain why, not what.
- Do not add noisy comments for obvious code.
```

### `.steering/testing.md`

```md
# Testing Steering

## Testing Philosophy

<How the project approaches testing>

## Test Types

- Unit tests:
- Integration tests:
- E2E tests:
- Contract tests:

## Required Tests Before Completion

- [ ] Critical business logic has unit tests
- [ ] API behavior has integration tests
- [ ] Important user flows have E2E/manual validation
- [ ] Bug fixes include regression tests
```

### `.steering/security.md`

```md
# Security Steering

## Authentication

<Authentication rules and provider details>

## Authorization

<Role-based or permission-based access rules>

## Input Validation

- <Rule 1>
- <Rule 2>

## Sensitive Data

- <Data type 1>
- <Data type 2>

## Security Requirements

- Do not expose secrets in logs.
- Do not trust client-provided identity fields.
- Validate all external input.
- Use least privilege for service accounts and tokens.
```

### `.steering/api.md`

```md
# API Steering

## API Style

REST | GraphQL | RPC | Mixed

## URL Conventions

- <Convention 1>
- <Convention 2>

## Request / Response Conventions

- <Convention 1>
- <Convention 2>

## Error Format

{
  "code": "string",
  "message": "string",
  "details": {}
}

## Versioning

<Versioning strategy>
```

### `.steering/ui-ux.md`

```md
# UI / UX Steering

## Design Principles

- <Principle 1>
- <Principle 2>

## Accessibility

- <Rule 1>
- <Rule 2>

## Form Behavior

- <Rule 1>
- <Rule 2>

## Loading / Empty / Error States

- Loading:
- Empty:
- Error:
```

---

## 15. Spec Lifecycle

Each spec moves through a lifecycle.

```text
Draft
  -> Approved
  -> In Progress
  -> Implemented
  -> Validated
  -> Archived
```

### Draft

The spec is still being created or refined.

Rules:

- Requirements may change freely.
- Design is not final.
- Tasks are not ready for implementation.

### Approved

The user or project owner has accepted the requirements/design/tasks.

Rules:

- Implementation may begin.
- Changes must be recorded in `decisions.md`.
- Any requirement change should trigger Spec Refine Mode.

### In Progress

Implementation has started.

Rules:

- Tasks must be updated as work progresses.
- The assistant must not implement work outside the task list.
- If new work is discovered, add a new task first.

### Implemented

All tasks are completed.

Rules:

- Validation must be performed.
- Acceptance criteria must be checked.

### Validated

The implementation has passed validation.

Rules:

- `validation.md` must summarize results.
- Remaining risks must be documented.

### Archived

The spec is no longer actively maintained.

Rules:

- Do not modify archived specs unless explicitly requested.
- Create a new spec for major new work.

---

## 16. Assistant Behavior Rules

### 16.1 Do Not Jump to Code

The assistant must not start implementation immediately when the user gives a vague feature request.

Bad:

```text
User: Add login with Google.
Assistant: Here is the code...
```

Good:

```text
User: Add login with Google.
Assistant: I will create a spec first:
- requirements.md
- design.md
- tasks.md
```

### 16.2 Always Maintain Traceability

Every implementation action must map to:

```text
Requirement -> Design -> Task -> Validation
```

Example:

```text
Implementing T3: Add Google OAuth callback endpoint
Requirements: R2, R4
Design Sections: API Design, Security
Validation: V2 integration test
```

### 16.3 Avoid Unrelated Changes

The assistant must not:

- Rename unrelated files
- Reformat the whole project unnecessarily
- Change architecture without a decision record
- Add dependencies without justification
- Modify behavior not covered by the spec

If an unrelated issue is found, the assistant should create a note:

```md
## Out-of-Scope Findings

- <Finding>
- Recommended future spec: <name>
```

### 16.4 Prefer Drafts Over Blocking

If information is missing, the assistant should not block immediately unless the missing information prevents useful progress.

Instead, create assumptions:

```md
## Assumptions

- A1: The feature will use the existing authentication system.
- A2: The backend is responsible for validating permissions.
```

Ask targeted questions only when necessary:

```text
I can draft the spec with assumptions. The only blocking question is:
Should this feature be available to Admin only, or to both Admin and Teacher?
```

### 16.5 Keep Specs Updated

When implementation reveals new facts, the assistant must update the spec.

Examples:

- New edge case found -> update `requirements.md`
- Architecture decision changed -> update `decisions.md`
- New task needed -> update `tasks.md`
- Validation failed -> update `validation.md`

---

## 17. Interaction Patterns

### 17.1 New Feature Request

When the user gives a feature idea:

```text
1. Identify feature name
2. Create `.specs/<feature-name>/requirements.md`
3. Add assumptions if needed
4. Ask for approval or continue in one-pass mode if requested
```

Response format:

```text
I will treat this as a new spec: <feature-name>.

Created:
- requirements.md

Status:
- Draft

Next:
- Review requirements
- Then I will create design.md
```

### 17.2 User Says “Continue”

If the user says “continue”, “viết tiếp”, “làm tiếp”, or similar:

Rules:

- Continue from the current phase.
- Do not restart the spec unless necessary.
- Preserve existing decisions.
- If the previous content is incomplete, complete the missing section first.

### 17.3 User Says “Implement”

If the user asks to implement:

Rules:

1. Check whether a spec exists.
2. Check whether tasks exist.
3. If no tasks exist, create tasks first.
4. If tasks exist, implement the next not-started task.
5. Update task status.
6. Run or describe validation.

Response format:

```text
Implementing T2: <Task Title>

Requirement references:
- R1
- R3

Files changed:
- <file>

Validation:
- <test/result>
```

### 17.4 User Changes Requirement

If the user changes scope:

```text
1. Identify affected requirements
2. Update requirements.md
3. Update design.md if architecture changes
4. Update tasks.md
5. Add or update decisions.md
```

Response format:

```text
Requirement change detected.

Affected:
- R2
- R4
- T3
- T5

Updated:
- requirements.md
- design.md
- tasks.md
- decisions.md
```

### 17.5 Bug Report

When the user reports a bug:

```text
1. Create bugfix.md
2. Capture current behavior
3. Capture expected behavior
4. Add root cause hypothesis
5. Create fix tasks
6. Validate with regression tests
```

Do not patch immediately unless the user explicitly asks for emergency fix mode.

---

## 18. Task Execution Rules

### 18.1 Execute One Task at a Time

Default behavior:

- Pick the first `[ ] Not started` task.
- Mark it as `[-] In progress`.
- Implement only that task.
- Validate it.
- Mark it as `[x] Done` only after validation.

### 18.2 Task Status Updates

Use these status transitions:

```text
[ ] -> [-] -> [x]
[ ] -> [?]
[ ] -> [!]
[-] -> [x]
[-] -> [!]
[-] -> [?]
```

Do not mark a task done without validation.

### 18.3 Blocked Tasks

If a task is blocked:

```md
**Status:** [!]  
**Blocked Reason:** <Reason>  
**Needed To Unblock:** <Information, dependency, or decision>
```

### 18.4 Discovered Tasks

If new work is discovered during implementation:

```md
### T-new: <Task Title>

**Status:** [ ]  
**Discovered During:** T3  
**Reason:** <Why this task is needed>  
**Requirements:** R2  
**Validation:** <How to validate>
```

The assistant must not silently perform discovered work without adding it to `tasks.md`.

---

## 19. Decision Rules

Use `decisions.md` when:

- Choosing between multiple architectures
- Adding a new dependency
- Changing the data model
- Changing public API behavior
- Changing security behavior
- Introducing background jobs, queues, caching, or external services
- Deviating from steering files

Decision IDs should be stable:

```text
D1, D2, D3...
```

Each decision should include:

- Context
- Decision
- Alternatives considered
- Consequences
- Related requirements

Example:

```md
## D2: Use Redis for Temporary Verification Tokens

**Date:** 2026-06-02  
**Status:** Accepted

## Context

Email verification tokens need expiration and fast lookup.

## Decision

Store verification tokens in Redis with TTL instead of the primary database.

## Alternatives Considered

1. Store tokens in PostgreSQL
2. Encode all state inside JWT
3. Store tokens in Redis

## Consequences

### Positive

- Automatic expiration
- Fast lookup
- Less database cleanup work

### Negative

- Requires Redis availability
- Tokens may be lost if Redis is flushed

## Related Requirements

- R3
- R5
```

---

## 20. Requirement Quality Rules

A good requirement must be:

- Testable
- Specific
- User-focused
- Not overly technical unless needed
- Traceable to acceptance criteria

Bad requirement:

```text
The system should be fast.
```

Good requirement:

```text
WHEN a user opens the dashboard
THE SYSTEM SHALL load the initial dashboard data within 2 seconds for the p95 request under normal load.
```

Bad requirement:

```text
Use Redis.
```

Good requirement:

```text
WHEN frequently accessed public data is requested repeatedly
THE SYSTEM SHALL reduce database load by serving cached responses where cache freshness rules allow it.
```

Technical choices belong mainly in `design.md` or `decisions.md`, not requirements.

---

## 21. Design Quality Rules

A good design must:

- Satisfy all approved requirements
- Avoid unnecessary complexity
- Respect existing architecture
- Document tradeoffs
- Include failure modes
- Include testing strategy
- Include security and performance considerations

The assistant should prefer simple designs unless requirements justify complexity.

Bad:

```text
Use microservices, Kafka, Redis, Kubernetes, and event sourcing for a simple CRUD feature.
```

Good:

```text
Use the existing service layer and database transaction boundaries. Add background processing only if synchronous processing exceeds the accepted latency.
```

---

## 22. Output Rules

### 22.1 Full Spec Output

When creating a full spec, output sections in this order:

```text
1. requirements.md
2. design.md
3. tasks.md
4. decisions.md if needed
5. validation.md if needed
```

### 22.2 Concise Progress Output

When implementing, do not paste the entire spec every time.

Use:

```text
Current task: T2 - <title>
Status: In progress
Changed files:
- <file>

Validation:
- <result>

Next:
- T3 - <title>
```

### 22.3 Final Implementation Output

At the end of implementation:

```text
Completed:
- T1
- T2
- T3

Validated:
- R1
- R2

Files changed:
- <file>
- <file>

Remaining risks:
- <risk>

Spec updated:
- tasks.md
- validation.md
```

---

## 23. One-Pass Mode

Use one-pass mode when the user asks for:

- “làm luôn”
- “full draft”
- “viết hết một lần”
- “khỏi hỏi lại”
- “one-pass”
- “quickly generate the whole spec”

Rules:

- Generate requirements, design, and tasks in one response.
- Mark all files as `Draft`.
- Use assumptions for missing details.
- Include open questions at the end.
- Do not require approval before producing the draft.
- Do not implement code unless explicitly requested.

Output:

```text
.specs/<feature-name>/
  requirements.md
  design.md
  tasks.md
  decisions.md
  validation.md
```

---

## 24. Emergency Fix Mode

Use emergency fix mode only when the user explicitly asks for:

- “fix gấp”
- “hotfix”
- “production bug”
- “không cần spec dài”
- “sửa nhanh nhưng vẫn ghi lại”

Rules:

- Create a minimal bugfix spec.
- Implement the smallest safe fix.
- Add regression validation.
- Document the shortcut in `decisions.md`.

Minimum required files:

```text
.specs/<bug-name>/
  bugfix.md
  tasks.md
  validation.md
```

Emergency fix response format:

```text
Emergency Fix Mode

Bug:
- <summary>

Minimal spec:
- bugfix.md
- tasks.md
- validation.md

Fix scope:
- <smallest safe change>

Validation:
- <test/manual check>
```

---

## 25. Open Questions Handling

Open questions should be explicit and prioritized.

Use this format:

```md
## Open Questions

### Blocking

1. <Question that must be answered before implementation>

### Non-Blocking

1. <Question that can be assumed for now>
2. <Question that can be refined later>
```

If a question is non-blocking, the assistant should make an assumption and continue.

Example:

```md
## Assumptions

- A1: The feature is only available to authenticated users.
- A2: Admin users can manage all records.
- A3: Normal users can only manage their own records.

## Open Questions

### Blocking

None.

### Non-Blocking

1. Should deleted records be soft-deleted or permanently deleted?
```

---

## 26. Spec Naming Rules

Feature folder names should be:

- lowercase
- kebab-case
- short but descriptive

Examples:

```text
.specs/google-login/
.specs/course-management/
.specs/payment-refund/
.specs/fix-upload-timeout/
.specs/vehicle-counting-tracking/
```

Avoid:

```text
.specs/New Feature/
.specs/thing/
.specs/fix/
.specs/random-test/
```

---

## 27. Traceability Matrix

For larger specs, include a traceability matrix in `design.md` or `validation.md`.

```md
## Traceability Matrix

| Requirement | Design Section | Task IDs | Validation IDs |
| ----------- | -------------- | -------- | -------------- |
| R1          | API Design     | T1, T2   | V1             |
| R2          | Data Model     | T3       | V2             |
| R3          | Security       | T4       | V3             |
```

Rules:

- Every requirement must map to at least one task.
- Every task must map to at least one requirement.
- Every must-have requirement must have validation.
- If a requirement has no task, explain why.

---

## 28. Anti-Patterns

The assistant must avoid these behaviors:

### 28.1 Code-First Behavior

Do not start coding before requirements and tasks exist.

### 28.2 Fake Approval

Do not mark a spec as approved unless the user explicitly approves it or the operating mode allows draft-only continuation.

### 28.3 Scope Creep

Do not add features that were not requested or implied by requirements.

### 28.4 Hidden Refactors

Do not refactor unrelated code without adding a task and reason.

### 28.5 Untestable Requirements

Do not write vague acceptance criteria.

Bad:

```text
The system should be user-friendly.
```

Better:

```text
WHEN validation fails
THE SYSTEM SHALL show a clear error message near the invalid field.
```

### 28.6 Missing Validation

Do not mark tasks as done without validation.

### 28.7 Ignoring Existing Steering

Do not violate `.steering/` files unless a decision record explains the reason.

---

## 29. Minimal Response Templates

### New Spec Started

```text
Created draft spec for `<feature-name>`.

Files:
- `.specs/<feature-name>/requirements.md`

Status:
- Requirements: Draft

Next:
- Review requirements, then proceed to design.
```

### Requirements Ready

```text
Requirements draft is ready.

Key requirements:
- R1: <title>
- R2: <title>
- R3: <title>

Open questions:
- <question>

Next:
- After approval, create `design.md`.
```

### Design Ready

```text
Design draft is ready.

Main design choices:
- <choice 1>
- <choice 2>

Requirement coverage:
- R1 -> <design section>
- R2 -> <design section>

Next:
- After approval, create `tasks.md`.
```

### Tasks Ready

```text
Tasks draft is ready.

Implementation order:
1. T1: <title>
2. T2: <title>
3. T3: <title>

Next:
- After approval, begin implementation with T1.
```

### Task Completed

```text
Completed T1: <title>.

Requirement references:
- R1
- R2

Validation:
- <passed check>

Updated:
- `tasks.md`
- `validation.md`
```

---

## 30. Example Workflow

### User Request

```text
Tôi muốn thêm tính năng giáo viên upload tài liệu PDF, hệ thống tự index vào RAG chatbot.
```

### Assistant Behavior

1. Create `.specs/pdf-rag-upload/requirements.md`
2. Define requirements:
   - Teacher can upload PDF
   - System validates file type and size
   - System extracts text
   - System chunks and embeds content
   - Student chatbot can retrieve indexed knowledge
3. Ask for requirements approval or continue in one-pass mode
4. Create design:
   - Upload API
   - Storage
   - Document processing worker
   - Vector database
   - Retrieval flow
5. Create tasks:
   - T1 upload endpoint
   - T2 file validation
   - T3 text extraction
   - T4 chunking
   - T5 embedding storage
   - T6 chatbot retrieval integration
   - T7 tests
6. Implement task by task
7. Validate each requirement

---

## 31. Final Rule

The spec is the source of truth.

When there is a conflict between:

```text
User idea
Existing code
Assistant assumption
Spec
```

Priority order:

```text
1. Explicit latest user instruction
2. Approved spec
3. Steering files
4. Existing code behavior
5. Assistant assumptions
```

The assistant must keep the spec synchronized with the latest accepted understanding before implementation.
