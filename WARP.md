# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Repository status

- As of this WARP.md creation, the repository contains only `.gitignore` and no source code, configuration files, or documentation such as `README.md`.
- There are currently **no defined build, lint, or test commands**, and no framework/tooling has been selected yet (no `package.json`, `.csproj`, `pyproject.toml`, etc.).

Future agents should **re-scan the repository structure** (e.g., using `Get-ChildItem -Recurse` on PowerShell or the `file_glob` tool) before assuming any of the observations below still hold.

## Commands

Because there is no tooling or configuration yet, there are **no canonical commands** to build, lint, or test this project.

When tooling is added, future agents should:

1. **Discover project tooling and commands**
   - Look for configuration files such as:
     - JavaScript/TypeScript: `package.json`, `pnpm-lock.yaml`, `yarn.lock`, `tsconfig.json`
     - Python: `pyproject.toml`, `requirements.txt`, `Pipfile`
     - .NET: `*.sln`, `*.csproj`, `*.fsproj`
     - Rust: `Cargo.toml`
     - Other languages: language-specific build files (`Makefile`, `CMakeLists.txt`, etc.).
   - Inspect any newly added `README.md` or `docs/` content for project-specific dev commands.

2. **Record standard dev commands here** once they exist
   - Add subsections like:
     - `### Build`
     - `### Run`
     - `### Lint`
     - `### Test` (including how to run a **single test** using the project’s chosen test framework).
   - Prefer the project’s documented commands over inventing new ones. If multiple toolchains appear, document the one that is actually referenced in README/docs or CI configuration.

## Architecture and structure

Currently there is **no application code** in the repository, so there is no architecture to describe yet.

When source code is added, future agents should:

- Identify the **primary entrypoints**:
  - For applications: look for `Program.cs`, `Main` methods, `index.tsx`, `app.py`, or framework-specific startup files.
  - For libraries: identify main exported modules (e.g., `src/index.ts`, `src/__init__.py`).
- Map the **high-level module layout**, not every file:
  - Group code into major concerns like API layer, domain/business logic, data access, UI components, etc.
  - Note any cross-cutting infrastructure (e.g., dependency injection setup, configuration loading, background workers).
- Cross-check with tests (e.g., `tests/`, `src/**/__tests__`, `*.Specs.cs`) to understand how the system is intended to be used.

Summarize this in a small number of subsections (for example, `"Application entrypoints"`, `"Domain and services"`, `"Persistence"`, `"UI"`), focusing on concepts that require reading multiple files.

## Rules and auxiliary instruction files

- There is currently **no** `WARP.md` (prior to this file), `README.md`, `CLAUDE.md`, `.cursor/rules/`, `.cursorrules`, or `.github/copilot-instructions.md` in the repository.
- If any of these files are added later, future agents should:
  - Read them in full.
  - Reflect any **project-specific rules or constraints** here in WARP.md (especially anything that materially affects how code should be structured or how tools should be used).

## Guidance for future updates

- Re-run a repository scan and refresh this WARP.md once:
  - A language/toolchain is chosen and config files appear.
  - A `README.md` or project documentation is added.
  - Significant architecture (multiple modules, services, or entrypoints) has been introduced.
- Keep this file **concise and non-redundant**: focus on project-specific commands, architecture, and rules that are not obvious from a quick directory listing.