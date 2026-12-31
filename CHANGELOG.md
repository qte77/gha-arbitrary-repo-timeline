<!-- markdownlint-disable MD024 no-duplicate-heading -->

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

**Types of changes**: `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`

## [Unreleased]

### Changed

- `.github/dependabot.yml`: version updates once a month instead of once a week
- Re-pinned the qte77/.github reusable workflows (`bump-version.yml`, `publish-release.yml`, `tag-release.yml`) from v0.1.2 to the v0.1.3 tag commit: the bump stops when the base branch moved after its checkout (qte77/.github#82); Release notes drop a trailing `---` separator (qte77/.github#84)
- `publish-release.yml` restricts its `workflow_run` trigger to push runs from this repository on `main` (the publishing jobs also require the resolve job to succeed) and carries a scoped inline zizmor ignore for `dangerous-triggers` with the reason (the trigger is required: a `GITHUB_TOKEN` tag push never fires `push:` workflows)
- Claude Code `.claude/settings.json` sets `BASH_MAX_OUTPUT_LENGTH` to `15000` and
  `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` to `50` ([env vars](https://code.claude.com/docs/en/env-vars))
- Release workflows (`bump-version`, `tag-release`, `publish-release`) re-pinned to the `qte77/.github` v0.1.2 tag commit in tag form (`@aeef158f…  # v0.1.2`), so Dependabot can follow qte77/.github releases (#335). The called files are unchanged except `bump-version`, which gains the optional `scriv_pin` input (not used here). The workflow test now checks that the three release callers share one pin; `lint-md-links` is left out because it tracks `main`.

---

### Fixed

- `.claude/settings.json` names the plugin marketplace `qte77-claude-code-plugins`, the `name` in
  qte77/claude-code-plugins' `marketplace.json`. The old name `qte77-claude-code-utils` no longer
  resolves on a fresh machine, so its 3 plugins did not install
- `Makefile`: recipes run with `.SHELLFLAGS := -ec`. Under `.ONESHELL` make checked only a recipe's last
  command, so in `setup_dev` a failed `setup_shellcheck` or `setup_shfmt` went unnoticed; now the first
  failing command stops the recipe (qte77/qte77#262)

## [0.2.0] - 2026-11-14

### Added

- `update-timeline.yml` opens a `Timeline update failed` issue when a run fails, or comments on it if it is already open (the workflow's `issues` permission moves from `read` to `write`)
- Themed activity SVG per repo at `assets/<owner>/<repo>-activity.svg`,
  embedded at the top of each timeline MD with `prefers-color-scheme`
  dark-mode and a clickable repo link (#84)
- Event-based activity categories with color-coded legend:
  `pr-opened`/`pr-merged`/`pr-closed`/`issue-opened`/`issue-resolved`/
  `issue-closed`/`commit` (#90)
- `Makefile` with `lint_sh`, `format_sh`, `format_sh_check`, `setup_dev`,
  `setup_shellcheck`, `setup_shfmt`, `test`, `validate`, `help` recipes
  (#75)
- `CONTRIBUTING.md` documenting prerequisites, make targets, and the
  TDD-with-BATS workflow (#75)
- `scripts/render-activity-svg.sh` and `scripts/collect-activity-counts.sh`
  for SVG rendering and per-day event count collection (#84, #90)
- CI now runs `make validate` (lint + format check + test) instead of
  `bats` directly, with cached `~/.local/bin` install of bats /
  shellcheck / shfmt (#88)
- `scripts/collect-issues.sh` and `scripts/collect-prs.sh` accept a
  `--state open` flag that switches to a live, unbounded query (no
  `since` bound) returning only currently-open items, paginated; prep
  step for #86/#87 (#86-prep)
- GitHub issue forms under `.github/ISSUE_TEMPLATE/`: `bug_report.yml`
  (repro fields incl. the exact `with:` block, workflow run URL, and a
  required redaction checkbox for `TOKEN`/contributor data),
  `feature_request.yml` (problem/scope plus a required privacy-review
  dropdown referencing #110), and `config.yml` with
  `blank_issues_enabled: true`
- Cross-repo overview: `assets/overview.svg` heatmap (new
  `scripts/render-overview-svg.sh`) and an auto-generated
  `timelines/README.md` index with open PR/issue counts, last activity
  date and links for each repo (#87)
- Opt-in `INCLUDE_CONTRIBUTOR_TIMING` input: suggestive per-contributor
  timing patterns (modal UTC hour, weekend/off-hours share, active days,
  longest streak) for contributors with ≥ 5 window events, via new
  `scripts/analyze-contributor-timing.sh` (#108)

### Changed

- The four `qte77/.github` reusable workflows (bump-version, tag-release, publish-release, lint-md-links) are re-pinned from `4801217` to `43ad121`. Upstream changes: the bump commit is now created via `createCommitOnBranch`, so GitHub signs it; optional App-token and monorepo inputs; a `tag` output on tag-release; and lint-md-links keeps one failure issue per ref. All new inputs are optional and left at their defaults. A test now checks that all four callers share one pin
- `tag-release.yml`, `bump-version.yml` and `publish-release.yml` re-pinned `43ad121` → `qte77/.github@a32769a` (main, 2026-11-12, qte77/.github#64). Only internal action pins changed upstream between these two commits; inputs/outputs used here are unchanged. `lint-md-links.yml` is untouched by this change
- `update-timeline.yml` builds its snapshot commit with file contents inline in one "Create a tree" request instead of one blob request per changed file (65 for 21 repos), staying well under GitHub's secondary limit of 80 content-creating requests per minute; a final step logs the remaining REST budget
- Timeline MD now has a rolling `## Open` section, rewritten every run
  from the live open-items query, and a collapsed `## History` of
  per-day `<details>` blocks (newest first) for closed items; existing
  date-section files are migrated automatically (#86)

- `Lint MD and Links` workflow pin bumped `5dfff1f` → `55ea1a99`; caller
  permissions add `issues: write` to satisfy the reusable workflow's
  `notify` job permission validation introduced server-side on
  2026-05-02 (#82)
- `update-timeline.yml` `permissions:` adds `issues: read` so the
  GITHUB_TOKEN can read `/issues` (#98)
- `scripts/collect-issues.sh` and `scripts/collect-activity-counts.sh`
  now use `gh api --paginate` on `/issues` to handle PR-heavy repos
  where issues fall past page 1 (#95)
- `README.md` restructured per doc-structure canon: badge order
  License→Version→CI, Version badge recolored to shields.io blue and
  linked to `CHANGELOG.md`; inputs table and pipeline steps moved to
  new `docs/inputs.md` and `docs/pipeline.md` (#164)
- Account mode documented as a discoverable feature: a one-line
  `README.md` "What it does" bullet plus a fuller example in
  `docs/pipeline.md` showing `REPOS: "qte77"` (account-level lifespan
  Gantt chart at `timelines/qte77/_account.md`) mixed with a normal
  `owner/repo` entry in the same comma-separated list (#248)
- `docs/inputs.md` documents the contributor-intelligence privacy
  requirement (host repo must be private/internal, and
  `INCLUDE_CONTRIBUTOR_PROFILE_DETAILS` requires `INCLUDE_CONTRIBUTORS`),
  previously only in code comments and `CONTRIBUTING.md`'s
  right-to-erasure section (#248)

### Fixed

- Malformed `REPOS` entries are skipped with a warning instead of writing stray files: a trailing slash (`qte77/`) used to create `timelines/qte77/.md`, and an entry like `../x` could write outside `timelines/`
- `update-timeline.yml` snapshot PRs no longer pile up unmerged: the workflow queues auto-merge instead of merging straight away (which the ruleset rejected with HTTP 405 before the required `CodeFactor` check reported), and closes any older open `auto-timeline-*` PR it supersedes. Every run also deletes leftover `auto-timeline-*` branches that have no open PR, because `delete_branch_on_merge` does not remove a branch after an auto-merge queued with `GITHUB_TOKEN`. The schedule moves from daily to weekly (Monday 06:00 UTC), with a 14-day lookback (`DAYS: '14'`) so one missed run backfills itself
- `update-timeline.yml` creates its API commit with no author or committer, so GitHub signs it and it passes `required_signatures`; the custom `github-actions[bot]` identity (added for `require_extra_approval_for_unattributed_changes`, which does not apply here) stopped the signing. `CONTRIBUTING.md` and the BATS test follow; the codeql pin test no longer hard-codes one release
- Activity SVG now refreshes every workflow run (was previously gated
  on having new MD items, so the 30-day chart went stale when the
  7-day timeline window was empty) (#95)
- Issue rows and chart bars now appear consistently — root cause was
  the workflow's `permissions:` block omitting `issues: read` (#98);
  the `--paginate` change in #95 was complementary but not the root
  cause
- `docs/inputs.md` had gone stale after #4/#109/#110 landed: added the
  missing `INCLUDE_CONTRIBUTORS` and `INCLUDE_CONTRIBUTOR_PROFILE_DETAILS`
  rows and refreshed the `REPOS` row to mention account mode; all 7 rows
  now verbatim-match `action.yaml`, and a new BATS test
  (`test_infra_files.bats`) guards against it silently going stale again
  (#248)

---

## [0.1.0] - 2026-03-29

---

### Added

- Composite action for generating repo activity timelines
- Timeline output to `projects/` directory with signed commit persistence
- 20 BATS infrastructure tests (TDD red-green)
- Repo scaffold: CodeQL, dependabot, bump-and-release, issue/PR templates
- Scheduled workflow for automatic timeline updates

### Fixed

- Handle empty `TIMELINE_REPOS` input gracefully
- Use temp file for tree entries to avoid argument list overflow in signed commits

### Changed

- Bump `callowayproject/bump-my-version` from 1.2.7 to 1.3.0
- Standardize repo scaffold
- Migrate license from MIT to Apache-2.0
