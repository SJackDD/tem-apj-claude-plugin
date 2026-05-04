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

## Requirements

This plugin assumes the user has the following connectors configured in Cowork:

- **Google Calendar** — to find the standup event and fall back to attendee lists if Zoom participants are unavailable
- **Zoom** (AI Companion enabled) — to fetch the meeting summary
- **Atlassian** (Confluence + Jira) — to create the child page and update the parent page

The skill targets a specific Confluence parent page (`6665569628`) in the Datadog Atlassian instance and is scoped to the TEM APJ Standup recurring event.

## Configuration

The skill uses hardcoded constants for stable IDs (cloud ID, parent page ID, space ID, recurring event ID). If those need to be retargeted for a different team or instance, edit the constants block at the top of `skills/tem-apj-standup-notes/SKILL.md`.
