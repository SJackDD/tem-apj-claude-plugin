# tem-apj-claude-plugin

Plugin marketplace for the Datadog Technical Enablement (TEM) APJ team. Hosts Claude (Cowork / Claude Code) plugins that automate recurring TEM APJ workflows.

## Plugins

| Plugin | Description |
|--------|-------------|
| [`tem-apj-tools`](./tem-apj-tools) | Automation skills for the TEM APJ team. |

## Available skills

A high-level summary of every skill currently shipped in this marketplace. Each links to its own README with full usage details.

### [`tem-apj-standup-notes`](./tem-apj-tools/skills/tem-apj-standup-notes)

Capture and publish notes from the recurring **TEM APJ Standup** meeting. Pulls the Zoom AI Companion summary, creates a child Confluence page under the standup parent page, and appends a row to the parent page's "Meeting Notes" table linking to the new child page.

Trigger with phrases like *"log the TEM APJ standup notes"* or *"publish the standup notes"*. Defaults to the most recent past occurrence; can be overridden with a specific date.

Required connectors: Google Calendar, Zoom (with AI Companion), Atlassian (Confluence).

### [`tem-customer-drive-folder-v3`](./tem-apj-tools/skills/tem-customer-drive-folder-v3)

Spin up the standard Google Drive folder structure for a new TEM customer and link it back on the customer's Jira epic. Creates `[Customer Name - Account Number]/[Customer Name] - TEM` inside the TEM customers parent folder, then writes the TEM subfolder URL to the epic's Customer Folder field.

Trigger with phrases like *"create a Drive folder for [customer]"* or *"spin up the TEM folder for TEM-12169"*. Accepts either a customer name or a TEM Jira epic key. Idempotent — never duplicates existing folders.

Required connectors: Google Drive, Atlassian (Jira).

## Installing this marketplace

In Claude Code, add the marketplace once:

```
/plugin marketplace add SJackDD/tem-apj-claude-plugin
```

Then install the plugin you want:

```
/plugin install tem-apj-tools@tem-apj-marketplace
```

In Cowork, install via the Plugins UI by pointing it at this repo (`SJackDD/tem-apj-claude-plugin`).

## Updating

To pull the latest version of all plugins:

```
/plugin marketplace update tem-apj-marketplace
```

## Repo layout

```
.
├── .claude-plugin/
│   └── marketplace.json        # Marketplace manifest — lists every plugin in this repo
├── tem-apj-tools/              # Plugin: TEM APJ team automation skills
│   ├── .claude-plugin/
│   │   └── plugin.json         # Plugin manifest
│   ├── skills/
│   │   └── tem-apj-standup-notes/
│   │       └── SKILL.md
│   └── README.md
└── README.md                   # This file
```

## Adding a new plugin to this marketplace

1. Create a new directory at the repo root (e.g. `tem-apj-something-else/`).
2. Add `.claude-plugin/plugin.json` with at least a `name` field.
3. Add component directories the plugin needs (e.g. `skills/`, `agents/`).
4. Append a new entry to the `plugins` array in `.claude-plugin/marketplace.json`.
5. Commit and push. Users on the marketplace will pick up the new plugin on next update.

## Maintainers

Datadog TEM APJ team — primary contact: stephen.jack@datadoghq.com
