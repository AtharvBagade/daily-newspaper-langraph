# Design Document

## Overview

This is the LangGraph implementation of Daily Newspaper. It shares its requirements and reader-facing design with the plain-Python version in [daily-newspaper](https://github.com/AtharvBagade/daily-newspaper); only the architecture differs.

This document has two parts:

- **Architecture:** the LangGraph pipeline, MCP sources, retries, checkpointing and storage.
- **UI design:** the edition page's layout, typography, colour, components, copy and theming. It is the source of truth for the HTML templates.

## Architecture

The pipeline is a LangGraph `StateGraph`. Most nodes are plain Python with no model inside. Two nodes call a model: `summarize_story`, which runs once per story in parallel, and `editor`, the only agentic node. Sources stay MCP servers. The orchestrator calls their `list_items` tool from code, and only the editor gets their drill-down tools.

### Graph

```
START
  │
  ▼
fetch ──(no items from any source)──► END   (edition not published)
  │
  ▼
group ──► filter ──► enrich
                       │
                       │  Send(...) once per story, run in parallel
                       ▼
                 summarize_story ×N
                       │  results merged into state
                       ▼
                     rank ──► editor ──► publish ──► END
                                │  ▲
                                ▼  │
                         drill-down MCP tools
                         (get_comments, get_readme, get_article_text)
```

| Node | Kind | Reads | Writes | Requirements |
| --- | --- | --- | --- | --- |
| `fetch` | Code + MCP client | window, source config | `items`, `failed_sources` | 2.1, 2.2, 3.1–3.5, 12.1–12.3, 16.1, 17.1, 17.6 |
| `group` | Code | `items` | `stories` | 4.1–4.4 |
| `filter` | Code + SQLite | `stories` | `stories` | 3.5, 11.1 |
| `enrich` | Code + HTTP | `stories` | `stories` with text, comments, image, grounding | 6.3, 8.1–8.4 |
| `summarize_story` | LLM, fan-out | one story, interests, tag vocabulary | `cards` or `skipped` | 5.1–5.4, 6.1–6.3, 7.1–7.3, 10.1–10.3, 12.4, 17.2, 17.3 |
| `rank` | Code | `cards` | `ranked` | 10.4–10.7 |
| `editor` | Agent with MCP tools | `ranked` | `final` | 10.4, 15.2 |
| `publish` | Code + renderer | `final`, `failed_sources` | HTML files, `editions` row | 12.2, 13.1–13.4 |

### State

```python
class EditionState(TypedDict):
    edition_date: date
    ready_at: datetime                  # ready time T in the configured timezone
    since: datetime                     # T - settle_hours - 24h
    until: datetime                     # T - settle_hours
    items: list[Item]
    failed_sources: list[SourceFailure] # name, attempts, last error
    stories: list[Story]                # grouped items plus enrichment
    cards: Annotated[list[StoryCard], operator.add]       # fan-in reducer
    skipped: Annotated[list[SkippedStory], operator.add]  # fan-in reducer
    ranked: list[StoryCard]
    final: list[StoryCard]
```

`cards` and `skipped` use an `operator.add` reducer, so each parallel `summarize_story` run appends its result and LangGraph merges them.

### Fan-out for the summary pass

- A conditional edge after `enrich` returns one `Send("summarize_story", {...})` per story. Each carries the story, the interest profile and the tag vocabulary (the 200 most-used tags), not the whole state.
- Parallelism is capped by `llm.max_concurrency` (new config key, default 2), passed as the graph's `max_concurrency` at invocation. A local model on one machine gains little beyond 2–4.
- `summarize_story` asks the model for the LLM-written part of the story card. If the output fails validation, it re-asks once with the validation error included, then returns `{"skipped": [...]}` instead of a card (Requirements 12.4, 17.3).
- Grounding is never in the model's output. `enrich` sets it from what was actually fetched.

### Editor agent

- Built with LangChain's prebuilt tool-calling agent (`create_agent`; check the current API when implementing) over an OpenAI-compatible chat model (`ChatOpenAI` with `base_url`, so Ollama and hosted APIs both work).
- Tools come from the MCP source servers through `langchain-mcp-adapters` (`MultiServerMCPClient`), filtered to the drill-down tools only. `list_items` is never given to the agent.
- The tool-call cap (`editor.max_tool_calls`) is enforced with the agent's recursion limit.
- The agent returns `EditorOutput` (`order`: story ids, `revised`: rewritten cards). Code then checks that every id was in its input and drops any that weren't, which enforces "must not add stories".
- If the editor fails after its retries, `publish` uses the `rank` order unchanged rather than failing the edition.

### MCP sources

Every source server exposes the same `list_items` tool and returns the same `Item` shape, so `fetch` contains no source-specific parsing.

```python
class Item(BaseModel):
    source: str              # "hn" | "github" | "lobsters"
    source_id: str
    url: str | None          # external link; None for text-only posts
    discussion_url: str | None
    title: str               # original title, unmodified
    body: str | None         # self-post text or repo description
    score: int               # points (HN, Lobsters) or stars gained in 24h (GitHub)
    comment_count: int
    created_at: datetime     # UTC
    author: str | None
    image_url: str | None    # GitHub social preview; None elsewhere
```

| Tool | Exposed by | Called by | Arguments | Returns |
| --- | --- | --- | --- | --- |
| `list_items` | Every server | `fetch` (code) | `since, until, min_score, limit` | `list[Item]` created in `[since, until)` with `score >= min_score` |
| `get_comments` | hn, lobsters | `enrich` (code), `editor` (agent) | `source_id, top_n=20, max_depth=2` | Top comments as text, at most 4,000 tokens |
| `get_readme` | github | `enrich` (code), `editor` (agent) | `repo, max_tokens=3000` | README text, truncated |
| `get_article_text` | Every server | `editor` (agent) | `url, max_tokens=4000` | Extracted article text, or an error. `enrich` extracts articles itself with trafilatura. |

Source APIs:

| Source | API | Notes |
| --- | --- | --- |
| hn | Algolia HN Search API for items; HN Firebase API for comments | No auth |
| github | REST Search API: repositories created or pushed in the window, sorted by stars | `GITHUB_TOKEN`. No official trending API; do not scrape github.com/trending. `score` = stars gained in 24h from the server's own daily `star_snapshots` table; first run uses stars ÷ repo age in days |
| lobsters | `/hottest.json`, `/newest.json`, `/s/<id>.json` | No auth; filter by `created_at` client-side |

Servers run as stdio subprocesses launched from `sources.<name>.command`. `fetch` opens one MCP client session per source, so one failing server never blocks the others.

### Retries

| Failure | Mechanism | Requirements |
| --- | --- | --- |
| Temporary source error | `fetch` retries each source call with exponential backoff up to `retries.source_attempts`; after that the source goes into `failed_sources` | 17.1, 12.1 |
| Temporary model error | LangGraph `RetryPolicy` on `summarize_story` and `editor`: `max_attempts = retries.model_attempts`, exponential backoff, `retry_on` limited to timeouts, rate limits, connection errors and 5xx | 17.2 |
| Invalid model output | Inside `summarize_story`: one re-ask with the validation error, then skip | 17.3 |
| Permanent error (bad key, 404) | Excluded from `retry_on`; fails at once | 17.6 |
| Whole run fails | Scheduler re-invokes the graph on the same thread after `retries.run_delay_minutes`, up to `retries.run_attempts`; the checkpointer resumes it (below) | 17.4, 17.5 |

Every retry is logged with node, attempt number and reason (17.7).

### Checkpointing and resume

- Checkpointer: `SqliteSaver` from `langgraph-checkpoint-sqlite`, in its own file `/data/checkpoints.db`, kept apart from the app database.
- Thread id: `edition-<YYYY-MM-DD>-<n>`, where `n` counts runs for that date.
- **Automatic retry** re-invokes the same thread. LangGraph resumes from the last completed step. Within the fan-out, summaries that already succeeded were saved as pending writes, so only the failed ones run again. This is how Requirement 17.5 is met without custom skip logic.
- **Manual run** (`newspaper run --date`) starts a new thread with the next `n`, so it regenerates the edition from scratch and replaces it (Requirement 1.7).
- Checkpoints older than 14 days are deleted at startup.

### Storage

The app database (`/data/newspaper.db`) keeps what must outlive a run: which stories were published (no repeats), the tag vocabulary, and edition status. Run-in-progress state lives only in the checkpointer.

```sql
CREATE TABLE stories (           -- one card; may group several items about the same thing
  id INTEGER PRIMARY KEY,
  canonical_url TEXT UNIQUE,
  edition_date TEXT,             -- NULL until published
  card JSON,                     -- full story card, including tags
  relevance REAL,
  final_rank INTEGER
);

CREATE TABLE items (             -- one post on one source
  id INTEGER PRIMARY KEY,
  story_id INTEGER REFERENCES stories(id),
  source TEXT NOT NULL,
  source_id TEXT NOT NULL,
  canonical_url TEXT,
  raw JSON NOT NULL,
  fetched_at TEXT NOT NULL,
  UNIQUE (source, source_id)
);

CREATE TABLE editions (date TEXT PRIMARY KEY, generated_at TEXT, status TEXT, notes JSON);
```

`publish` writes `stories` and `editions` in one transaction. Tag vocabulary:

```sql
SELECT t.value AS tag, COUNT(*) AS uses
FROM stories, json_each(stories.card, '$.tags') AS t
WHERE stories.edition_date IS NOT NULL
GROUP BY t.value ORDER BY uses DESC LIMIT 200;
```

Canonical URL: lowercase host, strip `www.`, tracking parameters (`utm_*`, `ref`, `fbclid`), trailing slash and fragment; GitHub URLs reduce to `github.com/<owner>/<repo>`.

### Scheduling and deployment

- A long-running process uses APScheduler with a cron trigger at the ready time minus `schedule.lead_minutes`, in `schedule.timezone`. Each trigger invokes the compiled graph.
- Docker Compose with two services sharing `/data`: `newspaper` (scheduler, graph, MCP source subprocesses, both SQLite files, writes HTML to `/data/site`) and `web` (Caddy serving `/data/site` read-only on port 8080).

### Dependencies

`langgraph`, `langgraph-checkpoint-sqlite`, `langchain-openai`, `langchain-mcp-adapters`, `mcp`, `pydantic`, `httpx`, `trafilatura`, `jinja2`, `apscheduler`, `pyyaml`.

## UI design

Reference mock-ups: [Design canvas](https://claude.ai/artifact/2A2Z8p5wpzmWfBueyS1BS9), boards **Edition page, Sentient headlines** (light) and **Edition page, Sentient headlines, dark**.

### Design principles

1. **Relevance sets the scale.** How closely a story matches the reader's interests decides how large it is set. There are no relevance bars, badges or meters; the layout itself is the ranking.
2. **Reading comes first.** Body text is set for comfortable reading: at most about 70 characters per line, generous line height, high contrast.
3. **One accent.** Orange is used only for relevance scores and the source-failure notice. Everything else is ink, greys and link blue.
4. **Plain sentences over chrome.** Source, popularity and links are written as short sentences ("184 comments on Hacker News"), not badges, pills or icon rows.

## Theming

The page supports a light and a dark theme. The default is set in configuration:

```yaml
theme:
  default: system   # system | light | dark
```

| Value | Behaviour |
| --- | --- |
| `system` (default) | Follows the reader's operating-system setting via `prefers-color-scheme`. |
| `light` | Always light. |
| `dark` | Always dark. |

Implementation:

- All colours are CSS custom properties on `:root`. The light values are the defaults.
- The renderer writes `data-theme="light"` or `data-theme="dark"` on `<html>` when `theme.default` is `light` or `dark`, and omits it for `system`.
- CSS:

```css
:root { /* light tokens */ }
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) { /* dark tokens */ }
}
:root[data-theme="dark"] { /* dark tokens */ }
```

- No JavaScript and no in-page theme toggle.

## Colour tokens

| Token | Role | Light | Dark |
| --- | --- | --- | --- |
| `--bg` | Page background | `#F3F5F8` | `#10151F` |
| `--ink` | Headlines, date, strong text | `#1B2433` | `#E6EAF2` |
| `--body` | Summaries | `#26304A` | `#C9D1DE` |
| `--note` | Editor line, margin notes | `#3A4458` | `#B9C2D2` |
| `--muted` | Source line, "Posted as", footer | `#56607A` | `#9AA4B8` |
| `--link` | Links | `#2346A8` | `#8FB0FF` |
| `--link-hover` | Link hover | `#16307A` | `#B5CBFF` |
| `--accent` | Large score numerals, failure notice border, focus ring | `#E4572E` | `#F0714A` |
| `--accent-text` | Score text below 24px | `#B83F1A` | `#F0714A` |
| `--warning-text` | Discussion-only note | `#8A3A1C` | `#F2A27E` |
| `--surface` | Tags | `#E3E8F0` | `#1F2838` |
| `--rule` | Dividers | `#D6DCE6` | `#2A3446` |
| `--notice-bg` | Source-failure notice background | `#FFFFFF` | `#1B2332` |

Contrast against `--bg` (WCAG 2.1):

| Pair | Light | Dark | Requirement |
| --- | --- | --- | --- |
| `--ink` | 14.3:1 | 15.2:1 | 4.5:1 |
| `--body` | 12.0:1 | 11.9:1 | 4.5:1 |
| `--note` | 9.0:1 | 10.2:1 | 4.5:1 |
| `--muted` | 5.7:1 | 7.3:1 | 4.5:1 |
| `--link` | 7.7:1 | 8.6:1 | 4.5:1 |
| `--accent` (24px and larger only) | 3.4:1 | 6.2:1 | 3:1 |
| `--accent-text` | 5.1:1 | 6.2:1 | 4.5:1 |
| `--warning-text` | 7.1:1 | 8.9:1 | 4.5:1 |

`--accent` is too light for small text in the light theme. Anything under 24px uses `--accent-text`.

## Typography

| Family | Use | Weights | Source |
| --- | --- | --- | --- |
| Sentient | Date, headlines, score numerals, editor line, margin notes | 500, 700, italic 400, italic 500 | Self-hosted WOFF2 from Fontshare. ITF Free Font License permits self-hosting via `@font-face`. |
| IBM Plex Sans | Summaries, source lines, tags, links, notices, footer | 400, 500, 600 | Google Fonts, or self-hosted |

Fallbacks: `Sentient, Georgia, serif` and `'IBM Plex Sans', system-ui, sans-serif`. All faces use `font-display: swap`.

### Type scale

| Element | Family | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Date (h1) | Sentient | `clamp(56px, 11vw, 132px)` | 700 | 0.92 | -0.03em |
| Editor line | Sentient italic | 22px | 400 | 1.45 | 0 |
| Lead headline (rank 1) | Sentient | `clamp(32px, 4.4vw, 50px)` | 700 | 1.1 | -0.015em |
| Tier A headline | Sentient | `clamp(28px, 3.6vw, 40px)` | 700 | 1.1 | -0.015em |
| Tier B headline | Sentient | 30px | 700 | 1.1 | -0.015em |
| Tier C headline | Sentient | 22px | 700 | 1.2 | 0 |
| Score numeral, tier A | Sentient italic | 88px | 500 | 0.85 | 0 |
| Score numeral, tier B | Sentient italic | 56px | 500 | 0.85 | 0 |
| Margin note | Sentient italic | 16px | 400 | 1.45 | 0 |
| Summary, tier A | Plex | 18px | 400 | 1.65 | 0 |
| Summary, tiers B and C | Plex | 16px / 15px | 400 | 1.6 | 0 |
| Source line | Plex | 14px (13px in C) | 400 | 1.4 | 0 |
| "Posted as" line | Plex | 13px (12px in C) | 400 | 1.4 | 0 |
| Tags | Plex | 12px | 400 | 1.4 | 0 |
| Links | Plex | 14px | 400 | 1.4 | 0 |

Summaries are capped at `max-width: 680px` to keep lines under about 75 characters.

## Layout

Page container: `max-width: 1040px`, centred, padding `48px 24px 72px`. Vertical gap between header, stories and footer: 64px.

```
┌──────────────────────────────────────────────────────────┐
│ Daily Newspaper                       Yesterday's paper  │
│                                                          │
│ Monday,                                                  │
│ 30 November                          (date, h1)          │
│ Today leans toward LLM internals and Go. …  (editor line)│
├──────────────────────────────────────────────────────────┤
│ [source-failure notice, only when a source failed]       │
├────────────┬─────────────────────────────────────────────┤
│ 9 / 10     │ On Hacker News and Lobsters                 │
│ margin     │ HEADLINE (tier A)                           │
│ note       │ Posted as "…"                               │
│            │ [image, full width]                         │
│            │ Summary …                                   │
│            │ tags · links                                │
├────────────┼─────────────────────────────────────────────┤
│ 8 / 10     │ Headline (tier B)                           │
│ note       │ [image, max 420px]  summary  tags  links    │
├────────────┴─────────────────────────────────────────────┤
│ ┌──────────────────────┐  ┌──────────────────────┐       │
│ │ tier C card          │  │ tier C card          │       │
│ └──────────────────────┘  └──────────────────────┘       │
├──────────────────────────────────────────────────────────┤
│ footer                                                   │
└──────────────────────────────────────────────────────────┘
```

### Relevance tiers

Every story is placed in a tier by its relevance score. Stories keep their rank order: tiers A and B render as one column in rank order, then tier C as a grid in rank order.

| Tier | Score | Layout | Score display | Image |
| --- | --- | --- | --- | --- |
| A | 9–10 | Margin note column + main column | 88px numeral in margin | Full width of main column |
| B | 7–8 | Margin note column + main column | 56px numeral in margin | Up to 420px wide |
| C | 5–6 | Grid card, `repeat(auto-fit, minmax(280px, 1fr))`, gap 40px 48px | Inline: "6 / 10." before the note, `--accent-text` | Full card width, above the source line |

The rank 1 story uses the lead headline size regardless of tier. Stories scoring under the configured minimum relevance are not shown (Requirement 10.5).

### Story row (tiers A and B)

- A flex row with `flex-wrap: wrap` and gap `12px 48px`.
- Margin column: `flex: 0 1 190px`. Main column: `flex: 999 1 460px; min-width: 0`.
- Vertical gap between stories: 72px.
- On narrow screens the margin column wraps above the main column and reads as an intro note.

### Responsive behaviour

- No fixed widths except `max-width` caps. Everything reflows at 360px.
- The date scales with `clamp()` and breaks onto two lines ("Monday," / "30 November").
- Tier C collapses to one column below about 650px.

## Components

### Header

- Top row: paper name (Plex 14px, 600, `--ink`) on the left, "Yesterday's paper" link on the right. The link is omitted on the first edition.
- Date as the page's `h1`, formatted `{Weekday},` newline `{D Month}`.
- Editor line, generated in code (not by the LLM):
  - `Today leans toward {A} and {B}.` where A and B are the interests matched most often by the published stories. With one dominant interest: `Today leans toward {A}.`
  - Followed by: `{N} stories from {M} posts on {sources}, ready at {ready time}.` Numbers under 10 are written as words.

### Source-failure notice

- Shown only when a source failed (Requirement 12.2). `role="status"`.
- 2px `--accent` border, 10px radius, `--notice-bg` background, Plex 15px.
- Copy: `{Source} didn't respond after {N} attempts, so today's paper uses {remaining sources} only.`

### Margin note (tiers A and B)

- Score numeral: `{score}` in Sentient italic, `--accent`, followed by ` / 10` at 18px in `--muted`.
- Note: the story card's `relevance_reason`, one sentence, Sentient italic 16px, `--note`.
- Pass 1 must write the reason as a margin note: lead with the matched interest in the reader's own words, then why. Example: "You follow LLM internals, and this walks through KV-cache memory one step at a time."

### Story main column

Order of elements:

1. Source line (`--muted`):
   - Discussion sources: `On Hacker News`, `On Hacker News and Lobsters`.
   - GitHub: `On GitHub, {N} new stars today`.
2. Headline: the rewritten title, linked to the source. Link colour is `--ink`, no underline.
3. `Posted as "{original title}"` (Requirement 5.5).
4. Discussion-only note, shown when the story's grounding is `discussion_only` (Requirement 6.3): "The article couldn't be fetched, so this summary comes from the comments." in `--warning-text`, 13px, 500. Grounding is set by the enrich step from what was actually fetched, never by the model, so the note cannot be dropped by a model mistake.
5. Image, when available (Requirement 8): `aspect-ratio: 1200 / 630`, `object-fit: cover`, 10px radius, descriptive `alt` text. No placeholder when absent.
6. Summary.
7. Tags: 12px Plex on `--surface`, 6px radius, padding `3px 9px`, gap 6px.
8. Links row, gap `6px 22px`:
   - Source link: `Read the post`, `Read the paper`, `Read the postmortem` or `View the repository`, by source type; `Open the original link` when the article couldn't be fetched.
   - One per discussion: `{comments} comments and {points} points on {Source}`, e.g. "184 comments and 612 points on Hacker News" (Requirement 9.2). The mock-ups show comments only; points are required.

### Tier C card

- Top border 1px `--rule`, padding-top 20px, vertical gap 10px.
- Same elements as the main column, plus the inline score and note after the summary: "**6 / 10.** Systems programming, two opposite answers to one question."

### Footer

- 1px `--rule` top border, Plex 14px, `--muted`.
- Copy: "The closer a story matches what you follow, the bigger it's set. Stories scoring under {min_relevance} were left out."

## Interaction and accessibility

- Every link has a visible focus ring: `outline: 2px solid var(--accent); outline-offset: 3px`.
- Links are underlined (1px, offset 3px) except headline links, which are identified by size and position.
- Stories are an ordered list (`<ol>`), so screen readers announce rank.
- Images carry descriptive `alt` text from the source when available, otherwise "Preview image for {title}".
- No motion.

## Requirement traceability

| Requirement | Where in this design |
| --- | --- |
| 5.1–5.4 Factual titles | Story headline |
| 5.5 Original title | "Posted as" line |
| 6.3 Discussion-only label | Discussion-only note |
| 7.1 Tags | Tags |
| 8.1–8.3 Images | Image rules; no placeholder when absent |
| 9.1–9.3 Story details | Source line, links row |
| 10.2 Relevance reason | Margin note and tier C note |
| 10.4, 10.8 Ranked list | Relevance tiers, rank order preserved, no section headings |
| 12.2 Source-failure note | Source-failure notice |
| 13.1–13.3 Web delivery | Header navigation |
| 13.4 Editor line | Header |
| 18.1–18.2 Theme | Theming |
