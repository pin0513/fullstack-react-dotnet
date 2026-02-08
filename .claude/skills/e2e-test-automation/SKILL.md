---
name: E2E Test Automation
description: Design professional test cases and automate E2E testing with Playwright and Selenium
---

# E2E Test Automation

## Description

Design comprehensive test cases following professional testing methodology and automate end-to-end testing using Playwright (primary) and Selenium (secondary). This skill covers test case design with full elements, page object model, API testing, and CI/CD integration for automated test suites.

## Users

This skill belongs exclusively to `agents/qa/qa-engineer.md`

## Core Knowledge

### Test Case Design

Every test case must include all professional elements:

| Element | Description | Example |
|---------|------------|---------|
| Test Case ID | Unique identifier | TC-USER-001 |
| Title | Clear action description | Verify successful user registration |
| Priority | P0 (critical) / P1 (high) / P2 (medium) / P3 (low) | P0 |
| Preconditions | State required before test | No user with email "test@example.com" exists |
| Test Data | Specific data used | Name: "John", Email: "test@example.com" |
| Steps | Numbered, explicit actions | 1. Navigate to /register 2. Fill name field... |
| Expected Result | Verifiable outcome per step | User is redirected to /dashboard |
| Actual Result | Filled during execution | (populated at runtime) |
| Status | Pass / Fail / Blocked / Skipped | (populated at runtime) |
| Category | Functional / Security / Performance / UI | Functional |

### Test Case Template

```markdown
### TC-{MODULE}-{NUMBER}: {Title}

**Priority**: P{0-3}
**Category**: {Functional | Security | Performance | UI}
**Preconditions**:
- {condition 1}

**Test Data**:
| Field | Value |
|-------|-------|
| {field} | {value} |

**Steps**:
1. {action}
   - Expected: {result}
2. {action}
   - Expected: {result}

**Overall Expected Result**: {final verification}
```

### Playwright E2E Tests

```typescript
import { test, expect } from '@playwright/test';
import { LoginPage } from './pages/LoginPage';
import { DashboardPage } from './pages/DashboardPage';

test.describe('User Login Flow', () => {
  let loginPage: LoginPage;
  let dashboardPage: DashboardPage;

  test.beforeEach(async ({ page }) => {
    loginPage = new LoginPage(page);
    dashboardPage = new DashboardPage(page);
    await loginPage.navigate();
  });

  test('TC-AUTH-001: successful login redirects to dashboard', async () => {
    await loginPage.login('user@example.com', 'ValidPass123!');
    await expect(dashboardPage.welcomeMessage).toBeVisible();
    await expect(dashboardPage.welcomeMessage).toContainText('Welcome');
  });

  test('TC-AUTH-002: invalid password shows error message', async () => {
    await loginPage.login('user@example.com', 'wrongpassword');
    await expect(loginPage.errorMessage).toBeVisible();
    await expect(loginPage.errorMessage).toContainText('Invalid credentials');
  });
});
```

### Page Object Model

```typescript
// pages/LoginPage.ts
import { Page, Locator } from '@playwright/test';

export class LoginPage {
  readonly page: Page;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly submitButton: Locator;
  readonly errorMessage: Locator;

  constructor(page: Page) {
    this.page = page;
    this.emailInput = page.getByLabel('Email');
    this.passwordInput = page.getByLabel('Password');
    this.submitButton = page.getByRole('button', { name: 'Sign In' });
    this.errorMessage = page.getByRole('alert');
  }

  async navigate(): Promise<void> {
    await this.page.goto('/login');
  }

  async login(email: string, password: string): Promise<void> {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.submitButton.click();
  }
}
```

### API Testing

```typescript
import { test, expect } from '@playwright/test';

test.describe('Users API', () => {
  test('GET /api/v1/users/{id} returns user data', async ({ request }) => {
    const response = await request.get('/api/v1/users/1');
    expect(response.status()).toBe(200);

    const body = await response.json();
    expect(body).toHaveProperty('id', 1);
    expect(body).toHaveProperty('name');
    expect(body).toHaveProperty('email');
  });

  test('POST /api/v1/users with invalid email returns 400', async ({ request }) => {
    const response = await request.post('/api/v1/users', {
      data: { name: 'Test', email: 'invalid-email', password: 'Pass123!' },
    });
    expect(response.status()).toBe(400);

    const body = await response.json();
    expect(body.type).toBe('validation_error');
  });
});
```

### CI/CD Integration

```yaml
# .github/workflows/e2e.yml
- name: Run Playwright tests
  run: npx playwright test --reporter=html
  env:
    BASE_URL: http://localhost:5000

- name: Upload test results
  if: always()
  uses: actions/upload-artifact@v4
  with:
    name: playwright-report
    path: playwright-report/
```

## Quality Checkpoints

- [ ] Every user-facing feature has at least one P0 E2E test
- [ ] Page Object Model used for all page interactions
- [ ] Test data does not depend on production data
- [ ] Tests are independent and can run in any order
- [ ] API tests validate response schema, not just status code
- [ ] CI/CD pipeline runs E2E tests on every PR

## Example

### Input

"Write E2E tests for the user registration flow"

### Output

Test cases: TC-REG-001 (successful registration), TC-REG-002 (duplicate email), TC-REG-003 (weak password), TC-REG-004 (empty fields). Page objects: RegisterPage, LoginPage, DashboardPage. Playwright test file with all four scenarios, API validation for POST /api/v1/users, and HTML reporter configuration.
