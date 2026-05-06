# Phase 5: Implementation Plan

## When to use this phase

`memory-bank/prd.md`, `memory-bank/tech-stack.md`, and an interface design file (`memory-bank/interface-design.md`) exist, but `memory-bank/implementation-plan.md` does not.

## Instructions

Read `memory-bank/prd.md`, `memory-bank/tech-stack.md`, and the interface design file (`memory-bank/interface-design.md`).

Create a step-by-step implementation plan with these rules:

1. **Each step is small.** If a step would touch more than 3 files, split it into sub-steps, except for a dedicated scaffold step that only initializes framework boilerplate.
2. **Each step has a test.** The plan must specify how to validate that the step works.
3. **Focus on MVP first.** Implement the core features from the PRD. Nice-to-haves come later as separate feature files.
4. **No code in the plan.** Only clear, concrete instructions.
5. **Logical dependency order.** Each step builds on completed previous steps.
6. **Stable step IDs.** Use unique numeric labels (`Step 1`, `Step 2`, etc.) because `progress.md` tracks completion by step ID.

## Output format

Generate `memory-bank/implementation-plan.md`:

```markdown
# Implementation Plan: {Project Name}

## Phase 1: Foundation
- **Step 1:** {What to do} — **Test:** {How to verify}
- **Step 2:** {What to do} — **Test:** {How to verify}

## Phase 2: Core Features
- **Step 3:** {What to do} — **Test:** {How to verify}
- **Step 4:** {What to do} — **Test:** {How to verify}

## Phase 3: Polish
- **Step 5:** {What to do} — **Test:** {How to verify}
```

Present the plan to the user and ask:
- "Does this breakdown look right? Any steps too large, missing, or in the wrong order?"

After approval, ask: "Ready to start building?"
