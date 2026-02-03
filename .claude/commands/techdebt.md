Scan the codebase for technical debt. Use subagents for thorough analysis.

Look for:
1. **Duplicated content** — Repeated text, instructions, or configuration across files
2. **Inconsistencies** — Mismatches between custom_modes.yaml, meet-the-team/ profiles, and README.md
3. **Stale references** — Links, file paths, or technique names that don't match current state
4. **Missing documentation** — Agent modes or techniques referenced but not documented
5. **Formatting issues** — Broken markdown, invalid YAML, inconsistent heading levels

Report findings as a prioritized list with file paths and line numbers. Suggest fixes but do not apply them unless asked.

Focus area (optional): $ARGUMENTS
