# Phase 0/1: Product Requirements Document (PRD)

## When to use this phase

- User has not yet described what they want to build → Phase 0 (Discover): interview first, then write PRD
- User has described their idea but no `memory-bank/prd.md` exists → Phase 1: write PRD directly

## Phase 0: Discover (Interview)

Ask clarifying questions to understand the project scope. Cover these areas — skip ones the user has already answered:

1. **What type of project?** (app, game, CLI tool, web service, etc.)
2. **What problem does it solve?** (user need, pain point)
3. **Who is the target user?** (persona, technical level)
4. **Core features?** (3-5 things it must do on day one)
5. **Platform?** (web, mobile, desktop, terminal)
6. **Any constraints?** (language preference, hosting budget, deadline)
7. **What should it NOT do?** (scope boundaries)
8. **Any existing tools you're inspired by?** (reference products)

After gathering answers, proceed to Phase 1.

## Phase 1: Write the PRD

Generate a `prd.md` file with this structure:

```markdown
# Product Requirements Document: {Project Name}

## Overview
- **Type:** (app/game/tool/service)
- **Problem:** (one paragraph)
- **Target User:** (who, in one sentence)

## MVP Features
1. **{Feature name}** — {one-sentence description}
2. **{Feature name}** — {one-sentence description}
3. **{Feature name}** — {one-sentence description}

(Keep to 3-5. This is MVP only, not the full wish list.)

## Out of Scope (for now)
- {Feature deferred to later}
- {Feature deferred to later}

## Non-Functional Requirements
- {Performance expectation, if any}
- {Platform constraint}

## Success Criteria
- {Measurable outcome 1 — e.g., "user can complete core workflow in under 2 minutes"}
- {Measurable outcome 2}
- {Measurable outcome 3}

(2-3 criteria that define when the MVP is "done enough".)
```

**Do not invent features.** Only include what the user described or confirmed.

Save the PRD to `memory-bank/prd.md` (create the `memory-bank/` folder if it doesn't exist).

## After saving

Present the PRD to the user and ask:
- "Does this capture what you want? Anything to add, remove, or change?"

After user approval, ask: "Ready to move to tech stack recommendations?"
