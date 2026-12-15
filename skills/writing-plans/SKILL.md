---
name: writing-plans
description: Use when you have an approved spec or requirements for a multi-step task, before touching code
---

# Writing Plans

## Overview

A plan turns an approved spec into ordered tasks that the main agent then carries out itself. Each task is a **contract**: the files it touches, the interfaces it produces and consumes, the tests that prove it, and the condition that marks it done. The plan also records the decisions made while planning. The implementation itself is written once, in the source, during execution.

Write for the agent that executes the plan: one that has read the spec and the project's docs. Point to them by section; the plan restates nothing they already say. That agent works in a new session, so nothing said while planning reaches it unless the plan or the spec records it.

**Announce at start:** "I'm using powers:writing-plans to write the implementation plan."

**Save plans to** the location the project's docs conventions name (its CLAUDE.md or docs index); default `docs/plans/YYYY-MM-DD-<feature-name>.md`. The plan's spikes go in a directory beside it with the same name: `docs/plans/YYYY-MM-DD-<feature-name>/`. After execution, a plan and its spikes move to `docs/completed-plans/`, a sibling folder, and stay there as the history of how the work was done, while the specs and docs stay the source of truth. The plans folder holds only plans still to execute: nothing of an executed plan stays in it, and no file is left to say where one went.

## Where the Plan Is Written

By default the plan is written in a new session, which powers:brainstorming starts when the spec is approved. That session has the spec and the project's docs, and none of the conversation that produced them. Read the spec in full, and the docs and code it points to, before anything else. Where the spec does not settle something the plan needs, ask the user; don't guess. Record the answer where the project's docs conventions put a design decision, so that the executing session has it too.

Never send a status update, a report or a question to the session that started this one. Resuming an idle session after its work is done costs a large amount in tokens. The questions and the request for review go to the user, in this session. A message up the chain is sent only when the user has explicitly approved it.

## Scope Check

If the spec covers several independent subsystems, it should have been split during brainstorming. If it wasn't, propose one plan per subsystem. Each plan produces working, testable software on its own.

## File Structure

Before defining tasks, map the files to create or modify and what each one is responsible for. This locks in the decomposition:

- Units with clear boundaries and well-defined interfaces; one responsibility per file.
- Smaller, focused files over large ones that do too much.
- Files that change together live together: split by responsibility, not by technical layer.
- In existing codebases, follow established patterns.

## Task Right-Sizing

A task is the smallest unit that carries its own test cycle and is worth reviewing on its own. Fold setup, configuration and documentation steps into the task whose deliverable needs them. Split only where a reviewer could reject one task while approving its neighbor. Each task ends with an independently testable deliverable.

## Code in a Plan

A plan carries code in exactly two forms, each under its label:

- **Spike.** When a decision carries technical risk (will this library handle the case, which approach is fast enough, does the API behave as documented), the planner writes an experiment, runs it, and only then commits the plan to an approach. Each spike is one executable file in the plan's spike directory: a shebang, the executable bit, its dependencies declared inline (for Python, PEP 723 metadata run by `uv run --script`), and its inputs passed as arguments. It runs with one command and prints what it showed. The plan cites each spike by path and command, with the result of the planner's own run and the decision it settled; the spike's code stays in its file. A decision that outlives the plan also goes into the project's docs. Spikes are the planner's work. A spec has one only by exception, with the user's approval (powers:brainstorming); it is then already in the plan's directory, and the plan cites it as it cites its own.
- **Snippet.** When a few lines of code explain a nuance better than prose: a boundary condition, an awkward call sequence, the shape of a tricky structure. Inline it in the plan, marked illustrative.

Interface signatures are the only other code-like text in the plan. Implementation and test code are written during execution, in the source. Spike and snippet code may carry comments; source written from them follows the project's own conventions, so their comments stay with the plan. Exclude spike directories from the project's source checks (linters, type checkers, comment scans).

## Plan Document Header

Every plan starts with:

```markdown
# [Feature Name] Implementation Plan

> Executed by the main agent per powers:executing-plans, in a session of its own. Tick each box as it completes.

**Status:** draft | approved | executing | executed YYYY-MM-DD
**Executor:** [the model and the effort level of the session that executes the plan: those the project's conventions name; where they name none, those the difficulty of the work calls for]
**Goal:** [one sentence]
**Spec:** [path; the plan argues from it, and the spec wins any conflict]
**Architecture:** [2-3 sentences]
**Tech Stack:** [key technologies and libraries]

## Global Constraints

[Project-wide requirements: version floors, dependency limits, conventions, tolerances. One line each, exact values copied verbatim from the spec or project docs. Every task implicitly includes them.]

## Decisions Made While Planning

[One entry per spike: the question, the spike's path and the command that runs it, what the planner's run showed, the decision, and the doc it was recorded in, if any. "None" if no decision needed a spike.]

## Review Focus

[The five input classes or failure modes the spec implies but no task's tests exercise that are most likely to bite a person using this software: one line each, naming the input or condition and the behavior a reasonable person would expect, most likely first. The spec's silence on an input is not permission for that input to break the program. For each line, add the test that pins it to the task that owns the code.]

---
```

## Task Structure

````markdown
### Task N: [Component Name]

**Implements:** [spec and reference sections, as links]

**Files:**
- Create: `exact/path/to/file.py`
- Modify: `exact/path/to/existing.py`
- Test: `tests/exact/path/to/test_file.py`

**Interfaces:**
- Consumes: [exact names and signatures from earlier tasks]
- Produces: [exact names, parameter and return types that later tasks rely on]

**Tests:**
- `test_name`: [behavior], expecting [concrete value, or the oracle that supplies it: a fixture, a reference row, a property]

**Steps:**
- [ ] Implement, with the tests above, until `<command>` passes. Expected: [N passed]
- [ ] Run `<lint, type check or other verification>`. Expected: [clean]
- [ ] Update docs: [which docs, what changes]
- [ ] Commit: `<message>`

**Done when:** [checkable criteria]

**Delegable:** [optional: a step that is mechanical and fully specified]
````

Tests are written with the code they prove, in whatever order suits the work: a plan has no step that writes a task's tests first and watches them fail. The one exception is a fix for a failure. Its first step is the test that reproduces the failure, with `Expected: fail, because [reason]`, and the fix follows.

A test count in an Expected line is an estimate for the executor to stay close to, not a quota. Name each test for a behavior no other named test asserts: a count never justifies a test that repeats another's assertions, and reaching it never ends the testing that the work needs.

The last task of every plan is a review pass: run the built-in code-review skill (`/code-review`) over the branch, fix the findings that matter (each with a test that reproduces the failure before its fix), and report the rest. The fixes go in a single commit; a finding gets a commit of its own only when its fix is extensive work. Drop the review pass when the user says so.

## Follow-Ups

Follow-ups keep good ideas from being lost: work that planning or execution turns up and this plan will not do. The user reads them to choose what comes next. They go in one file for the whole project, where its docs conventions say; default `docs/followups.md`.

- **Add an entry when there is something to keep:** a candidate next step, a gap, an open question, something to report elsewhere. Planning that turns up nothing adds nothing.
- **Say what is known, and no more.** Capture the details someone picking the work up would need. Don't invent or elaborate to fill an entry out: one line is enough when one line is all there is. There is no set structure.
- **Mark each entry with the plan that wanted it.** When the file already holds the same work, add this plan's points and its name to that entry; don't write a second one.
- **Fit the file:** follow the headings and conventions it already has.
- **An adopted entry is removed.** When later work adopts an entry, the adopting session carries its details into the design and removes it, as powers:brainstorming describes. So is an entry that is done.

## Contract Check

A task can be executed without guessing what done means. These are plan failures:

- "TBD", "TODO", "fill in later"
- an **Executor** line that lacks the model or the effort level
- "add appropriate error handling" or "handle edge cases" without naming the cases and the expected behavior
- "write tests for the above" without named tests and expected values
- "similar to Task N": restate the contract, because execution may resume mid-plan after compaction
- a test with no concrete expected value and no named oracle
- an interface consumed but never produced
- implementation code in the plan, or spike code inlined instead of kept in the spike directory
- a spike cited but never run, or a recorded result that is not the output of the planner's run

## Self-Review

After writing the plan, check it against the spec:

1. **Spec coverage:** every requirement maps to a task. Add a task for any that doesn't.
2. **Contract check:** none of the failures above.
3. **Interface consistency:** every Consumes matches a Produces exactly, in name and type.
4. **Review Focus:** the five uncovered input classes are listed, each with its test added to the owning task.
5. **Spikes:** every cited spike exists in the spike directory, runs with its recorded command, and prints the recorded result.
6. **Follow-ups:** each one added is in the project's follow-ups file, marked with this plan, and says only what is known.

Fix issues inline and move on.

## Handoff

> "Plan saved to `<path>`. Please review it: does it capture what you want?"

Wait for approval. Then set the status to approved and commit the plan.

By default the plan is executed in a new session, not in this one:

- Start it with the harness's tool for starting a session, where it has one (in the Claude desktop app, `start_session`): with a fresh context, not a fork of this conversation, at the model and effort of the plan's **Executor** line.
- The brief names the plan's path, the branch that holds it and powers:executing-plans, and no more. A brief that has to explain the plan shows a gap in the plan: close the gap in the plan, and commit.
- The brief never asks the new session to report back, to send status updates or to put its questions to this session. Resuming an idle session after its work is done costs a large amount in tokens. The new session speaks to the user, in its own conversation; a message up the chain, to this session, needs the user's explicit approval. A note that the harness delivers by itself when the new session ends a turn is not a request: do no work on it.
- Where the harness has no such tool, or cannot set the session's model or effort, give the user the brief to paste into a new session, with the model and effort to start it at.
- Then tell the user where the plan is being executed, and stop: this session's work is done.

Execute the plan in this session, with powers:executing-plans, only when the user says to execute it here.

## How the Plan Will Be Executed

The main agent executes the plan with powers:executing-plans. Write for that:

- It runs in a new session, at the model and effort the plan names, and knows only the spec, the plan and the project's docs: whatever it must know is written in one of them.
- It works through the tasks in order, comparing each command's output with its Expected line, so every command needs one.
- Ticked boxes and one commit per task are its progress record, so steps are checkboxes and every task ends in a commit.
- Where the plan turns out wrong, it records a ruling and keeps going: the plan need not foresee everything, but it must say what done means.
- It hands a step to a subagent only when the step is marked Delegable, so mark the steps that are mechanical and fully specified.
- It stops only for destructive, security-sensitive or out-of-repository actions, or where a step says to ask, so mark any step that needs the user's go-ahead.
- It writes source fresh and leaves spike code and its comments with the plan, which is why spikes are cited, not inlined.
