# qte77/polyforge-orchestrator — Timeline

<!-- activity-svg-embed -->
![activity](../../assets/qte77/polyforge-orchestrator-activity.svg)
<!-- open-section-start -->
## Open

- [ISSUE #142] Review nits deferred from #129, #130, #131 and the realpath fix (2026-12-26) [open]
- [ISSUE #140] merge_check.py: follow-ups from the review (2026-12-22) [open]
- [ISSUE #137] cc-parallel.sh: follow-ups from the result-check review (2026-12-22) [open]
- [ISSUE #121] cc-parallel.sh: follow-ups from the #120 review (hooks, cost total, exit code, old bugs) (2026-11-30) [open]
- [ISSUE #116] Retire per-repo devcontainers: the polyforge host runs `make setup` in each repo (2026-11-30) [open]
- [ISSUE #106] Multi-session steering: closed session hierarchy, inbound settings per role, merge-gate script (2026-11-13) [open]
- [ISSUE #104] Actions-policy script: report tag-pinned uses: refs and settings drift, apply on request (2026-11-12) [open]
- [ISSUE #94] Port the cloud-session lane scripts (wave, goal, salvage, salvage-pr) into scripts/ (2026-10-29) [open]
- [ISSUE #92] cc-parallel.sh follow-ups after #91: cost field, budget cap, concurrency, ad-hoc permission mode, resume (2026-10-24) [open]
- [ISSUE #88] config: repos.conf and contributions.json disagree; pending tasks lack issue anchors (2026-10-03) [open]
- [ISSUE #71] research: extend WakaTime capture beyond VSCode (shell hooks for agent activity) (2026-05-26) [open]
- [ISSUE #69] orcahand-warmup: contribution sprint (deferred) (2026-05-22) [open]
- [ISSUE #65] design: clarify MEMORY.md role vs AGENT_LEARNINGS.md in compound learning infra (2026-05-02) [open]
- [ISSUE #133] Document business-API credential injection via Codespaces secrets (2026-04-26) [open]
- [ISSUE #132] Wire containerEnv in devcontainer.json to forward GH_PAT and alias GH_TOKEN (2026-04-26) [open]
- [ISSUE #39] chore: migrate license to Apache-2.0 — HybridRAG-eval (2026-04-13) [open]
- [ISSUE #36] docs: document PAT scope requirements for contrib_setup (2026-04-05) [open]
<!-- open-section-end -->

## History

<details><summary>2026-12-28</summary>

- [PR #144] fix(make): stop recipes on the first failing command (.SHELLFLAGS := -ec) (2026-12-26) [closed]
- [PR #143] docs(changelog): record the minimatch 11.0.10 lock bump (2026-12-26) [closed]
- [PR #141] docs(merge-check): document --retry-delay and the exit codes (2026-12-22) [closed]
- [PR #139] feat(merge-check): dry-run merge gate per PR (2026-12-22) [closed]
- [PR #138] feat(cc-parallel): independent result check after each run (2026-12-22) [closed]

</details>

<details><summary>2026-12-21</summary>

- [PR #136] fix(cc-parallel): option handling, result slots, exit cap, bare mode for security presets (2026-12-20) [closed]
- [PR #135] chore(ci): bump the github-actions group with 2 updates (2026-12-18) [closed]
- [PR #134] ci: monthly Dependabot PRs (2026-12-18) [closed]
- [PR #80] chore(devcontainer): add docker-in-docker; drop GH_TOKEN env mapping (2026-07-22) [closed]

</details>

<details><summary>2026-12-14</summary>

- [ISSUE #103] Estate sweep: mark Dependabot alerts already fixed on the default branch (2026-11-12) [closed]
- [PR #131] feat(estate-status): fixed-on-main check for npm package-lock.json (2026-12-11) [closed]
- [PR #130] fix(deps): bump minimatch to 11.0.10 in package-lock (GHSA-3924-r96c-gp9w) (2026-12-10) [closed]
- [PR #129] fix(setup_repos): drop the devcontainer.json fallback (2026-12-10) [closed]
- [PR #128] chore(ci): bump the github-actions group with 2 updates (2026-12-08) [closed]
- [PR #127] docs: least-privilege token setup (2026-12-07) [closed]

</details>

<details><summary>2026-12-07</summary>

- [ISSUE #124] docs: codespaces.md token precedence puts GITHUB_TOKEN above GH_TOKEN; gh documents the reverse (2026-12-03) [closed]
- [ISSUE #118] docs: GH_TOKEN alias described in the docs, but devcontainer.json forwards GH_PAT only (2026-11-30) [closed]
- [PR #126] docs: token precedence matches gh help environment; signing rationale (closes #124) (2026-12-03) [closed]
- [PR #125] docs: containerEnv forwards GH_PAT only; drop the GH_TOKEN alias from the docs (closes #118) (2026-12-03) [closed]
- [PR #123] feat(setup): setup_dotfiles clones DOTFILES_REPO and runs its install.sh (2026-11-30) [closed]
- [PR #122] feat(scripts): read-only Actions policy report, first version (#104) (2026-11-30) [closed]
- [PR #120] feat(cc-parallel): spend cap, job limit and permission passthrough (#92 items 2-5) (2026-11-30) [closed]
- [PR #119] feat(estate-status): mark Dependabot alerts already fixed on the default branch (2026-11-30) [closed]
- [PR #117] feat(setup): run each repo's make setup from setup_repos (#116 step 1) (2026-11-30) [closed]
- [PR #115] chore(deps): bump the npm-deps group with 2 updates (2026-11-30) [closed]
- [PR #114] chore(ci): bump the github-actions group with 2 updates (2026-11-30) [closed]
- [PR #113] ci: add Dependabot version updates for npm and GitHub Actions (2026-11-30) [closed]

</details>

<details><summary>2026-11-30</summary>

- [PR #112] fix(cc-parallel): read the run cost from total_cost_usd (2026-11-25) [closed]

</details>

<details><summary>2026-11-23</summary>

- [ISSUE #61] fix(contrib): actionable error when fork PAT scope insufficient (2026-04-27) [closed]
- [PR #111] docs(contrib): contrib_setup only clones; drop the fork claim (2026-11-22) [closed]
- [PR #110] chore(devcontainer): pin the Node feature to 24 (2026-11-22) [closed]
- [PR #109] chore(claude): set Claude Code output and autocompact env (2026-11-22) [closed]

</details>

<details><summary>2026-11-16</summary>

- [ISSUE #102] Port the estate status sweep into scripts/ (public by default, --scope switch, fail on empty scan) (2026-11-12) [closed]
- [PR #108] fix(security): override minimatch and katex past upstream's stale ranges (2026-11-13) [closed]
- [PR #107] ci: add a CodeQL workflow (python) (2026-11-13) [closed]
- [PR #105] feat(scripts): port the estate status sweep into scripts/ (public by default, --scope switch) (2026-11-12) [closed]
- [PR #101] fix(security): bump markdownlint-cli to unblock the js-yaml Dependabot update (2026-11-11) [closed]

</details>

<details><summary>2026-11-10</summary>

- [PR #90] chore(deps-dev): bump markdown-it from 14.3.0 to 14.3.3 in the npm_and_yarn group across 1 directory (2026-10-23) [closed]
- [ISSUE #89] Migrate to AGENTS.md only — remove CLAUDE.md (qte77/qte77#190) (2026-10-03) [closed]
- [ISSUE #79] Add goal_id to contributions.json plan schema (goal-campaign link) (2026-06-29) [closed]
- [ISSUE #77] docs: adopt README doc-structure canon (2026-06-21) [closed]
- [ISSUE #70] fix(setup_lychee): `tar xz -C ... lychee` likely misses binary inside wrapper dir (2026-05-25) [closed]
- [ISSUE #64] Codespaces: gh-gpgsign fails in agent shells ("No secret key") — follow-up to #48 (2026-04-30) [closed]
- [PR #100] docs(codespaces): replace the unverified signing caveat with the confirmed causes (2026-10-30) [closed]
- [PR #99] docs(changelog): add entries for #70, #77, #79, #89 (2026-10-29) [closed]
- [PR #98] docs: move to AGENTS.md only, remove CLAUDE.md (2026-10-29) [closed]
- [PR #97] feat(schema): add optional goal_id to contributions plan def (2026-10-29) [closed]
- [PR #96] docs(readme): adopt README doc-structure canon (2026-10-29) [closed]
- [PR #95] fix(setup_lychee): install binary from release wrapper dir, drop sudo (2026-10-29) [closed]

</details>
