# Dashboards

Grafana dashboards for the Shikanime fleet, sourced by the Grafana operator
from this repository.

**Language:** JSON (Grafana dashboard model)

## Structure

- `dashboards/<name>.json` — one dashboard per topic
- `flake.nix` — devlib devenv shell

## Layout

Single dashboard per topic at `dashboards/<name>.json`; nest under
`dashboards/<topic>/` only when a topic needs multiple dashboards. Files are
raw Grafana JSON, importable via the Grafana UI as-is.

## Conventions

- `uid`: kebab-case, stable across edits (URLs reference it)
- `tags`: include `shikanime` plus topic-specific tags
- `editable: true`, `graphTooltip: 1`, `refresh: 1m`, last 24 hours
- Datasource via a `datasource` template variable, never a hardcoded uid
- Consumers pin a release tag in the `GrafanaDashboard` CR `spec.url`; bump the
  tag in [manifests](https://github.com/shikanime-labs/manifests) on release

## Dashboard Layout

Every dashboard follows the same layout, so that a reader knows where to look:

- First row is `Summary`: stat tiles only, coloured by threshold, 4 units high.
  A tile that counts problems reads `None` at zero
- Topic rows follow, from what users notice to what causes it; rows of process
  or runtime detail come last and start collapsed
- Charts are 8 units high; full-width tables, bar gauges and logs are 10. Each
  line of panels fills the 24 columns. A one-line on/off timeline is 4. The main
  table of a dashboard is as high as its rows need, with problems sorted first
- Titles and descriptions use plain words. The description says what to do when
  the value is bad
- Titles are sentence case and name the statistic after the measure, as in
  `Duration p95`
- Time series draw thin linear lines, or steps for counts of whole things, with
  a table legend of last, mean and max
- Merge dashboards that describe one topic, and add a variable to tell its parts
  apart. Show a metric on one dashboard only
- Leave out panels whose metric the fleet doesn't export

The links are the same on every dashboard, in this order:

- `Dashboards`: dropdown of the `shikanime` tag, keeping the time range
- `Cluster`: dropdown of the `vm-k8s-stack` tag, keeping the time range
- Databases: the dashboards tagged `cloudnativepg`, shown once one is installed
- `Docs`, `Manifests` and `Source`: open in a new tab

## Commit Style

- Plain-text capitalized title, no conventional-commit prefix
- Body with labels: `Design:`, `Related:`, `Closes #`
- Keep Markdown lines wrapped at 80 columns and run `nix fmt` before shipping
- Bot PRs: the reviewer takes the lead — the bot author never acts on
  review comments, so apply the verdict at review time (merge clean PRs,
  fix or close broken ones) instead of commenting and waiting.

## Stack Workflow

- Install the official GitHub extension once: `gh extension install github/gh-stack`
  (requires GitHub CLI ≥ 2.0; `gh stack` is in public preview and may change).
- Keep one logical change per PR; split large work into a stack of PRs.
- Create a stack: `gh stack init`, then `gh stack add` for each new branch, and
  commit on the active branch. `gh stack view` lists the stack.
- Submit/update: `gh stack submit` (add `--open` to open PRs, `--auto` to skip
  prompts). Resubmit after each change to refresh titles, bodies, and branches.
- Pull down an existing stack: `gh stack checkout <PR_NUMBER>` (also accepts a
  stack number, PR URL, or branch name).
- Rebase onto updated trunk: `gh stack rebase` (cascading), then `gh stack submit`.
- Land a stack: `gh stack merge` (interactive) or
  `gh stack merge <PR_NUMBER> --yes --squash` to merge up to a PR.
- Never `gh pr merge` on a stacked PR — only `gh stack merge` lands stacks.
- Never force-push stack branches; `gh stack` owns the branch pointers.

## Protect `main`

- Require 1 approving review
- Require linear history (no merge commits)
- Require signed commits
- Squash+rebase merge only

## Environment

This repository ships a `.envrc` for direnv. Run `direnv allow` once after
cloning; direnv then loads the Nix flake dev shell automatically on every
directory change (`.envrc` runs
`use flake . --accept-flake-config --no-pure-eval`). Without direnv, enter
the same shell manually with `nix develop`.
