# Project Resource Templates

The main/global rafayels-engineering plugin installation is intentionally bootstrap-only. It should expose only:

- `/re:new_repo`
- `/re:existing_repo`

Everything in this directory is template/source material for those bootstrap commands to copy and customize into a target repository.

## Layout

- `commands/` — Claude/Pi prompt templates for full workflows and auxiliary commands.
- `skills/` — Claude/Pi skill templates.
- `opencode/commands/` — OpenCode prompt templates.
- `opencode/skills/` — OpenCode skill templates.

## Usage

Bootstrap commands should:

1. Gather project details one at a time.
2. Select only the prompts and skills the repository needs.
3. Copy selected templates into project-local agent directories such as `.claude/`, `.opencode/`, or project-local Pi resource folders.
4. Customize copied files with repo-specific paths, commands, ADR backend, dev-log location, language/framework, and project tracker.
5. Leave the global plugin install small and project-neutral.

Do not add this directory to `package.json.pi.skills` or `package.json.pi.prompts`; doing so would make the templates active in the main install again.
