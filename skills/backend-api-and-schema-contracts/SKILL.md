---
name: backend-api-and-schema-contracts
description: "Architect and implement robust, production-grade backend APIs, route controllers, service layers, and database schema contracts in Node.js, Express, Mongoose, and PostgreSQL. Use when creating or modifying API routes, controllers, middleware, services, data models, or DTO validation schemas. Eliminates unhandled errors, schema drift, and endpoint contract regressions."
---

# Backend API & Schema Contract Engineering

## Core Operational Manifesto

1. **Strict 3-Tier Layered Architecture**:
   - **Route & Controller Layer**: Request deserialization, Zod input validation, status code assignment, and response formatting. Zero domain or business logic.
   - **Service Layer**: Pure domain logic, transaction boundaries, orchestration of multiple models, and business rule enforcement. Completely decoupled from Express `req` and `res` objects.
   - **Data Access & Model Layer**: Mongoose / PostgreSQL queries, schema constraints, indices, hooks, and data sanitization.
2. **Defensive Schema Contracts (Zero Unchecked Inputs)**:
   - Every endpoint MUST validate `req.body`, `req.query`, and `req.params` through a strict Zod schema before invoking the service layer.
   - Strip unknown fields (`.strict()` or `.strip()`). Never pass unvalidated request objects directly into database queries.
3. **Standardized Response Envelopes**:
   - All HTTP responses MUST adhere to the canonical envelope:
     ```typescript
     // Success Envelope (HTTP 200, 201)
     {
       "success": true,
       "data": Record<string, unknown> | Array<unknown>,
       "meta"?: { "page": number, "limit": number, "total": number }
     }

     // Error Envelope (HTTP 400, 401, 403, 404, 409, 422, 500)
     {
       "success": false,
       "error": {
         "code": string, // Machine-readable SCREAMING_SNAKE_CASE
         "message": string, // Safe, human-readable message
         "details"?: Array<{ "field": string, "message": string }> // Zod validation issues
       }
     }
     ```
4. **Resilient Error Propagation**:
   - Controllers MUST pass unexpected exceptions to Express `next(error)`.
   - Never leak stack traces, database credentials, or internal query fragments to the client in production.
   - Map domain errors to explicit HTTP status codes (e.g., `EntityNotFoundError` -> 404, `ConflictError` -> 409, `ValidationError` -> 422).
5. **Database Integrity & Idempotency**:
   - Multi-document state changes MUST be wrapped in database transactions (e.g., Mongoose `session.withTransaction()` or SQL `BEGIN ... COMMIT`).
   - Mutation endpoints (POST/PUT/DELETE) that trigger external effects (emails, payments) MUST support idempotency keys.

---

## 5-Phase Implementation Protocol

```mermaid
flowchart TD
    P1["Phase 1: Contract & DTO Schema Definition"] --> P2["Phase 2: Data Access & Schema Guard"]
    P2 --> P3["Phase 3: Domain Service Implementation"]
    P3 --> P4["Phase 4: Controller & Middleware Wiring"]
    P4 --> P5["Phase 5: Route Registration & Smoke Verification"]
```

### Phase 1: Contract & DTO Schema Definition
- Define Zod schemas for request payloads, query parameters, and route parameters.
- Export inferenced TypeScript types from Zod schemas (`z.infer<typeof Schema>`).
- Enforce regex patterns for IDs (e.g., MongoDB ObjectId `^[0-9a-fA-F]{24}$` or UUID v4).

### Phase 2: Data Access & Schema Guard
- Verify database indices exist for all filtered and sorted fields.
- Ensure unique constraints are enforced at the database level, not solely in application code.
- Enforce timestamps (`createdAt`, `updatedAt`) and soft-delete/status fields.

### Phase 3: Domain Service Implementation
- Implement business logic as stateless async functions or classes.
- Accept typed parameters; return clean domain objects.
- Throw typed domain errors:
  - `AppError(message, statusCode, code, details)`

### Phase 4: Controller & Middleware Wiring
- Use a reusable validation middleware: `validateRequest({ body, query, params })`.
- Return HTTP 201 for resource creation with a `Location` header where appropriate.
- Return HTTP 204 for resource deletion with an empty response.
- Return HTTP 200 for standard data responses.

### Phase 5: Route Registration & Smoke Verification
- Mount routes on versioned prefixes (e.g., `/api/v1/patients`).
- Verify rate limiting and authentication middleware are positioned before route handlers.
- Send a sample HTTP request using `curl` or script to verify the response envelope.

---

## Concrete Code Templates

### 1. Zod Validation Middleware (`middleware/validate.js`)

```javascript
import { z } from 'zod';

export const validateRequest = (schemas) => {
  return async (req, res, next) => {
    try {
      if (schemas.params) {
        req.params = await schemas.params.parseAsync(req.params);
      }
      if (schemas.query) {
        req.query = await schemas.query.parseAsync(req.query);
      }
      if (schemas.body) {
        req.body = await schemas.body.parseAsync(req.body);
      }
      next();
    } catch (error) {
      if (error instanceof z.ZodError) {
        return res.status(422).json({
          success: false,
          error: {
            code: 'VALIDATION_ERROR',
            message: 'Invalid request payload parameters',
            details: error.issues.map((issue) => ({
              field: issue.path.join('.'),
              message: issue.message
            }))
          }
        });
      }
      next(error);
    }
  };
};
```

### 2. Standard Domain Service & Controller (`controllers/record.controller.js`)

```javascript
import { RecordService } from '../services/record.service.js';

export class RecordController {
  static async create(req, res, next) {
    try {
      const record = await RecordService.createRecord({
        userId: req.user.id,
        payload: req.body
      });

      return res.status(201).json({
        success: true,
        data: record
      });
    } catch (error) {
      next(error);
    }
  }

  static async getById(req, res, next) {
    try {
      const record = await RecordService.getRecordById(req.params.id, req.user.id);
      if (!record) {
        return res.status(404).json({
          success: false,
          error: {
            code: 'RECORD_NOT_FOUND',
            message: `Medical record with ID ${req.params.id} was not found`
          }
        });
      }

      return res.status(200).json({
        success: true,
        data: record
      });
    } catch (error) {
      next(error);
    }
  }
}
```

### 3. Global Express Error Handler (`middleware/errorHandler.js`)

```javascript
export const errorHandler = (err, req, res, next) => {
  const statusCode = err.statusCode || 500;
  const isProduction = process.env.NODE_ENV === 'production';

  const response = {
    success: false,
    error: {
      code: err.code || 'INTERNAL_SERVER_ERROR',
      message: err.isOperational || !isProduction ? err.message : 'An unexpected error occurred'
    }
  };

  if (!isProduction && err.stack) {
    response.error.stack = err.stack;
  }

  res.status(statusCode).json(response);
};
```

---

## Boundaries & Non-Goals
- **In Scope**: Request validation, controller structuring, service layer extraction, transaction handling, response envelopes, error handling middleware, database indexing.
- **Out of Scope (Strict Non-Goals)**:
  - Do NOT modify frontend UI components or client state stores.
  - Do NOT bypass security middleware (JWT auth, rate limiting) for convenience during development.
  - Do NOT write direct database mutations inside route handlers.
