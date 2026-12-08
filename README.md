# Mandarino — ChatGPT workspace

This repository is a focused workspace for documenting and planning the Mandarino AI project.

It is not a substitute for the canonical source-code repository.

## Project documents

- [Architecture](docs/ARCHITECTURE.md) — agreed system direction and open design questions.
- [Development roadmap](docs/ROADMAP.md) — staged implementation plan and exit criteria.
- [Workspace status](docs/STATUS.md) — what has actually been inspected and verified.

## Important distinction

The documents describe intended design unless a section explicitly says otherwise. Implementation status must be verified against the canonical source repository, code, and tests.

## Safety and change policy

- Do not publish secrets, private datasets, credentials, or personal information.
- Do not overwrite source files, datasets, or checkpoints without explicit approval.
- Prefer small, reviewable changes and reproducible tests.
- Do not run long or high-load training jobs without an approved execution plan.
