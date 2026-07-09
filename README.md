# frugal - a token-frugality skill for Claude Code

`frugal` is a Claude Code [Agent Skill](https://docs.claude.com/en/docs/claude-code/skills) that puts the model into a token-efficient operating mode. On expensive high-intelligence models (Fable 5, Opus 4.8), it cuts usage **30-60% with near-zero quality loss**.

The bill on these models is not "how hard the task was" - it is **how many tokens moved through the context window**. Almost all waste comes from three places:

1. Thinking more than the task needs
2. Reading whole files when a slice would do
3. Carrying dead weight in the context on every single message

`frugal` trims all three. Once invoked it stays active every response (like a caveman/terse mode), and turns off only when you say "stop frugal".

## The six tactics

1. **Default LOW reasoning effort** - escalate only for genuinely hard problems.
2. **Search before you read** - Grep/Glob to locate, then read a slice, never a whole large file.
3. **Filter, don't scan** - let `grep`/`jq`/SQL return only the rows that matter.
4. **Compress context files** - CLAUDE.md, memory, skill descriptions load every message; propose trims (never auto-edit).
5. **Keep the context lean** - audit with `/context`, disconnect idle MCP servers via `/mcp`.
6. **English to instruct, native language to deliver** - reason in the token-dense language, but never downgrade a user-facing deliverable to save tokens.

The core idea: **all token management is context management.** Shrink what loads every message first.

## Why the context is the bill (prompt caching)

Every turn, the model re-processes the whole prefix - your config files, skills, and the full conversation so far. Providers cache this:

- **Cache write** (first store): ~1.25x input price. One-time.
- **Cache read** (every later turn reuses it): ~0.1x input price - 10x cheaper.

Caching is a **prefix match**: change one byte anywhere in the prefix and everything after it is invalidated and re-written. So the cheapest thing you can do is keep the prefix small and stable. `frugal` is built around that fact.

## Install

Copy the skill into your Claude Code skills directory:

```bash
git clone https://github.com/peleg-jpg/claude-code-frugal.git
mkdir -p ~/.claude/skills/frugal
cp claude-code-frugal/SKILL.md ~/.claude/skills/frugal/SKILL.md
```

Then invoke it in any session:

```
/frugal
```

or just say "frugal mode" / "save tokens".

## Credit

The tactics were filtered from Nick Saraev's "never one-shot your usage limits" material - kept only what applies natively to Claude Code, dropped the proprietary tooling.

## License

MIT - see [LICENSE](LICENSE).
