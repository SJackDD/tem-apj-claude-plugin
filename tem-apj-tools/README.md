# tem-apj-tools

Automation skills for the Datadog Technical Enablement (TEM) APJ team.

## Skills included

### `tem-apj-standup-notes`

Capture meeting notes for the recurring **TEM APJ Standup** by pulling the Zoom AI Companion summary, creating a child Confluence page under the standup parent page, and appending a row to the parent page's Meeting Notes table.

Trigger phrases include:

- "log the TEM APJ standup notes"
- "create the standup notes page"
- "post the APJ standup summary"
- "publish the standup notes"
- "do the standup writeup"

The skill handles the most-recent past occurrence by default, formats the date consistently with existing pages, and detects duplicates before overwriting.

### `tem-customer-drive-folder-v3`

Create the standard Google Drive folder structure for a new Datadog TEM customer and link it back on the Jira epic. Sets up `[Customer Name - Account Number]/[Customer Name] - TEM` inside Stephen's TEM customers parent folder, pulling the account number from the customer's TEM Jira epic, and writes the new TEM folder URL to the epic's "Customer Folder" field.

Trigger phrases include:

- "create a Drive folder for [customer]"
- "set up the customer folder"
- "spin up the TEM folder for [customer]"
- "create the customer Drive structure"

## Requirements

This plugin assumes the user has the following connectors configured in Cowork:

- **Google Calendar** — to find the standup event and fall back to attendee lists if Zoom participants are unavailable
- **Google Drive** — to create the customer folder structure
- **Zoom** (AI Companion enabled) — to fetch standup meeting summaries
- **Atlassian** (Confluence + Jira) — to create the standup child page, update the parent page, and read/update TEM customer Jira epics

The standup skill targets a specific Confluence parent page (`6665569628`) in the Datadog Atlassian instance and is scoped to the TEM APJ Standup recurring event. The Drive folder skill is scoped to Stephen's personal TEM customers parent folder.

## Configuration

Both skills use hardcoded constants for stable IDs (cloud ID, parent page ID, parent folder ID, recurring event ID, etc.). If those need to be retargeted for a different team or instance, edit the constants block at the top of each `SKILL.md`.
