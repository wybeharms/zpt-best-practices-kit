# Folder instructions starter

Use the product-correct instruction surface at a deliberate project or umbrella root:

- Claude Code: `CLAUDE.md` or `.claude/CLAUDE.md`.
- Codex: normally `AGENTS.md` at the detected project root, or in the current working folder when no project root is detected.
- Cowork: folder instructions associated with the selected local folder.
- Another product: only a verified equivalent.

Keep cross-folder identity, language, communication, and safety preferences in the product-wide layer. Show the filled proposal before writing.

```markdown
# {{folder-name}}

## Purpose

{{What this folder supports and who relies on it.}}

## Useful outputs

- {{A concrete result the agent should produce well.}}

## How the agent works here

- {{Folder-specific workflow or review requirement.}}
- Use relative paths for references within this folder when practical.

## System map

| Folder or file | Purpose | Source of truth |
|---|---|---|
| `{{path}}` | {{what-belongs-here}} | {{yes-no-or-pointer}} |

## Context

{{Stable project, organization, collaborator, or audience context that cannot be inferred cheaply.}}

## Rules and boundaries

- Always: {{folder-specific-rule}}
- Never: {{folder-specific-boundary}}

## Maintenance

- Owner: {{person-or-role}}
- Review trigger: {{major-change, recurring-cadence, or none-needed}}
```

Delete any section that does not improve the work. Do not fill the file with a complete directory listing, generic advice, or facts the agent can derive quickly.
