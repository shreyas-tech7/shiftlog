# Runbook

gatedcrew is a command-line tool. There is no server, no database and no hosted app.
Everything below runs on your own machine.

## Start

```bash
./init.sh
source .venv/bin/activate
gatedcrew init examples/tiny-calc.md --work /tmp/calc
gatedcrew run --work /tmp/calc --worker "gatedcrew fake-worker --script $PWD/examples/tiny-calc-script.json"
```

A run goes until every feature passes, a budget runs out or a gate fires.

## Stop

- Press Ctrl+C. The worker runs in its own process group with a timeout.
- The next `gatedcrew run` on the same work folder throws the half session away. It resets to the last good commit and logs a `recovered` line.
- To end a run that waits on a gate, run `gatedcrew reject --work DIR`.

## Deploy

There is nothing to deploy. People install it from the repo with `./init.sh` or `pip install -e .`.
Publishing to PyPI is an owner step in docs/HUMAN_STEPS.md.

## Roll back

- The tool: check out the commit you want and run `./init.sh` again.
- A merged change on `main`: revert the merge commit with `git revert -m 1 <merge sha>` and open a PR.
- A work repo: gatedcrew already resets a failed session to the last good commit. Do not reset it by hand while a run is in progress.

## Check health

- `./init.sh` must end with `init.sh: all checks passed`.
- `.venv/bin/gatedcrew readme --check` must say the README and docs/index.html match the result files.
- `gatedcrew status --work DIR` shows the run state.
- `gatedcrew verify --work DIR` checks the audit log hash chain. It prints `OK` or `TAMPERED`.

## Rotate a key (owner steps)

gatedcrew itself needs no key. Only a real agent worker uses one, for example `ANTHROPIC_API_KEY` for Claude Code.

1. Create a new key in the provider console.
2. Put it where the worker reads it (your shell profile or a git ignored `.env`). Never commit it.
3. Delete the old key in the provider console.
4. Run one short session to confirm the worker still starts.

## Common errors

| Error | What it means | Fix |
| --- | --- | --- |
| `nothing to approve: the run is READY` | No gate is waiting. | Run `gatedcrew status --work DIR` first. |
| `the spec needs a '# name' line` | The spec file has no title line. | Add `# name` at the top of the spec. |
| `unknown key ...` or `must be a whole number` | policy.toml has a typo or a wrong type. | Compare with `src/gatedcrew/default_policy.toml`. |
| `... is not empty` on `init` | The work folder already has files. | Pick a new folder. |
| `TAMPERED` from `verify` | The audit log or state changed outside gatedcrew. | Treat the run as untrusted. Start a new work folder. |
| `readme --check` fails in CI | README tables do not match `results/*.json`. | Run `.venv/bin/gatedcrew readme` and commit the result. |
| `ruff format --check` fails | Code is not formatted. | Run `.venv/bin/ruff format src tests scripts`. |
