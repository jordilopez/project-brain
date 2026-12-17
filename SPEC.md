# Project Brain — V1 specification

## Objective

Give software teams a small, Git-versioned place for durable project knowledge. A maintainer can install a Pi skill globally, initialize a Brain in a project after reviewing the proposed changes, and use a later session to find conventions, decisions, and sources without relying on chat history. Only the installer requires Pi; the resulting Brain is ordinary Markdown.

## Deliverable

Ship one Markdown-only Agent Skill named `project-brain`, distributed as a Pi package from this repository. No installer script, CLI, Pi extension, or runtime dependencies beyond Pi and Git for setup. The product repository will contain:

```text
README.md                      # Installation, usage, and support limits
SPEC.md                        # This contract
skills/project-brain/
  SKILL.md                     # Review-first setup workflow
  references/                  # Brain templates and ADR format
```

Once the Git source is published, the documented user flow is:

```sh
pi install git:github.com/jordilopez/project-brain
cd /path/to/target-project
pi
```

In Pi, invoke `/skill:project-brain`. For local verification, use a scratch Pi profile (with test authentication configured) and a disposable target repository:

```sh
pi --agent-dir /absolute/path/to/qa-profile install /absolute/path/to/project-brain
cd /path/to/fixture-project
pi --agent-dir /absolute/path/to/qa-profile
```

There is no build step. GitHub publication and global installation are explicit user actions, not side effects of Brain setup.

## Target layout

```text
AGENTS.md                         # Only the Brain reference is added
brain/
  index.md                        # Entry point and catalog
  log.md                          # Chronological record of Brain changes
  conventions.md                  # Durable, confirmed project conventions
  decisions/
    index.md                      # ADR catalog and current/superseded pointers
    0001-<decision-slug>.md        # Optional; only for a confirmed decision
  raw/
    index.md                      # Guide to immutable source material
  wiki/
    index.md                      # Guide to evolving, source-linked summaries
```

The three subdirectory indexes keep otherwise-empty directories in Git. The root index links to the log, conventions, and all three subdirectory indexes. Conventions start with a short explanation and no project claims unless the user confirms the specific facts to seed. A newly created log gets one dated initialization entry; if an ADR is seeded, the entry links to it. Setup preserves an existing log without adding a repair entry. Do not copy raw documents, create wiki summaries, or store conversations, task state, secrets, or transient operations data during setup. Index and wiki pages can evolve; raw sources and accepted ADRs are not rewritten. Append to the log rather than revising history.

## Setup contract

1. **Inspect without writing.** Resolve the root of the current Git worktree, including when invoked from a subdirectory. Stop if there is no Git worktree; the user can initialize Git separately before setup. Inspect the root `AGENTS.md`, other existing agent instruction files, and relevant `brain/` paths. Never follow a symlink to write through a target or target parent, and never write outside the worktree. Report write targets excluded by Git ignore rules rather than forcing them into Git.
2. **Preview an exact plan.** Show the target root, paths to create or preserve, the exact `AGENTS.md` addition, and the proposed contents of new files and any approved seed material. Flag conflicts and explain what is out of scope. If alternative agent instructions exist, surface them without editing them; if `AGENTS.md` is absent, show its proposed creation explicitly. Wait for explicit approval of the preview. Declining or receiving no approval makes no changes. If a reviewed target changes before writing, stop and present a fresh preview for approval.
3. **Apply only reviewed changes.** Create missing files. Append a single short reference to `AGENTS.md` without changing its existing bytes, or create it if absent. Include any leading newlines needed to separate the new block in the preview; if an unclosed code fence would swallow the block, stop for review. The reference links to `brain/index.md` and says when to consult it. For example:

   ```markdown
   ## Project Brain

   Consult the [Brain index](brain/index.md) when you need project conventions,
   architecture decisions, or sources. Follow repository instructions for how to work.
   ```

4. **Preserve existing work.** An existing reference that clearly links to `brain/index.md` and directs agents to consult it is already wired; do not normalize or duplicate it. Treat an unclear reference as a conflict. Preserve all existing Brain files, including customized indexes and logs. A compatible partial layout has no conflicting paths or references and may receive missing files only if this does not require updating or duplicating existing content. For example, restore a missing `wiki/index.md` if the existing root index already links to it; do not silently rewrite an existing root index that has no such link. If an existing layout or reference is ambiguous, a path has the wrong type or is a symlink, a target is ignored, or a proposed repair would require changing existing Brain content, report the specific conflict and stop before writing anything. An unchanged, complete setup is a no-op, not another log entry or an offer to seed an ADR.
5. **Verify and report.** Check actual changed paths and confirm they match the approved plan. Report created files, the instruction change, and anything intentionally preserved. Never stage, commit, push, initialize Git, or edit Git configuration. If a write fails after approval, report exactly what changed; do not silently overwrite files to roll back.

## ADR format and lifecycle

Initial setup may create at most one ADR, and only if the user separately confirms the actual decision, decision-maker, and date. Show the complete record in the plan. A generic example, a guess from code, or approval of setup alone is not consent to record a decision. A seeded ADR must be discoverable from `brain/decisions/index.md` and the initialization log. There is no separate ADR-authoring workflow in the V1 skill.

Each record has a stable numeric ID starting at `0001` and padded to at least four digits, matching the filename prefix, a title, an ISO date (`YYYY-MM-DD`), a named decision-maker (person or team), and `status: accepted`. The body requires **Context**, **Decision**, and **Consequences**, with links to evidence when available. Use a short kebab-case slug; do not rename a record, recycle its ID, or edit an accepted record. Drafts are not Brain records in V1.

Template (placeholders, not seed data):

```markdown
---
type: Architecture Decision Record
id: "0001"
title: "<decision title>"
status: accepted
date: "<YYYY-MM-DD>"
decision_maker: "<person or team>"
---

# <decision title>

## Context

<Why a decision was needed, with links to sources if available.>

## Decision

<What the decision-maker approved.>

## Consequences

<Benefits, costs, and trade-offs.>
```

For subsequent manual maintenance, a replacement gets a new ID and a `supersedes` field with a path relative to the replacement ADR, for example `supersedes: ./0001-example.md`. Update `decisions/index.md` to point from the old record to the replacement, and append a log entry. The old file and its recorded `accepted` status stay unchanged; whether it is still current is determined by the replacement link. If there are competing replacements, call out the conflict rather than picking one by date.

## Acceptance checks

Use disposable Git worktrees and a real Pi session, with local package installation. Record expected vs. actual paths and use Git diffs plus a snapshot of untracked files for the no-write checks. There is no automated validator or coverage requirement for this Markdown-only milestone.

| Scenario | Expected result |
| --- | --- |
| Install and initialize a fresh repository | The skill is discoverable. From a subdirectory it previews changes at the Git root; after approval, only the listed files are created. No ADR or project claims are invented. The full layout can be tracked by Git. |
| Existing instructions | With a custom `AGENTS.md`, every original byte is preserved and one working Brain link is appended. Other instruction files and unrelated dirty changes remain untouched. With only alternative instructions, the preview calls them out and approval creates only the root `AGENTS.md`, not edits to those alternatives. |
| Decline or change a target after preview | Declining leaves the worktree unchanged. A change to a reviewed target invalidates the plan; setup adds nothing until a refreshed plan is approved. |
| Run setup twice | The second run leaves identical file contents and paths, with no duplicate instruction block or log entry. Repeat after adding custom knowledge through normal maintenance. |
| Partial or conflicting layout | A compatible partial setup receives only approved missing files. An ambiguous reference, incompatible path, symlink, or ignored target is reported without setup writes. |
| Confirm one real decision | The plan shows the complete record. After approval, the ADR has the required fields and resolves from the decisions index and log. Re-running leaves the record unchanged. |
| Recover context in a new session | In a fresh Pi session without the original chat, ask for a confirmed convention or decision from the fixture and verify that the agent finds and cites the relevant Brain file via the root reference. |

## Boundaries

- **Always:** Keep output portable, preview all changes, preserve user content, and keep project knowledge separate from agent instructions and session state.
- **Ask first:** Applying any setup plan; seeding any specific project fact or decision; resolving any conflict that requires changing existing content.
- **Never in V1:** Edit accepted ADRs or raw originals, update other agents' context files, or add session hooks or project-wide wiring beyond the root `AGENTS.md` reference.
- **Deferred:** Standalone CLI, executable installer, validation/linting, additional agent adapters, dedicated ADR authoring, ingestion and synthesis automation, and session or multi-agent synchronization. Hosted storage and vector search are outside V1.

## Prior art

- [Karpathy — LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f): separate immutable sources, evolving synthesis, instructions, and navigation; no automatic ingestion in V1.
- [Open Knowledge Format v0.3](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md): use Markdown, YAML frontmatter, and source links. Project Brain does not claim OKF conformance: its ADR status and replacement direction differ from OKF's `deprecated`/`superseded_by` approach, which edits the old concept.
- [rsc-harness](https://github.com/ericrisco/rsc-harness): borrow the inspectable plan and explicit approval, not the broader harness.
