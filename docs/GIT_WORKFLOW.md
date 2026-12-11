# Git Workflow: How This Project Is Shipped

Working like a real team, even alone, shows interviewers you know professional practice.

## The loop for every piece of work
```cmd
git checkout main
git pull
git checkout -b feat/generator
:: ...write code, test...
git add .
git commit -m "feat(generator): add orders and order_items with regional formats"
git push -u origin feat/generator
```
Then on GitHub: **Compare & pull request** → write what/why/how tested → **Merge** → delete branch.
Back locally:
```cmd
git checkout main
git pull
```

## Branch names
| Prefix | Use for |
|---|---|
| `feat/` | new functionality |
| `fix/` | bug fixes |
| `docs/` | documentation only |
| `chore/` | setup, tooling, cleanup |

## Commit messages (Conventional Commits)
`type(scope): short summary`, e.g.
- `feat(silver): dedupe orders on order_id keeping latest updated_at`
- `fix(billing): prevent duplicate invoices on retry`
- `docs(design): add capacity estimation`

Small commits with clear messages = readable history.

## Pull request template (paste into each PR)
```
## What
## Why
## How I tested
## Edge cases handled
## Screenshots / numbers
```

## Releases
After each phase is merged:
```cmd
git tag v0.4 -m "Batch ingestion: bronze and silver"
git push origin v0.4
```
Then on GitHub: **Releases → Draft a new release → choose tag** → short notes.

## Never commit
- `.venv/`, `__pycache__/`, data files (`*.parquet`, `*.csv` outputs)
- Secrets: `.env`, passwords, keys. Commit `.env.example` with fake values instead.

## CI (GitHub Actions, free)
`.github/workflows/ci.yml` runs on every push and PR:
- `ruff` (code style / lint)
- `pytest` (unit tests)
- later: `dbt parse` (dbt project is valid)

A green check on every PR = a strong signal in your portfolio.
