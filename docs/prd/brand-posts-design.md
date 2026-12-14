# Design: make `office:brand-posts` universal (issue #37)

Date: 2026-12-11. Status: approved 2026-12-14.

**Inputs:**
- Requirements: `docs/prd/brand-posts.md`.
- Current state: `docs/prd/brand-posts-gap-analysis.md`. Section 1 is the requirement rows; section 3 is the 19 open questions.
- Ticket: issue #37 at https://github.com/EmblaTech/claude-plugins/issues/37.

## Intent

The skill should make **any recurring branded content** for a team, not only staff greeting cards with a local `.eml`:
- The setup user describes the need in plain words, and setup builds the project.
- Scheduled runs then make and deliver the content with no further work.
- It must be easy for other teams and small companies to install, including companies without servers (PRD Problem, Goal).

The PRD and issue #37 already state the requirements; this document does not re-decide them. It records:
- the answers to the gap analysis's open questions, plus two gaps found while answering them;
- the target layouts and schemas;
- how each gap-analysis row will be met.

## Scope

**In scope:** everything in the PRD except its "Dashboard" and "Later" sections. The delivery modes are `draft`, `send` and `files`.

**Out of scope, deferred:**
- the `dashboard` delivery mode and the dashboard itself (#38);
- AI-generated raster backgrounds;
- a company-wide shared brand;
- migration from the first version;
- cloud routines with the project on Drive or SharePoint: setup names them as "not supported yet" and they go to a follow-up ticket (B1);
- Slack tested end to end: it is described in `delivery.md`, but only email and Teams are proven in #37 (B5).

**Anti-goals:**
- Content goes out without a human, outside an explicit `send` flow.
- A person on the opt-out list gets content.
- The same item is made or delivered twice.
- Real personal data in the repo.

## Approach

The skill is rewritten around three things:
- **One shared brand:** `brand/`.
- **Per-flow configs:** one `flow.md` per flow.
- **Deterministic scripts shipped inside the skill:** they find items, render cards and PNGs, and append to the journal.

Claude does the judgement work: setup conversations, message writing, and connector delivery. Setup decides per flow whether rendering uses the shipped scripts or Claude (decision R1).

**Alternatives considered:**
- **Setup generates scripts into each project,** as today. Rejected because copies drift, fixes don't spread, and the PRD's project structure has no `scripts/` folder.
- **Claude renders every run with no code.** This survives only as the per-flow fallback when the machine lacks Python, because output varies between runs and costs more.

## Decisions

Each Q-number is the open question's number in gap-analysis section 3. "New" marks a gap the gap analysis didn't list.

### Journal, dry-run and variants

| # | Question | Answer | Reason |
|---|---|---|---|
| J1 (Q4, Q19) | Which date does a run search on, and which date stops duplicates? | A run finds items whose **delivery date** falls in its window. The delivery date is the occasion date shifted by the weekend rule, so a Friday run makes Saturday's birthday when the rule is "Friday before". The journal stores both dates and dedupes on **(flow, item key, occasion date)**. | The occasion date stays the same however runs overlap or shift. The run date doesn't. |
| J2 (Q4) | What identifies a person or event? | Setup picks the most stable column per flow and writes it to `flow.md` as `key`: an id column if present, else email, else name; for events, an event id, else name + date. The journal and the opt-out list both match on it. | The choice is explicit and visible. A row hash would break when someone fixes a typo. |
| J3 (Q5) | What does `--dry-run` leave behind? | Cards and messages go to `out/dry-run/<run-date>/<flow>/`. There are no journal rows and no delivery. | A test never blocks the real run, and test output can't be mistaken for real output. |
| J4 (Q6) | What do the modes do with 2-3 variants? | `draft` makes one draft per variant, each subject tagged `[Variant n of N]`; the approver sends one and deletes the rest. `send` allows only `variants: 1`, which setup enforces. `files` writes every variant. | The approver compares in their mail client. `send` has nobody to choose. |

### Scheduling and storage

| # | Question | Answer | Reason |
|---|---|---|---|
| S1 (Q13) | Does `disable-model-invocation: true` stop scheduled runs? | **Keep the flag, and test before building.** Create a Desktop scheduled task whose prompt is `/office:brand-posts --dry-run` in a temp project, and check that the skill runs. If cloud routines are offered, test them the same way. If either fails, remove the flag and tighten the `description` so Claude only starts the skill for this project's branded content. | The docs (code.claude.com `skills.md`, `scheduled-tasks.md`) say session-scoped schedules (`/loop`, cron) treat such a skill as plain text. They are silent on Desktop tasks and cloud routines. |
| S2 (Q12) | What if setup runs outside the Desktop app, where scheduled tasks can't be created? | Setup finishes everything else, then prints each flow's task (name, cron, prompt) to add in Desktop by hand, or suggests re-running setup from Desktop. | Same pattern as `office:organizer` setup (`references/setup.md`, Schedule). |
| S3 (Q10 + new) | How do two writers to `out/journal.csv` avoid losing lines? | A run only **appends** lines and never rewrites the file. Setup staggers flows' start minutes (e.g. 08:00, 08:05). In a Git project, a refused push fetches, re-appends and retries a few times. | **New gap:** the PRD names only Git (PRD:124), but two Desktop tasks can collide in a plain local folder, and on Drive, too. Append-only lines merge trivially. |
| S4 (Q11) | How does a cloud routine use a project on Drive or SharePoint? | Deferred to the follow-up ticket (B1); this rule is recorded for it. The project has the same layout on Drive or SharePoint as locally. A cloud run downloads what it needs through the connector, works in its scratch space, and uploads `out/` files and the appended journal lines. | One layout everywhere; moving a project is copying its folder. |
| S5 (new) | Which time zone defines "today"? | One project time zone in `brand/brand.md` (e.g. `Europe/Oslo`); a flow may override it in `flow.md`. Every run computes "today" and its window in that zone. | **New gap:** the PRD is silent. Cloud runs go by UTC and could be a day off near midnight. |

### Rendering and content

| # | Question | Answer | Reason |
|---|---|---|---|
| R1 (Q8) | Where does the rendering code live? | Scripts ship **inside the skill** (`scripts/`). Setup decides per flow and writes `renderer: script` or `renderer: claude` to `flow.md`: `script` when Python is present, `claude` otherwise. The user never gets a technical question. | Every company runs the same tested code, and fixes ship with plugin updates. The fallback keeps machines without Python working. |
| R2 (Q9) | Runtime dependencies, especially in the cloud? | Locally, setup checks for Python (needed for `renderer: script`) and for a headless browser (Edge, Chrome or Playwright), and helps install what's missing. A cloud run installs Playwright's browser at its start; setup checks once that the cloud environment allows the download. | Cloud output matches local output, at the cost of a minute or two per run. |
| R3 (Q7) | Does an email carry PNG or HTML? | The PNG is **inline in the email body** and also attached. Email flows therefore need the browser too. The HTML card stays in `out/`. | It shows immediately in any mail client, whereas HTML attachments are hidden or blocked. |
| R4 (Q17) | Which output formats does a flow render? | `brand.md` lists the company's formats. Each flow names the subset it renders (`formats: [square]`) and has a card template per format. | No wasted renders, and each template fits its size. |
| R5 (Q15) | Where does the AI marker go, and in which language? | The marker goes on **message text only** (email, Teams or Slack), not on the card. `brand.md` holds it per language, keyed by language code (e.g. `en`, `no`); a flow uses its own language's line. Setup adds a translation when a flow's language has none and shows it for approval. | Cards stay clean, and every translation is reviewed once. |
| R6 (Q2) | How are "or other" triggers and channels handled? | When Claude finds a connector or file that can do it, setup writes the trigger or channel in plain words in `flow.md` with `custom: true`. Otherwise setup says so and offers the nearest standard option (often `files`). | It honours the PRD's "or other" without silently failing on a scheduled run. |

### Personal data and privacy

| # | Question | Answer | Reason |
|---|---|---|---|
| P1 (Q3) | Opt-out list: location, format and coverage? | **`brand/opt-out.csv`**, columns `key,flows,added,note`. `flows` is `all` or a `;`-separated list of flow names. HR edits it like a spreadsheet. `key` holds any one identifier for the person (id, email or name). A row blocks a person when it matches **any** of that person's id, email or name columns, case-insensitive, whatever column the flow uses as its own `key`. | It is project-wide as the PRD says (PRD:129), and lets someone skip birthdays without losing anniversaries. Matching on any identifier (my call, from the builder check) keeps an `all` row effective when two flows key on different columns, erring toward blocking. |
| P2 (Q18) | When does the `grc-gdpr` check run, and where is its result? | **Once, on this design, before building.** Findings are saved next to this spec as `docs/prd/brand-posts-gdpr.md`. Setup also tells each company, in one line, that birthdays and photos are personal data, and points to the `grc-gdpr` plugin. | It meets PRD:129 without making setup heavier or requiring the plugin everywhere. |
| P3 (Q16) | What data may `personal` messages use? | Only the columns and files setup lists in `flow.md` (`personal_fields`). The run never browses mail, Jira or chat for details. | Predictable, and data minimisation under GDPR. |

### Testing and the old version

| # | Question | Answer | Reason |
|---|---|---|---|
| T1 (Q1) | Where does the test data live, and who receives test deliveries? | **Test data never goes in the repo.** Tests run in a temp folder outside the repo. If the company has data (local or SharePoint), setup is pointed at it. Otherwise the tester (with Claude's help) creates fake data in a folder outside the repo, e.g. `C:\temp\brand-posts-sample\`, and points setup at it. `draft` and `send` deliver only to the tester's own mailbox or channel. The PR Test Plan records the data's source or the request used to generate it. | No personal or sample data is in the repo, and setup is tested the way users run it. |
| T2 (Q14) | What about an existing `ai-designer.md`? | **No migration.** The first version was never shipped to users. Setup ignores old files, and every `ai-designer.md` reference is removed. | No user would need converter code. |

### From the builder check

An independent reviewer read this spec as a builder would. It raised 7 questions:
- the **opt-out key** question, settled in P1 as my call;
- **`send` with `personal`**, which the PRD already answers (see the `flow.md` schema);
- the five questions below, answered by the user on 2026-12-11.

| # | Question | Answer | Reason |
|---|---|---|---|
| B1 | How much of the cloud option does #37 build and test? | **Git only.** Setup offers the cloud option, but builds and tests it only with the project in a Git repo. A cloud run gets the repo, and with it the skill's scripts. Setup names Drive and SharePoint as "not supported yet", and they go to a follow-up ticket. S4's layout rule still holds for that ticket. | It keeps #37 a reasonable size, and Git is the path where cloud runs can reach the scripts. |
| B2 | What if the mail connector can't create a draft with the inline card? | **Connector first, `.eml` fallback.** Setup checks whether the mail connector can create an Outlook draft with the inline PNG, and uses it if so. Otherwise the run writes a ready `.eml` (`X-Unsent: 1`, inline + attached PNG) to `out/<run-date>/<flow>/`; double-clicking it opens a draft. Setup tells the user which path the flow uses, and records it in `flow.md` as `draft_via: connector \| eml`. | Every company keeps `draft` mode whatever its connectors can do. |
| B3 | What is the item for a `cadence` flow, and where does its content come from? | `flow.md` holds a **brief** (purpose, tone, length) and optionally a **topic list** (`source.topics`: a CSV of dates and topics, or an ordered list). Each run uses the topic for its date or the next unused one; with no list, Claude writes from the brief. The item's `key` is the cadence date (`occasion_date` = the scheduled date). | Gives the acceptance test's cadence flow a defined input and dedupe key. |
| B4 | Does a run catch up missed days? | **Yes, within a limit set per flow.** `catch_up_days` defaults to 3; 0 means no catch-up. A run also picks up items whose delivery date fell in the last `catch_up_days` days and that are not in the journal, and writes them as belated messages. In `draft` mode the approver still decides whether to send them. | Without it, a laptop off over a long weekend silently skips people. |
| B5 | Which channels does #37 build and test? | **Email and Teams.** Email is tested with `draft` (connector and `.eml` paths) and `send`. Teams is tested with `send`, and with the email-draft-to-approver fallback when the connector can't hold Teams drafts. Slack is described in `delivery.md` but marked untested. | Embla uses Microsoft 365, and Slack needs a test workspace that doesn't exist yet. |

## Target layout: the skill

```
plugins/office/skills/brand-posts/
  SKILL.md                    dispatch (setup | run), run goals and done-criteria
  references/
    setup.md                  goal-driven setup: what each flow needs, when setup is done
    flow-schema.md            flow.md fields (below)
    brand-schema.md           brand.md fields (below)
    journal.md                journal.csv + opt-out.csv schemas, dedupe and append rules
    delivery.md               draft/send/files per channel, connector checks, no-draft fallback
    schedule.md               local task, cloud routine, Git retry, staggering, time zone
  scripts/
    find_items.py             trigger + window + weekend rule -> items (with occasion/delivery dates)
    render.py                 template + item data -> HTML card per format and variant
    png.py                    HTML -> PNG via headless Edge/Chrome or Playwright
    journal.py                lookup (dedupe, opt-out) and append, with Git retry
    eml.py                    build the .eml draft (X-Unsent, inline + attached PNG) for the B2 fallback
```

- `SETUP.md` moves to `references/setup.md`. File names under `scripts/` are indicative; the builder may merge or split them.
- Python scripts use the standard library only. PNG export calls the installed browser's headless mode, or Playwright when no browser exists.
- No test data and no sample project ship in the skill (T1).

## Target layout: a user project

```
<project>/
  brand/brand.md              brand + project settings (schema below)
  brand/assets/               logo, fonts, frames
  brand/opt-out.csv           opt-out list (P1)
  flows/<flow>/flow.md        one per flow the user asked for
  flows/<flow>/templates/     card-<format>.html per format, plus the channel's message template (e.g. email.html)
  out/<run-date>/<flow>/      a real run's output: cards (HTML, PNG), message text, per variant
  out/dry-run/<run-date>/<flow>/   dry-run output (J3)
  out/journal.csv             append-only record (schema below)
```

`<run-date>` is the run's date in the project's time zone, so one folder holds one run's output; that's my call. The PRD says only "output of a run".

## `brand/brand.md` schema

The file has YAML front matter for machine fields, then free prose for tone and style notes.

| Field | Example | Notes |
|---|---|---|
| `company` | `Embla` | |
| `colours` | `{primary: "#0B3D91", accent: "#F2A900", background: "#FFFFFF", text: "#1A1A1A"}` | Names are free; templates use them. |
| `fonts` | `{heading: "Poppins", body: "Inter", fallback: "system-ui"}` | |
| `logo` | `assets/logo.svg` | Relative to `brand/`. |
| `formats` | `{square: 1080x1080, a4: 210x297mm}` | R4 |
| `ai_marker` | `{en: "Made with AI, reviewed by a person.", no: "…"}` | R5. One line per language used. |
| `timezone` | `Europe/Oslo` | S5. IANA name. |
| `storage` | `local` \| `git` | Where the project lives, set by setup's schedule step. `drive` and `sharepoint` are added in the follow-up ticket (B1, S4). |
| body | tone, voice and do/don't | Read by Claude when writing messages. |

## `flows/<flow>/flow.md` schema

The file has YAML front matter, then prose: message guidance, examples, and anything custom.

| Field | Values | Notes |
|---|---|---|
| `trigger` | `date-in-data` \| `event-list` \| `cadence` \| custom text | With `date_field` (e.g. `birthday`), `min_years` (anniversaries), or `cadence` (e.g. `every Monday`, `1st of month`). |
| `source` | path or `connector:<server>/<location>` per input (`people`, `photos`, `events`, `topics`) | `topics` is optional, for `cadence` flows (B3). |
| `brief` | prose | `cadence` flows: purpose, tone, length (B3). |
| `catch_up_days` | integer, default 3 | B4. 0 means no catch-up. |
| `draft_via` | `connector` \| `eml` | Email `draft` only (B2). |
| `key` | column name | J2 |
| `audience` | address, channel name, or `the person` | |
| `channel` | `email` \| `teams` \| `slack` \| custom text | |
| `delivery` | `draft` (default) \| `send` \| `files` | Set by setup; the run only reads it. |
| `approver` | address | Needed when the no-draft fallback sends a draft to the approver (PRD:119). |
| `personalization` | `template` \| `personal` | |
| `personal_fields` | list of columns or files | P3, `personal` only. |
| `variants` | 1-3 | Must be 1 when `delivery: send` (J4). |
| | | **`delivery: send` also requires `personalization: template`**: the PRD limits `send` to "simple template flows that need no check" (PRD:115), so setup refuses `send` with `personal`. |
| `formats` | subset of `brand.formats` | R4 |
| `language` | language code, e.g. `en`, `no`, `si`, `ta` | |
| `weekend_rule` | `friday-before` \| `monday-after` \| `same-day` | |
| `schedule` | `{cron: "5 8 * * *", window_days: 1}` | A weekly run looking 7 days ahead uses `window_days: 7`. The start minute is staggered (S3). |
| `timezone` | IANA name | Optional override (S5). |
| `renderer` | `script` \| `claude` | R1 |
| `custom` | `true` when trigger or channel is custom | R6 |

## `out/journal.csv` schema

One line per delivered or attempted item and variant. Lines are only ever appended (S3).

| Column | Example | Notes |
|---|---|---|
| `run_at` | `2026-12-11T08:05:12+01:00` | ISO timestamp in the project's time zone. |
| `flow` | `birthday` | |
| `key` | `E042` | The flow's `key` value (J2). For a `cadence` flow, the scheduled date (B3). |
| `label` | `Anna Berg` | A display name for reports, kept minimal. |
| `occasion_date` | `2026-12-12` | Dedupe date (J1). |
| `delivery_date` | `2026-12-11` | After the weekend rule. |
| `variant` | `1/3` | `1/1` when there is a single variant. |
| `channel` | `email` | |
| `delivery` | `draft` | |
| `status` | `drafted` \| `sent` \| `written` \| `failed` | |
| `detail` | message id, file path, or error text | |

- **Dedupe:** an item is done when any line with the same (`flow`, `key`, `occasion_date`) has a status other than `failed`. A `failed` line allows a later run to retry.
- **No line is written for:**
  - people skipped by the opt-out list, for data minimisation (my call);
  - dry runs (J3).

## How each gap-analysis row is addressed

Row numbers follow the order of the gap analysis's section 1 table.

| Rows | Requirement area | Addressed by |
|---|---|---|
| 1, 7, 27 | `brand/brand.md`, shared by all flows, filled by setup | `brand.md` schema; setup fills it from files or answers. |
| 2 | `brand/assets/` | Setup copies the logo, fonts and frames there; templates reference them. |
| 3, 9 | `flow.md` as single source; `ai-designer.md` removed | `flow.md` schema; every `ai-designer.md` reference deleted (T2). |
| 4, 28 | Per-flow templates in the brand | `flows/<flow>/templates/`: one card template per format plus the channel's message template (R4). |
| 5, 46 | `out/<date>/<flow>/`, `files` mode | Project layout; `files` writes there only. |
| 6, 40, 54 | Journal and no duplicates | Journal schema; dedupe rule (J1, J2); append-only writes (S3). |
| 8, 21 | Only the requested flows; re-run to add or change one | Setup creates or edits one flow at a time and leaves other flows and `brand/` alone. |
| 10, 36 | Triggers; finding items for a date or period | `trigger` + `schedule.window_days` + `catch_up_days` + `weekend_rule` → `find_items.py` (J1, B4); cadence items keyed by date (B3); custom triggers per R6. |
| 11, 24, 25, 26 | Data sources and connectors | `source` per flow. Setup finds local files and connectors and helps connect a missing connector. The skill holds no MCP setup instructions. |
| 12, 13 | Audience and channel | `flow.md` fields; custom channels per R6. |
| 14, 43 | Delivery set by setup, never by the run | `delivery` field; the run only reads it. |
| 15 | Personalization | `personalization` + `personal_fields` (P3). |
| 16 | Variants | `variants` field; mode behaviour J4. |
| 17, 30, 48, 51 | Schedule; one local task per flow | `schedule` field; setup creates one Desktop task per flow, staggered (S3), or prints it (S2). |
| 18 | Language | `language` field; messages and the AI marker in that language (R5). |
| 19 | Weekend rule | `weekend_rule` field; applied to the delivery date (J1). |
| 20, 35 | `setup` dispatch; today by default | Kept. |
| 22 | Goal-driven setup | `references/setup.md` is written as goals and done-criteria per flow, with no numbered steps. |
| 23 | `AskUserQuestion` with options | Stated as a rule in `references/setup.md`. |
| 29 | Headless browser check | Setup checks for and helps install a browser (R2); Python too for `renderer: script` (R1). |
| 31, 47 | Delivery capability check; no-draft fallback | `references/delivery.md`. Setup checks that the connector can make drafts or send. Otherwise it explains and offers an email draft to the `approver` with the PNG, or `files` (`dashboard` deferred). |
| 32 | Setup's done-criteria | `references/setup.md` uses the PRD's list: every flow has a data source, a template, a channel, a delivery mode and a schedule (or an explicit "none"), and the user has seen the config. |
| 33, 34 | `[flow] [date]`; no flow means all flows | SKILL.md argument parsing; loops over `flows/*/flow.md`. |
| 37, 52 | Skip journal items and opt-outs | `journal.py` lookup before making content; `brand/opt-out.csv` (P1). |
| 38 | Content: HTML + PNG, language, personalization, variants | `render.py` + `png.py`, or Claude when `renderer: claude`; PNG for chat channels and email (R3). |
| 39, 44, 45 | Delivery via connectors (`draft`, `send`) | `references/delivery.md`: `draft` makes the draft in the channel (an Outlook draft with the inline PNG), or an `.eml` when the connector can't (B2); `send` sends. Email and Teams are tested; Slack is described (B5). |
| 41 | Report made and delivered | The run's report lists each item, its variant, the delivery result and the journal status. |
| 42 | `--dry-run` | J3. |
| 49, 50 | Cloud option; Git two-writer safety | `references/schedule.md`: cloud with a Git project only (B1); Drive and SharePoint named as not yet supported. Git append + retry (S3), cloud browser install (R2), time zone (S5). |
| 53 | `grc-gdpr` check | P2: run before building; findings saved next to this spec. |
| 55 | The human sends by default | `draft` is the default; only `delivery: send` sends without a person. |
| 56 | AI marker | R5. |
| 57 | `/writing-for-agents` | Invoked before writing SKILL.md, `references/` and any agent-facing text. |
| 58, 59 | Three flows on test data: dry-run, then `draft` and `send` | T1: birthday, anniversary and one `cadence` flow in a temp project, delivering to the tester only. Email and Teams are covered (B5), plus one Git cloud run (B1). |
| 60 | Checklist in the PR Test Plan | Every item in `docs/best-practices/checklist.md` ticked or marked N/A in the PR. |

**Also changed, with the plugin version bumped:**
- the SKILL.md `description` (precise trigger wording, S1);
- `plugin.json` and the `office` entry in `marketplace.json`;
- the README.md row;
- the `.claude/CLAUDE.md` marketplace row, through `/claude-md-management:revise-claude-md`.

The first version's "AI Designer" name and marker text are dropped.

## Before building

1. Run the S1 test: does a Desktop scheduled task, and a cloud routine on a Git project, run a skill marked `disable-model-invocation: true`? Apply the outcome.
2. Run the `grc-gdpr` check on this design (P2) and fold any findings in.

## Left to the builder

- Script boundaries and names under `scripts/`.
- The exact Git retry count and back-off.
- The template markup.
- The wording of setup's questions, within the `AskUserQuestion`-with-options rule.
- The format of the run report.
- The tools to list for unattended runs, so the user can allow them up front, as `office:organizer` setup does (my call to include, from that precedent).
