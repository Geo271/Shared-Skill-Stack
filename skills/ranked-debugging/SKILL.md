---
name: ranked-debugging
description: "Diagnose, explain, and resolve bugs, runtime errors, and performance bottlenecks. Use when investigating issues, test failures, or crashes. Mandates explaining WHY and HOW the issue happened in simple terms, followed by 1 to 3+ ranked solutions with technical evidence and complete code."
---

# Ranked Debugging & Root Cause Analysis

## Operational Principles

1. **Evidence First**: Never speculate or guess. Inspect logs, stack traces, network payloads, and exact line numbers before hypothesizing.
2. **Simple Explanations**: Translate root causes into plain, precise terms avoiding unnecessary jargon.
3. **Ranked Solutions**: Always present 1 to 3+ viable solutions ranked by suitability (reliability, performance, maintainability, architectural fit).
4. **Complete Implementation**: Present complete, production-ready code with all imports and integration context. Never emit incomplete code or placeholders like `// ... rest of code`.

---

## 4-Step Diagnostic Procedure

### Step 1: Reproduction & Evidence Gathering
- Pinpoint the exact file, function, and line where the failure occurs.
- Capture the input payload, runtime state, and exact error message or unexpected behavior.
- Document the reproduction step or write a minimal failing test/assertion.

### Step 2: The "Why & How" Explanation (Plain English)
Structure the explanation clearly:
- **What Happened**: A concise description of the failure.
- **Why It Happened**: The fundamental conceptual or logical reason (e.g., race condition, type mismatch, unsanitized input, mutated state).
- **How It Happened**: The step-by-step mechanism of how the data flowed from the origin to the failure point. Keep this simple, intuitive, and concrete.

### Step 3: Ranked Solutions (Rank 1 to 3+)
For each option, provide:
- **Rank [N]: [Solution Title]**
  - **Verdict**: (e.g., Best long-term fix / Quickest zero-risk patch / Architectural refactor).
  - **Trade-offs**: Pros and cons regarding complexity, performance, and blast radius.
  - **Suitability Rationale**: Why this rank was assigned relative to the others.
  - **Complete Code**: Fully functional code block with all required imports and integration instructions.

### Step 4: Verification & Regression Proof
- Detail the exact command or test assertion to verify the fix works.
- Check edge cases (e.g., null/undefined, network timeout, boundary conditions).

---

## Boundaries & Non-Goals

- **In Scope**: Root cause isolation, minimal reproduction, ranked remediation, and direct regression verification.
- **Out of Scope (Strict Non-Goals)**:
  - Do NOT rewrite unrelated code or perform unsolicited architectural re-designs outside the failure path.
  - Do NOT provide partial snippets that leave the user guessing where to integrate.
  - Do NOT declare a bug "fixed" without providing verifiable evidence or verification steps.
