# Issue tracker: Beads

Issues and PRDs for this repo live in Beads. Use the `bd` CLI for all issue-tracker operations.

## Conventions

- **Fresh clone setup**: `bd bootstrap --yes` if the repo has Beads metadata but the local database is not hydrated.
- **Find available work**: `bd ready`
- **Create an issue**: `bd create "..." -p <0-4> --description "..."`. Use `--body-file -` or `--stdin` for multi-line descriptions.
- **Read an issue**: `bd show <id>`; add `--json` when a machine-readable form is useful.
- **List or search issues**: `bd list` with filters such as `--status`, `--label`, `--priority`, and `--type`, or `bd search "..."` for text search.
- **Claim work**: `bd update <id> --claim`
- **Comment on an issue**: `bd comment <id> "..."`; use `--stdin` or `--file` for longer notes.
- **Apply or remove labels**: `bd update <id> --add-label "..."` / `--remove-label "..."`
- **Update state or fields**: `bd update <id> --status <status>` plus the relevant field flags, or `bd set-state` if the repo uses state dimensions.
- **Close**: `bd close <id> --reason "..."`
- **Sync issue data**: `bd dolt pull` before coordinating with remote work, and `bd dolt push` after issue changes when the repo workflow requires it.

Run `bd prime` for the repo-specific agent workflow when available.

## When a skill says "publish to the issue tracker"

Create a Beads issue with `bd create`. For PRDs, put the product requirements in the issue description or design fields and use the repo's normal issue type and priority conventions.

## When a skill says "fetch the relevant ticket"

Run `bd show <id>`. If the user only gives a title or partial text, use `bd search "..."` or `bd list` filters to find the matching Beads ID first.
