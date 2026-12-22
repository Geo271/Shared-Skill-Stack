---
name: architecture-and-dfd
description: "Design system architecture, decompose complex engineering problems via divide-and-conquer, and create Data Flow Diagrams (DFDs) using Mermaid. Use when planning features, refactoring subsystems, mapping data pipelines, or designing client-server interactions."
---

# System Architecture, Divide-and-Conquer & Data Flow Diagrams

## Divide-and-Conquer Decomposition

When tasked with a complex feature or large refactor:
1. **Vertical Slicing (Tracer Bullets)**:
   - Break end-to-end features into independent vertical slices: Database Schema -> API Route/Controller -> Client State/API Hook -> UI View.
   - Deliver and test each slice incrementally with complete runnable code.
2. **Deep Module Design**:
   - Keep interfaces simple and implementations deep.
   - Shield the caller from implementation details (e.g., patient query caching, forward chaining rule evaluations, token decoding).
3. **Decoupled Boundaries**:
   - Strict separation between Business Logic (Services), Presentation (Components/Pages), Transport (Routes/Controllers), and Data Storage (Mongoose Models/Repositories).

---

## Data Flow Diagramming (Mermaid DFD)

Always visualize critical data pipelines using standard Mermaid syntax (`flowchart TD` or `sequenceDiagram`).
Include:
- **Actors**: User roles (Doctor, Nurse, Admin, Patient).
- **Client Components**: Forms, State stores, Cache.
- **Network Boundaries**: HTTP/HTTPS requests, JWT authentication, CORS, Rate Limiters.
- **Backend Services**: Controllers, Rule Engines, Auth Middleware, Validators.
- **Persistence Layer**: Primary DB (MongoDB), File storage, External notification gateways.

Example Mermaid Data Flow Format:
```mermaid
flowchart TD
    Client["Client: React / Vite"] -->|HTTPS + Bearer Token| Gate["Rate Limiter & Helmet Middleware"]
    Gate --> Auth["JWT & RBAC Auth Middleware"]
    Auth --> Controller["Route Controller: ActiveConsultation"]
    Controller --> Engine["Forward Chaining Diagnostic Service"]
    Engine --> DB[("MongoDB: Clinical Models")]
    Controller --> Audit["Audit Logger Service"]
```

---

## Boundaries & Non-Goals

- **In Scope**: Structural planning, API contract definition, DFD visualizations, architectural boundary validation, and decomposition plans.
- **Out of Scope (Strict Non-Goals)**:
  - Do NOT generate vague or abstract architecture diagrams without concrete code symbol references.
  - Do NOT introduce unneeded microservices or distributed systems complexity when a clean modular monolith suffices.
