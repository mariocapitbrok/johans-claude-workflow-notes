# How to install the framework in a project

This guide installs the Claude Workflow framework (workflow v2.4.0) in a new or existing project, configures it and checks that it works. It takes about 15 minutes.

For how the plugin and workflow repos relate, see [overview.md](overview.md). For what the framework gives you once installed, see [framework-workflows.md](framework-workflows.md).

## How installation works

You don't copy files by hand. A Claude Code **plugin** acts as the installer:

1. You add the plugin's **marketplace** once per machine, then install the plugin.
2. In each project, you run the plugin's `/claude-workflow:setup` command.
3. Setup clones `github.com/mariocapitbrok/johans-claude-workflow` from `main` into a temporary folder. It then copies the base layer and the variant you choose into the project's `.claude/` and `.github/workflows/`.

The plugin itself is never copied into the project. The project gets a snapshot of the workflow, and later changes only arrive when you run `/claude-workflow:update`.

## Before you start

| You need | Check with |
| --- | --- |
| Claude Code CLI or the VS Code extension | `claude --version` |
| Git | `git --version` |
| GitHub CLI, signed in. Needed for the tracker sync and if the repos are private | `gh auth status` |
| The project as a git repo, ideally with a GitHub remote | `git remote -v` |

Optional:
- **Linear and Coda MCP servers**, if the team uses them. The PRD and cycle workflows assume Linear.
- **An Anthropic API key**, for the CI review workflows.

Start on a clean working tree in a new branch. Setup adds many files, and a branch makes them easy to review or throw away:

```bash
cd /path/to/your/project
git status            # should be clean
git switch -c chore/install-claude-workflow
```

## Step 1: Install the plugin (once per machine)

Skip this step if the plugin is already installed. You can check by running `/plugin` and looking for `claude-workflow@johans-claude-training-workflows`.

In Claude Code, add the marketplace:

```
/plugin marketplace add https://github.com/mariocapitbrok/johans-claude-workflow-plugin.git
```

Then install the plugin:

```
/plugin install claude-workflow@johans-claude-training-workflows
```

The marketplace is shared by every project on the machine, so each new project only needs Step 2 onwards.

## Step 2: Run setup in the project

Open Claude Code in the project's root folder and run:

```
/claude-workflow:setup
```

Setup asks you several questions:

| Question | What to choose |
| --- | --- |
| **Update, Replace or Cancel**. Only asked if the project already has a `.claude/` folder | **Update** keeps your customizations. **Replace** backs up the folder and installs fresh |
| **Variant** | The one that matches the project (see the table below), or **base** if none fits |
| **Project name** | Defaults to the folder name |
| **Project description** | One sentence. It goes into `CLAUDE.md` |
| **Linear and Coda** | Connect them if the team uses them. Otherwise skip, and run `/SetupProjectMeta` later |

Available variants:

| Variant | For |
| --- | --- |
| `base` | Any project. Core workflow only, no specialist agents |
| `nextjs-development` | Full-stack Next.js with React and TypeScript. Used by `claude-training` |
| `electron-desktop` | Electron desktop apps with a React renderer and electron-builder |
| `agentuity-development` | Agentuity platform with AI agents, Hono API routes and a React SPA |
| `ml-distillation` | ML research: model distillation, evaluation and benchmarking |
| Create New Variant | A custom variant, written straight into the project's `.claude/` folders |

When setup finishes, it reports the files it created, the variant installed and which integrations are configured.

## Step 3: Check what was installed

```bash
ls .claude/commands | wc -l        # 29 with base, 31 with nextjs-development
cat .claude/VERSION                # 2.4.0
cat .claude/workflow-manifest.json | head -20
ls .github/workflows/              # code-review.yml, security-review.yml
git status                         # review everything setup added
```

Main files added:

| Path | What it is |
| --- | --- |
| `.claude/commands/`, `agents/`, `tasks/` | The framework's commands, agents and task definitions |
| `.claude/settings.json` | Project settings and integration metadata |
| `.claude/workflow-manifest.json` | Records which layer each file came from (`base`, `variant` or `local`) |
| `.claude/VERSION` | Installed workflow version, which `/StartSession` uses to check for updates |
| `CLAUDE.md` | Project instructions for Claude, generated from a template |
| `.github/workflows/` | The CI code review and security review |

## Step 4: Configure the project

1. **Review `CLAUDE.md`.** Fill in or correct the project overview, architecture, commands and conventions. Claude reads this file at the start of every conversation, so the more accurate it is, the better the results.
2. **Set up the task tracker** by running:
   ```
   /SetupProjectMeta
   ```
   This configures the GitHub repo and GitHub Project, plus the `docs/` Markdown tracker (`tasks.md`, `delivery.md`, `follow-ups.md`). Syncing to a GitHub Project needs the `project` scope: `gh auth refresh -s project`.
3. **Check MCP connections**, if you connected Linear or Coda:
   ```
   /CheckMCPStatus
   ```
4. **Add the CI secret.** In the GitHub repo, go to Settings → Secrets and variables → Actions and add `ANTHROPIC_API_KEY`. Without it, the review workflows fail on every pull request.
5. **Decide what to do with the session files.** By default, `docs/planning/session-state.json` and the daily `session-plan-*.md` files are committed. If several people work on the same branches, consider adding them to `.gitignore`:
   ```gitignore
   docs/planning/session-plan-*.md
   docs/planning/session-state.json   # only if you don't want to share the handoff
   ```
   [claude-workflow-objectives-and-limits.md](claude-workflow-objectives-and-limits.md#1-session-files-are-committed-to-git) explains the trade-off.

## Step 5: Run a first session

Start a new Claude Code conversation so the new `CLAUDE.md` and commands are loaded, then run:

```
/StartSession
```

You should see a "Session Started" summary showing the branch, the active issues (or "Task management: offline") and a recommended first task. The command also creates `docs/planning/session-state.json` and `docs/planning/session-plan-YYYY-MM-DD-HHMM.md`.

Close the session to complete the cycle:

```
/EndSession
```

If the project doesn't use Linear, pass `skipSync`: `/EndSession skipSync=true`. This skips the Linear update in step 2.

## Step 6: Commit the installation

```bash
git add .claude .github CLAUDE.md docs
git commit -m "chore: install Claude Workflow v2.4.0"
git push -u origin chore/install-claude-workflow
```

Then open a pull request. Its first run also tests the CI review workflows.

## Keeping it up to date

| To | Run |
| --- | --- |
| Check whether a new workflow version exists | `/claude-workflow:status`. `/StartSession` also shows a notice when one is available |
| Update the project to the latest workflow | `/claude-workflow:update` |
| See the available variants | `/claude-workflow:variants` |

The update keeps `CLAUDE.md`, the `projectMetadata` in `.claude/settings.json`, and any files the manifest marks as `variant` or `local`. **It overwrites base files**, so if you changed a base command (for example `StartSession.md`), review the diff after updating and restore your change. Update on a branch.

## Alternative: install without Claude Code

For scripted or CI installs, use the Python scripts in the workflow repo (Python 3.8 or later):

```bash
git clone https://github.com/mariocapitbrok/johans-claude-workflow.git
python claude-workflow/scripts/init-project.py /path/to/your/project \
  --variant nextjs-development \
  --name "My Project" \
  --description "Project description"
```

Use `--list-variants` to see the variants, and `scripts/sync-workflow.py` (with `--dry-run` to preview) to update later. Then continue from [Step 3](#step-3-check-what-was-installed).

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `/claude-workflow:setup` isn't recognized | The plugin isn't installed or enabled. Repeat Step 1 and restart Claude Code |
| Setup can't clone the workflow repo | Check the network and `gh auth status`. The repos may be private |
| The new commands don't show up | Start a new Claude Code conversation in the project root |
| `/StartSession` says "Task management: offline" | The `gh issue list` query failed: `gh` not signed in, no network, or no repo configured. Check `gh auth status`; `/SetupProjectMeta` fixes only the last |
| The GitHub Project sync fails | Run `gh auth refresh -s project` |
| The CI reviews fail on pull requests | Add the `ANTHROPIC_API_KEY` repo secret |
| A plugin ID mentions `ai-builder-org` | It's the old plugin. See [switch-to-johans-claude-training.md](switch-to-johans-claude-training.md) |
