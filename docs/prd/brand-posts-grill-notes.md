# Grill notes: making `office:brand-posts` universal (#37)

Started 2026-12-14. Inputs: `docs/prd/brand-posts.md` (minus Dashboard and Later) and `docs/prd/brand-posts-gap-analysis.md` (section 3 lists 19 open questions, cited below as GA-Qn).

Each entry records the decision and the reason. Entries are added in the order they were settled.

**Status:** grilling concluded 2026-12-15 with a shared understanding confirmed by the user. All 19 GA questions are settled (D1–D19), plus 11 gaps found during grilling (D20–D30). Not final: the user will compare these decisions against another design before finalising. Where a later decision amends an earlier one, the earlier entry says so.

## Decisions

### D1. Rendering: one script ships with the skill and does all filling and PNG export (GA-Q8)

- Setup writes each flow's templates with named **slots**, e.g. `{{name}}`, `{{photo}}`, `{{years}}`, `{{message}}`. The user doesn't need to supply templates, though setup may use the user's own templates if they offer them.
- The skill ships one script. At run time Claude only supplies the values; the script puts each value into its slot exactly and writes the HTML and, where needed, the PNG through a headless browser (narrowed to Edge or Chrome in D2).
- Claude never edits a template's HTML during a run.
- The project keeps the PRD's structure: no `scripts/` folder in the project.

**New requirement (from the user, not in the PRD): consistent output.** The same template with the same values always gives the same card. Layout, fonts, placement and styling never differ from person to person. Only slot values differ. By design, Claude-written text (`{{message}}` under `personal` personalization or with more than one variant) varies, but it always lands in the same slot with the same styling.

**Why:** the users aren't technical, so they must never see, write or fix code. A shipped script is tested once and fixed for everyone by a skill update, whereas code generated into each project (the first version's approach) is untested and caused the dangling `scripts/` reference. Having Claude fill templates by hand would break the consistency requirement. The PRD doesn't say where rendering code lives, so this fills a gap and contradicts nothing.

**Follows from this:** what runtime the script needs (GA-Q9, settled in D2), and whether a cloud routine has a browser (moot for #37, see D17).

### D2. Script runtime: the browser itself (GA-Q9, local part)

- The fill logic is one small JavaScript file shipped with the skill. A headless browser (Edge or Chrome) loads the template, fills the slots, and saves both the filled HTML (static, with no script left in it) and the PNG.
- The skill also ships two thin launchers, PowerShell for Windows and shell for Mac/Linux. They only locate the browser and pass the files. They hold no fill logic.
- The user needs nothing installed beyond Edge or Chrome, which the PRD already requires for PNG export. Setup checks for no Python.
- **The implementation starts with a small test:** prove that headless Edge and Chrome can fill a template and export both static HTML and PNG on Windows and Mac. **Fallback** if the test fails: a Python script, with setup guiding the Python install.

**Why:** non-technical users. Edge ships with every Windows machine and Chrome is common on Mac, but Python is on neither by default. Keeping the fill logic in one file keeps output identical on every machine (D1), which two full per-OS scripts would not.

**Cloud part of GA-Q9:** cloud routines are out of #37 (D17). For the follow-up ticket: routines have Chrome preinstalled (facts below).

### D3. "Or other" triggers and channels: allowed through a gate (GA-Q2)

- The skill fully defines the named values: Trigger `date-in-data`, `event-list` and `cadence`; Channel email, Teams and Slack.
- Setup accepts an "other" trigger or channel only when both hold:
  1. it writes the rule into `flow.md` as a concrete, checkable statement (e.g. "an item is a row in `people.xlsx` whose `email` is not in this flow's journal", or "deliver through the LinkedIn connector's create-post tool");
  2. the user has seen a `--dry-run` of the flow before it is saved.
- If setup can't do both, it tells the user and offers the closest named option.
- Issue #37's acceptance tests cover named values only. "Other" has no required test.

**Why:** the PRD promises "any recurring branded content", which rules out named values only. Free-text rules that Claude re-reads on every run could be read differently each time, which breaks the consistency requirement (D1) and is unsafe for unattended runs. The gate keeps flexibility while making each rule fixed and checked.

### D4. Journal key: flow + item id + occasion date (GA-Q4, part 1)

- A run skips an item when the journal already has a row with the same **flow**, **item id** and **occasion date**.
- **Occasion date:** the real date of the occasion before any weekend shift. For `cadence` flows it is the scheduled slot (e.g. Monday 2026-12-14).
- **Item id:** a column that setup picks and records in `flow.md`. It prefers a staff ID, then email, then name, and warns the user when name is the only choice. For event lists, the event name.
- Yearly occasions get a new occasion date each year, so they are made again each year.

**Why:** the run date would let overlapping daily and weekly runs, or a weekend shift, produce duplicates (a Monday weekly run and a Friday daily run would both make Nimal's Saturday card). A name alone merges two people with the same name.

### D5. Journal rows and statuses (GA-Q4, part 2)

- File: `out/journal.csv`. **One row per item per attempt.**
- Columns: `occasion_date, flow, item_id, status, delivered_on, channel, ref, note`.
  - `delivered_on`: the date the run delivered (may differ from `occasion_date` through the weekend rule).
  - `ref`: the draft or message id from the connector, or the `out/` path in `files` mode.
  - `note`: the error text on failure.
- Status values: `drafted`, `sent`, `filed`, `failed` (and `unknown`, added in D24, which blocks).
- Only `drafted`, `sent` and `filed` block a later run (key from D4). A `failed` item is retried by later runs (mechanism replaced by D8's catch-up window).
- Variants: one row per item, not per variant.
- Opted-out people are skipped silently and get no journal row.

**Why:** if every row blocked, one connector failure would mean the person never gets content. Writing nothing would hide the failure. One row per attempt keeps an honest history. Leaving opt-outs out of the journal keeps no record about people who asked to be left out (data minimisation).

### D6. Dry run has no side effects (GA-Q5)

- `--dry-run` never writes the journal and never calls a delivery connector: no drafts, no sends.
- It writes cards and message text to `out/dry-run/<date>/<flow>/`, replacing that folder's previous contents. Real runs never read `out/dry-run/`.
- It reads the journal and the opt-out list, and its report marks items a real run would skip, with the reason ("already drafted on 18th", "opted out").
- The report states the delivery a real run would make (e.g. "would create an Outlook draft to all-staff@…").

**Why:** a dry run that wrote the journal would silently cancel the real delivery (D4/D5 key). Separate output keeps test cards apart from real ones. Reading the journal and opt-outs makes the dry run show what a real run would actually do.

### D7. Opt-out list (GA-Q3)

- One file per project: `opt-out.csv` at the project root. Setup creates it with only the header. (This adds a file to the PRD's project structure, which names the list but not its location.)
- Columns: `staff_id, email, name, flows, added_on, note`. Fill in whatever is known.
- `flows`: blank means all flows. Otherwise it lists the flows to skip (e.g. `birthday`).
- Matching: skipped when staff ID or email matches. Name is used only when the flow's item id is a name; a name-only match is still applied but flagged in the run report as "matched by name only".
- Maintained by HR, either by editing the file or by asking Claude to add someone. No separate command.

**Why:** people may object to one kind of content and not another (per-flow opt-out also fits GDPR's per-purpose view). Flows identify people by different columns, so the list must hold several identifiers. Name-only matching can hit the wrong person, so it is applied cautiously and made visible.

### D8. Weekend rule, delivery date and catch-up window (GA-Q19)

- Each item has a **delivery date**: its occasion date (D4) moved by the flow's weekend rule. Friday before: Sat/Sun → Fri. Monday after: Sat/Sun → Mon. Same day: no change.
- A run picks up items whose delivery date falls in its window: today for a daily run, the period (e.g. next 7 days) for a weekly run. The journal still records the occasion date.
- **Catch-up window (new field in `flow.md`, an addition to the PRD's Flows table):** every real run also looks back N days for items whose delivery date has passed and that have no blocking journal row (D5), makes them and marks them "late" in the report. Setup asks N per flow with options: **3 days (default)**, 0 (never send late), 7 days, Other.
- Catch-up never reaches before the flow's creation date (setup records `created` in `flow.md`), so a new flow doesn't make past occasions.
- The catch-up window is also how `failed` items (D5) are retried. This replaces D5's "retried while the window includes it".
- Setup checks that the schedule and the weekend rule fit together (e.g. "same day" with a weekdays-only task leaves weekend items unmade). It warns and offers a fix.
- "Weekend" means Saturday and Sunday. Public holidays are not handled by the weekend rule in #37.

**Why:** a scheduled task always fires the same command with no date, so a missed run that fires later only knows "today". Without a look-back it would miss the items it was meant to handle. 3 days covers the common case of a computer off over a weekend (Friday's run firing on Monday). The right lateness limit depends on the content (a late birthday card is fine, a late event announcement is useless), so each flow sets its own.
**Correction during grilling:** the first proposal ("a missed run uses its scheduled date") was not implementable and was replaced before recording.

### D9. Variants per delivery mode (GA-Q6)

- `send`: setup allows only 1 variant. If the user asks for more, setup explains why and offers `draft`.
- `draft` with N variants: N separate, complete drafts per item (own card, own text). The run report tells the approver to send one and delete the rest. One journal row (D5); `ref` lists all draft ids.
- `files` with N variants: N cards and texts in `out/<date>/<flow>/`, suffixed `-v1`, `-v2`, `-v3`.
- No marker in subject or body distinguishes variants, since it could be sent by mistake.

**Why:** the variant picker is the dashboard (#38), out of scope. `send` has no human to choose, so multiple variants would all go out. A single draft with alternatives attached would need hand-editing, which is error-prone for non-technical approvers.

### D10. The card is delivered as a PNG on every channel (GA-Q7)

- Email shows the PNG inside the body, below the message text from the flow's email template. If the mail connector can't place images inline, the PNG is attached instead. Setup's connector-capability check finds out which.
- The HTML card is never sent. It stays in `out/<date>/<flow>/` as the PNG's source.
- Every run makes a PNG (not only for chat channels). `files` mode writes both HTML and PNG.

**Why:** an attached `.html` opens badly or not at all (phones especially), and Outlook's renderer drops much of the CSS a card uses, so the HTML can't be the body either. A PNG looks the same everywhere. This reads the PRD's "PNG for chat channels" as a minimum, not a limit.

### D11. One output format per flow (GA-Q17)

- `brand/brand.md` lists the brand's formats, each with a name and a pixel size (e.g. `square 1080x1080`, `a4 2480x3508`).
- Each flow picks exactly one format, stored in `flow.md` (a new field). Setup suggests one from the channel (`square` for email, Teams, Slack); the user can choose another.
- The flow's card template is designed for that size, and the renderer takes the size from the flow's format.
- Two formats for one occasion means two flows (e.g. `holiday-post` and `holiday-poster`).

**Why:** rendering every brand format on every run makes files nobody wants. One template can't look right at both 1080x1080 and A4, so a format belongs to a template, and a template belongs to a flow. Two flows keep schedule, journal and delivery separate for each format.

### D12. AI marker: message text only, translated per flow (GA-Q15)

- The marker is the last line of every message on every channel (email body, Teams/Slack text). Never on the card image or card HTML.
- One marker in `brand/brand.md`. Setup suggests `🤖 Crafted by Claude AI` (this repo's convention); the user can change it.
- When a flow's language differs from the marker's, setup writes a translated marker into that `flow.md` and shows it before saving. Runs use the flow's marker if present, else the brand marker.
- No "review before sending" wording.

**Why:** the PRD says "every message ends with an AI marker line", which is about message text. A marker on the card spoils a design that may be printed. An English line under a Norwegian message looks wrong. "Review before sending" is false in `send` mode. The old text names the demo ("AI Designer").

### D13. Data allowed in `personal` text (GA-Q16)

- `flow.md` lists the fields personal text may use (e.g. `Personal fields: first name, team, years of service, projects`). Setup suggests harmless work fields and asks the user to confirm; it never suggests contact details, addresses, health, family or salary.
- A flow may name a second data source (e.g. a projects sheet), joined to the main list by the item id (D4). Setup finds it like any other source (files or connector).
- Claude writes only from the listed fields and never invents facts. An empty field is left out; the item is still made.
- `template` flows use no data beyond their slots.

**Why:** GDPR data minimisation and purpose limitation. Without an allow-list, personal text could leak sensitive data to a wide audience or state invented facts about a real person.

### D14. Migration: an old `ai-designer.md` is a starting point (GA-Q14)

- When setup finds `ai-designer.md`, it says so and offers to reuse it.
- It proposes `brand/brand.md` from the old brand section and one flow per old occasion (`birthday`, `anniversary`, `holiday`); the old holiday list becomes the holiday flow's event list.
- It asks every question the old file can't answer: channel, delivery mode (default `draft`), variants, language, weekend rule, catch-up, schedule.
- Old templates are reused only if the user wants; setup rewrites them with slots (D1) and shows the result.
- Setup never deletes `ai-designer.md`; it tells the user the file is no longer used.
- A run that finds `ai-designer.md` but no `flows/` stops with "run setup first".

**Why:** the existing user shouldn't re-answer what they already answered, but a silent conversion would have to guess fields the old file never had. Deleting the user's file isn't the skill's call.

### D15. `disable-model-invocation`: decided by test, Desktop scheduling must work (GA-Q13)

- **Hard requirement (from the user):** a Claude Desktop scheduled task can run every flow. Acceptance check for #37: a Desktop scheduled task fired with "Run now" completes a `--dry-run` and a `draft` run.
- The first implementation test fires `/office:brand-posts <flow> --dry-run` from a Desktop scheduled task (and a cloud routine, if available) with the flag on.
  - Runs: keep the flag.
  - Doesn't run: remove the flag, and narrow the description so it triggers only on an explicit request to run or set up brand posts. Delivery still follows only `flow.md`.
- Session-scoped `/loop`/`CronCreate` is not a supported way to schedule flows.

**Why:** the flag guards against Claude starting the skill unasked, which matters once `send` exists. The docs confirm it blocks session-scoped scheduled runs but are silent on Desktop tasks and routines, so only a test can tell. When the flag and Desktop scheduling conflict, Desktop scheduling wins.

### D16. Setup in the CLI hands the schedule off to Desktop (GA-Q12)

- In Claude Desktop, setup creates one scheduled task per flow itself (the PRD default).
- In the CLI, setup shows exact Desktop steps and the prompt to paste for each flow, and records that flow's schedule in `flow.md` as `pending: create in Desktop`. Setup's done-criteria accept this as an answered schedule.
- Later setup runs and normal runs remind the user about pending schedules.
- OS-level schedulers (Task Scheduler, cron with `claude -p`) are not offered in #37.

**Why:** the CLI has no lasting local scheduler (facts below), and OS schedulers are technical, differ per OS, and are hard for non-technical users to debug. The Desktop task keeps local files and local connectors, which the PRD's default needs.

### D17. Cloud routines are out of #37 (GA-Q10, GA-Q11, cloud part of GA-Q9)

- #37 supports only the local Desktop scheduled task. Setup tells the user that runs need the computer on (and awake). Missed runs are covered by Desktop's single catch-up run plus D8's catch-up window.
- Cloud routines, Git two-writer safety (GA-Q10) and Google Drive/SharePoint project storage (GA-Q11) move to a **follow-up ticket**, starting from the facts below.
- ⚠️ **Scope change against the PRD** (which has setup offer a cloud routine). Needs the PRD owner's agreement before implementation.

**Why:** routines only work on a fresh GitHub clone and keep only what they push, so Drive/SharePoint can't be the working folder. User-level plugins are not available in routines, so the skill would have to be copied into every project repo and would miss updates. The feature is in research preview and needs plan/owner settings. Making it work means Git commits and two-writer handling, which is technical work for non-technical users.

### D18. Test data and test deliveries (GA-Q1)

- The test project lives **outside the repo**, in a scratch folder the tester chooses. Nothing test-related is committed.
- Made-up data only: about 8 people (fake names, staff IDs, `example.com` emails), including a Saturday birthday, two people with the same name, one person in `opt-out.csv`, one row with no photo. Placeholder avatars, made-up brand. No real personal data.
- `draft` and `send` tests deliver only to the tester's own mailbox through their own Outlook connector.
- Email is the only channel with a real delivery test. Teams/Slack are covered by `--dry-run` and setup's connector-capability check.
- The PR Test Plan records the recipe for the test data (the list above) and the results: runs, journal rows, screenshots of the draft and sent email, plus the Desktop scheduled-task check (D15).

**Why:** a separate folder tests the skill the way a customer uses it (their own project) and keeps the repo free of test files and any risk of real data. The recipe lets a reviewer rebuild equivalent data. Delivering only to the tester avoids emailing real people.

### D19. `grc-gdpr` check: once before merge, plus a privacy step in setup (GA-Q18)

- The implementer runs the `grc-gdpr` plugin once on the finished SKILL.md and SETUP.md, before merge. Findings are fixed or explained.
- The result goes to a new file, `docs/prd/brand-posts-gdpr-check.md`, linked from the PR Test Plan.
- For every flow that uses a people list, setup shows a short plain-English privacy note (the flow uses staff birthdays/photos; the company must be allowed to use them for this, e.g. with consent; people can opt out via `opt-out.csv`). The user confirms before the flow is saved. Setup doesn't need `grc-gdpr` installed.

**Why:** the lawful basis is the customer company's responsibility, not the skill's, but setup can make sure they've thought about it. Customers mostly won't have `grc-gdpr` installed, and a GDPR report isn't actionable for an HR user. The design itself is checked once, where findings can be fixed.

### D20. `cadence` flows draw from a topic list (new gap)

- A `cadence` flow's data source is a topic list, e.g. `flows/<flow>/topics.csv` with `topic, notes`. Setup writes the first list with the user (about 8 topics) or uses one the user has.
- Each slot takes the next topic, in file order, that has no blocking journal row for this flow on **any** date. The topic is the item id (D4) and the slot is the occasion date.
- Card and message text are written from the topic, within the flow's personalization and language. A `template` cadence flow fills slots from the topic row.
- When no unused topic is left, the run makes nothing and the report says "topic list empty, add topics". It never invents topics unattended.
- `flow.md` may have a fixed `Theme` line that every post follows.

**Why:** a cadence trigger has a date but no subject. Free improvisation each week drifts in tone and repeats ideas, which breaks the consistency requirement (D1). A list the user controls keeps unattended runs predictable. Note that the topic check spans all dates, unlike D4's key, so a topic is never reused.

### D21. `flow.md` and `brand.md` format: fixed fields plus free text (new gap)

- Both files start with YAML front matter whose key names and allowed values SKILL.md defines (e.g. `trigger`, `date_field`, `source`, `item_id`, `channel`, `audience`, `delivery`, `variants`, `catch_up_days`, …).
- Below it, a plain-language section for text by nature: theme, an "other" trigger's rule (D3), approver notes; for `brand.md`, tone.
- A run that finds a missing or invalid field skips that flow, names the field in its report and says "run setup to fix". It never guesses.

**Why:** unattended runs and setup re-runs must read and change single fields reliably. Free prose can be read two ways and gets lost when rewritten, which breaks the consistency requirement (D1).

### D22. Connectors: setup helps connect, the user signs in (new gap: issue vs PRD)

- Setup names the connector a source or channel needs and why, gives the shortest path to connect it where the user is working (connector settings in Desktop/claude.ai, `/mcp` in the CLI), waits, then checks it can actually read the source or reach the channel.
- If the user can't connect (e.g. blocked by an admin), setup offers a local copy instead ("download the file into the project folder") and the flow records the local path.
- The skill files hold no MCP setup instructions (PRD); Claude works out the steps at setup time.
- Follows the PRD's "helps connect". The issue's "connects itself" isn't possible: connector sign-in (OAuth) always needs the user.

**Why:** sign-in is a human step by design. A local-file fallback keeps small companies without connector access able to use the skill.

### D23. Fallback when a channel can't hold a draft (new gap)

- Setup checks the channel connector's capabilities. If `draft` is chosen and there is no draft action, it offers:
  1. **Approval email (recommended):** the run creates an email draft to the approver with the PNG and the ready-to-post text; the approver posts it by hand.
  2. `files`: PNG and text to `out/` only.
  3. `send`: post directly, only with 1 variant (D9), with setup stating plainly that nobody checks it first.
- Recorded in `flow.md`, e.g. `delivery: draft`, `draft_via: approver-email`, `approver: <address>`.
- Journal status `drafted`; `ref` points at the email draft.

**Why:** the PRD's fallback minus the out-of-scope `dashboard` (#38). Posting straight away would skip the approval the PRD makes the default; doing nothing would make the flow useless.

### D24. Failure handling and alerts for unattended runs (new gap)

- One failed item doesn't stop the run: it writes a `failed` row (D5) with the error in `note` and carries on with the rest.
- Every real run writes `out/<date>/<flow>/report.md` listing items made, delivered, skipped, failed and why. Items retried by catch-up are marked "late"; items that leave the catch-up window unmade are reported as "given up".
- On any failure:
  1. **Desktop notification** on the laptop (Windows built-in notification from PowerShell, Mac `osascript`), raised by a small notify script shipped with the skill next to D2's launchers. Needs no connector.
  2. **Approver alert email** (sent, not drafted) to the `approver` in `flow.md`, when mail works. Internal notice only, never to the audience. Setup asks for the approver with the delivery mode, defaulting to the setup user.
  3. Any `/office:brand-posts` command a person runs starts by listing unresolved failures from the last 7 days.
- **New journal status `unknown`** (amends D5): the delivery result is unclear (e.g. a connector timeout). It blocks automatic retries like `sent`; the report and alerts ask a person to check and, if needed, rerun the flow for that date by hand.
- Claude Code's push notification is tried in the first implementation test and added only if it works from a Desktop scheduled task.

**Why:** nobody watches scheduled runs, and the failing part is often the mail connector itself, so email alone can't be relied on. A desktop notification needs no connector. `unknown` prevents double-sending when a send may already have gone out.

### D25. Languages and fonts (new gap)

- Brand fonts live in `brand/assets/fonts/`; templates load fonts only from there, never from the system.
- For each flow language, setup checks the brand font covers its script. If not, it adds a free matching font (e.g. Noto Sans Tamil, Noto Sans Sinhala) as a fallback after the brand font, and shows a sample card in that language before saving.
- Text is written directly in the flow's language, not translated from English. For non-English flows setup recommends `draft`, and warns if the user picks `send`.
- Fixed template text (e.g. the heading) is written in the flow's language at setup and checked by the user; only the message slot varies per item.

**Why:** system fonts differ between machines, so cards would render differently (breaks D1) or show empty boxes for scripts the brand font lacks. A human reader is the only reliable check on text in languages the team may not read well.

### D26. Unattended permissions: narrow allow rules (new gap)

- Setup writes allow rules into the project's `.claude/settings.json` covering only: the skill's launcher and notify scripts (D2, D24), file writes inside the project folder, and the exact connector tools the flows use (create-draft; send only for `send` flows).
- Setup shows the rules in plain words before writing them ("brand-posts may create Outlook drafts and save files in this folder").
- Each flow's schedule ends with a "Run now" dry run from the Desktop task. Because a dry run makes no connector calls (D6), the report names the first real scheduled run as the point where delivery permissions are confirmed.
- Adding a channel later adds only that channel's tools. Setup never turns permission checks off.

**Why:** a permission prompt in an unattended run hangs it with no failure alert. Turning checks off entirely would let anything in the run act, including unintended sends.

### D27. Setup re-runs change only what the user names (new gap)

- A re-run starts by listing existing flows and offers: add a flow, change one, remove one, change the brand.
- Each change touches only what it names: a new flow writes only its folder and task; a field change edits only those fields.
- Templates are never silently overwritten: setup shows the before/after and asks, so user edits survive unless the user agrees.
- Brand changes list affected flows and ask per flow whether to update its templates.
- Removing a flow deletes its scheduled task and folder after confirmation; its journal rows stay.
- One scheduled task per flow, named `brand-posts-<flow>`, updated in place, never duplicated.

**Why:** the PRD has setup run again "to add or change a flow". The first version's "re-running overwrites the config" loses user work, and recreating tasks would make runs fire twice.

### D28. Missing or broken source data (new gap)

- Runs read the source fresh every time (local file or connector); no snapshot.
- Missing photo: the brand logo badge fills the photo slot; the item is made and the report notes "no photo".
- Dates: setup records the source's date format in `flow.md` (e.g. `date_format: DD/MM/YYYY`). A value that doesn't match is skipped for that person and reported. The run never guesses.
- A column named in `flow.md` is missing: the flow stops, the report names the column, the D24 alert fires, the user is told to run setup.
- Source unreachable: the flow makes nothing that day, the D24 alert fires, and the catch-up window (D8) picks the items up once the source is back.

**Why:** real lists are messy. Guessing a date can send a card on the wrong day, which is worse than a reported skip. A missing photo shouldn't cost someone their card.

### D29. Weekly look-ahead vs delivery timing (new gap)

- `send` flows must run daily; setup offers no other schedule for `send`, so each item goes out on its delivery date.
- Weekly look-ahead is allowed for `draft` and `files` flows. Drafts carry no date marker (D9); the run report lists each draft with its delivery date ("send on Fri 18 Dec").
- Scheduled "send at" on drafts is not in #37.

**Why:** a weekly `send` run would send every item early (a Saturday birthday greeting on Monday). Preparing drafts ahead suits a weekly reviewer, but the approver needs to know when each should go out.

### D30. `files` mode outputs; `.eml` kept for email flows if feasible (gap analysis section 2, item 8)

- Per item and variant: card PNG and HTML (D10), and `message.txt`.
- Email flows also get an `.eml` draft (PNG inline in the body, marker at the end), built by the shipped scripts without Python (D2).
- If D2's first test shows the `.eml` can't be built reliably without Python, it is dropped and setup tells the user; PNG and `message.txt` always stay.

**Why:** for companies without a mail connector, an `.eml` that opens as a ready Outlook email is the easiest manual path. Python was removed in D2, so the `.eml` must not bring it back.

## Facts found (Claude Code docs, checked 2026-12-14)

Used by the schedule and storage decisions. Sources: code.claude.com/docs/en/ skills, scheduled-tasks, desktop-scheduled-tasks, routines, cloud-environments.

- `disable-model-invocation: true` stops a skill from running when a session-scoped scheduled task (`/loop`, `CronCreate`) fires with it as the prompt: the command arrives as plain text. The docs don't say whether it also blocks Desktop scheduled tasks or cloud routines.
- Desktop scheduled tasks need the Desktop app running and the computer awake. A run slept through is skipped, but on wake/start Desktop starts **one** catch-up run for the most recent missed time in the last 7 days. They see local files, local MCP servers and connectors.
- The CLI has no durable local scheduler: `/loop`/`CronCreate` live only while the session runs and have no catch-up. `/schedule` in the CLI creates cloud routines.
- Cloud routines run on an Ubuntu VM with Python, Node and Chrome (`/usr/bin/google-chrome`) preinstalled. They get the user's claude.ai connectors, not local MCP servers. They work on a fresh clone of a GitHub repo each run and persist only what they push (to `claude/`-prefixed branches by default). User-level plugins are **not** available; only skills committed in the repo are. Minimum interval 1 hour. Research preview. Need a Pro/Max/Team/Enterprise claude.ai login; Team/Enterprise need the owner's toggle.

## Terms

- **Slot:** a named placeholder in a template, e.g. `{{name}}`, that the run fills with exactly one value.
- **Item:** one thing a flow makes content for on one occasion: a person's birthday, one event, or one cadence slot.
- **Occasion date:** the real date of an item's occasion, before any weekend shift. Not the run date and not the delivery date.
- **Approver address:** the person a flow alerts on failure and, for channels without drafts, sends the review copy to. Defaults to the setup user.
- **Delivery date:** the occasion date moved by the flow's weekend rule; the day the content should go out.
- **Catch-up window:** how many days back a run looks for items whose delivery date passed without a blocking journal row.
- **Item id:** the value that identifies the person or event behind an item, taken from a column setup chose.

## Still open

No design question is open. These need action before or at the start of implementation:

0. **Comparison against another design.** The user will compare these decisions with another design before finalising; any decision may change as a result.
1. **PRD owner sign-off on D17** (cloud routines moved out of #37), and a follow-up ticket for cloud routines, Git two-writer safety and Drive/SharePoint storage.
2. **First implementation test (spike)**, whose results can change decisions:
   - D2: headless Edge/Chrome fills a template and exports static HTML + PNG on Windows and Mac (fallback: Python).
   - D15: a Desktop scheduled task runs the skill with `disable-model-invocation: true` (if not, remove the flag).
   - D24: Claude Code push notification works from a Desktop scheduled task (if not, leave it out).
   - D30: `.eml` can be built without Python (if not, drop it).
3. **Housekeeping from the gap analysis (section 2), not decisions:** rewrite the narrow descriptions in SKILL.md, `plugin.json`, `marketplace.json` and README; bump the `office` plugin version; update `.claude/CLAUDE.md`'s brand-posts line through `claude-md-management`; remove the "AI Designer" name and the `test-data/` hint; write skill files with `/mattpocock-skills:writing-for-agents`.
