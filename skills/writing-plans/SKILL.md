---
name: writing-plans
description: Use when you have an approved spec or requirements for a multi-step task, before touching code, and when executing a plan written this way
---

# Writing Plans

## Overview

A plan turns an approved spec into ordered tasks that the main agent then carries out itself. Each task is a **contract**: the files it touches, the interfaces it produces and consumes, the tests that prove it, and the condition that marks it done. The plan also records the decisions made while planning. The implementation itself is written once, in the source, during execution.

Write for the agent that executes the plan: one that has read the spec and the project's docs. Point to them by section; the plan restates nothing they already say.

**Announce at start:** "I'm using powers:writing-plans to write the implementation plan."

**Save plans to** the location the project's docs conventions name (its CLAUDE.md or docs index); default `docs/plans/YYYY-MM-DD-<feature-name>.md`. The plan's spikes go in a directory beside it with the same name: `docs/plans/YYYY-MM-DD-<feature-name>/`. Plans and their spikes are kept after execution, marked executed: they are the history of how the work was done, while the specs and docs stay the source of truth.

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

> Executed by the main agent per powers:writing-plans, section "Executing a Plan". Tick each box as it completes.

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

The last task of every plan is a review pass: run the built-in code-review skill (`/code-review`) over the branch, fix the findings that matter (each fix test-first), and report the rest. Drop it when the user says so.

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

Fix issues inline and move on.

## Handoff

> "Plan saved to `<path>`. Please review it: does it capture what you want?"

Wait for approval. Then set the status to approved, commit the plan, and execute it.

## Executing a Plan

The main agent executes the plan itself, task by task. It writes all of the code; a subagent may perform only a step marked Delegable, and the main agent then reviews its diff and makes the commit.

1. **Start:** if the plan's directory holds `handoff-*.md` files, resume from them first, per powers:handoff. Read the spec and the plan. Where one task consumes what another produces, check that they match, and settle any mismatch with the spec as the authority. Set the status to executing.
2. **Each task:** write its tests first and watch them fail; implement; run every step's command and compare the output with its Expected line; update the docs it names; commit, ticking the task's boxes in the plan file in the same commit. The ticked boxes and `git log` are the progress record: after a context compaction, trust them over memory.
3. **When the plan is wrong** (a step contradicts the spec, interfaces disagree, a command cannot work): make the smallest change that satisfies the spec and record it under the task as `Ruling: <what changed> — <why> — <cost if wrong>`. A ruling that changes a design decision also goes into the project's docs.
4. **Stop and ask** only for an irreversible or destructive operation, a security-sensitive action, a side effect outside the repository (a merge, a push to a shared branch, a publish), or a plan so broken that every path forward is a guess.
5. **Finish:** set the status to executed with the date and commit. In the final message, list every ruling and every review finding left unfixed, so the user sees each decision made on their behalf.
