---
name: API Contract First
description: API contract must be defined and approved before frontend or backend implementation begins
---

# API Contract First

## Applicability

- Applies to: Architect, Backend Engineer, Frontend Engineer

## Rule Content

### Contract Before Code

No frontend-backend integration code may be written until the API contract for the relevant endpoints has been defined by the Architect and acknowledged by both Backend Engineer and Frontend Engineer.

### Contract Definition Requirements

Every API contract must specify:

1. **Endpoint**: HTTP method and URL path (e.g., `GET /api/v1/users/{id}`)
2. **Request**: Headers, query parameters, request body schema with TypeScript/C# types
3. **Response**: Status codes, response body schema for each status code
4. **Error Format**: Standardized error response structure
5. **Authentication**: Required auth method (Bearer token, API key, none)

### Contract Change Protocol

After implementation has started, any change to an approved API contract must:

1. Be proposed by the requesting agent with a clear reason
2. Be reviewed and approved by the Architect
3. Be communicated to all affected agents (Backend Engineer, Frontend Engineer, QA Engineer)
4. Be updated in the contract documentation before code changes begin

### Mock-First Development

Frontend Engineer must use mock data based on the API contract to develop UI components. Do not wait for backend implementation to begin frontend work.

## Violation Determination

- Backend Engineer implements an endpoint without a defined API contract -> Violation
- Frontend Engineer calls an API endpoint not defined in any contract -> Violation
- Any agent modifies a live API contract without Architect approval -> Violation
- API contract is missing any of the five required fields (Endpoint, Request, Response, Error Format, Authentication) -> Violation

## Exceptions

- Prototyping or spike tasks explicitly marked as "exploratory" by the Coordinator may bypass contract-first requirements. The Coordinator must explicitly label these tasks.
