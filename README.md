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
| `.github/workflows/sync-staging.yml` | Shared workflow that merges `main` into `staging` after a hotfix; also syncs this repository's own `staging` |
| `workflow-templates/sync-staging.yml` | The caller every repository adds, offered in each repository's Actions tab |

## Branch flow (every repository)

1. Work branches merge into `staging` without a pull request, after the CI suite runs locally.
2. Only `main` takes pull requests, from `staging` or `hotfix/*`. CI runs on GitHub for that PR.
3. A hotfix goes from `hotfix/*` straight to `main`, so `staging` would still carry the bug.
   After every change on `main`, the repository's `sync-staging.yml` calls the shared workflow
   here, which merges `main` into `staging` only when `main` has commits `staging` lacks (a
   hotfix). A PR from `staging` adds only a merge commit to `main` and is skipped.

The organization ruleset on `main` runs `main-source-branch.yml` on every PR and fails it when
the source branch is not `staging` or `hotfix/*`, or when the repository has no
`.github/workflows/sync-staging.yml`. To add that file to a new repository: **Actions > New
workflow > Sync staging after main** (from `workflow-templates/`), with no changes.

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
