# Installation

Use the installer to choose which agent and project should receive the bootstrap layer of the toolkit:

```bash
./install.sh
```

## Supported targets

- **Pi**
  - global install for all projects
  - project-local bootstrap install for a specific project
- **Claude Code**
  - keeps using `.claude-plugin/plugin.json` and existing MCP setup
  - exposes only `/re:new_repo` and `/re:existing_repo` from the main plugin
- **OpenCode**
  - copies only bootstrap commands from `.opencode/`

After bootstrap installation, run `/re:new_repo` or `/re:existing_repo` to install project-specific prompts and skills from `references/project-resources/` into the target repository.

## Pi-specific additions

This repository is also a valid Pi package via `package.json`:

```bash
pi install /path/to/rafayels-engineering
pi install -l /path/to/rafayels-engineering
```

Pi-native extensions added in `extensions/` remain available, but the main package no longer activates the full prompt/skill library. `package.json` declares no active Pi skills and only the two bootstrap prompts under `prompts/re/`.

## Memory setup

After `/re:new_repo` or `/re:existing_repo` installs the optional memory skill into a project, initialize memory once from the project-local copy:

```bash
# Claude/Pi project-local skill install
python3 .claude/skills/memory/scripts/memory.py init

# OpenCode project-local skill install
python3 .opencode/skills/memory/scripts/memory.py init
```

If your environment needs a specific Python, set:

```bash
export PYTHON_FOR_RAFAYELS_ENGINEERING=/opt/homebrew/bin/python3.12
```
