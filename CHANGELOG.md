# Changelog

All notable changes to ScaffoldKit are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- README overview now opens with the problem ScaffoldKit solves and who it is for; the architecture doc section "Watch and incremental?" is renamed "One-shot generation" and states that existing files are skipped without `--overwrite`.

## [0.4.3] - 2026-10-25

### Changed

- `scripts/notify-planforge.sh` no longer opens an agent-planforge bump task for a push to master that changes only documentation (root-level `*.md`, `docs/`, `LICENSE`, the pull request and issue templates); it logs a notice instead (task fad112cc). Script changes, including comment-only ones, Markdown outside `docs/`, renames out of a non-documentation path and empty pushes still open the task. See `docs/planforge-integration.md`.
- `from-planforge` tells the two fallback cases apart: "Using inferred blueprint ... instead of primary ..." when an inferred blueprint wins while the primary is installed, "Primary blueprint ... is not installed; using fallback ... instead" otherwise (task 63f3322f).
- Planforge import infers `framework=express` for every TypeScript `stack.hint` (service stack, CLI tool, web application), not only the TypeScript service stack.
- `scaffoldkit.__version__` is read from the installed package metadata; a release only bumps `pyproject.toml`.
- The `--non-interactive` help says that the target directory is still prompted for unless `--target` is given, and the missing-token notice of `scripts/notify-planforge.sh` points to `docs/planforge-integration.md`.

## [0.4.2] - 2026-10-04

### Fixed

- Raised the declared dependency floors to non-vulnerable minimums: `jinja2>=3.1.6` (was `>=3.1`) and `pydantic>=2.4.0` (was `>=2.0`), so consumers pinning the lower bound no longer admit versions with published CVEs. Resolved versions on a fresh install are unchanged.

### Changed

- `scripts/notify-planforge.sh` now closes superseded agent-planforge bump tasks through the agent-tasks `creator-abandon` verb (reason: the "Superseded by <sha7>" note) when the bot created them, so at most one bump task stays open. Tasks created by someone else, or a rejected abandon call, keep the annotate-only behaviour with a warning and never fail the workflow. Optional env `PLANFORGE_BOT_AGENT_ID` narrows which tasks the bot attempts to close.
- Blueprint-generated GitHub Actions workflows now use the Node 24-based
  `actions/checkout@v5` and `actions/setup-node@v5` majors.
- CI: `ci.yml` and `release.yml` now pass step values into `run:` scripts through `env:` and shell variables instead of interpolating `${{ }}` expressions into the script text. No behavior change for normal tags and versions.

## [0.4.1] - 2026-06-09

Patch release fixing the generated blueprints: the Next.js templates shipped a version exposed to CVE-2025-66478, and the nextjs-frontend blueprint had test-runner and language-choice rough edges.

### Fixed

- **Next.js bumped off CVE-2025-66478 in the shipped blueprints** (PRs #64, #63). The `saas-dashboard`, `static-site`, `symfony-nextjs`, and `nextjs-fullstack` blueprints generated a `package.json` pinning a vulnerable Next.js; the templates now pin a patched version, so newly scaffolded projects are not born with the CVE. A blueprint-contract audit test guards the pins.
- **`nextjs-frontend` test-runner config is gated per strategy** (PR #65), dropping the orphaned JavaScript-path config that a TypeScript scaffold left behind.
- **`nextjs-fullstack` scaffold output is prettier-clean** (PR #63), so a freshly generated project passes its own formatter.

### Changed

- **Dropped the unsupported JavaScript language choice from the `nextjs-frontend` blueprint** (PR #66); the blueprint is TypeScript-only.

## [0.4.0] - 2026-06-02

### Added

- Runnable starter code for the remaining blueprints, so a generated project opens with a working app and a green smoke test instead of an empty `src/`: `express-api` ([#53](https://github.com/LanNguyenSi/scaffoldkit/pull/53)), `nextjs-frontend` ([#54](https://github.com/LanNguyenSi/scaffoldkit/pull/54)), `nextjs-fullstack` ([#55](https://github.com/LanNguyenSi/scaffoldkit/pull/55)), `static-site` (Astro) ([#56](https://github.com/LanNguyenSi/scaffoldkit/pull/56)), `django-drf` ([#57](https://github.com/LanNguyenSi/scaffoldkit/pull/57)), `springboot-backend` ([#59](https://github.com/LanNguyenSi/scaffoldkit/pull/59)), and the `symfony-nextjs` monorepo ([#60](https://github.com/LanNguyenSi/scaffoldkit/pull/60))
- `express` and `django-rest` runnable starters for the generic `rest-api` blueprint, alongside the existing FastAPI path ([#58](https://github.com/LanNguyenSi/scaffoldkit/pull/58))

### Fixed

- `symfony-backend`: corrected a double-escaped PSR-4 prefix and allow-listed the `symfony/runtime` Composer plugin so a generated project's autoload and bootstrap work, plus a runnable HealthController smoke test ([#52](https://github.com/LanNguyenSi/scaffoldkit/pull/52))
- Wheel build: excluded `blueprints/` from the wheel `packages` selection so they ship only via `force-include`, fixing a latent Hatchling duplicate-path collision ([#52](https://github.com/LanNguyenSi/scaffoldkit/pull/52))
- `springboot-backend`: fixed `application.yml` whitespace corruption and added the Maven wrapper ([#59](https://github.com/LanNguyenSi/scaffoldkit/pull/59))
- `nextjs-frontend`: bumped `next` off the vulnerable 15.2.4 to a patched 15.x release ([#54](https://github.com/LanNguyenSi/scaffoldkit/pull/54))

### Removed

- Removed the `reference-php-app` blueprint, an app-less ops/CI/security shell whose `project/` directory was only a placeholder mount. The runnable `symfony-backend` and `symfony-nextjs` blueprints cover real PHP/Symfony app and monorepo scaffolds ([#61](https://github.com/LanNguyenSi/scaffoldkit/pull/61))

## [0.3.0] - 2026-06-01

### Added

- Minimal runnable starter source for the `rest-api` (FastAPI) and `cli-tool` (Python) blueprints, so a generated repo opens with real, runnable code and a smoke test instead of an empty `src/` ([#48](https://github.com/LanNguyenSi/scaffoldkit/pull/48))
- Minimal runnable FastAPI starter for the `fastapi-backend` blueprint, the planforge remap target for python/FastAPI REST intakes ([#49](https://github.com/LanNguyenSi/scaffoldkit/pull/49))

### Changed

- Unified the `fastapi-backend` blueprint on the `src/` layout (`app/` to `src/`, `app/api/routes/` to `src/routes/`) so its scaffold matches the planner's generated task paths and the thin `rest-api` blueprint ([#50](https://github.com/LanNguyenSi/scaffoldkit/pull/50))

## [0.2.0] - 2026-06-01

### Added

- `scaffoldkit from-planforge --no-ai-context` to suppress blueprint AI-context file emission ([#45](https://github.com/LanNguyenSi/scaffoldkit/pull/45))

### Security

- Contain all generated paths under the target directory, blocking path traversal and absolute-path escapes during generation ([#44](https://github.com/LanNguyenSi/scaffoldkit/pull/44))

### Changed

- Documentation and packaging: README 60s hook restructured into `docs/`, completed open source surface (LICENSE holder, Code of Conduct, security policy, issue templates), and `pyproject.toml` authors set to Lan Nguyen Si ([#41](https://github.com/LanNguyenSi/scaffoldkit/pull/41), [#42](https://github.com/LanNguyenSi/scaffoldkit/pull/42), [#43](https://github.com/LanNguyenSi/scaffoldkit/pull/43))

## [0.1.0] - 2026-04-27

First public release.

### Added

#### CLI

- `scaffoldkit new` interactive TUI: blueprint picker, variable prompts, target-directory prompt, confirmation step, generation summary
- Direct mode: `scaffoldkit new <blueprint> --target ...`
- Non-interactive mode: `--non-interactive` plus repeatable `--var key=value` flags for CI / automation use
- `--yes/-y` flag to skip the confirmation prompt
- `--version/-V` flag (reads `importlib.metadata`, stays in sync with `pyproject.toml`) ([#38](https://github.com/LanNguyenSi/scaffoldkit/pull/38))
- `scaffoldkit list` to enumerate available blueprints
- `scaffoldkit from-planforge` to generate directly from an `agent-planforge` `scaffoldkit-input.json` export, with graceful fallback to candidate blueprints when the primary recommendation is unavailable
- `scaffoldkit init-blueprint` to scaffold a new blueprint folder with starter files
- `--dry-run`, `--overwrite`, `--no-install`, `--blueprints-dir` options on `new`
- Automatic `npm install` after generation when a `package.json` is produced (skippable via `--no-install`)

#### Blueprints

Thirteen production-ready blueprints, each with documentation, AI-context files, tests, and a scripted CI workflow:

- `cli-tool` — Command-line tool skeleton (Python or TypeScript)
- `django-drf` — Django REST Framework backend
- `express-api` — TypeScript REST API with Express, Prisma, PostgreSQL
- `fastapi-backend` — FastAPI backend with layered application structure
- `nextjs-frontend` — Next.js frontend
- `nextjs-fullstack` — Full-stack Next.js with Prisma, PostgreSQL, Tailwind
- `reference-php-app` — Symfony / PHP scaffold with Docker, CI, security tooling
- `rest-api` — Generic REST API skeleton with layered architecture
- `saas-dashboard` — Full-stack SaaS dashboard
- `springboot-backend` — Spring Boot Java backend
- `static-site` — Static documentation/marketing site
- `symfony-backend` — Symfony API backend (DDD/CQRS optional)
- `symfony-nextjs` — Symfony backend + Next.js frontend monorepo

Blueprint authoring contract: declarative `blueprint.yaml` (metadata, variables, file mappings) plus Jinja2 templates and static files. Conditional variables, boolean coercion, choice validation, and per-blueprint runtime bootstraps are supported.

#### Distribution & install

Six install paths are supported, all documented in the README:

- `./install.sh` — bootstraps `uv` and installs to `~/.local/bin`
- `./install.sh --docker` — Docker image + thin wrapper (`scaffoldkit-docker`)
- `make install` / `make install-docker` / `make dev` — Makefile shortcuts
- `pipx install .` — isolated global install
- `python3 -m venv .venv && pip install -e ".[dev]"` — development setup
- `pip install .` — manual

A `Dockerfile` and `docker-compose.yml` are shipped for the Docker path.

#### Engineering

- Comprehensive pytest suite covering models, blueprint loading, validators, renderer, filesystem, generator, CLI, and end-to-end integration
- CI on Python 3.11, 3.12, and 3.13: `ruff check`, `ruff format --check`, `mypy --strict`, pytest, package build
- Strict typing throughout `src/scaffoldkit`

### Fixed

- `--non-interactive` now skips the final confirmation prompt; previously it aborted on missing TTY despite documentation promising CI support ([#36](https://github.com/LanNguyenSi/scaffoldkit/pull/36))
- `pyproject.toml` `[project.urls]` corrected from the non-existent `scaffoldkit/scaffoldkit` org to the real `LanNguyenSi/scaffoldkit` repo. README and CONTRIBUTING `git clone` snippets now use the real URL ([#37](https://github.com/LanNguyenSi/scaffoldkit/pull/37))

### Known limitations

- Blueprints live alongside the source code; no remote blueprint registry yet.
- Single-user local execution; no concurrency guards.
- Blueprint variables are flat (no nested objects).

[Unreleased]: https://github.com/LanNguyenSi/scaffoldkit/compare/v0.4.3...HEAD
[0.4.3]: https://github.com/LanNguyenSi/scaffoldkit/compare/v0.4.2...v0.4.3
[0.4.2]: https://github.com/LanNguyenSi/scaffoldkit/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/LanNguyenSi/scaffoldkit/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/LanNguyenSi/scaffoldkit/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/LanNguyenSi/scaffoldkit/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/LanNguyenSi/scaffoldkit/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/LanNguyenSi/scaffoldkit/releases/tag/v0.1.0
