# Switching the Claude Workflow repos to Johans Claude Training

On 2026-11-03 we moved the Claude Workflow plugin, its marketplace and the workflow repo off `ai-builder-org`, and moved `claude-training` onto them. `ai-builder-org` is a separate organization's repo. Our copies are now self-contained, and the owner is Johans Claude Training (j.beukes@svitla.com).

This note covers what changed, why, and what any other project using the plugin has to do.

For what each repo is and how they depend on each other, see [overview.md](overview.md).

## Why the URLs and the name mattered

The plugin's commands fetch from GitHub at run time, and the marketplace is shared by every project on a machine. Two things follow from this:

- **GitHub URLs decide where every project's files come from.** The plugin's commands don't use local clones. They `git clone` and `gh api` the GitHub URLs written inside the plugin. While those URLs said `ai-builder-org`, every project installed and updated from the other organization's repos, not ours.
- **The marketplace name is part of the plugin ID.** The plugin is installed as `claude-workflow@<marketplace name>`. Renaming the marketplace changes the ID that every project enables, so each project has to reinstall.

## What changed

Every `ai-builder-org` reference was replaced. Only URLs and names changed, not logic.

| Before | After |
| --- | --- |
| `github.com/ai-builder-org/claude-workflow-plugin` | `github.com/mariocapitbrok/johans-claude-workflow-plugin` |
| `github.com/ai-builder-org/claude-workflow` | `github.com/mariocapitbrok/johans-claude-workflow` |
| Marketplace `ai-builder-org-workflows` | `johans-claude-training-workflows` |
| Plugin ID `claude-workflow@ai-builder-org-workflows` | `claude-workflow@johans-claude-training-workflows` |
| Owner `AI Builder`, `rob.joseph@eventbuilder.com` | `Johans Claude Training`, `j.beukes@svitla.com` |
| README support contact Rob Joseph | Johann Beukes (j.beukes@svitla.com) |
| Example Hugging Face org `ai-builder-org/...` | `johans-claude-training/...` |

The README's "Original Creator" credit, Johann Beukes (johann@red-blue.ai), is kept for attribution.

### `claude-workflow-plugin`, commit `d0a584c`

| File | Change |
| --- | --- |
| `.claude-plugin/marketplace.json` | Marketplace name; owner name, email and URL |
| `.claude-plugin/plugin.json` | `homepage`, `repository`, author name |
| `commands/setup.md`, `update.md`, `variants.md` | Plugin version lookup, `git clone` of the workflow repo, `/plugin update` hints |
| `commands/status.md`, `check-update.md` | Plugin and workflow version lookups, changelog lookup, `/plugin` hints |
| `README.md`, `CHANGELOG.md` | Owner, support contact, install commands, links |

### `claude-workflow`, commit `0504f4d`

| File | Change |
| --- | --- |
| `README.md`, `docs/getting-started.md` | Owner, support contact, install and clone commands, links |
| `base/commands/StartSession.md` | Remote version URL used to check for updates |
| `base/commands/SubmitVariant.md`, `base/tasks/variant-management.md` | Repo that variant pull requests go to |
| `base/schema/manifest.schema.json` | Schema `$id` |
| `variants/ml-distillation/*` | Example Hugging Face model names |

A `johans-claude-training` organization has to exist on Hugging Face before `/PublishModel` can publish to it.

## How we rolled it out

The order matters. The plugin copy that Claude Code had cached still pointed at `ai-builder-org`. Running an update from that copy would have pulled the other organization's files back in.

1. **Push both repos.** We committed and pushed `claude-workflow` and `claude-workflow-plugin` to `main`. Installs and updates read from GitHub `main`, so local edits do nothing until they are pushed.
2. **Reinstall the plugin.** We uninstalled the old plugin from `claude-training`, removed the `ai-builder-org-workflows` marketplace, added the fork again, which registers as `johans-claude-training-workflows`, and installed the plugin with the same scope as before (`local`).
3. **Update the project.** We ran `/claude-workflow:update` in `claude-training` with "All components", which copies the workflow files in fresh from `claude-workflow@0504f4d`.

We had edited three of `claude-training`'s installed files by hand beforehand. The update produced identical files, so for other projects, skip the hand edits and just do steps 2 and 3.

### Result in `claude-training`

- The manifest records `source: https://github.com/mariocapitbrok/johans-claude-workflow.git@0504f4d`.
- No `ai-builder-org`, AI Builder or eventbuilder references are left.
- Every file in `.claude/agents`, `.claude/commands` and `.claude/tasks` matches the fork's base or `nextjs-development` variant exactly.
- Uncommitted `CLAUDE.md` changes and project docs were kept.
- `.github/workflows/code-review.yml` and `security-review.yml` keep the project's own committed CI fixes. The update didn't modify them.

## Other projects that use the plugin

The marketplace is registered once per machine, in user settings. The plugin is installed and enabled per project, or per user. One project being fixed does not fix the others. Every project still enabling `claude-workflow@ai-builder-org-workflows` has to switch.

**1. In each project that uses the plugin, uninstall the old plugin.** Do this before removing the marketplace. Use the scope it was installed with (`local`, `project` or `user`). `claude plugin list` shows it.

```bash
cd <project>
claude plugin uninstall claude-workflow@ai-builder-org-workflows --scope <scope>
```

**2. Once per machine, swap the marketplace.**

```bash
claude plugin marketplace remove ai-builder-org-workflows
claude plugin marketplace add https://github.com/mariocapitbrok/johans-claude-workflow-plugin.git
```

**3. In each project, install the plugin and update.**

```bash
cd <project>
claude plugin install claude-workflow@johans-claude-training-workflows --scope <scope>
```

Then open Claude Code in the project and run `/claude-workflow:update`, choosing "All components".

**4. Check the project.**

```bash
grep -E '"source"' .claude/workflow-manifest.json      # should name mariocapitbrok/johans-claude-workflow
grep -rn "ai-builder-org" .claude .github CLAUDE.md     # should print nothing
```

If a project was installed with `project` scope, its committed `.claude/settings.json` names the plugin ID. After step 3 it should name only `claude-workflow@johans-claude-training-workflows`. Commit that change so teammates pick it up. Each teammate still needs step 2 on their own machine.
