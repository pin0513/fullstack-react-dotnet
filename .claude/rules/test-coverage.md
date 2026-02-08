---
name: Test Coverage
description: Minimum test coverage requirements for all code with stricter standards for critical paths
---

# Test Coverage

## Applicability

- Applies to: Backend Engineer, Frontend Engineer, Mobile Engineer

## Rule Content

### Coverage Thresholds

| Code Category | Minimum Coverage |
|--------------|-----------------|
| All code | 80% |
| Business logic (Domain layer, Use Cases) | 100% |
| Authentication and authorization | 100% |
| Security-critical code (input validation, encryption) | 100% |
| Financial calculations | 100% |

### Test Requirements Per PR

Every pull request must include:

1. Unit tests for all new public methods and functions
2. Unit tests for all modified public methods and functions
3. Edge case coverage: null inputs, empty collections, boundary values, error conditions
4. Test naming convention: `MethodName_Scenario_ExpectedBehavior`

### TDD Compliance

All implementation work must follow the TDD cycle:

1. Write a failing test (Red)
2. Write minimal code to make it pass (Green)
3. Refactor while keeping tests green (Refactor)

Do not write implementation code without a corresponding test written first.

### Test Independence

Each test must be independent and idempotent. Tests must not depend on execution order or shared mutable state. Use fresh test data for each test method.

## Violation Determination

- PR submitted with overall test coverage below 80% -> Violation
- Business logic, auth, or security code submitted with coverage below 100% -> Violation
- PR contains new public methods without corresponding unit tests -> Violation
- Implementation code committed without a pre-existing failing test (TDD violation) -> Violation

## Exceptions

- Auto-generated code (EF Core migrations, scaffolded boilerplate) is excluded from coverage requirements
- Configuration-only classes (e.g., DI registration, middleware pipeline setup) are excluded from 100% coverage but must still meet 80%
