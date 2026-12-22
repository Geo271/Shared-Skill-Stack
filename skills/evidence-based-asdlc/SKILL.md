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

---

## Boundaries & Non-Goals

- **In Scope**: Enforcing ASDLC stages, Context Lake grounding, HITL gates, evidence-backed verification, and complete code delivery.
- **Out of Scope (Strict Non-Goals)**:
  - Do NOT ship unverified code or skip HITL approval on destructive/high-impact changes.
  - Do NOT provide theoretical prose when practical, testable code is requested.
