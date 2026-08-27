# Tier 2: A useful, improving workspace

## Goal

The setup remains understandable, avoids wasting always-loaded context, and captures useful knowledge from real work over time.

Read this tier only after the Tier 1 foundation is sufficiently sound or when the request directly concerns organization, instruction design, learning files, memory, or skills.

## Assess instruction design

- Cross-folder instructions live once in the product-wide layer.
- Project instructions contain only the purpose, context, map, workflow expectations, and exceptions for that project.
- Path-scoped rules or nested instructions are used only where the product supports them and the scope is real.
- Reference material and multi-step procedures load on demand instead of occupying every session.
- Repeated or contradictory rules are surfaced with exact source paths.
- Oversized files are shortened carefully, preserving non-obvious rules and important rationale.

Do not split a long file into always-loaded imports and claim context was saved. Imports may improve organization while consuming the same startup context.

## Assess the folder structure

- The folder structure matches the work rather than a generic template.
- Folder and file names are clear to the people who use them.
- Important sources of truth are easy to identify.
- Shared project files use portable relative paths when practical.
- Private machine maps may use deliberate home-relative paths.
- External taxonomies, such as SharePoint or a records system, stay intact when the structure is intentional and consistent.
- Duplicate, orphaned, stale, or ambiguous material is mapped before any cleanup proposal.
- Retired material has a recoverable archive path.

Useful building blocks, only when the work needs them:

```text
working-folder/
├── project instructions
├── context/
├── workflows/
├── templates/
├── example-docs/
├── output/
└── _archived/
```

This is a menu, not a required architecture.

## Assess learning and discovery

Recommend `discovery.md` when the folder needs a living capture of:

- Workflows worth exploring.
- Open questions.
- Current pain points.
- Candidate automations.
- Scope decisions and unresolved assumptions.

Recommend `learnings.md` when repeated work produces durable lessons such as:

- Corrections that should prevent the same mistake next time.
- Output patterns that consistently work.
- Tool limitations and reliable workarounds.
- Process decisions and useful exceptions.

Neither file is mandatory. Do not create an empty learning system. First confirm who or what will update it, when it is read, and how durable items move into permanent instructions or workflows.

## Assess skills and workflows

Start with an inventory tied to the active product:

```text
skills
├── account or personal sources
├── project sources
├── plugin sources
└── managed or system sources
```

For each relevant skill, record from the approved evidence:

- Exact source path or account source.
- Intended scope.
- Trigger or task.
- Whether it is used, when supported by logs or self-report.
- Same-name or overlapping skills.
- Whether the source is current, when supported by a version record, date, or owner confirmation.

A high-level review stops at filenames, locations, and frontmatter. Ask before reading full skill bodies. Mark usage and currency **unverified** when the approved evidence cannot establish them.

Then explain the practical effect in plain language. Several same-name skills may conflict, coexist with qualified names, or be namespaced, depending on the product. Never apply one precedence rule to every agent.

Prefer this progression:

```text
plain context → documented workflow → repeated successful use → reusable skill
```

A skill should encode a proven task, not compensate for a process that is still unclear.

## Assess memory and context

- Identify which memory system the active product actually uses.
- Read every existing memory file and its index in full before proposing a single change to them. A stored fact that is stale, duplicated, or points at a folder that no longer exists is invisible until the file is actually opened.
- Separate always-loaded instructions from agent-written memory and ordinary project notes.
- Remove or consolidate duplicates only after the source of truth is known.
- Keep passing chatter out of durable memory.
- Keep durable corrections and decisions easy to retrieve.
- Verify that a new session can find the right context without loading everything.

## Exposed credentials and whether the work is backed up

Both checks belong here, in the detailed pass, never in the opening exchange.

- While reading in-scope files, watch for a password, key, or access token sitting in a saved-remote address, a settings file, or a stray notes file. Anything live is reported the moment it is seen, in plain words, with the plain fix. It never waits for the closing summary.
- Work out from the folder itself whether it keeps version history and whether recent saved versions have been sent to a shared copy. Never ask whether the person uses these tools; the folder answers that.
- Explain it only to someone who already uses it, and use the everyday comparison: saving a labeled version is like keeping last Tuesday's draft of a Word document, and sending it to the shared copy is what actually gets it to other people. Saved but never sent means the work sits on one computer only, looking safe and not backed up.

## What solid looks like

- Instructions are short enough to stay useful and specific enough to verify.
- The actual folder map is clear.
- Detailed material loads only when relevant.
- Learning files have a real update and distillation loop.
- Skills are placed deliberately and used.
- Intentional team conventions remain intact.

## Common findings

| Finding | Recommendation |
|---|---|
| Global and project files repeat the same rules | Keep each durable rule once at the correct scope. |
| A giant instruction file contains procedures and reference material | Move on-demand content into scoped rules, workflows, skills, or reference files supported by the product. |
| Skills are scattered across global and project locations | Draw the source map, explain actual scope and name behavior, then consolidate only where useful. |
| `learnings.md` exists but nothing reads it | Define a small review and distillation habit or retire the file. |
| A folder is flat and confusing | Propose the smallest grouping that matches current work. |
| The folder mirrors an established company system | Preserve the deliberate structure and document the reason. |

## Tier 2 build boundary

Build only approved elements that solve observed problems. Stop once the workspace is understandable and useful. Do not create every item in the menu.
