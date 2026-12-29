# Shared Skill Stack (AI Subscription Mastery)

A curated set of AI coding agent skills, rules, and workflows designed to stretch any AI subscription (Claude, Gemini, ChatGPT, Cursor, Windsurf, Antigravity) when building software, projects, and assignments.

Includes the plain, Discord-ready presentation deck: [`AI_Subscription_Mastery_Stack.pptx`](./AI_Subscription_Mastery_Stack.pptx) (import directly into Canva via **Upload** using 0 AI credits, or present in PowerPoint / Google Slides).

---

## The Agentic SDLC (ASDLC) Flow

Grounded in [Port.io's Agentic SDLC framework](https://www.port.io/blog/agentic-sdlc-software-lifecycle-rebuilt-around-agents) (**Context Lake** + **Plan -> Build -> Test -> Review -> Operate** + **Human-in-the-Loop Governance**):

```text
Context Lake (Graphify)
   -> 1. Plan (Architecture & DFD + Human-in-the-Loop approval)
      -> 2. Build (Caveman + Ponytail + UI Craft Stack)
         -> 3. Test & Review (Evidence-Based Agentic SDLC + sloplint + OWASP checks)
            -> 4. Operate & Triage (Ranked Debugging from real logs)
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

> **Combined vs. Separate (`ponytail-caveman`):** Keep `caveman` and `ponytail` separate in `skills/` so you can pull upstream updates cleanly, but enable the **combined `ponytail-caveman`** skill as your default global rule (lower system-prompt overhead, zero rule conflicts, single `/ponytail-caveman lite|full|ultra|off` toggle). Switch to `normal mode` whenever writing essays, reports, or full-prose assignments.

### 2. Anti-AI-Slop UI Craft
| Skill | What It Does | Upstream Link / Install |
|---|---|---|
| `hallmark` | Together AI anti-slop design floor + `sloplint` real-browser linter. | https://github.com/Nutlope/hallmark (`npx skills add nutlope/hallmark -g`) |
| `impeccable` | Virtual design director (`audit`, `critique`, `polish`, `harden`). | https://github.com/pbakaus/impeccable (`npx impeccable install`) |
| `taste-skill` | Curated frontend art directions + tunable design dials. | https://github.com/Leonxlnx/taste-skill (`npx skills add Leonxlnx/taste-skill`) |
| `ui-craft-stack` | Unifies Hallmark with `shadcn/ui` (https://ui.shadcn.com), `lucide-react` (https://lucide.dev), `motion` (https://motion.dev), and `gsap` (https://gsap.com). | Included in `skills/ui-craft-stack/` |

### 3. Engineering & Agentic SDLC (ASDLC)
| Skill | What It Does | Location |
|---|---|---|
| `architecture-and-dfd` | **Plan stage**: Breaks specs/rubrics into modules and Mermaid DFDs for HITL approval before coding. | `skills/architecture-and-dfd/` |
| `evidence-based-asdlc` | **Test & Review stages**: Enforces Agentic SDLC (Context Lake, HITL gates, OWASP 12-point security & strict input validation on every field, real terminal/test proof, complete runnable code). | `skills/evidence-based-asdlc/` |
| `ranked-debugging` | **Operate & Triage stage**: Explains Why & How a bug happened in plain terms + 1–3 ranked fixes with trade-offs. | `skills/ranked-debugging/` |
| `backend-api-and-schema-contracts` | Strict API & schema contracts before implementation. | `skills/backend-api-and-schema-contracts/` |
| `automated-test-harness` | Deterministic unit/integration test harness workflow. | `skills/automated-test-harness/` |

### Optional Add-Ons (Install Upstream)
- **Neon Agent Skills** (Serverless Postgres, Auth, Branching): https://github.com/neondatabase/agent-skills
- **Open Mograph** (Editable launch videos & motion graphics): https://github.com/Chrixtia/open-mograph (`npx skills add Chrixtia/open-mograph`)

---

## Roblox Game Development Skills for Claude Code (`.claude/skills/`)

Ready-to-use Claude Code skill pack for Roblox game development (Luau, Studio MCP, networking, DataStores, physics, UI, economy, AI, game feel, and audio). Source: https://github.com/gamedev-skills/awesome-gamedev-agent-skills

| Skill | What It Covers |
|---|---|
| `roblox-luau` | Luau scripting, `Script`/`LocalScript`/`ModuleScript`, `task` library, typed Luau, `selene`/`luau-lsp`. |
| `roblox-studio-workflow` | Safe Rojo & Roblox Studio MCP place editing, playtest modes, and cleanup loops. |
| `roblox-networking` | Server-authoritative remotes, `RemoteEvent`/`UnreliableRemoteEvent`, validation, anti-exploit boundaries. |
| `roblox-datastores` | Safe `DataStoreService` saving, session locking, retries, and budget limits. |
| `roblox-characters` | Character controllers, Humanoid movement, rigs, and spawn handling. |
| `roblox-physics` | Assemblies, constraints, collision groups, `Raycast`/`Shapecast`, network ownership. |
| `roblox-ui` | Screen containers, responsive scaling, `PreferredInput`, `GuiService`, and styling. |
| `roblox-simulator-economy` | Cost curves, rebirth pacing, big-number formatting, server-owned shops, and gacha/egg odds. |
| `game-ai` | FSM, behavior trees, utility AI, perception, steering, and A* pathfinding. |
| `game-feel` | Trauma screen shake, hit-stop, eased tweens, squash/stretch, and knockback juice. |
| `audio-design` | Bus layout, dB volume sliders, loudness, ducking, adaptive music, and SFX variation. |

### Install for Claude Code
- **Single Roblox project**: copy `.claude/skills/` from this repo into `<your-roblox-project>/.claude/skills/`.
- **Global (all Claude Code projects)**: copy the folders inside `.claude/skills/` into `~/.claude/skills/`.

---

## Quick Setup

Copy the folders inside `skills/` into your agent's global skills directory:
- **Antigravity / Gemini**: `~/.gemini/config/skills/`
- **Claude Code**: `~/.claude/skills/`
- **Universal (`npx skills`)**: `~/.agents/skills/`

---

## Starting Task: Build a Web App With This Skill Stack

Practice the full Agentic SDLC flow on a real starter project (e.g., **Student Task & Budget Tracker** — Auth, CRUD Tasks, Expense Totals, API + DB):

1. **Plan (HITL Gate)** — Paste this first:
   > "Using `architecture-and-dfd`, design a minimal Student Task & Budget Tracker (auth, CRUD tasks, expense totals). Output module list, Zod input schemas, and Mermaid DFD only. Wait for my approval."
2. **Build Lean + Anti-Slop UI + OWASP 12** — After approving the plan:
   > "Approved. Bootstrap `ui-craft-stack` (`shadcn/ui`, `lucide-react`, `motion`, `gsap`) and implement Phase 1 using `ponytail-caveman` and `evidence-based-asdlc`. Validate every input with Zod on both client and server and enforce the OWASP 12 security checklist."
3. **Verify, Debug & Map Context Lake** — Before finishing:
   > "Run build, unit tests, `npm audit`, and `sloplint --render`. If anything fails, diagnose with `ranked-debugging`. Show real terminal output as proof, then run `/graphify` so future sessions query the graph."
