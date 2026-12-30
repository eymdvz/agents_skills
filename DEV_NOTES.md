# DEV_NOTES.md — agents_skills

## Checkpoint 8 — 2026-12-31 (calendar-reminders chat deep link + delivery targets)

Trace: PC=PC_IKRAM | tool=opencode | chat=ses_d3a5a8416ffdVkAd45SyqkX21d | project=d8d5452586de19790df86209be76c49aa29c6299

Owner asked (Plan mode) whether reminders can land in OpenCode chat and whether a calendar event can point back to that chat. Confirmed: automation prompt already nudges the creating session by default; `opencode://session/<id>` deep link (Desktop 2.4.4+) goes in the event description.

### What shipped

- `skills/calendar-reminders/SKILL.md`: new `## Delivery target` section (default creating session, dedicated reminders chat via `to.session`, fresh child via `to.subagent`); Google step 4 description now appends `Chat: opencode://session/<ses_id>`; rules line for the deep-link format + Command Palette fallback.
- `SKILLS-MAP.md`: calendar-reminders row updated, freshness 2026-12-31.

### Open threads

- Dedicated reminders-chat session not created yet — owner call if wanted.
- Desktop notification/sound (`attention.notifications` / `attention.sound` in `cli.json`) still off; not verified that automation prompts trigger an OS notification.

## Checkpoint 7 — 2026-12-30 (global concise-output line)

Trace: PC=PC_IKRAM | tool=opencode | chat=ses_d3a5a8416ffdVkAd45SyqkX21d | project=d8d5452586de19790df86209be76c49aa29c6299

Owner asked about `JuliusBrussee/caveman` after the i-have-adhd import; research showed the skill only trims output (~8–10%) and adds ~1.2–1.8k input tokens per turn, while the proxy carries the real input savings. Verdict: skip caveman, add one standing line instead. Owner in Plan mode chose global + other PCs via this repo.

### What shipped

- `AGENTS.md`: new `## Output style` section with `* Keep responses concise.` — repo `AGENTS.md` is already wired as a global instruction in `~/.config/opencode/opencode.json` on this PC (`instructions` array); other PCs pointing `instructions` at the same file get it on next sync pull. No skill, no trigger, ~4 extra tokens per session.

### Open threads

- Other PCs: confirm their global `opencode.jsonc` has `"instructions": ["<clone>/agents_skills/AGENTS.md"]`; PCs pointing only `skills` won't get the line.

## Checkpoint 6 — 2026-12-30 (i-have-adhd global skill, upstream body)

Trace: PC=PC_IKRAM | tool=opencode | chat=ses_d3a5a8416ffdVkAd45SyqkX21d | project=d8d5452586de19790df86209be76c49aa29c6299

Plan-mode design chat, then build. Owner pasted an older trimmed copy of `ayghri/i-have-adhd` and asked how it compared; upstream turned out to carry the missing safety rails (persistence + off switch, harness/task exceptions, presentation-only rule 9). Slow, compare-first session: owner weighed opt-in vs always-on vs per-PC default, asked "which is better" twice, and landed on opt-in with `adhd mode` as the trigger. Tone: short confirmations ("ok go"), one decision per turn. Next-you: the skill is installed but unpushed and the trigger has not been live-tested in a fresh chat yet.

### What shipped (uncommitted)

- New global `skills/i-have-adhd/SKILL.md`: upstream body verbatim (MIT kept in frontmatter); description line extended with trigger phrases `adhd mode` / `use i-have-adhd`; off stays `stop adhd mode` / `normal mode`. Byte-compare against upstream done before the description edit.
- Registered in `AGENTS.md` global index and `SKILLS-MAP.md` (global table, freshness line 2026-12-30); this checkpoint in `DEV_NOTES.md`.
- No PC-specific setup; other PCs get it on next pull.

### Bugs + lessons

17. Pasted skill text was a stale, trimmed fork of upstream — missing frontmatter (invisible to discovery), persistence/off switch, harness + task exceptions, and the rule 9 retention rewrite. Always diff a pasted skill against upstream raw before adopting; never trust a paste as current.
18. Upstream frontmatter `disable-model-invocation: true` is a Claude Code field OpenCode ignores, and upstream's description named only `/i-have-adhd` plus the off phrase. OpenCode trigger control is description wording alone: always name the exact ON phrases the user will type (here: `adhd mode`, `use i-have-adhd`); never rely on an implied trigger.
19. "reexplain" was rejected as a trigger because it collides with the skill's own "explain fully" exception. Never pick an overloaded everyday word for a mode switch; pick a distinct token like `adhd mode`.

### Open threads

- Owner: commit/push decision for this batch (`AGENTS.md`, `DEV_NOTES.md`, `SKILLS-MAP.md`, new `skills/i-have-adhd/`); nothing staged.
- Optional per-PC: local `AGENTS.md` line "default to i-have-adhd unless I say normal mode" — not installed.
- Verify trigger in a fresh session: `adhd mode` should load; casual message should not.
- Step 5c Notion mirror: skipped — `agents_skills` not in the mapped Todos databases.

## Checkpoint 5 — 2026-11-26 (calendar-reminders global skill)

Owner asked for a reusable reminder skill after setting a 60-day Market Scope reminder by hand. Plan-mode decisions: calendar skill global, TTMS upkeep repo-local in marketer, index updates in both repos. Landed uncommitted.

### What shipped (uncommitted)

- New global `skills/calendar-reminders/SKILL.md`: Notion Calendar connector path to Google Calendar (list writable calendars, pick with owner, all-day or timed, RRULE examples, confirm `createdEvents`). No account IDs.
- Registered in `AGENTS.md` global index and `SKILLS-MAP.md` (global table, freshness line 2026-11-26).
- Marketer repo gets `skills/tiktok-audience-upkeep/` (TTMS build rules, auto-update settings, 60-day cutoff, package status, Eymdvz x work reminder). Registered in marketer `AGENTS.md` folder index and in `SKILLS-MAP.md` marketer row.
- Live reminder created via `notion-calendar-create-events`: "Check Market Scope auto-update (every 60 days)", Eymdvz x work, first 26 Nov 2026 all-day, `RRULE:FREQ=DAILY;INTERVAL=60;COUNT=6`, Asia/Kuala_Lumpur.

### Bugs + lessons

13. Google Calendar has no direct tool here; the Notion Calendar connector is the only path, and it writes to the connected Google account. `list-calendars` first: read-only calendars (holidays, moon, imported) reject writes.
14. "Every N days" = `FREQ=DAILY;INTERVAL=N`. `WEEKLY` only fits whole weeks.
15. Market Scope packages built from an "Existing audience" inherit that package's frozen data. The RETARGET package showed 191K from an old source. Build from ACC instead.
16. Market Scope "Video interactions" has categories only, no action or date setting. Large (about 19M for two categories); skipped.

### Open threads

- Owner: confirm `TTMS CONSIDERATION – OUDATED` (23198575) deletion; it was renamed rather than deleted.
- Owner: push Consideration 7D (23230741) once confirmed; AD-CLICK (23230770) still processing.
- Owner: commit/push decision for the Sync batch from Cp4 and this batch; nothing staged.
- Repo DEV_NOTES in marketer (`repo-docs/DEV_NOTES.md`) not updated; owner call.

## Checkpoint 4 — 2026-11-18 (sync automation: fetch/pull note + logon script)

Owner in short-confirmation mode ("ok", "ok fix", "ok go") — fast loop, me executing. Arc: pre-commit status check → fixed AGENTS index gap + MAP freshness date → committed/pushed Cp2+Cp3 as `40e21f2` (first push attempt timed out silently, retry landed it) → multi-PC sync questions: HTTP catalog? No — mapping tables carry Gmails + Notion UUIDs, Pages is public with no auth, so parked. Landed instead: private-git sync note + per-PC auto-fetch script + Startup shortcut (Scheduler blocked by policy) + handoff behind-count guard. One Plan-mode interlude in the middle, lifted before implementation.

### What shipped (commit `40e21f2` pushed; Sync batch uncommitted)

- Pushed: `40e21f2` Global-only consolidation + relay + skills-checkup (6 files, +125). Tree clean vs `origin/main` after.
- Uncommitted (3 files, +13): `AGENTS.md` new `## Sync` (private repo, no Pages + why; fetch-always/pull-when-clean; log path; push stays manual); `SKILLS-MAP.md` Freshness cross-ref to `## Sync`; `session-handoff` Step 1 gains behind-count check (`rev-list --count 'HEAD..@{u}'`, pull when clean) — the forget-to-pull net.
- Per-PC, never committed (correct): `~/.opencode/agents-skills-sync.ps1` (fetch always; `pull --ff-only` only when `status --porcelain` clean; behind-count in log) + `agents-skills-sync.lnk` in Startup folder (hidden logon run). Tested fetch + behind-count (=0); full script run not executable from agent shell (see bug 11), first real run is next logon.

### Bugs + lessons

10. PowerShell `@{u}` must be quoted (`'HEAD..@{u}'`) — bare parses as a hashtable literal and `rev-list` dies. Fixed in script before shipping; Step 1 line uses quotes too.
11. Agent shell runner can't launch `& script.ps1` or nested `powershell -File` ("ScriptBlock should only be specified..."). Validate logic inline per-command instead; the Startup task runs under its own `powershell.exe -File`, unaffected.
12. `Register-ScheduledTask` denied (`0x80070005`) from agent shell AND owner's own terminal — policy blocks scheduler writes machine-wide. Startup-folder `.lnk` needs no rights (covers logon); there is no no-rights 30-min interval, so the interval is replaced by ritual (handoff behind-count), not by tech. Never promise scheduler on this box again without an admin-window proof.

### Open threads

- Owner: commit/push the 3-file Sync batch — decision pending, nothing staged.
- Per other PC: copy ps1, edit `$Repo` first line to that PC's clone path, add same Startup shortcut.
- Optional: admin-window scheduled task for the 30-min interval (logon + handoff-check already cover forgetting).
- HTTP catalog parked: needs sanitized split (generic public + private overlay) before it can go anywhere public.

## Checkpoint 3 — 2026-11-15 (relay check + skills-checkup)

Owner-driven follow-ups from a marketer session, all uncommitted. `browser-access` gains a Relay section (`pair --list` as first move: auto-starts stopped relay + shows pairing/`last seen`; stale `last seen` = extension not phoning home; `serve`/autostart opt-in with pros/cons). New global `skills-checkup` routine (operate-on-repos, never per-repo copies) + registered in SKILLS-MAP; first pass: marketer `tiktok-ads` on disk but missing from map row — added. `claude system/` bundle left untouched (other session active).

## Checkpoint 2 — 2026-11-14 (global-only skills consolidation)

Follow-up to Cp1, same session. Owner ordered per-repo `session-handoff` / `browser-access` copies removed, global registered set only. Sparring mode was on for the mapping design (challenged reader/scope/freshness assumptions); landed: root `SKILLS-MAP.md`, remote-URL keyed, no local paths, no Notion wiring.

### What shipped (all uncommitted, nothing pushed)

- Deleted 5 dirs: marketer `skills/session-handoff` + `skills/browser-access`, unija-map both, haji `skills/session-handoff`. Verified via `git status` in all 4 repos (marketer shows D x2 among its big pre-existing dirty tree; unija-map/haji trees otherwise clean).
- Salvage before delete: local copies were divergent rituals (End-of-day, B69+, smoke codes) vs generic global. Method-agnostic safety rules folded into global `browser-access` driving rules (agreed tabs, close after, never kill Chrome, never sign in, describe-then-act). Marketer `AGENTS.md:24` repointed to the global skill. Repo-specific numbers already live in those repos' own DEV_NOTES.
- New `SKILLS-MAP.md`: global 4 + per-repo table (marketer 12 + 1 skill-less folder flagged; dev/unija-info no dir; unija-map+haji dirs now empty) + global-only policy + freshness rule. `session-handoff` Step 5b hooks the refresh.
- Not checked: unija-map DEV_NOTES history still references local skills (left as history); haji `opencode.json` still wires now-empty `./skills` (harmless, global resolves; removal is owner call); marketer grew new untracked `all-creative/` dirs mid-session (not mine — owner or another agent active in parallel).
- Step 5c Notion: skipped with reason — touched mapped repo (marketer) got config/deletion edits only, no queue-worthy shipped work or new threads.

### Bugs + lessons

7. Sparring-mode finding that held up: a static map rots unless something owns refresh — hence the Step 5b hook, not just the file. A map without a refresh rule is a liability, not an asset.
8. Deletion diffs first, always: the "identical" local skills turned out to be divergent rituals with owner history (`don't touch` notes in unija-map DEV_NOTES). User overrode explicitly; without that, deleting would have been wrong.
9. `git status` per repo before wrap-up caught parallel activity (marketer `all-creative/` appeared mid-session). Never assume a dirty tree is all yours.

### Open threads

- Owner: commit/push rounds for agents_skills (Cp1+Cp2 batch), marketer, unija-map, haji — 4 separate decisions, nothing staged anywhere.
- haji `opencode.json` `./skills` wiring vs empty dir — tidy-up is owner call.
- `0-tiktok-agentic-hub-library/` still has no SKILL.md (flagged in map, owner call whether to write or drop it).

## Checkpoint 1 — 2026-11-14 (browser + Notion todo system build-out)

Big build session, all output uncommitted per standing rule. Arc: paired a 3rd Chrome profile → proved Notion MCP → mapped repos to Notion todo pages → swept 90 marketer todos → triaged with live % → converted to Notion databases → new `notion-mcp-todolist` skill → built the unija queue → closed the SALASILAH cron question from history. Mood: fast, user driving scope ("go"), me executing; two Plan-mode interludes, both exited cleanly.

### What shipped (all uncommitted, nothing pushed)

- Browse: paired `chrome-pc-ikram-3` (`0.2 Ikram`, ikram.mdzmn00@gmail.com, Profile 2). Mapping appended in `skills/browser-access/SKILL.md` + `~/.opencode/browse-this-pc.md` (session `quiet-comet-713`).
- Notion marketer queue: `Marketer Todos` (52 rows: P0 3 / P1 12 / P2 29 / Park 8) + `Marketer Todo Folders` (5 rows, Done %/Open/Total rollups), 5 views on `todo draft` (progress on top). P1 Seq 1–12 sorted; Status select added.
- Notion unija queue: `Unija Todos` (10 rows: P1 4 / P2 3 / Park 3) + `Unija Todo Folders` (2 rows), 4 views on UNIJA page (the `to-do-unija-draft` link is a form database and cannot host linked views — views live one level up).
- Skills: new `skills/notion-mcp-todolist/` (generic method + canonical mapping); `session-handoff` Step 5c repointed to row ops, mapping moved out; local mirror moved to `~/.opencode/notion-mcp-todolist-this-pc.md` (old session-handoff mirror deleted).
- Closed from history: SALASILAH `check cron job github` — answered from `haji-awang-family` DEV_NOTES Cp1 (external cron primary, GitHub backup). Left for owner: tick the box, keep-alive.yml cleanup.

### Bugs + lessons

1. Plan-mode file locks are real (edit/write blocked outside plan dir) — respect them, never shell around; report + hand exact diffs to a build agent.
2. Check Notion entity type before placing views: form/survey databases reject linked views. Fallback is the nearest regular parent page.
3. `notion-update-page` `replace_content` needs `new_str`, not `content`; `update_content` with exact old_str moves blocks (used for view reorder).
4. Notion build order: Folders db → folder rows → Todos db with DUAL relation → rollups (`percent_checked`/`unchecked`/`count` all valid) → rows → views (progress first, appends go last).
5. Folder name lies: `marketer/` is `ikrammdzmn/marketer`, `agents_skills/` is `eymdvz/agents_skills` — `git remote -v` is the recognition key, always.
6. QA checklists are not todos: unija-map's 100 `- [ ]` are manual test scripts — import the 3 DEV_NOTES items, reference the files, don't flood rows.
7. Sweep scope honesty: count active planning files only for %, exclude changelog history + parked, or the number flatters (2-gmvmax read 88% on history).

### Open threads

- Owner: tick SALASILAH box; keep-alive.yml delete-or-daily-ify; marketer P0 secrets-verify + dirty-tree commit approval (33 modified + ~18 untracked, last commit bb98404).
- Pending builds: dev repo (`MAMTJ6/dev`) Todos pair; marketer draft header % is a snapshot (refresh on wrap-ups); `to-do-unija-draft` form-db restructure (user decision).
- Skill debt: none known; Step 5c + mapping verified in place.
