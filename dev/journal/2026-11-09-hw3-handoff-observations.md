# 2026-11-09: HW #3 — Handoff observations

Session 4 homework item 3: end one session, start another, observe how context flows. Collected across the morning session, the HW #2 timing runs and the five HW #1 sessions.

Repo: `claude-training`.

## 1. Closing the empty morning session

The 09:32 session (focus "new feature") was still `active` with no work recorded. I closed it before starting the homework, so the next `/StartSession` wouldn't build on stale state:

```
/EndSession skipSync message="Empty session, closing before homework 5"
```

`skipSync` because Step 2 of `/EndSession` calls Linear, which isn't configured.

What changed in `session-state.json`:

- `session.status` → `"ended"`, `endedAt` set
- `notes[]` got a summary and a `next` list
- `integrations.coda` → `integrations.docs` (picked up the schema change from HW #2.1)
- `session-plan-2026-11-09.md` deleted, `session-summary-2026-11-09.md` written

## 2. The handoff picked the wrong task

`/EndSession` set:

```json
"currentTask": { "title": "Homework 5: Session 5 exercises (exercises/session-5/)" }
```

It read "homework 5" in my message as **the Session 5 exercises**. I meant the homework *due before* Session 5. I corrected the title by hand to `"Session 4 homework (due before Session 5): MCP startup, focus-mode sessions, handoff"`.

**Lesson:** the handoff turns a vague message into a confident, specific instruction (the trainer's point at [48:10]). The message must name the exact next action.

## 3. A specific message for session B

Template that worked: **done** (with numbers) → **where the work lives** (branch, pushed or not) → **next** (exact command and file) → **caveats**.

```
/EndSession skipSync message="Maintenance session for Session 4 homework. Done: HW2 MCP optimization (claude.ai connectors disabled via settings env; StartSession 20s to 16s; /mcp shows no servers). Fixed EndSession summary filenames (now -HHMM, same-day sessions no longer overwrite) and restored the overwritten 0932 summary. Added prd-review and hotfix focus modes, time budget argument and Personal Pace table to StartSession. All committed on chore/session-4-homework, not pushed. Next: HW1 session 2, /StartSession focus=prd-review time=1h on knowledge/prd/real-time-technician-tracking.md. Note: Personal Pace numbers are estimates, adjust after sessions 2-3. Known issue: knowledge/prd/field-service-dashboard.md has the wrong title (copy of technician tracking PRD)."
```

No double quotes inside the message, so the argument parsing can't break.

**Check after running:** `work.currentTask` in `session-state.json` should name the PRD review.

## 4. Summaries overwritten

Run A's `/EndSession` overwrote the morning summary because filenames had no time. Fixed (`-HHMM`) and restored from git. Details in the HW #2 log.

## 5. Sessions B to 5: what carried over

| Handoff | What `/StartSession` received | Result |
| --- | --- | --- |
| B → 2 | `currentTask` = PRD review of the named file | ✅ Picked the PRD without asking |
| 2 → 3 | Hotfix task, `/PRDFeasibility` in `blocked` with its reason, PRD-owner item in `inProgress` | ✅ Everything kept, including the deliberate skip |
| 3 → 4 | #5 with items 3 and 7 by name, CI blocker | ✅ Recommended #5 from the handoff |
| 4 → 5 | Remaining #5 items | ✅ Recommended item 5 without being told |

The PRD-owner item survived four handoffs.

## 6. What went wrong, and what fixed it

- **A vague message became a confident wrong task** (section 2). Fix: name the exact next command and file.
- **`/EndSession` checked the message against reality.** In session 3 I ended before doing part of the work the message claimed. It recorded "Unverified at end: … none of that was on PR #6" instead of copying the claim. The handoff validates, it doesn't just transcribe.
- **Guessed durations got stored as facts** ("16 min", "17 min"). Fix: the clock rule in the commands. Times come from `date` or git, and every duration names its source.
- **Numbers without names drifted.** One session labelled review "item 3" as the wrong item. Carrying names next to numbers ("item 3 (typed status map)") made the mistake detectable, and it was fixed before merging.
- **An open action surfaced in every session but was never done.** "Issue #5 is unassigned" appeared at the start of sessions 4 and 5. The handoff can remind you, but only a person acts on it.

## 7. Message template that worked

**What was done** (with measured numbers) → **where the work lives** (branch, PR, pushed or not) → **decisions** → **what was deliberately not done, and why** → **where each review finding went** → **lesson** → **next session** (exact command and target) → "compute durations from date and git".

## Result

The handoff works when the message is specific. Without the clock rule it carries guesses as facts, but `/EndSession` checks the message against the repository.

## Next

- HW #5: post one handoff note to a teammate (`gh` issue comment or Slack).
