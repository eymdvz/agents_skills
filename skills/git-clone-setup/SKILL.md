---
name: git-clone-setup
description: Setup after git clone on Windows fresh or existing PC. Check Git/GCM install, GitHub login, auto-fix repo-local user.name/email. Use when user says just cloned, fresh pc, setup git, register repo.
---

# Git clone setup (Windows)

Auto-fix missing identity, ask before overwriting existing. Docs only + `git config --local` (or global `includeIf` for multi-account) — never stage, commit, push, or set global `user.*` directly.

## 1 — Fresh-PC check (read-only)

Run: `git --version`, `git-credential-manager --version`.
If missing: install per `references/github-login.md`, then once per device:
`git-credential-manager configure` + `git config --global credential.helper manager`.
PowerShell note: GCM lives under `C:\Program Files\Git\mingw64\bin` or `ucrt64\bin` depending on the Git build (verified 2026-12-15 on `PC CUSTOM`: `ucrt64`) — search `C:\Program Files\Git` if not on PATH, or use Git Bash.

## 2 — Login

`git-credential-manager github login --browser` → approve in the browser profile for the wanted account → `git-credential-manager github list` to verify.
Picker = push/pull identity only, not commit author.

## 3 — Repo-local auto-fix

Run: `git rev-parse --show-toplevel`, `git config --local user.name`, `git config --local user.email`, `git remote -v`.
If missing: set `git config --local user.name "Name"` / `git config --local user.email "mail"`.
If exists but mismatched: ask before overwrite. Affects future commits only.

## 3b — Multi-account folder pattern (optional, includeIf)

For `Documents\github\<org>\` layout (e.g., `eymdvz`, `mamtj6dev`, `unija-info`) — future clones auto-inherit vs per-repo fix. Verified 2026-12-02 on `PC CUSTOM`.

`~/.gitconfig`:
```ini
[includeIf "gitdir:C:/Users/NAME/Documents/github/eymdvz/"]
	path = C:/Users/NAME/.gitconfig-eymdvz
[includeIf "gitdir:C:/Users/NAME/Documents/github/mamtj6dev/"]
	path = C:/Users/NAME/.gitconfig-mamtj6dev
```

`~/.gitconfig-eymdvz`:
```ini
[user]
	name = eymdvz
	email = eymdvz@example.com
[credential "https://github.com"]
	username = eymdvz
```

Add per org: `mkdir github/<org>`, create `~/.gitconfig-<org>`, `git config --global --add includeIf.gitdir:.../.path ...`. Existing repos pick it up; `git config user.email` should then resolve without `--local`. GCM stores one token per `username`; `git-credential-manager github list` to verify.

## 4 — Verify and stop

`git status -sb`. No push. On stale-cred push failure: `github logout <account>` + push retries login. Full doc: read `references/github-login.md`.
