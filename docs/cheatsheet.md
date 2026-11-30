# Claude Workflow cheat sheet

Workflow v2.4.0 · `nextjs-development` variant · Details: [framework-workflows.md](framework-workflows.md)

## Daily loop

```
/StartSession [focus=...] [time=...]   →   work   →   /EndSession skipSync=true [message="..."]
```

Example: `/StartSession focus="prd-review" time="1h"`

1. **Start:** `/StartSession`. Read the summary and take the recommended first task.
2. **Work:** use the coding commands. Tell Claude about decisions and blockers so they're recorded.
3. **Check:** `/SessionStatus` at any time. It changes nothing.
4. **End:** `/EndSession`. **Always run it.** Without it, the next session starts with nothing carried over.

## Session commands

| Command | Arguments |
| --- | --- |
| `/StartSession` | `focus=` `feature` · `bug` · `refactor` · `maintenance` · `architecture` · `prd-review` · `hotfix` · `time=` budget: `1h`, `90m`, `half-day` |
| `/SessionStatus` | `verbose=true` for more detail (default false) |
| `/EndSession` | `message="..."` summary · `skipSync=true` skips Linear (always pass it here) · `codeReview=true` / `securityReview=true` trigger the CI reviews\* · `cycleUpdate` adds a cycle update (default on in an active cycle) |

\* The CI review trigger sits inside the Linear step, so with `skipSync=true` it may be skipped too. Check that the run started.

## All commands by workflow

| Workflow | Command | Use it to |
| --- | --- | --- |
| **Coding** | `/ImplementFeature` | Build a feature end to end |
| | `/FixBug` | Diagnose and fix a bug |
| | `/RefactorCode` | Plan and do a refactor |
| | `/CreateComponent` | Make a React component with tests |
| | `/CreateAPIRoute` | Make a Next.js API route with tests |
| **Quality** | `/ReviewCode` | Review code: architecture, security, PRD fit |
| | `/RunSecurityAudit` (`createIssues=true` ⚠) | Audit vulnerabilities, dependencies and configuration |
| | `/GenerateTests` | Write a test plan |
| **Backlog and docs** | `/LogNewFeature` | Log to the tracker: `type=feature\|bug\|task` `kind=task\|follow-up` `delivery=D2` `priority=high` |
| | `/LookupFeature` | Search the tracker |
| | `/UpdateDocs` (`action=sync` ⚠) | Audit and update docs |
| | `/SyncLinear` ⚠ | Sync with Linear |
| **PRD flow**, in order | `/PRDIntake` ⚠ → `/PRDValidate` → `/PRDEnrich` → `/PRDFeasibility` → `/PRDSequence` → `/Breakdown` ⚠ | Turn a PRD into sized work items. Later steps take `prd=<slug>` of a PRD in `docs/planning/prds/` |
| **Cycles** ⚠ | `/CyclePlan` · `/CycleCommit` · `/CycleStatus` · `/CycleRetro` · `/CycleSummary` | Plan, track and close a sprint |
| **Setup** | `/SetupProjectMeta` | Configure the GitHub repo, the GitHub Project and the tracker (once per project) |
| | `/CheckMCPStatus` | Check that the MCP servers are connected |
| | `/SetupWorkflow` ⚠ | Install or update the workflow. Asks for a Linear team and a Coda doc |
| | `/CreateVariant` · `/SubmitVariant` | Create a variant, or send one upstream |

⚠ = needs Linear or Coda. Here claude.ai connectors are off (`ENABLE_CLAUDEAI_MCP_SERVERS=false`), the tracker and docs are repo Markdown, and no Linear or Coda MCP is available, so these flows don't work. `/PRDIntake` needs Coda and Linear. The `linearIssue=` arg on `/ImplementFeature`, `/FixBug` and `/RefactorCode` is ⚠ too.

## Plugin commands (installing and updating)

| Command | Use it to |
| --- | --- |
| `/claude-workflow:setup` | Install the framework in the current project |
| `/claude-workflow:update` | Update to the latest workflow. Do it on a branch, because it overwrites base files |
| `/claude-workflow:status` | Show the installed version and whether an update exists |
| `/claude-workflow:check-update` | Check for a newer version of the plugin itself |
| `/claude-workflow:variants` | List the variants |

## Key files

| File | What it is | Written by |
| --- | --- | --- |
| `docs/planning/session-state.json` | Handoff: tasks, blockers, decisions, notes | Start and End |
| `docs/planning/CURRENT-STATE.md` | Project status for people to read | `/EndSession` |
| `docs/planning/session-plan-YYYY-MM-DD-HHMM.md` | Today's plan. Temporary | `/StartSession`. `/EndSession` deletes it |
| `docs/planning/session-summary-YYYY-MM-DD-HHMM.md` | What the session did | `/EndSession` |
| `docs/tasks.md` · `delivery.md` · `follow-ups.md` · `follow-ups-closed.md` | Markdown tracker. Edit these, not GitHub | `/LogNewFeature`, by hand |
| `docs/reviews/prd-{slug}-YYYY-MM-DD.md` | PRD review findings | `/StartSession focus="prd-review"` |
| `CLAUDE.md` | Project instructions Claude always reads | You |
| `.claude/settings.json` | Project settings and integrations | Setup, `/SetupProjectMeta` |
| `.claude/workflow-manifest.json` | Which layer each file comes from | Setup, update |

Don't edit the session files by hand. Let the commands do it. Before resuming, ask Claude to run the `review-session-handoff` skill: it checks the handoff files against git and reports stale or wrong claims. It's read-only.

## Claude Code keys

| Key | Does |
| --- | --- |
| `/` | Start a slash command. Type to filter the list |
| `Tab` or `→` | Accept the grey suggested prompt |
| `Shift+Tab` | Switch permission mode: default · accept edits · plan · auto |
| `Esc` | Interrupt Claude |
| `Esc` `Esc` | Go back to an earlier message |

## Remember

- **Always run `/EndSession`.** It's the only step that saves the memory.
- **"Task management: offline"** means the `gh issue list` query failed: `gh` not signed in, no network, or no repo configured. Check `gh auth status`; `/SetupProjectMeta` fixes only the last.
- **There's no Linear here.** Always use `/EndSession skipSync=true` and avoid the ⚠ commands and args.
- **New commands not showing up?** Start a new conversation in the project root.
- **A workflow update notice** appears at the top of `/StartSession`. Run `/claude-workflow:update` on a branch, then review the diff.
- **Record decisions with their reasons.** That's what stops later sessions from reopening them.
