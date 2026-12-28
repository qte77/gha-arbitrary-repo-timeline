# qte77/gha-rxiv-paper-eval — Timeline

<!-- activity-svg-embed -->
![activity](../../assets/qte77/gha-rxiv-paper-eval-activity.svg)
<!-- open-section-start -->
## Open

- [ISSUE #111] Extraction: 31 % of replies fail to parse on llama-3.3-70b (W45); consider JSON mode or a retry (2026-11-17) [open]
- [ISSUE #76] Sparse biorxiv feed weeks → self-test is low-signal (W24 had 1 row, 0 relevant) (2026-06-27) [open]
- [ISSUE #70] docs: adopt README doc-structure canon (2026-06-21) [open]
- [ISSUE #63] fix(eval): keyword pre-filter drops short acronyms (AMP, LLM, RNA) (2026-05-25) [open]
- [ISSUE #59] feat(workflow): quota-resilience fallback when primary provider hits rate limit (2026-05-25) [open]
- [ISSUE #58] refactor(classifiers): single OpenAIModelSpecClassifier + SDK-backed Anthropic (2026-05-25) [open]
- [ISSUE #55] feat: publish as GitHub Actions Marketplace composite action (2026-05-23) [open]
- [ISSUE #14] Self-test: weekly smoke results (2026-05-11) [open]
<!-- open-section-end -->

## History

<details><summary>2026-12-28</summary>

- [PR #149] fix(make): stop recipes on the first failing command (.SHELLFLAGS := -ec) (2026-12-27) [closed]

</details>

<details><summary>2026-12-21</summary>

- [PR #148] chore(deps): bump the actions-version-updates group with 5 updates (2026-12-18) [closed]
- [PR #147] ci: monthly grouped Dependabot PRs (2026-12-18) [closed]
- [PR #146] chore(deps-dev): bump the uv-version-updates group with 2 updates (2026-12-17) [closed]
- [PR #145] chore(deps): bump the actions-version-updates group with 2 updates (2026-12-17) [closed]

</details>

<details><summary>2026-12-14</summary>

- [PR #144] feat(release): v0.8.1 (2026-12-12) [closed]
- [PR #143] fix(deps): install bump-my-version on Python 3.11+ only so wcmatch can take its security fix (2026-12-12) [closed]
- [PR #142] chore(deps): bump bracex from 2.6 to 3.0 in the uv-security-updates group across 1 directory (2026-12-11) [closed]
- [PR #141] chore(deps): bump the actions-version-updates group across 1 directory with 3 updates (2026-12-10) [closed]
- [PR #135] chore(deps-dev): bump bump-my-version from 1.8.1 to 1.8.7 in the uv-version-updates group across 1 directory (2026-12-03) [closed]
- [PR #134] chore(deps): bump the actions-version-updates group with 2 updates (2026-12-03) [closed]
- [PR #131] chore(deps): bump httpx2 from 2.10.0 to 2.12.0 in the uv-security-updates group across 1 directory (2026-11-29) [closed]

</details>

<details><summary>2026-12-07</summary>

- [ISSUE #136] arxiv CSV: accept the renamed producer headers (Date, DOI, Category) alongside the legacy ones (2026-12-04) [closed]
- [PR #140] feat(release): v0.8.0 (2026-12-06) [closed]
- [PR #139] feat(extract): opt-in JSON mode for the extraction call (2026-12-05) [closed]
- [PR #138] feat(extract): opt-in JSON mode for the extraction call (2026-12-04) [closed]
- [PR #137] feat(arxiv): accept renamed producer CSV headers (Date, DOI, Category) (2026-12-04) [closed]
- [PR #133] ci: move the decide.py checkout of qte77/.github to v0.1.3 (2026-11-30) [closed]

</details>

<details><summary>2026-11-30</summary>

- [ISSUE #79] chore(ci): adopt qte77/.github reusable release workflows (2026-06-28) [closed]
- [PR #132] ci: re-pin qte77/.github reusable workflows to v0.1.3 (2026-11-29) [closed]
- [PR #130] ci(release): call the qte77/.github bump-version reusable (#79) (2026-11-26) [closed]
- [PR #129] chore(deps): bump the uv-security-updates group across 1 directory with 3 updates (2026-11-26) [closed]
- [PR #128] chore(deps): bump the uv-version-updates group across 1 directory with 2 updates (2026-11-26) [closed]
- [PR #127] chore(deps): bump the actions-version-updates group with 5 updates (2026-11-26) [closed]
- [PR #126] chore: license under Apache-2.0 (2026-11-24) [closed]
- [PR #125] fix(eval): skip the in-progress ISO week stub in week auto-discovery (2026-11-24) [closed]

</details>

<details><summary>2026-11-23</summary>

- [ISSUE #72] fix(dedup): key dedup on paper IDs / raw feed, not LLM-generated summaries (2026-06-22) [closed]
- [ISSUE #71] fix(triage): key triage branch on week/run-id, not date, to avoid same-day collisions (2026-06-22) [closed]
- [PR #124] feat(release): v0.7.1 (2026-11-22) [closed]
- [PR #123] feat(release): v0.7.1 (2026-11-22) [closed]
- [PR #122] fix(extract): a failed retry call still counts as a parse failure (2026-11-22) [closed]
- [PR #121] feat(release): v0.7.0 (2026-11-22) [closed]
- [PR #120] feat(release): v0.7.0 (2026-11-22) [closed]
- [PR #119] feat(extract): retry an unparseable extraction reply once; report the parse-failure yield (2026-11-22) [closed]
- [PR #118] chore(claude): set Claude Code output and autocompact env (2026-11-22) [closed]
- [PR #117] ci(eval): check out qte77/.github at the v0.1.2 release commit (2026-11-21) [closed]
- [PR #116] ci(release): pin release workflows to qte77/.github v0.1.1 in tag form (2026-11-21) [closed]
- [PR #115] chore(deps-dev): bump complexipy from 8.3.0 to 9.0.0 (2026-11-19) [closed]
- [PR #114] chore(deps-dev): bump ruff from 0.17.4 to 0.17.5 in the uv-version-updates group (2026-11-19) [closed]
- [PR #113] chore(deps): bump qte77/.github/.github/workflows/publish-release.yml from a32769a925e4d056b5d389ad727f7831973f7161 to 5ab0cecea3fee43a9c8f5858f7970a088313115e (2026-11-19) [closed]
- [PR #112] chore(deps): bump qte77/.github/.github/workflows/tag-release.yml from a32769a925e4d056b5d389ad727f7831973f7161 to 5ab0cecea3fee43a9c8f5858f7970a088313115e (2026-11-19) [closed]

</details>

<details><summary>2026-11-16</summary>

- [PR #110] feat(release): v0.6.1 (2026-11-15) [closed]
- [PR #109] fix(eval): parse fenced JSON extraction replies; log parse failures (2026-11-14) [closed]
- [PR #108] ci(release): re-pin qte77/.github release workflows to main a32769a (2026-11-13) [closed]
- [PR #107] ci: add a CodeQL workflow (python, actions) (2026-11-13) [closed]
- [PR #106] chore(deps-dev): bump complexipy from 5.4.1 to 8.3.0 (2026-11-12) [closed]
- [PR #105] chore(deps): bump the uv-version-updates group with 5 updates (2026-11-12) [closed]
- [PR #104] chore(deps): bump astral-sh/setup-uv from 8.1.0 to 10.3.3 (2026-11-12) [closed]
- [PR #103] chore(deps): bump actions/setup-python from 6.2.0 to 7.1.0 (2026-11-12) [closed]
- [PR #102] chore(deps): bump actions/download-artifact from 7.0.0 to 8.0.2 (2026-11-12) [closed]
- [PR #101] chore(deps): bump actions/checkout from 6.0.2 to 7.0.1 (2026-11-12) [closed]
- [PR #100] chore(deps): bump actions/upload-artifact from 7.0.1 to 7.0.2 in the actions-version-updates group (2026-11-12) [closed]
- [PR #99] ci(dependabot): add grouped github-actions and uv updates (2026-11-12) [closed]
- [PR #98] docs(readme): link the estate decision-model conventions (2026-11-12) [closed]
- [PR #97] feat(release): v0.6.0 (2026-11-11) [closed]
- [PR #96] Route relevance through decide() with chat fallback (2026-11-11) [closed]

</details>

<details><summary>2026-11-10</summary>

- [ISSUE #80] eval-papers.yaml v0.4.0 passes --max-llm-calls unconditionally — older eval_ref pins exit 2 (workflow/script pin-skew) (2026-07-23) [closed]
- [ISSUE #64] refactor(inputs): rename relevance_prompt → relevance_prompt_template (2026-05-25) [closed]
- [PR #95] ci(release): call qte77/.github reusable tag + publish workflows (2026-10-28) [closed]
- [PR #94] fix(workflow): only pass --max-llm-calls when non-zero (2026-10-28) [closed]
- [PR #93] refactor(inputs): rename relevance_prompt to relevance_prompt_template (2026-10-28) [closed]
- [PR #91] ci(release): call qte77/.github reusable tag + publish workflows (2026-10-24) [closed]
- [PR #90] docs(readme): adopt the README doc-structure canon (2026-10-24) [closed]
- [PR #89] fix(workflow): only pass --max-llm-calls when non-zero (2026-10-24) [closed]
- [PR #88] refactor(inputs): rename relevance_prompt to relevance_prompt_template (2026-10-24) [closed]

</details>
