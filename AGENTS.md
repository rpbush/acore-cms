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
