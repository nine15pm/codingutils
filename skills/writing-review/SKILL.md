---
name: writing-review
description: Use only when the user explicitly invokes this skill. Do not proactively use.
---

# Writing Review

Review the doc for sentences that are convoluted, awkwardly constructed, or hard to parse, especially phrasing no human would naturally write. The goal is clear, direct technical writing with low cognitive load.

- Don't edit files.
- Flag real issues and suggest a concise rewrite direction for each. Preserve meaning and exact technical and product terms.
- Don't be limited to just new/edited content. If there are problems in surrounding existing content, it should be fixed to avoid future writers copying bad patterns.
- The list below covers common patterns to watch for, not an exhaustive checklist. Don't blindly overfit, the goal is good readable writing, not bending writing in convoluted ways to fit rules.

## Common issues

- **Over-compressed phrasing.** Dropping normal words to save space, making the sentence hard to read.
  - *"A record given no type takes the type its header names."*
  - *"A user without an active plan's request fails."*

- **Roundabout phrasing.** Dodging normal technical or everyday terms (`"of its own"`, `"the ones that"`, `"last change time"` instead of `"modification time"`).
  - *"Each job gets a folder of its own, and the ones that fail stay as they are."*
  - *"A plugin is the unit for what its hooks share."*
  - *"Tools that do the same kind of thing can share a name."*

- **Tangled structure.** Clauses that force the reader to backtrack, long side notes stuck in the middle of a sentence, or backwards phrasing that buries the main point.
  - *"The command rejects a folder whose owner the current user does not match."*
  - *"Only after verifying the token and confirming no job is running does the server accept the request."*
  - *"System hooks, which internal modules depend on or which don't belong to a specific plugin yet, run in the default stage."*

- **Chained references.** Stacking `"of"`, possessives, or pronouns so the reader has to keep track of several things at once.
  - *"A record newer than the last synced record of a partition with pending batches waits for that sync."*
  - *"When the active tab of a group closes, the one after it opens, or the one before it if it was last."*

- **Overloaded sentences.** Packing too many points, conditions, or exceptions into one sentence.
  - Flag: *"Each build starts once a runner picks it up, which is right away if one is free, and otherwise it waits in the queue, whose order follows priority, until a running build finishes."*
  - Fine: *"When a request arrives, the server checks the token, validates the payload, and routes it to the matching handler."*

- **Disconnected flow.** Short sentences that jump abruptly between topics, or repeat the same phrase (like `"such as"`) back to back.
  - Flag: *"Jobs run in workers. Save job inputs to the database as they arrive. Scheduled jobs run on a timer, such as cleanups. Triggered jobs run on events, such as webhooks. Workers load payloads only when they start, such as from disk."*
  - Fine: *"Each job gets a unique ID when queued. Workers pick up jobs in order and mark them running. If a worker crashes, the job returns to the queue. Completed jobs stay in history for 30 days."*

- **Stiff generic singular.** Repeating `"A <noun> ... it ... its ..."` throughout a doc for general rules when plurals read more naturally. Singular is fine when there is only one or when tracing a single case.
  - Flag: *"A worker pulls a job from the queue and runs it until it finishes. A job sets its own timeout, and a worker reads it before starting. A failed job returns to the queue so another worker can retry it."*
  - Fine: *"A workspace has one config file at its root. If a request fails, the client retries it once."*

- **Awkward word choices.** Verbs used as nouns (`"each open creates a tab"`, `"closes run one at a time"`), or vague wording (`"holds what the user did"`, `"needs the user"`).
