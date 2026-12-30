# Plan: [feature name]

Status: draft
<!-- Change to "approved" before any code is written. -->

## Source (added)
Link to the spec this plan implements.

> Example: ./spec.md

## Files that change
Every file to create or edit, with one line on what changes.

> Example:
> - `db/migrations/012_reset_tokens.sql`: new table
> - `src/auth/reset.ts`: create and check tokens
> - `src/routes/auth.ts`: two new endpoints
> - `tests/auth/reset.test.ts`: new tests

## Order of work
Small steps that can each be tested.

> Example:
> 1. Add the table.
> 2. Add the token logic and its tests.
> 3. Add the endpoints and their tests.
> 4. Add the page and the email.

## Risks
What could break, and how will you reduce the chance?

> Example: Reset links could appear in the logs. Remove tokens from log output and test for it.

## Proof
Which tests or checks show that it works? Link each one to a requirement.

> Example: FR2: tests for an expired link and a link that was already used. All existing login tests still pass.

## Rollback (added)
How do you undo this if it fails in production?

> Example: Turn off the `password_reset` feature flag. The new table can stay.

<!-- If the code departs from this plan, update this file in the same commit. -->
