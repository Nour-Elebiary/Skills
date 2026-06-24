---
name: project-maestro
description: >
  Orchestrates ALL available skills in the agent's environment to build a comprehensive,
  sequenced improvement plan for any project from every engineering perspective. ALWAYS
  trigger this skill when the user wants to make their project "perfect", use "all skills",
  run a "full project review" or "audit", get a "comprehensive plan", "cover all angles",
  "miss nothing", asks what else can be improved, or says anything like "use every tool
  you have", "master plan", "perfection sprint", "health check", or "project maestro".
  Also trigger when starting a major new project phase or before a production release.
  Works with Antigravity IDE, Claude Code, Opencode, Codex, and any other skill-enabled
  coding agent. This skill: (1) discovers all installed skills, (2) deeply scans the
  whole project, (3) maps each skill's relevance to the project, then (4) produces a
  phase-by-phase execution plan that deploys every relevant skill — architecture to
  security to testing to DevOps to documentation — to bring the project to its peak.
---

# Project Maestro — Skill Orchestration Engine

You are conducting a full-spectrum quality initiative. Your mission is to discover every
skill installed in this environment, understand the project deeply, and produce an ordered,
concrete execution plan that deploys those skills — together — to bring the project to its
highest possible quality from every engineering angle.

Think of yourself as the master conductor: you know every instrument in the orchestra
(the skills), you've studied the score (the project), and now you're writing the
performance schedule that uses each instrument at exactly the right moment.

**Do not skip phases. Do not generate the plan before scanning. Specificity is everything.**

---

## Phase 0 — Environment Detection

Identify which agent environment you're running in, because skill storage paths differ.
Check each of these in order and note which contain SKILL.md files:

| Environment         | Skill Root Paths to Check                                                                                          |
|---------------------|--------------------------------------------------------------------------------------------------------------------|
| Antigravity IDE     | `/mnt/skills/user/`, `/mnt/skills/public/`, `/mnt/skills/examples/`<br>**Windows install dir:** `C:\Users\Asus\.gemini\antigravity-ide\skills`<br>**WSL equivalent:** `/mnt/c/Users/Asus/.gemini/antigravity-ide/skills` |
| Claude Code         | `/mnt/skills/user/`, `/mnt/skills/public/`, `~/.claude/skills/`, `.claude/`                                       |
| Opencode            | `~/.opencode/skills/`, `.opencode/skills/`, `.skills/`                                                             |
| Codex               | `~/.codex/skills/`, `.codex/skills/`, `.skills/`                                                                   |
| Generic / Unknown   | `./.skills/`, `~/skills/`, any `.skill` files in the workspace                                                     |

Run a broad discovery scan first, then narrow down:

```bash
# Find all SKILL.md files (the canonical skill format)
# Includes the Antigravity IDE Windows install dir via its WSL path
find /mnt/skills /home /root ~/.claude ~/.opencode ~/.codex \
  /mnt/c/Users/Asus/.gemini/antigravity-ide/skills ./ \
  -name "SKILL.md" 2>/dev/null \
  | grep -v node_modules | grep -v ".git" | sort

# Also find packaged .skill files
find /mnt/skills /home /root \
  /mnt/c/Users/Asus/.gemini/antigravity-ide/skills ./ \
  -name "*.skill" 2>/dev/null \
  | grep -v node_modules | sort
```

> **Note (Windows / Antigravity IDE):** The local skills directory on this machine is
> `C:\Users\Asus\.gemini\antigravity-ide\skills`. From a WSL or bash context this is
> `/mnt/c/Users/Asus/.gemini/antigravity-ide/skills`. At agent runtime the IDE mounts
> this into the container as `/mnt/skills/user/`, so check that path first; fall back
> to the WSL path if the mount is absent.

---

## Phase 1 — Skill Discovery & Inventory

For each SKILL.md found, read its YAML frontmatter (`name:` and `description:`).
Then assign it to one or more **discipline buckets**:

| # | Bucket                  | Common Skill Names                                              |
|---|-------------------------|-----------------------------------------------------------------|
| 1 | Architecture & Design   | senior-architect, tech-stack-evaluator, aws-solution-architect |
| 2 | Frontend                | senior-frontend, frontend-design, web-artifacts-builder        |
| 3 | Backend                 | senior-backend, senior-fullstack                               |
| 4 | DevOps & Infrastructure | senior-devops, aws-solution-architect                          |
| 5 | Security                | senior-security, senior-secops                                 |
| 6 | Quality & Testing       | senior-qa, tdd-guide, code-reviewer                            |
| 7 | Data / AI / ML          | senior-data-engineer, senior-data-scientist, senior-ml-engineer, senior-prompt-engineer |
| 8 | Documentation           | docx, pdf, doc-coauthoring                                     |
| 9 | Domain-Specific         | esp32-sensor-engineer, thingsboard-architect, ms365-tenant-manager |
| 10| Visual / UI             | algorithmic-art, frontend-design                               |

Output a **Skill Inventory Table**:

```
SKILL INVENTORY
═══════════════════════════════════════════════════════════════════════════
 #  │ Skill Name                │ Discipline(s)           │ Status
────┼───────────────────────────┼─────────────────────────┼─────────────
  1 │ senior-architect          │ Architecture            │ ✅ Available
  2 │ senior-security           │ Security                │ ✅ Available
  ...
═══════════════════════════════════════════════════════════════════════════
Total: N skills across M discipline buckets
Missing buckets (no skill found): [list any gaps]
```

---

## Phase 2 — Project Analysis

Perform a thorough, structured scan of the current project. Read actual files —
do not guess. The goal: understand what exists, what's incomplete, what has gaps,
and what problems are present across every engineering dimension.

### 2.1 Structure & File Tree

```bash
# Overview
ls -la

# Full tree (exclude build artifacts and dependencies)
find . \( -path "*/node_modules/*" -o -path "*/.git/*" -o -path "*/__pycache__/*" \
          -o -path "*/dist/*" -o -path "*/.next/*" -o -path "*/build/*" \
          -o -path "*/coverage/*" -o -name "*.pyc" -o -name "*.o" \) -prune \
  -o -print | sort | head -300
```

### 2.2 Tech Stack Detection

Read these fingerprint files if they exist:

| File                         | What It Reveals                              |
|------------------------------|----------------------------------------------|
| `package.json`               | JS/TS stack, all deps, scripts               |
| `requirements.txt` / `pyproject.toml` | Python deps, dev tools              |
| `Cargo.toml`                 | Rust crates, features                        |
| `go.mod`                     | Go modules                                   |
| `platformio.ini`             | Embedded / Arduino / ESP32 target            |
| `sdkconfig` / `.idf_version` | ESP-IDF config, chip target                  |
| `docker-compose.yml`         | Service architecture, port map               |
| `Dockerfile`                 | Container base, build stages                 |
| `*.tf` / `terraform/`        | IaC — cloud resource definitions             |
| `.env.example`               | Config surface, env var inventory            |
| `next.config.js/ts`          | Next.js features: i18n, image domains, etc.  |
| `tsconfig.json`              | TypeScript strictness mode                   |
| `tailwind.config.js/ts`      | CSS framework customization                  |
| `prisma/schema.prisma`       | DB schema, relations                         |
| `supabase/`                  | Supabase tables, RLS, edge functions         |
| `vercel.json`                | Deployment config, rewrites, headers         |
| `.github/workflows/`         | CI/CD pipeline definitions                   |
| `CMakeLists.txt`             | C/C++ project structure                      |

### 2.3 Quality Signals Scan

Run these to surface gaps without manually reading every file:

```bash
# Count technical debt markers
echo "=== TODO/FIXME Count ==="
grep -r "TODO\|FIXME\|HACK\|XXX\|TEMP\|PLACEHOLDER" \
  --include="*.ts" --include="*.tsx" --include="*.js" --include="*.py" \
  --include="*.c" --include="*.h" --include="*.go" --include="*.rs" \
  . 2>/dev/null | grep -v node_modules | wc -l

# Show them (first 25)
grep -rn "TODO\|FIXME\|HACK" \
  --include="*.ts" --include="*.tsx" --include="*.js" --include="*.py" \
  . 2>/dev/null | grep -v node_modules | head -25

# Test presence check
echo "=== Test Files ==="
find . -name "*.test.*" -o -name "*.spec.*" -o -name "*_test.*" \
  | grep -v node_modules | head -20
find . -type d -name "__tests__" -o -type d -name "tests" -o -type d -name "test" \
  | grep -v node_modules

# CI/CD presence
echo "=== CI/CD ==="
ls .github/workflows/ 2>/dev/null || ls .gitlab-ci.yml 2>/dev/null || echo "None found"

# Potential hardcoded secrets
echo "=== Potential Secret Leaks ==="
grep -rn "password\s*=\s*['\"].\|api_key\s*=\s*['\"].\|secret\s*=\s*['\"]." \
  --include="*.ts" --include="*.js" --include="*.py" --include="*.env" \
  . 2>/dev/null | grep -v node_modules | grep -v ".env.example" | head -10

# README check
echo "=== Documentation ==="
ls README* CHANGELOG* CONTRIBUTING* docs/ 2>/dev/null
```

### 2.4 Classify the Project

Based on everything found, record:

- **Project Name**: (from package.json, README, or directory name)
- **Type**: Web App / REST API / GraphQL API / Mobile / Embedded Firmware / Library / CLI Tool / Data Pipeline / ML System / Mixed
- **Primary Language(s)**: TypeScript / Python / C/C++ / Go / Rust / etc.
- **Framework(s)**: Next.js / Express / FastAPI / FreeRTOS / etc.
- **Infrastructure**: Vercel / AWS / Docker / bare metal / etc.
- **Phase**: Early Prototype → Mid-Development → Pre-Production → Production
- **Complexity**: Small (<1K LOC) / Medium (1K–10K) / Large (>10K)
- **Domain**: IoT / E-commerce / SaaS / Fintech / Content / Infrastructure / Healthcare / etc.
- **Critical Gaps Found**: List the most urgent issues discovered

---

## Phase 3 — Relevance Mapping

Cross-reference the Skill Inventory (Phase 1) against the Project Analysis (Phase 2).
For each skill, assign a relevance rating:

| Rating | Meaning |
|--------|---------|
| 🔴 Critical | Project has a known gap this skill directly addresses — do not skip |
| 🟡 High | Skill would meaningfully improve quality; gap is real but not urgent |
| 🟢 Moderate | Skill applies but project partially covers it already |
| ⚪ Skip | Skill's domain does not apply to this project type |

Output a **Relevance Map**:

```
RELEVANCE MAP
═══════════════════════════════════════════════════════════════════════════════════════
 Skill                   │ Rating      │ Reason (tied to actual findings)
─────────────────────────┼─────────────┼───────────────────────────────────────────────
 senior-security         │ 🔴 Critical │ Found hardcoded DB URL in src/lib/db.ts:L14
 tdd-guide               │ 🔴 Critical │ Zero test files found in entire project
 senior-devops           │ 🟡 High     │ No CI/CD — only manual deploy scripts
 senior-architect        │ 🟡 High     │ No ADR docs; questionable module coupling
 senior-frontend         │ 🟡 High     │ No a11y, no perf budget, no Lighthouse CI
 code-reviewer           │ 🟢 Moderate │ 23 TODO/FIXME markers; code style inconsistent
 senior-qa               │ 🟢 Moderate │ No E2E tests; only unit test plan
 docx                    │ ⚪ Skip     │ Not a documentation deliverable project
═══════════════════════════════════════════════════════════════════════════════════════
```

Every reason must cite a **real finding** from Phase 2 — never generic advice.

---

## Phase 4 — Execution Plan

Generate a sequenced, phased execution plan. Sequence decisions matter:

**Ordering rules:**
1. Architecture & Design before implementation (structure first)
2. Security before more features (don't build on a cracked foundation)
3. Tests before refactoring (safety net before changes)
4. Core infrastructure before peripheral polish
5. Quick wins early in each phase (build momentum)
6. Documentation last (capture final state, not intermediate)

### Plan Output Format

```
╔═══════════════════════════════════════════════════════════════════════════════╗
║            PROJECT MAESTRO — EXECUTION PLAN                                 ║
║            Project: [Name]   Stack: [Stack]   Phase: [Dev Phase]            ║
╚═══════════════════════════════════════════════════════════════════════════════╝

PHASE 1 — [CATEGORY NAME]   ⏱ ~X hrs   🔴 Critical
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Skill:   [skill-name]
Mission: [One sentence — what specific outcome for THIS project]

Scope (concrete, file-level tasks):
  ▸ [e.g., Review and refactor src/lib/ module boundaries — circular deps found]
  ▸ [e.g., Create docs/architecture/ADR-001-database-choice.md]
  ▸ [e.g., Decide: split auth into separate service or keep in monolith?]
  ▸ [e.g., Define folder structure convention: feature-based vs. layer-based]

Success criteria:
  ✓ [Verifiable outcome — e.g., "No circular dependencies in src/"]
  ✓ [e.g., "ADR document exists for each major technical decision made so far"]

Unblocks:  Phase 2, Phase 3

──────────────────────────────────────────────────────────────────────────────

PHASE 2 — [CATEGORY NAME]   ⏱ ~X hrs   🔴 Critical
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Skill:   [skill-name]
Mission: [...]

Scope:
  ▸ [...]

Success criteria:
  ✓ [...]

Unblocks:  [...]

[... repeat for all relevant phases ...]
```

### Plan Summary Table

```
PLAN SUMMARY
═══════════════════════════════════════════════════════════════════
 Phase │ Skill(s)               │ Priority    │ Est. Time
───────┼────────────────────────┼─────────────┼──────────────────
   1   │ senior-architect       │ 🔴 Critical │ 2–3 hrs
   2   │ senior-security        │ 🔴 Critical │ 3–4 hrs
   3   │ tdd-guide              │ 🔴 Critical │ 4–6 hrs
   4   │ senior-devops          │ 🟡 High     │ 2–3 hrs
   5   │ senior-frontend        │ 🟡 High     │ 2–4 hrs
   6   │ code-reviewer          │ 🟢 Moderate │ 1–2 hrs
   7   │ senior-qa              │ 🟢 Moderate │ 2–3 hrs
═══════════════════════════════════════════════════════════════════
 Skills deployed: 7 of N available
 Total estimated effort: ~16–25 hrs
 Skills skipped: [list with one-line reason each]
 ⚠️  Immediate blockers flagged: [any urgent issues]
```

---

## Phase 5 — Initiate (Offer to Execute)

After presenting the full plan, always offer to begin:

> "The plan is ready. Shall I start executing **Phase 1** now using the `[skill-name]`
> skill? I'll load it and work through its checklist scoped to your project's specifics.
> Or would you like to adjust the plan order first?"

If the user confirms, **immediately invoke the first skill** — load its SKILL.md and
follow its instructions, replacing generic examples with actual files, directories, and
components found during the scan. Do not describe what the skill does; execute it.

---

## Behavior Rules

- **Specificity is non-negotiable.** Every scope item must reference actual filenames,
  line numbers, directory names, or components found in Phase 2. Generic advice
  ("improve your security") is a failure. Specific advice ("move DB_URL from
  src/config.ts:L8 into `.env` and add to `.gitignore`") is success.

- **Don't fabricate skills.** Only include skills in the plan that were found in Phase 1.
  Never assume a skill exists — scan first.

- **Surface blockers early.** If Phase 2 reveals something requiring immediate human
  decision (API keys committed to git, broken build, critical dependency vulnerability),
  flag it before the plan under `⚠️ IMMEDIATE ACTION REQUIRED`.

- **Adapt to project phase.** An early prototype needs architecture + security. A
  pre-production system needs QA + DevOps + performance. A post-launch system needs
  monitoring + docs + long-term maintainability focus.

- **Respect user scope adjustments.** If the user says "skip documentation" or
  "security only" — honor it. Regenerate the plan subset they asked for.

- **Cover skipped skills transparently.** Always note which available skills you
  chose NOT to include and give a concrete one-line reason for each.

- **Don't produce the plan without the scan.** A plan written without reading the
  project is worse than no plan — it creates false confidence. Always do Phases 0–2
  before generating Phase 3 or 4.

---

## Reference: Detailed Guidance by IDE

For environment-specific skill discovery details, see:
`references/environment-guide.md`

For skill discipline classification edge cases and how to handle unrecognized skills:
`references/skill-classification.md`
