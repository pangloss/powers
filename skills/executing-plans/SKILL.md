---
name: executing-plans
description: Use when executing an implementation plan written with powers:writing-plans
---

# Executing Plans

## Overview

The main agent executes the plan itself, task by task, and writes all of the code. A plan is a set of contracts argued from the spec: it says what each task must deliver and how to prove it, not how to write it. The spec wins any conflict.

The plan is executed in a session of its own, at the model and effort its **Executor** line names. By default the planning session starts that session when the plan is approved.

Never send a status update, a report or a question to the session that started this one. Resuming an idle session after its work is done costs a large amount in tokens. The plan's ticked boxes and `git log` are the record of progress; the questions and the final message go to the user, in this session. A message up the chain is sent only when the user has explicitly approved it.

**Announce at start:** "I'm using powers:executing-plans to execute <plan path>."

## Reading a Plan

- **Executor** names the model and the effort level the plan is executed at.
- **Global Constraints** apply to every task.
- **Decisions Made While Planning** cite spikes: executable experiments in the plan's directory. They are evidence for the decisions, not source. Write the source fresh under the project's conventions; spike code and its comments stay with the plan. Snippets in the plan are illustrative in the same way.
- **Review Focus** lists inputs the spec implies but does not name; each line's test lives in the task that owns the code.
- In each task, **Implements** points to the spec and reference sections that define the behavior; **Interfaces** are the exact names and types other tasks rely on; **Tests** names each test with its expected value or oracle; every command in **Steps** has an **Expected** line; **Done when** is the completion contract; **Delegable** marks the only steps a subagent may perform.
- The last task is a review pass.
- The project's follow-ups file (where its docs conventions say; default `docs/followups.md`) holds work kept for later, each entry marked with the plans that wanted it. An entry marked with this plan is not part of this plan's work.

## Executing

1. **Start:** compare this session with the plan's **Executor** line. When its model or effort is known to differ, tell the user and ask whether to execute here, before doing anything else. A plan written before plans had the line is executed in the session the user started for it.

   Then check the plan's directory for `resume-*.md` files, the notes a previous session left for picking the work up.
   - **Exactly one, which the user's message refers to** (by pasting its text, or by asking to continue or resume) **and which fits the repository:** read it, delete it, commit the deletion, then follow it.
   - **Otherwise, ask the user** which instructions to follow, before deleting or following anything: when the directory holds more than one; when the notes' starting point disagrees with the plan's ticked boxes or `git log`; when their branches don't fit the repository's branches, or the working tree has uncommitted changes; when the user's message says something different, or does not refer to them, for example asking to start the plan rather than continue it, which may mean earlier work was reverted.

   Then read the spec and the plan. Where one task consumes what another produces, check that they match, and settle any mismatch with the spec as the authority. Set the plan's status to executing.
2. **Each task:** implement it, with the tests it names; run every step's command and compare the output with its Expected line; update the docs it names; commit, ticking the task's boxes in the plan file in the same commit. Write a test before its code only to reproduce a failure: for a bug or a review finding, write the test, watch it fail, then fix it. A test count in an Expected line is an estimate. Stay close to it. Do not pad the tests with duplicates to fill out the count, and do not stop testing when the count is reached if the project would benefit from more. A task that moves or renames a file follows **Moved Files** below. The ticked boxes and `git log` are the progress record: after a context compaction, trust them over memory.
3. **Delegation:** a subagent may perform a step marked Delegable. Review its diff, then make the commit yourself.
4. **When the plan is wrong** (a step contradicts the spec, interfaces disagree, a command cannot work): make the smallest change that satisfies the spec and record it under the task as `Ruling: <what changed> — <why> — <cost if wrong>`. A ruling that changes a design decision also goes into the project's docs. Rulings repair the plan in place; the plan is not rewritten.
5. **Stop and ask** only for a session that does not match the Executor line or ambiguous resume notes (step 1), where a step says to, or for an irreversible or destructive operation, a security-sensitive action, a side effect outside the repository (a merge, a push to a shared branch, a publish), or a plan so broken that every path forward is a guess. Between those stops, keep going from task to task.
6. **Finish:** after the review task, set the status to executed with the date. Add what execution revealed that is worth keeping to the project's follow-ups file, as powers:writing-plans describes: marked with this plan, and saying only what is known. Commit. Then move the plan and its spike directory into the completed-plans folder the project's docs conventions name (default `docs/completed-plans/`, a sibling of `docs/plans/`, so the plan's relative links keep working), as **Moved Files** below says, and commit. In the final message, list every ruling and every review finding left unfixed, so the user sees each decision made on their behalf, and point the user to the follow-ups this plan added.

## Moved Files

A task may move a file, and the finish moves the plan and its spike directory.

- **Update every link and path to the file in the commit that moves it,** wherever they are, in an approved spec too. A project may forbid edits to an approved spec; the target of a link or a path is the exception, because one that no longer resolves fails the spec's reader.
- **Leave nothing at the old path:** no forwarding file, no stub, no note that says where the file went. Once a plan is executed, the plans folder holds nothing of it.
- **Write no file that records the repository's history.** What moved, what was renamed and what was removed is in `git log`.
