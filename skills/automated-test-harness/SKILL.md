---
name: automated-test-harness
description: "Author comprehensive, deterministic, and non-flaky automated unit, integration, and end-to-end (E2E) tests for full-stack JavaScript and TypeScript applications. Use when writing new tests, expanding test coverage, testing Express API routes with Supertest, writing React component tests with Testing Library, or configuring Playwright E2E suites. Eliminates repetitive manual test boilerplate and refactoring regressions."
---

# Automated Test Harness & Regression Engineering

## Core Operational Manifesto

1. **The Test Pyramid Distribution**:
   - **Unit Tests (60%)**: Fast, in-memory, pure domain functions, state reducers, utility algorithms. Zero network or database calls. Execution speed < 5ms per test.
   - **Integration / API Tests (30%)**: Express route controllers, database model constraints, Supertest HTTP boundary testing. Spin up isolated in-memory or transient test databases. Execution speed < 100ms per test.
   - **End-to-End Tests (10%)**: Playwright browser flows testing critical user journeys (authentication, data ingestion, checkout, export).
2. **Arrange-Act-Assert (AAA) Discipline**:
   - Every single test case MUST be structured with explicit `// Arrange`, `// Act`, and `// Assert` phases.
   - Zero mixed assertions across multiple conceptual actions in a single unit test.
3. **Hermetic State & Zero Test Interdependence**:
   - Tests MUST be fully order-independent. Executing a test in isolation MUST yield the identical outcome as running the entire suite in parallel.
   - Clean up state in `beforeEach` / `afterEach` hooks. Never depend on state created by a preceding test.
4. **Deterministic Assertions (Death to Flaky Sleep Calls)**:
   - NEVER use `setTimeout` or arbitrary sleeps (`sleep(1000)`) to wait for asynchronous operations.
   - Use polling utilities, `waitFor`, or event-driven promises (`await screen.findByText(...)`, Playwright `await page.waitForSelector(...)`).
5. **No Mocking of What You Own**:
   - Do not mock your own domain services in integration tests; test through the real service and database layers.
   - Mock strictly at external third-party network boundaries (e.g., Stripe, Resend/Brevo, AWS S3).

---

## 4-Phase Test Execution Protocol

```mermaid
flowchart TD
    T1["Phase 1: Surface Analysis & Test Boundary Isolation"] --> T2["Phase 2: Test Data Factories & Fixture Setup"]
    T2 --> T3["Phase 3: Test Implementation (Happy, Error, Edge)"]
    T3 --> T4["Phase 4: Verification & Flakiness Stress Test"]
```

### Phase 1: Surface Analysis & Test Boundary Isolation
- Inspect the target file, route, or component.
- Identify the public contract (inputs, outputs, side effects, exceptions).
- Determine whether Unit, Integration, or E2E is required.

### Phase 2: Test Data Factories & Fixture Setup
- Create deterministic data factories rather than hardcoded static mock literals.
- Ensure test IDs and foreign keys use realistic formats.
- Setup database clean-up hooks (`beforeEach` truncate or collection drop).

### Phase 3: Test Implementation
- Cover the **Canonical Quartet**:
  1. **Happy Path**: Standard valid input yields expected status code and output structure.
  2. **Validation Failure (422)**: Missing or malformed fields return descriptive validation errors.
  3. **Unauthorized / Forbidden (401/403)**: Unauthenticated or improper role requests are blocked.
  4. **Boundary & Edge Cases**: Empty arrays, null values, max string lengths, concurrent mutations.

### Phase 4: Verification & Flakiness Stress Test
- Run the test suite: verify 100% pass rate.
- Run the target test in isolation to confirm no external test dependencies.
- Verify test fails when the underlying implementation logic is deliberately broken.

---

## Concrete Code Templates

### 1. Supertest API Integration Test (`tests/api/records.test.js`)

```javascript
import { describe, it, before, after, beforeEach } from 'node:test';
import assert from 'node:assert/strict';
import request from 'supertest';
import mongoose from 'mongoose';
import app from '../../server.js';
import { generateAuthToken } from '../helpers/auth.helper.js';

describe('POST /api/v1/records - Integration Test', () => {
  let validToken;
  const testUserId = new mongoose.Types.ObjectId().toString();

  before(async () => {
    validToken = generateAuthToken({ id: testUserId, role: 'clinician' });
  });

  beforeEach(async () => {
    // Hermetic isolation: clean collection before each run
    if (mongoose.connection.collections.records) {
      await mongoose.connection.collections.records.deleteMany({});
    }
  });

  it('should successfully create a record when valid payload is supplied', async () => {
    // Arrange
    const payload = {
      patientId: new mongoose.Types.ObjectId().toString(),
      diagnosis: 'Type 2 Diabetes Mellitus',
      systolicBp: 128,
      diastolicBp: 82
    };

    // Act
    const response = await request(app)
      .post('/api/v1/records')
      .set('Authorization', `Bearer ${validToken}`)
      .send(payload);

    // Assert
    assert.equal(response.status, 201);
    assert.equal(response.body.success, true);
    assert.equal(response.body.data.diagnosis, payload.diagnosis);
    assert.equal(response.body.data.systolicBp, 128);
    assert.ok(response.body.data._id);
  });

  it('should return 422 Unprocessable Entity when blood pressure exceeds physiological limits', async () => {
    // Arrange
    const invalidPayload = {
      patientId: new mongoose.Types.ObjectId().toString(),
      diagnosis: 'Hypertension',
      systolicBp: 450 // Exceeds Zod max limit of 300
    };

    // Act
    const response = await request(app)
      .post('/api/v1/records')
      .set('Authorization', `Bearer ${validToken}`)
      .send(invalidPayload);

    // Assert
    assert.equal(response.status, 422);
    assert.equal(response.body.success, false);
    assert.equal(response.body.error.code, 'VALIDATION_ERROR');
    assert.ok(response.body.error.details.some(d => d.field === 'systolicBp'));
  });

  it('should return 401 Unauthorized when Bearer token is missing', async () => {
    // Arrange
    const payload = { diagnosis: 'Hypertension' };

    // Act
    const response = await request(app)
      .post('/api/v1/records')
      .send(payload);

    // Assert
    assert.equal(response.status, 401);
    assert.equal(response.body.success, false);
    assert.equal(response.body.error.code, 'AUTHENTICATION_REQUIRED');
  });
});
```

### 2. Playwright E2E Critical Path Test (`e2e/triage.spec.js`)

```javascript
import { test, expect } from '@playwright/test';

test.describe('Clinical Triage Flow', () => {
  test.beforeEach(async ({ page }) => {
    // Arrange: Login and navigate to triage board
    await page.goto('/login');
    await page.fill('input[name="email"]', 'clinician@medisense.internal');
    await page.fill('input[name="password"]', 'CorrectHorseBatteryStaple123!');
    await page.click('button[type="submit"]');
    await expect(page).toHaveURL('/dashboard');
  });

  test('clinician can record patient vitals and see real-time alert calculation', async ({ page }) => {
    // Act
    await page.click('[data-testid="new-triage-button"]');
    await page.fill('[data-testid="patient-id-input"]', 'PT-99824');
    await page.fill('[data-testid="heart-rate-input"]', '135'); // Tachycardia threshold
    await page.click('[data-testid="submit-triage"]');

    // Assert: Verify alert badge renders with tabular alignment and clinical styling
    const alertBadge = page.locator('[data-testid="triage-status-badge"]');
    await expect(alertBadge).toBeVisible();
    await expect(alertBadge).toHaveText('Critical Tachycardia');
    await expect(alertBadge).toHaveClass(/text-vermilion|bg-red/);
  });
});
```

---

## Boundaries & Non-Goals
- **In Scope**: Test pyramid alignment, unit test generation, Supertest API route integration, Playwright E2E user journey testing, test fixture factories, anti-flakiness patterns.
- **Out of Scope (Strict Non-Goals)**:
  - Do NOT modify production code merely to make tests pass without addressing root causes.
  - Do NOT commit tests with arbitrary sleep timers or disabled assertions (`test.skip`).
  - Do NOT mock internal application database connections when integration tests require verifying query accuracy.
