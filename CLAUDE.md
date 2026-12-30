# [Project name]

[One sentence on what this project does.]

<!-- Keep this file under one page. Claude Code loads it at the start of every session. -->

## Tech stack (added)
- Language: [name and version]
- Framework: [name and version]
- Database: [name and version]
- Do not use: [libraries or patterns to avoid]

> Example: TypeScript 5, Express 5, PostgreSQL 16. Do not use an ORM.

## Commands
- Install: `[command]`
- Run: `[command]`
- Test: `[command]`
- Lint: `[command]`

> Example: Test: `npm test`

## Conventions
Rules the agent must follow and could not guess from the code.

> Example: Validate all input at the route level. Every new endpoint needs a test.

## Architecture
Where things live and how they connect.

> Example: `src/routes` handles HTTP, `src/auth` holds login logic, and `src/db` is the only place that runs SQL.

## Things Claude gets wrong
Add a line when the agent repeats a mistake.

> Example: Do not edit old migration files. Always create a new one.
