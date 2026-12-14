<!-- BEGIN shared agent config: generated from linica/agent-config, edit there -->
@AGENTS.md

## Claude Code specifics

- `.claude/settings.json` sets `"model": "opusplan"`: plan mode (Shift+Tab) runs on Opus, and implementation after the plan is approved runs on Sonnet.
- Subagents: `planner` (Opus) writes the plan file; `implementer` (Sonnet) executes it step by step. Use them when the main session is on a different model.
- Project hooks: `rtk hook claude` rewrites Bash commands; `graphify hook-guard` nudges toward the graph before Grep/Read/Glob.
- When the user types `/graphify`, use the graphify skill (`.claude/skills/graphify/SKILL.md`) before doing anything else.
<!-- END shared agent config -->
