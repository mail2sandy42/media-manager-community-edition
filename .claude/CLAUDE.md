# Rules for every 99technest project

- **GitHub Actions start by hand, never by themselves** (set 2026-11-19; the owner: "All github actions must be a
  manual trigger. Nothing should be automatic."). Every workflow in `.github/workflows/` has `workflow_dispatch`
  alone: never add a `push`, `pull_request`, `schedule` or other automatic trigger. The owner starts runs when they
  want them: never start one yourself unless the owner asks for that run.
