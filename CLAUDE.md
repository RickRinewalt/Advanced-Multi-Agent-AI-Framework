# CLAUDE.md - Project Memory for Claude Code

## Project Overview

This is the **Advanced Multi-Agent AI Framework** — a production-ready multi-agent coordination system using SPARC methodology and 80+ prompt engineering techniques. It is designed primarily for use with Kilo Code but the templates and patterns are model-agnostic.

## Repository Structure

```
├── README.md                              # Project documentation
├── CLAUDE.md                              # This file — Claude Code memory
├── templates/
│   ├── custom_modes.yaml                  # 11 specialized agent mode definitions
│   ├── custom-instructions-for-all-modes.md  # Unified system instructions
│   └── enhance-prompt-template.md         # Prompt enhancement template
└── meet-the-team/                         # Individual agent profile docs
    ├── orchestrator.md
    ├── architect.md
    ├── planner.md
    ├── builder.md
    ├── code.md
    ├── guardian.md
    ├── debug.md
    ├── ask.md
    ├── memory.md
    ├── deep-research-agent.md
    └── deep-scope.md
```

## Key Concepts

- **SPARC Framework**: Specification → Pseudocode → Architecture → Refinement → Completion
- **Boomerang Pattern**: Tasks originate from Orchestrator, get delegated to specialists, and return with structured payloads
- **Token Optimization**: Keep context window below 40% utilization ("scalpel, not hammer")
- **11 Agent Modes**: Orchestrator, Architect, Planner, Builder, Code, Guardian, Debug, Ask, Memory, Deep Research, Deep Scope

## Conventions

- Configuration files use YAML (modes) and Markdown (instructions)
- Agent profiles in `meet-the-team/` follow a consistent format: role, when to use, techniques, tool access, responsibilities
- Templates in `templates/` are meant to be copied into the target project or pasted into Kilo Code settings
- All inter-mode communication follows the boomerang logic pattern documented in `custom-instructions-for-all-modes.md`

## Common Mistakes to Avoid

- Do not mix up Kilo Code mode slugs (e.g., `builder` vs `code`) — each has distinct responsibilities
- The `custom_modes.yaml` uses specific technique slugs (e.g., `boomerang-task-delegation`, `tree-of-thoughts`) — keep these consistent
- When editing agent profiles, always update both the `meet-the-team/` markdown AND the corresponding entry in `custom_modes.yaml`
- Do not exceed the token optimization threshold (40%) when generating large outputs

## Working With This Repo

- Use Plan Mode before making structural changes to the framework
- When adding a new agent mode: update `custom_modes.yaml`, create a profile in `meet-the-team/`, and update the README tables
- Test YAML validity after editing `custom_modes.yaml`
- Keep commit messages descriptive and conventional

## Session Hygiene

- Use `/clear` or restart sessions after completing distinct sub-tasks (keeps context lean)
- For large refactors, use subagents to keep the main context window focused
- When working with external libraries or APIs, pipe their documentation into the session
