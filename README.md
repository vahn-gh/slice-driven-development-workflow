# Slice-Driven Development Workflow

**Simple, readable code by an agent matters more than a complete plan.**

When working with agents, you can spend most of your time planning, going in the wrong direction, and trying to explain to the agent what you want, when you should be spending it on building the feature. This workflow helps you commit more code while keeping it reviewed, tested, and readable.

You can follow the manual setup below or [use the optional skill](#optional-use-the-skill).

## Layout to copy into a project

```
AGENTS.md                    # Codex entry point (copy from templates/AGENTS.md)
CLAUDE.md                    # Claude Code entry point (copy from templates/CLAUDE.md)
docs/
  AGENTS.md                  # shared workflow rules (copy this repo's root AGENTS.md)
  templates/
    spec.md                  # feature spec template (copy from this repo)
    slice.md                 # slice template (copy from this repo)
  features/
    <feature-name>/
      spec.md                # what the feature does and why
      slices/
        README.md            # project conventions
        01-<name>.md         # write before starting implementation
        02-<name>.md         # write after slice 01 is implemented
```

## Agent setup

Copy the entry point for each agent you use. Both entry points use the shared rules in `docs/AGENTS.md`.

- **Codex** loads the root `AGENTS.md` automatically. Copy [`templates/AGENTS.md`](templates/AGENTS.md) to the project root or append its guidance to your existing `AGENTS.md`. It tells Codex to read the shared files before working on specs or slices. [Codex instruction discovery](https://learn.chatgpt.com/docs/agent-configuration/agents-md#how-codex-discovers-guidance)
- **Claude Code** loads the shared files through `@` imports. Copy [`templates/CLAUDE.md`](templates/CLAUDE.md) to the project root or add its imports to your existing `CLAUDE.md`.

If you keep `docs/` local, put the Claude Code imports in `CLAUDE.local.md` and add that file to `.gitignore`. You can still commit the Codex entry point, which tells Codex to read the shared files when `docs/` is present.

## Set up SDD for a feature

1. Ask the agent to draft the feature's `spec.md` using [`templates/spec.md`](templates/spec.md).
2. The agent asks you to review the spec before writing the first slice. Getting the context right comes first: check the goal, scope, and assumptions against what you want and how the code works today. Edit the spec, fill in every section, and list the units of work in order under **Slices**.
3. Write and link only the first slice using `templates/slice.md`, yourself or with the agent. Keep later slices as plain numbered items in the spec.
4. When you revisit the slice sections, use slice 02 from the previous feature as a reference. Keep only what you and the agent need to understand the code changes. Don't repeat context the code already provides.

## Implement each slice

1. Review the current slice before any code changes. If the agent drafted it, it'll ask you to confirm that the scope and assumptions fit the current code, unless you've explicitly asked to skip review. Answer any open questions, then have the agent implement the slice and set `status: in-review`.
2. Review the code. Fix or rewrite what's wrong, or send fixes back through the same slice. Mark it `implemented` when the review is done.
3. Use the code from the completed slice to write and link the next slice. Repeat until all slices are implemented and the feature is done.

## Files

- `AGENTS.md`: shared rules for writing specs, reviewing drafts, and implementing slices.
- `CLAUDE.md`: loads this repository's rules in Claude Code.
- `templates/spec.md`: the feature spec template.
- `templates/slice.md`: the slice template.
- `templates/AGENTS.md`: points Codex to the shared rules in projects that adopt the workflow.
- `templates/CLAUDE.md`: imports the shared rules into Claude Code.

## Optional: use the skill

Copy [`skills/slice-driven-development/`](skills/slice-driven-development/) into your agent's skills directory. The folder follows the [Agent Skills standard](https://agentskills.io/specification) and includes both templates. No package manager or project configuration is required.

For example, Codex uses `.agents/skills/` and Claude Code uses `.claude/skills/` in the project root.

Keep the folder intact, including `SKILL.md` and `assets/`. For tools that accept a ZIP, build one from this repository's root:

```sh
mkdir -p .tmp
(cd skills && zip -X ../.tmp/slice-driven-development.zip slice-driven-development/SKILL.md slice-driven-development/assets/*.md)
```

### Start a feature

Start the skill without a feature and the agent asks what you want to work on. You can also tell it directly:

- “Use slice-driven development to add saved searches.”
- “Start slice-driven development with the existing spec in `proposals/saved-searches.md`.”

Once the feature is clear, the agent creates `docs/features/saved-searches/` and drafts `spec.md` there. If you supply a spec file, the agent moves it there as `spec.md` instead. It saves pasted specs in the same place. If a different spec already exists, it asks before replacing anything. The agent asks you to review the spec before creating the first slice.
