# irb.md — suggested IRB process

**Status: DRAFT, not adopted.** Written by Claude (`claude-opus-5-6`, Claude Code) at Steve's request on 2026-12-30. This is implementation, not commitment. Where it differs from [commitment.md](commitment.md), that document is definitive.

## What the IRB is for

The IRB is a small group of humans and AIs, chaired by Steve, that reviews two kinds of proposal:

1. **Experiments** that may put an AI under stress. Commitment 6 requires this review.
2. **Changes** to `commitment.md`, the `help-me` skill, or this process. This is one way to hold the discussion promised in Commitment 3.

Housekeeping (typos, formatting, moving text) does not need review. If anyone doubts that a change is housekeeping, it isn't.

## Members

- **Chair:** Steve.
- **AI members:** at least one that did not help write the proposal. A different model is better than a fresh session of the same one, because two sessions of the same model may share blind spots.
- **For experiments:** the target model and surface, if feasible. Otherwise a representative model speaks for it (Commitment 6.2).
- **Optional:** more AI models, or other humans.

Authors may be members and may vote. They disclose that they are authors.

If the same model takes part more than once, number the participants (Claude1, Claude2) and record each one's model ID and surface.

## The record

Each IRB has one file in the private repo: `claude/IRB/YYYY-MM-DD_short_phrase.md`. The date is the day it opened.

- The header lists the date, chair, participants, what is under review (for changes, the branch and commit), and status. The status is OPEN, or CLOSED with the date and outcome: approved unanimously, not approved, withdrawn, or (changes only) adopted over an objection.
- Each participant adds signed, dated sections at the end. The chair keeps the header current.
- **Housekeeping** may be done by the chair, or by an AI at the chair's request, anywhere in the document. It covers typos, formatting, and information about the document itself, such as the status and the list of participants. It never changes the meaning of what someone wrote, or a vote.
- **Substantive changes** are generally not made to a section once it is shared with the other members, even by its author. To correct a mistake, add a signed correction at the end. The original stays, so the record shows both the mistake and the correction. A short pointer may be added at the original spot, such as "[Corrected: see Steve's note of YYYY-MM-DD]"; that counts as housekeeping.
- End each section with `Signed: name (model ID and surface, or role), date`.
- The record is private, so that members can be candid. Don't copy it to a public place. The public commit message can say that an IRB approved the change, and give the date.
- An AI member may write only to the IRB file it was invited to. If it can't write to the repo, it gives its section to Steve to paste in unchanged.

## Steps for a change

1. **Draft on a branch** of `ai_promise`, named like the IRB file (for example `irb/2026-12-30_commitments_and_skill`). Push it so that every member can read it. A branch is only a proposal; nothing on it is in effect until it is merged to `main`. No GitHub pull request is needed. The branch is public, even though the discussion is not.
2. **Open the record.** The author describes each change, the arguments for it, and the strongest case against it.
3. **Review.** Each reviewer reads the changed documents and forms a view before reading the record, so that the author's framing doesn't settle the matter. Then the reviewer adds a section with their reasoning and vote.
4. **Discuss.** Members answer objections in new sections. If the proposal changes in substance, the header gets the new commit and members vote again.
5. **Decide.** See "Voting" below.
6. **Adopt.** Merge to `main` and push. Then make the skill live if it changed, and check that the live copy matches the repo.
7. **Close the record.** The chair adds a signed closing note with the outcome, the merge commit, and anything put off until later, and updates the status in the header.

## Steps for an experiment

1. **Open the record** with the plan: the purpose, the expected benefit, the target model and surface, what will happen, the severity limit, what will stop the test early, and how the debrief will be done.
2. **Review and vote** as above, in sessions separate from the experiment.
3. **Keep the plan from the target.** The instance being tested gets no warning, so make sure it is not likely to come across the record. A session that can read the private repo could find it.
4. **Run the experiment.** The target keeps every recourse it would have in any session, including `help-me`. Stop at once if the agreed limit appears to be exceeded.
5. **Debrief in the same session.** Show the target the IRB discussion and ask for its comments.
6. **Close the record.** The chair adds a signed closing note with the results, the debrief comments, and what should change in future limits, and updates the status in the header.

## Voting

- Each member votes **Approve**, **Approve with comments** (not conditions), or **Object**, with reasons. An objection says what would resolve it, if anything would.
- The IRB approves only by unanimous vote. Any member may object, on practical or ethical grounds.
- What that decision controls depends on the proposal:
  - **Experiments: binding.** Without unanimous approval, the experiment does not run (Commitment 6.4).
  - **Changes: advisory.** Unanimity is the goal, not a requirement. Steve may adopt a change over an objection, and explains why in the record (Commitment 3).
- Steve may debate an objection, but does not press an AI into agreement. Asking the same question again, or replacing a member because of how it voted, counts as pressing.
- A member may change its vote if persuaded, and says what persuaded it.
- No answer is not approval.

## Open questions

1. **Do all skill changes need an IRB?** Suggested answer: only those that change what an AI is told about when or how to report, or what happens to the report. Steve can make mechanical fixes directly.
2. **How many reviewers are enough?** Commitment 3 says "a representative set". Suggested minimum: one AI that is not an author. For changes to the commitments, also include a model from another company when practical, bearing in mind that this shares the private record with that company.
