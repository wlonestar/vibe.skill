# Phase 6: Execute — Step-by-Step Implementation

## When to use this phase

`memory-bank/` exists with planning files:
- `prd.md`
- `tech-stack.md`
- `interface-design.md`
- `implementation-plan.md`

`progress.md` and `architecture.md` may or may not exist yet — they are auto-created if missing.

## Pre-flight: Scaffold missing files

Before any implementation:

1. **Git repo check.** Run `git rev-parse --git-dir 2>/dev/null`. If not a git repo, run `git init` and create a `.gitignore` appropriate for the tech stack.
2. **Dirty worktree check.** Run `git status --short > memory-bank/.git-baseline` to persist the baseline. Do not revert, stash, or commit unrelated pre-existing changes. If the current step must edit a file that was already dirty, read it carefully and preserve the user's existing work.
3. **Create `progress.md` if missing.** Read `memory-bank/implementation-plan.md` and create one row per planned step using the status `Pending`:

```markdown
# Progress: {Project Name}

| Step | Description | Status | Date |
|------|-------------|--------|------|
| Step 1 | {description} | Pending | |
```

Allowed statuses: `Pending`, `In Progress`, `Complete`, `Blocked`, `Revised`. Treat `Complete` and `Revised` as done; all other statuses are not done.

4. **Create `architecture.md` if missing:**

```markdown
# Architecture: {Project Name}

## File Map
- `{file}` — {purpose}
```

## Step 0: Recovery and plan confirmation

### Cross-session recovery

Read all memory bank files and output a brief status summary:
- Project name and what it does (one line)
- Steps completed vs. total
- What the next step is

This summary orients both the user and the AI, especially after a context clear or new session.

### Confirm plan clarity (first execution only)

If `progress.md` has no completed steps, present a summary of all planned steps and ask:
- "Is this implementation plan clear and complete? Any steps you want to change or clarify before I start coding?"

Only proceed after the user confirms.

### Choose execution mode

Ask: **"Step-by-step or auto mode?"**
- **Step-by-step:** Confirm before each step, confirm after tests pass. Full control.
- **Auto:** Implement → test → commit → advance automatically. Pauses only on test failure, steps touching 4+ files, or when all steps are done.

If the user has already chosen a mode in the current session, reuse it. The user can switch modes at any time by saying "switch to auto" or "switch to step-by-step".

## Execution Loop

### Step 1: Read state

Read these files:
- `memory-bank/implementation-plan.md` — find the next uncompleted step
- `memory-bank/progress.md` — determine which steps are already done
- `memory-bank/architecture.md` — understand existing file structure
- `memory-bank/prd.md` — understand the design context (read only if needed for the current step)
- `memory-bank/tech-stack.md` — understand the tech choices
- `memory-bank/interface-design.md` — understand the interface design (read only if needed)

### Step 2: Identify the next step

From `progress.md`, find the first planned step whose status is not `Complete` or `Revised`. Use the stable `Step N` ID from `implementation-plan.md`; do not infer completion from free-form text alone.

**If all MVP steps are complete:** Check `memory-bank/` for `feature-*.md` files with uncompleted steps. If found, say "MVP complete. Found pending feature(s): [list filenames]. Which feature should I work on?" and wait for the user's selection. Then read the selected feature file and process its first uncompleted step. If no feature files exist, say "All steps done! Ready to add features?" and stop.

### Step 3: Plan pass (no product code yet)

Describe what you're about to do:
- What files will be created or modified
- What the test will look like
- Estimated scope

**Step-by-step mode:** Ask "Ready to proceed?" — wait for confirmation.
**Auto mode:** Proceed immediately. (If the step touches 4+ files, pause and confirm even in auto mode.)

After confirmation, or immediately in auto mode when no pause is required, change the current step's row in `progress.md` to `In Progress`. Do not append a duplicate row.

### Step 4: Implement

Write the code. Follow these rules:
- **No placeholders.** Implement the step fully.
- **Stay in scope.** Do not add features beyond what this step requires.
- **Modular.** New code goes in its own file, not appended to existing files.

### Step 5: Write and run tests

Generate the test for this step, then run it via Bash. Show the results.

- **If tests pass:** Proceed to Step 6.
- **If tests fail:** Diagnose and fix. Re-run. If still failing after 3 attempts, mark the step `Blocked`, run `git status --short`, and report the specific failure plus the files changed during the step. Do not run a blanket `git stash`. If the current-step changes can be isolated from pre-existing user changes, offer to stash only those paths; otherwise stop and let the user decide whether to keep, revise, or revert the work.

### Step 6: Update memory bank

1. Update `memory-bank/progress.md` — mark the step as `Complete` with date.
2. Update `memory-bank/architecture.md` — document any new files and their purposes.

**Step-by-step mode:** Show the result and wait for user confirmation before committing.
**Auto mode:** Proceed directly.

### Step 7: Commit

Read `memory-bank/.git-baseline` to get the pre-flight baseline. Run `git status --short` and compare it with the baseline. Stage only files created or modified for the current step, including the memory bank updates from Step 6. Do not use `git add .` when unrelated dirty files exist. If a step edited a file that was already dirty at the baseline, do not commit that whole file automatically unless all changes in it are intended for this step; report the overlap and ask the user how to stage it. Create a git commit with a descriptive message referencing the step number (e.g., "Step 3: implement user authentication flow").

If commits are disallowed, report that the step is complete but uncommitted.

If the commit fails (e.g., pre-commit hook rejection, merge conflict, no changes to commit):
- Report the specific error to the user. Do not advance until it is resolved.
- For hook failures: fix the reported issue, re-stage, and commit again.
- For "nothing to commit" (no staged changes): the step may have produced no net code changes. Mark the step `Complete` with a note in `progress.md`, update the memory bank, and advance.

### Step 8: Advance

**Step-by-step mode:** Say "Step N complete. Ready for Step N+1?" — wait for confirmation, then loop back to Step 1.
**Auto mode:** Loop back to Step 1 immediately.

## Revising Completed Steps

If the user wants to modify a previously completed step:

1. Identify which step needs revision and what changed.
2. Assess impact: which later steps depend on the revised step?
3. Implement the revision, then re-run tests for the revised step AND all dependent steps.
4. Update `progress.md` — mark the step status as `Revised` with date and a concise description of what changed.
5. Update `architecture.md` if the file structure changed.
6. Commit with message: "Revise Step N: {description}".
7. If dependent steps are broken, fix them in order before advancing.

## Adding new features (after MVP)

If the user wants to add a feature after the base implementation is done:

1. Create `memory-bank/feature-{name}.md` with a description and step-by-step instructions (same format as the implementation plan: each step small, each step has a test).
2. Run the same execution loop (Steps 1-8) for each step in the feature file.
3. After completing each feature step, update `progress.md` and `architecture.md`, then commit. In `progress.md`, add rows for feature steps using the step ID format `Feature {name}, Step N` (e.g., `Feature dark-mode, Step 1`). This avoids confusion with the original MVP Step IDs. Rows go below all MVP steps; add a blank line and a `## Feature: {name}` heading if this is the first step of the feature.
4. Commit messages follow the pattern: "Feature {name}, Step N: {description}".
5. After a feature is complete, check for more feature files or ask what to build next.
