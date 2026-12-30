# AI-native SDLC starter templates

Five markdown files that take a feature from idea to reviewed code with an AI coding agent.

## Where each file goes

```
your-repo/
├── CLAUDE.md                  one per repository
├── REVIEW.md                  one per repository
└── docs/features/
    └── password-reset/        one folder per feature
        ├── intent.md
        ├── spec.md
        └── plan.md
```

## How to use them

1. Fill in `CLAUDE.md` and `REVIEW.md` once, at the root of your repository.
2. For each new feature, create a folder and copy in `intent.md`, `spec.md` and `plan.md`.
3. Fill in `intent.md`. A person reviews and accepts it, then you commit it.
4. Ask the agent: "Read intent.md and draft spec.md using the headings in the template. List anything unclear under Open concerns."
5. Review the spec, correct it, approve it and commit it.
6. Ask the agent: "Read spec.md and draft plan.md. Do not write code yet."
7. Review the plan, approve it and commit it.
8. Ask the agent: "Implement plan.md. If you need to depart from it, update plan.md in the same commit."
9. Ask the agent: "Review this diff against plan.md, using the rules in REVIEW.md."
10. A person approves the pull request.

Lines starting with `> Example:` show a sample answer. Delete them when you fill in your own.

## Where the headings come from

The structure follows Anthropic's "The AI-native SDLC playbook" (August 2026). Headings marked `(added)` are not in the playbook's examples. The playbook gives no section template for `spec.md`, so every heading in that file is a suggestion. Change any of them to suit your team.
