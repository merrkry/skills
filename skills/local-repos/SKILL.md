---
name: local-repos
description: Git layout and permissions. Use when locating, cloning or forking repositories, configuring remotes, pushing branches, or creating T3 projects.
---

# Local Git Repositories

Clone `<owner>/<repo>` into `~/Projects/<owner>/<repo>` with that repository as `origin`, even for forks. Name other remotes after their owners.

Prefer HTTPS. For large repositories like `NixOS/nixpkgs`, use `--filter=blob:none` and set `remote.<name>.promisor=true` and `remote.<name>.partialclonefilter=blob:none` on every remote.

When reading code as reference, remember that local branches can lag their remotes and forks can lag upstream. You may fetch remotes first.

You may create GitHub forks under `merrkry` and push to branches you create for the task in any `merrkry` repository without asking.

When the user asks for a T3 project to modify or contribute to someone else's GitHub repository, create or reuse a fork under `merrkry`, clone it into `~/Projects/merrkry/<repo>`, and create the T3 project from that checkout.
