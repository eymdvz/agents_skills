# AGENTS.md — agents_skills conventions

Central skill collection. Terse, verified-only, deltas only.

## Output style

* Keep responses concise.

## Layout

* `skills/<skill-id>/SKILL.md` (+ optional `references/`, `scripts/`)
* ID = folder name, `lowercase-kebab-case`, case-sensitive
* Every `SKILL.md` needs frontmatter `name` + `description`
  (no `description` = no auto-discovery)

## Rules

* Update a skill in place; one delta per skill, same terse style as the file
* Verified-only: green probes/deploys in, guesses out
* `DEV_NOTES.md`: update if it exists; if missing, ask permission before creating
* Never stage, commit, or push unless explicitly asked

## Sync (private repo, no HTTP catalog)

* Push here / pull on other PCs via existing Git/GCM login —
  never public Pages (mapping tables carry Gmails + Notion IDs)
* Automation (opt-in per PC): Scheduled Task on logon + 30 min —
  `git fetch` always; `pull --ff-only` only when
  `git status --porcelain` is clean; dirty/diverged = skip + log behind-count
* Log: `~/.opencode/agents-skills-sync.log` (per-PC, never committed)
* Push stays manual — automation fixes forgotten pulls, never auto-pushes

## Index (global-safe only)

* `session-handoff` — end-of-session wrap-up ritual
* `git-clone-setup` — post-clone Git/GCM + repo-local identity setup (Windows)
* `browser-access` — real-Chrome driving via browse relay (per-profile pairing, per-PC mapping)
* `notion-mcp-todolist` — repo TODO queues in Notion (sweep, triage, live % rollups)
* `skills-checkup` — registry-vs-repo drift sweep + map refresh
* `calendar-reminders` — recurring Google Calendar reminders via Notion Calendar (list writable calendars, RRULE, confirm)
* `i-have-adhd` — opt-in ADHD-shaped output style (upstream import, MIT; manual trigger / "stop adhd mode")

Per-repo `skills/` dirs hold repo-local skills only; `session-handoff`
and `browser-access` live here (global registered set) and must not be
duplicated per repo.

Repo-local skills (marketer, haji-awang-family, etc.) live in each
repo's own `skills/` + per-project `skills` entry, not here.
