---
name: docs-writer
description: Use only when the user explicitly invokes this skill. Do not proactively use.
---

# Docs Writer

## General guidelines

- Be direct, clear, and logically coherent.

- Avoid bloat. No vague filler, irrelevant details, and empty statements that sound relevant but say little. Every sentence should earn its place while still reading naturally.

- Use simple, organized doc structure - short paragraphs, lists, and simple tables as appropriate. Avoid complex formatting and random one-off points.

- Avoid implicit references to irrelevant and out-of-context intermediate discussions. E.g. in a discussion you propose X+Y, user says "X is irrelevant", you remove X, then in a doc you say "Solution is Y (do not include X)". "Do not include X" is completely meaningless and actively confusing.

## Writing style

- Use simple clear technical English. Use established terms when they are most precise and keep technical terms, product terms, etc. exact. Don't invent unnecessary jargon.

- Write natural direct sentences that are easy to parse. Lead with the actual actor and action by default, and prefer active voice. Don't overfit, lead with a condition ("When X, ...") when the condition really comes first.

- Prefer short, direct sentences over long awkward ones that stitch together points, while keeping a natural flow.

- Use the same words for the same idea or thing each time. Don't invent new unnecessary synonyms.

- Avoid emdashes, semicolon-chained sentences, and stacked hyphenated adjectives (common terms like "read-only" are fine).

- Prefer to avoid mannered prose.

## Examples

- Before: "A file given no type takes the type its extension indicates."
  After: "If a file has no type, the service infers it from the extension."

- Before: "Each task starts once a worker picks it up, which is right away if one is free, and otherwise it waits in the queue until a running task finishes."
  After: "A task starts when a worker picks it up. If a worker is free, that happens right away. Otherwise, the task waits in the queue until a running task finishes."

- Before: "The command rejects a folder whose owner the current user does not match."
  After: "The command fails if the current user doesn't own the folder."

- Before: "An item older than the last loaded item of a folder with more pages waits for that read."
  After: "When a folder has more pages to load, older items wait until the next page finishes loading."

- Before: "A write gets a sequence number of its own, such as 1 or 2. It increments the counter and inserts the record. Both happen in one transaction. A rollback leaves them unchanged. When a write changes state, the state change goes in that transaction too, which is because readers shouldn't see the ones that haven't committed together. A commit's completion notifies listeners, such as webhooks or sockets, in the order the sequence dictates."
  After: "Each write increments the sequence counter and inserts the record in a single transaction. If the transaction rolls back, both stay unchanged. When a write also updates state, both changes commit in the same transaction. Readers never see partial state. The service notifies listeners in sequence order only after the commit succeeds."

- Before: "The editor supports inline comments, which attach to a line of text such as a sentence or a code block, and document comments, whose display lives in a panel of their own. An unpublished state keeps a comment as a draft in the browser, where other people who open the document cannot see it, and tab closure preserves it locally so it is still there when the user returns."
  After: "The editor supports two kinds of comments: inline comments on a line of text and document comments in the side panel. Unpublished comments stay in the browser as drafts. Other readers can't see them. Closing the tab keeps the draft saved locally. When the user returns, the draft reappears."