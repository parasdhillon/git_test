# CLAUDE.md

Guidance for AI assistants (Claude Code and others) working in this repository.

## Repository status

**This repository is currently a near-empty scaffold.** As of the latest state it contains only:

- `README.md` — a single-line title (`# git_test`)
- `CLAUDE.md` — this file

There is no source code, build system, dependency manifest, test suite, CI configuration, or documentation beyond the above. Git history consists of a single `Initial commit`. The default branch is `main`.

Do not assume the presence of any language runtime, framework, or tooling. There are no established conventions to follow yet because no code has been written.

## What this means for you

Because the codebase is empty, most of what would normally live in this file (architecture, module layout, coding conventions, common commands) does not exist yet. When you add the first real code:

1. Establish the project type and toolchain deliberately (language, package manager, build/test commands), and record those decisions here.
2. Update this file in the same change so it never drifts from reality.
3. Prefer the smallest reasonable setup; avoid scaffolding tools or dependencies the task does not require.

Keep this file honest. If a section below still says "not yet established," that is accurate until you make it otherwise — do not describe structure that isn't in the repo.

## Structure

```
.
├── README.md
└── CLAUDE.md
```

No subdirectories or source folders exist yet.

## Build, test, and run

Not yet established. There is no build tooling, test framework, or entry point. Once added, document the exact commands here (e.g. install, build, test, lint, run).

## Conventions

Not yet established. Set these when the first code lands and record them here.

## Development workflow

- **Branching:** Development happens on feature branches; `main` is the default branch. Do not commit directly to `main` unless explicitly instructed.
- **Commits:** Write clear, descriptive commit messages.
- **Push:** Push feature branches with `git push -u origin <branch-name>`.
- **Pull requests:** Only open a PR when the user explicitly asks for one.

## Notes

- Remote: `parasdhillon/git_test` on GitHub.
- When the repository grows, expand this file to cover architecture, key modules, data flow, and any non-obvious conventions an AI assistant would need to work effectively.
