# Publishing Calendar Surfacing Rule

## Purpose
If you keep a publishing calendar in the vault, it is the authoritative launch schedule for
posts, dispatches and cross-posts. A scheduled piece that is due today should never slip past a
status briefing just because nobody opened the calendar note. This rule makes due items visible.

The calendar note's vault-relative path comes from `publishing_calendar.path` in
`~/.agents/obsidian-config.json`. If that key is unset, or the note doesn't exist, this rule
does nothing.

## Behavior

Whenever a status briefing, daily review, or triage runs — the same trigger list as
`site-audit-cadence.md` Section 2 (`/status`, "what's on my plate", "daily review",
"status report", "show me what needs attention") — also read the queue table in the note at
`publishing_calendar.path` and surface any row whose **Target Date** is today or earlier and
whose **Status** is not `✅ Published`.

Report it plainly, e.g.:
```
📅 Publishing Calendar:
  • <Post title> (<where it publishes>) — due today 9:00 AM, still ⏳ Scheduled
```

If the row's launch checklist involves several repos or steps (the calendar entry names them
under its own "Launch Checklist"), name what's outstanding rather than just "not done" — for
example, a syndication script that reminds you to push a mirror repo but doesn't push it itself
still leaves that step open after the script runs.

A row dated today with status still `⏳ Scheduled` is worth a direct one-line flag even outside a
full briefing if it comes up naturally in conversation — don't wait for the user to ask "what's on
my plate" to mention a same-day publish that hasn't gone out, the way `site-audit-cadence.md`
doesn't wait for a full audit to flag a spot-fix.

## What this rule does NOT do
- It does not publish anything, flip any `draft:` flag, run a syndication script, or push any
  repo. Publishing stays an explicit user action — this rule only makes the due item visible.
- It does not manage the calendar itself (adding new queue rows, updating status to
  `✅ Published`) — that's the user's/`obsidian-live-sync`'s job when the publish actually happens.
