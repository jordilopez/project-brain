# Project Brain

A small Pi skill for setting up portable, Git-versioned project knowledge in Markdown. The Brain stays in your project; it does not depend on Pi to be read.

## Install

Once this repository is published:

```sh
pi install git:github.com/jordilopez/project-brain
```

To try a local checkout, use `pi install /absolute/path/to/project-brain`. Review a skill before installing it.

## Use

In a project Git worktree, launch Pi and invoke `/skill:project-brain`. The skill inspects the project and presents a plan before writing. Review and approve it to create the Brain and a reference in the root `AGENTS.md`.

This initial slice supports fresh setup only. Existing Brain layouts are preserved and flagged for review. It does not create example decisions or automatically ingest or update knowledge.
