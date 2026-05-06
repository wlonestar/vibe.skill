# Phase 2: Tech Stack Recommendation

## When to use this phase

`memory-bank/prd.md` exists but `memory-bank/tech-stack.md` does not.

## Instructions

Read `memory-bank/prd.md` first to understand the project.

Recommend a tech stack with these criteria:

1. **Simplest stack that handles the requirements.** Default to well-known, well-documented tools over exotic ones.
2. **Single language where possible.** If a full-stack app, prefer TypeScript (frontend + backend) over mixing languages.
3. **Explicit about what each layer does.** Frontend framework, backend framework, database, deployment.
4. **Version accuracy.** If you name an exact version, verify it from project metadata, package manager output, or official docs. Otherwise name the stable major line instead of guessing a current patch version.

## Output format

Generate `memory-bank/tech-stack.md`:

```markdown
# Tech Stack: {Project Name}

## Frontend
- **Framework:** {name + verified version or stable major line}
- **Why:** {one sentence}

## Backend (if applicable)
- **Framework:** {name + verified version or stable major line}
- **Why:** {one sentence}

## Database (if applicable)
- **Choice:** {name}
- **Why:** {one sentence}

## Deployment
- **Platform:** {name}
- **Why:** {one sentence}

## Testing
- **Framework:** {name}
- **Why:** {one sentence}

## Key Constraints
- {Any constraints from the PRD that influenced the stack}
```

After generating, present it to the user and ask:
- "Does this stack make sense for your project? Any preferences or constraints I missed?"

After approval, ask: "Ready to set up the AI rules for this project?"
