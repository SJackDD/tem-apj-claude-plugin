# tem-customer-drive-folder-v3

Spin up the standard Google Drive folder structure for a new Datadog TEM customer and link it back on the customer's Jira epic.

## What it does

Creates this layout inside Stephen's TEM customers parent folder, using the customer name and account number from the Jira epic:

```
TEM Customers (parent)
└── Customer Name - 123456            ← customer folder
    └── Customer Name - TEM            ← session/work subfolder
```

Then writes the URL of the `[Customer Name] - TEM` subfolder to the epic's **Customer Folder** field (`customfield_19966`) so the link is discoverable from Jira without searching Drive.

The skill is **idempotent** — it never duplicates existing folders. If anything is already in place, it reuses it and reports what it found.

## How to trigger it

Ask Claude (in Cowork or Claude Code) any of:

- "create a Drive folder for Meridian Energy"
- "spin up the TEM folder for [customer]"
- "set up the customer folder for TEM-12169"
- "make the Drive structure for this session"
- "I need a folder for the new customer"

You can pass either a **customer name** or a **TEM Jira epic key** (e.g. `TEM-12169`). If you give just a name, the skill searches Jira for the matching epic. If you give an epic key, it pulls the customer name and account number directly from the epic.

## What you'll see

The skill always confirms the resolved customer + account number before creating anything, so you can catch typos early. After it runs, you get a clean status summary:

```
Customer folder:    created
TEM subfolder:      created
Jira link:          updated
Updated issue:      TEM-12169
Folder link:        https://drive.google.com/drive/folders/...
```

If anything was already in place ("already existed", "already linked"), or if there's something unusual to flag (a different existing link in the field, a legacy `TEM`-only subfolder from v2 layout, multiple matching folders), the report makes it clear.

## Required connectors

- **Google Drive** — to search for and create folders
- **Atlassian** (Jira) — to look up the epic and write the Customer Folder field

## Where the account number comes from

The skill checks these in order:

1. Epic's `customfield_10236` (canonical Datadog Org ID)
2. Epic description block (text labelled "Account #", "Org ID", etc.)
3. Epic summary parenthetical (e.g. `Acme - DDFS Session (123456)`)
4. Other custom fields on the epic

If it genuinely can't find one, it stops and asks rather than guessing.

## Differences vs. earlier versions

- **vs. v2:** the session/work subfolder is now `[Customer Name] - TEM` instead of just `TEM`, so the folder is recognisable when shared or surfaced outside its parent context. The skill has backwards-compatibility detection for legacy `TEM`-only folders — it reuses them rather than creating a duplicate.
- **vs. v1:** added the final step that writes the TEM subfolder URL back to the epic's Customer Folder field.

## Targeting / configuration

The skill is hardcoded to Stephen's personal TEM customers parent folder. To retarget:

| Constant | Where to change it |
|----------|-------------------|
| Parent folder ID | `SKILL.md` configuration table |
| Jira "Customer Folder" custom field ID | `SKILL.md` configuration table |

## Safety behaviours

- Never overwrites an existing Customer Folder field value — pauses and asks if the field is already populated with a different URL.
- Never creates a duplicate folder — reuses existing folders even when Drive technically allows duplicate names.
- Stops and asks if the customer name has a `/` (Drive doesn't allow it) before substituting.
