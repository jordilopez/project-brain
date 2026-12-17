# Implementation plan: Project Brain V1

Source: [`SPEC.md`](../SPEC.md) · Task status: [`tasks/todo.md`](todo.md)

## Goal and constraints

Deliver a globally installable, Markdown-only Pi skill that initializes a portable Brain after review. Work in small, usable slices; no CLI, installer script, extension, automatic ingestion, or agent-specific wiring beyond root `AGENTS.md`.

The repository currently contains only `SPEC.md`, has no Git metadata, and has no test or build commands. Before the build workflow can make its requested per-task commits, the owner must explicitly authorize Git initialization and decide the baseline for the spec and planning files. Planning does not initialize Git or commit anything.

## Dependency graph

```text
Task 1: installable skill + fresh-project setup
    └── Task 2: safe repeat/partial/conflict handling
            └── Task 3: optional confirmed ADR + recovery of context
```

Each task updates the skill and its supporting guidance as necessary and verifies a real user flow. They share the same skill files and therefore run sequentially.

## Approach to verification

The product is instructions, not executable installer logic. Use the spec's real-Pi acceptance scenarios in disposable Git repositories, recording the prompt, approval, actual diff and outcome. For each new behavior, run the focused scenario against the previous skill version first (RED), then run it after the change (GREEN); a failed or unsupported precondition is not a meaningful RED. Retest prior scenarios after each slice. Agent outcomes are nondeterministic: one successful run is evidence, not proof of deterministic behavior; report inconsistent results and stop if acceptance is not met. Do not invent a CLI or a test framework to simulate the skill.

Use a scratch `pi --agent-dir` with separately configured test authentication, install the local package, and use disposable fixtures. Record verification evidence in the task or completion report, without committing credentials or session transcripts containing sensitive data. The spec defines no build step; validate skill discovery via Pi rather than claiming compilation. Run any repository checks introduced later as well.

**Prerequisite:** review and approve this plan. Separately authorize the Git baseline before attempting the requested commits. Resolve test authentication before real-Pi verification; do not mark a task complete if runtime verification cannot run. The previously discussed idea of maintenance reminders in project instructions is not in the current spec; it is not included in this plan unless the spec is changed.

## Phases and checkpoints

1. **Usable first run — Task 1.** Review the fresh-repository flow and Pi package discovery before proceeding.
2. **Safe reuse — Task 2.** Verify preservation, no-op reruns, conflicts, and approved partial repair; review results before expanding.
3. **Confirmed knowledge — Task 3.** Verify optional ADR seeding and cross-session retrieval; review the complete spec acceptance table.

Detailed acceptance, verification, dependencies, and expected files are in [`todo.md`](todo.md). After each task, follow the requested RED → GREEN → regression → applicable build check → focused commit sequence; default build mode stops after one task. Do not commit unrelated files or push.

## Risks

- **Agent compliance:** Markdown guidance is probabilistic. Exercise actual Pi sessions, including refusal and conflicting inputs; do not substitute string checks for behavioral verification.
- **Preservation:** Existing files, symlinks, ignored targets, and stale previews can lead to unwanted changes. Test in disposable fixtures and stop on ambiguity.
- **Test environment:** Isolated Pi authentication or provider access may be unavailable. Report the blocker instead of claiming acceptance.
- **Scope:** Pi integration for automatic maintenance reminders was discussed but not approved as a spec change. Keep it separate from this plan.
