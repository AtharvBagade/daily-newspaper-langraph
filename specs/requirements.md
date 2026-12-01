# Requirements Document

## Introduction

Daily Newspaper is a self-hostable service that produces one personal engineering newspaper per day. At a time the reader chooses, it collects posts from developer communities, picks the stories most relevant to the reader's interests, and publishes them as a web page. Each story has a factual title, a summary grounded in the source, tags, an image when one exists, and links to the source and its discussions.

The reader of an instance is a single person. Anyone can run their own instance and configure it for themselves.

Out of scope for v1: Reddit (its public API and RSS are closed to new developers and scraping breaks its terms), multiple readers per instance, accounts or login, comments or reactions, email, push notifications, PDF, mobile apps, and AI-generated images.

## Glossary

- **Edition**: the newspaper generated for one date.
- **Source**: a developer community the system collects from (Hacker News, GitHub, Lobsters).
- **Item**: one post on one source, such as a single Hacker News thread.
- **Story**: one entry in an edition. A story groups every item that links to the same thing.
- **Discussion**: the comment thread for an item on its source.
- **Settle window**: how old an item must be before it is eligible, so that its score and discussion have matured.
- **Interest profile**: the reader's list of interests (each with a weight) and exclusions.
- **Relevance**: a 0–10 score for how well a story matches the interest profile.

## Requirements

### Requirement 1: Scheduled generation

**User Story:** As a reader, I want each day's edition ready at a time I choose, so that it is waiting when I sit down to read.

#### Acceptance Criteria

1. The system SHALL treat the configured time, in the configured timezone, as the time by which the day's edition must be published (the ready time).
2. The system SHALL start generating each edition a configurable lead time before the ready time, defaulting to 20 minutes, without manual action.
3. WHEN the reader changes the ready time or the lead time THEN the system SHALL use the new values from the next run onward.
4. IF a run has not finished by the ready time THEN the system SHALL keep showing the previous edition, publish the new edition as soon as the run finishes, and log how late it was.
5. The system SHALL log each run's start time, finish time and duration, so the reader can tell whether the lead time is long enough.
6. WHEN an operator requests a run for a specific date THEN the system SHALL generate the edition for that date on demand.
7. IF an edition already exists for a date and an operator requests a run for that date THEN the system SHALL replace the existing edition.

### Requirement 2: Coverage window

**User Story:** As a reader, I want each edition to cover posts whose discussions have matured, so that ranking reflects real interest rather than early votes.

#### Acceptance Criteria

1. For an edition with ready time T, the system SHALL consider only items created in the 24 hours ending at T minus the settle window.
2. The system SHALL compute the window from the ready time, not from when the run starts, so that early starts and retries cover the same items.
3. The system SHALL make the settle window configurable in hours, defaulting to 24.

### Requirement 3: Sources

**User Story:** As a reader, I want stories from Hacker News, GitHub and Lobsters, so that the paper covers discussion, new projects and niche engineering topics.

#### Acceptance Criteria

1. The system SHALL collect items from Hacker News, GitHub and Lobsters.
2. The system SHALL collect from each source only through its public, documented interfaces.
3. WHEN collecting from GitHub THEN the system SHALL measure popularity by stars gained in the last 24 hours, not by total stars.
4. The system SHALL let the reader enable or disable each source.
5. The system SHALL let the reader set a minimum popularity per source below which items are ignored.

### Requirement 4: Grouping across sources

**User Story:** As a reader, I want a link posted on several sites to appear once, so that the paper does not repeat itself.

#### Acceptance Criteria

1. WHEN two or more items link to the same page THEN the system SHALL present them as a single story.
2. WHEN deciding whether two links point to the same page THEN the system SHALL ignore differences in letter case of the host, a leading `www.`, tracking parameters, trailing slashes and fragments.
3. WHEN a story groups several items THEN the system SHALL show every item's discussion link on that story.
4. WHEN an item has no external link THEN the system SHALL treat it as its own story.

### Requirement 5: Factual titles

**User Story:** As a reader, I want each title to say exactly what the story is, so that I can decide whether to read it without being baited.

#### Acceptance Criteria

1. The system SHALL rewrite every story's title to name its concrete subject and state what happened or what it does.
2. WHEN the source contains a specific number or fact central to the story THEN the title SHALL include it.
3. The title SHALL NOT be phrased as a question, use superlatives, or withhold the point to provoke a click.
4. The title SHALL be at most 90 characters.
5. The system SHALL show the source's original title alongside the rewritten one.

### Requirement 6: Grounded summaries

**User Story:** As a reader, I want a short summary I can trust, so that I understand the story without opening it.

#### Acceptance Criteria

1. The system SHALL give each story a summary of 2 to 4 sentences covering what it is and why it is interesting.
2. The summary SHALL contain only facts present in the fetched article, README or discussion.
3. IF the article or README cannot be fetched THEN the system SHALL summarize from the discussion and label the summary "Summary based on discussion only".

### Requirement 7: Tags

**User Story:** As a reader, I want a few consistent tags on each story, so that I can see its topics at a glance.

#### Acceptance Criteria

1. The system SHALL give each story 3 to 6 tags in lowercase kebab-case.
2. WHEN an existing tag fits a story THEN the system SHALL reuse it rather than create a variant.
3. The system SHALL create a new tag only when no existing tag fits.

### Requirement 8: Images

**User Story:** As a reader, I want an image on a story when the source has one, so that the page is easier to scan.

#### Acceptance Criteria

1. WHEN the linked article declares a preview image THEN the system SHALL show that image on the story.
2. WHEN the story is a GitHub repository THEN the system SHALL show the repository's social preview image.
3. IF no source image exists THEN the system SHALL show no image area for that story.
4. The system SHALL NOT generate images.

### Requirement 9: Story details

**User Story:** As a reader, I want to see where a story came from and how much attention it got, so that I can judge it quickly.

#### Acceptance Criteria

1. The system SHALL show which sources the story appeared on.
2. The system SHALL show each item's points or stars gained, and its comment count.
3. The system SHALL link to the original source and to every discussion.

### Requirement 10: Relevance ranking

**User Story:** As a reader, I want stories ranked by how well they match my interests, so that the most useful ones come first.

#### Acceptance Criteria

1. The system SHALL score each candidate story's relevance from 0 to 10 against the interest profile.
2. The system SHALL show on each story a one-line reason naming the interest it matched.
3. WHEN a story matches any exclusion THEN the system SHALL give it a relevance of 0.
4. The system SHALL order an edition by relevance, using popularity only to break ties.
5. The system SHALL drop stories below a configurable minimum relevance.
6. The system SHALL cap an edition at a configurable maximum number of stories, defaulting to 30.
7. IF fewer stories meet the minimum relevance than the maximum THEN the system SHALL publish only those stories and SHALL NOT fill the edition with lower-relevance ones.
8. The system SHALL present each edition as one ranked list, without sections.

### Requirement 11: No repeats

**User Story:** As a reader, I want each story to appear only once across editions, so that I am not shown the same thing twice.

#### Acceptance Criteria

1. WHEN a story has appeared in an earlier edition THEN the system SHALL exclude it from later editions.

### Requirement 12: Partial failure

**User Story:** As a reader, I want the paper to arrive even if one site is down, so that a single outage does not cost me the day's edition.

#### Acceptance Criteria

1. IF one or more sources fail during a run THEN the system SHALL still publish the edition from the remaining sources.
2. WHEN a source fails during a run THEN the edition SHALL show a visible note naming the unavailable source.
3. IF every source fails THEN the system SHALL NOT publish an edition and SHALL log the failure.
4. IF summarizing a single story fails THEN the system SHALL leave that story out and continue with the rest.

### Requirement 13: Web delivery and archive

**User Story:** As a reader, I want to open my paper in a browser and revisit past editions, so that reading is simple and nothing is lost.

#### Acceptance Criteria

1. The system SHALL publish each edition as a web page at a URL containing its date in `YYYY-MM-DD` form.
2. The system SHALL show the latest edition at the site root.
3. The system SHALL keep earlier editions available at their dated URLs.
4. The system SHALL show at the top of each edition a one-line summary naming the interests that the edition's stories most often match.

### Requirement 14: Self-hosting and configuration

**User Story:** As someone who wants my own paper, I want to run an instance with one configuration file, so that setup is quick and repeatable.

#### Acceptance Criteria

1. The system SHALL read all settings (schedule, timezone, settle window, sources, ranking limits, interest profile, model settings, retries, theme) from a single configuration file.
2. The system SHALL read secrets such as API keys only from environment variables.
3. IF the configuration is invalid THEN the system SHALL refuse to start and report which setting is wrong.
4. The system SHALL start with a single command on a machine with Docker installed.
5. The project SHALL include an example configuration file and setup instructions that take a new user to a working edition.

### Requirement 15: Model choice

**User Story:** As a self-hoster, I want to choose between a local model and a hosted API, so that I control cost and privacy.

#### Acceptance Criteria

1. The system SHALL work with any model served through an OpenAI-compatible API, including local runtimes.
2. The system SHALL let the reader configure the model used for per-story summaries separately from the model used to assemble the edition.

### Requirement 16: Extensible sources

**User Story:** As a developer, I want to add a new source without changing the rest of the system, so that the paper can grow beyond the first three sites.

#### Acceptance Criteria

1. WHEN a developer adds a source that meets the published source contract and registers it in the configuration THEN the system SHALL include its items in the next edition with no other code changes.

### Requirement 17: Retries

**User Story:** As a reader, I want temporary failures retried automatically, so that a brief network or model hiccup does not cost me stories or the whole edition.

#### Acceptance Criteria

1. IF a request to a source fails with a temporary error (network error, timeout, rate limit or server error) THEN the system SHALL retry it with exponential backoff, up to a configurable number of attempts defaulting to 3, before treating the source as failed.
2. IF a model call fails with a temporary error THEN the system SHALL retry it with exponential backoff, up to a configurable number of attempts defaulting to 3.
3. IF a model returns output that does not match the expected format THEN the system SHALL retry once with the validation error included, then treat the story as failed.
4. IF a run fails before publishing THEN the system SHALL retry the whole run after a configurable delay, up to a configurable number of attempts defaulting to 2.
5. WHEN a run is retried automatically THEN the system SHALL reuse the items and story summaries already completed for that date instead of fetching or summarizing them again.
6. The system SHALL NOT retry errors that cannot succeed on retry, such as invalid credentials or a missing resource.
7. The system SHALL log every retry with its attempt number and the reason.

### Requirement 18: Light and dark themes

**User Story:** As a reader, I want the paper in light or dark colours, so that it is comfortable to read at any time of day.

#### Acceptance Criteria

1. The system SHALL let the reader set the default theme in the configuration to `system`, `light` or `dark`, defaulting to `system`.
2. WHEN the theme is `system` THEN the edition SHALL follow the reader's operating-system colour preference.
3. WHEN the theme is `light` or `dark` THEN the edition SHALL always use that theme, whatever the operating-system preference.
4. Both themes SHALL meet WCAG 2.1 AA contrast for all text.
