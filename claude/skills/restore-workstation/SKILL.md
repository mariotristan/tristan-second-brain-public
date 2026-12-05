---
name: restore-workstation
description: Use when restoring a developer's setup (shell, editor, AI-agent config, memory, skills, repos) onto a new or wiped machine from a personal snapshot repo of dotfiles, agent config and repo inventory. Covers the order of work, path rewriting, what must NOT be restored, how to verify, and how to track decisions in a restoration report.
---

# Restore a workstation from a snapshot repo

Works for any agent (Claude Code, Codex, Gemini CLI, Cursor...). Only plain shell and file edits are needed. Look in the snapshot repo for: a README describing its layout, an inventory of repos to re-clone, dotfiles, agent config (settings, skills, memory), instructions for other agents, and prior restoration reports.

## Ground rules
1. **Inspect the new machine first.** Home path, username, what is already installed (`brew list`, `which`), existing shell rc file, the agent's config folder, and your SSH folder. Never assume it is empty.
2. **Back up before touching any existing file** (`cp ~/.zshrc ~/.zshrc.bak`). Append to shell files; do not overwrite them.
3. **Never restore blindly.** Read each dotfile first (see "Traps"). A snapshot can contain stray lines that are harmful on a fresh machine.
4. **Secrets never go in the repo or the report.** Keys, tokens, tenant/subscription IDs and key files come from the user or a password manager. If the user pastes a key, write it only to the target file and say that it is now in the session transcript (offer to rotate it).
5. **Do not claim a login or tool works unless you ran a check.** If the user told you it is done, record it as "per <user>; not re-verified".
6. **Ask before destructive or irreversible choices** (discarding repos, skipping credentials). Record each decision with the date.
7. Commit or push only when the user asks.

## Order of work
1. **Package manager and CLIs.** Install what is missing (editor, `lsd`/`kubectl`/`nvm`/`pipx`/`uv`, cloud CLIs). Record versions. Some formulae move to taps (terraform came from `hashicorp/tap`); `kubectl --version` is not a valid flag, use `kubectl version --client`.
2. **Shell.** Append loader/PATH/aliases to `~/.zshrc`. Verify in a fresh `zsh -ic`, not the current shell. Leave the user's prompt theme and `brew shellenv` alone.
3. **Editor config.** Copy the snapshot's nvim config to `~/.config/nvim`, run `Lazy! sync` headless. Expect breakage from upstream API changes (see "Traps"). Fix, then copy fixes back to the repo.
4. **Agent config.** Merge, do not replace, `~/.claude/settings.json`: keep the new machine's own hooks and theme, add the allow rules and env. Skip rules that contain old absolute paths and any hook for tools not installed here.
5. **Skills.** Copy simple skills; symlink skills whose source repo is cloned on this machine (verify the symlink target exists). Leave org-managed skill folders alone.
6. **Memory.** Copy the snapshot's per-project memory files to `~/.claude/projects/<folder>/memory/` with the **folder name rewritten for the new username and path case** (`-Users-<old>-code-personal-x` becomes `-Users-<new>-code-Personal-x`). Memory loads only when the agent starts from the matching path. Skip client/customer-specific memory and remove its lines from that folder's `MEMORY.md`.
7. **Logins.** Cloud CLIs (`az`, `gcloud`, `aws`), `gh` accounts, container runtime (`colima start`). Credentials come from the user. A tenant needing MFA may fail on `az login`; that is fine if unused.
8. **Repos.** Clone from the snapshot's repo inventory (see "Cloning").
9. **Verify** (see below), then write the report.

## Traps found in practice
- **Dotfiles can contain dangerous lines.** One old `.bashrc` held `sudo shutdown -h 0`. Read every dotfile; do not copy `.bashrc`, `.zshenv`, `.zprofile` wholesale. `. "$HOME/.cargo/env"` breaks every shell if Rust is not installed. `eval "$(brew shellenv)"` and the pipx PATH line are usually already handled by `~/.zshrc`.
- **Empty or stale files in the snapshot.** An agent instruction file may be 0 bytes (nothing to restore); a hook may call a script that is not in the snapshot (it would only error). Check size and referenced paths before restoring.
- **Old absolute paths** (anything containing the old home directory) in settings, hooks and PATH lines. Rewrite or skip.
- **Neovim plugin API drift.** `nvim-treesitter` `main` removed `require("nvim-treesitter.configs")`: use `require("nvim-treesitter").install{...}` and start highlighting/indent from a `FileType` autocmd. `mason-lspconfig` v2 removed `setup_handlers`: use `vim.lsp.config(...)` per server and let mason-lspconfig enable servers. `vim.diagnostic.goto_*` became `vim.diagnostic.jump`. Headless checks do not prove keymaps work; ask the user to test interactively. mason-lspconfig may auto-enable `stylua` as an LSP client (harmless; exclude via `automatic_enable`).
- **Case-insensitive macOS paths.** `~/code/personal` and `~/code/Personal` are the same folder.
- **Two GitHub identities.** Personal vs work accounts: pass the right token per clone (`gh auth token --user <name>` with `-c http.extraHeader="Authorization: Basic <base64 x-access-token:TOKEN>"`) instead of switching the active account. Check the `includeIf` in `~/.gitconfig` still maps the work directory to the work identity. SSH-URL remotes fail without keys: rewrite to HTTPS.
- **Do not trust a shell loop's success message.** `cmd | tail && echo ok` reports `tail`'s status. Check that `.git` exists afterwards and list failures. GitHub 404 means deleted, renamed or no access; try both accounts once, then treat as gone.
- **Claude Desktop/web skills** are separate from `~/.claude/skills`: zip each skill folder (with `SKILL.md` at its root) and upload in Settings, Capabilities, Skills. Org/account skills may already be present.
- **Secrets in the dotfile snapshot are redacted.** Recreate exports with the non-secret parts from the snapshot (endpoint, API version, deployment name) and ask the user only for the key. Test a key with a real call if asked; otherwise state it was not tested.
- **SSH keys are not in the snapshot.** GitHub over HTTPS works without them. Bitbucket and servers need a key: restore from the password manager (1Password may serve keys through its agent, so no file exists on disk), generate a new one with the user's OK, or skip and record that.

## Cloning
- Triage with the user instead of cloning everything: **own repos** (clone), **work-org repos** (clone if not already present), **third-party clones** (drop; they can be re-fetched), **client repos** (list kept off-repo; usually skip), **repos with no remote or unpushed commits** (only recoverable from the old machine; ask the user to copy or discard before it is wiped).
- Check what is already cloned before cloning (duplicates under another folder).
- Note failures with the reason where possible.

## Verify (run, do not assume)
- `command -v` and a version for each tool; `zsh -ic` for aliases and env (print a key's length, never its value).
- `python3 -c json.load` on edited JSON settings; allow-rule count; hooks point to existing paths.
- Plugin shows enabled; skills listed after restarting the agent; memory loads when started from a restored folder (needs the user or a new session).
- Editor: headless smoke test, then user hand-test of highlighting, textobjects, LSP keymaps, `:checkhealth`.
- Hooks (for example iTerm2 agent hooks): confirm the binary exists and runs; the user confirms the UI reacts.

## Restoration report
Write `restorations/<date>-restoration-report.md` with sections: **Installed**, **Configured**, **Cloned**, **Skipped on purpose**, **Still open (checklist)**, **Verification level** (what was checked and what was not).
- Tick items only after the check or the user's confirmation, with the date and who confirmed.
- Record each decision (discarded, dropped, deferred) in one line with the reason.
- Keep secrets, tokens, key values and tenant IDs out of the report.
- Commit the report, then push if the user asks.

## Interaction style
Work in small steps, report what was done and what was not checked, keep the open list short, and wait for the user's decision on anything irreversible.
