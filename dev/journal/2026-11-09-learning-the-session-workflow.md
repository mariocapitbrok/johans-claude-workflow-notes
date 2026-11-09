# 2026-11-09: Learning the session workflow and documenting the framework

A working session with Claude Code to understand how `/StartSession` and `/EndSession` work, document the Claude Workflow framework, and prepare a hands-on test of the session cycle.

Repos involved: `claude-training` (where the workflow is installed) and `claude-workflow-notes` (this repo). I also read `claude-workflow` and `claude-workflow-plugin`, without changing them.

## 1. How `/StartSession` works

`/StartSession` is a Markdown prompt in `.claude/commands/StartSession.md`, not code. Claude reads it and follows it with its normal tools.

- **Step 1:** gathers context in one parallel batch. It reads `session-state.json` and `CURRENT-STATE.md`, runs `git log` and `git status`, queries the task tracker, and checks the workflow version.
- **Step 2:** shows a summary: the previous session, active issues, a recommended first task and the working tree.
- **Step 3:** writes the summary to `docs/planning/session-plan-YYYY-MM-DD.md`.
- **Step 4:** marks the session active in `session-state.json`, keeping the handoff fields carried over from the last session.

The copy in `claude-training` differs from the base version in `claude-workflow`: it adds an `architecture` focus mode.

## 2. Where the session summary is

There wasn't one. `/EndSession` writes `docs/planning/session-summary-YYYY-MM-DD.md`, and it hadn't been run in the project. Today's `session-plan-2026-11-09.md` was the only daily file.

## 3. What today's session plan contained

Almost nothing. An earlier session (09:32) was never closed with `/EndSession`, so nothing was carried over. The task tracker was offline, because neither the `docs/` Markdown tracker nor a GitHub Project exists yet. The recommendation was to set up the tracker with `/SetupProjectMeta`, and to open a PR for the branch `chore/migrate-backlog-commands-to-tracker` if its work is done.

**Lesson:** the memory only exists if `/EndSession` is run.

## 4. Plan for learning the cycle

1. Read `StartSession.md`, `EndSession.md` and `SessionStatus.md`.
2. Run a full cycle and diff `session-state.json` before and after: `/SessionStatus` → add a task, decision and note → `/EndSession` → `/StartSession`.
3. Try the focus modes (exercise `claude-training/exercises/session-4`).
4. Connect a tracker so issues and recommendations appear.

I saved a copy of `session-state.json` to compare against later.

## 5. The Claude Code prompt bar

- `[⧉ In SessionStatus.md]`: the file open in VS Code, shared with Claude as context.
- Grey `/SetupProjectMeta`: a suggested prompt. `Tab` or `→` accepts it.
- `⏵⏵ auto mode on`: the permission mode. `Shift+Tab` cycles through the modes.
- `PR #3`: the current branch already has an open pull request.

## 6. Why the framework exists, and its limits

We discussed what problems Johann Beukes was likely solving and where the framework falls short. This became the document `claude-workflow-objectives-and-limits.md`.

- **Objectives:**
  1. Memory between conversations
  2. Consistent results across developers
  3. Fast session starts
  4. Connection to the backlog
  5. One setup for many project types
  6. Teachable and easy to hand over
- **Limits:**
  1. Session files are committed to git, so two developers on the same branch can conflict
  2. It runs on prompts, so behavior can vary and there's no validation
  3. Memory depends on running `/EndSession`
  4. It's only as useful as the tracker
  5. The team maintains it and merges upstream changes by hand
  6. Several commands still assume Linear

The title was first "What the Claude Workflow solves, and where it falls short". I proposed "Session Workflow Objectives and Limits", but we settled on **"Claude Workflow: Objectives and Limits"**, because only half the content is about sessions.

## 7. Documents added to `claude-workflow-notes/docs/`

| Document | Contents |
| --- | --- |
| `claude-workflow-objectives-and-limits.md` | Objectives O1–O6 and limits 1–6 |
| `framework-workflows.md` | The eight workflows (Session, Coding, Quality, PRD flow, Cycles, Backlog and docs, Setup and extension, CI reviews), their commands, which objectives each serves, and which still assume Linear |
| `how-to-install.md` | Installing the framework in another project, from plugin to first session, plus updating and troubleshooting |
| `cheatsheet.md` | Printable summary: the daily loop, all commands, key files, Claude Code keys |
| `overview.md` (updated) | Lists the new documents |

**Correction along the way:** the base layer has 29 commands, and the `nextjs-development` variant adds `/CreateComponent` and `/CreateAPIRoute`, for 31 in `claude-training`.

**Committed and pushed:** I committed on a branch `docs/framework-guides` as `af14412`, fast-forwarded `main`, pushed to `origin/main`, and deleted the branch.

## 8. Resetting for a different test

Meanwhile, `/EndSession` was run in `claude-training`. It wrote `session-summary-2026-11-09.md`, updated `CURRENT-STATE.md` and `session-state.json`, and deleted the session plan.

I decided to discard that and start again with a different test. These were uncommitted changes, and I restored them to the last commit on `chore/migrate-backlog-commands-to-tracker`:

- `CURRENT-STATE.md`, `session-state.json` and `session-plan-2026-11-09.md` were restored with `git restore`.
- `session-summary-2026-11-09.md` was deleted.

The restored state is the 09:32 session (`session-2026-11-09-0932`, focus "new feature", still `active`). The 09:54 session was never committed, so it disappeared with the reset, and the earlier saved copy of `session-state.json` no longer applies. The documents in this repo were not affected.

## Next

- Choose and run the new test of the session cycle, saving a fresh copy of `session-state.json` first.
- Set up the tracker with `/SetupProjectMeta`.
- Decide what to do with PR #3 on `chore/migrate-backlog-commands-to-tracker`.
