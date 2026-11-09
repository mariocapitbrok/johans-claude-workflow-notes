# Claude Workflow cheat sheet

Workflow v2.4.0 · `nextjs-development` variant · Details: [framework-workflows.md](framework-workflows.md)

## Daily loop

```
/StartSession [focus=...]   →   work   →   /EndSession [message="..."]
```

1. **Start:** `/StartSession`. Read the summary and take the recommended first task.
2. **Work:** use the coding commands. Tell Claude about decisions and blockers so they're recorded.
3. **Check:** `/SessionStatus` at any time. It changes nothing.
4. **End:** `/EndSession`. **Always run it.** Without it, the next session starts with nothing carried over.

## Session commands

| Command | Arguments |
| --- | --- |
| `/StartSession` | `focus=` `feature` · `bug` · `refactor` · `maintenance` · `architecture` |
| `/SessionStatus` | none |
| `/EndSession` | `message="..."` summary · `skipSync=true` skips Linear (use it when there's no Linear) · `codeReview=true` / `securityReview=true` trigger the CI reviews |

## All commands by workflow

| Workflow | Command | Use it to |
| --- | --- | --- |
| **Coding** | `/ImplementFeature` | Build a feature end to end |
| | `/FixBug` | Diagnose and fix a bug |
| | `/RefactorCode` | Plan and do a refactor |
| | `/CreateComponent` | Make a React component with tests |
| | `/CreateAPIRoute` | Make a Next.js API route with tests |
| **Quality** | `/ReviewCode` | Review code: architecture, security, PRD fit |
| | `/RunSecurityAudit` | Audit vulnerabilities, dependencies and configuration |
| | `/GenerateTests` | Write a test plan |
| **Backlog and docs** | `/LogNewFeature` | Log a feature, bug or task to the tracker |
| | `/LookupFeature` | Search the tracker |
| | `/UpdateDocs` | Audit and update docs |
| | `/SyncLinear` ⚠ | Sync with Linear |
| **PRD flow**, in order | `/PRDIntake` ⚠ → `/PRDValidate` → `/PRDEnrich` → `/PRDFeasibility` → `/PRDSequence` → `/Breakdown` ⚠ | Turn a PRD into sized work items |
| **Cycles** ⚠ | `/CyclePlan` · `/CycleCommit` · `/CycleStatus` · `/CycleRetro` · `/CycleSummary` | Plan, track and close a sprint |
| **Setup** | `/SetupProjectMeta` | Configure the GitHub repo, the GitHub Project and the tracker (once per project) |
| | `/CheckMCPStatus` | Check that the MCP servers are connected |
| | `/SetupWorkflow` | Install or update the workflow |
| | `/CreateVariant` · `/SubmitVariant` | Create a variant, or send one upstream |

⚠ = still assumes Linear. It doesn't fully work with the `docs/` Markdown tracker.

## Plugin commands (installing and updating)

| Command | Use it to |
| --- | --- |
| `/claude-workflow:setup` | Install the framework in the current project |
| `/claude-workflow:update` | Update to the latest workflow. Do it on a branch, because it overwrites base files |
| `/claude-workflow:status` | Show the installed version and whether an update exists |
| `/claude-workflow:variants` | List the variants |

## Key files

| File | What it is | Written by |
| --- | --- | --- |
| `docs/planning/session-state.json` | Handoff: tasks, blockers, decisions, notes | Start and End |
| `docs/planning/CURRENT-STATE.md` | Project status for people to read | `/EndSession` |
| `docs/planning/session-plan-YYYY-MM-DD.md` | Today's plan. Temporary | `/StartSession`. `/EndSession` deletes it |
| `docs/planning/session-summary-YYYY-MM-DD.md` | What the session did | `/EndSession` |
| `docs/tasks.md` · `delivery.md` · `follow-ups.md` | Markdown tracker. Edit these, not GitHub | `/LogNewFeature`, by hand |
| `CLAUDE.md` | Project instructions Claude always reads | You |
| `.claude/settings.json` | Project settings and integrations | Setup, `/SetupProjectMeta` |
| `.claude/workflow-manifest.json` | Which layer each file comes from | Setup, update |

Don't edit the session files by hand. Let the commands do it.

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
- **"Task management: offline"** means no tracker is set up. Run `/SetupProjectMeta`.
- **No Linear?** Use `/EndSession skipSync=true` and avoid the ⚠ commands.
- **New commands not showing up?** Start a new conversation in the project root.
- **A workflow update notice** appears at the top of `/StartSession`. Run `/claude-workflow:update` on a branch, then review the diff.
- **Record decisions with their reasons.** That's what stops later sessions from reopening them.
