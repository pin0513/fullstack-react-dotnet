---
name: Code Review
description: Review code for quality, maintainability, security, and adherence to team standards
---

# Code Review

## Description

Systematic code review methodology covering correctness, maintainability, security, performance, and adherence to team coding standards. This skill defines what to check, how to provide feedback, and when to approve or request changes.

## Users

This skill is used by the following agents:
- Backend Engineer: Reviews .NET and Node.js backend code
- Frontend Engineer: Reviews React and TypeScript frontend code
- Mobile Engineer: Reviews ReactNative mobile code

## Core Knowledge

### Review Checklist

#### 1. Correctness

- Does the code do what the ticket/requirement specifies?
- Are edge cases handled (null, empty, boundary values)?
- Are error conditions handled with meaningful error messages?
- Does the logic match the API contract?

#### 2. Architecture Compliance

- Does the code follow Clean Architecture layer boundaries?
- Do dependencies point inward (toward Domain)?
- Are abstractions used at layer boundaries (interfaces, not concrete classes)?
- Is the Single Responsibility Principle maintained?

#### 3. Code Quality

- Method length: no more than 50 lines
- File length: no more than 800 lines
- Nesting depth: no more than 4 levels (use early returns)
- Naming: PascalCase for classes/methods/properties, camelCase for variables/parameters, _camelCase for private fields
- No magic numbers (use named constants)
- No `Console.WriteLine` in production code (use ILogger)

#### 4. Security

- No hardcoded secrets
- All user inputs validated
- SQL queries use parameterized queries or ORM
- Authentication/authorization checks present on protected endpoints
- Error messages do not leak internal details

#### 5. Testing

- New public methods have corresponding unit tests
- Test naming follows `MethodName_Scenario_ExpectedBehavior`
- Tests use AAA pattern (Arrange, Act, Assert)
- Mocks are used for external dependencies
- Coverage meets team thresholds (80% all code, 100% critical paths)

#### 6. Performance

- No N+1 query patterns in EF Core (use Include/ThenInclude)
- Async/await used for all I/O operations
- No blocking calls (.Result, .Wait()) on async methods
- Large collections use pagination

### Feedback Format

Provide review feedback in this structure:

```
[SEVERITY] file:line - description

Severity levels:
- [BLOCK] Must fix before merge. Correctness or security issue.
- [WARN] Should fix. Code quality or maintainability concern.
- [NIT] Optional improvement. Style or preference.
```

## Quality Checkpoints

- [ ] All six review categories checked (Correctness, Architecture, Quality, Security, Testing, Performance)
- [ ] Every finding has a severity level
- [ ] BLOCK findings include a suggested fix or direction
- [ ] Review covers all changed files, not just the main feature file

## Example

### Input

Pull request: "Add user registration endpoint"

### Output

```
[BLOCK] UserService.cs:45 - Password is stored as plain text.
  Use _hasher.HashPassword(password) before saving to database.

[BLOCK] UserController.cs:22 - Missing [Authorize] attribute on admin-only endpoint.
  Add [Authorize(Policy = "Admin")] to restrict access.

[WARN] UserRepository.cs:30 - GetAllAsync loads entire table without pagination.
  Add Skip/Take parameters and return PagedResult<User>.

[NIT] UserDto.cs:5 - Use a record instead of class for this immutable DTO.
  public record UserDto(string Name, string Email);
```
