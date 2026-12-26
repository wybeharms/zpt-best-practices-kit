# Product setup behavior

Read only the section for the exact product and working surface. Product behavior changes, so verify current official documentation before making a high-impact or uncertain recommendation.

## First identify the surface

Do not use “Claude” or “ChatGPT” as the complete answer. Distinguish:

- Claude Code running locally.
- Claude Cowork with a selected local folder.
- Codex running locally in a desktop app, terminal, or editor.
- Codex running in a cloud environment.
- ChatGPT Work using attached sources or account files.
- Another folder-based agent.

## Universal verification checklist

Before judging instruction placement, identify as many items as the surface can prove:

| Item | Evidence to capture |
|---|---|
| Exact surface | Product and mode, not brand alone |
| Working folder | Resolved current path or attached source |
| Project root | Detected root, or `none detected` |
| Access boundary | Allowed read and write locations |
| Effective global source | Exact file, interface setting, managed policy, or unverified |
| Local instruction chain | Exact paths and order, or unverified |
| Skill sources | Actual locations or account sources |
| Network and connectors | Available, restricted, or not checked |

Folder access means the agent can open files within an allowed boundary. It does not mean every file enters the context window automatically.

An instruction file can exist without loading. Verify the effective source in a fresh session whenever possible.

## Claude Code local

Current normal instruction layers:

- Managed policy instructions, when present, load at the organization level before user and project instructions.
- User instructions: `CLAUDE.md` in the active Claude configuration directory, default `~/.claude/CLAUDE.md`.
- Project instructions: `CLAUDE.md` or `.claude/CLAUDE.md` in the project.
- Private project instructions: `CLAUDE.local.md` when appropriate.
- Scoped rules: `.claude/rules/*.md`.

At launch, Claude Code loads `CLAUDE.md` and `CLAUDE.local.md` files from the current working directory and every ancestor directory. Opening Claude Code deeper inside a folder therefore normally keeps ancestor instructions. Instructions in child directories load on demand when Claude works with files there.

Recent versions of Claude Code read `AGENTS.md` by themselves, but only when there is no `CLAUDE.md` in the working directory or above it. When both exist, Claude reads only `CLAUDE.md`, so put an `@AGENTS.md` import in the `CLAUDE.md` next to it. Older versions read `CLAUDE.md` only. A symlink also works, but on Windows it can arrive as a plain text file, so prefer the import.

Run `/memory` in a fresh session to verify exact loaded instruction paths. Use `/context` to inspect context usage.

Applicable user and ancestor instruction files consume startup context; child instructions and scoped rules may load on demand. Instructions are context, not hard policy. Concise, specific instructions work better. Anthropic currently recommends targeting fewer than 200 lines per `CLAUDE.md`; treat that as a diagnostic signal, not an automatic failure.

Current skill locations include:

- Personal: `skills/<name>/SKILL.md` inside the active Claude configuration directory, default `~/.claude/skills/<name>/SKILL.md`.
- Project: `.claude/skills/<name>/SKILL.md`.
- Plugin: namespaced inside the plugin.
- Managed enterprise sources when present.

Current same-name precedence across ordinary levels is enterprise, then personal, then project. Plugin skills use a namespace and do not collide with ordinary names. Nested skills can appear with directory-qualified names. Inventory actual sources before describing a conflict.

Access outside the starting folder depends on permissions, added directories, and the current execution mode. Never claim that every other folder is invisible without checking.

## Codex local

Current normal global instruction behavior:

- Codex home defaults to `~/.codex` unless `CODEX_HOME` changes it.
- Codex reads the first non-empty global source: `AGENTS.override.md` when present, otherwise `AGENTS.md`.
- A non-empty global override replaces the base global file for that run. Durable instructions should not be split across an active override and an ignored base file.

Current project discovery:

- With a detected project root, normally the Git root, Codex walks from that root down to the current working directory.
- In each directory, Codex uses at most one instruction file, checking an override before the normal file and configured fallback names.
- Without a detected project root, Codex checks only the current directory for project instructions.
- Files closer to the current working directory appear later and take precedence when guidance conflicts.
- The combined project instruction budget defaults to 32 KiB.

Opening Codex deeper therefore preserves root instructions only when Codex detects the intended project root. For a plain non-project folder, opening deeper can lose the higher instruction file. The safe practice is to open at the intended project root and verify the chain.

Current local skill sources include repository `.agents/skills` directories from the current working directory up to the repository root, `$HOME/.agents/skills`, administrative sources, system skills, and installed plugins. Two skills with the same name can both appear. Show actual source paths instead of assuming one silently wins.

Access and write permission depend on the active sandbox and approval profile. Report observed boundaries.

## Claude Cowork

Cowork is not the same configuration surface as Claude Code.

- Global instructions are edited in **Settings > Cowork**.
- Folder instructions add local context when a local folder is selected in the desktop app.
- Local file access is limited to folders connected to the session.
- Approval mode, connected tools, plugins, and organization policy can change what actions are available.

Do not assume that `~/.claude/CLAUDE.md`, local Claude Code skills, or Claude Code auto-memory define a Cowork session. Inspect the Cowork interface evidence available to the person and label anything not independently verifiable.

For scheduled work, inspect the exact task. Current Cowork behavior distinguishes remote tasks using account files or connectors from tasks requiring local files or apps. Never infer whether the computer must be awake without checking the task's resource boundary and current product documentation.

## ChatGPT Work and Codex cloud

ChatGPT Work can use attached sources, supported account or project context, skills, and plugins. That is not automatically a mounted Codex working directory with a local `AGENTS.md` chain.

Codex cloud can receive repository context and instructions, but its accessible files, root, network, and secrets depend on the configured environment.

For either surface:

- Identify the attached project, repository, or source boundary.
- Ask the surface to report effective instructions and available skills when possible.
- Do not infer local skill paths from a skill appearing in the interface.
- Do not recommend a local global file unless a local Codex environment is actually in scope.

## Other folder-based agents

Do not guess from familiar filenames. Ask the agent or product to expose:

- Current root or mounted folder.
- Automatically loaded instruction sources and order.
- Allowed read and write paths.
- Skill or reusable-workflow sources.
- A way to verify the setup in a fresh session.

If the product cannot expose those details, keep recommendations at the visible folder level and mark inheritance or global behavior unverified.

## Official maintenance links

- [Claude Code instruction behavior](https://code.claude.com/docs/en/memory)
- [Claude Code skill behavior](https://code.claude.com/docs/en/slash-commands)
- [Cowork setup and instructions](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork)
- [Cowork scheduled-task behavior](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork)
- [Codex instruction behavior](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- [ChatGPT and Codex skill behavior](https://learn.chatgpt.com/docs/build-skills)
- [Codex approvals and security](https://learn.chatgpt.com/docs/agent-approvals-security)
