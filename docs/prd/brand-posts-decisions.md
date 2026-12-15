# Final decisions: `office:brand-posts` universal (#37)

Date: 2026-12-15. Input for the spec: where this file and a source design disagree, this file wins.

Two designs were made on their own and then compared:

- **A:** `docs/prd/brand-posts-design.md` (Superpowers brainstorming). Cited by decision id (J1, S3, R1, P1, T1…) or section (§flow.md schema). A's builder-check ids are written **A-B1…A-B5**.
- **B:** `docs/prd/brand-posts-grill-notes.md` (grill-with-docs). Cited by decision (D1–D30) or section (§Facts).
- **Comparison:** `docs/prd/brand-posts-design-comparison.md`, cited as **Differ n** and **Only in A / Only in B**.
- **PRD:** `docs/prd/brand-posts.md`, cited as PRD:line. Gap-analysis rows are numbered as in the comparison.

**B is the base.** Everything in B stands unless a decision below changes it. The decisions settle the 15 differences in the comparison, then list what is carried over from A.

## Decisions on the 15 differences

Each entry: the decision, the reason, and its source (what it takes and what it overrides).

### 1. Rendering

- **Decision:** B's slot model, browser-only fill and consistency rule (same template + same values = same card), in installed Edge or Chrome. When neither is installed, setup helps install Chrome. A's `renderer: claude` path is dropped. Pending the rendering spike.
- **Why:** only B guarantees the consistency rule, and the PRD already requires a browser (PRD:90). Installing Chrome keeps B's no-new-runtime premise; Playwright would need Node or Python.
- **Source:** Differ 1. Takes B D1, D2. Overrides A R1, R2 (Python scripts, `renderer: claude`, Playwright). Drops PRD:90's Playwright option (see sign-off).

### 2. Cloud

- **Decision:** local-first in #37. A's Git cloud plan is dropped. B's D17 is replaced by a spike: a Claude app cloud scheduled task, with the plugin installed in the user's account and the project in Google Drive or SharePoint through a connector. Spike passes → the cloud option goes into #37. Spike fails → a follow-up ticket. Git two-writer safety leaves #37 either way.
- **The spike also checks:**
  - that a cloud task has a browser to render cards in;
  - what replaces each local-only part in the cloud: B D2's launchers, D24's desktop notifications, and D26's `.claude/settings.json` permission rules.
- **Why:** Claude Code routines only get skills committed to the repo (B §Facts), and HR won't use Git. Claude app scheduled tasks support installed plugins and connectors.
- **Source:** Differ 2; gap rows 49, 50. Overrides A A-B1, S3 (Git part), S4, and the cloud part of R2; replaces B D17.

### 3. Migration from `ai-designer.md`

- **Decision:** a run that finds `ai-designer.md` but no `flows/` stops with "run setup first". Full migration (B D14) only in a future update, if anyone used v1.
- **Why:** nobody knows whether v1 was used; a minimal guard prevents confusion.
- **Source:** Differ 3. Takes B D14's last bullet only. Overrides A T2 (no migration) and the rest of B D14.

### 4. Variant labelling

- **Decision:** no tag in the subject or body. The run report groups the drafts that belong together.
- **Why:** a tag left in the subject reaches every recipient.
- **Source:** Differ 4. Takes B D9. Overrides A J4's `[Variant n of N]`.

### 5. Journal

- **Decision:** one row per item. Columns: B's `occasion_date, flow, item_id, status, delivered_on, channel, ref, note`, plus A's `run_at`, plus `topic` (decision 11; empty for non-cadence flows and for brief-written posts). The journal is append-only: a status change adds a row, and the latest row per item wins.
- **Statuses.** Rule: retry automatically only when nothing could have reached anyone.

  | Status | Meaning | Retried automatically? |
  |---|---|---|
  | `drafted` / `sent` / `filed` | Done | No |
  | `skipped` | A person chose Skip (decision 8) | No, never |
  | `failed` | Broke before delivery (render error, bad data, unreachable source); nothing was delivered or handed to a person. `note` holds the error text | Yes, by catch-up within the window, reported each time |
  | `given-up` | The item's catch-up window passed while it had no row yet or its latest row was `failed`. Never applies to `needs-check` or `skipped` items. `note` gives the reason: `never-attempted` or `failed` | No |
  | `needs-check` | A delivery problem. `note` says `delivery-unclear` (nobody knows whether delivery happened) or `delivery-failed` (it clearly failed); a rescue copy exists when `delivery-failed` | No, a person resolves it (decision 8) |

- **`given-up` is written by the first run after the window ends,** and its report lists the item as missed. This covers a laptop that was off for the whole window and a `send` cadence flow with an empty topic list (decision 11).

- **Why:** dedupe is per item; no names means less personal data; append-only keeps simultaneous writes safe. One blocking status gives a person one place to resolve every doubtful delivery.
- **Source:** Differ 5. Takes B D5, A §journal schema (`run_at`) and A S3 (append-only). `needs-check` replaces B D24's `unknown`; `given-up` turns B D24's "given up" report item into a real status; `skipped` and `topic` are new. Overrides A's row-per-variant and `label` column.

### 6. Output formats

- **Decision:** one output format per flow.
- **Why:** different formats usually go to different channels, and channels are flow settings.
- **Source:** Differ 6. Takes B D11. Overrides A R4.

### 7. Email image

- **Decision:** the PNG is inline; attached only when the connector can't place it inline.
- **Why:** inline is what readers expect, and the fallback still delivers the card.
- **Source:** Differ 7. Takes B D10. Overrides A R3 (always inline and attached).

### 8. `draft` without a capable connector, and failed deliveries

- **Decision:** `draft` always means a real draft in the channel. A `.eml` is made only in `files` mode, chosen at setup.
- **Catch-up covers** items never attempted plus `failed` items (broke before delivery), and never `needs-check` items. An attempted delivery never retries automatically. An item with no row yet, or whose latest row is `failed`, becomes `given-up` when its window ends; `needs-check` and `skipped` items never do (decision 5).
- **When a delivery fails or its result is unclear,** the run writes `needs-check` (decision 5). On `delivery-failed` it also saves a rescue copy (card plus text) to `out/<date>/<flow>/`.
- **One resolution path:** open `needs-check` items are listed at the top of every run's report and at the start of every manual command. The manual command asks about each with `AskUserQuestion`:
  - `delivery-unclear`: "Check your Drafts. Was it created?" → **Yes, it's there / Retry now / Skip**.
  - `delivery-failed`: "Did you send the rescue copy by hand?" → **Sent by hand / Retry now / Skip**.
- **Unclear results outside email drafts.** Rule: the question always names where to look, and "yes" records the done status for that mode.
  - `send` by email, `delivery-unclear`: "[Item] may not have gone out. Check your Sent Items. Was it sent?" → **Yes, it was sent / Retry now / Skip**.
  - Teams, `delivery-unclear`: "Check [channel]. Is the post there?" → **Yes, it's there / Retry now / Skip**.
- **Each answer adds a journal row:** Yes, it's there → `drafted` (email draft) or `sent` (Teams); Yes, it was sent → `sent`; Sent by hand → `sent`; Skip → `skipped`; Retry now → deliver again now, and record the result.
- **Why:** the journal must never claim a draft that doesn't exist. Once a person may have sent it by hand, only that person can say so, which prevents double-sends.
- **Source:** Differ 8. Takes B D10, D23, D30. Overrides A A-B2 (`draft_via: eml`). Narrows the retry in B D5 and D8 (and the comparison's "Agree" line "later runs retry them") to pre-delivery `failed` items. Merges with B D24's failure listing ("list unresolved failures at the start of any command"). The `needs-check` status, rescue copy and questions are new.

### 9. Opt-out list

- **Decision:** `opt-out.csv` at the project root with B's columns (`staff_id, email, name, flows, added_on, note`). A row blocks a person when it matches any identifier (id, email or name), case-insensitive. The report flags "matched by name only".
- **Why:** `brand/` may be shared company-wide later (PRD:148). For opt-outs, a false send is a privacy breach; a false skip is a small loss.
- **Source:** Differ 9. Location and columns from B D7; matching rule from A P1; flag from B D7. Overrides B D7's name-only-when-keyed-on-name rule and A's `brand/opt-out.csv` location.

### 10. AI marker

- **Decision:** a per-language map in `brand/brand.md`. Default text `🤖 Crafted by Claude AI`. No "reviewed" wording.
- **Why:** the PRD puts the marker in `brand.md` (PRD:132); "reviewed" is false in `send` mode.
- **Source:** Differ 10. Storage from A R5, §brand.md schema; text from B D12. Overrides B D12's per-flow translations and A's example text.

### 11. Cadence topics

- **Decision:** in `send` mode a topic list is required: the report warns at 2 or fewer topics left, and an empty list sends nothing. In `draft` mode the list is optional: with no list, or a used-up one, Claude writes from the brief and the report says so. Switching a flow to `send` requires a list.
- **Item id:** always the cadence date (e.g. `2026-12-14`), with or without a topic list. The topic used goes in the journal's `topic` column (decision 5).
- **Topic use:** before picking a topic, the run skips every topic recorded for that flow on a row whose status is `drafted`, `sent`, `filed`, `needs-check` or `failed` (reserved for its retry). A topic on a `skipped` or `given-up` row returns to the pool. A catch-up retry of a `failed` cadence item reuses the topic on its own row.
- **Why:** unreviewed, freshly invented posts are the riskiest output; in `draft` mode a person reviews them anyway. A key with one fixed shape gives each slot exactly one post.
- **Source:** Differ 11. Takes B D20 for `send` and for never reusing a topic; A A-B3 for `draft` and for the date as item id. Overrides B D20's topic as item id. The low-topic warning, the switch rule and the `topic` column are new.

### 12. GDPR check

- **Decision:** run `grc-gdpr` on the spec before building and on the finished skill before merge; both results go in `docs/prd/brand-posts-gdpr-check.md`. Setup keeps B's per-flow privacy confirmation.
- **Why:** the PRD says "check the design" (PRD:129); the second check confirms what ships.
- **Source:** Differ 12. Combines A P2 (check the design) and B D19 (check the finished skill, file name, setup step). Overrides A's file name `brand-posts-gdpr.md`.

### 13. "Other" triggers and channels

- **Decision:** allowed only as a concrete, checkable rule in `flow.md` plus a dry run the user has seen.
- **Why:** plain words re-read on each unattended run can be interpreted differently each time.
- **Source:** Differ 13. Takes B D3. Overrides A R6.

### 14. `send` with `personal`

- **Decision:** setup refuses `send` with `personal` (PRD:115), and warns when a non-English flow picks `send`.
- **Why:** AI-written text about a real person, sent unchecked, is the highest-risk output.
- **Source:** Differ 14. Takes A §flow.md schema; keeps B D25's language warning.

### 15. Real delivery tests

- **Decision:** test with real delivery: email (`draft` and `send`) and Teams (`send`, plus the approver-email fallback), in a private Teams test channel and the tester's own mailbox. If the Teams connector can't post, Teams falls back to dry runs and the PR says so.
- **Why:** Teams is likely the second most used channel at a Microsoft 365 company.
- **Source:** Differ 15. Takes A A-B5, T1 (minus the `.eml` draft test, dropped by decision 8). Overrides B D18's email-only rule; keeps B D18's test data recipe.

## Carried over without conflict

- **Everything in the comparison's "Only in B".**
- **From A:**
  - Time zone: one IANA zone in `brand.md`, overridable per flow (S5).
  - Staggered start minutes for local two-writer safety (S3).
  - `min_years`, `audience: the person` and `storage` (§flow.md schema, §brand.md schema).
  - Anti-goals and alternatives considered (§Scope, §Approach).
  - `window_days` from §flow.md schema, but never above 1 for `send` flows: B D29 wins.
- **Gap rows B misses, as A covers them:** 2, 22, 23, 27, 29, 32, 34, 58, 60 (table in the comparison's "Gap-analysis coverage"). Row 29 is carried over without Playwright (decision 1).
- **Skill layout:** `SKILL.md` plus `references/`, A's direction (§Target layout: the skill), matching the `organizer` skill. The exact split is decided later with `/mattpocock-skills:writing-for-agents`.

## Needs PRD owner sign-off

- The Git cloud path is dropped, and the whole cloud path now depends on the spike (decision 2; gap rows 49, 50). This covers PRD:124's Git option and its two-writer safety: **resolved** as a sign-off item (conflict 6).
- PRD:90's Playwright option dropped (decision 1).
- B D22: the issue's connector wording (sign-in always needs the user).
- Whether anyone used v1 (decision 3).

## Conflicts resolved

1. **`needs-check` vs `failed` retries:** an attempted delivery that fails becomes `needs-check` and a person resolves it; catch-up never retries it (decision 8; widened by 7 to also retry pre-delivery `failed` items).
2. **`needs-check` vs `unknown`:** merged into one status, `needs-check`, with `delivery-unclear` or `delivery-failed` in `note` (renamed by 11), and one listing and question path (decisions 5, 8).
3. **Cadence item id in `draft` mode:** always the cadence date (decision 11); see 8, which replaces the first answer.
4. **Playwright:** dropped; setup helps install Chrome instead (decision 1; on the sign-off list).
5. **Cloud spike vs local-only parts:** the spike checks for a browser in the cloud and for replacements of the launchers, desktop notifications and permission rules (decision 2).
6. **Git in PRD:124:** handled as a sign-off item.
7. **Statuses for resolved and pre-delivery outcomes:** a full status table, with automatic retry only when nothing could have reached anyone; `skipped` and `given-up` added; each `AskUserQuestion` answer maps to a status (decisions 5, 8).
8. **Cadence key switch:** the item id is always the cadence date, and a `topic` column stops topic reuse (decisions 5, 11). This replaces the earlier "topic, otherwise date" answer, because a key that changes shape lets a slot get a second post.
9. **Topic reuse on retry and skip:** a `failed` retry reuses its own topic; `drafted`, `sent`, `filed`, `needs-check` and `failed` (reserved for its retry) use a topic up; `skipped` and `given-up` return it to the pool (decision 11).
10. **Items that leave the window never attempted:** `given-up` covers items with no row yet (`never-attempted`) or whose latest row is `failed`, never `needs-check` or `skipped` items; written by the first run after the window and reported as missed (decisions 5, 8).
11. **`failed` in two places:** the `needs-check` note values are now `delivery-failed` and `delivery-unclear`; the status `failed` only means "broke before delivery" (decisions 5, 8).
12. **Unclear results outside email drafts:** the question always names where to look (Sent Items for email `send`, the channel for Teams), and "yes" records the done status for that mode (`sent`); Retry now and Skip work as for email drafts (decision 8).

## Open (implementation details)

The builder settles these.

1. **How far back the `given-up` sweep looks.** After a long absence, the first run must find every item whose window passed with no row. Nothing bounds the look-back except B D8's rule that catch-up never reaches before the flow's `created` date.
2. **The sweep checks the opt-out list before writing any row.** A `never-attempted` row is written for an item no run ever looked at; without the check it would record opted-out people, which B D5 forbids.
