---
name: local-repos
description: How local Git repositories are organized, cloned, and connected to their remotes. Use when cloning or forking a repository, locating a local checkout, or configuring Git remotes.
---

# Local Git Repositories

Local repositories live at `~/Projects/<owner>/<repo>`, e.g. `~/Projects/NixOS/nixpkgs`, and the user's own repositories are under `merrkry`. Clone new repositories into the same layout.

A local checkout may be stale: its branches can lag their remotes, and a fork can lag upstream.

Use HTTPS remote URLs by default, not SSH.

Clone a huge codebase with `--filter=blob:none`, and set `remote.<name>.promisor=true` and `remote.<name>.partialclonefilter=blob:none` on every remote of that clone.

For forks:

- Put the fork under the upstream owner, e.g. `~/Projects/NixOS/nixpkgs`.
- Put a hard fork or a renamed repository under `merrkry` instead.
- Name the fork's remote `origin` and the upstream remote `upstream`.
