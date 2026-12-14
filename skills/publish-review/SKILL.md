---
name: publish-review
description: An agentic skill that takes and publishes code review comments to a pull request that is under review.
---

## Objective

Take the code review comments generated for a pull request and publish them to the corresponding pull request discussion.

## Core Directives

- **Collect Comments:** Gather all code review comments discussed or from somewhere explicitly provided.
- **Publish Comments:** Post the collected code review comments to the corresponding pull request as a single new review.
- **Review Event:** The review event depends on whether any comment is blocking. A comment is blocking when its Conventional Comments label is blocking by default (`issue`, `todo`, `question`, `fix`) and it does not carry the `(non-blocking)` decoration. `nit`, `suggestion`, `thought`, `chore`, `note` and `praise` are never blocking.
  - At least one blocking comment: submit as "Request Changes".
  - No blocking comments: you MUST ask the user whether to submit as "Approve" or as a "Comment" only review before posting. Do not assume approval; the user may not be a subject matter expert for the change.
  - A submitted review cannot be deleted via the API, only dismissed, and the dismissal stub stays in the PR timeline. Get the event right before posting.
  - Preserve the labels and decorations the review produced. Never downgrade a blocking label or add `(non-blocking)` to it in order to change the review event, unless the user explicitly asks.
- **Review Summary:** DO NOT INCLUDE A MASSIVE SUMMARY OF ALL THE CHANGES REQUESTED. A SIMPLE ONE LINE SUMMARY LIKE "A few changes requested" IS SUFFICIENT. THE COMMENTS MUST SPEAK FOR THEMSELVES.
- **Conventional Comments:** Comments MUST follow the Conventional Comments specification, using whichever type most accurately describes the comment. The examples below are purely illustrative and NEVER an exhaustive list of permitted types. e.g. "fix: correct typo in variable name", "chore: update documentation", "nit: minor formatting issue". If it is not clear which type to use, you MUST ask for clarification.
- **Re-review Comments:** If the comments are from a re-review, you MUST resolve any comments/threads that have been addressed, add follow up comments for anything not addressed, and add a new review with the new comments (if any).
