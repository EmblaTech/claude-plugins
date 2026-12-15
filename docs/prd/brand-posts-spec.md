# Spec: make `office:brand-posts` universal (#37)

Date: 2026-12-15. Status: final design, ready for implementation once the [sign-off](#needs-prd-owner-sign-off) items are answered. Issue: #37 (blocks #38).

**Sources, highest authority first.** This spec makes no new design decisions. Where it says something, one of these says it first:

1. `docs/prd/brand-posts-decisions.md`, cited **dec n**.
2. `docs/prd/brand-posts-grill-notes.md` (design B, the base), cited **Dn**.
3. `docs/prd/brand-posts-design.md` (design A), cited **A:id** (e.g. A:S5) and used only where dec carries it over.
4. `docs/prd/brand-posts.md` (the PRD), cited **PRD:line**. #37 covers everything in it except Dashboard and Later.
5. `docs/prd/brand-posts-gap-analysis.md`, cited **row n** (rows 1–60, in section 1 table order).

If this spec seems to disagree with a source, the source higher in the list wins. Report the disagreement; don't settle it in code. Anything the sources leave undecided is listed under [Open](#open).

## Contents

- [Problem statement](#problem-statement)
- [Solution](#solution)
- [Terms](#terms)
- [User stories](#user-stories)
- [Implementation order](#implementation-order)
- [Spikes](#spikes)
- [Project layout](#project-layout)
- [Skill layout](#skill-layout)
- [`brand/brand.md` schema](#brandbrandmd-schema)
- [`flows/<flow>/flow.md` schema](#flowsflowflowmd-schema)
- [Journal](#journal)
- [Opt-out list](#opt-out-list)
- [Setup behaviour](#setup-behaviour)
- [Run behaviour](#run-behaviour)
- [Delivery](#delivery)
- [Failure handling](#failure-handling)
- [Scheduling](#scheduling)
- [Housekeeping changes](#housekeeping-changes)
- [Testing decisions and test plan](#testing-decisions-and-test-plan)
- [Gap-row mapping](#gap-row-mapping)
- [Needs PRD owner sign-off](#needs-prd-owner-sign-off)
- [Out of scope](#out-of-scope)
- [Open](#open)

## Problem statement

HR and marketing teams make the same branded messages again and again by hand: birthday cards, work anniversaries, holiday greetings, event announcements and weekly posts (PRD:21). The first version of `office:brand-posts` handles only one case, staff greeting cards as local `.eml` files, from one root config `ai-designer.md` with three hard-coded occasions (PRD:23). It meets 4 of the 60 requirements (gap analysis §4). It has no journal, opt-out list, delivery through connectors, PNG export, dry run or scheduling. Its run also depends on a `scripts/` folder that doesn't exist.

The users aren't technical and may work at small companies without servers (PRD:25, PRD:33). Whatever setup builds has to keep running unattended, without the user ever seeing, writing or fixing code (D1).

## Solution

One skill makes any recurring branded content. The setup user describes the need in plain words. Setup builds a project with a shared `brand/`, one `flow.md` per flow and the flow's templates. It then creates one scheduled task per flow. Each scheduled run finds that day's items, makes a branded card (HTML and PNG) and message text, and delivers them in the flow's mode:

- `draft` (the default): a real draft in the channel.
- `send`: sends without a person.
- `files`: writes to `out/` only.

The run records each item in an append-only journal and reports what it did. Rendering is deterministic: a fill script shipped with the skill puts values into named slots inside headless Edge or Chrome, so the same template with the same values always gives the same card (D1, D2, dec 1).

## Terms

These are the leading words of this spec and of the skill. Use them as defined.

- **Flow:** one kind of recurring content with its own `flow.md`, templates, schedule and journal rows, e.g. `birthday`.
- **Item:** one thing a flow makes content for on one occasion: a person's birthday, one event, or one cadence slot.
- **Item id:** the value that identifies the person or event behind an item, from the column setup chose (D4). For `cadence` flows it is always the cadence date (dec 11).
- **Occasion date:** the real date of the occasion, before any weekend shift. For `cadence` flows, the scheduled slot (D4).
- **Delivery date:** the occasion date moved by the flow's weekend rule: the day the content should go out (D8).
- **Catch-up window:** `catch_up_days`, how many days back a run looks for items whose delivery date passed with no blocking journal row (D8).
- **Slot:** a named placeholder in a template, e.g. `{{name}}`, that the fill script fills with exactly one value (D1).
- **Consistency rule:** same template + same slot values = same card. Only slot values differ between items (D1).
- **Approver:** the person a flow alerts on failure and, for channels without drafts, sends the review copy to. Defaults to the setup user (D23, D24).
- **Rescue copy:** the card and text saved to `out/<date>/<flow>/` when a delivery clearly failed (dec 8).
- **Blocking row:** the latest journal row for an item when its status is anything other than `failed` (dec 5).

## User stories

Setup user (HR, marketing or admin):

1. As a setup user, I want to describe what I need in plain words, so that I never fill in a config by hand.
2. As a setup user, I want every question to offer suggested options plus "Other", so that I can answer without knowing the vocabulary.
3. As a setup user, I want setup to create only the flows I ask for, so that my project holds nothing I don't use.
4. As a setup user, I want setup to find my people list, photos, brand notes and event lists, in local files or through connectors, so that I don't have to point at every file.
5. As a setup user, I want setup to tell me which connector a source needs and the shortest way to connect it, and then check that it works, so that sign-in is the only thing I do myself.
6. As a setup user whose admin blocks a connector, I want to use a local copy of the file instead, so that I can still use the skill.
7. As a setup user, I want setup to build `brand/` from my files or my answers, so that a company without brand guidelines can still start.
8. As a setup user, I want setup to write each flow's templates in my brand and show me a sample card, so that I can approve how the cards look before anything goes out.
9. As a setup user, I want setup to keep my own templates if I offer them, so that existing designs survive.
10. As a setup user, I want setup to check that Edge or Chrome is installed, and to help me install Chrome if neither is, so that cards render.
11. As a setup user, I want setup to check that the channel's connector can make drafts or send, so that I learn about a gap now rather than on the first scheduled run.
12. As a setup user whose channel can't hold drafts, I want to get the review copy as an email draft instead, so that a person still approves each post.
13. As a setup user, I want setup to refuse `send` for flows with `personal` text or more than one variant, so that nothing unchecked about a real person goes out.
14. As a setup user, I want a warning when a non-English flow picks `send`, so that I know nobody checks the language.
15. As a setup user, I want setup to check that my brand font covers each flow's script and add a matching fallback font if it doesn't, so that Sinhala or Tamil cards don't show empty boxes.
16. As a setup user, I want a short privacy note for every flow that uses a people list, which I confirm, so that I know the company needs a lawful basis.
17. As a setup user, I want setup to warn me when the item id can only be a name, so that I know two people with the same name could be merged.
18. As a setup user, I want setup to record the source's date format, so that runs never guess dates.
19. As a setup user, I want to choose the catch-up window per flow (3 days by default), so that a late birthday card is allowed but a late event announcement isn't.
20. As a setup user, I want setup to create one scheduled task per flow in Desktop, so that runs happen without me.
21. As a setup user working in the CLI, I want exact Desktop steps and a prompt to paste for each flow, so that I can schedule flows without Desktop setting them up.
22. As a setup user, I want setup to warn me when a flow's schedule and weekend rule don't fit together, so that weekend items aren't silently left unmade.
23. As a setup user, I want setup to show me the permission rules in plain words before writing them, so that I know what unattended runs may do.
24. As a setup user, I want to write a topic list with setup for a weekly post, so that unattended posts stay on brand and don't repeat.
25. As a setup user, I want to re-run setup to add, change or remove one flow, or change the brand, without other flows changing, so that my edits survive.
26. As a setup user, I want to see the before and after of any template change and agree to it, so that my hand edits are never lost.
27. As a setup user, I want setup to say it's done only when every flow has a source, template, channel, delivery mode and schedule (or an explicit "none"), and I've seen the config, so that nothing is left half set up.
28. As a setup user with a v1 project, I want a run to tell me to run setup first, so that the old `ai-designer.md` isn't half used.

Approver:

29. As an approver, I want `draft` mode to put real drafts in my mailbox or channel, so that pressing Send is the approval.
30. As an approver, I want each variant as its own complete draft with no variant tag in it, so that I send one and delete the rest without a tag reaching recipients.
31. As an approver, I want the run report to group the drafts that belong together and give each a "send on" date, so that weekly look-ahead drafts go out on the right day.
32. As an approver, I want the card inline in the email body, so that recipients see it straight away in any mail client.
33. As an approver, I want an alert email and a desktop notification when a run fails, so that unattended failures don't go unnoticed.
34. As an approver, I want every manual command to start by asking me about deliveries whose result is unclear, so that nothing is sent twice or silently lost.
35. As an approver, I want a rescue copy when a delivery clearly fails, so that I can send it by hand.
36. As an approver, I want late items marked "late" and missed items marked "missed", so that I know what went out off schedule.
37. As an approver, I want a warning when 2 or fewer topics remain in a `send` cadence flow, so that the list doesn't run dry unnoticed.

Recipient and opted-out person:

38. As a person on the opt-out list, I want to get no content from the flows I opted out of, and have no journal row recorded about me, so that my objection is respected.
39. As a recipient, I want to get each item once, even when daily and weekly runs overlap or a missed run catches up, so that I'm not spammed.
40. As a recipient, I want every message to end with an AI marker in my language, so that I know AI wrote it.
41. As a recipient, I want `personal` text to use only work facts the flow allows, and never invented ones, so that nothing private or false is said about me.

HR maintainer and tester:

42. As an HR maintainer, I want to add someone to `opt-out.csv` by editing it or by asking Claude, matched by id, email or name, so that one row blocks the person in every flow it names.
43. As a tester, I want `--dry-run` to make the content for any date without delivering or writing the journal, and to show what a real run would skip and deliver, so that I can test a flow safely.
44. As a tester, I want the Desktop task's "Run now" to complete a dry run and a draft run, so that I know scheduling works.

## Implementation order

1. **Spikes** (below). Their results can change the design, so run them first and record each result in the PR.
2. **`grc-gdpr` check on this spec** (dec 12). Record the findings in `docs/prd/brand-posts-gdpr-check.md` and fold them in before building.
3. **Build** the skill to this spec. Write every `SKILL.md` and `references/` file with `/mattpocock-skills:writing-for-agents` (row 57). Do the [housekeeping](#housekeeping-changes).
4. **`grc-gdpr` check on the finished skill** before merge, in the same file (dec 12). Fix or explain each finding.
5. **Test plan** below, recorded in the PR Test Plan.

## Spikes

Each spike is done when its question has a yes or no answer, with evidence (commands run, files produced, screenshots), recorded in the PR Test Plan. Applying a failed spike's fallback is part of #37.

| # | Question | Pass | If it fails |
|---|---|---|---|
| S1 Rendering (D2, dec 1) | Can headless Edge **and** Chrome, on Windows **and** Mac, load a template, run the shipped fill script to fill its slots, and save a static filled HTML (no script left in it) plus a PNG at the flow format's pixel size? Also: does rendering the same template with the same values twice give the same output (consistency rule)? | Keep the browser-only design: one JavaScript fill file plus thin PowerShell and shell launchers. | B's fallback (D2): a Python fill script, with setup guiding the Python install. Slots, the consistency rule, and "Claude never edits template HTML" all stay. |
| S2 `disable-model-invocation` (D15, dec 2) | With `disable-model-invocation: true`, does `/office:brand-posts <flow> --dry-run` run when fired from (a) a Claude Desktop scheduled task and (b) a Claude app scheduled task? | Keep the flag. | Remove the flag, and narrow the `description` so the skill triggers only on an explicit request to run or set up brand posts. Delivery still follows only `flow.md`. Desktop scheduling must work either way (hard requirement, D15). |
| S3 Push notification (D24) | Does Claude Code's push notification reach the user when fired from a Desktop scheduled task? | Add it to the failure alerts. | Leave it out. The desktop notification and approver alert email stay. |
| S4 `.eml` without Python (D30) | Can the shipped scripts build an `.eml` that opens as a ready Outlook email (PNG inline in the body, marker at the end), with no Python? | `files` mode for email flows also writes an `.eml`. | Drop the `.eml`; setup tells the user. PNG and `message.txt` always stay. If S1 fell back to Python, see [Open](#open) 8. |
| S5 Claude app cloud path (dec 2) | Can a Claude app cloud scheduled task, with the plugin installed in the user's account and the project in Google Drive or SharePoint through a connector, run a flow? It must also show: (a) the cloud task has a browser to render cards in; (b) what replaces each local-only part in the cloud: D2's launchers, D24's desktop notifications, D26's `.claude/settings.json` permission rules. | Setup offers the cloud option in #37, built on what the spike found. | Cloud goes to a follow-up ticket; setup tells the user that runs need the computer on. Git and two-writer safety for Git leave #37 either way. |

## Project layout

Setup creates this in the user's project. These files belong to the project, not the skill. The project has no `scripts/` folder (D1).

```
<project>/
  brand/brand.md                 brand + project settings (schema below)
  brand/assets/                  logo, frames
  brand/assets/fonts/            brand fonts + script fallback fonts; templates load fonts only from here (D25)
  opt-out.csv                    opt-out list, header only at creation (dec 9, D7)
  flows/<flow>/flow.md           one per flow the user asked for
  flows/<flow>/templates/        the flow's card template (one format) + its message template, e.g. email.html
  flows/<flow>/topics.csv        cadence flows only: columns topic, notes (D20, dec 11)
  out/<date>/<flow>/             a real run's output: cards (HTML + PNG), message text, report.md, rescue copies
  out/dry-run/<date>/<flow>/     dry-run output, replaced by each dry run; real runs never read it (D6)
  out/journal.csv                append-only journal (schema below)
  .claude/settings.json          narrow allow rules for unattended runs (D26)
```

`files`-mode names: per item and variant, the card PNG and HTML and `message.txt`, suffixed `-v1`, `-v2`, `-v3` when there are variants (D9, D30). Email flows also get an `.eml` if S4 passes. What `<date>` means is [Open](#open) 4.

## Skill layout

A `SKILL.md` with `references/`, in the style of the `organizer` skill (dec "Carried over"). `SETUP.md` moves into `references/`. The split below is A's direction (A:§Target layout). The exact split is decided while writing the skill with `/mattpocock-skills:writing-for-agents` ([Open](#open) 7).

```
plugins/office/skills/brand-posts/
  SKILL.md                dispatch (setup | run | resolve open items), run goals and done-criteria
  references/
    setup.md              goal-driven setup: what each flow needs, when setup is done
    flow-schema.md        flow.md fields and validation
    brand-schema.md       brand.md fields
    journal.md            journal + opt-out schemas, statuses, dedupe, append, topic use
    delivery.md           draft/send/files per channel, capability check, no-draft fallback, files outputs
    schedule.md           Desktop task, CLI hand-off, staggering, time zone, catch-up (+ cloud if S5 passes)
  scripts/                shipped with the skill, run (not read) by Claude
    fill script           one JavaScript file: loads a template in headless Edge/Chrome, fills slots, saves static HTML + PNG (D2)
    launchers             one PowerShell, one shell: find the browser, pass the files; no fill logic (D2)
    notify script         Windows notification from PowerShell, macOS osascript (D24)
    .eml builder          only if S4 passes (D30)
```

Script file names are the builder's choice. Every script handles its own errors with a helpful message (checklist).

## `brand/brand.md` schema

YAML front matter with the fields below, then free prose. Key names and allowed values are defined in the skill (D21).

| Field | Example | Rule | Source |
|---|---|---|---|
| `company` | `Embla` | | A:§brand.md |
| `colours` | `{primary: "#0B3D91", accent: "#F2A900", background: "#FFFFFF", text: "#1A1A1A"}` | Names are free; templates use them. | A:§brand.md |
| `fonts` | `{heading: "Poppins", body: "Inter"}` | Files live in `brand/assets/fonts/`; never system fonts. | A, D25 |
| `logo` | `assets/logo.svg` | Relative to `brand/`. Also fills the photo slot when a photo is missing (D28). | A, D28 |
| `formats` | `{square: 1080x1080, a4: 2480x3508}` | Name + pixel size. Each flow picks exactly one. | D11 |
| `ai_marker` | `{en: "🤖 Crafted by Claude AI", no: "…"}` | Per-language map; default text `🤖 Crafted by Claude AI`; no "reviewed" wording. Setup adds a translation when a flow's language has none and shows it before saving. | dec 10 |
| `timezone` | `Europe/Oslo` | IANA name. Defines "today" and every window. A flow may override it. | A:S5 |
| `storage` | `local` | Where the project lives. A cloud value only if S5 passes ([Open](#open) 6). | A:§brand.md, dec 2 |
| body | tone, voice, do/don't | Read by Claude when writing message text. | A, D21 |

## `flows/<flow>/flow.md` schema

YAML front matter with the fields below, then plain-language prose: theme, message guidance, an "other" trigger's or channel's rule (D3), approver notes (D21).

**Validation:** a run that finds a missing or invalid field skips that flow, names the field in its report, and says "run setup to fix". It never guesses (D21).

| Field | Values | Rule | Source |
|---|---|---|---|
| `trigger` | `date-in-data` \| `event-list` \| `cadence` \| `other` | `other` only with a concrete, checkable rule in the prose, and only after the user has seen a dry run (D3, dec 13). | PRD:70, D3 |
| `date_field` | column name, e.g. `birthday`, `join_date` | `date-in-data` only. | A, D4 |
| `min_years` | integer | Anniversaries: the item exists only after this many full years. | A |
| `cadence` | e.g. `every Monday`, `1st of month` | `cadence` only. The slot is the occasion date. | A, D4 |
| `date_format` | e.g. `DD/MM/YYYY` | The source's date format. A value that doesn't match is skipped and reported. | D28 |
| `source` | per input (`people`, `photos`, `events`, `topics`, extra personal source): a project path or a connector location | Read fresh each run. A second source for `personal` text is joined by the item id. | D13, D22, D28 |
| `item_id` | column name | Prefer staff ID, then email, then name (warn when only name). Event lists: the event name. `cadence`: always the cadence date. | D4, dec 11 |
| `audience` | address, channel name, or `the person` | | A, PRD:72 |
| `channel` | `email` \| `teams` \| `slack` \| `other` | `other` through the D3 gate. | PRD:73, D3 |
| `delivery` | `draft` (default) \| `send` \| `files` | Set by setup; the run only reads it. | PRD:111 |
| `draft_via` | `approver-email` | Only when `delivery: draft` and the channel has no draft action. | D23 |
| `approver` | address | Defaults to the setup user. Gets failure alerts and approver-email drafts. | D23, D24 |
| `personalization` | `template` \| `personal` | `send` requires `template`. | dec 14 |
| `personal_fields` | list, e.g. `first name, team, years of service, projects` | `personal` only. Harmless work fields; never contact details, addresses, health, family or salary. | D13 |
| `variants` | 1–3 | Must be 1 when `delivery: send`. | D9 |
| `format` | one name from `brand.formats` | Setup suggests `square` for email, Teams and Slack. | D11 |
| `language` | e.g. `en`, `no`, `si`, `ta` | Text is written in it directly, not translated. | D25 |
| `weekend_rule` | `friday-before` \| `monday-after` \| `same-day` | Saturday and Sunday only; public holidays aren't handled. | D8 |
| `schedule` | `{cron: "5 8 * * *", window_days: 1}` or `pending: create in Desktop` | `send` flows: daily only, and `window_days` never above 1. Staggered start minute. | A, D16, D29, dec "Carried over" |
| `timezone` | IANA name | Optional override of `brand.timezone`. | A:S5 |
| `catch_up_days` | integer; options 3 (default), 0, 7, Other | 0 = never late. | D8 |
| `created` | date | Catch-up never reaches before it. | D8 |
| `topics` | path to `topics.csv` | `cadence`: required for `send`, optional for `draft`. | D20, dec 11 |
| `brief` | prose (purpose, tone, length) | `cadence` in `draft` mode: used when there's no topic list or it's used up. | A-B3, dec 11 |
| `theme` | one line | Optional; every cadence post follows it. | D20 |

Not in the schema: A's `renderer`, `custom`, `formats` (list), `key`, and `draft_via: connector | eml` (dec 1, 6, 8, 13). There's no per-flow AI marker; markers live in `brand.md` (dec 10).

## Journal

`out/journal.csv`. **Append-only:** a run only appends rows and never rewrites the file. A status change adds a row, and the **latest row per item wins** (dec 5). An item is identified by (`flow`, `item_id`, `occasion_date`) (D4).

**Columns** (dec 5): `occasion_date, flow, item_id, status, delivered_on, channel, ref, note, run_at, topic`.

| Column | Content |
|---|---|
| `occasion_date` | the occasion date (not the run date or the delivery date) |
| `flow` | flow name |
| `item_id` | the item id; for `cadence`, the cadence date |
| `status` | see the status table |
| `delivered_on` | the date the run delivered (may differ from `occasion_date` through the weekend rule) |
| `channel` | `email`, `teams`, … |
| `ref` | the draft or message id from the connector (all draft ids when there are variants), or the `out/` path in `files` mode |
| `note` | error text for `failed`; `delivery-unclear` / `delivery-failed` for `needs-check`; `never-attempted` / `failed` for `given-up` |
| `run_at` | ISO timestamp in the project time zone |
| `topic` | the topic used; empty for non-cadence flows and for posts written from the brief |

**One row per item**, never per variant (D9, dec 5). No names are stored beyond the item id.

**No row is ever written for:** dry runs (D6), and opted-out people (D5; for the `given-up` sweep, see [Open](#open) 2).

**Statuses** (dec 5). Rule: retry automatically only when nothing could have reached anyone.

| Status | Meaning | Retried automatically? |
|---|---|---|
| `drafted` / `sent` / `filed` | Done | No |
| `skipped` | A person chose Skip (dec 8) | No, never |
| `failed` | Broke before delivery (render error, bad data, unreachable source); nothing was delivered or handed to a person. `note` holds the error text | Yes, by catch-up within the window, reported each time |
| `given-up` | The item's catch-up window passed while it had no row yet or its latest row was `failed`. Never applies to `needs-check` or `skipped` items. `note` gives the reason: `never-attempted` or `failed` | No |
| `needs-check` | A delivery problem. `note` says `delivery-unclear` (nobody knows whether delivery happened) or `delivery-failed` (it clearly failed); a rescue copy exists when `delivery-failed` | No, a person resolves it (see [Failure handling](#failure-handling)) |

**`given-up` is written by the first run after the window ends,** and that run's report lists the item as missed. This covers a laptop that was off for the whole window, and a `send` cadence flow with an empty topic list (dec 5). How far back the sweep looks is [Open](#open) 1.

**Two writers:** local safety comes from append-only rows plus staggered start minutes per flow (A:S3).

## Opt-out list

`opt-out.csv` at the project root, never inside `brand/` (dec 9). Setup creates it with the header only (D7).

| Column | Content |
|---|---|
| `staff_id`, `email`, `name` | whatever is known about the person |
| `flows` | blank = all flows; otherwise the flows to skip, e.g. `birthday` |
| `added_on` | date |
| `note` | free text |

- **Matching** (dec 9): a row blocks a person when it matches **any** of the person's identifiers (id, email or name), case-insensitive, whatever column the flow uses as its item id.
- A match on name only is still applied, and the run report flags it as "matched by name only".
- Opted-out people are skipped with no journal row (D5).
- HR maintains the list by editing the file or by asking Claude to add someone. There is no separate command (D7).

## Setup behaviour

`/office:brand-posts setup`. It runs again to add, change or remove a flow, or to change the brand.

**How setup works:**

- **Goal-driven** (PRD:85, row 22): `references/setup.md` states what each flow needs and when setup is done, as goals and done-criteria. It has no numbered steps; Claude decides the route.
- **Every question** uses `AskUserQuestion` with suggested options; "Other" is always available (PRD:86, row 23).

**Goals.** Setup is done only when all of these hold:

1. **Brand.** `brand/brand.md` is filled from the user's files or answers. Logo, frames and fonts are in `brand/assets/` (PRD:88, rows 1, 2, 7, 27). `ai_marker` has the default text plus a reviewed translation for every flow language. `timezone` is set.
2. **Rendering tools.** Edge or Chrome is found. If neither is installed, setup helps the user install Chrome (dec 1, row 29). If S1 fell back to Python, setup guides the Python install instead (D2).
3. **For each flow the user asked for** (only those; row 8):
   - **Trigger and source.** Setup finds the trigger and the sources it needs (people list, photos, event list or calendar, topic list) in project files or through connectors. For a missing connector, it names the connector and why, gives the shortest path to connect it where the user works (connector settings in Desktop or claude.ai, `/mcp` in the CLI), waits, then checks it can read the source. If the user can't connect, it offers a local copy in the project folder. The skill holds no MCP setup instructions (D22, PRD:87).
   - **Item id and dates.** The item id column is recorded, with a warning when it can only be a name (D4). The date format is recorded (D28). `created` is recorded (D8).
   - **Personal text.** For `personal` flows, `personal_fields` is suggested from harmless work fields and confirmed by the user (D13).
   - **Templates.** Each template has named slots, sized to the flow's one format. The fixed text (e.g. the heading) is written in the flow's language and checked by the user. The user's own templates are reused if they offer them (D1, D11, D25).
   - **Fonts.** If the brand font lacks the flow language's script, a free matching font (e.g. Noto Sans Tamil) is added after it, and a sample card in that language is shown before saving (D25).
   - **Channel and audience.** Recorded. An "other" channel or trigger needs the D3 gate: a concrete rule in `flow.md` plus a dry run the user has seen. If that isn't possible, setup offers the closest named option (dec 13).
   - **Delivery mode.** Chosen by the user, default `draft`. Setup checks the channel connector's capabilities (create draft, send, inline image; PRD:92):
     - `draft` with no draft action → setup offers approver email (recommended), `files`, or `send` (1 variant, stating plainly that nobody checks it first) (D23).
     - `send` → refused with `personal` (dec 14) and with more than 1 variant (setup explains and offers `draft`; D9). Warned when the flow's language isn't English (dec 14, D25).
     - Switching a flow to `send` requires a topic list for `cadence` flows (dec 11).
     - `files` for email flows → `.eml` only if S4 passed; otherwise setup says so (D30).
   - **Approver.** Asked together with the delivery mode, default the setup user (D24).
   - **Variants**, `language`, `weekend_rule` and `catch_up_days` (options 3 default, 0, 7, Other) are recorded (D8).
   - **Topic list** for `cadence`: about 8 topics written with the user, or the user's own list. Required for `send`, optional for `draft`; a `brief` is recorded for `draft` (D20, dec 11).
   - **Privacy note.** For every flow that uses a people list, setup shows a short plain-English note: the flow uses staff birthdays or photos, the company must be allowed to use them for this (e.g. consent), and people can opt out via `opt-out.csv`. The user confirms before the flow is saved. `grc-gdpr` isn't needed for this (D19).
   - **Schedule.** See [Scheduling](#scheduling). An explicit "none" also counts.
4. **Opt-out list.** `opt-out.csv` exists (D7).
5. **Permissions.** Allow rules are in `.claude/settings.json`, shown first in plain words (e.g. "brand-posts may create Outlook drafts and save files in this folder"). They cover only the skill's launcher and notify scripts, file writes inside the project folder, and the exact connector tools the flows use (create-draft; send only for `send` flows). Adding a channel later adds only its tools. Setup never turns permission checks off (D26). See [Open](#open) 3.
6. **The user has seen the config** of every flow (PRD:94, row 32).

**Re-runs** (D27, row 21):

- A re-run starts by listing the existing flows and offering: add a flow, change one, remove one, change the brand.
- Each change touches only what it names. Templates are never silently overwritten: setup shows the before and after and asks.
- A brand change lists the affected flows and asks, per flow, whether to update its templates.
- Removing a flow deletes its scheduled task and folder after confirmation. Its journal rows stay.
- Re-runs remind the user about `pending: create in Desktop` schedules (D16).

**Old `ai-designer.md`:** setup doesn't migrate it (dec 3).

## Run behaviour

`/office:brand-posts [flow] [date] [--dry-run]`. With no flow, every `flows/*/flow.md` runs. With no date, today in the project time zone (PRD:98, rows 33–35, A:S5).

**Before any flow** (applies to every manual command, including setup):

- If `ai-designer.md` exists and there is no `flows/`, stop with "run setup first" (dec 3). If there's no `flows/` at all, also say "run setup first".
- List open `needs-check` items. In a manual command, resolve them first through the questions in [Failure handling](#failure-handling) (dec 8).
- Remind the user about `pending: create in Desktop` schedules (D16).

**Per flow.** The flow is done when every item in its window and catch-up window has a journal row, or is reported as skipped with a reason, and `report.md` is written.

1. **Validate `flow.md`** (D21). If it's invalid: skip the flow, name the field, say "run setup to fix".
2. **Compute the windows** in the flow's time zone (A:S5):
   - **Normal window:** delivery dates from today through today + `window_days` − 1.
   - **Catch-up window:** delivery dates in the past `catch_up_days`, never before `created` (D8).
3. **`given-up` sweep:** write `given-up` for items whose catch-up window has ended with no row (`never-attempted`) or a latest row of `failed` (dec 5). See [Open](#open) 1 and 2.
4. **Find items** from the trigger, reading the source fresh (D28). For each item:
   - compute the delivery date from the occasion date and the weekend rule (D8);
   - keep it if the delivery date is in either window;
   - skip it if it has a blocking row (dec 5);
   - skip it silently if it's opted out (D5, dec 9).
   Items picked up by the catch-up window are marked "late" in the report (D8).
5. **Pick a topic** (cadence flows; dec 11):
   - Take the next topic in file order, skipping every topic recorded for this flow on a row with status `drafted`, `sent`, `filed`, `needs-check` or `failed`.
   - A topic on a `skipped` or `given-up` row goes back to the pool.
   - A catch-up retry of a `failed` item reuses the topic on its own row.
   - **No topic left:** in `send` mode, make nothing; the report says "topic list empty, add topics". In `draft` mode, write from the `brief`; the report says so.
   - In `send` mode, the report warns when 2 or fewer topics remain.
   - Topics are never invented unattended (D20).
6. **Make content** (D1, D10, D13, D25):
   - Claude writes the message text in the flow's language, using only the slots, or for `personal` only `personal_fields`. It never invents facts and leaves out empty fields.
   - The text ends with the marker for the flow's language from `brand.ai_marker` as its last line. The marker never goes on the card (D12, dec 10).
   - Claude supplies the slot values. The shipped fill script writes the static HTML and the PNG at the flow's format size, for each variant. Claude never edits template HTML during a run.
   - Missing photo: the logo fills the photo slot; the item is still made; the report notes "no photo" (D28).
   - Every real run makes a PNG, not only for chat channels (D10).
7. **Deliver** in the flow's mode ([Delivery](#delivery)). Dry runs skip this.
8. **Append one journal row per item** ([Journal](#journal)). Dry runs skip this.
9. **Report** to `out/<date>/<flow>/report.md` (D24). It covers:
   - items made, delivered, skipped (with reason), failed, late, missed (`given-up`) and needing a check;
   - "matched by name only" opt-outs;
   - variant drafts grouped, each with its "send on" date (D9, D29);
   - the low-topic warning.
   On any failure, raise the alerts in [Failure handling](#failure-handling).

**Dry run** (D6):

- Does steps 1–6 for any date. Writes cards and text to `out/dry-run/<date>/<flow>/`, replacing that folder's previous contents.
- Never writes the journal and never calls a delivery connector.
- Reads the journal and the opt-out list, and the report marks items a real run would skip, with the reason (e.g. "already drafted on 18th", "opted out").
- The report states the delivery a real run would make (e.g. "would create an Outlook draft to all-staff@…").

## Delivery

The mode is set by setup per flow; the run never chooses it (PRD:109, rows 14, 43). Email and Teams are built and tested; Slack is built from the same rules, checked by setup's capability check and by dry runs (D3, dec 15).

| Mode | What the run does | Status | Who approves |
|---|---|---|---|
| `draft` (default) | A real draft in the channel through its connector. With N variants: N complete drafts per item (own card, own text), no tag in subject or body. With `draft_via: approver-email`: an email draft to the approver with the PNG and the ready-to-post text. | `drafted`; `ref` = all draft ids | the person who presses Send |
| `send` | Sends the content. 1 variant, `template` personalization, daily schedule only. | `sent` | nobody |
| `files` | Writes the PNG, HTML and `message.txt` per variant to `out/<date>/<flow>/` (+ `.eml` for email flows if S4 passed). | `filed`; `ref` = path | the person who uses them |

**Per channel:**

- **Email:** the body holds the message text from the flow's email template, with the PNG inline below it. The PNG is attached instead only when the connector can't place images inline. The HTML card is never sent (D10, dec 7).
- **Teams / Slack:** the message text plus the PNG, with the marker as the last line of the text (D10, D12).

**Rules:**

- `draft` always means a real draft in the channel. There's no `.eml` "draft" (dec 8).
- A `.eml` exists only in `files` mode (dec 8, D30).

## Failure handling

- **One failed item never stops the run.** It gets a `failed` row with the error in `note`, and the run carries on (D24).
- **Delivery failed or result unclear:**
  - The run writes `needs-check` with `delivery-unclear` or `delivery-failed`.
  - On `delivery-failed` it also saves a rescue copy (card plus text) to `out/<date>/<flow>/`.
  - An attempted delivery is never retried automatically (dec 8).
- **Catch-up** retries items never attempted and `failed` items only, never `needs-check` items (dec 8).
- **One resolution path** (dec 8):
  - Open `needs-check` items are listed at the top of every run's report and at the start of every manual command.
  - The manual command asks about each one with `AskUserQuestion`. Rule: the question always names where to look, and "yes" records the done status for that mode.

  | Case | Question | Answer → row added |
  |---|---|---|
  | Email `draft`, `delivery-unclear` | "Check your Drafts. Was it created?" | Yes, it's there → `drafted`; Retry now → deliver again now and record the result; Skip → `skipped` |
  | Email `send`, `delivery-unclear` | "[Item] may not have gone out. Check your Sent Items. Was it sent?" | Yes, it was sent → `sent`; Retry now → deliver again now and record the result; Skip → `skipped` |
  | Teams, `delivery-unclear` | "Check [channel]. Is the post there?" | Yes, it's there → `sent`; Retry now → deliver again now and record the result; Skip → `skipped` |
  | `delivery-failed` | "Did you send the rescue copy by hand?" | Sent by hand → `sent`; Retry now → deliver again now and record the result; Skip → `skipped` |
- **Alerts on any failure** (D24):
  1. A desktop notification from the shipped notify script. Needs no connector.
  2. An approver alert email, sent (not drafted) to `approver` when mail works. Internal notice only, never to the audience.
  3. A Claude Code push notification, only if S3 passed.
- **Source data problems** (D28):

  | Problem | What happens |
  |---|---|
  | A date doesn't match `date_format` | That person is skipped and reported. |
  | A column named in `flow.md` is missing | The flow stops; the report names the column; alerts fire; the user is told to run setup. |
  | The source is unreachable | The flow makes nothing that day; alerts fire; catch-up picks the items up once the source is back. |

## Scheduling

- **Local Desktop scheduled task** is the default and the hard requirement (PRD:123, D15, D16):
  - One task per flow, named `brand-posts-<flow>`, running `/office:brand-posts <flow>`. It is updated in place, never duplicated (D27).
  - Flows' start minutes are staggered (e.g. 08:00, 08:05) (A:S3).
  - Setup's last step for each flow is a "Run now" dry run from the Desktop task. Because a dry run makes no connector calls, the report names the first real scheduled run as the point where delivery permissions are confirmed (D26).
- **CLI hand-off** (D16): in the CLI, setup shows the exact Desktop steps and the prompt to paste for each flow, and records `schedule: pending: create in Desktop`. Setup's done-criteria accept this.
- **Unsupported:** session-scoped `/loop` / `CronCreate` and OS schedulers (Task Scheduler, cron with `claude -p`) (D15, D16).
- **Fit checks** (D8, D29):
  - `send` flows run daily only.
  - Weekly look-ahead (`window_days: 7`) is allowed for `draft` and `files`.
  - Setup checks that the schedule and the weekend rule fit together (e.g. "same day" with a weekdays-only task leaves weekend items unmade). It warns and offers a fix.
  - Scheduled "send at" on drafts isn't in #37.
- **Missed runs:** covered by Desktop's single catch-up run plus the flow's catch-up window. Setup tells the user that runs need the computer on and awake (D8, D17).
- **Time zone:** every run computes "today" and its windows in the flow's time zone (A:S5).
- **Cloud:** only if S5 passes, as a Claude app scheduled task with the project in Google Drive or SharePoint. Otherwise it goes to a follow-up ticket. Git cloud storage and Git two-writer safety aren't in #37 (dec 2).

## Housekeeping changes

Each of these is part of #37 (gap analysis §2, B §Still open 3):

- Rewrite the narrow descriptions in the `SKILL.md` frontmatter, `plugins/office/.claude-plugin/plugin.json`, the `office` entry in `.claude-plugin/marketplace.json`, and the `README.md` row (including the invocation syntax).
- Bump the `office` plugin version.
- Update `.claude/CLAUDE.md`'s `brand-posts` line through `/claude-md-management:revise-claude-md`.
- Remove the "AI Designer" name, every `ai-designer.md` reference outside the run's "run setup first" guard, the `test-data/` hint, and the dangling `scripts/` reference.
- Write every skill file with `/mattpocock-skills:writing-for-agents`.

## Testing decisions and test plan

**What makes a good test here:** it drives the skill the way a customer does, through `/office:brand-posts` on a project outside the repo, and checks what can be seen from outside: files in `out/`, journal rows, drafts in a mailbox, posts in a channel, the report. It never inspects how the skill reasons.

**Seams:**

1. **Primary:** the `/office:brand-posts` command (setup, run, `--dry-run`) on a scratch project.
2. **Secondary:** the shipped fill script, given a template and values, for S1 and the consistency rule (same inputs give the same output).

**Prior art:** there's no automated skill test runner. `docs/best-practices/evaluation.md` has three scenarios plus real usage recorded in the PR Test Plan, and that's the pattern here.

**Test project** (D18): in a scratch folder outside the repo, nothing committed, made-up data only:

- about 8 people with fake names, staff IDs and `example.com` emails, including:
  - a Saturday birthday;
  - two people with the same name;
  - one person in `opt-out.csv`;
  - one row with no photo;
- placeholder avatars and a made-up brand;
- a topic list for the cadence flow (row 58).

The PR Test Plan records this recipe.

**Issue #37 "Done when":**

- [ ] **Birthday, anniversary and one `cadence` flow** each run end to end with `--dry-run`: output only in `out/dry-run/`, no journal rows, and the report shows would-skip reasons and the would-be delivery.
- [ ] **The same three flows deliver with `draft` and with `send`** to the tester only, journal rows checked. The `send` runs need `template` personalization, 1 variant and a topic list for the cadence flow.
- [ ] **Desktop "Run now"** completes a `--dry-run` and a `draft` run (D15).

**Channels** (dec 15). Delivery goes to the tester's own mailbox and a private Teams test channel only:

- [ ] Email `draft`: real Outlook drafts with the PNG inline (or attached when the connector can't inline), marker last; N variants give N drafts with no tag.
- [ ] Email `send`.
- [ ] Teams `send` to the private test channel.
- [ ] Teams approver-email fallback: an email draft to the approver with the PNG and text.
- [ ] If the Teams connector can't post, Teams falls back to dry runs and the PR says so.

**Behaviour checks the test data exercises:**

- [ ] The Saturday birthday follows the weekend rule.
- [ ] The two same-name people get separate items.
- [ ] The opted-out person gets no content and no journal row.
- [ ] The missing photo is filled by the logo and reported.
- [ ] A second run on the same day makes nothing new.
- [ ] Catch-up marks items late.
- [ ] A failed render (`failed` row) is retried by the next run within the catch-up window.
- [ ] A forced delivery problem produces `needs-check`; later runs never retry it, and its resolution questions write the mapped status.
- [ ] An item past its catch-up window becomes `given-up` with the right `note` (`never-attempted` or `failed`).
- [ ] A catch-up retry of a `failed` cadence item reuses the topic on its own row.

**Also recorded in the PR Test Plan:**

- each spike result (S1–S5) and the fallback applied;
- screenshots of the draft and the sent email;
- a link to `docs/prd/brand-posts-gdpr-check.md` with both checks (dec 12, D19).

**`docs/best-practices/checklist.md` in the PR Test Plan** (row 60). Tick each item or mark it N/A:

- Core quality:
  - [ ] `name` rules
  - [ ] `description` ≤1,024 chars, third person, what + when, key terms
  - [ ] SKILL.md under 500 lines
  - [ ] every reference file linked from SKILL.md with its condition
  - [ ] `## Contents` in reference files over 100 lines
  - [ ] consistent terms, one default plus at most one fallback
  - [ ] no time-sensitive instructions
  - [ ] concrete examples
  - [ ] numbered workflows with done conditions
- Code and scripts (the fill script, launchers, notify script, `.eml` builder):
  - [ ] scripts handle their own errors
  - [ ] constants justified in comments
  - [ ] each script marked run or read
  - [ ] required CLIs listed with install commands
  - [ ] forward slashes in paths
  - [ ] MCP tools named `mcp__<server>__<tool>`
  - [ ] validation step for destructive or batch operations
- Testing:
  - [ ] three evaluation scenarios recorded
  - [ ] tested on each model the skill runs on
  - [ ] tested with real usage
- Repo rules:
  - [ ] `office` version bumped
  - [ ] new plugin registered (N/A: existing plugin)

## Gap-row mapping

All 60 rows of gap analysis section 1, in order.

| Row | Requirement | Handled in |
|---|---|---|
| 1 | `brand/brand.md` with colours, fonts, tone, company, formats | [brand.md schema](#brandbrandmd-schema) |
| 2 | `brand/assets/`: logo, fonts, frames | [Project layout](#project-layout); [Setup](#setup-behaviour) goal 1 |
| 3 | `flow.md` as each flow's single source of truth | [flow.md schema](#flowsflowflowmd-schema) |
| 4 | Per-flow `templates/` | [Project layout](#project-layout); [Setup](#setup-behaviour) goal 3 (templates) |
| 5 | Output to `out/<date>/<flow>/` | [Project layout](#project-layout); [Open](#open) 4 |
| 6 | `out/journal.csv` | [Journal](#journal) |
| 7 | `brand/` shared by all flows | [brand.md schema](#brandbrandmd-schema) |
| 8 | Setup creates only requested flows | [Setup](#setup-behaviour) goal 3 |
| 9 | `ai-designer.md` replaced | [Run](#run-behaviour) (guard); [Housekeeping](#housekeeping-changes) |
| 10 | Trigger field | [flow.md schema](#flowsflowflowmd-schema) `trigger`; [Run](#run-behaviour) step 4 |
| 11 | Data source field | [flow.md schema](#flowsflowflowmd-schema) `source`; [Failure handling](#failure-handling) (data problems) |
| 12 | Audience field | [flow.md schema](#flowsflowflowmd-schema) `audience` |
| 13 | Channel field | [flow.md schema](#flowsflowflowmd-schema) `channel`; [Delivery](#delivery) |
| 14 | Delivery field | [flow.md schema](#flowsflowflowmd-schema) `delivery`; [Delivery](#delivery) |
| 15 | Personalization field | [flow.md schema](#flowsflowflowmd-schema) `personalization`, `personal_fields` |
| 16 | Variants field | [flow.md schema](#flowsflowflowmd-schema) `variants`; [Delivery](#delivery) |
| 17 | Schedule field | [flow.md schema](#flowsflowflowmd-schema) `schedule`; [Scheduling](#scheduling) |
| 18 | Language field | [flow.md schema](#flowsflowflowmd-schema) `language`; [Setup](#setup-behaviour) (fonts) |
| 19 | Weekend rule field | [flow.md schema](#flowsflowflowmd-schema) `weekend_rule`; [Run](#run-behaviour) step 4 |
| 20 | `setup` dispatch | [Setup](#setup-behaviour); [Skill layout](#skill-layout) |
| 21 | Setup re-run adds or changes a flow | [Setup](#setup-behaviour) (re-runs) |
| 22 | Goal-driven setup | [Setup](#setup-behaviour) |
| 23 | `AskUserQuestion` with options | [Setup](#setup-behaviour) |
| 24 | Setup finds sources | [Setup](#setup-behaviour) goal 3 (trigger and source) |
| 25 | Setup helps connect MCP connectors | [Setup](#setup-behaviour) goal 3 (trigger and source); [sign-off](#needs-prd-owner-sign-off) |
| 26 | No MCP setup instructions in the skill | [Setup](#setup-behaviour) goal 3 (trigger and source) |
| 27 | Setup fills `brand/` from files or answers | [Setup](#setup-behaviour) goal 1 |
| 28 | Setup writes templates in the brand | [Setup](#setup-behaviour) goal 3 (templates, fonts) |
| 29 | Headless browser check and install help | [Setup](#setup-behaviour) goal 2; [Spikes](#spikes) S1 |
| 30 | Setup offers a scheduled task per flow | [Scheduling](#scheduling) |
| 31 | Delivery question and connector capability check | [Setup](#setup-behaviour) goal 3 (delivery mode) |
| 32 | Setup's done-criteria | [Setup](#setup-behaviour) (goals 1–6) |
| 33 | `/office:brand-posts [flow] [date]` | [Run](#run-behaviour) |
| 34 | No flow → all flows | [Run](#run-behaviour) |
| 35 | No date → today | [Run](#run-behaviour) |
| 36 | Find items for a date or period | [Run](#run-behaviour) steps 2–4 |
| 37 | Skip journal items and opt-outs | [Run](#run-behaviour) step 4; [Journal](#journal); [Opt-out list](#opt-out-list) |
| 38 | Make cards (HTML + PNG) and text in language, personalization, variants | [Run](#run-behaviour) step 6; [Spikes](#spikes) S1 |
| 39 | Deliver through channel and mode | [Delivery](#delivery) |
| 40 | Write items and results to the journal | [Journal](#journal); [Run](#run-behaviour) step 8 |
| 41 | Report made and delivered | [Run](#run-behaviour) step 9 |
| 42 | `--dry-run` | [Run](#run-behaviour) (dry run) |
| 43 | Setup sets the mode; the run never does | [Delivery](#delivery) |
| 44 | `draft` = draft in the channel, default | [Delivery](#delivery) |
| 45 | `send` | [Delivery](#delivery); [Setup](#setup-behaviour) goal 3 (delivery mode) |
| 46 | `files` | [Delivery](#delivery); [Spikes](#spikes) S4 |
| 47 | No-draft channel fallback | [Setup](#setup-behaviour) goal 3 (delivery mode); [Delivery](#delivery) |
| 48 | Local scheduled task default | [Scheduling](#scheduling) |
| 49 | Cloud option with Drive, SharePoint or Git | [Spikes](#spikes) S5; [Scheduling](#scheduling) (cloud); [sign-off](#needs-prd-owner-sign-off) |
| 50 | Git commits and two-writer safety | Left out of #37 (dec 2); [sign-off](#needs-prd-owner-sign-off); local two-writer safety in [Journal](#journal) |
| 51 | One scheduled task per flow | [Scheduling](#scheduling) |
| 52 | Opt-out list | [Opt-out list](#opt-out-list) |
| 53 | `grc-gdpr` check | [Implementation order](#implementation-order) steps 2, 4; [Setup](#setup-behaviour) goal 3 (privacy note) |
| 54 | No duplicates | [Journal](#journal) (item key, blocking row) |
| 55 | Human sends by default | [Delivery](#delivery); [Setup](#setup-behaviour) goal 3 (delivery mode) |
| 56 | AI marker in `brand.md` on every message | [brand.md schema](#brandbrandmd-schema) `ai_marker`; [Run](#run-behaviour) step 6 |
| 57 | Write the skill with `/writing-for-agents` | [Implementation order](#implementation-order) step 3; [Housekeeping](#housekeeping-changes) |
| 58 | Three flows run end to end with `--dry-run` | [Test plan](#testing-decisions-and-test-plan) |
| 59 | The same flows deliver with `draft` and `send` | [Test plan](#testing-decisions-and-test-plan) |
| 60 | Best-practices checklist in the PR Test Plan | [Test plan](#testing-decisions-and-test-plan) |

## Needs PRD owner sign-off

Copied from the decisions file:

- The Git cloud path is dropped, and the whole cloud path now depends on the spike (decision 2; gap rows 49, 50). This covers PRD:124's Git option and its two-writer safety: **resolved** as a sign-off item (conflict 6).
- PRD:90's Playwright option dropped (decision 1).
- B D22: the issue's connector wording (sign-in always needs the user).
- Whether anyone used v1 (decision 3).

## Out of scope

- The `dashboard` delivery mode and the dashboard (#38).
- The PRD's Later section: AI-generated raster backgrounds and a company-wide shared brand.
- Migrating `ai-designer.md` (only the "run setup first" guard ships; dec 3).
- Git as cloud storage, and Git two-writer safety (dec 2).
- The cloud path itself if S5 fails (follow-up ticket).
- Playwright (dec 1).
- Public holidays in the weekend rule (D8).
- Scheduled "send at" on drafts (D29).
- OS-level schedulers, and `/loop` / `CronCreate` scheduling (D15, D16).
- Real delivery tests for Slack (dec 15).
- Required tests for "other" triggers and channels (D3).

**Anti-goals** (A:§Scope):

- Content goes out without a human, outside an explicit `send` flow.
- A person on the opt-out list gets content.
- The same item is made or delivered twice.
- Real personal data in the repo.

**Alternatives considered and rejected** (A:§Approach, dec 1):

- Generating scripts into each project: copies drift and fixes don't spread.
- Claude rendering each card: output varies between runs, which breaks the consistency rule.

## Open

The builder settles items 1 and 2 (from the decisions file). Items 3–8 were left undecided by the inputs; each carries the default the builder follows unless the PRD owner or the user decides otherwise.

1. **How far back the `given-up` sweep looks.** After a long absence, the first run must find every item whose window passed with no row. Nothing bounds the look-back except B D8's rule that catch-up never reaches before the flow's `created` date.
2. **The sweep checks the opt-out list before writing any row.** A `never-attempted` row is written for an item no run ever looked at; without the check it would record opted-out people, which B D5 forbids.
3. **Approver alert email vs permission rules.** D24 *sends* an alert email for every flow, but D26 allows a send tool only for `send` flows. Either `draft` and `files` flows get the mail send tool for alerts only, or the alert is drafted, or a permission prompt hangs the unattended run. **Default:** settle it during the permissions work in the spikes.
4. **What `<date>` means in `out/<date>/<flow>/`.** It could be the run date (A's own choice, not carried over by dec), the date argument, or the delivery date. This matters for rescue copies, weekly look-ahead output and `report.md`. **Default:** the builder decides the folder date; a second run on the same day must not overwrite the earlier report.
5. **What the start-of-command listing covers.** Dec 8 lists open `needs-check` items. B D24 also listed unresolved failures from the last 7 days, and dec 8 "merges" the two without saying whether `failed` and `given-up` items stay in that listing. **Default:** list only `needs-check` items at the start of commands; `failed` and `given-up` items appear in the run report.
6. **Cloud spike details.** What counts as passing S5 when some local-only part (launchers, desktop notifications, permission rules) has no cloud replacement. Also, the `storage` values for Drive and SharePoint, and how a cloud run reads and writes the project. **Default:** define S5's pass criteria when planning the spikes, before running S5.
7. **Exact skill file split.** Dec leaves it to `/mattpocock-skills:writing-for-agents` at build time. The [Skill layout](#skill-layout) above is A's direction, not final. **Default:** unchanged; decided with `writing-for-agents` at build time.
8. **S1 and S4 interact.** If S1 falls back to Python, D30's "without Python" condition for the `.eml` no longer protects anything. **Default:** if S1 falls back to Python, the `.eml` may use Python too.

🤖 Crafted by Claude AI
