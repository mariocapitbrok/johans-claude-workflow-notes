# 2026-11-09: HW #1 prep — Custom focus modes and personal pace

Session 4 homework item 1 is to run five sessions with different focus modes. The slide's advanced section also suggests adding focus types for my own work. I'm an architect doing mostly **PRD reviews** and some **production hotfixes**, so those became the two custom modes.

Repo: `claude-training`, branch `chore/session-4-homework` (not pushed).

## 1. Existing modes

`feature | bug | refactor | maintenance | architecture`, defined in `.claude/commands/StartSession.md`. The trainer asked for custom ones ([20:23]–[20:46]) and suggested PRD review himself.

## 2. `focus="prd-review"`

- **At start:** reads only the PRD under review plus `IMPLEMENTATION-MAP.md`. If no PRD is named, it lists the index and **asks** — it doesn't pick one. Skips templates.
- **Checklist:** problem and success metrics, testable acceptance criteria, fit with target architecture, data model, API contracts (envelope + Zod), security and privacy, non-functional needs, dependencies and sequencing, open questions.
- **Tools:** `/PRDValidate` and `/PRDFeasibility` (agents `prd-validator`, `technical-analyst`).
- **Output:** `docs/reviews/prd-{slug}-YYYY-MM-DD.md`, grouped as Blocking / Should fix / Questions for product. Decisions go to `decisions[]`.
- **Must not:** edit the PRD itself, start implementing, or create tasks before the review is accepted.

## 3. `focus="hotfix"`

- **At start:** shows `origin/main` (production) and open `bug`/`hotfix` issues; recommends the most severe.
- **Flow:** branch `fix/{issue}-{desc}` from `origin/main` → reproduce first (stop at 20 min) → minimal fix → `npm run lint` + `npx tsc --noEmit` → PR linking the issue (triggers the CI security review).
- **Must not:** refactor or tidy, fix the planted training defects, or bundle other uncommitted work.

## 4. `time` argument and Personal Pace

The trainer's example ([35:12]): put your own pace in the command once so time-boxed plans are realistic. New `time` argument (`1h`, `90m`, `half-day`) plus a table:

| Work | Pace (estimate) |
| --- | --- |
| PRD first pass | ~30 min |
| PRD deep review | 60–90 min |
| Hotfix | 15 reproduce → 30 fix → 15 verify; escalate at 20 min without repro |
| Small task (≤3 SP) | ~2 h |

Rules: plan 80% of the budget, keep 20% for verification and `/EndSession`; timed blocks; if a task doesn't fit, propose a slice.

These numbers are Claude's first guess. **Adjust after sessions 2–3.**

## 5. Other changes

- Summary header shows `Time: {time}`; new "Time-boxed Plan" section.
- `session-state.json` schema: new focus values and `session.timeBudget`.
- Usage examples: `focus="prd-review" time="1h"`, `focus="hotfix" time="1h"`.

## Commits

- `0500ab8 feat(StartSession): add prd-review and hotfix focus modes with time-boxed plans`

## Plan for the five sessions

| # | Command | Note |
| --- | --- | --- |
| 1 | `focus="maintenance"` | Session B from the HW #2 timing (done, to be ended) |
| 2 | `focus="prd-review" time="1h"` | `real-time-technician-tracking.md` |
| 3 | `focus="hotfix" time="1h"` | Needs a `bug` issue: status `in_progress` vs `in-progress` mismatch (real, not planted) |
| 4 | `focus="feature"` | Something small from a PRD |
| 5 | `focus="bug"` | Compare with hotfix — material for HW #4 |

Restart `claude` before each session so it loads the edited command. Record time and surprises for each.
