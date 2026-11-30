---
name: lore-vcs
description: Mental model, common workflows, recovery guide, and trimmed help lookup for Epic Games' Lore version control system (`lore` CLI). Use when working in a Lore repository (`.lore/` present) or running `lore` commands.
---

# Lore VCS

## Mental model

Lore (`lore`) is a centralized VCS with offline local work. Each checkout is an **instance** (`.lore/`) holding a **synced revision** on a branch, whose **local branch tip** may differ from the server's **remote branch head** (the source of truth). Staging, committing, local branching, and diffing run offline; `lore push` publishes local commits, and `lore sync` moves the instance to a target revision.

Four states connect disk edits to published history:

1. **Working tree (ground truth for content)**: Lore has no content-copying index. Commit reads live bytes from disk, so editing a staged file commits the latest disk content, `lore diff` reads disk directly (even without dirty flags or after staging), and `lore stage move <from> <to>` records an already-moved file rather than moving it.
2. **Dirty flags (tracked change set)**: non-Lore file writes do not set dirty flags. `lore status` and directory `lore stage` do not scan disk by default; they read only persisted dirty flags and staged intent (unlike `lore diff` and `lore sync`, which check disk directly). Reconcile edits with `lore dirty <paths>`, explicit single-file `lore stage <file>` (always checks disk), or `--scan`.
3. **Staged intent**: records which paths belong in the next revision. `lore commit` combines that intent with current disk bytes into an immutable local **revision**.
4. **Remote branch head**: updated by `lore push`, and **published immediately** (outward-facing, without a separate `push`) by `lore revision restore` and `lore branch merge into`. If `lore push` fails because the remote moved ahead, run bare `lore sync` (starts a `branch merge`, exiting `0` on conflict without listing conflicted paths), check `lore status`, resolve conflicts and `lore commit`, then `lore push` again.

Other concepts:

- **Revisions and branches**: addressed by full hash, `[branch]@<number>`, `[branch]@LATEST`, or `<branch>@<hash>`, plus optional `~<count>` parent steps (`@` is optional on the current branch). Branches are archived rather than deleted.
- **Ignore vs view filters**: `.loreignore` (committed) and `.lore/ignore` (local) filter outbound staging; `.lore/view` filters inbound materialization and also silently skips excluded paths during `status` and `stage` (even explicit single-file `stage`, exiting `0` unless `--force`). Both use `.gitignore`-style exclusion rules (plain patterns exclude; `!` re-includes). You must not edit `.lore/view` directly; pass a filter file to `lore clone --view <file>` or `lore sync --view <file>`.
- **Specialized features**: `shared-store` / `repository instance` (worktree-like parallel checkouts), `lock` (file locking), `link` (committed sub-repo; parent `commit` and `push` include staged changes inside links), and `layer` (local-only overlay). Look up their flags with `-h` when needed.

## Common workflows

Always pass `-P` (`--no-pager`) and `--non-interactive` on every `lore` invocation (Lore starts a pager on PTYs even under `--non-interactive` or `PAGER=cat`); examples below omit them for brevity. Global flags (`--dry-run`, `--offline`, `--local`, `--remote`, `--identity`) work before or after the subcommand. Unlike `git -C`, `--repository <path>` does not `chdir`, so `cd` into the instance when passing relative file paths.

- **Inspect**:
  - `lore status --scan [paths]` (persists refreshed dirty flags; `On branch <name> revision <N>` is the synced revision, while `"in sync with remote"` compares local tip to remote head)
  - `lore diff [--source <src>] [--target <dst>] [paths]` (line diff; defaults to synced revision vs working tree)
  - `lore revision diff <src> [--target <dst>]` (changed paths only, renames as `V old -> new`; `--target` defaults to synced revision; use `N~1 --target N` or `lore revision info N --delta` to inspect revision `N`)
  - `lore history [length] [--branch <name>]` (starts from synced revision; positional count, not `-n`)
  - `lore file audit <path>` (prints line numbers and revision hashes; look up details with `lore revision info <hash>`)
- **Stage and commit**:
  - `lore stage [--scan] <paths>` (do not substitute `--force` for `--scan`: `--force` bypasses ignore/view filters and stages unchanged files)
  - `mv <from> <to> && lore stage move <from> <to>`
  - `lore commit "<message>"` (positional, not `-m`; metadata-only commits require `--force`)
  - `lore revision amend "<message>"` (edits only the latest commit's message, not its tree)
- **Sync and branch**:
  - `lore sync [revision]` (bare `sync` or `sync @LATEST` moves to the local branch tip when ahead of remote, or pulls remote latest when behind; switches branch if the target revision is on another branch)
  - `lore push [branch]` / `lore branch create <name>` (creates and switches immediately)
- **Merge, cherry-pick, revert**:
  - `lore branch merge <source>`, `lore revision cherry-pick <rev>`, `lore revision revert <rev>`: clean ops auto-commit (set message with `--message "<msg>"`; to inspect first, pass `--no-commit` on `branch merge start`, `revision cherry-pick`, or `revision revert`, as bare `branch merge` does not accept `--no-commit`).
  - Conflicts still exit `0` (and diverged `lore sync` omits conflicted paths from stdout): check `lore status` after every merge, diverged `sync`, cherry-pick, or revert.
  - Resolve with `<op> resolve <paths>` (after hand-editing) or `<op> resolve mine|theirs <paths>` (`<op>` is `branch merge`, `revision cherry-pick`, or `revision revert`), then `lore commit "<msg>"`. `theirs` selects the `Pending merge, incoming revision` in `lore status` (or `<rev>~1` on `revision revert <rev>`, applying the revert). On a diverged `lore sync`, Lore treats your **local** commit as incoming, so `resolve theirs` takes local and `resolve mine` takes remote, the opposite of the file's `ours`/`theirs` markers.

## Undo and recovery

| Intent | Command | Notes |
| --- | --- | --- |
| Drop staged intent | `lore unstage <paths>` | Keeps disk edits and dirty flags |
| Discard working edits | `lore reset <paths>` | Destructive (`<paths>` required); `--purge` also deletes untracked/ignored files |
| Restore paths from history | `lore reset --revision <rev> <paths>` | Does not set dirty flags; follow with `lore stage --scan <paths>` (or single-file `lore stage <file>`) |
| Move instance to a revision | `lore sync [rev]` | Refuses overlapping local edits; `--reset` discards **all** modified tracked files |
| Publish a rollback to synced rev | `lore revision restore [msg]` | **Outward-facing**: pushes immediately as latest rev (verify `On branch ... revision <N>` in `lore status` first) |
| Undo unpushed local commits | `lore branch reset <rev>` | Moves local tip and reverts changed revision files on disk (keeps unrelated dirty edits); destructive |
| Cancel merge / pick / revert | `<op> abort` | Backs out of the pending operation and clears its staged changes |

## Looking up more commands

Query unfamiliar commands directly with repeated global options stripped (global options start at `--repository`):

```bash
lore <cmd> -h | sed '/^      --repository /,$d'
```

Use `--help` for full descriptions, or filter `lore --markdown-help` when searching across the whole CLI. Run `lore -h` to see top-level commands and groups.

For the target `lore` version and maintenance scope of this skill, see [MAINTENANCE.md](MAINTENANCE.md).
