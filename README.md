# Powers

A four-skill Claude Code plugin for turning ideas into approved designs and designs into executed plans, plus a check on every dependency it adds. Forked from [superpowers](https://github.com/obra/superpowers) 6.4.1 by Jesse Vincent; the first commit is the unmodified upstream import, so `git log -p` shows every change against it.

| Skill | Use |
| --- | --- |
| `powers:brainstorming` | Turn an idea into an approved design, through the spike, bounded or architectural path. |
| `powers:writing-plans` | Turn an approved spec into a plan of task contracts. |
| `powers:executing-plans` | Execute such a plan, with the main agent writing the code. |
| `powers:dependency-vetting` | Verify a package or tool is authentic, by following the link from its upstream project to the install command, before adding or recommending it. |

## Why it differs from superpowers

- **The main agent does the work.** Superpowers hands each task to a fresh subagent. Here the main agent, which holds the context and answers for what lands, writes the code. A subagent may perform only a plan step marked Delegable, and the main agent reviews its diff and makes the commit.
- **Plans are contracts, not code.** A task lists its files, interfaces, tests with expected values or oracles, and done criteria. Code appears only as a spike, an executable experiment the planner ran to settle a risky decision, kept in a directory beside the plan and cited by it, or as a snippet that explains a nuance. A spec has a spike only when a decision in it cannot be made otherwise and the user approves one. Full source in a plan would be a second, never-run copy of the implementation. Comments in spike and snippet code stay with the plan.
- **Tests come with the code, not before it.** Superpowers writes every test first and watches it fail. Here a test is written first only to reproduce a failure before its fix; in ordinary development the tests are written with the code they prove.
- **A small execution skill.** Without per-task subagents and verbatim code, `executing-plans` is short: how to read a plan, then how to carry it out. `writing-plans` tells the planner only what it needs to know about execution, so neither skill loads text the other's reader does not use.
- **Each phase has a session of its own.** A spec is thorough enough that the plan can be written from it in a new session, and a plan names the model and effort of the session that executes it. When a spec is approved, `brainstorming` starts a new session to write the plan; when a plan is approved, `writing-plans` starts another, at the plan's model and effort, to execute it. Each phase begins with a clean context, and what it needs is in the documents, not in a conversation. A session that was started never sends a status update or a question to the session that started it, and no brief asks for one: resuming an idle session after its work is done costs a large amount in tokens, so a message up the chain needs the user's explicit approval. The user may keep either step in the current session.
- **Docs hold WHAT, WHY and WHERE; code holds HOW.** Specs and plans go where the project's docs conventions say (defaults `docs/specs/` and `docs/plans/`). After execution, plans move with their spikes to `docs/completed-plans/`, as history. Links to a moved file are updated where they are, in an approved spec too, and nothing is left at the old path: git records the move.
- **One follow-ups file.** Work that planning or execution turns up and does not do goes into the project's `docs/followups.md`, each entry marked with the plans that wanted it and saying only what is known, so that good ideas are not lost. An entry has no set structure, and is removed when later work adopts it.
- **Less is loaded.** There is no SessionStart hook. `claude plugin details` puts the plugin's always-on cost at about 95 tokens per session, against about 700 for superpowers. Debugging, verification, worktrees and finishing branches are left to the model.

## Changes from upstream

- `brainstorming`: hands off to `powers:writing-plans`, by default in a new session; puts specs where the project's docs conventions say; drops the unused spec-reviewer prompt. The visual companion is rebranded and no longer embeds a remote logo image, which, unless telemetry was disabled, sent the plugin version to primeradiant.com whenever a companion page loaded.
- `writing-plans`: rewritten as above; the plan-reviewer prompt is dropped.
- `executing-plans`: rewritten from scratch for the main agent; upstream's subagent-driven development is gone.
- `dependency-vetting`: copied unchanged from [SuperMatt](https://github.com/svyatov/supermatt) 0.20.1 by Leonid Svyatov and Matt Pocock (MIT), without its OpenAI agent metadata.
- Not carried over: superpowers' other 13 skills, its hooks and its packaging for other tools.

## Install

```bash
ln -s ~/dev/powers ~/.claude/skills/powers
```

New sessions load it as `powers@skills-dir`; `/reload-plugins` loads it into a running session. Edits to the repo take effect in the next session.

Then remove superpowers, so the two don't both fire:

```bash
claude plugin uninstall superpowers@claude-plugins-official
```

And add one line to `~/.claude/CLAUDE.md`, which stands in for superpowers' session-start hook:

```markdown
For new features, projects or design work, start with powers:brainstorming.
```

## License

MIT; see [LICENSE](LICENSE). Jesse Vincent's original notice is retained, and SuperMatt's for `dependency-vetting`.
