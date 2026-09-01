# Tier 1: Foundations

## Goal

The agent opens in the intended place, can access the intended work, and receives concise standing instructions that match the active product.

Tier 1 is the default starting point for a full assessment. It can also produce a complete minimal setup after approval.

## Assess the foundation

### Product and access

- Identify the exact product and working surface.
- Confirm the current working folder or attached source.
- Explain the accessible boundary in plain language.
- Separate folder access from automatic instruction loading.
- Confirm whether the intended work lives inside the accessible boundary.
- Record unverified areas instead of guessing.

### Effective standing instructions

- Locate the product's actual global or account-wide instruction source.
- Check overrides, managed policy, interface settings, or other competing sources that may replace or add to it.
- Verify the exact source when the product provides a context or memory view.
- Flag a global file that exists in the wrong place or does not actually load.

Healthy standing instructions normally contain only durable, cross-folder material:

- Person name and stable role or responsibilities.
- Preferred conversation language.
- Preferred language for saved files.
- Stable communication preferences.
- Approval and safety expectations.
- Privacy and sharing boundaries.
- A few stable file conventions.
- A confirmed high-level computer or account map when useful.
- Stable sources of truth or product roles when several agents are used.

Keep project details, temporary task notes, unresolved decisions, and secrets out of the global layer.

### Project or folder instructions

- Locate the instruction source at the deliberate project or umbrella root.
- Verify whether opening the product deeper retains or loses that source.
- Confirm that the instruction source explains the folder's purpose, useful output, main map, local context, and local rules.
- Check for contradictions with the global layer.
- Check whether a broad instruction file at the home, Documents, Desktop, or cloud-storage root unintentionally affects unrelated work.

Do not teach one inheritance rule across products. Use `product-setup-behavior.md` and explain the observed chain.

### Instruction quality

Flag instructions that are:

- So large that always-loaded context is crowded.
- Repetitive across several layers.
- Vague enough that compliance cannot be checked.
- Contradictory.
- Mostly history, reference material, or multi-step procedures better loaded on demand.
- Full of facts the agent can already derive cheaply from the folder.
- Missing the few facts the agent cannot infer.

Line counts are diagnostic signals, not a universal pass or fail rule. Relevance, duplication, specificity, and product limits matter more.

### Basic safety

- No passwords, credentials, private keys, identity numbers, or access tokens in ordinary instruction files.
- No unintended public or shared exposure.
- Sync status and backup or version-history status are described separately.
- Existing work has a recovery path before structural edits begin.

## What solid looks like

```text
product-wide instructions
└── short durable preferences and boundaries

intended working folder
├── project instructions
│   ├── purpose
│   ├── useful output
│   ├── local map
│   └── local rules
└── real work files
```

The exact filenames and instruction surfaces come from the active product.

## Common findings

| Finding | Recommendation |
|---|---|
| No effective standing instructions | Propose the smallest product-correct global or account-wide source. |
| A huge global instruction file | Keep durable cross-folder rules, move local context and on-demand procedures to the right layer. |
| A project instruction file in the wrong folder | Place it at the intended project root after the current load chain is verified. |
| Several conflicting instruction files | Show the load order and consolidate each rule into one appropriate layer. |
| The person opens too deep for the product's discovery model | Show the real tree and the folder that should be opened. |
| The person opens above the project folder, so its instructions do not load at the start of a session | Confirm whether the wider root is deliberate, as it often is when one session must see two folders. If it is, name the folder and its instructions file in the product-wide layer and instruct that it be read first. If not, open the session in the folder. |
| A file exists but does not load | Fix placement or product configuration, then verify in a fresh session. |
| Secrets inside instructions | Stop normal implementation and propose a secure removal and credential-rotation plan. |

## Minimum Tier 1 build

After approval, a ground-up Tier 1 build may include:

1. One concise product-wide instruction source.
2. One instruction source at the intended folder root.
3. A small map inside the folder instructions.
4. A verified fresh session showing the intended instruction chain.

No additional folders or files are required unless the person's actual work needs them.
