# Project Brain

Project Brain is a Markdown-only Pi skill for initializing portable, Git-versioned project knowledge. Consult [SPEC.md](SPEC.md) for the V1 contract and [tasks/todo.md](tasks/todo.md) for current implementation status.

## Working on this repository

- Keep the skill's output independent of Pi; avoid adding a runtime or automated maintenance outside the spec.
- Preserve existing project content and require an explicit plan and approval before setup writes.
- Treat accepted ADRs and original raw sources as immutable; do not invent project facts.
- Verify skill changes in disposable Git repositories with a real Pi session, including the relevant acceptance scenarios in `SPEC.md`. Record results and limitations in the task list.
- There is currently no build step or configured automated test or lint suite. Do not claim checks passed when they were not run.
