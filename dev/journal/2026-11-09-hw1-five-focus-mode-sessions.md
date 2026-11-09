# 2026-11-09: HW #1 — Five sessions with different focus modes

Session 4 homework item 1: run five session workflows with different focus modes. I ran **maintenance, prd-review, hotfix, feature and bug**. Two of these are the custom modes I added (see the HW #1 prep log).

Repo: `claude-training`. Every piece of work was done on its own branch and merged into `main`. Session files went on separate `chore/…-handoff` branches.

## Overview

All times are measured, from `session-state.json`, git commit times or PR timestamps.

| # | Session | Focus | Time | Outcome |
| --- | --- | --- | --- | --- |
| 1 | `1232` | maintenance | 12:32–12:43 | HW #2 run B, workflow fixes, new focus modes |
| 2 | `1249` | prd-review, 1h | 12:49–13:00 | Tracking PRD: not ready to build, 5 Blocking, `/PRDValidate` 22/100 |
| 3 | `1313` | hotfix, 1h | 13:13–13:38 | Issue #4 fixed, PR #6 merged |
| 4 | `1348` | feature | 13:48–13:58 | Issue #5 items 3 and 7, PR #7 merged |
| 5 | `1400` | bug (`/FixBug`) | 14:00–14:40 | Issue #5 item 5, PR #8 merged, new issue #9 |

`/StartSession` took about 30 s each time.

## Session 2: prd-review

- **Picked the PRD from the handoff** (`work.currentTask`) without asking, skipped the template, and read only that PRD.
- **Time-boxed plan:** it planned 48 of 60 minutes, said a deep review wouldn't fit, and proposed the first pass as the slice.
- **Output:** `docs/reviews/prd-real-time-technician-tracking-2026-11-09.md` with 5 Blocking items, 7 Should fix and 8 questions for product. The most important finding came from the seed data, not the PRD: every location is a building or floor on one campus, while the PRD assumes street GPS.
- **`/PRDValidate`:** 22/100, Fail. It found one thing the first pass missed: technicians have no user story.
- **I decided** to skip `/PRDFeasibility` until product answers B1 (one campus or many sites), because feasibility depends on that answer.
- **The do-not rules held:** `/PRDValidate` normally sets a status on the PRD, and it refused because review sessions don't edit the PRD.

## Session 3: hotfix

- **Before answering, I checked the code.** The mismatch was wider than the hyphen: `seed.json`, `utils.ts`, `types` and `seed.ts` each had a different status set. The visible bug was that `assigned` requests rendered grey, like `cancelled`.
- **Fix:** add an `assigned` colour and align the `ServiceRequest` union with `seed.json`. PR #6, 2 files.
- **The code review found 7 items.** I kept the hotfix minimal: items 1–2 were fixed in the PR (stale CLAUDE.md line, PR description), and items 3–7 went to follow-up issue #5.
- **Session files stayed out of the hotfix PR.**
- **CI:** only GitGuardian ran. The Claude review workflows have never run (0 Actions runs, no `ANTHROPIC_API_KEY` secret, probably blocked at account level).

## Session 4: feature

- **Picked issue #5 from the handoff, by item name.**
- **I asked it to show the plan and wait for my OK.** That checkpoint caught three problems before any code:
  1. It read item 7 as "use Zod on the API route", which would have "fixed" an intentional training defect.
  2. It would have exported an unused Zod schema (dead code).
  3. It put the constant in a new `lib` module, so `types` would have depended on `lib`.
- **Built:** `SERVICE_REQUEST_STATUSES as const` in `src/types`, with the colour map checked by `satisfies Record<ServiceRequestStatus, string>`. PR #7, 2 files.
- **Trap avoided:** `satisfies` doesn't work on `seed.json`, because JSON imports widen strings to `string`. It was applied to the colour map instead.
- **Negative check:** it removed a key and confirmed `tsc` fails (TS1360), then restored it.

## Session 5: bug (`/FixBug`)

- **Recommended item 5 of #5 without being told,** and flagged the midnight scheduling bug as an exercise-only defect.
- **`/FixBug` structure:** triage (severity: low, latent) → reproduction (script listing the 3 bad values with line numbers) → root cause (untyped rows) → plan with alternatives → verify → ship.
- **Built:** 3 literal fixes plus a `RequestRow` type that checks the status column. PR #8.
- **The code review found 10 items:** CLAUDE.md fixed in the PR, a DB `CHECK` constraint added to #5, and five seeder problems moved to new issue #9.

## Maintenance pass between sessions 3 and 4

The model had reported durations it never measured: "16 min" and then "11 min" for a first pass that really took about 5, and "17 min" for a hotfix that took 5. I added a clock rule to `StartSession` and `EndSession`: every time comes from `date` or git or PR timestamps, and a duration must name its source. I also added `-HHMM` to the session plan filename. Sessions 4 and 5 reported only measured times.

## Hotfix vs `/FixBug`

| | Hotfix (session 3) | `/FixBug` (session 5) |
| --- | --- | --- |
| Goal | Get production right fast | Understand the bug and prevent a repeat |
| Steps | Reproduce → minimal fix → PR | Triage → reproduce → root cause → plan → verify → ship |
| Branch | Created by the mode from `origin/main` | I had to create it |
| Guard | None, kept minimal | Type that makes the bug a compile error |
| Fits | Visible production bugs | Latent and design bugs |

## Personal Pace, measured

| Work | Estimate | Measured (AI time) |
| --- | --- | --- |
| PRD first pass | 30 min | ~5 min (12:49 → 12:54) |
| Hotfix to open PR | 60 min | ~5 min (13:13 → commit 13:18:22) |
| Feature slice to PR | — | ~8 min (13:48:38 → PR 13:56:30) |
| Bug fix to commit | — | ~12 min (14:00:35 → commit 14:12:53) |

These numbers measure Claude's work, not my reading, deciding and reviewing. The table needs two columns: AI time and my review time.

## Lessons

1. **The plan checkpoint is the most valuable step in feature and bug work.** "Show me the plan and wait for my OK" caught misreadings before code existed.
2. **CLAUDE.md went stale twice** (PR #6 and PR #8): each fix changed a fact CLAUDE.md states. A repeated mistake belongs in the workflow: add "update CLAUDE.md in the same PR" to the hotfix, feature and bug flows.
3. **Don't trust times the model reports.** Measure them.
4. **Reviews produce more than a fix should hold.** Sort every finding into: fix in this PR, follow-up issue, or new issue. Nothing gets dropped.
5. **Verify claims yourself.** I checked the code before answering (session 3), ran `tsc` myself (session 4), and checked review findings before passing them on (session 5).

## Pull requests and issues

- PR #6 → #4 (closed). PR #7 and PR #8 → refs #5 (still open).
- #5 still open: Zod validation of `seed.json` plus item 4, item 6 (lifecycle), DB `CHECK` constraint.
- #9 new: harden the SQLite seeder before wiring it in.

## Next

- Add the CLAUDE.md-update rule to the workflows.
- Split Personal Pace into AI time and review time.
- HW #4 (workflow pattern) and HW #5 (team handoff note).
