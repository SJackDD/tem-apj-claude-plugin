---
name: tem-apj-standup-notes
description: Capture meeting notes for Stephen's recurring "TEM APJ Standup" by pulling the Zoom AI Companion summary, creating a Confluence child page under the TEM APJ Standup parent page, and adding a row to the parent page's Meeting Notes table linking to it. Use this whenever Stephen says "log the TEM APJ standup notes", "create the standup notes page", "post the APJ standup summary", "add today's APJ standup to Confluence", "publish the standup notes", "do the standup writeup", or any similar request to record / publish notes from the TEM APJ Standup. Trigger this even if Stephen doesn't explicitly say "Confluence" or "Zoom" — if he's asking to log, save, post, capture, write up, or publish notes from the TEM APJ standup, use this skill.
---

# TEM APJ Standup Notes

This skill takes the Zoom AI Companion summary from Stephen's recurring **TEM APJ Standup** meeting and publishes it as a Confluence page under the existing **TEM APJ Standup** parent page, then adds a row to the parent page's "Meeting Notes" table linking to the new child page.

## What "done" looks like

1. A new Confluence child page exists under the TEM APJ Standup parent page.
   - Title format: `TEM APJ Standup - D mmm YYYY` (lowercase month, no leading-zero day, e.g. `TEM APJ Standup - 4 may 2026`)
   - Body contains the Zoom AI summary (Quick recap, Next steps, Summary sections), with a "View in Zoom" link at the bottom
2. The parent page's "Meeting Notes" table has a new row appended at the bottom with:
   - **Date** — formatted like the existing rows (e.g. `Mon <date macro for 5/4/2026>`)
   - **Participants** — first names of attendees, one per line
   - **Link to notes** — link text `D Mmm YYYY` (capitalized month, e.g. `4 May 2026`) pointing to the new child page

## Constants

These IDs are stable and should be used directly — no need to search for them on every run.

- **Confluence cloudId**: `66c05bee-f5ff-4718-b6fc-81351e5ef659` (datadoghq.atlassian.net)
- **Parent page ID**: `6665569628` (TEM APJ Standup, space TEMTAM)
- **Space ID**: `379584840` (TEMTAM)
- **Recurring calendar event ID**: `57k2t3jgar65balaohc4bgukk2` (summary: "TEM APJ Standup")
- **Zoom meeting topic**: `TEM APJ Standup`

If any of these constants ever change, update them here rather than scattering lookups through the workflow.

## Critical: format choices for Confluence operations

Two different Confluence operations, two different formats — each picked because it's the most reliable for that job. **Don't mix them up; doing so will break the parent page's table structure.**

| Operation | Format | Why |
| --- | --- | --- |
| Create the new **child page** | `markdown` | Simpler. The child page body is plain prose + headings + lists, all of which round-trip cleanly. |
| Read + update the **parent page** | `adf` | The parent page contains a table with multi-line cells (one participant name per line). Markdown cannot represent multi-line table cells reliably — round-tripping the parent page through markdown destroys the table. ADF (Atlassian Document Format, JSON) preserves the structure exactly. |

If you ever consider "just using markdown for the parent page because it's easier to read" — don't. We tried it; it broke the table. ADF is the only reliable option for editing a page that contains structured tables.

## Workflow

Follow these steps in order. Each step explains *why* it matters so you can adapt if something looks unexpected.

### 1. Resolve the target meeting date

The default is **the most recent past occurrence** of the recurring TEM APJ Standup. Stephen can override by giving you a specific date in the prompt (e.g. "log last week's standup", "do the 2026-04-27 one").

Use `mcp__5ffa894e-06ac-45f0-b263-eeb39832a2ce__list_events` with `fullText: "TEM APJ Standup"`, `orderBy: "startTimeDesc"`, and a time window covering the target. Filter results to events whose `summary` is exactly `TEM APJ Standup` and whose `recurringEventId` is `57k2t3jgar65balaohc4bgukk2`.

Pick the most recent occurrence whose start time is in the past. Capture:
- `start.dateTime` (the local Sydney time)
- `attendees` (you'll need first names + accepted/needsAction/declined for the parent table)

### 2. Pull the Zoom AI summary

The Zoom MCP's `search_meetings` is sometimes unreliable for very recent meetings — prefer `recordings_list` which is more dependable.

Call `mcp__65a2436b-09ca-4df2-a588-6f853aa84faa__recordings_list` (no parameters) and filter the result to recordings whose `topic` matches `"TEM APJ Standup"` and whose `start_time` is within ±2 hours of the calendar event's start time. Grab the `uuid` (this is the Zoom meeting UUID).

Then call `mcp__65a2436b-09ca-4df2-a588-6f853aa84faa__get_meeting_assets` with the UUID. **The UUID must be double-URL-encoded** — `+` becomes `%252B`, `=` becomes `%253D`, `/` becomes `%252F`. For example, a UUID of `PP+TKKUMQeqOQVKoIJSH8A==` should be passed as `PP%252BTKKUMQeqOQVKoIJSH8A%253D%253D`.

The asset response is large (often 80k+ characters because it includes the full meeting timeline). Use offset/limit when reading the saved file, and pull only what you need:
- `meeting_summary.summary_markdown` — the body content for the new page (do **not** use `summary_plain_text` — it loses formatting)
- `meeting_summary.summary_doc_url` — the "View in Zoom" link
- `participants` — for the parent-page row's participant column (note: this can be `null` for some meetings; see fallback below)
- `topic`, `start_time` — for sanity-checking you got the right meeting

If `meeting_summary.has_summary` is `false` or the asset call returns 404, the AI summary hasn't been generated yet. Stop and tell Stephen — don't create a half-empty page.

### 3. Determine the participant list for the parent table

Prefer the Zoom `participants` field if it has data — those are the people who actually attended, which is what the table is supposed to show.

If `participants` is null or empty (this happens for some meetings), fall back to the calendar attendees with `responseStatus: "accepted"`. Skip anyone with `responseStatus: "declined"` or `"needsAction"`. Use first names only.

Order: organizer first (Stephen), then alphabetical, or match the order in Zoom's participants list if available.

### 4. Check for an existing page for this date

Before creating, search Confluence for a child of `6665569628` with the title you're about to use. Use `mcp__7e18c32a-4e16-456d-87a9-6682e81d5964__searchConfluenceUsingCql` with a CQL query like:

```
parent = 6665569628 AND title = "TEM APJ Standup - 4 may 2026"
```

If a page already exists, **don't overwrite it** — surface the existing page URL to Stephen and ask whether to skip, replace, or create a duplicate. This protects against accidentally clobbering hand-edited notes.

### 5. Create the child Confluence page

Use `mcp__7e18c32a-4e16-456d-87a9-6682e81d5964__createConfluencePage` with:
- `cloudId`: the constant above
- `parentId`: `6665569628`
- `spaceId`: `379584840`
- `title`: `TEM APJ Standup - D mmm YYYY` — see "Date format reference" below
- `contentFormat`: `markdown` ← child page is fine in markdown
- `body`: the Zoom `summary_markdown`, with a footer table appended:

```markdown
| [View in Zoom](<summary_doc_url>) |
| --- |
```

Capture the new page's `id` and `_links.webui` URL — you'll need them for the parent-page update. The full URL is `https://datadoghq.atlassian.net/wiki<webui>`.

### 6. Append a row to the parent page's Meeting Notes table (in ADF)

This is the step that requires care. **Read and write the parent page in ADF format**, not markdown.

**Read** the parent page:
```
getConfluencePage(cloudId, pageId="6665569628", contentFormat="adf")
```

The body is `body.value` (a JSON object representing the document). Locate the `table` node — it's the only table in the document, sitting under the `# Meeting Notes` heading.

**Construct a new tableRow** to append. The row has three cells in this exact shape:

```json
{
  "type": "tableRow",
  "content": [
    {
      "type": "tableCell",
      "attrs": {"colspan": 1, "rowspan": 1},
      "content": [{
        "type": "paragraph",
        "content": [
          {"text": "Mon ", "type": "text"},
          {"type": "date", "attrs": {"timestamp": "<unix_ms_at_midnight_UTC>"}}
        ]
      }]
    },
    {
      "type": "tableCell",
      "attrs": {"colspan": 1, "rowspan": 1},
      "content": [{
        "type": "paragraph",
        "content": [
          {"text": "Stephen", "type": "text"},
          {"type": "hardBreak"},
          {"text": "Hojae", "type": "text"},
          {"type": "hardBreak"},
          {"text": "Ardityo", "type": "text"}
        ]
      }]
    },
    {
      "type": "tableCell",
      "attrs": {"colspan": 1, "rowspan": 1},
      "content": [{
        "type": "paragraph",
        "content": [{
          "text": "4 May 2026",
          "type": "text",
          "marks": [{
            "type": "link",
            "attrs": {"href": "https://datadoghq.atlassian.net/wiki/spaces/TEMTAM/pages/<NEW_PAGE_ID>"}
          }]
        }]
      }]
    }
  ]
}
```

Substitute:
- `<unix_ms_at_midnight_UTC>` — the meeting's date at 00:00:00 UTC, in milliseconds. For 2026-05-04 that's `1777852800000`. (You can compute this in your head or via a one-line script.)
- The weekday prefix — `Mon`, `Tue`, etc. (3 letters), matches the calendar event's local-time weekday.
- Participant names — derived from step 3. Use one `{type: "text"}` node per name with `{type: "hardBreak"}` between them.
- The link href — `https://datadoghq.atlassian.net/wiki/spaces/TEMTAM/pages/<NEW_PAGE_ID>`.
- The link text — `D Mmm YYYY` with capitalized month abbreviation (e.g. `4 May 2026`). **This is different from the page title format** — see the date format reference.

**Append** this row to the table by adding it to the end of the table node's `content` array (after the existing rows).

**Write** the modified document back:
```
updateConfluencePage(
  cloudId,
  pageId="6665569628",
  title="TEM APJ Standup",
  contentFormat="adf",
  body=<modified ADF JSON>
)
```

The tool auto-increments the version. Don't pass `version` explicitly.

### 7. Confirm to Stephen

Reply with:
- A direct link to the new child page (so Stephen can sanity-check the body)
- The parent page link (so he can verify the table was updated)
- The Zoom summary URL (in case he wants to compare)

Keep the confirmation short — three links and a one-line "Done." That's the whole point of the skill: he triggers it once, then verifies.

## Date format reference

The skill uses three different date formats in three places. Easy to mix them up — keep this table close.

| Where | Format | Example for May 4, 2026 |
| --- | --- | --- |
| Child page **title** | `D mmm YYYY` (lowercase month, no leading zero) | `TEM APJ Standup - 4 may 2026` |
| Parent table **Date column** | `Ddd ` + ADF date macro (timestamp at UTC midnight) | `Mon <date>` rendering as `Mon May 4, 2026` |
| Parent table **link text** | `D Mmm YYYY` (capitalized month, no leading zero) | `4 May 2026` |

The asymmetry (lowercase in title, capitalized in link) is intentional — it matches Stephen's existing convention. Don't "fix" it.

## Edge cases

- **No Zoom summary yet**: Zoom AI Companion typically takes 5–15 minutes after a meeting ends to generate a summary. If `has_summary: false`, tell Stephen the summary isn't ready yet and suggest retrying in ~10 minutes. Don't create an empty page.
- **No matching Zoom recording**: If `recordings_list` doesn't include a recording for the target date, the meeting may not have been recorded or you may have the wrong date. Tell Stephen what you found and ask before guessing.
- **Multiple recordings on the same day**: Filter by topic match (`TEM APJ Standup`) and pick the one closest to the calendar event's start time.
- **Stephen wasn't the host**: This is fine — the Zoom MCP can fetch assets from any meeting Stephen attended.
- **Page already exists for this date**: Surface the existing page URL and ask Stephen whether to skip, replace (delete + recreate), or create a `... (v2)` duplicate. Default to asking — never silently overwrite.
- **`participants` field is null**: Fall back to calendar attendees with `responseStatus: "accepted"`. Don't include declined or needsAction.

## Why this design

A few choices worth flagging so future-you (or future-Stephen) understands the intent:

- **Constants over lookups.** The parent page ID and recurring event ID don't change. Hardcoding them here is faster, more reliable, and removes an entire class of "wrong page found by search" failure modes.
- **`recordings_list` over `search_meetings`.** Zoom's `search_meetings` returns empty results for some recent meetings even when the recording exists. `recordings_list` is the source of truth for what has a recording.
- **Markdown for the child page, ADF for the parent.** The child page body is unstructured prose — markdown is fine and reads better in transcripts when debugging. The parent page contains a table with multi-line cells, which markdown can't round-trip cleanly. Mixing the two formats per use-case is the most reliable approach.
- **Append at bottom, not insert at top.** The existing meeting notes table on the parent page reads top-to-bottom in chronological order. Maintaining that order means scanning the page tells the story of the team over time.
- **Don't overwrite.** A blown-away page is much worse than a "won't do" message. Always confirm before replacing existing content.
- **Prefer Zoom participants over calendar attendees.** Zoom tracks who actually showed up; calendar tracks who was invited. The parent table is supposed to reflect attendance, not invitations. Fall back to calendar only when Zoom doesn't expose participants.
