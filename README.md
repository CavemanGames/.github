# CavemanGames/.github

Organization profile of **Cave Man's Development Studio** on GitHub.

| Path | What it is |
|---|---|
| `profile/README.md` | The page shown at [github.com/CavemanGames](https://github.com/CavemanGames) |
| `profile/assets/symbol.svg` | Brand symbol, version B (Brand kit v1.1) |
| `profile/stats.svg`, `profile/languages.svg` | Stats cards, generated (do not edit by hand) |
| `scripts/org-stats.mjs` | Reads every org repository through the GitHub API and writes the two cards |
| `.github/workflows/org-stats.yml` | Runs the script every Monday, on demand and when the script changes |
| `.github/workflows/main-source-branch.yml` | Required on every PR into `main` by the organization ruleset: checks where the PR comes from and that the repository syncs staging |
| `.github/workflows/sync-staging.yml` | Shared workflow: on `main`, merges `main` into `staging` when their contents differ (after a hotfix); on `staging`, deletes the work branches that push merged in |
| `workflow-templates/sync-staging.yml` | The caller every repository adds, offered in each repository's Actions tab |

## Branch flow (every repository)

1. Work branches merge into `staging` without a pull request, after the CI suite runs locally.
2. Only `main` takes pull requests, from `staging` or `hotfix/*`. CI runs on GitHub for that PR.
3. A hotfix goes from `hotfix/*` straight to `main`, so `staging` would still carry the bug.
   After every change on `main`, the repository's `sync-staging.yml` calls the shared workflow
   here, which merges `main` into `staging` only when their contents differ. After a PR from
   `staging` they are the same, so nothing happens.
4. Merge a work branch into `staging` with `git merge --no-ff`. On that push, the same
   `sync-staging.yml` deletes the branch on GitHub. It deletes only a branch whose tip is the
   merged-in side of a merge commit that push brought, so a branch just created from `staging`,
   one with commits added after its merge, or a fast-forward merge are left alone. A protected
   branch is not deleted (the run shows a warning). Branches that come in by PR (`hotfix/*`)
   are deleted by GitHub itself (setting below).

The organization ruleset on `main` runs `main-source-branch.yml` on every PR and fails it when
the source branch is not `staging` or `hotfix/*`, or when the repository has no
`.github/workflows/sync-staging.yml`. To add that file to a new repository: **Actions > New
workflow > Sync staging after main** (from `workflow-templates/`), with no changes.

### Settings for a new repository

Without these, `sync-staging` ends in **Startup failure** (the shared workflow uses
`actions/checkout@v4`, a tag, not a commit SHA) or the PR into `main` stays blocked.

**Settings > Actions > General**

- Actions permissions: **Allow all actions and reusable workflows**.
- **Require actions to be pinned to a full-length commit SHA**: off.
- Workflow permissions: **Read and write permissions**.

**Settings > General > Pull Requests**

- **Allow merge commits**: on. **Allow squash merging** and **Allow rebase merging**: off. A
  squash or rebase puts `staging`'s work on `main` as new commits, so `staging` no longer
  contains `main`'s history and its next PR into `main` conflicts; `sync-staging` does not catch
  it, because the content is the same. The rulesets allow only merge, but an admin with bypass
  can still squash while the repository offers it; turning it off here removes the option for
  everyone. (Happened in `glicokids`: PR #51 was squashed and PR #52 conflicted.)
- **Automatically delete head branches**: on.
- GitHub has no organization-wide switch for these. To set them in every repository at once,
  run with your own `gh` login:
  `gh repo list CavemanGames --no-archived --limit 200 --json nameWithOwner -q '.[].nameWithOwner' | xargs -I{} gh api -X PATCH repos/{} -F allow_merge_commit=true -F allow_squash_merge=false -F allow_rebase_merge=false -F delete_branch_on_merge=true --silent`.
  `staging` is not deleted after its PR into `main`, because the rulesets protect it from
  deletion.

**Settings > Rules > Rulesets** (repository rulesets, on top of the organization ones)

- Quality gate on `main` only, never on `staging`: pull request with 0 approvals, merge method
  **Merge** only, required checks = the repository's CI jobs (for example `Unit Tests (JUnit)`
  and `Build Debug APK`). Do not list a check whose workflow no longer exists: the PR then waits
  for it forever.
- `staging` takes no pull request rule: the `sync-staging` bot pushes to it. Protect it only
  against deletion and force-push.

## Stats cards

- Private repositories only add to totals: no names, descriptions or per-repository numbers are
  ever written or logged.
- Forks and this `.github` repository are not counted.
- To count private repositories, add the `ORG_STATS_TOKEN` secret: a fine-grained token owned by
  the CavemanGames organization, repository access **All repositories**, permission
  **Metadata: read-only**, nothing else. Source of truth: Doppler (workspace Caveman).
  Without it, the workflow uses the default token and counts public repositories only.
- Run locally: `GITHUB_TOKEN=... node scripts/org-stats.mjs --org CavemanGames`
  (Node 20+, no dependencies).

## Rules

- Public repository: everything here is visible to anyone. No secrets, no client data.
- Text follows the Cave Man's brand voice; client names only from the confirmed list
  (see `CLAUDE.md` in `CavemanGames/cavemans-site`).
- Code, comments, commits and docs in English.
