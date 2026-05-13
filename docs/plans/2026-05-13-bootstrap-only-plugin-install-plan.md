---
date: 2026-05-13
type: feat
topic: bootstrap-only-plugin-install
status: draft
brainstorm: docs/brainstorms/2026-05-13-bootstrap-only-plugin-install-brainstorm.md
---

# feat: Bootstrap-only main plugin installation

## Goal

Make the main/global installation of `rafayels-engineering` expose only the setup entry points `/re:new_repo` and `/re:existing_repo`. Full workflow prompts and skills remain in source control as project-install resources/templates and should be made available only after a repository is configured.

## Context

- Pi package docs confirm `package.json.pi` can explicitly filter package resources with path/glob arrays. The current manifest loads all `skills` and all `commands`.
- Current repo layout exposes many prompts under `commands/` and many skills under `skills/`.
- OpenCode currently mirrors the broad command/skill set under `.opencode/`, and `install.sh` copies that whole tree into target projects.
- Existing bootstrap prompts (`commands/re/new_repo.md`, `commands/re/existing_repo.md`) already describe collecting repo metadata and installing project-local skills, but they need stronger instructions to copy/customize from template resources rather than assuming everything is globally active.
- Main has uncommitted work in `extensions/re-feature/*`; this implementation must not depend on or overwrite those changes.

## Proposed Implementation

### 1. Add an explicit bootstrap prompt directory for Pi

Create `prompts/re/new_repo.md` and `prompts/re/existing_repo.md` as bootstrap prompt files. They can be copied from the existing `commands/re/*` bootstrap prompts.

Update `package.json`:

- Keep Pi extensions as-is.
- Replace `pi.skills: ["skills"]` with `pi.skills: []` so the main package installs no active skills.
- Replace `pi.prompts: ["commands"]` with explicit bootstrap prompts only, e.g. `pi.prompts: ["prompts/re/new_repo.md", "prompts/re/existing_repo.md"]`.

Rationale: Pi package filtering is manifest-supported and prevents root `commands/`/`skills/` from being active in the main installation while leaving them available as files in the package.

### 2. Treat existing prompt/skill directories as project resources/templates

Keep `commands/` and `skills/` in the repository as template/source material. Add documentation that they are not loaded by main Pi install; they are copied or customized into target repos by bootstrap flows.

Optional code/documentation helpers:

- Add `references/project-resources/README.md` describing source directories:
  - `commands/` = full workflow prompt source templates
  - `skills/` = skill source templates
  - `.opencode/` = OpenCode project-local resource template
- Update bootstrap command text to use those source directories when creating `.claude/skills`, `.claude/commands`, `.opencode/skills`, `.opencode/commands`, or Pi project-local config.

### 3. Update bootstrap commands

Update both `commands/re/new_repo.md` and `commands/re/existing_repo.md` (and copied `prompts/re/*`) to explicitly say:

- Main plugin install is bootstrap-only.
- During setup, inspect project needs and install only relevant project-local skills/prompts.
- Customize copied skill prompts with repo-specific paths, commands, ADR backend, dev-log location, and language/framework.
- Do not assume all skills should be copied; default minimal core should include check/test/fix/dev-log/using-adr-plugin/getting-started plus workflow commands only if the user wants the full feature lifecycle.

### 4. Update OpenCode installer behavior

Change `install_opencode` in `install.sh` so it installs only bootstrap commands for OpenCode by default, instead of copying the entire `.opencode/` tree.

Suggested behavior:

- Create `.opencode/commands` in the target project.
- Copy only `.opencode/commands/new_repo.md` and `.opencode/commands/existing_repo.md` for main/bootstrap installation.
- Keep `.opencode/opencode.json` and plugins only if needed for bootstrap.
- Document that `/re:existing_repo` can install full project-local OpenCode resources later.

### 5. Update README and INSTALL docs

Clarify:

- Main/global install = bootstrap layer only.
- `/re:new_repo` and `/re:existing_repo` are the only prompts intentionally exposed at first.
- Project-local setup retrieves/customizes the prompts and skills a repo needs.
- Full workflow commands (`/re:feature`, `/workflows:*`) become available only after repository setup.

### 6. Verification

Run:

- `node -e 'JSON.parse(require("fs").readFileSync("package.json", "utf8")); console.log("package ok")'`
- `git status --short`
- Inspect `package.json.pi` to confirm only bootstrap prompts and zero skills are declared.
- Inspect `prompts/re/*` to confirm the bootstrap prompt files exist.

If TypeScript or package tests are available, run the existing test/build command found in package scripts. If no scripts are present, document that no package test script exists.

## Acceptance Criteria

- Main Pi package no longer declares all `skills` or all `commands` as active resources.
- Main Pi package declares only `/re:new_repo` and `/re:existing_repo` prompt templates.
- Bootstrap commands clearly explain that full skills/prompts are installed project-locally after repo setup.
- OpenCode install path no longer blindly copies all commands/skills as the bootstrap install.
- README/INSTALL describe the two-layer model: bootstrap install first, project-local customized install second.
- No changes are made to the uncommitted `extensions/re-feature/*` work from the main checkout.
