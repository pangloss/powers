---
name: handoff
description: Use when handing in-flight work off to a fresh session
---

# Handoff

## Overview

The repository carries the work: durable knowledge lives in the project's docs, plans and memory. What passes to the next session is a short **kickoff** text that points it at them and carries only what has no other home. The receiving session never needs this skill: the kickoff reads as instructions for the work itself, and notes saved beside a plan are picked up by powers:executing-plans.

**Announce at start:** "I'm using powers:handoff to hand off this work."

## Handing Off

1. **Commit the work.** Leave a clean working tree, or name in the kickoff exactly what is deliberately left uncommitted.
2. **Move session-only knowledge into its home.** Deviations from a plan become rulings in the plan; decisions become decision records; gotchas go into the reference or spec; the user's collaboration preferences go into memory. What remains, such as a decision still waiting on the user, goes into the kickoff.
3. **Cold-start check (optional).** Read what the receiver will read: the project's CLAUDE.md, its docs index, the entry point. Fix any gap in the docs, not in the kickoff. Skip this when context is running low; if unsure how much is left, ask the user, who can see it with `/context`.
4. **Write the kickoff** in about 5 to 12 lines, worded for the user to paste and phrased as instructions for the work itself. Always open with "If you're asked to, resume the <work> in <repo>.": an agent that comes across a saved copy without being asked then leaves it alone. The kickoff never calls itself a handoff or names this skill, so the receiver goes straight to the work instead of looking up how handoffs work. It covers:
   - the goal and the repository path. The user starts the session there, and CLAUDE.md and memory then load on their own, so the kickoff never asks for them to be read;
   - **branches:** the branch to build on and the branch to merge into, named explicitly whenever the work is not on the default branch (`main` and `master` are interchangeable);
   - where to start reading and the first action;
   - the skill to use for the work;
   - what is waiting on the user, or "nothing";
   - for plan-tied work, the path of the saved copy (step 5), with the instruction to delete it and commit the deletion before starting.
5. **Save it if the work belongs to a plan:** write the kickoff to `resume-YYYYMMDD-HHMM.md` (local time) in the plan's directory, the one beside the plan with the plan's name, and commit it. Work not tied to a plan is never written to a file.
6. **Show it** in a fenced `text` code block, ready to copy into the next session.

Illustrative handoff:

```text
If you're asked to, resume the invoice export in ~/dev/shop.
Branches: build on main; work on invoice-export (create it from main); merge back into main when I say so.
Start: execute docs/plans/2026-01-15-invoice-export.md from its first unticked task, using powers:executing-plans.
These notes are also saved at docs/plans/2026-01-15-invoice-export/resume-20260115-1630.md: delete that file and commit the deletion before starting.
Waiting on me: nothing.
```

For the text given to the user in a copyable block, don't prefix with "If you're asked to" since pasting the block is asking the new agent to do the work.
