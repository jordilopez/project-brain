---
name: project-brain
description: Initialize a portable project Brain in a Git worktree. Use when asked to set up or initialize project knowledge and conventions.
---

# Initialize Project Brain

Read `references/templates.md` relative to this skill before starting. This skill initializes a Brain; it does not install a runtime or automatically maintain knowledge.

1. Find the current Git worktree root with `git rev-parse --show-toplevel`. Stop if there is none. Inspect root `AGENTS.md`, other existing agent instruction files, and `brain/`. Never write outside the worktree or through a symlink. Check whether each proposed target is ignored by Git.
2. For this initial setup, if `brain/` already exists, or the instructions already contain a Brain reference, stop and ask for review instead of changing anything. Stop also on ignored paths, symlinks, conflicting path types, or an unclosed code fence in `AGENTS.md`. Do not modify alternative instruction files.
3. Prepare the full contents of each new file from the templates. Use today's date for the log. Do not invent project facts or decisions. Show the root, all paths and contents, the exact text to append to `AGENTS.md` (including any leading newlines needed), existing files to preserve, and other instruction files found. Explicitly say what is out of scope. Ask for approval and stop without writing until the user expressly approves this exact plan.
4. Before writing, recheck all reviewed paths and their contents, including whether targets remain absent, safe and unignored. If anything changed, stop and present a fresh plan for approval. Create only the approved files and append the approved instruction text without modifying existing bytes. Do not stage, commit, push, initialize Git, or edit Git configuration.
5. Verify the actual changed paths and contents against the approved plan. Report created and preserved files. If a write fails, report exactly what changed; do not silently overwrite files to roll back.
