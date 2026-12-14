# Gap analysis: `office:brand-posts` vs PRD and issue #37

Date: 2026-12-10, updated 2026-12-11 with issue #37. Branch: `feat/brand-posts-universal` at `be6fb36`.

**Compared:**
- PRD: `docs/prd/brand-posts.md`.
- Issue #37 ("Make office:brand-posts universal", open, no comments) at https://github.com/EmblaTech/claude-plugins/issues/37. Its scope list summarises the PRD and points to it for the full requirements. It also adds a "Done when" list, covered in [Issue #37 acceptance](#issue-37-acceptance) below.
- Skill: `plugins/office/skills/brand-posts/SKILL.md` and `plugins/office/skills/brand-posts/SETUP.md`. These are the only two files in the skill folder.
- Plugin: `plugins/office/.claude-plugin/plugin.json` and the `office` entry in `.claude-plugin/marketplace.json`.

**Status values:**
- **Met:** the skill meets the requirement as the PRD states it. Every Met row cites a file:line.
- **Partial:** the behaviour exists but has the wrong shape, location or scope.
- **Missing:** nothing in the skill does it.

**Out of scope, deferred to later work:** the PRD's "Dashboard" section (ticket #38) and its "Later" section. That includes the `dashboard` delivery mode, which the issue also leaves out ("delivery (`draft` / `send` / `files`; default `draft`…)"). No row below counts them.

**Where the issue differs from the PRD:**
- **Delivery modes.** The issue lists only `draft` / `send` / `files`; the PRD also lists `dashboard`. This report follows the issue.
- **Default draft.** The issue states that the default `draft` is "an Outlook draft, and pressing Send is the approval".
- **Connectors.** The issue says "Claude finds and connects MCP sources itself"; the PRD says Claude "finds and helps connect it".
- **Authoring.** The issue requires "Use Matt's /writing-for-agents to write and update skills."
- **Acceptance.** The issue adds a "Done when" list with three test flows, dry-run plus `draft` and `send` delivery, and the best-practices checklist in the PR Test Plan.
- **Items only in the PRD.** The `grc-gdpr` design check, the delivery connector-capability check, the fallback for channels that cannot hold drafts, Git two-writer safety, and setup's own done-criteria. The issue points to the PRD for "Full requirements", so these stay in scope.

## 1. Requirement table

### Project structure

| PRD section | Requirement | Status | Evidence | What must change |
|---|---|---|---|---|
| Project structure | Setup creates `brand/brand.md` holding colours, fonts, tone, company name and output formats (e.g. 1080x1080, A4). | Partial | SETUP.md:17 "`Brand` (colours, fonts, tone, company name: copied from the brand notes so cards render without them)". SETUP.md:21 "a 1080x1080 social-post card". | Move the brand section out of `ai-designer.md` into `brand/brand.md`. Add output formats as a brand setting instead of the hard-coded 1080x1080. |
| Project structure | `brand/assets/` holds the logo, fonts and frames. | Missing | none. The only mention of a logo is SETUP.md:21 "the company logo badge in place of the photo", which names no location. | Setup creates `brand/assets/` and copies the logo, fonts and frames into it. Templates reference those files from there. |
| Project structure | `flows/<flow>/flow.md` is the flow's config and the single source of truth for that flow. | Missing | SKILL.md:16 "All paths come from `ai-designer.md` … The config is the single source of truth for where data lives." | Replace the single root config with one `flow.md` per flow, holding the fields in [Flows](#flows). |
| Project structure | `flows/<flow>/templates/` holds card.html, email.html or whatever templates the flow needs. | Partial | SETUP.md:21 "`templates/card.html`". SETUP.md:22 "`templates/email.html`". | Write templates per flow under `flows/<flow>/templates/`. Choose which templates to write from the flow's channel, not a fixed pair. |
| Project structure | Run output goes to `out/<date>/<flow>/`. | Partial | SKILL.md:27 "Write to `<outbox>/<date>/<id>-<occasion>.html`". SETUP.md:17 "`Outbox` (default `out/`)". | Add the `<flow>` level. Make `out/` a fixed path instead of a configurable outbox. |
| Project structure | `out/journal.csv` records what was made and sent. | Missing | none | Add the journal. See also Rules → No duplicates. |
| Project structure | `brand/` is shared by all flows. | Missing | none. Brand lives inside the single config (SETUP.md:17). | Every flow reads `brand/brand.md`, and no flow keeps a copy of the brand. |
| Project structure | Setup creates only the flows the user asks for (e.g. `birthday`, `anniversary`, `events`). | Missing | SKILL.md:20-23 hard-codes three occasions: "_birthday_", "_anniversary_", "_holiday_". | Setup asks which flows the user wants and creates only those. The run reads its occasion logic from each `flow.md` instead of a fixed list. |
| Project structure | The first version's root config `ai-designer.md` is replaced by `brand/brand.md` plus one `flow.md` per flow. | Missing | SKILL.md:14 "Read `ai-designer.md` at the project root". SETUP.md:15 "## 2. Write `ai-designer.md` at the project root". | Remove every `ai-designer.md` reference. See section 2. |

### Flows (fields of `flow.md`)

| PRD section | Requirement | Status | Evidence | What must change |
|---|---|---|---|---|
| Flows | **Trigger**: `date-in-data`, `event-list`, `cadence` or other. | Partial | SKILL.md:21 "month-day of `birthday` equals the date". SKILL.md:22 "month-day of `join_date` equals the date". SKILL.md:23 "the date appears in the config's holiday list". | Make the trigger a per-flow setting. Generalise `date-in-data` to any date field. Generalise `event-list` to any CSV or calendar. Add `cadence`. |
| Flows | **Data source**: where the people or event data comes from. | Partial | SETUP.md:7 "a **people file** … a **photo folder** … **brand notes** … and a **holiday list**". SETUP.md:17 "`Sources` (path per item…)". | Store the data source per flow, not as one global set of four fixed sources. |
| Flows | **Audience**: who gets it, e.g. the all-staff address, a Teams channel or the person. | Partial | SETUP.md:11 "the email recipient (e.g. the all-staff address)". SETUP.md:17 "`Email` (recipient, …)". | Store the audience per flow. Support a channel and "the person" as audiences, not only one email address. |
| Flows | **Channel**: email, Teams, Slack or other. | Missing | none. Email is the only channel (SKILL.md:29 "Make one email draft per card"). | Add a per-flow channel field. |
| Flows | **Delivery**: `draft`, `send` or `files` (`dashboard` is deferred, as above). | Missing | none. SKILL.md:33 "the run writes files only." | Add a per-flow delivery field accepting `draft`, `send` and `files`, with `draft` as the default. |
| Flows | **Personalization**: `template` or `personal`. | Partial | SKILL.md:27 "a short message in the brand tone that is specific to the person (team, years, first name), written fresh for each card". | The skill always writes semi-personal text. Make the level a setting with both values. `personal` draws on more data (years, projects). |
| Flows | **Variants**: 1 to 3 versions of each item. | Missing | none. SKILL.md:27 "Make one card per match". | Add a variants setting and generate N versions per item. |
| Flows | **Schedule**: how often the flow runs (e.g. daily, or weekly for the next 7 days). | Missing | none | Add the field. See Schedule and storage. |
| Flows | **Language**: English, Norwegian, Sinhala, Tamil or other. | Missing | none | Add the field, and write cards and messages in that language. |
| Flows | **Weekend rule**: Friday before, Monday after, or same day. | Missing | none | Add the field and apply it when finding items. |

### Setup

| PRD section | Requirement | Status | Evidence | What must change |
|---|---|---|---|---|
| Setup | `/office:brand-posts setup` runs setup. | Met | SKILL.md:13 "Argument `setup`: follow [SETUP.md](SETUP.md) and stop." | — |
| Setup | Setup runs again to add or change a flow. | Partial | SETUP.md:3 "Re-running setup overwrites the config; keep templates the user has edited unless they ask." | A re-run must add or change one flow and leave the other flows and `brand/` alone, instead of overwriting the whole config. |
| Setup | Goal-driven, not step-driven: SETUP.md states what each flow needs and when setup is done, and lists no fixed steps. | Partial | SETUP.md:5 "## 1. Discover sources". SETUP.md:15 "## 2. Write `ai-designer.md`…". SETUP.md:19 "## 3. Write templates". It does use done-criteria: SETUP.md:13 "Done when each of the four has a path". | Rewrite SETUP.md as goals and done-criteria per flow, without numbered steps. |
| Setup | Every question uses `AskUserQuestion` with suggested options, and "Other" is always possible. | Missing | none. SETUP.md:11 "Ask the user to confirm each source and the email recipient" does not name `AskUserQuestion` or offer options. | Require `AskUserQuestion` with options for every question. |
| Setup | Setup finds the people list, photos, brand notes and event lists. | Partial | SETUP.md:7 lists the four sources. SETUP.md:9 "Look in the project folder first (`test-data/`, `data/`, any CSV/XLSX with those columns)." | Generalise from the fixed four to whatever each flow's trigger needs, e.g. a calendar for `event-list`. |
| Setup | When a source needs an MCP connector (SharePoint, Google Drive, Outlook), Claude finds it and helps connect it. | Missing | SETUP.md:10 "Record them in the config as candidate sources for later; setup reads nothing through them." | This contradicts the PRD. Setup must find a missing connector, help connect it, and read sources through connectors. |
| Setup | The skill holds no MCP setup instructions. | Met | SETUP.md:10 "Note which connectors this session has (SharePoint, OneDrive, Google Drive, Outlook) by their tool names only." | Keep it that way when the connector-help goal is added. |
| Setup | Setup fills `brand/brand.md` and `brand/assets/` from the user's files or answers. | Partial | SETUP.md:17 "`Brand` (colours, fonts, tone, company name: copied from the brand notes…)". | Write to `brand/brand.md` and `brand/assets/`. Accept the user's answers when there are no brand notes. |
| Setup | Setup writes each flow's templates in the brand. | Partial | SETUP.md:21-22 cover one card template and one email template. SETUP.md:21 "Decorative shapes use brand colours only." | Write per-flow templates for the flow's channel and output formats. |
| Setup | PNG export needs a headless browser (installed Edge or Chrome, or Playwright). Setup checks that one is present and helps install one if not. | Missing | none. The skill makes no PNG at all. | Add the tool check and install help to setup. |
| Setup | Setup offers to create a scheduled task for each flow. | Missing | none | Add the schedule offer. See Schedule and storage. |
| Setup | Setup asks how each flow delivers and checks that the channel's connector can do it (e.g. that the mail connector can create drafts). | Missing | none | Add the delivery question and the connector capability check. |
| Setup | Done when every flow has a data source, a template, a channel, a delivery mode and a schedule (or an explicit "none"), and the user has seen the config. | Partial | SETUP.md:25 "Done when the config and both templates exist; show the user the config." | Replace the done-criteria with the PRD's per-flow list. |

### Run

| PRD section | Requirement | Status | Evidence | What must change |
|---|---|---|---|---|
| Run | Invocation is `/office:brand-posts [flow] [date]`. | Partial | SKILL.md:14 "Otherwise the argument is a date (`YYYY-MM-DD`, default today)." | Add the optional `flow` argument. |
| Run | With no flow, all flows run. | Missing | none | Loop over `flows/*/flow.md`. |
| Run | With no date, the run uses today. | Met | SKILL.md:14 "`YYYY-MM-DD`, default today". | — |
| Run | Step 1: find the items for the date, or for the period in a weekly run. | Partial | SKILL.md:20 "**Find occasions** for the date". SKILL.md:25 "Done when every person in the people file has been checked". | Drive the search from the flow's trigger and schedule. Support a period, e.g. the next 7 days. Apply the weekend rule. |
| Run | Step 2: skip items already in the journal and people on the opt-out list. | Missing | none | Add both checks. |
| Run | Step 3: make the content: cards (HTML, plus PNG for chat channels) and message text, in the flow's language, personalization level and number of variants. | Partial | SKILL.md:27 "Make one card per match … one self-contained HTML file". SKILL.md:29 "subject and short HTML body in the brand tone". | Add PNG export, language, the personalization level and variants. Make message text for any channel, not only an email body. |
| Run | Step 4: deliver each item through the flow's channel in the flow's delivery mode. | Missing | SKILL.md:33 "Outbound actions stay with the human: the run writes files only." | Add delivery through connectors for the `draft` and `send` modes. |
| Run | Step 5: write each item and its delivery result to `out/journal.csv`. | Missing | none | Add the journal write. |
| Run | Step 6: report what was made and delivered. | Partial | SKILL.md:31 "**Report**: a table of the files written." | Add the delivery result per item. |
| Run | `--dry-run` makes the content for any date and delivers nothing. | Missing | none | Add the flag. Whether a dry run writes the journal is open (section 3). |

### Delivery

| PRD section | Requirement | Status | Evidence | What must change |
|---|---|---|---|---|
| Delivery | Setup sets the mode for each flow, and the run never chooses it. | Missing | none | Store the mode in `flow.md`, and make the run only read it. |
| Delivery | `draft` (the default) makes a draft in the channel, e.g. an Outlook draft with the card attached, and sends nothing. | Partial | SKILL.md:29 "`.eml` with `X-Unsent: 1` (opens as an editable draft in Outlook), recipient from the config, … card attached." | Today the run writes a local `.eml` file, not a draft in the channel. Create the draft through the channel's connector and make it the default mode. |
| Delivery | `send` sends the content, for simple template flows that need no check. | Missing | none | Add sending through the channel's connector. |
| Delivery | `files` writes the files to `out/` only, for a person to use by hand. | Partial | SKILL.md:33 "the run writes files only." SETUP.md:17 "`Outbox` (default `out/`)". | Make `files` one selectable mode, writing to `out/<date>/<flow>/`. |
| Delivery | When a channel cannot hold a draft (e.g. Teams or Slack through some connectors), setup tells the user and offers another way, e.g. an email draft to the approver with the PNG. | Missing | none | Add this to setup's delivery check. Offer only in-scope alternatives: the PRD's `dashboard` alternative is deferred. |

### Schedule and storage

| PRD section | Requirement | Status | Evidence | What must change |
|---|---|---|---|---|
| Schedule and storage | A local scheduled task (Claude Code Desktop) is the default. It sees local files and connectors, and missed runs fire once. | Missing | none | Setup creates a local scheduled task per flow by default. |
| Schedule and storage | A cloud routine is an option. The project must then live in Google Drive, SharePoint or a Git repo. Setup offers the options and the user decides. | Missing | none | Add the cloud option and the storage choice to setup. |
| Schedule and storage | With Git, each run commits its output, and setup makes sure two writers do not conflict. | Missing | none | Add the Git commit step and conflict handling. The mechanism is undefined: section 3. |
| Schedule and storage | One scheduled task per flow, at the frequency the flow sets. | Missing | none | Create one task per flow from the flow's `Schedule` field. |

### Rules for every flow

| PRD section | Requirement | Status | Evidence | What must change |
|---|---|---|---|---|
| Rules for every flow | Each project has an opt-out list, and people on it get no content. | Missing | none | Setup creates the list, and the run reads it. Location and format are open (section 3). |
| Rules for every flow | Check the design with the `grc-gdpr` plugin. | Missing | none. The `grc-gdpr` plugin exists at `plugins/grc-gdpr/`, but nothing shows the check was done. | Run the `grc-gdpr` check on the new design and record the outcome. |
| Rules for every flow | No duplicates: `out/journal.csv` records date, flow, person or event, and status. A run skips items already in it, which also covers overlapping daily and weekly runs. | Missing | none | Add the journal and the skip logic. |
| Rules for every flow | The human sends by default: unless the mode is `send`, nothing goes out until a person approves it. | Met | SKILL.md:9 "A human reviews each draft and presses send: that is the approval step." SKILL.md:33 "Outbound actions stay with the human: the run writes files only." | Keep this once `send` exists: only an explicit `send` mode may skip the human step. |
| Rules for every flow | Every message ends with an AI marker line, set in `brand/brand.md`. | Partial | SKILL.md:29 "End the body with the AI marker from the config." SETUP.md:17 "AI marker line: \"(drafted by AI Designer, review before sending)\"". | Move the marker to `brand/brand.md` and apply it to every channel's message, not only the email body. The current text names "AI Designer". |

### Issue #37 acceptance

| PRD section | Requirement | Status | Evidence | What must change |
|---|---|---|---|---|
| Issue #37 (What) | Write and update the skills with `/mattpocock-skills:writing-for-agents`. | Missing | none. This is a process requirement for the implementation; the current files show no sign of it. | Invoke the skill before editing SKILL.md, SETUP.md and any `references/` file. |
| Issue #37 (Done when) | Three flows (birthday, anniversary, one `cadence` flow) run end to end on test data with `--dry-run`. | Missing | none. There is no `--dry-run`, no `cadence` trigger, and no test data in the repo: no `test-data/` folder or `.csv` file exists. | Build the three flows, provide test data, and run each one with `--dry-run`. |
| Issue #37 (Done when) | The same flows deliver with `draft` and with `send`. | Missing | none. Delivery is files only (SKILL.md:33). | Exercise both modes through real connectors and record the results. |
| Issue #37 (Done when) | The PR Test Plan records the checks from `docs/best-practices/checklist.md`. | Missing | none | Tick every checklist item, or mark it N/A, in the PR's Test Plan. |

## 2. Things to remove or replace

**What the PRD drops or contradicts:**

1. **`ai-designer.md` root config.** It appears at SKILL.md:14, SKILL.md:16 and SETUP.md:15-17. The PRD says it "is replaced by `brand/brand.md` plus one `flow.md` per flow" (PRD:62). Remove it.
2. **The "AI Designer" name.** It appears at SKILL.md:7 "# AI Designer" and in the marker text at SETUP.md:17 "(drafted by AI Designer, review before sending)". This is the first version's demo name, so replace it with the skill's name.
3. **Hard-coded occasions.** SKILL.md:20-23 fixes birthday, anniversary and holiday, with field names `birthday` and `join_date`. Replace this with per-flow triggers.
4. **Fixed four-source model.** SETUP.md:7 "The run needs four things". Replace it with per-flow data sources.
5. **"Setup reads nothing through [connectors]."** SETUP.md:10 contradicts the PRD (PRD:87), which says Claude finds and helps connect connectors. Replace it.
6. **Numbered setup steps.** SETUP.md:5, 15 and 19 contradict "Goal-driven, not step-driven" (PRD:85). Replace them.
7. **Configurable `Outbox`.** SETUP.md:17 "`Outbox` (default `out/`)". The PRD fixes the path as `out/<date>/<flow>/`. Remove the setting.
8. **Local `.eml` as the "draft".** SKILL.md:29. The PRD's `draft` mode makes the draft in the channel (PRD:114). The `.eml` file could survive only as part of `files` mode, which is a decision to make.
9. **"Re-running setup overwrites the config."** SETUP.md:3 contradicts "runs again to add or change a flow" (PRD:83). Replace it.
10. **`test-data/` search hint.** SETUP.md:9 is a leftover from the `ai-designer-demo` project (PRD:26). Remove it or make it generic. Issue #37 does need test data for its Done-when runs, but that belongs with the tests, not as a search hint in setup. See section 3, question 1.
11. **Narrow descriptions.** Each of these describes only the first version's single case and must be rewritten for "any recurring branded content". Each change also needs a plugin version bump, per CLAUDE.md:
    - SKILL.md:3 frontmatter: "Make today's staff greeting cards (birthdays, work anniversaries, holidays) and ready-to-send email drafts."
    - plugin.json:4: "recurring staff greetings (birthdays, work anniversaries, holidays) as branded cards and email drafts that a person reviews and sends".
    - marketplace.json:27: "recurring staff greetings as branded cards and email drafts".
    - Outside the required read list: `.claude/CLAUDE.md:29` "`brand-posts` (staff birthday/anniversary/holiday cards + email drafts)" and `README.md:120` "`/office:brand-posts [YYYY-MM-DD]` or `/office:brand-posts setup` | Find the day's birthdays, work anniversaries and holidays…" carry the same narrow wording and the old invocation syntax.

**Broken or dangling references:**

12. **`scripts/` in SKILL.md:27.** The line says "the scripts in `scripts/` render them (their usage line says how to pass the messages)", but the skill folder has no `scripts/` directory. Only SKILL.md and SETUP.md exist. SETUP.md:23 says setup should "put the generator code the run needs here (e.g. `scripts/render.py` taking a date)" in the project. The run therefore depends on code that a past setup run happened to write. No script contents or usage contract is defined anywhere, and the PRD's project structure (PRD:50-58) has no `scripts/` folder.
13. **The config's "holiday list".** SKILL.md:23 refers to it, and SETUP.md:17 defines it under `Holidays` in `ai-designer.md`. It disappears with that file.
14. **No broken links inside the skill.** The one markdown link, `[SETUP.md](SETUP.md)` at SKILL.md:13, resolves.

## 3. Open questions

1. **Test data for the Done-when runs.** Issue #37 requires three flows to run "on test data", but the repo has none. Where does it live (in the repo, e.g. under the skill's evals; or in a separate scratch project)? Which connectors and accounts receive the `draft` and `send` test deliveries?
2. **"Or other" triggers and channels.** The Trigger and Channel fields both allow "or other" (PRD:70, 73). How far must #37 go: open-ended handling by Claude, or only the named values?
3. **Opt-out list.** What is its location, file format and key (email, id, name)? Is it per project, as PRD:129 says, or also per flow? Who maintains it?
4. **Journal schema and dedupe key.** PRD:130 lists date, flow, person or event, and status. PRD:103 adds "delivery result". Is the date the occasion date or the run date? (Weekly runs and the weekend rule make these differ.) Is each variant a row? What identifies a person or event when no id column exists?
5. **Dry-run and the journal.** Does `--dry-run` write to `out/` and to `journal.csv`? If it writes the journal, a later real run would skip those items.
6. **Variants with `draft` and `send`.** With 2 or 3 variants, does `draft` make one draft per variant or one draft with several attachments? What does `send` send?
7. **PNG versus HTML for email.** PRD:101 says PNG is "for chat channels". Does an email draft attach the HTML card, a PNG, or both? (PRD:114 says "with the card attached".)
8. **Generator code location.** The PRD's project structure has no `scripts/`. Should rendering code ship inside the skill, be generated into the project, or not exist, with Claude rendering each time?
9. **Runtime dependencies.** The current skill needs Python (`email` package, SKILL.md:29), and the PRD adds a headless browser. Must setup check for Python too? What happens in a cloud routine where neither may be present?
10. **Git two-writer conflicts.** PRD:124 says setup "must make sure that two writers do not conflict" but gives no mechanism: one routine per flow with separate paths, locking, or rebase-and-retry.
11. **Cloud storage with Google Drive or SharePoint.** How does a cloud routine read and write the project there (the connector, and the file layout under `out/`)?
12. **Local scheduled task in the CLI.** PRD:123 names Claude Code Desktop. What should setup do when the user runs it from the CLI, where that scheduler may not exist?
13. **`disable-model-invocation: true`** (SKILL.md:4). Does a scheduled task invoking `/office:brand-posts <flow>` still work with this flag, or must the flag change?
14. **Migration.** Should setup detect an existing `ai-designer.md` and migrate it to `brand/` and `flows/`, or ignore it?
15. **The AI marker's reach.** Does the marker go on the card image or HTML too, or only on message text? Is there one marker for all languages, or one per flow language?
16. **Data for `personal` personalization.** PRD:75 mentions "projects". Is that a separate data source per flow, and must setup find it?
17. **Output formats in `brand.md`.** If the brand defines several formats (e.g. 1080x1080 and A4), does each flow choose one, or does each run render all of them?
18. **The `grc-gdpr` check.** Who runs it, when (before merge, or inside setup for each project), and what artifact records the result?
19. **Weekend rule and schedule.** When a daily flow moves a Saturday occasion to Friday, does the Friday run find Saturday's items itself, or does the trigger logic shift the item's date?

## 4. Summary

| Status | Count |
|---|---|
| Met | 4 |
| Partial | 20 |
| Missing | 36 |
| **Total requirements** | **60** |

The total is 56 PRD requirements plus 4 from issue #37 (`/writing-for-agents` and three Done-when checks). The PRD's "Dashboard" (#38) and "Later" sections, including the `dashboard` delivery mode, are deferred and not counted.

**Verdict:** the current skill is the first version that the PRD's Problem section describes. It makes staff greeting cards and local `.eml` drafts from a fixed set of sources, and that is the only case it handles. Only 4 of 60 requirements are met:
- `setup` dispatch
- today as the default date
- no MCP setup instructions in the skill
- the human sends by default

All of the Partial rows have the right idea but the wrong shape. The brand, templates, outbox, triggers, audience and AI marker exist, but inside one root `ai-designer.md` with three hard-coded occasions, instead of a shared `brand/` plus per-flow `flow.md` files.

Everything that makes the skill universal and unattended is Missing:
- per-flow channel, delivery mode, variants, language, schedule and weekend rule
- the journal and opt-out list
- connector-backed draft and send
- PNG export and the browser check
- `--dry-run`
- scheduled tasks and cloud storage
- `AskUserQuestion`-driven, goal-based setup

None of issue #37's acceptance checks can pass yet. They need three working flows (one of them `cadence`), test data the repo does not have, `--dry-run`, real `draft` and `send` delivery, and the best-practices checklist in the PR Test Plan.

#37 is effectively a rewrite of both SKILL.md and SETUP.md, plus the plugin and marketplace descriptions and the README and CLAUDE.md wording. The questions in section 3 should be settled first, especially the test data and delivery accounts, the journal schema, and where rendering code lives.
