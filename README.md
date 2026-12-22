# Shared Skill Stack (AI Subscription Mastery)

A curated set of AI coding agent skills, rules, and workflows designed to stretch any AI subscription (Claude, Gemini, ChatGPT, Cursor, Windsurf, Antigravity) when building software, projects, and assignments.

Includes the plain, Discord-ready presentation deck: [`AI_Subscription_Mastery_Stack.pptx`](./AI_Subscription_Mastery_Stack.pptx) (import directly into Canva via **Upload** using 0 AI credits, or present in PowerPoint / Google Slides).

---

## The 5-Step Flow

```text
1. Map Context (Graphify)
   -> 2. Plan First (Architecture & DFD)
      -> 3. Build Lean (Caveman + Ponytail)
         -> 4. Craft UI (Hallmark + Impeccable + Taste + shadcn/ui)
            -> 5. Debug & Prove (Ranked Debugging + Evidence-Based ADSCLC)
```

---

## Included Skills (`skills/`)

### 1. Token & Code Efficiency
| Skill | What It Does | Upstream Link / Install |
|---|---|---|
| `caveman` | Strips filler prose (-50% to -70% output tokens) while keeping code, paths, and errors exact. | https://github.com/JuliusBrussee/caveman (`npx skills add https://github.com/JuliusBrussee/caveman`) |
| `ponytail` | "Lazy senior dev" — smallest complete diff, reuses existing code/stdlib, zero unrequested abstractions. | https://github.com/DietrichGebert/ponytail (`npx skills add DietrichGebert/ponytail`) |
| `ponytail-caveman` | Combined global skill unifying Ponytail + Caveman with `lite` / `full` / `ultra` / `off` levels. | Included in `skills/ponytail-caveman/` |
| `graphify` | Turns codebases, PDFs, and notes into a local AST + knowledge graph (`graphify-out/`) so agents stop blindly grepping 40 files. | https://github.com/Graphify-Labs/graphify |

### 2. Anti-AI-Slop UI Craft
| Skill | What It Does | Upstream Link / Install |
|---|---|---|
| `hallmark` | Together AI anti-slop design floor + `sloplint` real-browser linter. | https://github.com/Nutlope/hallmark (`npx skills add nutlope/hallmark -g`) |
| `impeccable` | Virtual design director (`audit`, `critique`, `polish`, `harden`). | https://github.com/pbakaus/impeccable (`npx impeccable install`) |
| `taste-skill` | Curated frontend art directions + tunable design dials. | https://github.com/Leonxlnx/taste-skill (`npx skills add Leonxlnx/taste-skill`) |
| `ui-craft-stack` | Unifies Hallmark with `shadcn/ui` (https://ui.shadcn.com), `lucide-react` (https://lucide.dev), and `motion` (https://motion.dev). | Included in `skills/ui-craft-stack/` |

### 3. Engineering & ADSCLC (AI-Driven Software Development Lifecycle)
| Skill | What It Does | Location |
|---|---|---|
| `architecture-and-dfd` | Breaks specs/rubrics into modules and Mermaid Data Flow Diagrams before coding. | `skills/architecture-and-dfd/` |
| `evidence-based-adsclc` | Enforces ADSCLC phase verification, real terminal/test proof before claiming "done", and complete runnable code (no `// ...` placeholders). | `skills/evidence-based-adsclc/` |
| `ranked-debugging` | Explains Why & How a bug happened in plain terms + 1–3 ranked fixes with trade-offs. | `skills/ranked-debugging/` |
| `backend-api-and-schema-contracts` | Strict API & schema contracts before implementation. | `skills/backend-api-and-schema-contracts/` |
| `automated-test-harness` | Deterministic unit/integration test harness workflow. | `skills/automated-test-harness/` |

### Optional Add-Ons (Install Upstream)
- **Neon Agent Skills** (Serverless Postgres, Auth, Branching): https://github.com/neondatabase/agent-skills
- **Open Mograph** (Editable launch videos & motion graphics): https://github.com/Chrixtia/open-mograph (`npx skills add Chrixtia/open-mograph`)

---

## Quick Setup

Copy the folders inside `skills/` into your agent's global skills directory:
- **Antigravity / Gemini**: `~/.gemini/config/skills/`
- **Claude Code**: `~/.claude/skills/`
- **Universal (`npx skills`)**: `~/.agents/skills/`
