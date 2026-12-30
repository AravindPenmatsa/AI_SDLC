# Review rules

<!-- This file holds the rules for a review. The findings go in the pull request. -->

## Passes
Check the change once for each of these.

### Bugs
> Example: Logic errors, unhandled errors, missing tests, and differences from plan.md.

### Security
> Example: Missing permission checks, unvalidated input, and secrets or tokens in code or logs.

### Compliance
> Example: Personal data stored or logged without a documented reason.

## What Important means here
Define which findings must be fixed before merging.

> Example: Important means it could lose data, expose data, break login or payments, or fail a requirement in spec.md. Everything else is a nit.

## Cap the nits
Report at most 5 minor comments per review.

## Do not report
What should the reviewer ignore?

> Example: Formatting that the linter already checks, and generated files.

## Approval (added)
A person must approve every pull request. The AI review does not replace that approval.
