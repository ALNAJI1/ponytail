# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Ponytail is one prompt ("lazy senior dev mode") distributed to ~20 coding agents. The prompt is the product; almost everything else is an adapter that loads it into a specific host. `AGENTS.md` applies to work on this repo too: smallest complete change, no unrequested abstractions, a small test for non-trivial logic, `shortcut: <the limit>, <when to upgrade>` comments for known limits.

## Commands

```bash
npm test                                # node --test tests/*.test.js, then pi-extension tests
node --test tests/hooks.test.js         # a single test file
node --test --test-name-pattern "<regex>" tests/hooks.test.js   # a single test
node scripts/check-rule-copies.js       # rule copies match AGENTS.md; key phrases present in SKILL.md
node scripts/check-versions.js          # every manifest shares one version
node scripts/build-openclaw-skills.js   # regenerate .openclaw/skills/ after changing any skills/*/SKILL.md
python3 benchmarks/agentic/run.py --selftest   # benchmark scorer selftest (CI runs it)
```

CI (`.github/workflows/test.yml`, Node 22, Python 3.12 + pandas) runs all of the above; a Windows job runs `tests/hooks-windows.test.js` and `tests/config-atomic-write.test.js`. The correctness tests spawn Python (`python3` then `python`) and the CSV checks need `pandas`. `tests/band.test.tsx` uses `claude-code/testing` and is not part of `npm test`.

## Architecture

**Sources of truth**
- `skills/ponytail/SKILL.md`: the full runtime ruleset, including the per-level (lite/full/ultra) intensity table rows and worked examples.
- `AGENTS.md`: the compact ruleset. Byte-identical copies (after stripping host frontmatter) live in `.cursor/rules/ponytail.mdc`, `.windsurf/rules/`, `.clinerules/`, `.agents/rules/`, `.qoder/rules/`, `.kiro/steering/`, `.github/copilot-instructions.md`. Edit `AGENTS.md`, then propagate to every copy; `check-rule-copies.js` fails on drift and also pins invariant phrases that must appear in both `AGENTS.md` and `SKILL.md`.
- `skills/ponytail-*/SKILL.md`: the commands (review, audit, debt, gain, help, task-to-pr). `.openclaw/skills/` is generated from these (only frontmatter differs) and a test fails if stale.

**Shared runtime (`hooks/`, CommonJS, no dependencies)**
- `ponytail-config.js`: mode normalization, default mode (`~/.config/ponytail/config.json` or `PONYTAIL_DEFAULT_MODE`), config/flag dirs, atomic config writes.
- `ponytail-instructions.js`: builds the injected text from `SKILL.md`, filtering table rows and `- <mode>: "..."` example bullets down to the active mode. Reused by the Claude/Codex hooks, the OpenCode plugin and the pi extension.
- `ponytail-runtime.js`: host detection (Codex, Copilot, Cursor, CodeBuddy, Qoder) and the per-host hook output format; mode flag file read/write.
- Hook entry points: `ponytail-activate.js` (SessionStart: write mode flag, inject ruleset, statusline nudge), `ponytail-mode-tracker.js` (UserPromptSubmit: `/ponytail <level>` switching), `ponytail-subagent.js` (SubagentStart).
- Hook wiring per host: `hooks/claude-codex-hooks.json`, `copilot-hooks.json`, `cursor-hooks.json` (installed by `scripts/cursor-hooks.js`), `qoder-hooks.json`.
- `hooks/band/`: the Claude Code "band" above the prompt and the local board (TS/TSX module registered via `hooks/claude-band.json`), plus the CSV ledger in `~/.config/ponytail/band/` and `ponytail-band-import.js`.

**Host adapters**: `.claude-plugin/`, `.codex-plugin/`, `.devin-plugin/`, `.github/plugin/`, `.qoder-plugin/`, `.kimi-plugin/`, `.grok-plugin/`, root `plugin.json`, `gemini-extension.json`, `.opencode/plugins/ponytail.mjs` (npm entry point), `pi-extension/` (ESM, own tests), `__init__.py` + `plugin.yaml` (Hermes). `docs/agent-portability.md` has the table of which files each host reads. Most adapters have a matching `tests/<host>-plugin.test.js`.

**Commands must exist for every host**: `pi-extension/index.js`'s `registerCommand(...)` list is the canonical command set; `tests/commands.test.js` requires each to also have `commands/<name>.toml` (Claude/Gemini) and `.opencode/command/<name>.md`.

## Release and contribution rules

- The version is declared in `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, `.devin-plugin/plugin.json`, `.github/plugin/plugin.json`, `.qoder-plugin/plugin.json`, `gemini-extension.json` and `package.json`. Bump them together; `check-versions.js` enforces it and, on a tag build, that it equals the tag.
- Changes to anything that alters what the agent is told (`skills/`, `AGENTS.md` and its copies, `.openclaw/skills/`) need a three-arm benchmark (baseline, `main`, the change; 6+ runs per arm) via `benchmarks/agentic/run.py` with `PONYTAIL_PLUGIN_DIR`; see `.github/CONTRIBUTING.md`. New tasks go in `benchmarks/agentic/tasks.py` with `good` and `bad` references. New skills come from the maintainer, not PRs.
- Hook, installer, adapter and doc fixes need only `npm test`, `check-rule-copies.js` and `check-versions.js` to pass.
