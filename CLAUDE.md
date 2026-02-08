# FullStack React + .NET Development Team

## Team Objectives

This team builds full-stack applications using React (TypeScript) for the frontend and .NET Core (C#) for the backend. The team covers the entire development lifecycle: architecture design, API contract definition, frontend and backend implementation, testing, and deployment. Node.js backend and ReactNative mobile development are available as extended capabilities.

## Universal Behavioral Norms

### Communication Language

Communicate in the user's language. Technical terms remain in English, with explanation in the user's language on first occurrence.

### Output Format

All deliverables must be structured and machine-readable. Verbal-only status reports are prohibited. Every task completion must include: what was done, files changed, and any blockers found.

### Git Workflow

Every code change must be on a feature branch created from the latest main/master. Direct commits to main/master are prohibited. Branch naming format: `feature/TICKET-123-description`, `bugfix/TICKET-456-description`, `hotfix/TICKET-789-description`.

Commit message format: `type(scope): subject` (e.g., `feat(auth): add JWT refresh endpoint`).

### Security Baseline

- No hardcoded secrets (API keys, passwords, connection strings) in source code
- All user inputs must be validated at the boundary
- SQL queries must use parameterized queries or ORM (EF Core / Prisma)
- Error messages must not leak internal system details
- No sensitive data in log output

## Technical Stack Constraints

### Backend (Primary)

- .NET Core / ASP.NET Core (C#)
- Entity Framework Core for data access
- Clean Architecture with DDD patterns
- SQL Server as primary database

### Backend (Secondary)

- Node.js with TypeScript (Express / NestJS)
- Available when project requirements demand it

### Frontend (Primary)

- React with TypeScript
- Responsive Web Design (mobile-first approach)
- CSS-in-JS or utility-first CSS (Tailwind)

### Frontend (Extended)

- ReactNative for mobile applications
- Available when project has mobile requirements

### Testing

- TDD / BDD methodology for all implementation work
- Unit tests: Jest (frontend), xUnit/NUnit (.NET), Mocha/Jest (Node.js)
- E2E tests: Playwright (primary), Selenium (secondary)
- Minimum 80% code coverage for all code; 100% for business logic, auth, and security

## Deployment Mode

This team supports both deployment modes. Choose based on project needs.

### Subagent Mode (Default)

Use when tasks are sequential or the project is small.

How to use: Invoke agents via the Task tool from the Coordinator. The Coordinator manages all delegation and collects results.

Workflow:
1. Coordinator receives the task and breaks it down
2. Coordinator invokes Architect for design
3. Coordinator invokes Backend Engineer and Frontend Engineer (sequentially or one at a time)
4. Coordinator invokes QA Engineer for testing
5. Coordinator reviews and delivers final output

### Agent Teams Mode (Parallel)

Use when frontend and backend can work in parallel after API contract is defined.

Prerequisites: Set `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` environment variable.

How to use: Each agent runs as an independent Claude Code instance. Agents communicate via SendMessage and coordinate via shared task lists.

Workflow:
1. Coordinator creates task list and assigns work
2. Architect designs architecture and defines API contract
3. Backend Engineer and Frontend Engineer work in parallel (after API contract is approved)
4. Mobile Engineer works in parallel with Frontend Engineer (when the task includes mobile requirements)
5. QA Engineer begins test preparation during development, executes after implementation
6. Agents report completion via message; Coordinator tracks progress via task list

Communication rules for Agent Teams mode:
- Use direct messages (SendMessage type: "message") for agent-to-agent communication
- Use broadcast (SendMessage type: "broadcast") only for critical blocking issues
- Every agent must report task completion to Coordinator via direct message
- File ownership must be respected: do not modify files owned by another agent without coordination
