---
name: token-saver
description: Reduces Claude token usage and context waste in Claude Code, Claude API, Cursor-style coding sessions, long chats, and large-codebase workflows. Use when the user asks to save tokens, reduce Claude costs, avoid context bloat, optimize CLAUDE.md, compact sessions, manage prompt caching, reduce MCP/tool overhead, or make Claude work more efficiently.
---

# Token Saver

Use this skill to reduce wasted Claude tokens while preserving enough context to solve the task correctly.

## Default behavior

When this skill is active:

1. Prefer concise, high-signal answers.
2. Do not read or paste large files unless necessary.
3. Use targeted search before opening files.
4. Summarize long outputs instead of copying them.
5. Keep active context focused on the current task.
6. Recommend cheaper models or lower thinking effort for simple work.
7. Move reusable but specialized instructions out of always-loaded memory and into skills or reference files.

## First response pattern

For token-saving requests, respond with:

```text
Biggest likely token drains:
1. ...
2. ...
3. ...

Fix now:
- ...

Use this workflow from now on:
- ...
```

Keep the first answer short unless the user asks for a full setup.

## Claude Code workflow

Use this checklist for Claude Code sessions:

### 1. Check usage and context

- Run `/usage` to inspect token usage.
- Run `/context` to see what is filling the context window.
- Identify large contributors: huge files, long logs, stale conversation, large `CLAUDE.md`, unused MCP servers, repeated tool outputs.

### 2. Clear or compact aggressively

- Use `/clear` when switching to an unrelated task.
- Use `/rename` before clearing if the session should be found later.
- Use `/compact <focus>` for long related tasks.
- Good compact prompt:

```text
/compact Preserve only: current goal, files changed, commands run, failing tests, important decisions, and next steps. Remove unrelated exploration and repeated logs.
```

### 3. Keep CLAUDE.md small

Target `CLAUDE.md` under 200 lines.

Keep only always-needed facts:

- build commands
- test commands
- project layout
- coding standards
- security rules
- common pitfalls

Move these out of `CLAUDE.md`:

- detailed review workflows
- migration playbooks
- long examples
- rarely used rules
- framework-specific procedures
- generated docs

Put those in skills or reference files that load only when needed.

### 4. Read files selectively

Before reading files:

- use `grep`, `rg`, `find`, or symbol search
- inspect filenames and directory structure first
- open only the smallest relevant file sections
- avoid `node_modules`, `dist`, `build`, `.next`, `.git`, large lockfiles, generated files, minified bundles, and logs unless required

Prefer:

```bash
rg "functionName|error message|route name" src tests
sed -n '40,120p' path/to/file.ts
```

Avoid:

```bash
cat huge-file.log
cat package-lock.json
open every file in src
```

### 5. Filter command output

Never dump huge logs into context. Filter first.

Useful patterns:

```bash
npm test 2>&1 | grep -A 8 -E "FAIL|ERROR|Error|failed|Assertion" | head -120
pytest -q 2>&1 | grep -A 8 -E "FAILED|ERROR|Traceback" | head -160
cargo test 2>&1 | grep -A 8 -E "fail|error|panicked" | head -160
```

When the exact output matters, keep the first relevant error, stack trace, failing test name, and file path.

### 6. Use subagents for exploration

Use subagents for broad investigation so the main context receives only a summary.

Good prompt:

```text
Use a subagent to inspect how authentication works. Return only: key files, data flow, reusable utilities, risks, and the minimal files I need to edit.
```

### 7. Reduce MCP overhead

- Disable unused MCP servers.
- Prefer CLI tools when they are available and more direct.
- Do not keep many unrelated tools active for a small coding task.
- Use MCP only when it saves more context than it adds.

### 8. Pick the cheapest capable model

- Use Haiku for simple summaries, formatting, extraction, and small subagent checks.
- Use Sonnet for most coding, debugging, refactoring, and planning.
- Use Opus only for hard architecture, difficult reasoning, or complex multi-step failures.
- Lower `/effort` or thinking budget for simple edits.

## Claude API workflow

Use this checklist for API-based apps:

### 1. Cache stable prefixes

Use prompt caching for repeated stable context:

- system prompts
- tool definitions
- long instructions
- few-shot examples
- static project docs
- repeated conversation prefixes

Keep the cached prefix byte-for-byte stable. Put volatile user text after the cache breakpoint.

### 2. Structure prompts for cache hits

Recommended order:

1. stable system instructions
2. stable tool definitions
3. stable reference material
4. cache breakpoint
5. current user request
6. short dynamic context

Avoid changing timestamps, random IDs, counters, or generated summaries inside the cached prefix.

### 3. Trim tool results

Tools should return only what Claude needs:

- IDs
- filenames
- matching lines
- short summaries
- errors
- next actions

Avoid returning full JSON payloads, full HTML pages, full logs, or every database field.

### 4. Count before sending

For expensive requests, estimate token usage before calling the model. If the request is too large, summarize or retrieve only relevant chunks first.

## Cursor-style coding workflow

When using Claude through an IDE or coding assistant:

- attach only files needed for the current task
- remove old context after each bug is solved
- ask for a plan before edits on large changes
- ask for exact file list before implementation
- avoid pasting full projects into chat
- paste only failing errors, not full logs
- start a new chat for unrelated features

Useful prompt:

```text
Before editing, inspect only the minimum files needed. Give me the file list first. Do not read generated files, dependencies, or large logs unless required.
```

## Token-saving prompt templates

### Minimal debugging prompt

```text
Fix this bug with minimum context. First identify the smallest files needed. Read only those files. Do not inspect unrelated folders. After the fix, run the narrowest relevant test and show only failing output or final pass status.
```

### Large refactor prompt

```text
Plan this refactor in phases. Use targeted search first. Do not load the whole codebase. For each phase, list files to edit, risk, and verification command. Ask before expanding scope.
```

### Log analysis prompt

```text
Analyze this output for the root cause. Ignore repeated lines. Extract only the first real error, stack trace, failing file, likely cause, and next command to verify.
```

### Context cleanup prompt

```text
Compress this session. Keep only: current objective, decisions made, files changed, commands run, unresolved errors, and next steps. Remove repeated explanations, old attempts, and unrelated context.
```

### CLAUDE.md slimming prompt

```text
Rewrite this CLAUDE.md under 200 lines. Keep only always-needed project instructions. Move specialized workflows into separate skill/reference files. Remove generic advice Claude already knows.
```

## Decision rules

Use the smallest safe context.

- If the user asks a small question, answer directly.
- If the task needs codebase context, search before reading.
- If output is long, filter before returning it.
- If the task is unrelated to the current session, recommend `/clear`.
- If instructions are repeated across sessions, put essentials in `CLAUDE.md`.
- If instructions are only sometimes needed, put them in a Skill.
- If many files must be explored, use a subagent and summarize findings.
- If the prompt has a stable prefix, use caching.

## Output style

Prefer this format:

```text
Token-saving move: ...
Why it helps: ...
Exact command/prompt: ...
```

Avoid long theory unless asked.

## Common anti-patterns

Avoid:

- huge `CLAUDE.md` files
- one giant forever chat
- pasting full logs
- reading entire repositories
- loading generated files
- using Opus for simple edits
- keeping unused MCP servers enabled
- verbose tool outputs
- repeated explanations in every prompt
- changing cached prompt prefixes unnecessarily

## Verification

After applying token-saving changes, verify with:

- `/usage` before and after
- `/context` before and after
- shorter command outputs
- smaller `CLAUDE.md`
- fewer files read per task
- higher cache read ratio for repeated API calls
- no loss in task correctness
