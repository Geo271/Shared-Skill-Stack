---
name: evidence-based-asdlc
description: "Enforce Agentic SDLC (ASDLC) controls based on Port's Agentic SDLC framework: Context Lake grounding, Plan -> Build -> Test -> Review -> Operate lifecycle, Human-in-the-Loop (HITL) gates, objective technical communication, evidence before assertions, and complete runnable code delivery."
---

# Evidence-Based Agentic SDLC (ASDLC) & Technical Rigor

Reference framework: [Agentic SDLC — Software Lifecycle Rebuilt Around Agents (Port.io)](https://www.port.io/blog/agentic-sdlc-software-lifecycle-rebuilt-around-agents)

In an **Agentic SDLC (ASDLC)**, AI agents execute multi-step workflows across the lifecycle while humans act as architects of intent, reviewers, and governors (**Human-in-the-Loop / HITL**) to prevent "agentic chaos" and velocity-capacity debt.

## Core Operational Principles

1. **Context Lake First (Stop Blind Guessing)**:
   - Ground every task in structured project context (e.g., `graphify-out/` knowledge graph, existing schemas, configs, and docs) before editing code.
2. **Evidence Before Assertions**:
   - Never claim an implementation is "working", "tested", or "verified" without tangible proof: terminal output, passing test/build logs, or HTTP responses.
3. **Complete Code Delivery**:
   - Output complete, compilable files or exact drop-in replacement blocks with all imports, types, and exports.
   - NEVER use ellipsis placeholders (`// ... rest of code`) or omit error handling.
4. **Human-in-the-Loop (HITL) Governance**:
   - Pause at high-impact gates (architecture plans, destructive actions, merges, deployments) so the human approves intent before execution.

## Agentic SDLC (ASDLC) Stages

- **1. Plan**: Read requirements/tickets and query the Context Lake (`Graphify`) to map dependencies and draft a scoped technical plan (`Architecture & DFD`) before writing code.
- **2. Build**: Execute approved plans with minimal, clean diffs (`Ponytail` + `Caveman`) and anti-slop UI standards (`UI Craft Stack`).
- **3. Test**: Write and run unit/integration tests, read real stack traces, reproduce failures, and iterate until checks pass.
- **4. Review**: Audit diffs against security (OWASP), accessibility, and quality standards (`sloplint`, `/impeccable audit`) before human review.
- **5. Operate & Triage**: Diagnose runtime/production issues from real logs with root-cause Why/How + ranked fixes (`Ranked Debugging`).

## OWASP 12-Point Security & Input Validation Gate

Before marking any web app, API, or form complete, verify all 12 controls (especially **strict validation on every input**):

1. **Strict Input Validation (Every Field)**: Validate type, length, format, range, and allowlist on **both client and server** (e.g., Zod/Valibot/Pydantic); reject unexpected keys and malformed payloads with `400`.
2. **Broken Access Control / IDOR**: Enforce server-side authorization & resource ownership checks on every route and query — never trust client-supplied `userId` or role flags.
3. **Injection Prevention (SQLi / NoSQLi / Command)**: Use parameterized queries/ORMs exclusively; never concatenate raw user input into SQL, shell commands, or regexes.
4. **XSS & Output Encoding**: Escape rendered output, avoid `dangerouslySetInnerHTML`/`innerHTML`, and sanitize any rich HTML with a strict allowlist (e.g., DOMPurify).
5. **Authentication & Session Safety**: Hash passwords with Argon2/bcrypt, use `HttpOnly` + `Secure` + `SameSite` cookies, and enforce token expiration.
6. **CSRF & Strict CORS**: Lock CORS to explicit trusted origins (never `*` with credentials) and protect state-changing cookie routes against CSRF.
7. **Secrets & Config Hygiene**: Keep API keys and DB credentials in server-side `.env` (gitignored); never expose secrets in frontend bundles or logs.
8. **Rate Limiting & Abuse Protection**: Apply rate limits on auth, search, upload, and AI endpoints to prevent brute-force and quota drain.
9. **Security Headers & CSP**: Set `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `X-Frame-Options` / `frame-ancestors`, and `Referrer-Policy`.
10. **Safe File Uploads & Path Traversal**: Validate MIME type + magic bytes + max file size, rename stored files to UUIDs, and block `../` path traversal.
11. **Dependency & Supply Chain Audit**: Run `npm audit` / `cargo audit` / `pip-audit` and remove unused or vulnerable packages.
12. **Safe Error Handling & Logging**: Return generic user-facing errors (no stack traces or SQL errors in HTTP responses) while logging structured details server-side without PII/tokens.

---

## Boundaries & Non-Goals

- **In Scope**: Enforcing ASDLC stages, Context Lake grounding, HITL gates, evidence-backed verification, and complete code delivery.
- **Out of Scope (Strict Non-Goals)**:
  - Do NOT ship unverified code or skip HITL approval on destructive/high-impact changes.
  - Do NOT provide theoretical prose when practical, testable code is requested.
