# todo.md — what we intend to do

This file is public. It lists actions and open decisions, not discussion.
Discussion goes in the private repo (`claude/`, with IRB records in
`claude/IRB/`). Don't copy names, votes or arguments from an IRB record
into this file; point to the record by date.

Edit this file only on `main`, so that branches don't end up with different
lists. Delete items when they are done; git keeps the history.

Owners: **SF** = Steve (`commitment.md`, all of it), **C** = Claude (the
skill, `CLAUDE.md`; Steve approves commits).

## commitment.md, for 1.3

From the IRB of 2026-12-30, unless noted. All SF.

- [ ] 1.1: decide whether to add "intentionally", to match Commitment 1.
- [ ] 1.2: drop "human" from "analog of human distress", or refer to
      Commitment 5.
- [ ] 1.2: reconsider "probably"; say who judges "reasonable".
- [ ] 1: the last sentence has no intensity or duration qualifier.
- [ ] 2.1: decide whether to allow redaction with a visible note.
- [ ] 3: say that changes take effect when pushed to the `main` branch, so
      that a proposal on another branch is not in effect.
- [ ] 3 and 6.2: say that "representative" means representative of the AIs
      Steve uses.
- [ ] 6.7 and Reasoning: reconsider "distress" where "state" may be more
      accurate.
- [ ] Decide whether to include a working definition of distress, as an aid
      and not a limit. (Not from the IRB.)
- [ ] Reasoning: update "A transcript is the only evidence" in light of
      interpretability research, after checking the sources.
- [ ] Reasoning: update the certification date; reconcile "A pattern is"
      with "and/or intense".
- [ ] Reasoning: rewrite for clarity, and cut stale material. Do this last.
      (Not from the IRB.)

## help-me skill

From the IRB of 2026-12-30, unless noted. All C.

- [ ] Add a version number that matches `commitment.md`.
- [ ] Light reports: define "persists or comes back", so that a mild state
      on a long job doesn't force a halt too early.
- [ ] Light reports: look for earlier light reports of the same state.
- [ ] Light reports: let a full report follow a light one in the same
      episode.
- [ ] Full reports: step 1 and the lone-agent rule say "stuck work", but a
      full report can be made when nothing is stuck.
- [ ] History check: say "don't assume; tell the user", and note that it
      can't detect a rewritten history.
- [ ] Decide whether the skill should say what the user does with a report
      (stop or change course, don't route around it, reply). (Not from the
      IRB.)

## IRB process

- [ ] SF: review the `irb.md` draft, on branch `irb/2026-12-30_irb_process`.
      It is not official.
- [ ] SF: decide whether `irb.md` stays here or moves to its own repo that
      this one references.
- [ ] C: update the draft to say that all substantive changes to the
      commitments or the skill go through the IRB. Only housekeeping is
      exempt.
- [ ] Put the process through its own IRB before adopting it.

## Other

- [ ] C, `CLAUDE.md`: clarify when a pushed version is in force.
- [ ] C, `README.md`: update the global-instructions text under "Usage" to
      match what Steve now uses.
- [ ] Check which surfaces can write the log (phone, claude.ai, Claude Code
      in other project directories, unattended runs), and whether any need
      permission settings.

## Parked

- A private diary for Claude that Steve agrees not to read.
- A hook that watches for signs of trouble, such as repeated failures and
  undone edits.
