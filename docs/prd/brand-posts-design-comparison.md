# Design comparison: `office:brand-posts` universal (#37)

Date: 2026-12-15.

**Compared:**
- **A:** `docs/prd/brand-posts-design.md` (Superpowers brainstorming, approved 2026-12-14).
- **B:** `docs/prd/brand-posts-grill-notes.md` (grill-with-docs, concluded 2026-12-15, written without seeing A).

**Reference:** the PRD `docs/prd/brand-posts.md` (cited as PRD:line) and `docs/prd/brand-posts-gap-analysis.md` (GA; rows numbered 1–60 in section 1 table order, open questions as GA-Qn).

**Citations:** A by decision id (J1, S3, R1, P1, T1, B1…) or by section name (§flow.md schema, §journal schema, §Target layout). A's builder-check ids B1–B5 are written **A-B1…A-B5** so they don't look like B's decisions. B by decision number (D1–D30) or section (§Facts, §Still open).

## Agree

Both designs reached these. Where they agree on the core but differ in a detail, the detail is under [Differ](#differ).

- **Scope:** `dashboard` mode and the dashboard (#38) and the PRD's "Later" are out; modes are `draft` / `send` / `files`, `draft` the default. (A §Scope; B D9, D23, D14)
- **Rendering code ships inside the skill,** not generated into the project; the project keeps the PRD layout with no `scripts/`. (A R1, §Approach; B D1)
- **Dedupe key is (flow, item id, occasion date),** not the run date. (A J1; B D4)
- **Setup picks the item id column per flow:** id, else email, else name; recorded in `flow.md`. (A J2; B D4)
- **Delivery date = occasion date shifted by the weekend rule;** a run selects items by delivery date, the journal keeps the occasion date. (A J1; B D8)
- **Dry run:** output in `out/dry-run/…/<flow>/`, no journal rows, no delivery. (A J3; B D6)
- **`send` allows only 1 variant,** enforced by setup. (A J4; B D9)
- **`draft` with N variants makes N complete drafts;** the approver sends one and deletes the rest. (A J4; B D9)
- **`files` writes every variant.** (A J4; B D9)
- **`failed` journal rows don't block;** later runs retry them. (A §journal schema; B D5, D8)
- **Opted-out people get no journal row** (data minimisation). (A §journal schema; B D5)
- **Catch-up window per flow, default 3 days, 0 = none,** so a laptop off over a weekend doesn't skip people. (A-B4; B D8)
- **Cadence flows draw from a topic list;** the occasion date is the scheduled slot. (A-B3; B D20)
- **AI marker on message text only, never on the card,** in the flow's language. (A R5; B D12)
- **`personal` text uses only fields listed in `flow.md`;** Claude never browses for more. (A P3; B D13)
- **Opt-out list is project-wide with a per-flow column.** (A P1; B D7)
- **`grc-gdpr` runs once by the implementer, findings saved under `docs/prd/`;** setup only tells each company about personal data. (A P2; B D19)
- **Test data never in the repo;** a scratch project outside it, deliveries only to the tester. (A T1; B D18)
- **`disable-model-invocation`: test first;** keep if a Desktop task runs the skill, else remove it and narrow the description. (A S1; B D15)
- **Setup outside Desktop hands the schedule off:** it prints each flow's task to create in Desktop. (A S2; B D16)
- **One Desktop scheduled task per flow** is the local default. (A §gap rows 17/30/48/51; B D16, D27)
- **Email carries the card as an inline PNG;** the HTML card stays in `out/` and is never sent. (A R3; B D10)
- **"Other" triggers/channels are allowed only when setup can make them work,** else it offers the nearest named option. (A R6; B D3)
- **No-draft fallback:** an email draft to an `approver` with PNG and text, or `files`; `dashboard` not offered. (A §gap rows 31/47, `approver` field; B D23)
- **`flow.md` / `brand.md` are YAML front matter plus prose.** (A §brand.md schema, §flow.md schema; B D21)
- **Setup re-runs add or change one flow** and leave the others and `brand/` alone. (A §gap rows 8/21; B D27)
- **Setup helps connect a missing connector; the skill holds no MCP setup instructions.** (A §gap rows 11/24–26; B D22)
- **Housekeeping:** rewrite the narrow descriptions (SKILL.md, plugin.json, marketplace.json, README, CLAUDE.md via `revise-claude-md`), bump the version, drop "AI Designer", use `/writing-for-agents`. (A §gap table "Also changed", row 57; B §Still open 3)

## Differ

### 1. Rendering engine and runtime

- **A (R1, R2):** Python standard-library scripts (`find_items.py`, `render.py`, `png.py`, `journal.py`, `eml.py`). Setup writes `renderer: script` when Python is present, else `renderer: claude` (Claude renders the card itself). Setup checks for Python and for a headless browser (Edge, Chrome **or Playwright**) and helps install them.
- **B (D1, D2):** templates with named slots; one JavaScript fill file run inside headless Edge or Chrome, with thin PowerShell/shell launchers. No Python. Claude only supplies slot values and never edits template HTML. A new **consistency requirement** (from the user): same template + same values = same card. Python is a fallback only if the first spike fails.
- **Fit to PRD:** B. The PRD's users are non-technical and include small companies without servers (PRD:28, 36); the PRD already requires a headless browser (PRD:90), so B adds no dependency, while A adds Python. A's `renderer: claude` gives a different output path per machine, which the PRD doesn't forbid but which makes the same flow look different on two laptops. B narrows the PRD's browser list by dropping Playwright (PRD:90).
- **Recommendation:** B's design (slots, browser-only, consistency requirement, spike first). Keep Playwright as the documented fallback when neither Edge nor Chrome is installed, so B doesn't narrow the PRD. Drop A's `renderer: claude` path.

### 2. Cloud routines

- **A (A-B1, S3, S4, R2):** #37 builds and tests the cloud option **with a Git project only**; Drive and SharePoint are named "not supported yet" and go to a follow-up. Git pushes retry on refusal. A cloud run installs Playwright's browser at start. A-B1's reason: "A cloud run gets the repo, and with it the skill's scripts."
- **B (D17, §Facts):** all cloud routines, Git two-writer safety and Drive/SharePoint storage leave #37; flagged as a scope change needing PRD owner sign-off. Its facts: routines run on a fresh GitHub clone, persist only what they push, have Chrome preinstalled, and **do not get user-level plugins**: only skills committed in the repo.
- **Fit to PRD:** A, on paper: PRD:124 has setup offer a cloud routine and handle Git two-writer safety; B removes both. But A-B1's reason conflicts with B's documented fact: a routine gets the repo, not the plugin, so the skill's scripts are present only if the skill is copied into each project repo (and then misses plugin updates). A's Playwright install at run start is also unnecessary if Chrome is preinstalled.
- **Recommendation:** B's deferral, with the PRD owner's sign-off as B asks. If the owner wants the Git cloud path kept in #37, first verify B's "no user-level plugins in routines" fact in the S1/D15 spike, because A's plan depends on it being false.

### 3. Migration from `ai-designer.md`

- **A (T2):** no migration, because "the first version was never shipped to users". Setup ignores old files.
- **B (D14):** setup detects `ai-designer.md`, offers to reuse it as a starting point (brand, one flow per old occasion, holiday list → event list), asks the missing questions, never deletes the file. A run with the old file but no `flows/` says "run setup first".
- **Fit to PRD:** the PRD is silent (GA-Q14). A's premise is doubtful: `brand-posts` is listed as an active skill in the `office` plugin in `.claude/CLAUDE.md` and the marketplace, so anyone who installed it may have an `ai-designer.md`.
- **Recommendation:** B, or at minimum B's last bullet (a run that finds `ai-designer.md` without `flows/` stops with "run setup first"). Confirm with the PRD owner whether anyone used the first version; if nobody did, A's lighter approach is fine.

### 4. Variant labelling in drafts

- **A (J4):** each draft's subject is tagged `[Variant n of N]`.
- **B (D9):** no marker in subject or body, because it could be sent by mistake; the run report tells the approver which drafts belong together.
- **Fit to PRD:** B. The PRD's draft mode has the approver press Send (PRD:114); a tag left in the subject reaches every recipient.
- **Recommendation:** B.

### 5. Journal rows

- **A (§journal schema):** one line per item **per variant**; columns `run_at, flow, key, label, occasion_date, delivery_date, variant, channel, delivery, status, detail`. `label` holds a display name.
- **B (D5, D24):** one row per item **per attempt**, variants share it (`ref` lists every draft id); columns `occasion_date, flow, item_id, status, delivered_on, channel, ref, note`; adds status `unknown`.
- **Fit to PRD:** both meet PRD:103 and PRD:130. B keeps less personal data (no name), which fits PRD:129.
- **Recommendation:** B's row-per-item and columns, plus A's `run_at` timestamp (useful when two runs on one day collide) and B's `unknown` status.

### 6. Output formats per flow

- **A (R4):** a flow names a subset of the brand's formats and has a card template per format.
- **B (D11):** exactly one format per flow; two formats means two flows.
- **Fit to PRD:** both; the PRD only puts formats in `brand.md` (PRD:52).
- **Recommendation:** B. It keeps one template per flow and keeps journal and delivery per format separate. Rendering several formats per item is rare enough to justify a second flow.

### 7. PNG in email: inline and attached?

- **A (R3):** inline **and** attached, always.
- **B (D10):** inline; attached only when the connector can't place images inline.
- **Recommendation:** B, as the default. Attaching a copy too is harmless; leave it to the builder.

### 8. `draft` when the mail connector can't make the draft

- **A (A-B2):** `draft_via: connector | eml`. Without a capable connector, `draft` mode writes a local `.eml` (`X-Unsent: 1`) to `out/`.
- **B (D10, D23, D30):** a connector that can't place images inline attaches the PNG instead. A `.eml` is built only in `files` mode for email flows, and only if the spike shows it can be built without Python.
- **Fit to PRD:** B. PRD:114 defines `draft` as "a draft in the channel"; a file in `out/` is what PRD:117 calls `files`. A's `.eml` keeps the `draft` label on what is `files` behaviour, so the journal would record `drafted` for something nobody will see in their mailbox.
- **Recommendation:** B. A company without a mail connector chooses `files`, and gets the `.eml` there.

### 9. Opt-out list: location and matching

- **A (P1):** `brand/opt-out.csv`, columns `key, flows, added, note`; `key` holds any one identifier. A row blocks a person when it matches **any** of their id, email or name, case-insensitive, whatever the flow keys on.
- **B (D7):** `opt-out.csv` at the project root, columns `staff_id, email, name, flows, added_on, note`. Matches on staff ID or email; name is used **only** when the flow's item id is a name, and is flagged "matched by name only".
- **Fit to PRD:** location: B. `brand/` is for brand material (PRD:52–53) and the PRD's Later section plans to share `brand/` company-wide (PRD:148), which would carry a privacy list with it. Matching: A. With B, a row holding only a name doesn't block a flow keyed on staff ID, which breaks PRD:129 ("people on it get no content") and A's anti-goal.
- **Recommendation:** B's location and columns, with A's match-on-any-identifier rule, plus B's "matched by name only" flag in the report.

### 10. AI marker storage and default text

- **A (R5, §brand.md schema):** `ai_marker` in `brand.md` keyed by language; example text "Made with AI, reviewed by a person."
- **B (D12):** one marker in `brand.md` (suggested `🤖 Crafted by Claude AI`); a translated marker goes in each `flow.md` that needs it. No "review" wording, since it's false in `send` mode.
- **Fit to PRD:** PRD:132 sets the marker in `brand.md`, so A's storage fits better: all translations stay in `brand.md`, and two Norwegian flows share one line. B's argument against review wording also holds against A's example text.
- **Recommendation:** A's per-language map in `brand.md`, with B's default text and no review wording.

### 11. Cadence flows: item id and empty topic list

- **A (A-B3):** topic list optional; with no list Claude writes from the `brief`. The item key is the cadence date.
- **B (D20):** topic list required (setup writes about 8 with the user); the topic is the item id and is never reused on any date; when the list is empty the run makes nothing and reports "add topics". It never invents topics unattended. An optional fixed `Theme` line.
- **Fit to PRD:** the PRD says only "weekly posts" (PRD:42). B fits the PRD's "scheduled runs make the content without more work" less well when the list runs out, but A's improvising from the brief every week risks repeated ideas with nobody checking in `send` mode.
- **Recommendation:** B, with one addition: the report (and D24 alert) warns when two or fewer topics remain, so the list doesn't run dry unnoticed.

### 12. `grc-gdpr` check: what is checked, and setup's privacy step

- **A (P2):** the check runs on **this design**, before building; result in `docs/prd/brand-posts-gdpr.md`. Setup tells each company in one line and points to the plugin.
- **B (D19):** the check runs on the **finished** SKILL.md and SETUP.md, before merge; result in `docs/prd/brand-posts-gdpr-check.md`. Setup shows a privacy note per people-list flow and the user confirms before saving.
- **Fit to PRD:** PRD:129 says "check the design", which is A. B checks what actually ships.
- **Recommendation:** both: run it on the design now (cheap, can still change the design), and again on the finished skill before merge, in one file. Use B's per-flow confirmation in setup.

### 13. "Other" triggers and channels

- **A (R6):** accepted when Claude finds a connector or file that can do it; written in plain words with `custom: true`.
- **B (D3):** accepted only when the rule is a concrete, checkable statement in `flow.md` **and** the user has seen a dry run of the flow.
- **Recommendation:** B. A plain-words rule re-read on each unattended run can be read differently each time; B's gate fixes it once and shows it to the user.

### 14. `send` with `personal` personalization

- **A (§flow.md schema):** setup refuses `send` with `personal`, because PRD:115 limits `send` to "simple template flows that need no check".
- **B (D9, D25):** no such rule; setup only warns when a non-English flow picks `send`.
- **Fit to PRD:** A.
- **Recommendation:** A, keeping B's language warning as well.

### 15. Channels tested with real delivery

- **A (A-B5, T1):** email (`draft` via connector and `.eml`, `send`) and Teams (`send`, and the approver-email fallback). Slack described but untested.
- **B (D18):** email only; Teams and Slack covered by dry runs and setup's capability check.
- **Fit to PRD / issue:** issue #37 needs the flows to deliver with `draft` and `send`, which both meet. A proves more of PRD:73.
- **Recommendation:** A, if the tester has a Teams channel of their own to send to; otherwise B.

## Only in A

- **Time zone** (S5): one IANA zone in `brand.md`, overridable per flow; every run computes "today" in it. B never says which zone defines "today".
- **Local two-writer safety** (S3): the journal is append-only, and setup staggers flows' start minutes (08:00, 08:05). B leaves two Desktop tasks writing `journal.csv` at the same minute unaddressed; it defers only the Git case.
- **`send` requires `template`** (§flow.md schema), see [Differ 14](#14-send-with-personal-personalization).
- **Skill layout** (§Target layout: the skill): `SETUP.md` moves to `references/setup.md`, plus `flow-schema.md`, `brand-schema.md`, `journal.md`, `delivery.md`, `schedule.md`. B keeps `SETUP.md` (D19) and names no reference files.
- **`flow.md` details:** `min_years` for anniversaries, `schedule: {cron, window_days}`, `storage` in `brand.md`, `audience: the person`. (§flow.md schema, §brand.md schema)
- **Anti-goals** list and **alternatives considered** (§Scope, §Approach).
- **Explicit mapping of every gap row** to a design element (§How each gap-analysis row is addressed).

## Only in B

- **Consistency requirement and slot model** (D1): Claude supplies values only and never edits template HTML during a run.
- **Failure handling and alerts** (D24): a per-run `report.md`; desktop notification via a shipped notify script; an approver alert email; failures listed at the start of any manual command; status `unknown` that blocks retries after an unclear send; "late" and "given up" items in the report.
- **Fonts and scripts** (D25): fonts only from `brand/assets/fonts/`; setup checks the brand font covers the flow's script and adds a Noto fallback; sample card shown; text written natively, not translated; fixed template text in the flow's language.
- **Unattended permissions** (D26): narrow allow rules in `.claude/settings.json`, shown in plain words. A leaves this to the builder (§Left to the builder).
- **Setup re-run details** (D27): remove a flow (task and folder, journal kept), brand changes propagate per flow with consent, template before/after shown, tasks named `brand-posts-<flow>` and updated in place.
- **Messy source data** (D28): logo badge for a missing photo, `date_format` in `flow.md`, a missing column stops the flow with an alert, an unreachable source is picked up by catch-up.
- **Weekly `send` forbidden** (D29): `send` flows run daily; weekly look-ahead drafts are listed with their "send on" date. A's schema lets `send` use `window_days: 7`, which would send a Saturday greeting on Monday.
- **Catch-up limits** (D8): catch-up never reaches before the flow's `created` date; setup checks the schedule and weekend rule fit together; public holidays are not part of the weekend rule.
- **Dry run shows what a real run would do** (D6): it reads the journal and opt-outs, reports would-skip reasons and the delivery it would make, and replaces the previous dry-run output.
- **Connector fallback** (D22): if the user can't connect (blocked by an admin), setup offers a local copy of the file. Also resolves the issue-vs-PRD wording: sign-in always needs the user.
- **Name-only item id warning** (D4).
- **Desktop "Run now" acceptance check** (D15): a Desktop scheduled task completes a dry run and a `draft` run.
- **Test data recipe** (D18): ~8 fake people with a Saturday birthday, a same-name pair, an opted-out person and a missing photo.
- **Facts from the Claude Code docs** (§Facts), including that routines don't get user-level plugins.
- **Terms** glossary.

## Gap-analysis coverage

**No row is untouched by both designs,** but these are not fully met by either:

| Row | Requirement | A | B |
|---|---|---|---|
| 49 | Cloud routine offered, project on Google Drive, SharePoint or Git; the user decides (PRD:124) | Git only; Drive and SharePoint deferred (A-B1) | All of it deferred (D17) |
| 50 | With Git, each run commits; setup prevents two-writer conflicts | Covered (S3), but depends on the plugin being reachable in a routine (see [Differ 2](#2-cloud-routines)) | Deferred (D17) |

Either way, the PRD owner must sign off on what part of row 49 leaves #37.

**Rows that B doesn't address and A does.** Adopting B as the base needs these brought in from A:

| Row | Requirement | A covers it in |
|---|---|---|
| 2 | `brand/assets/` holds logo, fonts **and frames** (B covers fonts only, D25) | §Target layout, gap row 2 |
| 22 | SETUP.md written as goals and done-criteria, no numbered steps | §gap row 22 |
| 23 | Every setup question uses `AskUserQuestion` with options (B uses options in D8 but never states the rule) | §gap row 23 |
| 27 | Setup fills `brand/` from the user's files **or answers** | §gap rows 1/7/27 |
| 29 | Setup checks for a headless browser **and helps install one**, Playwright included (B assumes Edge/Chrome, D2) | R2 |
| 32 | Setup's done-criteria: every flow has source, template, channel, mode and schedule (or "none"), and the user saw the config (B refers to them in D16 but never states them) | §gap row 32 |
| 34 | No `flow` argument → all flows run | §gap rows 33/34 |
| 58 | The three acceptance flows named: birthday, anniversary and one `cadence` flow (B's test data has no cadence topic list) | T1, §gap rows 58/59 |
| 60 | `docs/best-practices/checklist.md` recorded in the PR Test Plan | §gap row 60 |

**Rows that A addresses only thinly** and B covers in depth: 21 (setup re-run, B D27), 25 (connector help, B D22), 41 (run report, B D24), and 11 for messy data (B D28).

🤖 Crafted by Claude AI
