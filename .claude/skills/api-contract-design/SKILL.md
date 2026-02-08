---
name: API Contract Design
description: Define RESTful API contracts with endpoint specifications, schemas, and versioning strategy
---

# API Contract Design

## Description

Define RESTful API contracts that serve as the single source of truth for frontend-backend communication. This skill covers endpoint design, request/response schema definition, error format standardization, and API versioning.

## Users

This skill is used by the following agents:
- Architect: Designs and approves API contracts as part of architecture decisions
- Backend Engineer: Implements API endpoints according to contracts
- Frontend Engineer: Consumes API endpoints and builds mock data from contracts
- QA Engineer: Validates API responses against contracts

## Core Knowledge

### Contract Structure

Every API contract must follow this template:

```yaml
Endpoint: [HTTP_METHOD] /api/v{version}/{resource}
Authentication: Bearer Token | API Key | None
Rate Limit: {requests}/minute

Request:
  Headers:
    Content-Type: application/json
    Authorization: Bearer {token}
  Path Parameters:
    id: integer (required)
  Query Parameters:
    page: integer (optional, default: 1)
    pageSize: integer (optional, default: 20, max: 100)
  Body: |
    {
      "name": "string (required, 1-100 chars)",
      "email": "string (required, valid email format)"
    }

Response:
  200 OK: |
    {
      "id": "integer",
      "name": "string",
      "email": "string",
      "createdAt": "ISO 8601 datetime"
    }
  400 Bad Request: |
    {
      "type": "validation_error",
      "title": "Validation Failed",
      "status": 400,
      "errors": [
        { "field": "email", "message": "Invalid email format" }
      ]
    }
  404 Not Found: |
    {
      "type": "not_found",
      "title": "Resource Not Found",
      "status": 404,
      "detail": "User with id 123 not found"
    }
```

### Naming Conventions

- Resource names: plural nouns, kebab-case (`/api/v1/user-profiles`)
- Query parameters: camelCase (`pageSize`, `sortBy`)
- Request/response fields: camelCase (`firstName`, `createdAt`)
- Enum values: SCREAMING_CASE (`STATUS_ACTIVE`, `ROLE_ADMIN`)

### Versioning Strategy

Use URL-based versioning: `/api/v1/`, `/api/v2/`. Increment the major version only when introducing breaking changes. Non-breaking additions (new optional fields) do not require a version bump.

### Error Response Standard

All error responses must use RFC 7807 Problem Details format:

```json
{
  "type": "string (error category)",
  "title": "string (human-readable summary)",
  "status": "integer (HTTP status code)",
  "detail": "string (specific error description)",
  "errors": "array (field-level errors, for validation only)"
}
```

## Quality Checkpoints

- [ ] Every endpoint has all five required fields: Endpoint, Request, Response, Error Format, Authentication
- [ ] All request/response fields have type annotations
- [ ] Required vs optional fields are explicitly marked
- [ ] Error responses cover at least: 400, 401, 404, 500
- [ ] Pagination is defined for all list endpoints
- [ ] Naming conventions are consistent across all contracts

## Example

### Input

Feature requirement: "Users can view and update their profile information"

### Output

```yaml
# GET /api/v1/users/{id}/profile
Endpoint: GET /api/v1/users/{id}/profile
Authentication: Bearer Token

Request:
  Path Parameters:
    id: integer (required)

Response:
  200 OK:
    {
      "id": 1,
      "displayName": "John Doe",
      "email": "john@example.com",
      "avatarUrl": "https://cdn.example.com/avatars/1.jpg",
      "bio": "Software developer",
      "updatedAt": "2026-01-15T10:30:00Z"
    }
  401 Unauthorized:
    { "type": "unauthorized", "title": "Authentication Required", "status": 401 }
  404 Not Found:
    { "type": "not_found", "title": "User Not Found", "status": 404 }

# PUT /api/v1/users/{id}/profile
Endpoint: PUT /api/v1/users/{id}/profile
Authentication: Bearer Token

Request:
  Body:
    {
      "displayName": "string (required, 1-50 chars)",
      "bio": "string (optional, max 500 chars)",
      "avatarUrl": "string (optional, valid URL)"
    }

Response:
  200 OK:
    { "id": 1, "displayName": "Jane Doe", "bio": "Updated bio", "updatedAt": "2026-01-15T11:00:00Z" }
  400 Bad Request:
    { "type": "validation_error", "title": "Validation Failed", "status": 400, "errors": [...] }
  401 Unauthorized:
    { "type": "unauthorized", "title": "Authentication Required", "status": 401 }
```
