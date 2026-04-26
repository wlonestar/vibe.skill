# Phase 3: AI Rules Initialization

## When to use this phase

`memory-bank/prd.md` and `memory-bank/tech-stack.md` exist, but no AI rules file is present in the project root.

## Detect the CLI in use

Check for existing rules files in this order:

| File | CLI Tool |
|------|----------|
| `CLAUDE.md` | Claude Code |
| `AGENTS.md` | OpenAI Codex CLI |
| `.cursorrules` | Cursor |

If none exists, detect which CLI the user is running and generate the appropriate file. Default to `CLAUDE.md` if unclear.

## Generate the rules file

Read `memory-bank/prd.md` and `memory-bank/tech-stack.md` to understand the project context. Then generate a rules file with these mandatory rules:

1. **Modularity**: Always split code into multiple files. Never write monolith files. Each component, service, or utility gets its own file.
2. **No placeholders**: Implement features fully. Do not write TODO comments or stub implementations.
3. **Follow the plan**: Read `memory-bank/implementation-plan.md` before writing code. Only implement the current step — do not anticipate future steps.
4. **Write tests**: Every new piece of code must have a corresponding test.
5. **Read before editing**: Before modifying any existing file, read it first.
6. **Memory bank discipline**: After each implementation step, update `memory-bank/progress.md` and `memory-bank/architecture.md`.

The rules file should be tailored to the specific project — reference the actual tech stack and project type.

### For CLAUDE.md

Use the [Custom Instructions](https://docs.anthropic.com/en/docs/claude-code/memory#custom-instructions-claudemd) format. Mark critical rules as "Always" rules using the `rules` field:

```markdown
# Project: {Project Name}

Always follow these rules:
1. Modularity: ...
2. ...
```

### For AGENTS.md

Use the Codex CLI format with rule blocks:

```markdown
# Project: {Project Name}

Rules:
- Modularity: ... (Always)
- ...
```

Save the file to the project root (same level as `memory-bank/`, not inside it).

## After generating

Present a summary of the rules to the user and ask:
- "These rules will govern how the AI writes code for this project. Anything to add or change?"

After approval:

**For `CLAUDE.md`:** Claude Code loads `CLAUDE.md` at the start of each turn — rules take effect immediately on the next interaction. No restart needed.

**For `AGENTS.md`:** Restart the Codex CLI session so the rules take effect. Say: "Please restart Codex CLI to load the new `AGENTS.md`, then come back."

**For `.cursorrules`:** Cursor loads this file automatically — no restart needed.

After the user confirms, ask: "Ready to design the product interface?"
