# 2026-11-09: HW #2 — Optimize MCP configuration (startup < 60 s)

Session 4 homework item 2: reduce `/StartSession` startup to under 60 seconds.

Repo: `claude-training`, branch `chore/session-4-homework` (not pushed).

## 1. Starting point

- **57 MCP connectors**, all from my claude.ai account: 14 connected, 43 needing authentication.
- `claude mcp list` (health check) took **13 s**.
- Most of them (PubMed, bioRxiv, ChEMBL, Clinical Trials, HubSpot, ZoomInfo…) have nothing to do with a Next.js field-service app.
- No project-level `.mcp.json` and no Coda or Linear server.

## 2. Which connectors to keep

| Decision | Connectors | Why |
| --- | --- | --- |
| Keep (if needed) | Slack | HW #5 team handoff notes; needs auth |
| Optional | Gmail, Calendar, Drive | Not used by the workflow |
| Drop | Google Docs/Sheets/Slides, Claude Docs | Docs are repo markdown now |
| Drop | claude.ai github | The workflow uses the `gh` CLI |
| Drop | Linear, Notion, Atlassian, Asana, Figma, Canva… | Tracker is GitHub, docs are markdown |
| Drop | All bio/pharma, sales and recruiting tools | Unrelated |

claude.ai connectors load in **every** project. Two levers:

- **Per project (used):** `ENABLE_CLAUDEAI_MCP_SERVERS=false` in the repo's `.claude/settings.json` `env`. The claude.ai web app and other projects keep their connectors.
- **Account-wide:** disconnect unused ones at claude.ai → Settings → Connectors.

Trade-off: the per-project switch also drops Slack. For HW #5 I can post the handoff with `gh` or paste it into Slack by hand.

## 3. Measurements

Cold start of the CLI, measured by Claude:

| | All connectors | Connectors off |
| --- | --- | --- |
| `claude -p` start | 2.7 s / 3.6 s | 2.6 s / 2.7 s |
| `claude mcp list` | 57 servers, 13 s | 0 servers |

The CLI starts fast either way, because connectors connect in the background. The real target is `/StartSession`, so I timed two runs with `focus="maintenance"`, ending the session and restarting `claude` between them:

| Run | Setup | `/StartSession` |
| --- | --- | --- |
| A | All 57 connectors | **20 s** |
| B | `ENABLE_CLAUDEAI_MCP_SERVERS=false` | **16 s** |

`/mcp` in run B: *"No MCP servers configured"* — so the setting is honored from `settings.json`, no shell alias needed.

## 4. Why the gain is only 4 seconds

The big win came earlier (see the HW #2.1 log): `/StartSession` stopped querying Linear and Coda and now reads `gh` plus local markdown. Turning the connectors off removed background noise and context clutter. What's left (~16 s) is the model reading files and writing the plan; no network call can stall it.

**Lesson:** speed comes from *where* context is loaded from, not from how many tools are installed. This matches the trainer's quiz ([13:45]): slow `/StartSession` = slow MCP servers.

## 5. Bug found: same-day summaries overwrote each other

`/EndSession` wrote `session-summary-YYYY-MM-DD.md` (date only), so run A's summary silently overwrote the morning session's. The task spec already said `-HHMM`; only the command was wrong.

- Fixed `EndSession.md` to write `session-summary-YYYY-MM-DD-HHMM.md`.
- Restored both from git: `-0932` (morning session) and `-1223` (run A).
- `StartSession` now also sets `mcpConnections.documentation = true` when the PRD index finds files.

## 6. Steps for repeating this

1. `/StartSession` → time it → `/EndSession skipSync message="..."`.
2. Exit `claude`. Settings are read only at startup.
3. Add the `env` block to `.claude/settings.json`.
4. Start `claude`, run `/mcp` to confirm.
5. `/StartSession` again with the same focus → time it.

## Commits

- `f0a981d fix(EndSession): timestamp session summaries so same-day sessions don't overwrite`
- `972d8fb perf(mcp): disable claude.ai connectors for this project`
- `fbae9e9 chore(session): restore overwritten 0932 summary, keep run A as 1223`
- `c4737ec chore(session): start session-2026-11-09-1232 (maintenance, HW2 run B)`

## Result

**Done.** `/StartSession` runs in 16 s (target < 60 s).
