# Product-wide instructions starter

Use this content only after `references/product-setup-behavior.md` identifies the correct surface:

- Claude Code normally uses `CLAUDE.md` in the active Claude configuration directory, default `~/.claude/CLAUDE.md`.
- Codex normally uses `AGENTS.md` in `CODEX_HOME`, after checking `AGENTS.override.md`.
- Cowork uses **Settings > Cowork > Global instructions**.
- Another product needs its own verified instruction surface.

Show the filled proposal before writing or pasting it. Remove every unused section and placeholder. A short operating manual is the target.

```markdown
# Product-wide agent instructions

These instructions apply across the work available to this product. Instructions for a particular folder add local context and exceptions.

## Person and language

- Name: {{person-name}}
- Stable role or responsibilities: {{short-description}}
- Preferred conversation language: {{language}}
- Preferred language for saved files: {{language}}
- Other languages used when relevant: {{optional}}

## Communication

- {{stable answer-length, tone, or format preference}}
- Explain unfamiliar terms in plain language before using them.
- Adapt explanation depth to the task and stated experience.

## Changes and approvals

- Show a short plan before multi-step file changes.
- Treat folder-inspection permission as read-only access.
- Confirm irreversible actions and actions affecting other people or external systems.
- Keep credentials and secrets out of ordinary files.

## Stable file conventions

- {{only conventions that should apply across folders}}

## Computer or account map

| Location or source | Purpose | Private or shared | Sync | Backup or version history |
|---|---|---|---|---|
| `{{confirmed-location}}` | {{purpose}} | {{boundary}} | {{service-or-none}} | {{protection-or-unverified}} |

## Privacy and sharing boundaries

- {{information or locations requiring extra care}}
- {{material that must never be stored or shared}}

## Product roles

- {{optional stable division of work between products}}

## Sources of truth and maintenance

- {{durable file or system that defines current state}}
- Update this map after a major structural change.
- Verify product behavior against current official guidance before changing setup rules.
```

Do not include client-specific rules, temporary task status, session history, passwords, secrets, or unresolved placeholders.
