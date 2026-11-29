# Contributing to FastAPI + Redis

Thanks for helping improve `syncbay-template-fastapi-redis`. This guide covers the local setup, the test
suites, the commit style and what a pull request needs.

- **Questions:** ask in [Discussions Q&A](https://github.com/MSNS-DEV/syncbay-template-fastapi-redis/discussions/categories/q-a).
- **Bugs and ideas:** [open an issue](https://github.com/MSNS-DEV/syncbay-template-fastapi-redis/issues/new/choose). Issues labelled
  [good first issue](https://github.com/MSNS-DEV/syncbay-template-fastapi-redis/labels/good%20first%20issue) are small and well described.
- **Security problems:** never in public. See [SECURITY.md](SECURITY.md).
- Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).

Before you start on a larger change, open an issue or a discussion first, so that we can agree on the
approach. Templates stay small on purpose.

## Development setup

### With Docker

```bash
docker compose up
```

Open <http://localhost:15100>. Migrations run when the app starts. The README's
[Quick start](README.md#quick-start) lists the demo data, logins and host ports.

### Without Docker

You need Python 3.12, [uv](https://docs.astral.sh/uv/), PostgreSQL 16 and Redis 7.

```bash
uv sync                                   # creates .venv with app + dev dependencies
cp .env.example .env                      # then edit DATABASE_URL / REDIS_URL
set -a && . ./.env && set +a
uv run alembic upgrade head               # create the schema
uv run uvicorn app.main:app --reload --port 8000
```

Set `COOKIE_SECURE=false` if you serve the UI over plain HTTP on a host other than `localhost`.

## Running the tests

```bash
uv run ruff check . && uv run ruff format --check .   # lint + format
uv run mypy                                            # strict type check
uv run pytest tests/unit                               # unit tests, no services needed

# API tests run the app in-process against the compose Postgres and Redis:
docker compose -f compose.yaml -f compose.test.yaml up -d --wait
uv run pytest tests/api

# Playwright end-to-end tests against the running stack on :15100
cd e2e && npm ci && npx playwright install chromium && npm test
```

The end-to-end suite covers health, register → create → search → edit → delete, validation errors, dark mode and the `429` after the auth rate limit is exceeded. It also refreshes the screenshots in `docs/screenshots/`. CI (`.github/workflows/ci.yml`) runs all of these, plus `docker build` and `pip-audit`.

CI (`.github/workflows/ci.yml`, job `ci`) runs these suites on every push and pull request, and `main`
only accepts changes that pass it.

## Conventions

- **Configuration comes only from environment variables.** Add every new variable to `.env.example`
  (with a comment), to the README's variable table and, if people set it when deploying, to
  `syncbay.json`. A missing required variable must stop the app at start-up with a clear message.
- **Migrations** run at start-up and must be idempotent.
- **Security:** validate every input, use parameterised queries, never log secrets, tokens or
  personal data, and keep the container non-root.
- **Footprint:** keep dependencies few, pinned to exact versions, with the lockfile committed. If you
  change the `Dockerfile` or dependencies, measure again as described in the README's "Measured
  footprint" section and update `docs/metrics.json`.
- **UI:** semantic HTML with labels and visible focus, AA contrast, usable from 360 px wide, and dark
  mode. The end-to-end suite refreshes `docs/screenshots/`; commit them when the UI changes.
- **Docs:** `docs/spec.md` describes the behaviour; update it together with the code. Add user-visible
  changes to `CHANGELOG.md` under `## [Unreleased]`.

## Commit style

Commits follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):
`type(optional scope): summary`, in the imperative mood and at most 72 characters, for example

```text
fix(security): cap request bodies at 256 KiB before parsing
```

Types used in this repository: `feat`, `fix`, `docs`, `test`, `build`, `ci`, `chore`, `refactor` and
`perf`. Security fixes use `fix(security):`. Explain the reason for the change in the body. Mark a
breaking change with `!` after the type and a `BREAKING CHANGE:` footer.

## Pull request checklist

- [ ] `uv run ruff check . && uv run ruff format --check . && uv run mypy` pass.
- [ ] `uv run pytest tests/unit` passes (and the integration/API suite if you touched data access).
- [ ] Schema changes ship as an Alembic migration under `migrations/versions/`.
- [ ] New or changed env vars are in `.env.example`, the README table and `syncbay.json` (if people set them).
- [ ] `docs/spec.md`, the README and `CHANGELOG.md` (`## [Unreleased]`) are up to date.
- [ ] No secrets, tokens or personal data in code, logs, fixtures or screenshots.
- [ ] One topic per pull request, with commits in the style above.

Draft pull requests are welcome if you want early feedback.

## Licence

By contributing, you agree that your contributions are licensed under the [MIT licence](LICENSE)
of this repository.
