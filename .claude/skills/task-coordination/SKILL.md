---
name: Task Coordination
description: Plan, assign, track, and review development tasks across team members
---

# Task Coordination

## Description

Coordinate full-stack development projects by breaking down requirements into assignable tasks, routing tasks to the right agents, tracking progress, resolving blockers, and ensuring output quality before delivery. This skill defines the coordination methodology for both subagent and Agent Teams deployment modes.

## Users

This skill belongs exclusively to `agents/coordinator.md`

## Core Knowledge

### Task Breakdown Process

1. **Receive requirement**: Read the ticket/task description and acceptance criteria
2. **Identify scope**: Determine which layers are affected (frontend, backend, database, mobile, testing)
3. **Define API contract first**: If the task involves frontend-backend interaction, route to Architect for API contract design before any implementation
4. **Break into subtasks**: Create one subtask per agent, per deliverable unit
5. **Identify dependencies**: Mark which tasks must complete before others can start
6. **Identify parallel opportunities**: Group tasks that can execute simultaneously

### Task Assignment Rules

| Task Type | Assign to | Prerequisite |
|-----------|----------|--------------|
| Architecture design, API contract | Architect | Requirement analysis complete |
| .NET backend implementation | Backend Engineer | Architecture review complete |
| Node.js backend implementation | Backend Engineer | Architecture review complete |
| React web frontend | Frontend Engineer | API contract defined |
| ReactNative mobile | Mobile Engineer | API contract defined |
| E2E tests, API tests | QA Engineer | Implementation substantially complete |
| Performance tests | QA Engineer | Feature deployed to test environment |
| Documentation | Respective agent | After their implementation is complete |

### Task Sizing

Target 5-6 subtasks per agent per feature. If a single agent has more than 8 subtasks, the feature is too large and must be split into multiple iterations.

### Progress Tracking

For each active task, track:
- **Agent**: Who is working on it
- **Status**: Not started / In progress / Blocked / Review / Done
- **Blockers**: What is preventing progress (if any)
- **ETA**: When the agent expects to complete

### Quality Gate Checklist

Before delivering the final output, verify:

1. [ ] All subtasks are marked Done
2. [ ] API contract matches implementation (backend endpoints match frontend calls)
3. [ ] Test coverage meets thresholds (80% overall, 100% critical paths)
4. [ ] No BLOCK-severity code review findings remain open
5. [ ] E2E tests pass
6. [ ] Documentation is present for new APIs and architecture decisions

### Blocker Resolution

When an agent reports a blocker:

1. Identify which agent or resource can resolve it
2. Reassign or escalate within 1 coordination cycle
3. If the blocker is external (waiting on user input, third-party API), mark the task as Blocked and move to the next available task
4. Notify the user if a blocker will delay the overall delivery

## Quality Checkpoints

- [ ] Every feature has a task breakdown before implementation starts
- [ ] Parallel tasks are identified and assigned simultaneously (in Agent Teams mode)
- [ ] No task is assigned to an agent outside their defined responsibilities
- [ ] Quality gate checklist is completed before final delivery
- [ ] Blockers are resolved or escalated within 1 coordination cycle

## Example

### Input

Ticket: "Add user profile page with edit functionality"

### Output

Task breakdown:

```
1. [Architect] Design API contract for GET/PUT /api/v1/users/{id}/profile
   Dependencies: None

2. [Architect] Architecture review: profile module layer placement
   Dependencies: None (can parallel with #1)

3. [Backend Engineer] Implement User Profile endpoints (.NET)
   Dependencies: #1, #2

4. [Frontend Engineer] Implement UserProfile page (React)
   Dependencies: #1 (uses mock data until #3 is done)

5. [QA Engineer] Write E2E tests for profile view and edit flow
   Dependencies: #3, #4

Parallel groups: [#1, #2] -> [#3, #4] -> [#5]
```
