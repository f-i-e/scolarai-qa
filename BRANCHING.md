# Repository branches

Which branch is production and which is development, for every repo in this workspace. The same file is kept in every repo.

## Before you push (people and AI agents)

Read this file before every `git push`. A Claude Code hook on the team's machines prints it on each push and blocks the pushes listed below.

1. **Never push directly to a production branch or a dev branch.** Every change goes through a pull request.
2. Start each change on its own branch (`feat/…`, `fix/…`, `docs/…`, `chore/…`), cut from the repo's **dev branch** in the table below.
3. Push that branch and open a pull request **into the dev branch**.
4. Production changes only by a pull request from the dev branch into the production branch. A person opens and merges that one, not an agent.
5. Agents do not merge pull requests unless a person explicitly asks for that merge.
6. No force-pushes to any branch in the table, and no deleting them.
7. If a repo has no rule yet ("not set"), open the pull request into `develop` when it exists, otherwise into the default branch, and say which base you used.

## Branches

| Folder | GitHub repo | Type | Production branch | Dev branch |
|---|---|---|---|---|
| `frontend/` (`scholar-web/`) | `f-i-e/scholar-web` | Frontend | `production` | `main` |
| `core-backend/` | `f-i-e/core-backend` | Backend | `main` | `dev` ⚠️ see below |
| `ai-backend/` (`scolarai-ai-backend/`) | `f-i-e/scolarai-ai-backend` | Backend | `main` | `dev` |
| `admin/` (`admin-dashboard/`) | `f-i-e/admin-dashboard` | Frontend (admin) | not set | not set |
| `scolarai-cms/` (`cms-admin/`) | `f-i-e/scolarai-cms` | CMS | not set | not set |
| `deployment-server/` | `f-i-e/deployment-server` | Infrastructure | not set | not set |
| `revisionpanda_app/` | `f-i-e/revisionpanda_app` | Mobile app | not set | not set |
| `scolarai-qa/` | `f-i-e/scolarai-qa` | QA | not set | not set |

Folder names differ between machines; the GitHub repo is what counts. `arch/` is not a git repository.

## Rules

- **Frontend:** production is `production`, dev is `main`.
- **Backend:** production is `main`, dev is `dev`.
- Feature and fix branches start from the dev branch and are merged back into it by pull request.
- Changes reach production only by merging the dev branch into the production branch.

## Known differences from the rules

These were found on GitHub on 2026-12-08 and still need a decision.

### `core-backend`: there is no `dev` branch on GitHub

- GitHub has `main` and `develop`, but no `dev`. A local-only `dev` branch exists on one machine.
- The deploy setup still uses `develop`:
  - `.github/workflows/deploy.yml` deploys pushes to `develop` to the testing server (`/var/www/scolarai/testing`).
  - `deployment-server` (`ALLOWED_BRANCH=develop`) and `deploy.md` also gate on `develop`.
- To follow the rule, create `dev` from `develop`. Then point `deploy.yml`, `ALLOWED_BRANCH` and `deploy.md` at `dev`, and retire `develop`. Until then, `develop` is the working dev branch: open pull requests into `develop`.

### `ai-backend`: matches the rule

`.github/workflows/ci.yml` builds and deploys on pushes to `dev`.

### `frontend`: matches the rule, with extra branches

- `.github/workflows/deploy-production.yml` deploys pushes to `production`.
- `develop` and `staging` also exist on GitHub. The disabled CI and PR workflows still name them. They are not part of the flow above.

### Other repos: no rule given yet

| Repo | Branches on GitHub |
|---|---|
| `admin-dashboard` | `main` only |
| `scolarai-cms` | `main`, `develop` |
| `deployment-server` | `master` only |
| `revisionpanda_app` | `main` (+ feature branches) |
| `scolarai-qa` | `main` only |

Until a rule is set, treat every branch in this table as protected: work on a feature branch and open a pull request.
