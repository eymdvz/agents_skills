---
name: calendar-reminders
description: Remind via opencode nudge first, optionally add to Google Calendar through the Notion Calendar connector. Load when the user asks for a reminder, a repeating check, or "add to my calendar".
---

# Calendar reminders (nudge first, calendar optional)

Reminders use opencode nudge (`automation`) first. Google Calendar via
Notion Calendar connector is optional — ask every time.
Calls run inside Code Mode `execute` as `tools.automation.*` and
`tools.notion["notion-calendar-…"](…)`.

## Default flow (every "remind me")

1. **Nudge first.** `tools.automation.create({name, trigger, action})`:
   - one-off: `trigger:{type:"at", at:"in 3 days"}` or `"2026-12-04T09:00"`, `tz:"Asia/Kuala_Lumpur"`.
   - repeat: `trigger:{type:"every", every:"60 days"}` or `trigger:{type:"cron", cron:"0 9 */60 * *"}`.
   - `action:{type:"prompt", prompt:"<what to check, with IDs>"} plain text, no secrets.
   - Confirm `nextDueAt` from the response.
2. **Ask calendar.** "Need to add to Eymdvz x work calendar or not?" Never assume yes.
3. **If yes, Google steps below.** If no, stop after the nudge.

## Delivery target

- Chat nudge defaults to the session where the reminder was created
  (`to` omitted).
- Dedicated reminders chat: create or reuse one session (`ses_…`) and set
  `action.to: { session: "ses_…" }`. One central chat for all reminders.
- Fresh child per fire: `action.to: { subagent: "<agent>" }` — isolated,
  does not report back to the parent session.
- Calendar description links to the same target session:
  `Chat: opencode://session/<ses_id>`.

## Google steps (only on yes)

1. **List calendars first.** `tools.notion["notion-calendar-list-calendars"]({})`.
   Each account lists its calendars. Use only ones with `isReadOnly: false`
   (holiday, moon and imported calendars are read-only).
2. **Pick the calendar with the user.** Show the writable names and ask,
   unless the user already named one. Never guess between similar names.
3. **Get the start date.** Ask when the reminder starts. If the user says
   "today", use today's date in the user's timezone.
4. **Create the event** with `tools.notion["notion-calendar-create-events"]({…})`:
   - `timeZone`: IANA name, e.g. `Asia/Kuala_Lumpur`.
   - `events[0].summary`: short title that says what to do.
   - `events[0].description`: the action, so the reminder works alone, plus
     a chat reference so the calendar says which OpenCode chat to open:
     `Chat: opencode://session/<ses_id>` (use the nudge target's session
     ID — the creating session by default; `sessionID` global in Code Mode).
   - `events[0].period`: all-day = `{type:"DATE", start:{date}, end:{date+1}}`.
     Timed = `{type:"DATE_TIME", start:{dateTime, timeZone}, end:{…}}`.
   - `events[0].recurrenceRules`: RRULE strings, e.g.
     - every 60 days: `["RRULE:FREQ=DAILY;INTERVAL=60;COUNT=6"]`
     - every 7 days: `["RRULE:FREQ=WEEKLY;INTERVAL=1"]`
     - every 15 days: `["RRULE:FREQ=DAILY;INTERVAL=15;COUNT=24"]`
   - `events[0].calendar`: `{accountId, calendarId}` from step 1.
5. **Confirm.** Read `createdEvents` in the response: summary, period and
   `RRULE` must match what was asked. Report the calendar name and first date.

## Rules

- `FREQ=DAILY;INTERVAL=N` is the way to repeat every N days; `WEEKLY` only
  for whole weeks.
- Add `COUNT=` (about one year worth) so the series ends; say so to the user.
- Change an existing event with `notion-calendar-update-events`; remove one
  with `notion-calendar-cancel-events`. Both need the event's `eventId` and
  calendar from a prior list or create call.
- Do not put account IDs or personal calendar names in shared docs; keep
  them in the repo skill that uses this reminder.
- OpenCode chat deep link format: `opencode://session/<ses_id>` (Desktop
  2.4.4+). If Google Calendar shows it as plain text, copy it into the
  browser/Desktop; fallback: paste `ses_…` into the Command Palette.
- Read-only errors mean the calendar is not writable: go back to step 1.
