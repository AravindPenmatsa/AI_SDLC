# Spec: [feature name]

Status: draft
<!-- Change to "approved" after sign-off. -->

## Source
Link to the intent this spec answers.

> Example: ./intent.md

## Functional requirements
What must the system do? Number each one so that tests can refer to it.

> Example:
> - FR1: A user can request a reset link by entering an email address.
> - FR2: A reset link works once and expires after 30 minutes.

## Non-functional requirements
Speed, security, accessibility and compliance.

> Example: NFR1: No more than 5 reset requests per email address per hour.

## Approach
How will it work, and why this way?

> Example: Generate a random token, store only its hash, and email the link. This reuses our current database and email service.

## Interfaces affected
APIs, database tables and functions that other code depends on.

> Example: New endpoints `POST /password-reset` and `POST /password-reset/confirm`. New table `password_reset_tokens`.

## Edge cases and errors
What happens when something goes wrong?

> Example: An unknown email address gets the same message as a known one.

## Acceptance criteria
How will you know that each requirement is met?

> Example: FR2: Given a link that was already used, when the user opens it again, then the page says the link is no longer valid.

## Rejected alternatives
What else did you consider, and why not?

> Example: Emailing a temporary password. Rejected because it leaves a working password in the inbox.

## Open concerns
Anything uncertain, or any policies that conflict. The agent should list these, not guess.

> Example: Should a reset also sign the user out on other devices?

## Sign-off
Reviewed by: [name], [date]
