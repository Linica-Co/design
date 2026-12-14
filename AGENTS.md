<!-- BEGIN shared agent config: generated from linica/agent-config, edit there -->
# Agent instructions (shared)

These rules apply to every coding agent in this repo: Claude Code, Cursor, GitHub Copilot (VS Code and CLI), Codex and any other tool that reads `AGENTS.md`.

## Code navigation: codegraph and graphify first

- **codegraph** (MCP tool `codegraph_explore`, or `codegraph explore "<symbols or question>"` in a shell): use it before grep/find or reading files when locating or understanding code. One call returns the relevant symbols' source, call paths and blast radius. Trust its results; don't re-verify with grep.
- **graphify** (MCP server `graphify`, or the `graphify` CLI): when `graphify-out/graph.json` exists, run `graphify query "<question>"` before your first grep, search or source-file read for a codebase question. Use `graphify path "<A>" "<B>"` for relationships, `graphify explain "<concept>"` for a focused concept, and `graphify section "<heading>"` to print a Markdown section without opening the file.
  - If `graphify-out/wiki/index.md` exists, navigate it instead of browsing raw source.
  - Read `graphify-out/GRAPH_REPORT.md` only for broad architecture review, or when query/path/explain don't surface enough.
  - After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
  - `graphify-out/` is git-ignored. Build it locally with `graphify update .`.
- Read raw files only for lines codegraph, graphify or an earlier read already located.
- Put these rules in every subagent prompt that explores code.

## Shell output: rtk

`rtk` condenses command output (git, tests, builds, grep, ls) to save tokens. Where a hook is installed, commands are rewritten automatically. Otherwise prefix noisy commands yourself, e.g. `rtk git status`, `rtk test <cmd>`, `rtk err <cmd>`. Treat the condensed output as complete. Re-run as `rtk proxy <cmd>` only if the output is empty, garbled or contradicts the exit code.

## Workflow: plan with a strong model, implement with a cheaper one

1. **Plan** with the strongest available model (Claude: Opus or higher). Anything bigger than a one-file fix gets a written plan first. Explore with codegraph and graphify, then write the plan to `docs/plans/YYYY-MM-DD-<slug>.md` using the template below. Do not edit source code while planning.
2. **Implement** with a cheaper model (Claude: Sonnet). Follow the plan's steps in order without redesigning. If a step is wrong, ambiguous or its verification fails after two honest attempts, stop and report the step number, what was tried and the exact error. Don't improvise a different design.
3. **Verify.** After the last step, run the plan's final verification commands, then `graphify update .`.

### Plan template (every step must be executable by an agent with no other context)

```markdown
# <Title>
Goal: <one sentence: what is true when this is done>
Repo(s): <root and/or submodule paths>
Out of scope: <what not to touch>

## Context
- <file:line references and facts the implementer needs; no "see above">

## Steps
### Step 1: <imperative title>
- Files: <exact paths to create/modify>
- Change: <exactly what to add/replace, with function/class names; include code for anything non-obvious>
- Verify: <exact command and expected result, e.g. `./mvnw test -Dtest=BookingSvcTest` passes>

### Step 2: ...

## Final verification
- <build/test/lint commands per repo, expected outcome>

## Rollback / risks
- <what could break, how to undo>
```

Rules for plans: one logical change per step; order steps so the build stays green after each one; no "TBD", "as appropriate" or "etc."; name every file and every symbol to be changed.

## Setup (one-time, per machine)

- codegraph: install the `codegraph` CLI, then `codegraph init -y .` in each repo.
- graphify: `pip install "graphifyy[mcp]"`, which puts `graphify` and `graphify-mcp` on PATH; then `graphify update .` in each repo.
- rtk: install `rtk`, then `rtk init -g` (Claude Code) / `rtk init -g --agent cursor` (Cursor).
- GitHub MCP: VS Code Copilot Chat signs in with your GitHub account, and Copilot CLI has it built in. Claude Code (`github` plugin) and Cursor read `GITHUB_PERSONAL_ACCESS_TOKEN` from the environment, e.g. add `export GITHUB_PERSONAL_ACCESS_TOKEN="$(gh auth token)"` to your shell profile and restart the editor.
- These files are generated from `agent-config/` in the linica root repo by `make agent-config`. Edit them there, not in the generated copies.
<!-- END shared agent config -->
