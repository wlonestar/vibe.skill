# Phase 4: Interface Design

## When to use this phase

`memory-bank/prd.md`, `memory-bank/tech-stack.md`, and the AI rules file (`CLAUDE.md` / `AGENTS.md`) exist, but no `memory-bank/interface-design.md` exists.

## Instructions

Read `memory-bank/prd.md` and `memory-bank/tech-stack.md` to understand the product and technology choices.

Generate an interface design document. Choose the interface shape from the PRD and tech stack:

1. **UI app or game:** screens, navigation, component tree, state, styling, and MVP UI scope.
2. **CLI tool:** commands, arguments/options, prompts, outputs, errors, config, and MVP command scope.
3. **API or service:** endpoints, request/response shapes, auth, errors, background jobs, and MVP API scope.
4. **Library or automation:** public functions, inputs/outputs, configuration, error behavior, and MVP workflow scope.

Do not invent a visual UI for projects that do not have one.

### Additional guidance for UI projects

For apps and games with a visual interface, also capture:

- **Reference products:** Names and links of existing products that inspire the design. Use only user-provided or verified references; do not invent links. If the user provided screenshots, note the key patterns observed.
- **Visual direction:** One or two words for the overall style (e.g., minimal, playful, corporate, brutalist). Do not dictate exact colors or fonts — those come during implementation.
- **Responsive strategy:** Which breakpoints matter (mobile-first? desktop-only? both?) and how the layout adapts.

## Output format

Generate `memory-bank/interface-design.md`:

````markdown
# Interface Design: {Project Name}

## Interface Type
- **Type:** {UI app / game / CLI / API / library / automation}
- **Primary user path:** {one sentence}

## Surface Map
| Surface | Purpose | MVP? |
|---------|---------|------|
| {screen / command / endpoint / function / workflow} | {one sentence} | Yes/No |

## Flow
```
{ASCII flow diagram or concise description}
```

## Structure
### {Surface Name}
- `{component / command / endpoint / function}` — {purpose}
  - `{subpart / option / field}` — {purpose}

## State and Data
- **Persistent:** {what must be stored}
- **Ephemeral:** {temporary per-session or per-request state}
- **Flow:** {how data moves through the interface}

## Interaction and Error Behavior
- **Success:** {what the user/client sees}
- **Errors:** {how failures are reported}
- **Deferred:** {non-MVP surfaces or interactions}

## Presentation
- **Approach:** {visual styling / CLI output format / API conventions / library conventions}
- **Key decisions:** {why this choice}

<!-- Include the following section for UI projects only -->
## Visual Reference
- **Inspired by:** {user-provided or verified product names and links, or "None specified"}
- **Visual direction:** {one or two words for style}
- **Responsive:** {strategy and key breakpoints}
````

Present the design to the user and ask:
- "Does this interface design match your vision? Any surfaces, flows, or behaviors to add or remove?"

After approval, ask: "Ready to create the implementation plan?"
