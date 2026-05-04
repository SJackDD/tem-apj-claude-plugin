# tem-apj-claude-plugin

Plugin marketplace for the Datadog Technical Enablement (TEM) APJ team. Hosts Claude (Cowork / Claude Code) plugins that automate recurring TEM APJ workflows.

## Plugins

| Plugin | Description |
|--------|-------------|
| [`tem-apj-tools`](./tem-apj-tools) | Automation skills for the TEM APJ team. Currently includes the TEM APJ Standup notes workflow. |

## Installing this marketplace

In Claude Code, add the marketplace once:

```
/plugin marketplace add DataDog/tem-apj-claude-plugin
```

Then install the plugin you want:

```
/plugin install tem-apj-tools@tem-apj-marketplace
```

In Cowork, install via the Plugins UI by pointing it at this repo (`DataDog/tem-apj-claude-plugin`).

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
