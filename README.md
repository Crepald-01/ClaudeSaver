# Claude Token Saver Skill

A Claude Code / Claude Skill that helps reduce token waste in large coding sessions, API workflows, debugging, and long project conversations.

It is designed to keep Claude focused on the smallest useful context instead of reading whole repositories, huge logs, repeated instructions, or stale chat history.

> Best for: Claude Code, Claude API projects, Cursor-style coding sessions, large repositories, long debugging chats, repeated prompts, and teams with oversized `CLAUDE.md` files.

## Repository description

**Claude Token Saver Skill** is an on-demand Claude Skill for reducing token usage through context cleanup, targeted file reads, log filtering, prompt caching, smaller `CLAUDE.md` files, model routing, and compact session workflows.

## Why this skill exists

Claude becomes more expensive and less focused when the context is filled with:

- giant logs
- full files that are not needed
- generated folders like `node_modules`, `dist`, `.next`, or `build`
- repeated project rules pasted into every prompt
- stale chat history from unrelated tasks
- too many MCP tools or tool schemas
- full JSON/API responses when only a few fields matter
- long `CLAUDE.md` files loaded for every task

This skill gives Claude a repeatable workflow for cutting that waste before doing the real work.

## How it saves tokens

### 1. Keeps `CLAUDE.md` small

`CLAUDE.md` should only contain rules that Claude needs on every task. Long procedures, templates, debugging workflows, and rare instructions should move into Skills or separate reference files.

That means Claude does not pay the token cost of large instructions on every single turn.

### 2. Uses Skills only when needed

The full skill body is only useful when you are actively optimizing token usage. Keeping it as an on-demand Skill is much cheaper than pasting it into every prompt.

### 3. Filters huge command output

Instead of sending full test logs, the skill tells Claude to use filtered output such as:

```bash
npm test 2>&1 | grep -A 8 -E "FAIL|ERROR|Error|failed|Assertion" | head -120
pytest -q 2>&1 | grep -A 8 -E "FAILED|ERROR|Traceback" | head -160
```

This usually keeps the first useful error while removing thousands of irrelevant lines.

### 4. Searches before reading files

The skill prefers targeted search before opening files:

```bash
rg "functionName|error message|route name" src tests
sed -n '40,120p' path/to/file.ts
```

This avoids loading full repositories or unrelated files into context.

### 5. Compacts long sessions

For long but related work, it recommends a focused compaction prompt:

```text
/compact Preserve only: current goal, files changed, commands run, failing tests, important decisions, and next steps. Remove unrelated exploration, repeated logs, and old attempts.
```

This keeps the useful state and removes old context noise.

### 6. Clears unrelated tasks

When switching tasks, the skill recommends `/clear` so unrelated context does not keep consuming tokens.

### 7. Reduces tool and MCP overhead

Too many tools or MCP servers can add hidden context overhead. The skill recommends disabling unrelated tools for the current task and returning smaller tool results.

### 8. Uses prompt caching for repeated API prefixes

For API projects, repeated stable prefixes like system prompts, tool definitions, examples, and static docs should be cached. Volatile user input should come after the cache breakpoint.

### 9. Routes work to the right model

Use smaller/cheaper models for simple extraction or summarization, standard coding models for normal development, and expensive reasoning models only when the task really needs them.

## How much can it save?

These are local static benchmark estimates using the common `characters / 4` token approximation. They are directional, not exact billing numbers.

| Scenario | Baseline est. tokens | Optimized est. tokens | Estimated saved | Estimated reduction |
|---|---:|---:|---:|---:|
| 30-turn session with token-saving rules inside always-loaded `CLAUDE.md` instead of Skill metadata | 63,840 | 2,940 | 60,900 | 95.4% |
| 30-turn session where the Skill is invoked once for context cleanup | 63,840 | 4,970 | 58,870 | 92.2% |
| Huge failing test log pasted raw vs filtered first error | 30,000 | 1,200 | 28,800 | 96.0% |
| Reading generated/large files vs targeted search with 3 relevant snippets | 75,000 | 6,000 | 69,000 | 92.0% |
| Long stale chat context before new task vs focused `/compact` summary | 80,000 | 8,000 | 72,000 | 90.0% |
| API app with 20k-token stable prefix repeated 20 times, no cache vs cache once | 400,000 | 20,000 | 380,000 | 95.0% |
| API request with 12 tool schemas vs only 4 relevant tools enabled | 5,113 | 1,913 | 3,200 | 62.6% |

## Skill size benchmark

| File | Size | Estimated tokens | Use case |
|---|---:|---:|---|
| `SKILL.md` | 8,510 characters / 296 lines | ~1,800–2,100 tokens | Full audit and detailed token-saving workflow |
| `SKILL_LITE.md` | 3,203 characters / 94 lines | ~640–800 tokens | Frequent use and faster token-saving triage |
| Frontmatter only | 390 characters | ~98 tokens | Discovery metadata before the skill is used |

**Recommendation:** use `SKILL_LITE.md` as the default version if you call the skill often. It is about **62% smaller** than the full skill while keeping the most important behavior.

## Install

Clone or download this repository, then copy the skill into your Claude skills directory.

### Full version

```bash
mkdir -p ~/.claude/skills/token-saver
cp skills/token-saver/SKILL.md ~/.claude/skills/token-saver/SKILL.md
```

### Lite version, recommended

```bash
mkdir -p ~/.claude/skills/token-saver
cp skills/token-saver/SKILL_LITE.md ~/.claude/skills/token-saver/SKILL.md
```

## Usage

Ask Claude naturally:

```text
Help me reduce Claude token usage in this project.
```

Or explicitly invoke the skill:

```text
/token-saver
```

Example request:

```text
Use the token saver skill. Audit this repo for token waste, reduce context usage, and tell me the smallest files and commands needed for the current bug.
```

## Best workflow

1. Run `/usage` and `/context`.
2. Identify the biggest context drains.
3. Move long always-loaded instructions out of `CLAUDE.md`.
4. Search before reading files.
5. Filter logs before sending them to Claude.
6. Use `/compact` during long related work.
7. Use `/clear` between unrelated tasks.
8. Cache repeated API prefixes.
9. Disable unrelated MCP tools.
10. Re-measure with `/usage` and `/context`.

## Example before and after

### Before

```text
Here is my entire error log and project files. Fix it.
```

Problems:

- too many files
- too much log noise
- unclear current goal
- generated folders may enter context
- high token usage before Claude knows what matters

### After

```text
Use token-saver. First search for the failing symbol and read only the smallest relevant files. Ignore generated folders. Run the narrowest test and show only the first failing error.
```

Benefits:

- fewer files read
- smaller command output
- clearer debugging target
- lower cost
- better focus

## Repo structure

```text
.
├── README.md
├── LICENSE
├── skills/
│   └── token-saver/
│       ├── SKILL.md
│       └── SKILL_LITE.md
└── docs/
    ├── BENCHMARK.md
    └── token_saver_benchmark.csv
```

## Benchmark methodology

The benchmark is static and local. It estimates tokens using `characters / 4`, then compares common bad workflows against optimized workflows.

For exact results in your own Claude Code setup, measure before and after with:

```text
/usage
/context
```

For Claude API applications, compare:

- input tokens
- output tokens
- cache creation input tokens
- cache read input tokens
- total request cost
- latency
- task correctness

## Important caveat

This skill does not magically reduce every request by 90%+. The biggest savings happen when your workflow currently sends unnecessary context: full logs, repeated prompts, large files, generated folders, stale conversations, or repeated API prefixes.

When the context is already minimal, savings will be smaller.

## License

MIT License. See `LICENSE`.
