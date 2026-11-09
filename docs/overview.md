# Overview of the `training` folder

Start here. This page explains what's in the `training` folder, how the repos in it depend on each other, and where to make a given change.

`claude-workflow-notes` holds documentation that doesn't belong in any single repo: how the repos fit together, and records of changes that span more than one of them. Documentation about one repo stays in that repo's own README and `docs/`.

## The repos

All four repos are cloned side by side in one folder, and each one is its own GitHub repo under `mariocapitbrok`:

```
training/
├── claude-workflow-plugin/   github.com/mariocapitbrok/johans-claude-workflow-plugin
├── claude-workflow/          github.com/mariocapitbrok/johans-claude-workflow
├── claude-training/          github.com/mariocapitbrok/johans-claude-training
└── claude-workflow-notes/    github.com/mariocapitbrok/johans-claude-workflow-notes
```

To set up the same layout:

```bash
mkdir training && cd training
git clone https://github.com/mariocapitbrok/johans-claude-workflow-plugin.git claude-workflow-plugin
git clone https://github.com/mariocapitbrok/johans-claude-workflow.git claude-workflow
git clone https://github.com/mariocapitbrok/johans-claude-training.git claude-training
git clone https://github.com/mariocapitbrok/johans-claude-workflow-notes.git claude-workflow-notes
```

### `claude-workflow-plugin`

The Claude Code plugin and the marketplace that publishes it, both in one repo.

- `.claude-plugin/`: `plugin.json` (plugin metadata and version) and `marketplace.json` (marketplace name `johans-claude-training-workflows`, owner).
- `commands/`: the plugin's commands, `/setup`, `/update`, `/status`, `/variants` and `/check-update`.
- `agents/`: the `workflow-setup` agent.

The plugin doesn't contain the workflow itself. Its commands install it from `claude-workflow`.

### `claude-workflow`

The workflow content that the plugin copies into projects.

- `base/`: what every project gets, including agents, commands, tasks, GitHub Actions workflows (`github-workflows/`), templates, the manifest schema and `VERSION`.
- `variants/`: add-ons for a project type, each able to add to or replace base files. The variants are `nextjs-development`, `electron-desktop`, `agentuity-development` and `ml-distillation`.
- `scripts/`: Python maintenance scripts, for example variant validation and layer merging.
- `docs/`: guides, such as getting started.

### `claude-training`

The training project, and a project with the workflow installed.

- `src/`: a Next.js 14 app, the exercise hub.
- `exercises/`: the training sessions, `session-3` to `session-12`.
- `docs/` and `knowledge/`: planning docs, specs, PRDs, architecture and team notes.
- `.claude/` and `.github/workflows/`: the installed workflow, using the `nextjs-development` variant. `.claude/workflow-manifest.json` records the version and commit it was installed from.

### `claude-workflow-notes`

This repo. The documents live in `docs/`.

## How they depend on each other

```
claude-workflow-plugin   ← a marketplace and a plugin in one repo
        │                   (added once per machine, shared by every project on it)
        │  /setup, /update, /status ... fetch from GitHub at run time
        ▼
claude-workflow          ← the workflow content: base/ and variants/
        │
        │  copied into each project's .claude/ and .github/workflows/
        ▼
claude-training, and any other project that installs the plugin
```

- **The plugin and the workflow are shared.** One marketplace on a machine serves every project on it, and any number of projects can install the plugin. `claude-training` is just one of them.
- **Everything is fetched from GitHub `main`.** The plugin's commands clone and query the GitHub repos, not the local clones in this folder. A change to `claude-workflow-plugin` or `claude-workflow` reaches projects only after it's pushed.
- **Projects get copies.** A project's `.claude/` is a snapshot from the workflow version it last installed or updated. Changes in `claude-workflow` reach a project only when it runs `/claude-workflow:update`.

## Where a change belongs

| To change... | Edit | Then |
| --- | --- | --- |
| How installing, updating or status checks work | `claude-workflow-plugin` | Push. Projects get it when they update the plugin. |
| The agents, commands, tasks or variants that projects receive | `claude-workflow` | Push. Each project runs `/claude-workflow:update`. |
| One project only | That project's `.claude/` or `CLAUDE.md` | Commit in the project. The update keeps `CLAUDE.md`, but base files it manages are overwritten. |
| Anything spanning several repos, or about the folder as a whole | Write it up in `claude-workflow-notes/docs/` | |

## Documents in this repo

- [how-to-install.md](how-to-install.md): installing the framework in a new or existing project, configuring it and keeping it up to date.
- [cheatsheet.md](cheatsheet.md): a printable summary of the daily loop, all commands, key files and Claude Code keys.
- [framework-workflows.md](framework-workflows.md): the eight workflows, their commands, and the objectives each one serves.
- [claude-workflow-objectives-and-limits.md](claude-workflow-objectives-and-limits.md): what the framework is built to solve and where it falls short.
- [switch-to-johans-claude-training.md](switch-to-johans-claude-training.md): moving the plugin, marketplace and workflow off `ai-builder-org` onto the Johans Claude Training repos (2026-11-03), and what other projects need to do.
