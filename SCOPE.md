# Scope

gatedcrew runs a coding agent (the worker) in short sessions inside one work repo.
This file says what the worker and gatedcrew may do, what they must never do, and which steps wait for a human.

## What the worker may do

- Read and edit files in the work repo for the one feature in its task file.
- Run the feature's checks, Python and the read-only git subcommands on the allow list (`status`, `diff`, `log`, `show`, `add` and the others in `[commands] git_allowed`).
- Report its token use and cost to the file named by `$GATEDCREW_USAGE`.

## What the worker must never do

- Commit, reset, check out, push, add remotes or change git config. gatedcrew owns history.
- Use the network (`curl`, `wget`, `ssh`, `pip install` and the like) unless the policy sets `allow_network = true`.
- Change `feature_list.json`, `init.sh`, `.gitignore`, `.github/**` or any other path in `[paths] forbidden`.
- Change gatedcrew's state, the audit log, the shim log, git hooks or refs.

## What gatedcrew does on its own

- Commits a session that passes its checks and the separate evaluator.
- Reverts a session that fails, times out or breaks a rule. A revert is `git reset --hard` plus `git clean -fdx` inside the work repo only.
- Stops the run when a budget (sessions, tokens, wall time) runs out.

## Steps that need a human yes

- Every gate: `forbidden_command`, `network`, `forbidden_path`, `tamper`, `evaluator_disagrees` and `failed_twice`. The run stops, writes `PENDING_APPROVAL.md` and waits for `gatedcrew approve` or `gatedcrew reject`.
- Raising a budget. A spent budget ends the run. A human edits the policy and starts a new run.
- The first run with a real agent as the worker (docs/HUMAN_STEPS.md). The agent needs its own key, which the owner adds.

## Limits

gatedcrew logs and gates. It is not a sandbox. Run a real worker as a user that cannot read your keys or push to your remotes. See docs/SAFETY.md.
