---
name: writing-plans
description: Use when you have an approved spec or requirements for a multi-step task, before touching code
---

# Writing Plans

## Overview

A plan turns an approved spec into ordered tasks that the main agent then carries out itself. Each task is a **contract**: the files it touches, the interfaces it produces and consumes, the tests that prove it, and the condition that marks it done. The plan also records the decisions made while planning. The implementation itself is written once, in the source, during execution.

Write for the agent that executes the plan: one that has read the spec and the project's docs. Point to them by section; the plan restates nothing they already say.

**Announce at start:** "I'm using powers:writing-plans to write the implementation plan."

**Save plans to** the location the project's docs conventions name (its CLAUDE.md or docs index); default `docs/plans/YYYY-MM-DD-<feature-name>.md`. The plan's spikes go in a directory beside it with the same name: `docs/plans/YYYY-MM-DD-<feature-name>/`. After execution, a plan and its spikes move to `docs/completed-plans/`, a sibling folder, and stay there as the history of how the work was done, while the specs and docs stay the source of truth.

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

- **Spike.** When a decision carries technical risk (will this library handle the case, which approach is fast enough, does the API behave as documented), the planner writes an experiment, runs it, and only then commits the plan to an approach. Each spike is one executable file in the plan's spike directory: a shebang, the executable bit, its dependencies declared inline (for Python, PEP 723 metadata run by `uv run --script`), and its inputs passed as arguments. It runs with one command and prints what it showed. The plan cites each spike by path and command, with the result of the planner's own run and the decision it settled; the spike's code stays in its file. A decision that outlives the plan also goes into the project's docs.
- **Snippet.** When a few lines of code explain a nuance better than prose: a boundary condition, an awkward call sequence, the shape of a tricky structure. Inline it in the plan, marked illustrative.

Interface signatures are the only other code-like text in the plan. Implementation and test code are written during execution, in the source. Spike and snippet code may carry comments; source written from them follows the project's own conventions, so their comments stay with the plan. Exclude spike directories from the project's source checks (linters, type checkers, comment scans).

## Plan Document Header

Every plan starts with:

```markdown
# [Feature Name] Implementation Plan

> Executed by the main agent per powers:executing-plans. Tick each box as it completes.

**Status:** draft | approved | executing | executed YYYY-MM-DD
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

**Tests first:**
- `test_name`: [behavior], expecting [concrete value, or the oracle that supplies it: a fixture, a reference row, a property]

**Steps:**
- [ ] Write the tests above; run `<command>`. Expected: fail, because [reason]
- [ ] Implement until `<command>` passes. Expected: [N passed]
- [ ] Run `<lint, type check or other verification>`. Expected: [clean]
- [ ] Update docs: [which docs, what changes]
- [ ] Commit: `<message>`

**Done when:** [checkable criteria]

**Delegable:** [optional: a step that is mechanical and fully specified]
````

The last task of every plan is a review pass: run the built-in code-review skill (`/code-review`) over the branch, fix the findings that matter (each fix test-first), and report the rest. The fixes go in a single commit; a finding gets a commit of its own only when its fix is extensive work. Drop the review pass when the user says so.

## Follow-Ups

When planning makes the next work clear, write `followups.md` in the plan's directory: the candidate next steps, for the user to read and choose from. A new planning session may start from the option they pick. Skip the file when the next work isn't clear yet.

- **One step out.** Each option is work that could start right after this plan; say nothing about the steps after it.
- **Short.** With more than one option, open with a TL;DR that names each in one line.
- **Per option:** why it is a good next step given what this plan sets up, the open points this plan leaves for it, and what to read first. Optionally, **This enables**: one or two high-level features, nothing more.
- **Not deferred work.** Ideas nobody has thought through yet belong in the project's list of deferred work, not here.
- **Adopted options leave every file.** Several plans may suggest the same next work. When later work adopts it, the adopting session takes in each file's perspective on it, then removes the option from every file that suggests it, as powers:brainstorming describes; a file is deleted once no options remain.

Illustrative shape:

```markdown
# Follow-ups: <plan name>

**TL;DR**
- **A. <name>:** <one line>
- **B. <name>:** <one line>

## A. <name>

**Why:** <what this plan sets up that makes it a good next step>

**Open points this plan leaves:**
- <point>

**Read first:** <spec, ADR and doc sections>

**This enables:**
- <high-level feature>
```

## Contract Check

A task can be executed without guessing what done means. These are plan failures:

- "TBD", "TODO", "fill in later"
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
6. **Follow-ups:** if written, every option is one step out, and a TL;DR leads when there is more than one.

Fix issues inline and move on.

## Handoff

> "Plan saved to `<path>`. Please review it: does it capture what you want?"

Wait for approval. Then set the status to approved, commit the plan, and execute it with powers:executing-plans.

## How the Plan Will Be Executed

The main agent executes the plan with powers:executing-plans. Write for that:

- It works through the tasks in order, test-first, comparing each command's output with its Expected line, so every command needs one.
- Ticked boxes and one commit per task are its progress record, so steps are checkboxes and every task ends in a commit.
- Where the plan turns out wrong, it records a ruling and keeps going: the plan need not foresee everything, but it must say what done means.
- It hands a step to a subagent only when the step is marked Delegable, so mark the steps that are mechanical and fully specified.
- It stops only for destructive, security-sensitive or out-of-repository actions, or where a step says to ask, so mark any step that needs the user's go-ahead.
- It writes source fresh and leaves spike code and its comments with the plan, which is why spikes are cited, not inlined.
