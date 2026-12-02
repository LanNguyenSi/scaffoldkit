# ScaffoldKit

AI-aided project scaffolding from declarative blueprints.

[![CI](https://github.com/LanNguyenSi/scaffoldkit/actions/workflows/ci.yml/badge.svg)](https://github.com/LanNguyenSi/scaffoldkit/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## Overview

Every new project starts with the same chores: lay out the source tree, write the docs and ADR stubs, add the ways-of-working notes, and give coding agents some context to work from. Done by hand or by copying an old project, the result drifts from project to project. ScaffoldKit is for teams, and for tools that start projects for them, who want those skeletons to come from one reviewed source instead.

You pick a blueprint (a folder with a `blueprint.yaml` and Jinja2 templates) and answer its questions, interactively or with `--var` flags. ScaffoldKit resolves the blueprint, prunes inactive variables and validates the rest, then creates directories, renders templates and copies static files into the target directory. See [docs/architecture.md](docs/architecture.md) for the full pipeline and module map. It is the scaffolding engine behind [project-forge](https://github.com/LanNguyenSi/project-forge) and consumes the `scaffoldkit-input.json` export from [agent-planforge](https://github.com/LanNguyenSi/agent-planforge), so blueprints written here flow straight into both downstream tools.

## Key features

- Declarative blueprints: a `blueprint.yaml` plus Jinja2 templates; adding a stack is adding a folder, not editing the engine.
- 12 shipped blueprints spanning CLI tools, backend APIs (FastAPI, Express, Django REST, Spring Boot, Symfony), and frontends (Next.js, static sites, SaaS dashboards). Run `scaffoldkit list` to see all of them.
- Interactive TUI, or fully non-interactive generation via `--var`, `--non-interactive` and `--target` for scripting.
- `from-planforge` consumes an agent-planforge export directly, mapping its suggested variables onto the blueprint contract.
- AI-context output: blueprints ship an architecture doc and an ADR seed, and by default agent context files (`AI_CONTEXT.md` or an `.ai/` tree) for downstream Claude Code or Cursor sessions.
- Install via a one-line script, Docker, or pipx; Docker needs no Python on the host.
- Path-containment guard rejects generated paths that would escape the target directory.

## Quick start

Prerequisites: git, bash and curl (`./install.sh` installs `uv`, which provides Python 3.11+), or Docker for `./install.sh --docker`. The pipx and manual install paths need Python 3.11+.

```bash
git clone https://github.com/LanNguyenSi/scaffoldkit.git
cd scaffoldkit
./install.sh

# generate a CLI tool skeleton from the cli-tool blueprint
scaffoldkit new cli-tool \
  --target ./hello-cli \
  --non-interactive --yes \
  --var project_name=hello-cli \
  --var display_name="Hello CLI" \
  --var description="A demo CLI"
```

Generation prints every file and directory it created; for `cli-tool` that includes `AI_CONTEXT.md` and a `docs/` set with an architecture doc and an ADR seed.

Don't want Python on your host? Use `./install.sh --docker` instead. See [docs/cli.md](docs/cli.md#installation) for every install path.

## Usage

```bash
scaffoldkit new saas-dashboard --target ./my-project
```

Omit the blueprint name for the interactive picker, or add `--dry-run` to preview without writing. Full flag reference, the `from-planforge` and `init-blueprint` commands, and the Docker wrapper are in [docs/cli.md](docs/cli.md).

## Documentation

| If you want to... | Read |
|------|------|
| See every shipped blueprint, where its variables are declared, and the YAML/Jinja format | [docs/blueprints.md](docs/blueprints.md) |
| Pipe an agent-planforge export into `scaffoldkit from-planforge` | [docs/planforge-integration.md](docs/planforge-integration.md) |
| Understand how generation works (loader, renderer, filesystem) | [docs/architecture.md](docs/architecture.md) |
| Full CLI reference (`new`, `from-planforge`, `init-blueprint`, `list`) | [docs/cli.md](docs/cli.md) |

## Development

```bash
make dev              # create .venv with dev deps
source .venv/bin/activate
make check            # run lint + typecheck + test
```

CI runs ruff lint and format checks, shellcheck on `scripts/*.sh`, mypy strict, pytest on Python 3.11, 3.12 and 3.13 with the coverage floor set in `ci.yml`, and a build and install check on every push and pull request to `master`. Pushes to `master` also open a bump task in agent-planforge; see [docs/planforge-integration.md](docs/planforge-integration.md#notifying-agent-planforge-of-new-commits).

See [CONTRIBUTING.md](CONTRIBUTING.md) for development setup, coding standards, and PR process. Release history lives in [CHANGELOG.md](CHANGELOG.md).

## License

MIT, see [LICENSE](LICENSE).
