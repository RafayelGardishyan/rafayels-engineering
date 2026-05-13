---
date: 2026-05-13
topic: bootstrap-only-plugin-install
---

# Bootstrap-Only Plugin Installation

## What We're Building

Prune the base/global plugin installation so it only exposes the repository bootstrap entry points: `/re:new_repo` and `/re:existing_repo`. All other prompts and skills should be installed only inside a target repository after one of those bootstrap commands runs and customizes the project-specific setup.

The repository should still keep the full workflow and skill source material as templates/resources, but those resources must not be advertised as active prompts/skills by the main plugin package.

## Why This Approach

The current package installs all root `commands/` prompts and all `skills/` for Pi, and the OpenCode resource directory mirrors the same broad command/skill set. This makes the main plugin too heavy and project-agnostic. A bootstrap-only main install gives users a small, intentional global surface area while preserving the richer workflow inside configured repositories.

Chosen approach: make the package and installer explicitly distinguish between **bootstrap resources** and **project templates**. The bootstrap install exposes only `new_repo` and `existing_repo`; target-repo setup can copy/customize templates into repo-local agent folders.

## Key Decisions

- Keep `/re:new_repo` and `/re:existing_repo` as the only main prompts.
- Keep full prompts/skills in source control as template material rather than active main-install resources.
- Update package/install documentation so global/main install is described as a bootstrap layer, not the full workflow layer.
- Avoid touching in-progress uncommitted `extensions/re-feature/*` work on main.

## Open Questions

- Whether Claude Code plugin loading can be constrained by manifest alone or requires relocating active command/skill directories. The implementation should prefer explicit bootstrap directories where supported and document remaining harness constraints.
- Whether OpenCode should preserve its current full mirror for project-local installations or also become bootstrap-only in this repository.

## Next Steps

→ Create an implementation plan covering packaging, installer behavior, bootstrap command updates, and verification.
