# Implementation safety

Read this file before any approved build or improvement. Read-only assessment does not authorize changes.

## Approval contract

Before each write batch, show:

- Exact paths affected.
- Which files or folders will be created, edited, copied, moved, archived, or removed.
- A short content preview for every instruction file.
- The expected result.
- The recovery method.

Computer-wide or account-wide instructions receive a separate approval line because they affect unrelated work.

Approval for one item does not authorize later items. A vague “make it better” request authorizes investigation and a proposal, not an unbounded rewrite.

## Recovery before change

Identify the real protection already present:

- **Sync:** another service mirrors current state. Sync can also mirror a mistake or deletion.
- **Backup:** a separate recoverable copy exists.
- **Version history:** earlier states can be restored.
- **Git:** tracked changes can be reviewed and restored when commits exist.

Use the simplest adequate recovery step. A non-technical folder may need a dated copy. A Git repository normally needs a clean reviewed commit before structural work. A cloud folder may also have version history, but confirm it instead of assuming.

## Existing and shared work

- Never overwrite an existing file without showing the exact edit.
- Never restructure a shared folder without confirming who else relies on it.
- Preserve deliberate external taxonomies.
- Consolidate by copying into the proposed structure first.
- Verify paths, file counts, and representative contents.
- Archive originals only after the new copy is confirmed.
- Delete only with separate explicit approval and a precise target.

## Global instructions

- Resolve the product's effective global or account-wide source before proposing content.
- Inspect overrides and managed settings.
- Keep only durable cross-folder information.
- Keep project details, temporary state, and secrets out.
- When two products are in use, align shared facts while preserving genuine product-specific differences.
- Never claim success until a fresh session confirms the effective source.

## Project instructions

- Place instructions at the intended project or umbrella root according to the product's discovery model.
- Keep local purpose, context, map, rules, and exceptions local.
- Avoid duplicating the global layer.
- Use portable relative paths in shared files when practical.
- Explain any deliberate machine-specific path.

## Credentials and sensitive data

- Never place credentials, passwords, private keys, tokens, identity numbers, or secret connection strings in ordinary Markdown files.
- Do not print secret values during an assessment.
- If exposed credentials are found, stop ordinary building and propose containment and rotation.
- Respect organization-managed controls and legal or contractual boundaries.

## External effects

File-building approval does not authorize:

- Sending messages.
- Publishing content.
- Changing account permissions.
- Installing connectors or plugins.
- Scheduling unattended tasks.
- Moving money or accepting terms.

Each external action needs its own clear authorization and verification.

## Post-change checks

1. Reopen every changed file.
2. Check placeholders, syntax, paths, duplication, contradictions, and secrets.
3. Compare the result with the approved plan.
4. Start a fresh neutral session when testing global instructions.
5. Start a fresh target-folder session when testing the full instruction chain.
6. Run one representative task.
7. Report any unverified item plainly.

Use **written, not yet verified** when the required fresh-session test cannot run.
