---
name: token-saver-lite
description: Cut Claude token usage in Claude Code, Claude API, Cursor-style coding, and large-codebase sessions. Use for reducing context bloat, trimming CLAUDE.md, compacting chats, filtering logs, prompt caching, model choice, and avoiding unnecessary file/tool reads.
---

# Token Saver Lite

Goal: spend the smallest safe context needed to solve the current task.

## Immediate triage

Reply with:

```text
Biggest token drains:
1. ...
2. ...
3. ...

Fix now:
- ...

Workflow:
- ...
```

Keep answers short unless the user asks for a full audit.

## Claude Code rules

1. Run `/usage` and `/context` to find context waste.
2. Use `/clear` when switching to an unrelated task.
3. Use `/compact <focus>` during long related tasks.
4. Keep `CLAUDE.md` only for always-needed project facts.
5. Move procedures, long examples, and rarely used workflows into skills/reference files.
6. Search before reading files: use `rg`, `find`, symbols, filenames, and narrow `sed` ranges.
7. Avoid generated or huge folders: `node_modules`, `dist`, `build`, `.next`, `.git`, lockfiles, minified bundles, and large logs unless required.
8. Filter command output before showing it to Claude.
9. Use subagents for broad exploration; return only a summary to main context.
10. Disable unused MCP servers/tools for the current task.
11. Use Haiku for simple extraction/summaries, Sonnet for most coding, Opus only for hard reasoning/architecture.

## Good commands

```bash
rg "functionName|error message|route name" src tests
sed -n '40,120p' path/to/file.ts
npm test 2>&1 | grep -A 8 -E "FAIL|ERROR|Error|failed|Assertion" | head -120
pytest -q 2>&1 | grep -A 8 -E "FAILED|ERROR|Traceback" | head -160
```

## Best compact prompt

```text
/compact Preserve only: current goal, files changed, commands run, failing tests, important decisions, and next steps. Remove unrelated exploration, repeated logs, and old attempts.
```

## Minimal debugging prompt

```text
Fix this with minimum context. First identify the smallest files needed. Read only those files. Do not inspect generated files, dependencies, or unrelated folders. Run the narrowest relevant test and show only pass status or the first failing error.
```

## Large refactor prompt

```text
Plan this in phases. Use targeted search first. Do not load the whole codebase. For each phase, list files to edit, risk, and verification command. Ask before expanding scope.
```

## API rules

1. Cache stable prefixes: system prompts, tool definitions, examples, static docs, repeated context.
2. Keep cached content byte-for-byte stable.
3. Put volatile user text after the cache breakpoint.
4. Return small tool results: IDs, filenames, matching lines, summaries, errors, and next actions.
5. Avoid full JSON, full HTML, full logs, and unused database fields.
6. Count estimated tokens before expensive requests.

## Decision rule

Use less context unless correctness would suffer. Expand scope only when the narrow search fails.

## Verification

Measure before/after with:

- `/usage`
- `/context`
- fewer files read
- shorter tool outputs
- smaller `CLAUDE.md`
- higher prompt-cache hit/read ratio
- same or better task correctness
