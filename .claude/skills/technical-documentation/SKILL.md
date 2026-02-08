---
name: Technical Documentation
description: Write and maintain technical documentation including API docs, architecture docs, and developer guides
---

# Technical Documentation

## Description

Write clear, maintainable technical documentation for software projects. This skill covers API documentation, architecture decision records, developer setup guides, test reports, and inline code documentation. Every agent in the team uses this skill to document their work outputs.

## Users

This skill is used by the following agents:
- Coordinator: Project-level documentation, team workflow docs
- Architect: Architecture Decision Records (ADRs), system design docs, API contract docs
- Backend Engineer: API implementation docs, database schema docs, service-level READMEs
- Frontend Engineer: Component documentation, state management docs, UI pattern guides
- QA Engineer: Test plans, test case documentation, test reports, performance benchmarks
- Mobile Engineer: Mobile-specific setup guides, platform configuration docs

## Core Knowledge

### Documentation Types

#### 1. API Documentation (OpenAPI / Swagger)

Generate OpenAPI 3.0 specification files alongside API contract definitions.

```yaml
openapi: 3.0.3
info:
  title: Project API
  version: 1.0.0
paths:
  /api/v1/users/{id}:
    get:
      summary: Get user by ID
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: User found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
```

#### 2. Architecture Decision Records (ADRs)

```markdown
# ADR-{number}: {Decision Title}

## Status
Proposed | Accepted | Deprecated | Superseded by ADR-{number}

## Context
{What situation prompted this decision?}

## Decision
{What did we decide to do?}

## Consequences
### Positive
- {benefit 1}

### Negative
- {trade-off 1}

### Alternatives Considered
- {alternative}: {why rejected}
```

#### 3. Developer Setup Guide

Every project README must contain:
1. Prerequisites (runtime versions, tools)
2. Clone and install steps (exact commands)
3. Environment variable configuration (with `.env.example`)
4. Build and run commands
5. Test commands
6. Common troubleshooting

#### 4. Test Documentation

Test plans must include:
- Test scope and objectives
- Test environment requirements
- Test case list with priority (P0/P1/P2)
- Pass/fail criteria
- Known limitations

### Writing Principles

1. **Write for the reader who has zero context.** Do not assume the reader knows why a decision was made.
2. **Include exact commands, not descriptions of commands.** Write `dotnet test --filter "Category=Unit"`, not "run the unit tests".
3. **Keep documentation close to code.** Prefer inline comments and co-located READMEs over separate wiki pages.
4. **Update documentation when code changes.** Outdated documentation is worse than no documentation.

## Quality Checkpoints

- [ ] Every public API endpoint has corresponding documentation
- [ ] Architecture decisions are recorded as ADRs
- [ ] Setup guide works from a clean clone (tested)
- [ ] No placeholder text ("TODO", "TBD") remains in published docs
- [ ] Code examples compile and run correctly

## Example

### Input

Task: "Document the authentication flow for the project"

### Output

```markdown
# Authentication Flow

## Overview
This project uses JWT Bearer Token authentication. Users authenticate via
`POST /api/v1/auth/login` and receive an access token (15 min expiry) and
a refresh token (7 day expiry).

## Flow
1. Client sends credentials to `POST /api/v1/auth/login`
2. Server validates credentials against the Users table
3. Server generates JWT with claims: `sub`, `email`, `roles`
4. Server returns `{ accessToken, refreshToken, expiresIn }`
5. Client stores tokens and sends `Authorization: Bearer {accessToken}` on subsequent requests
6. When access token expires, client calls `POST /api/v1/auth/refresh` with the refresh token

## Configuration
Set these environment variables:
- `JWT_SECRET`: Signing key (minimum 256 bits)
- `JWT_ISSUER`: Token issuer URL
- `JWT_EXPIRY_MINUTES`: Access token lifetime (default: 15)
- `JWT_REFRESH_EXPIRY_DAYS`: Refresh token lifetime (default: 7)
```
