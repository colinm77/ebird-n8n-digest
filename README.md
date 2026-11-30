# eBird Digest & Slack Chat Agent (n8n)

A multi-agent n8n system that turns eBird Rare Bird Alert emails and Google Calendar into one Slack digest, saves every sighting as a structured record, and lets you ask a Slack bot for the full details of any bird.

> _"@eBird Buddy tell me about the Magnolia Warbler in Santa Cruz"_
> → count, time, exact location, observer, confirmed status, photos, full comments, and a link to the eBird checklist.

**Full write-up:** [read the write-up](https://colinm77.github.io/ebird-n8n-digest/docs/write-up.html), which covers the problem, design decisions, challenges and results.

![Daily Digest workflow in n8n](docs/images/daily-digest.png)

## The problem

eBird sends one long Rare Bird Alert email per county per day. With about 10 Northern California counties, that is too much to read each morning, and the details you need in the field (exact location, photos, comments) are buried deep in each email. An AI summary is easier to read, but it throws those details away.

## What it does

1. **Digest.** Runs hourly from 10 AM to 1 PM. A Calendar agent and an eBird agent run in parallel, and a synthesizer agent merges them into one Slack post with *Upcoming Events* and *Ebird Alerts* sections. The calendar is included only on the 10 AM run. Later runs post only newly arrived alerts, and a run with nothing new posts nothing.
2. **Sighting memory.** Every sighting in every alert email (about 180 a day) is parsed into a 19-field record and saved to Google Sheets, deduplicated across days. Records older than 9 days are deleted automatically.
3. **Chat drill-down.** @mention the bot in a digest's Slack thread and it looks up the matching sightings and replies with the full details. Follow-up questions in the same thread keep their context.
4. **Error alerts.** If any workflow fails, a Slack message names the workflow, the failed node and the error, with a link to the execution.

## Workflows

| File | Workflow | How it runs |
|---|---|---|
| [`workflows/daily-digest.json`](workflows/daily-digest.json) | Daily Digest 2 with ebird memory | Schedule: hourly 10 AM–1 PM |
| [`workflows/ebird-chat.json`](workflows/ebird-chat.json) | EBird Chat | Slack @mention |
| [`workflows/search-sightings.json`](workflows/search-sightings.json) | Search_Sightings | Called by the chat agent as a tool |
| [`workflows/digest-error-alert.json`](workflows/digest-error-alert.json) | Digest Error Alert | Error Trigger, on any failure |

All four share one Google Sheet with two tabs: `Sheet1` (digest log) and `Sightings`.

## Architecture

```mermaid
flowchart LR
  subgraph A["1 · Daily Digest (hourly 10 AM–1 PM)"]
    CFG[Orchestrator / Guardrails / Digest history + high-water mark] --> G[Gmail: eBird label] --> F[Filter: only emails newer than high-water mark]
    F --> P[Parse Sightings - JS] --> SS[(Sightings tab)]
    F --> S1[Extract Species Summary] --> AG1[eBird agent]
    CFG --> IF{10 AM run?} --> CAL[Google Calendar] --> AG2[Calendar agent]
    AG1 --> M[Merge / Aggregate: skip if nothing new]
    AG2 --> M
    M --> SYN[Synthesizer agent] --> SL[Slack: post digest] --> LOG[(Sheet1: digest log, slack_ts, high-water mark)]
    LOG --> CLN[Delete sightings older than 9 days]
  end
  subgraph B["2 · EBird Chat (Slack @mention)"]
    T[Slack Trigger] --> RL[Read Digest Log] --> RD[Resolve Digest Date]
    RD --> AGT[AI Agent + memory per thread] --> R[Slack: reply in thread]
  end
  subgraph C["3 · Search_Sightings (tool)"]
    WT[Workflow Trigger] --> RS[Read Sightings] --> FS[Filter Sightings - JS]
  end
  AGT -. tool call .-> WT
  SS -.-> RS
  LOG -.-> RL
  E[4 · Digest Error Alert] -. watches .-> A
```

### 1. Daily Digest

| Stage | What it does |
|---|---|
| Orchestrator / Guardrails | One config node read by every downstream node. Guardrails stop the run with a clear error if the Slack channel ID is invalid or every source is switched off. |
| Format History / State Management | Loads the last 7 digests from `Sheet1` so calendar events can be tagged [New] or [Recurring], and finds the high-water mark: the arrival time of the newest email already processed. |
| eBird path | `Fetch eBird alerts` (Gmail label) → `Filter` keeps only emails newer than the high-water mark → `Extract Species Summary` → `Ebird Alerts Summary` agent writes one section per county with the time its alert arrived. |
| Sightings path | The same `Filter` output goes to `Parse Sightings` (JavaScript, no LLM), which turns each email into one record per sighting. `Save_sightings` upserts them on a unique `key` (checklist ID + species). |
| Calendar path | `Calendar Enabled?` lets the calendar run only on the 10 AM run → `Fetch calendar events` → `Calendar Summarizer Agent`. |
| Merge → Aggregate | Combines whatever ran. If neither agent ran, it returns nothing, so no empty digest is posted. |
| Synthesizer Agent → Slack → Sheet | Writes one digest (every county kept verbatim), posts it, and logs the digest, its Slack message ID (`slack_ts`) and the new high-water mark to `Sheet1`. |
| Cleanup | `Read all sightings` → `Find old Rows` → `Delete rows` removes sightings older than 9 days from the top of the `Sightings` tab. |

### 2. EBird Chat

| Node | What it does |
|---|---|
| Slack Trigger | Fires when the bot is @mentioned in the digest channel. |
| Read Digest Log → Resolve Digest Date | A reply in a digest thread is mapped to that digest's date (`thread_ts` = `slack_ts`). Anything else uses the latest digest. |
| AI Agent | Must call the search tool for every sighting question and answer only from its results. **Simple Memory** is keyed by Slack thread, so follow-ups work. |
| `search_sightings` tool | The model fills in `species` and `county`. The workflow sets `date`, so the model can't search the wrong day. |
| Reply in thread | Posts the answer in the same thread. |

### 3. Search_Sightings

Reads the `Sightings` tab and filters it in JavaScript: case-insensitive partial matches on species and county, within the 7 days up to the digest date. It returns either up to 10 full sightings (species given) or up to 40 one-line species summaries (no species), so the model never sees the whole sheet.

### 4. Digest Error Alert

An Error Trigger workflow set as the error workflow of the other three. It posts the failed workflow, node, error message and an execution link to a Slack errors channel.

## Design decisions

- **Structured lookup instead of a vector database.** Questions name a specific species, county and date, so exact filters on structured rows are more accurate and simpler than embeddings.
- **Code where it can be deterministic, AI where it adds value.** Parsing, deduplication, date handling and search are plain JavaScript with zero token cost. The models only summarize and write answers.
- **Grounded answers.** The chat agent must use the search tool, and the workflow, not the model, fixes the date range.
- **Process each email once.** The high-water mark means hourly runs never repost an alert, and a failed run is picked up by the next one automatically.
- **Cost and model choice.** AI runs only when there is work to do: the eBird agent only when new emails have arrived, the calendar agent once a day, and the synthesizer not at all when nothing is new. The simple calendar summary uses `gpt-4o-mini`. A larger model (`gpt-6-luna`) follows the eBird formatting and summarizing instructions better, so it runs the eBird agent, synthesizer and chat agent. The whole system costs under $0.30 a month in OpenAI usage.
- **Memory separate from facts.** Chat memory is short and per thread; the sheet is the single source of truth.

## Data model: `Sightings` tab

`key` (checklist ID + species) · `date_run` · `county` · `species` · `sci_name` · `count` · `confirmed` · `obs_date` · `obs_datetime` · `observer` · `location` · `lat` · `lng` · `map_url` · `checklist_url` · `comments` · `email_date` · `email_id` · `media`

## Setup

1. **Import** the four JSON files into n8n.
2. **Google Sheet:** create `Sheet1` with columns `Date`, `Digest`, `date_iso`, `slack_ts`, `last_email_received_ms`, `last_email_received`, and a `Sightings` tab with the columns above. Format date and ID columns as plain text.
3. **Replace the placeholders** in the workflows:
   - `YOUR_GOOGLE_SHEET_ID`: every Google Sheets node
   - `YOUR_DIGEST_CHANNEL_ID`: `Orchestrator` (`outputChannelId`), `Send Digest to Slack`, `Slack Trigger`, `Reply in thread`
   - `YOUR_ERRORS_CHANNEL_ID`: `Digest Error Alert`
   - `YOUR_CALENDAR_EMAIL`: `Orchestrator` (`calendarEmail`) and `Fetch calendar events`
   - `YOUR_EBIRD_GMAIL_LABEL_ID`: `Fetch eBird alerts`
   - `YOUR_SEARCH_SIGHTINGS_WORKFLOW_ID`: re-select `Search_Sightings` in the chat workflow's `search_sightings` tool node
   - `userProfile` in `Orchestrator`

   Guardrails stops the digest with a clear error until the channel ID is set.
4. **Credentials:** Gmail, Google Calendar, Google Sheets, OpenAI, and two Slack apps: the digest poster, and a chat bot with the scopes `app_mentions:read`, `chat:write`, `channels:history` and `channels:read`.
5. **Slack bot:** enable Event Subscriptions with the `app_mention` event, set the Request URL to the `EBird Chat` production webhook, and invite the bot to the channel.
6. **Error workflow and timezone:** in each of the other three workflows, set **Settings → Error Workflow** to `Digest Error Alert`. Set the Daily Digest workflow's timezone to yours, since the calendar check compares the run hour to 10.
7. **Publish** `Digest Error Alert` and `Search_Sightings` first, then `EBird Chat`, then the Daily Digest.

## Limitations and next steps

- **Isolation:** a calendar error stops the whole run, including the eBird section. Next: let each source fail on its own and still post the rest.
- The bot responds only to @mentions.
- Simple Memory resets when n8n restarts; Postgres Chat Memory would keep conversations.
- The parser assumes eBird's plain-text alert format.
- Next: voice access from a phone for use in the field.
