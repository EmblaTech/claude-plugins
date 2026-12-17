---
status: accepted
---

# The page edits a card's text, and the Sync builds on the edit

The user wants to edit, shorten or improve a card's title and body from its Cloud chat, as the brief they read. Until now only the Sync wrote card bodies ([tracker.md](../../../plugins/office/skills/organizer/references/tracker.md) "One writer"), so the Cloud chat could only point the user to a comment and wait for the next Sync run. The page gets an `edit_card` tool on every card: it writes the new title and/or body through the tracker contract's `update`, after an Allow click on a preview of the new text, and sets `meta.edited`. The page becomes a second writer of card text, made safe by two rules: a card that carries `meta.edited` is always built on its current text, keeping the user's cuts and wording, and every Sync write keeps `meta.edited`; and the Sync's write step skips a card whose `meta.edited` changed while it ran, holding the cursors so the next Sync run reads it again. *(Decided 2026-12-16.)*

## Considered options

- **Edit through a comment only (the old way).** Rejected: the user waits up to an hour for a change they could approve now.
- **Tell the user's edit from a Sync write by `authorship()`.** Rejected: the page and the Sync act as the same account, so authorship cannot tell them apart; `meta.edited` is the only mark.
- **Freeze an edited card against every later Sync write.** Rejected: a meeting brief must still take in new notes and calendar changes.

## Consequences

- `edit_card` is a destructive tracker write in the write rule, so it waits for a click, like deleting a task. It is on every card, whatever its section's `card-actions`.
- In GitHub mode the page rewrites the body's marker line from a fresh read; in artifact-db mode it writes the whole `meta`. Both keep every other meta field.
- A race shorter than the Sync's re-read and write is accepted in GitHub mode; artifact-db mode closes it with `if_version`.
