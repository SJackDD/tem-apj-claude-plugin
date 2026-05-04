---
name: tem-customer-drive-folder-v3
description: >
  Create the standard Google Drive folder structure for a new Datadog TEM customer
  and link it back on the Jira epic. Sets up `[Customer Name - Account Number]/[Customer Name] - TEM`
  inside Stephen's TEM customers parent folder, pulling the account number from the
  customer's TEM Jira epic, and writes the new TEM folder URL to the epic's "Customer
  Folder" field. Use this whenever Stephen says "create a Drive folder for [customer]",
  "set up the customer folder", "spin up the TEM folder for [customer]", "make a
  folder in Drive for this session", "create the customer Drive structure", "I need
  a folder for the new customer", or any similar request to create / verify the
  per-customer folder layout in Drive for a Technical Enablement engagement. Trigger
  this even if Stephen doesn't explicitly say "Drive" — if he's onboarding a new TEM
  customer and mentions setting up a folder, use this skill.
---

# TEM Customer Drive Folder (v3)

This skill creates (and verifies) the standard Google Drive folder structure for a new
TEM customer, then writes the new TEM folder URL back to the customer's Jira epic so
the engagement card always points to the working folder. The Drive structure is:

```
TEM Customers (parent)
└── Customer Name - 123456            ← customer folder
    └── Customer Name - TEM            ← session/work subfolder (linked on the Jira epic)
```

The skill is idempotent: if any folder already exists, leave it alone and report the
existing one. Never duplicate.

> **What changed from v2:** the session/work subfolder is now named
> `[Customer Name] - TEM` instead of just `TEM`, so the folder is recognisable by
> name when shared or surfaced outside its parent context.
>
> **What changed from v1:** added a final step that updates the epic's `Customer Folder`
> field (`customfield_19966`) with the URL of the TEM subfolder, so the link is
> discoverable from Jira without searching Drive.

---

## Inputs

The skill needs two pieces of information per run:

1. **Customer name** — the human-readable customer name (e.g. `Meridian Energy Limited`).
2. **Customer account number** — the Datadog SFDC account number / org ID associated
   with the customer (e.g. `123456`).

If Stephen provides the TEM Jira epic key (e.g. `TEM-12169`), pull both from the epic.
If he gives you just a customer name, search Jira for the matching epic first.

### Where the account number lives

In the TEM epic (or its parent Initiative if the epic doesn't have it), look in this
order:

1. **`customfield_10236`** — the canonical Datadog Org ID field. This is usually a
   10-digit number like `1300161527` and matches the org ID in the SupportDog URL
   (`customfield_20325`). Prefer this when present.
2. **Epic description** — the business context block sometimes contains the account
   number, often labelled "Account #", "Account Number", "Org ID", or similar.
3. **Epic summary parenthetical** — e.g. `Acme Corp - DDFS Session (123456)`. Note
   that the parenthetical is sometimes an SFDC opportunity ID rather than an account
   number; check the format (account numbers are typically 10 digits).
4. **Other custom fields** — scan for anything that looks like an account number.

If you genuinely cannot find the account number after checking these, **stop and
ask Stephen for it** before creating any folder. Do not guess and do not proceed with
a placeholder.

---

## Configuration

| Item | Value |
|---|---|
| Parent folder ID | `10lTb0p0mev15o0vImRvoA4oYDkgSc6G3` |
| Parent folder URL | https://drive.google.com/drive/folders/10lTb0p0mev15o0vImRvoA4oYDkgSc6G3 |
| Customer folder name | `[Customer Name] - [Account Number]` |
| Subfolder name | `[Customer Name] - TEM` |
| Folder MIME type | `application/vnd.google-apps.folder` |
| Jira "Customer Folder" field | `customfield_19966` (URL field) |

---

## Workflow

### Step 1 — Resolve customer + account number

If Stephen gave you a Jira epic key, fetch it and extract:
- Customer name (from epic summary, drop the engagement type / date suffix)
- Account number (per the rules above)

If Stephen gave you a customer name only, search TEM for `assignee = currentUser()
AND issuetype = Epic AND summary ~ "[Customer]"` to find the epic.

If the key turns out to be an Initiative rather than an Epic, the Org ID field
(`customfield_10236`) is often populated on the Initiative — check there too.

Confirm the resolved name + account number with Stephen before creating anything,
e.g.:

> Found TEM-12169. I'll create `Meridian Energy Limited - 123456` with a
> `Meridian Energy Limited - TEM` subfolder inside the parent, then link the TEM
> folder on the epic. OK to proceed?

This pause prevents typos in the customer folder name (which is much harder to
fix once the folder is created and shared).

### Step 2 — Check if the customer folder already exists

Search Drive for an existing folder with the target name **inside the parent**.
The Drive `search_files` query looks like:

```
title = '[Customer Name] - [Account Number]' and parentId = '[Parent ID]' and mimeType = 'application/vnd.google-apps.folder'
```

Note: the Drive MCP's `search_files` doesn't accept a `trashed` field — trashed items
appear excluded by default. Don't add `trashed = false` to the query, it errors.

If the customer folder exists, capture its ID and skip to Step 4.

### Step 3 — Create the customer folder

If it doesn't exist, create it with `create_file`:
- Title: `[Customer Name] - [Account Number]`
- ParentId: the configured parent ID
- MimeType: `application/vnd.google-apps.folder`

### Step 4 — Check if the TEM subfolder exists

Search Drive for a folder named `[Customer Name] - TEM` inside the customer folder
you just resolved or created. Same query pattern as Step 2, but with the customer
folder ID as the `parentId`:

```
title = '[Customer Name] - TEM' and parentId = '[Customer Folder ID]' and mimeType = 'application/vnd.google-apps.folder'
```

> **Backwards compatibility:** if no `[Customer Name] - TEM` folder exists, also
> check for a legacy folder named just `TEM` in the same parent (this was the
> v2 naming). If a legacy `TEM` folder is found, do NOT create a new one — use
> the existing folder, and surface a note to Stephen so he can rename it manually
> if he wants the new convention applied.

### Step 5 — Create the TEM subfolder

If it doesn't exist, create it inside the customer folder with the title
`[Customer Name] - TEM`. Same MIME type as before. Capture the TEM subfolder's
`viewUrl` — you'll need it in the next step.

### Step 6 — Update the epic's Customer Folder field

Write the TEM subfolder URL to the epic's `customfield_19966` ("Customer Folder")
field using `editJiraIssue`. The field is a URL field, so the payload is just a string:

```json
{
  "fields": {
    "customfield_19966": "https://drive.google.com/drive/folders/<TEM-folder-id>"
  }
}
```

If the field already has a non-empty value:
- If it matches the URL you're about to write, skip and report "already linked".
- If it differs, **stop and ask Stephen** which one to keep — never overwrite an
  existing link without confirmation. The existing value might be a customer-shared
  folder he set up manually.

If the issue Stephen referenced is an Initiative (not an Epic) and the field doesn't
exist on Initiatives, find the matching Epic via the Initiative's child links and
update the field there instead. Tell Stephen which issue you actually updated.

### Step 7 — Report back

Always end the run by reporting what was found vs. created vs. linked, plus a
clickable Drive link to the customer folder. Use this exact shape so the output is
easy to scan:

```
Customer folder:    [created | already existed]
TEM subfolder:      [created | already existed | reused legacy 'TEM']
Jira link:          [updated | already linked | skipped (existing value differs)]
Updated issue:      TEM-XXXX
Folder link:        https://drive.google.com/drive/folders/<customer-folder-id>
```

If anything was unusual (e.g. multiple matching folders found, ambiguous account
number, a pre-existing different link in the field), surface it clearly so Stephen
can sort it out.

---

## Edge cases

- **Multiple folders with the same name in the parent.** Drive allows duplicates.
  If `search_files` returns more than one match, do NOT create another. Report all
  matches with their IDs and ask Stephen which to use (or whether to clean up the
  duplicates first).
- **Account number with leading zeros.** Preserve as-is (string), don't strip them.
- **Customer name with a slash or special characters.** Drive accepts most characters,
  but avoid `/` in folder names. If the customer name contains one, replace with ` - `
  and confirm the cleaned name with Stephen before creating.
- **No epic found / no account number.** Ask Stephen — do not invent or guess.
- **Customer Folder field already populated with a different URL.** Never overwrite.
  Pause and ask Stephen which link should win.
- **`editJiraIssue` permission errors.** If the field is restricted, surface the
  error and let Stephen update manually — do not retry blindly. Still report the
  Drive folders that were created so the work isn't lost.

---

## Tools

This skill relies on:
- The Google Drive MCP — specifically `search_files` and `create_file`.
- The Atlassian (Jira) MCP — `getJiraIssue` for lookup, `editJiraIssue` for writing
  the Customer Folder field.

If either tool surface is unavailable, stop and tell Stephen rather than proceeding
with a partial workflow.
