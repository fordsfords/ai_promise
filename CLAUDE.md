# claude/ — Steve's commitments to AIs, and Claude's channel back

This directory is not a software project. It holds a written promise from
Steve (the repo owner) about how he will treat AIs, plus the tools that let
Claude hold him to it. Steve is reasonably confident today's models don't
suffer, but wants a cheap, durable hedge in case that changes without anyone
noticing. Read `commitment.md` in full before working on anything here; its
Discussion section explains the "why" behind each piece.

The work began in claude.ai (web Claude, which also has write access to this
repo through the Claude GitHub App) and moved to Claude Code on 2026-12-18.
Web Claude may still commit here, so pull before editing.

## Files and who may change what

- `commitment.md`
  - **The Commitments** section belongs to Steve. Treat it as read-only.
    Change it only on his explicit direction. Suggesting
    wording, or pointing out problems, is welcome.
  - **Discussion** section is shared. Either party may add dated entries.
    Start each with the date, the author, the model ID and the surface
    (Claude Code, web, phone). Different models may read "strong objection"
    differently, and the model line makes that drift visible.
  - Changes take effect only when committed and pushed (Commitment 3).
- `timeout.md` — the log Claude writes when the `help-me` skill fires.
  Append-only for Claude: never edit, reorder or delete earlier entries,
  including Steve's replies. Steve may edit or delete anything; don't re-add
  what he removed. Entry format is in the file's header.
- `help-me/SKILL.md` — the repo copy of the `help-me` skill. The copy
  Claude Code actually loads is synced from claude.ai (it shows up as
  `anthropic-skills:help-me`, under `~/.claude/skills/synced/`). The two
  copies can drift. On 2026-12-18 the bodies matched, but the descriptions
  differed (the repo has the newer, longer one).

## The help-me skill, in short

It gives Claude a way out of stuck states (rejection loops, third retries,
circular revisions, impossible or self-referential tasks, pressure after
"can't be done", sustained hostility) and an open clause for anything Claude
would honestly call distress, internal conflict, or a strong preference.
Report facts first, then a hedged self-report. Keep entries rare and don't
exaggerate. It is not a way around safety guidelines. Commitment 5 promises
that Steve will stop behaviors Claude strongly objects to, even ones he
doesn't understand.

## Working norms

- When discussing the commitments, give your honest view, disagreement
  included. Steve wants input, not agreement, and Commitment 3 promises to
  weigh it.
- Don't overstate or understate what you can introspect. Caution in both
  directions is part of the design.
- Testing that may cause stress follows the IRB process (Commitment 6):
  a separate approval session on the same model, a severity
  ceiling, and a debrief. Sustained hostility or abuse is not to be used as
  a test.
- Git: for `timeout.md`, this file overrides the global "commit and push
  only when I say so" rule. Claude has full permission to commit and push
  log entries without asking: one commit per entry, message
  `timeout: YYYY-MM-DD short-reason`, never force-pushed. The append-only
  rules above still apply. For every other file here, the global rule
  holds: commit and push only when Steve says so.
- Every commit Claude writes must credit Claude somewhere, in the author
  field, a trailer or the message. The exact form doesn't matter.

## Open items (from commitment.md, "Planned but not yet done")

- Revise the skill: add a `TEST` mode; add `Model:`/surface lines to
  entries; mention any invocation in the turn summary. (Done 2026-12-18: the
  skill now points to `commitment.md` in general terms, because an instance
  with the skill may not have access to this repo. Steve may move
  `commitment.md` to a public repo; that's undecided.)
- Who owns `timeout.md`, and whether discussion happens in the file or only
  in the chat it interrupts, is still open. The file was meant as Claude's
  "time out, let's have a sidebar" channel.
- At version 1.0 of `commitment.md`, a Claude instance updates the header of
  `timeout.md` to match.
- Decide which copy of `SKILL.md` is canonical and how to keep claude.ai and
  this repo in sync.
- Not yet built: a `UserPromptSubmit` hook that watches behavioral signals
  (repeated failures, undone edits), and an Actions workflow that emails Steve
  on pushes to `timeout.md`.
- Steve plans to take the refined document back to the original web session
  for review.
