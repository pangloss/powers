---
name: handoff
description: Use when handing in-flight work off to a fresh session, or when resuming from a handoff
---

# Handoff

## Overview

The repository is the handoff. Durable knowledge lives in the project's docs, plans and memory; the handoff itself is a short **kickoff** text that points the next session at them and carries only what has no other home.

**Announce at start:** "I'm using powers:handoff to hand off this work." When resuming: "I'm using powers:handoff to resume from a handoff."

## Handing Off

1. **Commit the work.** Leave a clean working tree, or name in the kickoff exactly what is deliberately left uncommitted.
2. **Move session-only knowledge into its home.** Deviations from a plan become rulings in the plan; decisions become decision records; gotchas go into the reference or spec; the user's collaboration preferences go into memory. What remains, such as a decision still waiting on the user, goes into the kickoff.
3. **Cold-start check (optional).** Read what the receiver will read: the project's CLAUDE.md, its docs index, the entry point. Fix any gap in the docs, not in the kickoff. Skip this when context is running low; if unsure how much is left, ask the user, who can see it with `/context`.
4. **Write the kickoff** in about 5 to 12 lines, worded for the user to paste:
   - the goal and the repository path. The user starts the session there, and CLAUDE.md and memory then load on their own, so the kickoff never asks for them to be read;
   - **branches:** the branch to build on and the branch to merge into, named explicitly whenever the work is not on the default branch (`main` and `master` are interchangeable);
   - where to start reading and the first action;
   - the skill to use;
   - what is waiting on the user, or "nothing";
   - for a plan-tied handoff, the handoff file's path, with the instruction to read it, delete it and commit the deletion.
5. **Save it if the work belongs to a plan:** write the kickoff to `handoff-YYYYMMDD-HHMM.md` (local time) in the plan's directory, the one beside the plan with the plan's name, and commit it. A handoff not tied to a plan is never written to a file.
6. **Show it** in a fenced `text` code block, ready to copy into the next session.

Illustrative kickoff:

```text
Continue the billing service in ~/dev/shop.
Branches: build on main; work on invoice-export (create it from main); merge back into main when I say so.
Start: execute docs/plans/2026-01-15-invoice-export.md from its first unticked task, using powers:executing-plans.
This handoff is saved at docs/plans/2026-01-15-invoice-export/handoff-20260115-1630.md: read it, delete it and commit the deletion.
Waiting on me: nothing.
```

## Resuming

A session that receives a kickoff, or is about to execute a plan, checks the plan's directory for `handoff-*.md` files.

- **Exactly one, which the user's message refers to (by pasting its kickoff, or by asking to continue or resume) and which is consistent with the repository:** read it, delete it, commit the deletion, then follow it.
- **Ambiguous:** ask the user which instructions to follow before deleting or following anything. A handoff is ambiguous when:
  - the plan's directory holds more than one;
  - its starting point disagrees with the plan's ticked boxes or `git log`;
  - its branches don't fit the repository's branches, or the working tree has uncommitted changes;
  - the user's own message says something different;
  - the user's message does not refer to it, for example asking to start the plan rather than continue it: the user may have reverted earlier work.
