# Vibe Coding Skill

A `vibe` skill/command that guides project development through PRD-first planning, phased design, and step-by-step execution with a memory bank. No code until the plan is approved.

![Vibe Workflow](vibe-flow.svg)

## Phases

| Phase | What happens | Output |
|-------|-------------|--------|
| 0. Discover | Interview to clarify the idea | — |
| 1. PRD | Write product requirements | `memory-bank/prd.md` |
| 2. Tech Stack | Pick the simplest stack + test framework | `memory-bank/tech-stack.md` |
| 3. Rules Init | Generate AI rules for the CLI in use | `CLAUDE.md` / `AGENTS.md` |
| 4. Interface Design | Describe surfaces, flows, state, errors | `memory-bank/interface-design.md` |
| 5. Plan | Break MVP into small, testable steps | `memory-bank/implementation-plan.md` |
| 6. Execute | Implement one step at a time with tests | code + `progress.md` + `architecture.md` |

Phases 0-5 produce only markdown. Code starts in Phase 6.

## Usage

```
$vibe
```

Run it in a project directory. If you install this as a slash command wrapper, use `/vibe` instead. The skill's router detects the current phase from existing files and picks up where you left off — works across sessions and context clears.

### Execution modes

Phase 6 offers two modes:

- **Step-by-step** — confirm before and after each step. Full control.
- **Auto** — implement → test → commit → next step automatically. Pauses on test failure or large steps.

Switch at any time with "switch to auto" or "switch to step-by-step".

### Adding features after MVP

Drop a `memory-bank/feature-{name}.md` with steps and tests. The execute loop picks it up automatically.

## Key behaviors

- Each step must be small enough to validate with a test (≤3 files unless scaffolding)
- Tests are written and run automatically; failures trigger retry, then a blocked-step recovery path
- A git commit is created after each passing step, staging only that step's files
- `memory-bank/` carries all state — safe to `/clear` context between phases
- Router warns if downstream files are inconsistent with earlier phases
- Completed steps can be revised without restarting the project
- v2 recognizes `CLAUDE.md` / `AGENTS.md` and `memory-bank/interface-design.md`; legacy `.cursorrules` and `ui-design.md` are intentionally not supported

## File structure

```
your-project/
├── CLAUDE.md or AGENTS.md             # generated in Phase 3
└── memory-bank/
    ├── prd.md                         # Phase 1
    ├── tech-stack.md                  # Phase 2
    ├── interface-design.md            # Phase 4
    ├── implementation-plan.md         # Phase 5
    ├── progress.md                    # auto-created in Phase 6
    ├── architecture.md                # auto-created in Phase 6
    └── feature-*.md                   # optional, post-MVP
```

## Inspiration

Based on the [Vibe Coding Guide](https://github.com/EnzeD/vibe-coding) by Nicolas Zullo, adapted for Claude Code and OpenAI Codex CLI workflows.
