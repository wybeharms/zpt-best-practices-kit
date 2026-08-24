# Install the ZPT Best Practices Kit

The plugin requires an agent with access to the setup being assessed or improved. It uses no separate credentials. Assessment is read-only by default, and changes require a specific plan and approval.

## Claude

In the Claude desktop app, open **Customize**, **Connectors**, **Plugins**, then **Code**. Search for `zpt-best-practices-kit` and install the repository from `wybeharms`.

The terminal route is:

```text
claude plugin marketplace add wybeharms/zpt-best-practices-kit
claude plugin install zpt-best-practices-kit@zpt-best-practices
```

Restart Claude, open an agent session with the intended folder access, and say **start the ZPT Best Practices Kit**. The explicit Claude command is `/zpt-best-practices-kit:start`.

## Codex

Where Codex plugin commands are available, run:

```text
codex plugin marketplace add wybeharms/zpt-best-practices-kit
codex plugin add zpt-best-practices-kit@zpt-best-practices
```

Start a fresh Codex task with the intended folder access and say **start the ZPT Best Practices Kit**.

## First assessment

The kit identifies the exact product, asks for the preferred conversation language and read-only boundary, draws the actual setup, and reviews only the relevant tier. A pasted folder tree or screenshots work when broader computer access is not comfortable.
