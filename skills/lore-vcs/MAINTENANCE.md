# Maintaining `lore-vcs`

## Target Lore version

`SKILL.md` is written and verified against **`lore 0.14.0`**.

When updating `SKILL.md` for a newer `lore` release, verify every behavioral claim against that CLI version (especially dirty-tracking defaults, pager behavior, conflict exit codes and `mine`/`theirs` polarity on diverged `sync`, outward-facing commands that push immediately, and the global-options boundary used by the `-h | sed` snippet), then update the version recorded above.

## Scope and goal

`SKILL.md` is a **fast-start entry point and confusion shield**, not a full Lore reference.

- **Include**:
  - The mental model needed to reason about Lore state (working tree, dirty flags, staged intent, synced revision, local branch tip, remote branch head).
  - High-frequency daily commands and an undo/recovery map.
  - Non-obvious traps where Git intuition or silent CLI behavior causes hangs, wrong commands, or data loss (such as PTY paging, non-`chdir` `--repository`, silent `0` exits on conflict, reversed `mine`/`theirs` on diverged `sync`, view filters silently skipping `stage`, and commands that publish to the remote immediately).
  - A low-overhead lookup recipe so agents can inspect the installed `lore` CLI on demand.
- **Exclude**:
  - Exhaustive flag lists, human-facing formatting options, and self-evident subcommands discoverable via `lore -h`.
  - Configuration recipes and per-flag guides for specialized features (`shared-store`, `repository instance`, `lock`, `link`, `layer`, `file dependency`, `service`, `auth`). Mention only what the feature is and any cross-cutting footgun that affects normal workflows; leave usage details to on-demand `-h` / `--markdown-help` or upstream docs.

## Editing bar

Load `writing-agent-docs` before revising `SKILL.md`. Keep the document compact: before adding a new caveat, confirm it prevents a recurring or high-impact mistake rather than documenting an arbitrary unknown, and remove any note whose underlying CLI quirk is fixed in the target `lore` version.
