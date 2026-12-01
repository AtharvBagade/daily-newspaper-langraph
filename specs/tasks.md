# Implementation Plan

> Language: Python 3.12 with `uv`. The pipeline is a LangGraph `StateGraph` as described in the Architecture part of `design.md`.

Work top to bottom. A task is done when its tests pass. Tests never call live APIs or live models; use recorded responses and stubbed model output (a fake chat model that returns canned responses).

The renderer comes first, built against fixture data, so the page can be seen and refined before any backend exists. Later tasks produce the same data from real sources.

- [ ] 1. Build the renderer against fixture data
  - 1.1 Create the `uv` project, package layout and a test runner.
    - _Requirements: 14.5_
  - 1.2 Define the models the renderer consumes:
    - The story card, in two parts. The LLM-written part: title of at most 90 characters, summary, 3–6 tags, relevance 0–10 and relevance reason. The code-set part: original title, grounding (`article`, `readme` or `discussion_only`), image URL, source line data, and links with comment and point counts.
    - The edition: date, ready time, editor-line inputs, ranked stories, source-failure notes and theme.
    - Keep the LLM-written part as its own model so it can serve as the summary node's output schema.
    - _Requirements: 5.4, 6.1, 7.1, 10.1, 10.2_
  - 1.3 Write a fixture edition as JSON covering every case in `design.md`: all three relevance tiers, a story on two sources, a GitHub repository, stories with and without images, a discussion-only summary and a source failure.
    - _Requirements: 4.3, 6.3, 8.3, 12.2_
  - 1.4 Build the Jinja2 templates to `design.md`: colour tokens as CSS custom properties, self-hosted Sentient and IBM Plex Sans, header with editor line, story tiers by relevance with margin notes, tier C cards, source-failure notice and footer. Render one ranked list with no section headings.
    - _Requirements: 5.5, 8.3, 9.1, 9.2, 9.3, 10.2, 10.8, 12.2, 13.4_
  - 1.5 Apply the theme: write `data-theme` on `<html>` for `light` or `dark`, omit it for `system`, and switch tokens with `prefers-color-scheme`. Check both themes against the contrast table in `design.md`.
    - _Requirements: 18.2, 18.3, 18.4_
  - 1.6 Add a way to render the fixture to a local folder for previewing, e.g. `python -m newspaper.render fixtures/edition.json out/`.
  - 1.7 Write snapshot tests of the rendered HTML for the fixture in both themes.

- [ ] 2. Implement configuration loading and the CLI
  - Define the configuration model: ready time and timezone, lead time, settle window, per-source enable flag, command and minimum popularity, minimum relevance, maximum stories, interest profile, exclusions, the two model settings, `llm.max_concurrency` (default 2), retry settings (attempts for source and model calls, run retry attempts and delay), and the default theme (`system`, `light` or `dark`, default `system`).
  - Read secrets only from environment variables.
  - Fail at startup with a message naming the invalid setting.
  - Add `config.example.yaml`.
  - Add a CLI entry point `newspaper run --date YYYY-MM-DD`; it is wired to the graph in task 7.
  - Write tests for a valid config, a missing required field and an invalid value.
  - _Requirements: 1.2, 1.6, 2.3, 3.4, 3.5, 10.5, 10.6, 14.1, 14.2, 14.3, 15.2, 17.1, 17.2, 17.4, 18.1_

- [ ] 3. Create the storage layer
  - Create the `stories`, `items` and `editions` tables on startup if missing.
  - Add functions to insert items idempotently, look up canonical URLs already published, write a published edition's stories and edition row in one transaction, and query the tag vocabulary.
  - Write tests for idempotent inserts and the no-repeat lookup.
  - _Requirements: 4.1, 7.2, 11.1_

- [ ] 4. Define the source contract
  - Define the shared `Item` model and the `list_items(since, until, min_score, limit)` tool contract every source server must expose.
  - Write a reusable contract test any source server can run against itself.
  - _Requirements: 16.1_

- [ ] 5. Build the Hacker News source server
  - 5.1 Implement `list_items` using the Algolia HN Search API, returning only items inside the window and above the minimum score.
    - _Requirements: 2.1, 3.1, 3.2, 3.5_
  - 5.2 Implement `get_comments` using the HN Firebase API, and `get_article_text` with trafilatura, both capped in size.
    - _Requirements: 3.2, 6.3_
  - 5.3 Pass the contract test from task 4 using recorded API responses.
    - _Requirements: 16.1_

- [ ] 6. Define the graph state and skeleton
  - Define `EditionState` as in `design.md`, with `operator.add` reducers on `cards` and `skipped`.
  - Compute `since` and `until` from the edition's ready time, never from the current time.
  - Build the `StateGraph` with every node as a stub, the conditional edge that ends the run when `fetch` returns no items, and the `Send` fan-out from `enrich` to `summarize_story`.
  - Compile it with a `SqliteSaver` checkpointer in its own database file.
  - Write a test that runs the stubbed graph end to end and one that stops at `fetch` when every source fails.
  - _Requirements: 2.1, 2.2, 12.3_

- [ ] 7. Implement the `fetch` node and wire the CLI
  - Launch each enabled source server as a stdio MCP subprocess and call `list_items` with the window, one client session per source.
  - Retry temporary failures with exponential backoff up to `retries.source_attempts`; do not retry permanent errors; log each retry.
  - Record each failed source in `failed_sources` and continue with the others.
  - Wire `newspaper run --date` to invoke the graph on a new thread for that date, so a manual run replaces the edition.
  - Write tests with one failing stub server, a server that fails once then succeeds, and all servers failing.
  - _Requirements: 1.6, 1.7, 3.4, 12.1, 12.2, 12.3, 16.1, 17.1, 17.6, 17.7_

- [ ] 8. Implement the `group` and `filter` nodes
  - `group`: canonicalize URLs and group items with the same canonical URL into one story; items without a link become their own story.
  - `filter`: drop items below their source's minimum popularity and stories already published in an earlier edition.
  - Write table-driven tests for canonicalization, grouping and filtering.
  - _Requirements: 3.5, 4.1, 4.2, 4.3, 4.4, 11.1_

- [ ] 9. Implement the `enrich` node
  - Extract article text with trafilatura and fetch top comments and READMEs through the sources' MCP tools, all truncated.
  - Read the article's preview image if it declares one; never generate images.
  - Set each story's grounding from what was actually fetched: `article`, `readme` or `discussion_only`. The model never sets it.
  - Write tests for each grounding value, including an article that fails to fetch.
  - _Requirements: 6.3, 8.1, 8.2, 8.3, 8.4_

- [ ] 10. Implement the `summarize_story` node
  - 10.1 Use the LLM-written part of the story card from task 1.2 as the structured output schema, through `ChatOpenAI` pointed at the configured `base_url`.
    - _Requirements: 5.4, 6.1, 7.1, 10.1, 10.2, 15.1_
  - 10.2 Write the prompt with the title, summary, tag and relevance rules, including exclusions scoring 0. State which text the summary is based on. Write the relevance reason as a margin note, as `design.md` describes.
    - _Requirements: 5.1, 5.2, 5.3, 6.2, 6.3, 10.3_
  - 10.3 Pass the tag vocabulary (most-used 200 tags) in each `Send` payload so tags are reused.
    - _Requirements: 7.2, 7.3_
  - 10.4 On invalid output, re-ask once with the validation error, then return the story in `skipped` and log it.
    - _Requirements: 12.4, 17.3, 17.7_
  - 10.5 Attach a `RetryPolicy` for temporary model errors (timeouts, rate limits, connection errors, 5xx) with `max_attempts` from config, excluding permanent errors.
    - _Requirements: 17.2, 17.6_
  - 10.6 Cap parallel runs with `llm.max_concurrency` at invocation.

- [ ] 11. Implement the `rank` and `publish` nodes
  - `rank`: drop cards below the minimum relevance, order by relevance with popularity as the tie-breaker, cap at the maximum story count, never pad.
  - `publish`: build the edition model, compute the editor line from the interests the published stories match most often, render with the task 1 templates to `/YYYY-MM-DD/`, point the site root at the latest edition, show the source-failure notice from `failed_sources`, and write stories and edition row in one transaction.
  - Write tests that an excluded story never appears and that a quiet day produces a short edition.
  - _Requirements: 10.3, 10.4, 10.5, 10.6, 10.7, 12.2, 13.1, 13.2, 13.3, 13.4_

- [ ] 12. Checkpoint: end-to-end with Hacker News only
  - Run `newspaper run --date` against recorded HN data and a fake chat model with the editor node passing `rank` order through, and check the generated page by hand.

- [ ] 13. Build the GitHub source server
  - 13.1 Implement `list_items` with the GitHub Search API for repositories created or pushed in the window.
    - _Requirements: 3.1, 3.2_
  - 13.2 Store daily star snapshots and set the item score to stars gained in the last 24 hours; on the first run, use stars divided by repository age in days.
    - _Requirements: 3.3_
  - 13.3 Return the repository's social preview image as `image_url`, and implement `get_readme` and `get_article_text`, capped in size.
    - _Requirements: 6.2, 8.2_
  - 13.4 Pass the contract test from task 4.
    - _Requirements: 16.1_

- [ ] 14. Build the Lobsters source server
  - Implement `list_items` from the hottest and newest JSON endpoints, filtering by creation time, plus `get_comments` and `get_article_text`.
  - Pass the contract test from task 4.
  - Write a test where the same link appears on HN and Lobsters and renders as one story with both discussion links.
  - _Requirements: 3.1, 3.2, 4.1, 4.3, 16.1_

- [ ] 15. Implement the `editor` agent node
  - Build the tool-calling agent over the configured editor model, with tools loaded through `langchain-mcp-adapters` and filtered to `get_comments`, `get_readme` and `get_article_text`.
  - Enforce `editor.max_tool_calls` with the recursion limit, and attach the same `RetryPolicy` as task 10.5.
  - Validate `EditorOutput`: drop any story id that was not in the input. If the editor fails after retries, fall back to the `rank` order.
  - Write tests that an unknown story id is dropped and that an editor failure still publishes the edition.
  - _Requirements: 10.4, 15.1, 15.2, 17.2_

- [ ] 16. Implement resume after failure
  - When a run fails before publishing, re-invoke the graph on the same thread after `retries.run_delay_minutes`, up to `retries.run_attempts`, and log each retry.
  - Write a test where one `summarize_story` run fails mid fan-out: on resume, only that story is summarized again.
  - Delete checkpoints older than 14 days at startup.
  - _Requirements: 17.4, 17.5, 17.7_

- [ ] 17. Add scheduling
  - Run a long-lived process that invokes the graph at the ready time minus the lead time, in the configured timezone, picking up changed values from the next run.
  - Log each run's start, finish and duration; if it finishes after the ready time, publish then and log how late it was. Until then the root keeps showing the previous edition.
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5_

- [ ] 18. Package for self-hosting
  - Add a Dockerfile and a Compose file with the newspaper service and a static file server sharing the `/data` volume.
  - Write a README covering configuration, environment variables, starting with one command, and reaching a local model on the host.
  - _Requirements: 14.4, 14.5_

- [ ] 19. Checkpoint: fresh-clone test
  - From a fresh clone, follow only the README, set the lead time to 1 minute and the ready time 3 minutes ahead, and confirm the edition is in the browser by the ready time without manual action.
  - _Requirements: 1.1, 1.2, 14.4, 14.5_
