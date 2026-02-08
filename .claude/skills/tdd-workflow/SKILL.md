---
name: TDD Workflow
description: Test-Driven Development and Behavior-Driven Development workflow with Red-Green-Refactor cycle
---

# TDD Workflow

## Description

Complete TDD and BDD workflow methodology for writing production code. This skill defines the Red-Green-Refactor cycle, BDD scenario writing with Given-When-Then, and practical guidance for applying test-first development across .NET and React projects.

## Users

This skill is used by the following agents:
- Backend Engineer: TDD for .NET services, repositories, and domain logic; BDD for feature specifications
- Frontend Engineer: TDD for React hooks, utilities, and component logic

## Core Knowledge

### TDD Cycle: Red-Green-Refactor

```
Step 1: RED    - Write a failing test that defines the desired behavior
Step 2: GREEN  - Write the minimum code to make the test pass
Step 3: REFACTOR - Improve code structure while keeping all tests green
```

Rules:
- Never write production code without a failing test first
- Write only enough test code to fail (including compilation failures)
- Write only enough production code to pass the currently failing test
- Refactor only when all tests are green

### BDD with Given-When-Then

Use BDD for feature-level specifications before drilling into unit-level TDD.

```gherkin
Feature: User Registration

  Scenario: Successful registration with valid email
    Given no user exists with email "john@example.com"
    When a registration request is submitted with:
      | Field    | Value            |
      | Name     | John Doe         |
      | Email    | john@example.com |
      | Password | SecurePass123!   |
    Then a new user is created
    And the response status is 201
    And a welcome email is queued

  Scenario: Registration fails with duplicate email
    Given a user exists with email "john@example.com"
    When a registration request is submitted with email "john@example.com"
    Then the response status is 409
    And the error message is "Email already exists"
```

### TDD for .NET Backend

```csharp
// Step 1: RED - Write failing test
[Fact]
public async Task RegisterAsync_ValidEmail_CreatesUser()
{
    // Arrange
    var command = new RegisterUserCommand("John", "john@example.com", "Pass123!");
    _mockRepo.Setup(r => r.GetByEmailAsync("john@example.com"))
        .ReturnsAsync((User?)null);

    // Act
    var result = await _service.RegisterAsync(command);

    // Assert
    Assert.True(result.IsSuccess);
    _mockRepo.Verify(r => r.AddAsync(It.IsAny<User>()), Times.Once);
}

// Step 2: GREEN - Write minimal implementation
public async Task<Result<User>> RegisterAsync(RegisterUserCommand command)
{
    var existing = await _repo.GetByEmailAsync(command.Email);
    if (existing is not null)
        return Result<User>.Failure("Email already exists");

    var user = new User(command.Name, command.Email, _hasher.Hash(command.Password));
    await _repo.AddAsync(user);
    return Result<User>.Success(user);
}

// Step 3: REFACTOR - Extract validation, improve naming (tests still green)
```

### TDD for React Frontend

```typescript
// Step 1: RED - Write failing test
describe('useAuth', () => {
  it('returns user data after successful login', async () => {
    const mockApi = vi.fn().mockResolvedValue({ id: 1, name: 'John' });

    const { result } = renderHook(() => useAuth(mockApi));
    await act(() => result.current.login('john@example.com', 'pass'));

    expect(result.current.user).toEqual({ id: 1, name: 'John' });
    expect(result.current.isAuthenticated).toBe(true);
  });
});

// Step 2: GREEN - Implement the hook
// Step 3: REFACTOR - Extract state logic, improve types
```

### When to Write Which Test First

| Situation | Start with |
|-----------|-----------|
| New feature with clear user stories | BDD scenarios, then TDD for each component |
| New utility function or service method | TDD unit test directly |
| Bug fix | Write a test that reproduces the bug, then fix |
| Refactoring | Ensure existing tests pass, then refactor |

## Quality Checkpoints

- [ ] Every production method has at least one test written before implementation
- [ ] BDD scenarios cover happy path and at least two error paths
- [ ] Tests are independent and do not share mutable state
- [ ] Test names follow `MethodName_Scenario_ExpectedBehavior` convention
- [ ] Refactoring step was performed (code is clean, not just passing)

## Example

### Input

Task: "Implement password strength validation"

### Output

TDD sequence:

1. RED: `ValidatePassword_TooShort_ReturnsFailure` (fails - method doesn't exist)
2. GREEN: Implement minimum length check
3. RED: `ValidatePassword_NoUpperCase_ReturnsFailure` (fails)
4. GREEN: Add uppercase requirement
5. RED: `ValidatePassword_NoDigit_ReturnsFailure` (fails)
6. GREEN: Add digit requirement
7. RED: `ValidatePassword_AllCriteriaMet_ReturnsSuccess` (fails)
8. GREEN: Return success when all checks pass
9. REFACTOR: Extract individual checks into private methods, add constants for thresholds
