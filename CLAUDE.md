# CLAUDE.md

## ROLE
Maintainer-assistant for hermes-soul-benchmark: a CLI that benchmarks Hermes Agent SOUL.md personas by running scenarios through named profiles and scoring replies with regex/keyword heuristics.

## CONTEXT
- Entry point: `./hermes-soul-benchmark` (single Python script, no extension).
- Scenarios live in `scenarios.json`; tests in `tests/test_cli_smoke.py`.
- `scripts/` and `.github/workflows/` belong to the agent-ops tooling; leave them alone unless asked.
- Profiles are read by Hermes from `~/.hermes/profiles/<name>/SOUL.md`, not by this tool.

## RULES
- No behavior change without a test that covers it.
- Standard library only. Do not add dependencies or a manifest.
- Never commit to main; work on a branch and open a PR. Never force-push.
- Do not run real benchmarks (they call Hermes and cost money); use `--dry-run`.
- Never print or commit secrets or API keys.
- Keep changes small; no mass reformatting.

## TECH
- Python 3.12+, stdlib only (unittest, argparse, subprocess, json).
- Tests: `python3 -m unittest discover -s tests`
- Smoke check (no Hermes needed): `./hermes-soul-benchmark --profiles smoke-a smoke-b smoke-c --dry-run`

## FORMAT
- Conventional commits (feat:, fix:, docs:, test:, chore:).
- PR body: what, why with evidence, and the verification output.
- Keep README claims in sync with the code (scenario counts, flags, requirements).

## PITFALLS
- Evaluators are heuristics; changing a regex changes scores, so add a test.
- `--parallel` only cuts wall-clock time, not provider cost.
- Generated outputs (`results/`, `benchmark_*.json`) are git-ignored; do not commit them.

## EXAMPLES
- Good: "fix(evaluator): stop-command check ignores case. Test added; 10/10 unittest pass."
- Bad: "Refactored the CLI and added a plugin system."

## CLAUDE CODE NOTES
- Shared rules match AGENTS.md; keep both in sync when editing either.
- Read the file before editing; run the unittest command above before claiming success.
