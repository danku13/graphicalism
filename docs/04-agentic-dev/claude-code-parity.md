# Claude Code parity map

Goal: match then exceed the behavior of a pre-configured Claude Code using DSH flexibility. Efficiency claims are hypotheses until measured (`harness-eval.md`). A third-party review states Claude Code is still the better coding agent in absolute terms and the most expensive, tied to one vendor's models [Fact: deepinfra.com review, 2026-09-09].

| Behavior | Claude Code | DSH mechanism in this repo | Status |
|---|---|---|---|
| Project rules | CLAUDE.md | AGENTS.md (CLAUDE.md imports it) | [Fact] supported |
| Reusable procedures | Skills | `.agents/skills` | [Fact] supported |
| Planning | Plan mode | `plan` / `todo_write` packages + `plan-task` skill | [Fact] packages exist; [Assumption] equal quality |
| Permissions | Permission modes | Sandbox modes (Read Only, Workspace Write, Full) | [Fact] |
| Subagents | Task tool | `ctx.subagents`, six providers, tiered routing T0-T3 | [Fact] |
| Decision autonomy | Permission prompts | Three-layer decision rights | Our convention |
| Hooks | hooks.json | Hook bridges read existing hooks.json | [Fact] |
| External tools | MCP | MCP client | [Fact] |
| Model choice | Anthropic only | Any via plugin adapters, incl. DeepSeek V4 models | [Fact] |
| Multi-step tool batching | Sequential tool calls | PTC / Code Mode: one TypeScript program | [Fact] exists; [Assumption] saves tokens and round trips |
| Context control | Auto-compact | `compaction`, `spill`, `context` packages | [Fact] packages exist |
| Loop protection | Internal | `guard` package | [Fact] package exists |

## Where we aim to exceed (hypotheses)

- Cost per task via cheap workers and PTC batching. [Assumption]
- Transparent, versioned behavior in repo files instead of vendor defaults. [Fact by design]
- Delegating selected work to Claude Code or Codex from the same harness. [Fact]
