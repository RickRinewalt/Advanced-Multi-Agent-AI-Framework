# Anthropic Productivity Tips for Claude Code

> Based on Boris Cherny's breakdown of how Anthropic's internal engineering team uses Claude Code at high velocity.

## Quick Reference

| # | Tip | Config Applied |
|---|-----|---------------|
| 1 | Do more in parallel (3-5 worktrees) | Shell aliases (`za`, `zb`, `zc`) — user setup |
| 2 | Start complex tasks in Plan Mode | `/plan` slash command created |
| 3 | Invest in your CLAUDE.md | `CLAUDE.md` created at project root |
| 4 | Create your own "Skills" | `.claude/commands/` with 4 commands |
| 5 | Let Claude fix bugs autonomously | `/fix` slash command created |
| 6 | Use Subagents for heavy lifting | Referenced in CLAUDE.md and `/techdebt` |
| 7 | Use it for boring stuff (tests, migrations) | Covered by existing framework modes |
| 8 | Iterate on Architecture, not Code | `/review` slash command created |
| 9 | Keep Context Windows lean | Session hygiene notes in CLAUDE.md |
| 10 | Feed it Documentation | Documented in CLAUDE.md |

## Tip 1: Parallel Worktrees

Add these aliases to your `~/.bashrc` or `~/.zshrc`:

```bash
# Claude Code worktree aliases
alias za='cd ~/worktrees/a && claude'
alias zb='cd ~/worktrees/b && claude'
alias zc='cd ~/worktrees/c && claude'

# Setup worktrees (run once per project)
# git worktree add ~/worktrees/a -b feature-a
# git worktree add ~/worktrees/b -b feature-b
# git worktree add ~/worktrees/c -b feature-c
```

## Tip 2: Plan Mode

Use the `/plan` slash command before any multi-step implementation:

```
/plan Add a new "Reviewer" agent mode that validates outputs from other agents
```

If implementation goes sideways, stop and re-plan instead of pushing through.

## Tip 3: CLAUDE.md as Living Memory

After every correction you make to Claude's output, tell it:

> "Update CLAUDE.md so you don't make that mistake again."

This builds a project-specific instruction set that reduces errors over time.

## Tip 4: Custom Slash Commands

Commands created in `.claude/commands/`:

| Command | Purpose | Maps to Tip |
|---------|---------|-------------|
| `/plan` | Plan before coding | Tip 2 |
| `/fix` | Autonomous bug fixing | Tip 5 |
| `/review` | Staff Engineer review | Pro-Tip |
| `/techdebt` | Find inconsistencies and duplication | Tip 4 |

Create new commands for any task you repeat more than once a day.

## Tip 5: Autonomous Bug Fixing

Paste a bug report, CI failure, or error log and use:

```
/fix <paste error or link here>
```

Avoid micromanaging — let Claude trace the root cause and propose the fix.

## Tip 6: Subagents

For large tasks, append "use subagents" to your request. This keeps the main context window clean while specialized subagents handle sub-tasks.

```
Scan all 11 agent profiles for inconsistencies with custom_modes.yaml. Use subagents.
```

## Tip 7: Boring Stuff

Use Claude for maintenance tasks you normally avoid:
- Writing tests for legacy templates
- Migrating YAML schema versions
- Cleaning up inconsistent formatting across agent profiles
- Validating all cross-references between files

## Tip 8: Architecture Over Code

If Claude struggles to implement a feature, the problem is often structural. Use `/review` to evaluate architectural integrity before debugging individual lines.

## Tip 9: Lean Context

- Use `/clear` or restart sessions after committing a sub-task
- Break large changes into focused sessions
- The framework's own 40% context utilization rule applies to your Claude Code sessions too

## Tip 10: Feed Documentation

When using new libraries or APIs, pipe docs directly into the session:

```bash
curl -s https://example.com/api-docs | claude "Read these docs and then implement..."
```

Or use Claude Code's web fetch capabilities to pull documentation inline.

## Pro-Tip: Staff Engineer Workflow

Spin up a second Claude instance as a reviewer:

1. **Instance 1**: Does the implementation work
2. **Instance 2**: Reviews plans and code from Instance 1 using `/review`

This mirrors having a senior engineer validate architectural decisions before they ship.
