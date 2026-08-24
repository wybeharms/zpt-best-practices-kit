# Tier 3: Reliable operations

## Goal

Repeated, shared, sensitive, or automated work remains dependable when the original builder is absent.

Read this tier only for ownership, permissions, automation, an important recurring workflow, a scheduled task, a maintenance system, shared reliability, or another explicit advanced request. Team use by itself is not enough.

## Ownership and maintenance

Every important setup or workflow needs a named owner or champion who can:

- Keep instructions and source links current.
- Decide whether a proposed change belongs globally or locally.
- Review accumulated learnings.
- Remove stale permissions and unused components.
- Verify major product changes.
- Coordinate affected teammates.

Set a cadence proportional to the setup. Examples include a brief weekly learning pass, a quarterly structural review, and an off-cycle review after a major product or folder change. These are examples, not mandatory intervals.

## Workflow operating standard

An important workflow should define:

| Item | Question answered |
|---|---|
| Trigger | What starts the work? |
| Owner | Who maintains and approves it? |
| Inputs | Which files, systems, or facts are required? |
| Steps | What happens, including decisions? |
| Output | What is produced and where does it go? |
| Audience | Who sees or relies on the result? |
| Review gate | Which human check is required? |
| Completion | What proves the run is done? |
| Edge cases | What common exception changes the route? |
| Failure behavior | What happens when the agent is uncertain or blocked? |

Avoid forcing this full structure onto a low-stakes personal task. Use it when repeatability and handoff matter.

## Permissions, tools, and data

- Grant only the access needed for the workflow.
- Separate product permissions, connector permissions, browser access, shell access, and MCP server access.
- Treat a connector and an MCP server as different integration mechanisms even when both expose external data.
- Keep credentials in the product's supported secret store, environment, or gitignored credential file, never ordinary instructions or committed project files.
- Record shared-folder and external-communication boundaries.
- Keep human review for money movement, messages sent as a person, irreversible changes, legal commitments, or sensitive disclosures unless a tightly controlled policy explicitly says otherwise.
- Inspect organization-managed settings before recommending local changes that cannot take effect.

## Scheduled and unattended work

For every scheduled workflow, identify:

- Product and runner.
- Cloud or local execution boundary.
- Folder, account files, connectors, and other data sources.
- Owner and cadence.
- Approval mode.
- Output location and audience.
- Success signal.
- Failure signal.
- Run record or receipt.
- Manual test evidence.

The product determines whether local resources require an awake computer. Verify the exact task and current documentation rather than applying a general rule.

Test manually before unattended use. A run that produces nothing must distinguish “nothing found” from “failed silently.”

## Recovery and portability

- Distinguish sync, backup, and version history.
- Confirm how deleted or overwritten material can be restored.
- Keep portable project paths where possible.
- Record machine-specific dependencies that a second machine would need.
- Verify that another authorized person can understand the map and run the workflow.
- Keep an exit path from a vendor-specific component when the work is business-critical.

## Team adoption

- Local instruction files contain team-safe context only.
- Private personal preferences stay in a personal or local layer.
- Shared sources of truth have clear owners.
- New team members receive one understandable entry point.
- The setup reflects how the team really works, not only how the builder imagined it.
- Major changes are tested with at least one representative user or task.

## Product currency

Product claims, installation instructions, permission guidance, and skill locations can become stale. Record:

- The official source.
- The date or version last checked when the claim is operationally important.
- The owner responsible for review.
- The trigger for an off-cycle update.

## Common findings

| Finding | Recommendation |
|---|---|
| No owner for global instructions or shared workflows | Name a maintainer and a lightweight review cadence. |
| A workflow has steps but no completion or failure signal | Add observable success, failure, and escalation behavior. |
| Broad permissions were granted for convenience | Reduce scope to the resources the workflow actually needs. |
| A scheduled task has no run record | Add a dated receipt or status output that distinguishes quiet success from failure. |
| Cloud sync is treated as complete recovery | Confirm backup or version-history restoration separately. |
| Setup guidance depends on an old product claim | Recheck the official source and record maintenance ownership. |

## Tier 3 build boundary

Implement one reliable workflow at a time. Start with the highest-value or highest-risk operation, prove it on the real machine or account, and then repeat the pattern.
