# Contributing to AI Digital Self System

Read the [overview](README.md), [privacy boundary](00_System_Overview/Privacy_Boundary.md) and [contribution guide](CONTRIBUTING.md) before editing.

- Keep the framework usable from a fresh local copy. Use relative links and explain where a reader should store their own material privately.
- Use fictional data for new examples. Leave the author's published examples intact unless the task specifically covers them. Never import private journals, identity records, evidence indexes or credentials.
- Keep English and Chinese guides aligned when changing setup steps, directory names or privacy guidance. Preserve the distinctions between templates, prompts and examples.
- Follow the changed instructions with a fictional example. Check links, filenames and the staged diff for sensitive material. Report what was tested and any gaps.

## Session handoff

Codex and WorkBuddy share [LOG.md](LOG.md). Check the remote, active branch and working tree first. With a clean checkout, run `git fetch origin && git merge --ff-only --no-overwrite-ignore '@{u}'` and read the latest entry. Preserve local changes and diverging commits.

For every change, append a `## timestamp with zone | agent | topic` entry covering files, rationale, checks, open items and next action. This repository is public. Omit machine identifiers, private context and credentials. Review the staged diff, commit the log with the change, push the current branch and verify its remote SHA. Report any sync failure.
