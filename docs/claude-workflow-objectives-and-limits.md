# Claude Workflow: Objectives and Limits

The Claude Workflow (`claude-workflow` and its plugin) adds commands such as `/StartSession`, `/EndSession`, `/ImplementFeature` and `/FixBug` to Claude Code. This note explains the objectives it appears to be built for and the limits to know about before a team relies on it.

The README doesn't say why it was built. The objectives below are read from its design and from the commands themselves. For what each repo is, see [overview.md](overview.md). For the workflows that put these objectives into practice, see [framework-workflows.md](framework-workflows.md).

## Objectives

### 1. Claude Code forgets everything between conversations

Every new Claude Code conversation starts from nothing. What was finished yesterday, what is half done, and which decisions were made and why are all gone. Without help, a developer has to explain it all again, or Claude makes choices that go against earlier ones.

This is the main problem the workflow addresses. `/EndSession` writes the session's memory to files in the repo, and `/StartSession` reads it back:

| File | Purpose |
| --- | --- |
| `docs/planning/session-state.json` | Machine-readable handoff: current task, work in progress, blockers, decisions with their rationale, notes |
| `docs/planning/CURRENT-STATE.md` | Project status a person can read |
| `docs/planning/session-plan-YYYY-MM-DD-HHMM.md` | Plan for the day, written by `/StartSession` and deleted by `/EndSession` |
| `docs/planning/session-summary-YYYY-MM-DD-HHMM.md` | Summary of the session, written by `/EndSession` |

Decisions are stored with their rationale, so later sessions build on them and don't reopen them by accident.

### 2. Results vary from one developer to the next

Each person prompts Claude differently, so quality and approach vary. The commands give the whole team the same tested procedure for common jobs. In effect, they write a team process down as prompts.

### 3. Sessions start slowly and waste effort

Left alone, Claude tends to explore too much at the start: spawning subagents, scanning folders, re-reading files it already has, checking connections separately. The "What NOT to Do" list in `StartSession.md` rules these out, and all context is gathered in one parallel batch of calls. That keeps startup fast and cheap.

### 4. The assistant is disconnected from the team's backlog

The real priorities live in Linear, GitHub Projects or Coda. `/StartSession` pulls in the issues assigned to you and recommends a first task, and `/EndSession` can post an update. Claude then works on what the team has prioritized, not just whatever came up last in the conversation.

### 5. One setup has to fit different kinds of project

Components are layered:

- **Base:** shared commands, agents and tasks.
- **Variant:** per technology, for example `nextjs-development` or `crewai-python`.
- **Local:** project-specific files.

A Next.js project and a Python project share the same core workflow and each gets its own specialist agents. `.claude/workflow-manifest.json` records the layer each file came from, so updates don't overwrite local files.

### 6. It has to be teachable and handed over

The repo is packaged as a starter project that a client team learns, then owns and adapts. The training exercises in `claude-training` follow the same commands.

**In short:** the workflow turns Claude Code from a capable assistant that forgets everything into a team member that keeps context, follows a shared process and works from the team's backlog.

## Limits

### 1. Session files are committed to git

In `claude-training`, `session-state.json`, `CURRENT-STATE.md` and the daily `session-plan-*.md` are all tracked by git, and none of them are in `.gitignore`.

- **Upside:** the memory is backed up, and a teammate on the same branch can see where work was left.
- **Downside:** `session-state.json` describes one person's session: one current task and one start time. If two developers use the session commands on the same branch, they overwrite each other's state or get merge conflicts. Daily plan files also add noise to commits and PRs, even though they are meant to be temporary.

**What to do:** decide whether this is what the team wants. If it isn't, add `docs/planning/session-plan-*.md`, and possibly `session-state.json`, to `.gitignore`.

### 2. It runs on prompts, not code

The commands are Markdown instructions that Claude interprets. They aren't scripts.

- The same command can behave slightly differently between runs, or after a model update.
- Nothing checks that `session-state.json` has the right structure. If it is written wrong, the next session reads bad data and nothing reports an error.
- When something goes wrong, you debug it by reading the prompt and working out what Claude understood. There is no stack trace.

### 3. The memory only exists if the session is closed

Everything carried over depends on someone running `/EndSession`. If a session ends without it, the handoff is lost, and the next `/StartSession` has nothing in its "Previous Session" section. This happened in `claude-training` on 2026-11-09, when a morning session was never closed.

**What to do:** make `/EndSession` a habit. If people keep forgetting, a Claude Code hook can remind them or do it automatically.

### 4. It is only as useful as the tracker

Without a task tracker connected, the "Active Issues" table and the "Recommended First Task" are always empty, and half of the session summary has no value. The workflow pays off when the backlog is kept up to date.

### 5. The team now maintains it

The README says the receiving team is "fully responsible for all maintenance". Local changes to commands, such as the `architecture` focus added to `claude-training`'s copy of `StartSession.md`, have to be merged by hand whenever the upstream workflow changes. `/StartSession` checks the version and reports that an update exists, but it doesn't merge anything.

### 6. Part of the framework still assumes Linear

`claude-training` tracks work in a `docs/` Markdown tracker that syncs to GitHub, but several commands were written for Linear and Coda and haven't been migrated. These are `/SyncLinear`, the five cycle commands, `/PRDIntake`, Linear issue creation in `/Breakdown`, and the Linear update in step 2 of `/EndSession`. On a project without Linear, they only partly work.

**What to do:** in `/EndSession`, pass `skipSync` to skip the Linear step. Migrate the other commands to the Markdown tracker before relying on them. [framework-workflows.md](framework-workflows.md#which-workflows-still-assume-linear) lists the dependency for each workflow.

## Recommendation

Treat the commands as a good default process that the team is allowed to change:

1. Learn them as they are by running a full `/StartSession` → work → `/EndSession` → `/StartSession` cycle and checking how `session-state.json` changes.
2. Connect a task tracker, using `/SetupProjectMeta`.
3. Then adapt what doesn't fit, starting with whether session files belong in git.
