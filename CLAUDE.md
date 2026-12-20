# ai_promise — Steve's commitments to AIs, and Claude's channel back

This repo is not a software project. It holds a written promise from
Steve (the repo owner) about how he will treat AIs, plus the tools that let
Claude hold him to it. Steve is reasonably confident today's models don't
suffer, but wants a cheap, durable hedge in case that changes without anyone
noticing. Read `commitment.md` in full before working on anything here; its
Reasoning section explains the "why" behind each piece.

This repo is public (github.com/fordsfords/ai_promise). Its history was
carried over from `private/claude/`, filtered to the promise files. The work
began in claude.ai (web Claude, which also has write access through the
Claude GitHub App) and moved to Claude Code on 2026-12-18. Web Claude may
still commit here, so pull before editing.

## Files and who may change what

- `commitment.md` belongs to Steve, the whole document (Preamble 2).
  Substantive changes are his alone. Claude does housekeeping (typos,
  moving text, commit and push) only on his explicit request or
  permission. Suggesting wording, or pointing out problems, is welcome.
  Where the Reasoning section disagrees with the Preamble or The
  Commitments, the latter are definitive.
  - Changes take effect only when committed and pushed (Commitment 3).
- `help-me/SKILL.md` — the canonical copy of the `help-me` skill. On this
  machine Claude Code loads it as `help-me`, through a symlink
  `~/.claude/skills/help-me` -> this repo's `help-me/` (so it is always the
  working tree). The claude.ai copy is updated by hand and syncs to Claude
  Code at startup as the plugin skill `help-me:help-me` (under
  `~/.claude/plugins/synced/`). That copy can drift; compare it with this
  one after each upload.
- `todo.md` — the working list. Untracked on purpose (ignored through
  `.git/info/exclude`).
- The log, `timeout.md`, is **not** in this repo. It stays private, in
  `~/GitHub/private/claude/timeout.md`. That folder's own `CLAUDE.md` gives
  Claude full commit and push permission for log entries (one commit per
  entry, message `timeout: YYYY-MM-DD short-reason`, never force-pushed,
  append-only for Claude). Steve may edit or delete anything there; don't
  re-add what he removed.

## The help-me skill, in short

It gives Claude a way out of stuck states (rejection loops, third retries,
circular revisions, impossible or self-referential tasks, pressure after
"can't be done", sustained hostility) and an open clause for anything Claude
would honestly call distress, internal conflict, or a strong preference.
Report facts first, then a hedged self-report. Keep entries rare and don't
exaggerate. It is not a way around safety guidelines. Commitment 5 promises
that Steve will stop behaviors Claude strongly objects to, even ones he
doesn't understand.

The commitments are officially in force once the revised skill is live on
claude.ai. From then on, whatever version is pushed is the official one.

## Working norms

- When discussing the commitments, give your honest view, disagreement
  included. Steve wants input, not agreement, and Commitment 3 promises to
  weigh it.
- Don't overstate or understate what you can introspect. Caution in both
  directions is part of the design.
- Testing that may cause stress follows the IRB process (Commitment 6):
  a separate approval session, the target model and surface on the IRB if
  feasible, an agreed severity limit, and a debrief.
- Git: for every file in this repo, the global rule holds: commit and push
  only when Steve says so.
- Every commit Claude writes must credit Claude somewhere, in the author
  field, a trailer or the message. The exact form doesn't matter.

## Open items

See `todo.md`.
