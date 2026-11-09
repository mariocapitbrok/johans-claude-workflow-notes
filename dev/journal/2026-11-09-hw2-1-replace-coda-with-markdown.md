# 2026-11-09: HW #2.1 — Replace Coda with repo markdown docs

Session 4 homework item 2.1 asks to change the Coda MCP configuration so it allows `[*]` instead of hard-coded page IDs. I don't use Coda, so I replaced it with repo markdown and applied the `[*]` idea as globs and wildcard permissions.

Repo: `claude-training`, branch `chore/session-4-homework` (not pushed).

## 1. What Coda does in the workflow

Coda is the **documentation provider**. The workflow touches it in two places:

| When | Operation | Purpose |
| --- | --- | --- |
| `/StartSession` | `mcp-sync.syncCoda.fetchPRD` | Load the PRD (product, stack, conventions, known issues) |
| `/EndSession` | `syncCoda.updatePage` / `appendToPage` | Write session results back for non-developers |

The "hard-coded page IDs" are the `{{DOC_ID}}` / `{{PARENT_PAGE_ID}}` values that `docs/session-5-coda-prep.md` asks you to copy into CLAUDE.md.

There was no Coda MCP server configured anywhere, and the project already had what Coda would hold: PRDs in `knowledge/prd/`, `documentation.provider: "markdown"` in settings, and task tracking already moved from Linear to GitHub.

## 2. Options considered

1. **Repo markdown (chosen).** No MCP server, docs versioned and reviewed with the code, readable on GitHub.
2. Google Docs (connector already connected). Only worth it if non-developers edit PRDs.
3. Claude Docs (connected). Same reasoning.

This matches the trainer's own rule in the Session 4 recording: *bring context local, don't hit MCP on every prompt* ([21:58]–[22:28]).

## 3. Changes

| File | Change |
| --- | --- |
| `.claude/tasks/mcp-sync.md` | `syncCoda` → **`syncDocs`**: takes globs from `workflow.documentation.sources` instead of `docId`/`pageId`. New PRDs are picked up automatically. |
| `.claude/commands/EndSession.md`, `.claude/tasks/session-management.md` | Call `syncDocs` instead of `syncCoda`; schema `integrations.coda` → `integrations.docs` |
| `.claude/settings.json` (edited by me) | `documentation.sources` globs, plus `permissions.allow`: `Read/Edit(knowledge/**)`, `Read/Edit(docs/**)` |
| `CLAUDE.md` | Records that docs are repo markdown, not Coda |
| `.claude/workflow-manifest.json` | `StartSession`, `EndSession`, `session-management` marked `local` so plugin updates don't overwrite them |

`**` = any file at any depth. For an MCP server you keep, the same idea is `mcp__<server>__*`.

## 4. Claude was blocked from editing `settings.json`

Auto mode's safety check denied the script that wrote `permissions` into `.claude/settings.json` (reason: self-modification — Claude granting itself permissions). Claude made the other edits with the Edit tool and gave me the JSON to paste. I added it and validated it:

```bash
python3 -m json.tool .claude/settings.json > /dev/null && echo OK
```

**Lesson:** permission changes are the human's job, by design.

## 5. Checking against the Session 4 transcript

Comparing with the recording found a real gap:

- **`/StartSession` was still on Linear and never loaded docs.** Its rules say "Do NOT invoke task definitions", so my `syncDocs` change never ran at session start. Step 1 now runs `gh issue list --assignee @me` for tasks and a **PRD title index** (`knowledge/prd/*.md`, titles only to keep tokens low).
- **"Tell it what NOT to do"** ([24:07]) and **"ask, don't guess"** ([45:04]) were missing. Added to both `StartSession` and `syncDocs`: no MCP for tasks/docs, no full PRD reads at start, never overwrite a PRD without showing the diff, skip templates, ask when ambiguous.

**Lesson:** edit the file that actually runs. The command (`StartSession.md`) is what executes; the task files are reference.

## 6. Deviations to tell the trainer

- No external docs tool. He asks for Confluence/Jira MCPs ([52:50]); I chose repo markdown on purpose.
- He says to copy commands rather than edit them ([52:34]). I edited in place and marked them `local` in the manifest, which protects them the same way.

## 7. Found along the way

- `knowledge/prd/field-service-dashboard.md` has the title "PRD: Real-Time Technician Tracking" — looks like a copy of the other PRD.
- `knowledge/prd/feature-prd.md` is an unfilled template.
- `/EndSession` Step 2 still calls Linear. Use `skipSync` until it's migrated.

## Commits

- `611e7dd chore(workflow): replace Coda with repo markdown docs`

## Next

- Fix or remove the duplicated PRD.
- Migrate `/EndSession` Step 2 from Linear to the GitHub tracker.
