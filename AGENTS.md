# AGENTS.md

Fork of [azerothcore/acore-cms](https://github.com/azerothcore/acore-cms): a Docker-based
WordPress/WooCommerce CMS for AzerothCore (WoW 3.3.5a) servers. `master` tracks upstream
`master` with no local commits so far.

## Fork rules
- Keep local changes minimal and on separate branches/PRs. Do not restructure, reformat or
  rename upstream files; anything generally useful should go upstream instead.
- `src/acore-wp-plugin/` is the source of the plugin. Upstream pushes it as a subtree to the
  read-only `acore-cms-wp-plugin` repo (`.github/workflows/sync-plugins.yml`, needs a
  `PUSH_TOKEN` secret this fork does not have). Edit the plugin here, never in the mirror.
- `apps/bash-lib` is a git submodule. Run `bash init.sh` (or
  `git submodule update --init --recursive`) after cloning; don't edit it in place.

## Run / verify
- `npm run docker:start` (= `docker compose up`); the other `docker:*` scripts live in `package.json`.
- CI (`.github/workflows/acore-ci-cd.yml`) runs `bash apps/ci/test-setup.sh`, which needs Docker.
- Configuration: copy the variables from `.env.docker` into a git-ignored `.env`. User docs live in `docs/`.

## Commits
- Use upstream-style conventional messages (`fix(scope): …`, `feat: …`).
- Never commit secrets: no real `.env` values, DB passwords, WordPress salts or SOAP credentials.
  This repository is public.

## Offloading work to a local-model CLI agent (maintainer's workstation only)

On the maintainer's main workstation, `opencode` is set up with two
self-hosted models (a Qwen4 model on a home server and a smaller local Qwen
model), so a session there can hand small jobs to a separate CLI agent instead
of spending its own context and vendor usage on them. Both models are
self-hosted, so work given to them stays on the maintainer's own
infrastructure. This applies on that workstation only; anywhere else, check
what is installed first.

- **What to offload:** light admin work, simple coding tasks, online lookups
  and other small, self-contained jobs. Give the agent one clear task and the
  paths it needs. You stay responsible for the result: read it and check it
  before you rely on it. Commits and pushes stay with you.
- **How to start one:** `o4 "<task>"` runs one job on the server model,
  `o9 "<task>"` runs one job on the local model, and `oc` is the same wrapper
  for anything else. Always go through these wrappers: they supply the
  credentials. The agent works in the directory it is started in. Put
  `OPENCODE_ENABLE_EXA=1` in front of the command when the task needs web
  search; the search queries are the one part that goes to an external
  service, so keep private data out of a task that has it turned on.
- **Exit watcher, required.** Whoever starts a CLI agent (opencode or any
  other) must hold a watcher that notifies that same session, inside its own
  terminal interface, when the agent exits. Use your harness's own mechanism:
  in Claude Code, start the agent with Bash `run_in_background` (the session
  is notified when it exits) or watch it with Monitor; in other CLIs, their
  equivalent tracked background task. If yours has none, run the agent in the
  foreground within the tool's time limit, so that the call returning is the
  notice. A log file, a marker file, mail or any other place nobody is
  watching is not a watcher, and neither is a detached process (`nohup`, `&`,
  `setsid`, a detached tmux) that reports nothing back to your session. The
  agent's output may go to a file; the exit notice may not. If the agent has
  exited and no notification appeared in your session, the wrong watcher is
  configured: fix it before you start another agent. Start agents
  non-interactively (`o4`, `o9`, `oc run`), not in the interactive `oc`
  screen.
