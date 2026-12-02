# AGENTS.md

Every agent (Claude Code, Cowork, Codex, Hermes) reads this file before it does anything.
Confirm with this first line in your reply: "Read AGENTS.md (version <date>)."

AGENT-RULES START (version 2026-11-30)
These are stand-in rules. The agents-kit installer replaces everything between the
START and END lines with the current shared rules. Do not edit this block by hand.

1. Do not ask questions. If something is not clear, write your assumption and continue.
2. Do not stop until you have a deliverable result.
3. Use free tools and free tiers only. Do not spend money.
4. Skip any step that needs a key, a sign-in or a payment. List it under "Manual steps".
5. Never commit secrets. Keys go in .env (git ignored). List every key in .env.example.
6. Ask before you delete files, rewrite history or change anything you cannot undo.
7. Write the least code that works. Test each step before the next step.
8. Record each real choice (stack, service, data model) in DECISIONS.md.
9. Keep README.md and PROJECT_CONTEXT.md true when setup or commands change.
10. End with a plain recap: what works, what is left, Manual steps.
AGENT-RULES END

## Project notes

Put rules that are only for this project below this line. The installer keeps them.

- Read PROJECT_CONTEXT.md next, then PROGRESS.md, feature_list.json and DECISIONS.md.
- The repo is named `shiftlog`. The package and the command are `gatedcrew`.
- Run `./init.sh` before and after any change. It makes `.venv`, installs, lints, checks links and runs every test offline.
- Never type numbers into README.md or docs/index.html. Run `.venv/bin/gatedcrew readme` to write them from `results/*.json`.
- Never start a real agent as the worker in a build session. Use the fake worker only.
- Every subprocess goes through `gatedcrew.proc.run` with a timeout. A test enforces it.

### Commands

| Job | Command |
| --- | --- |
| Install, lint, test | `./init.sh` |
| Lint only | `.venv/bin/ruff check src tests scripts && .venv/bin/ruff format --check src tests scripts` |
| Tests only | `.venv/bin/python -m pytest` |
| Build a wheel | `uv build` (or `python -m build`) |
| Generated files check | `.venv/bin/gatedcrew readme --check` |
| Run the demo | `gatedcrew init examples/tiny-calc.md --work /tmp/calc`, then `gatedcrew run --work /tmp/calc --worker "gatedcrew fake-worker --script $PWD/examples/tiny-calc-script.json"` |
| Benchmark | `.venv/bin/gatedcrew bench --seed 1 --out /tmp/bench-seed1.json` |

### Folder map

- `src/gatedcrew/`: the package. `machine.py` is the state table, `loop.py` the session loop, `proc.py` the only place that starts a process.
- `tests/`: pytest suite. Runs offline in temp folders.
- `scripts/`: link checker, demo and social preview makers.
- `examples/`: specs, policies and the real-agent worker adapter.
- `bench/specs/`: benchmark specs. `results/`: benchmark result files.
- `docs/`: safety page, walkthrough, demo, hand-off steps. `docs/build/` holds the original build prompt.
- `evals/cases.jsonl`: expected gate behaviour, checked by `tests/test_repo.py`.
