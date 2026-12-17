# Fresh Brain templates

Use the following as new files only. Replace `<date>` with the current date; don't retain the placeholder. Paths in links are relative to the file containing them.

## `AGENTS.md` addition

```markdown
## Project Brain

Consult the [Brain index](brain/index.md) when you need project conventions, architecture decisions, or sources. Follow repository instructions for how to work.
```

## `brain/index.md`

```markdown
# Project Brain

- [Conventions](conventions.md) — confirmed project practices.
- [Decisions](decisions/index.md) — architecture decision records.
- [Raw sources](raw/index.md) — original source material.
- [Wiki](wiki/index.md) — linked project knowledge.
- [Log](log.md) — chronological Brain changes.
```

## `brain/log.md`

```markdown
# Brain log

## <date> — Initialize Brain

Created the initial Brain structure.
```

## `brain/conventions.md`

```markdown
# Project conventions

Record confirmed, durable project practices here. Do not treat guesses as facts.
```

## `brain/decisions/index.md`

```markdown
# Architecture decisions

Accepted decisions are recorded here. Preserve accepted records; a replacement gets a new record that links to the decision it supersedes.
```

## `brain/raw/index.md`

```markdown
# Raw sources

Keep original source material here unchanged; link to it from derived knowledge.
```

## `brain/wiki/index.md`

```markdown
# Project wiki

Keep evolving, linked project knowledge here; cite sources and note uncertainty or contradictions.
```
