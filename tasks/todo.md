# Project Brain V1 tasks

Source: [`SPEC.md`](../SPEC.md) · Plan: [`plan.md`](plan.md)

Before implementation: obtain plan approval and explicit authorization for the Git baseline. Each task is one focused commit after its checks pass. No build command exists for this Markdown-only product.

## Phase 1 — Usable first run

- [x] **Task 1: Initialize a fresh Brain through Pi**
  - **Dependencies:** None.
  - **Acceptance:** Install the local package and discover `/skill:project-brain`; from a fresh Git fixture's subdirectory, preview the exact full layout and root `AGENTS.md` reference without writing, then create only approved files on confirmation. Initial indexes and log link correctly; no project facts or ADR are invented. README explains installation, invocation, and scope.
  - **Verification:** RED: in a scratch Pi profile attempt local package discovery before the skill exists and observe that it is unavailable. GREEN: install the local package; run the fresh-fixture scenario from `SPEC.md`, checking Git status and file contents before and after approval. Also decline a preview and verify no writes. Re-run all scenarios implemented so far. Build: none; verify Pi discovery instead.
  - **Observed verification:** RED: in a disposable home and Pi profile, install an archive of the pre-skill commit; Pi RPC `get_commands` returned no `skill:project-brain` command with normal skill discovery enabled. GREEN: an isolated Pi profile using OpenAI Codex discovered the local skill. In a disposable Git fixture, invoked from `project/sub`, the preview returned an empty `git status --porcelain`; after approval, expected and actual untracked paths were `AGENTS.md`, `brain/index.md`, `brain/log.md`, `brain/conventions.md`, `brain/decisions/index.md`, `brain/raw/index.md`, and `brain/wiki/index.md`. Relative links resolved, and no ADR was created. A subsequent fresh-fixture run recorded an empty pre-approval filesystem snapshot, the exact seven-file post-approval snapshot, an empty tracked Git diff, and byte-for-byte matches (including final newlines) between every preview block and resulting file. In a separate fresh fixture, filesystem snapshots before and after declining were identical, and Git diff and status were empty. No build step exists.
  - **Likely files:** `skills/project-brain/SKILL.md`, `skills/project-brain/references/templates.md`, `README.md`, `tasks/todo.md`. Scope: medium.

### Checkpoint 1

- [ ] Fresh setup and declined setup meet their acceptance checks; skill is discoverable in a real Pi session. Review results before Task 2.

## Phase 2 — Safe reuse

- [ ] **Task 2: Preserve existing projects on setup and rerun**
  - **Dependencies:** Task 1.
  - **Acceptance:** Existing root instructions and unrelated changes are preserved; alternative instruction files are reported but untouched. Complete setups are no-ops; compatible partial layouts receive only approved missing files. Conflicting or unsafe paths, ignored targets, ambiguous references, unclosed fences, and stale previews stop without setup writes; failures during application are reported accurately.
  - **Verification:** RED: run a focused conflict or rerun scenario the Task 1 skill does not yet satisfy and capture the outcome. GREEN: exercise existing instructions (including missing final newline), repeat setup after custom knowledge, a compatible partial layout, symlink, ignored path, ambiguous reference, unclosed fence, and changed target between preview and approval; compare content snapshots and Git/untracked-file state. Re-run Task 1 scenarios. Build: none; verify Pi discovery remains functional.
  - **Likely files:** `skills/project-brain/SKILL.md`, `skills/project-brain/references/templates.md`, `README.md`, `tasks/todo.md`. Scope: medium.

### Checkpoint 2

- [ ] Preservation, conflict and rerun scenarios pass in real Pi sessions; review any inconsistent behavior before Task 3.

## Phase 3 — Confirmed knowledge

- [ ] **Task 3: Seed and recover a confirmed decision**
  - **Dependencies:** Tasks 1–2.
  - **Acceptance:** Setup optionally records at most one separately confirmed real decision with all required ADR fields, links from the decision index and initialization log, and unchanged accepted record on rerun. Document manual supersession without changing accepted ADRs. A fresh Pi session finds and cites a confirmed convention or decision using the Brain reference.
  - **Verification:** RED: run the optional decision scenario before its workflow exists and record the missing behavior. GREEN: use a fixture decision explicitly confirmed by its test operator; inspect the preview, ADR, index and log, rerun setup, and compare the ADR byte-for-byte. In a separate fresh session, request the fact and verify the cited file. Re-run Tasks 1–2 scenarios and the spec's full acceptance table. Build: none; verify Pi discovery remains functional.
  - **Likely files:** `skills/project-brain/SKILL.md`, `skills/project-brain/references/templates.md`, `README.md`, `tasks/todo.md`. Scope: medium.

### Checkpoint 3

- [ ] All spec acceptance scenarios pass; report actual results, limitations, and commits for review. Do not push.
