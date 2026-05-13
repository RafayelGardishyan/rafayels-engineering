---
date: 2026-05-13
topic: bootstrap-only-plugin-install
plan: docs/plans/2026-05-13-bootstrap-only-plugin-install-plan.md
---

# Bootstrap-Only Plugin Installation

## Problem

The main rafayels-engineering installation exposed the full prompt and skill library globally. The desired model is a small bootstrap plugin that only exposes repository setup commands, then installs and customizes the prompts and skills each repository actually needs.

## Solution

The repository now separates active bootstrap resources from project resource templates:

- Active root commands: `commands/re/new_repo.md`, `commands/re/existing_repo.md`
- Active Pi prompts: `prompts/re/new_repo.md`, `prompts/re/existing_repo.md`
- Active OpenCode commands: `.opencode/commands/new_repo.md`, `.opencode/commands/existing_repo.md`
- Project templates: `references/project-resources/commands/`, `references/project-resources/skills/`, and OpenCode equivalents under `references/project-resources/opencode/`

`package.json` now declares no active Pi skills and only the two bootstrap prompt files. It also excludes non-bootstrap/test workflow command extensions from the main Pi package resource set.

The bootstrap commands document the new flow: resolve the rafayels-engineering package/check-out root, copy only selected template resources into the target repository, and customize those copied resources with project-specific paths and commands.

## Important Fixes During Review

- Updated runtime script paths for memory and project-config extensions after moving `skills/` under `references/project-resources/`.
- Updated the project-config MCP server and `bin/doctor` to resolve project-config scripts from the new template location.
- Made OpenCode installation copy only the two bootstrap command files instead of rsyncing all `.opencode/` resources.
- Fixed copy examples to avoid nested directories by removing destinations before `cp -R`.
- Added separate memory initialization paths for Claude/Pi and OpenCode project-local skill installs.

## Verification

- `node -e 'JSON.parse(...)'` for `package.json` and `.claude-plugin/plugin.json`
- `python3 -m py_compile` for project-config MCP/resolver scripts
- `bash -n install.sh bin/doctor`
- `npm pack --dry-run --json` confirmed packaged active resources include no root `skills/` and only bootstrap root commands/OpenCode commands
- Subagent final blocker review found no P1/P2 issues

## Follow-Up Notes

- Full workflow prompts and specialty skills remain available as templates, not active main-install resources.
- If future extensions register user-facing commands, they should be explicitly included/excluded in `package.json.pi.extensions` to preserve the bootstrap-only contract.
