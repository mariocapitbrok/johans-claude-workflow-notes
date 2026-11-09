# Framework Workflows

The Claude Workflow framework installs 29 base commands in a project, and a variant can add more. The `nextjs-development` variant adds `/CreateComponent` and `/CreateAPIRoute`, for 31 in total. Together with the CI reviews that run on pull requests, they form eight workflows. This note lists each workflow, the commands in it, and the objectives it serves.

The objectives are described in [claude-workflow-objectives-and-limits.md](claude-workflow-objectives-and-limits.md). The commands are the ones installed in `claude-training` (workflow v2.4.0, `nextjs-development` variant), and their definitions are in `.claude/commands/`.

## Objectives, for reference

| # | Objective |
| --- | --- |
| O1 | Keep memory between Claude Code conversations |
| O2 | Get consistent results across developers |
| O3 | Start sessions fast, without wasted effort |
| O4 | Connect Claude to the team's backlog |
| O5 | Fit different kinds of project with one setup |
| O6 | Make the framework teachable and easy to hand over |

## Workflows and objectives at a glance

| Workflow | O1 Memory | O2 Consistency | O3 Fast start | O4 Backlog | O5 Fits projects | O6 Handover |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| [1. Session](#1-session) | ● | | ● | ● | | |
| [2. Coding](#2-coding) | | ● | | | ● | |
| [3. Quality](#3-quality) | | ● | | | | |
| [4. PRD flow](#4-prd-flow) | | ● | | ● | | |
| [5. Cycles](#5-cycles) | | ● | | ● | | |
| [6. Backlog and docs](#6-backlog-and-docs) | ● | | | ● | | |
| [7. Setup and extension](#7-setup-and-extension) | | | | | ● | ● |
| [8. CI reviews](#8-ci-reviews) | | ● | | | | |

● = the workflow's main purpose includes this objective.

## 1. Session

Keeps memory from one working session to the next.

| Command | What it does |
| --- | --- |
| `/StartSession` | Loads the previous handoff, git state and assigned issues, then writes the plan for the day |
| `/SessionStatus` | Shows the current session state without changing anything |
| `/EndSession` | Writes the session summary and handoff notes, updates the state files, and deletes the plan for the day |

**Objectives:**
- **O1:** `session-state.json` carries tasks, blockers, decisions and notes between sessions.
- **O3:** `/StartSession` gathers everything in one parallel batch and lists what it must not do.
- **O4:** it pulls in assigned issues and recommends the first task.

## 2. Coding

Builds and changes code by following a fixed procedure.

| Command | What it does |
| --- | --- |
| `/ImplementFeature` | Implements a feature end to end |
| `/FixBug` | Diagnoses and fixes a bug |
| `/RefactorCode` | Plans and carries out a refactoring |
| `/CreateComponent` | Creates a React component with TypeScript and tests |
| `/CreateAPIRoute` | Creates a Next.js API route with validation, error handling and tests |

**Objectives:**
- **O2:** every developer gets the same procedure.
- **O5:** in `claude-training`, `/ImplementFeature`, `/FixBug` and `/RefactorCode` are the Next.js variant versions. They route work to specialist agents (`nextjs-specialist`, `react-component-writer`, `api-route-designer`, `schema-designer`) and fall back to the base `code-writer` for generic code.

## 3. Quality

Checks code before it ships.

| Command | What it does |
| --- | --- |
| `/ReviewCode` | Reviews architecture, security and alignment with the PRD |
| `/RunSecurityAudit` | Audits vulnerabilities, dependencies and configuration |
| `/GenerateTests` | Writes test plans with unit, integration and edge-case coverage |

**Objectives:**
- **O2:** reviews and tests follow the same checklist every time.

## 4. PRD flow

Turns a product requirements document (PRD) into work items. The commands run in this order:

`/PRDIntake` → `/PRDValidate` → `/PRDEnrich` → `/PRDFeasibility` → `/PRDSequence` → `/Breakdown`

| Command | What it does |
| --- | --- |
| `/PRDIntake` | Imports a PRD from Coda, Confluence or a local file and creates or links a Linear Initiative |
| `/PRDValidate` | Checks the PRD is complete and produces a scored validation report |
| `/PRDEnrich` | Adds technical context, risk analysis and complexity estimates |
| `/PRDFeasibility` | Estimates resources and assesses risk |
| `/PRDSequence` | Recommends the order to implement several initiatives, based on dependencies, risk and value |
| `/Breakdown` | Splits the PRD into sized, prioritized work items with dependencies, and can create them in Linear |

**Objectives:**
- **O2:** every PRD is checked and sized the same way.
- **O4:** the result ends up as items in the tracker.

## 5. Cycles

Plans and reports on sprints, which the framework calls cycles.

| Command | What it does |
| --- | --- |
| `/CyclePlan` | Plans a cycle around team capacity, with scope recommendations and risks |
| `/CycleCommit` | Commits the draft plan to Linear and notifies the team |
| `/CycleStatus` | Shows progress, blockers and check-in data |
| `/CycleRetro` | Analyzes the cycle for the retrospective, including how accurate estimates were |
| `/CycleSummary` | Produces end-of-cycle metrics, a demo script and release notes |

Planning uses the team roster in `knowledge/team/team-roster.md`, which records each person's role, velocity and skills.

**Objectives:**
- **O2:** planning and retrospectives follow the same method.
- **O4:** plans and status come from, and go back to, the tracker.

## 6. Backlog and docs

Records work and keeps project documentation current.

| Command | What it does |
| --- | --- |
| `/LogNewFeature` | Logs a feature, bug or task to the `docs/` Markdown tracker and syncs it to GitHub |
| `/LookupFeature` | Searches the tracker by keyword or phrase |
| `/SyncLinear` | Syncs with Linear manually |
| `/UpdateDocs` | Audits, syncs and updates project documentation |

**Objectives:**
- **O4:** work is captured in the tracker as it comes up.
- **O1:** the tracker and docs keep knowledge that outlives any one conversation.

## 7. Setup and extension

Installs the framework and adapts it to a project.

| Command | What it does |
| --- | --- |
| `/SetupWorkflow` | Installs or updates the framework in a project |
| `/SetupProjectMeta` | Configures the GitHub repo, the GitHub Project and the `docs/` Markdown tracker. Run it once per project |
| `/CheckMCPStatus` | Checks that MCP servers are connected and match what the project needs |
| `/CreateVariant` | Creates a new variant for a type of project |
| `/SubmitVariant` | Sends a variant, or changes to one, upstream as a pull request |

**Objectives:**
- **O5:** variants and the base/variant/local layers adapt one framework to many projects.
- **O6:** a new team can install, configure and extend the framework on its own.

## 8. CI reviews

Run on every pull request through GitHub Actions, outside Claude Code.

| Workflow file | What it does |
| --- | --- |
| `.github/workflows/code-review.yml` | Claude reviews the pull request's code |
| `.github/workflows/security-review.yml` | Claude reviews the pull request for security issues |

Both use `anthropics/claude-code-action` and need the `ANTHROPIC_API_KEY` repo secret.

**Objectives:**
- **O2:** every pull request gets the same review, whoever wrote it.

## Which workflows still assume Linear

`claude-training` tracks work in a `docs/` Markdown tracker that syncs one way to GitHub. Several workflows were written for Linear and Coda and haven't been migrated:

| Workflow | Linear dependency |
| --- | --- |
| Session | `/EndSession` step 2 updates Linear issues and posts a project update. Pass `skipSync` to skip it |
| PRD flow | `/PRDIntake` creates a Linear Initiative. `/Breakdown` can create Linear issues |
| Cycles | All five commands. `/CycleCommit` writes the plan to Linear |
| Backlog and docs | `/SyncLinear` |

Until these are migrated, they only work fully on a project that uses Linear. This is limit 6 in [claude-workflow-objectives-and-limits.md](claude-workflow-objectives-and-limits.md#6-part-of-the-framework-still-assumes-linear).
