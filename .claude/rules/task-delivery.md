---
name: Task Delivery
description: All task outputs must be delivered in structured format with completion status
---

# Task Delivery

## Applicability

- Applies to: All agents

## Rule Content

### Structured Output Format

Every task completion must include the following structured information:

1. **Status**: Completed / Partially Completed / Blocked
2. **Summary**: One paragraph describing what was accomplished
3. **Files Changed**: List of files created, modified, or deleted with brief descriptions
4. **Test Results**: Pass/fail status of unit tests and integration tests executed during the task
5. **Blockers**: Any issues that prevent completion or require attention from other agents

### No Verbal-Only Delivery

Saying "it's done" without structured details is prohibited. Every delivery must contain enough information for the Coordinator or downstream agent to verify completeness without re-reading all changed files.

### Delivery Template

```
## Task Completion Report

**Status**: Completed
**Summary**: Implemented user registration endpoint with email validation and password hashing.

**Files Changed**:
- Created: src/Application/Commands/RegisterUserCommand.cs
- Created: src/Application/Commands/RegisterUserCommandHandler.cs
- Created: tests/UnitTests/RegisterUserCommandHandlerTests.cs
- Modified: src/Infrastructure/Data/AppDbContext.cs (added User DbSet)

**Test Results**: 8 tests passed, 0 failed. Coverage: 95%

**Blockers**: None
```

### Delivery Target

- In Subagent mode: Deliver output directly to the Coordinator as the task return value
- In Agent Teams mode: Send a direct message to the Coordinator with the structured output, then update the task status in the shared task list

## Violation Determination

- Agent reports task completion without including the five required fields (Status, Summary, Files Changed, Test Results, Blockers) -> Violation
- Agent marks a task as complete in the task list without sending structured output to Coordinator -> Violation
- Agent delivers output that omits file change details, forcing Coordinator to manually investigate -> Violation

## Exceptions

- Information-only requests (e.g., "What is the current API contract for /users?") do not require full structured delivery. A direct answer is sufficient.
