---
name: Architecture Review
description: All new features must pass architecture review before implementation begins
---

# Architecture Review

## Applicability

- Applies to: Architect, Backend Engineer

## Rule Content

### Review Gate

Every new feature or significant code change must receive architecture review from the Architect before implementation begins. "Significant" is defined as any change that:

1. Introduces a new database table or modifies an existing table schema
2. Adds a new external service integration (API, message queue, cache)
3. Creates a new architectural layer or module
4. Changes the authentication or authorization flow
5. Modifies the project's dependency injection configuration in a structural way

### Review Deliverables

The Architect must provide a review document containing:

1. **Approved design**: Class diagram or component description showing the intended structure
2. **Layer placement**: Which Clean Architecture layer each new component belongs to
3. **Dependency direction**: Confirmation that dependencies point inward (toward Domain)
4. **Pattern selection**: Which design patterns to use and why (Repository, CQRS, Mediator, Event Sourcing)
5. **Rejection notes** (when the proposal is rejected): What was proposed, why it was rejected, and the approved alternative

### No Unauthorized Patterns

Backend Engineer must not introduce new architectural patterns (e.g., switching from Repository to Active Record, adding a new middleware pipeline) without Architect approval. Reusing existing patterns already established in the codebase does not require review.

## Violation Determination

- Backend Engineer implements a new database table without architecture review -> Violation
- Backend Engineer introduces a new design pattern not previously used in the codebase without Architect approval -> Violation
- Architect provides a review without specifying layer placement or dependency direction -> Violation

## Exceptions

- Bug fixes that do not change the architectural structure (e.g., fixing a null check, correcting a query filter) do not require architecture review
- The Coordinator may waive architecture review for urgent hotfixes, but a post-implementation review must be scheduled
