# tem-apj-standup-notes

Capture and publish notes from the recurring **TEM APJ Standup** meeting.

## What it does

Given the most recent (or a specified) TEM APJ Standup occurrence, this skill:

1. **Pulls the Zoom AI Companion summary** for that meeting (Quick recap, Next steps, Summary).
2. **Creates a child Confluence page** under the existing TEM APJ Standup parent page, with the summary as the body.
3. **Appends a row to the parent page's "Meeting Notes" table** linking to the new child page.

When it's done, the standup writeup lives in Confluence in the same place all the previous ones do, with the same date format and participant list, no manual copy-paste.

## How to trigger it

Ask Claude (in Cowork or Claude Code) any of:

- "log the TEM APJ standup notes"
- "create the standup notes page"
- "post the APJ standup summary"
- "publish the standup notes"
- "do the standup writeup"
- "add today's APJ standup to Confluence"

By default it uses **the most recent past occurrence**. Override with a specific date if you want a different one:

- "log last week's standup"
- "do the writeup for the 2026-04-27 standup"

## What you'll see

A confirmation showing the new child page URL and the row that was appended to the parent table. Example:

```
Child page:    TEM APJ Standup - 4 may 2026
URL:           https://datadoghq.atlassian.net/wiki/spaces/TEMTAM/pages/...
Parent table:  appended row "Mon 4/5/2026" with link "4 May 2026"
Participants:  Stephen, Hojae, Ardityo
```

## Required connectors

- **Google Calendar** — to find the standup event and fall back to attendee lists if Zoom participants are unavailable
- **Zoom** with AI Companion enabled — for the meeting summary
- **Atlassian** (Confluence) — to create the child page and update the parent

## Targeting / configuration

The skill is hardcoded to a specific recurring event and Confluence parent page. To retarget for a different team:

| Constant | Where to change it |
|----------|-------------------|
| Confluence cloudId | `SKILL.md` constants block |
| Parent page ID | `SKILL.md` constants block |
| Recurring calendar event ID | `SKILL.md` constants block |
| Zoom meeting topic | `SKILL.md` constants block |

## Notes

- Date formatting follows the existing manual convention: child page title uses lowercase (`4 may 2026`), parent table link text uses capitalized (`4 May 2026`), and the parent table date column uses Confluence's date macro.
- The skill operates on the parent page using ADF (Atlassian Document Format) JSON rather than markdown. This is intentional — the participant column has multi-line cells which markdown round-trips destroy. Don't switch to markdown for parent page edits.
- If a page for that date already exists, the skill detects the duplicate and asks before overwriting.
