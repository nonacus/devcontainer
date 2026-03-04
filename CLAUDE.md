# CLAUDE.md

## Project overview

This repo defines the base devcontainer configuration used across Nonacus projects. It is included in other repositories as a git submodule at the `.devcontainer/` path.

## Repository structure

- `README.md` - Developer-facing usage instructions (adding submodule, cloning, updating, contributing)
- `CLAUDE.md` - This file; project context for Claude Code

## Key conventions

- The default branch is `main`
- This repo is consumed as a submodule — changes here propagate to all projects that pull the latest
- Devcontainer config files follow the [Dev Containers specification](https://containers.dev/)
- Keep the README.md up to date as features are added

## Maintenance notes

- When adding new devcontainer features or configuration, update README.md to document them
- When adding new files, update the "Repository structure" section in this file
