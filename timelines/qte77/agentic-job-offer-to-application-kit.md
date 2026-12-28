# qte77/agentic-job-offer-to-application-kit — Timeline

<!-- activity-svg-embed -->
![activity](../../assets/qte77/agentic-job-offer-to-application-kit-activity.svg)

<!-- open-section-start -->
## Open

- [ISSUE #575] Pillow 13.0.0: update when 13.1.0 is released (Dependabot alert 55) (2026-12-27) [open]
- [ISSUE #562] refresh: confirm an ad is closed at its source, not only by corpus delisting (2026-12-13) [open]
- [ISSUE #545] feat(trends): aggregate salary bands per role family - DEFERRED (2026-11-30) [open]
- [ISSUE #544] feat(trends): certification demand counts for career pages - DEFERRED (2026-11-30) [open]
- [ISSUE #468] decision pre-filter: follow-ups (shared decide(), per-lane questions, re-validation) (2026-10-28) [open]
- [ISSUE #453] feat(ingest): new ATS adapters — Workday, Haufe/Abacus umantis (2026-10-11) [open]
- [ISSUE #452] feat: interview-prep workflow (new L3 stage) (2026-10-11) [open]
- [ISSUE #451] feat(discovery): add EURES as a no-auth ingest source (2026-10-11) [open]
- [ISSUE #427] feat(discovery): getcargo.ai/jobs adapter for GTM Engineer company-lead discovery (2026-09-03) [open]
- [ISSUE #417] feat: tiered auto-open + browser prefill for application URLs (owner-approved fill-without-submit) (2026-09-01) [open]
- [ISSUE #393] spike: evaluate BAML (typed LLM functions + prompt eval) at the portable-runner milestone (2026-08-23) [open]
- [ISSUE #390] feat: package the job pipeline as a separate 'apply-kit' plugin (follow-up to evidence-guard) (2026-08-23) [open]
- [ISSUE #389] feat: extract an evidence-grounding gate as a standalone 'evidence-guard' plugin (2026-08-23) [open]
- [ISSUE #344] workflow: guard resume against a recomputed delta; document resume semantics (2026-07-22) [open]
- [ISSUE #342] pipeline: automate the Workflow-to-persist hand-off (2026-07-22) [open]
- [ISSUE #331] feat(discovery): phase-2 — HN "Who is hiring?" Algolia API (broader-than-YC) — DEFERRED (2026-07-16) [open]
- [ISSUE #269] feat(trends): optional posted_at backfill series (survivorship-biased historical view) — DEFERRED (2026-07-08) [open]
<!-- open-section-end -->

## History

<details><summary>2026-12-28</summary>

- [ISSUE #368] docs(ADR-0002): scope hand-captured JDs out of source tiering + record their freshness blind spot (2026-08-10) [closed]
- [ISSUE #348] evidence library: stale lane-angle set silently degrades tailor grounding (mlAngle/fdeAngle missing) (2026-07-22) [closed]
- [ISSUE #347] tailor: DESC_CAP=4000 truncates the JD the tailor pass is grounded in (2026-07-22) [closed]
- [PR #580] fix(guards): read every added line in the contact data check (2026-12-27) [closed]
- [PR #579] ci(links): skip badge images in the link check (2026-12-27) [closed]
- [PR #578] docs: use neutral employer labels in plans and notes (2026-12-27) [closed]
- [PR #577] feat(ui): show keyword share of new ads instead of raw counts (2026-12-27) [closed]
- [PR #576] feat(guards): check what gets published and committed (2026-12-27) [closed]
- [PR #574] docs(roadmap): move shipped work out of Next (2026-12-27) [closed]
- [PR #573] feat(sources): keep the job type a feed states (2026-12-26) [closed]
- [PR #572] feat(freelance): private freelancermap reader, off by default (2026-12-26) [closed]
- [PR #571] docs(sources): record five freelance sites in the source tiers (2026-12-26) [closed]
- [PR #570] docs(sources): record five freelance sites in the source tiers (2026-12-25) [closed]
- [PR #569] chore(deps): bump wcmatch from 11.2 to 13.0 (2026-12-22) [closed]

</details>

<details><summary>2026-12-21</summary>

- [ISSUE #54] chore: full L1 org-settings apply (branch protection + broader SHA allowlist) (2026-06-14) [closed]
- [PR #568] chore(deps): bump hypothesis from 6.173.3 to 6.174.1 in the python-deps group (2026-12-18) [closed]
- [PR #567] ci: monthly Dependabot PRs, no checks on branch pushes (2026-12-18) [closed]
- [PR #566] chore(deps): bump the python-deps group with 3 updates (2026-12-17) [closed]
- [PR #565] chore(ci): bump the github-actions group with 6 updates (2026-12-17) [closed]
- [PR #564] chore(claude): keep AGENTS.md as the only agent instruction file (2026-12-16) [closed]
- [PR #563] ci(lint): pin the shared lint-md-links workflow to qte77/.github v0.1.4 (2026-12-15) [closed]

</details>

<details><summary>2026-12-14</summary>

- [PR #561] chore(deps): bump the python-deps group with 3 updates (2026-12-10) [closed]
- [PR #560] chore(ci): bump astral-sh/setup-uv from 10.4.0 to 10.4.2 in the github-actions group (2026-12-10) [closed]
- [PR #559] docs: headless workflow agents read an outside results dir (tested) (2026-12-07) [closed]
- [PR #558] fix(agents): jd-reader ignores requests relayed mid-run (2026-12-07) [closed]

</details>

<details><summary>2026-12-07</summary>

- [ISSUE #541] Link-check the must_haves text in coverage-report.md and honesty-check.md (2026-11-27) [closed]
- [PR #557] docs: resultsDir in the workflow examples; plan 014 watch-out (2026-12-07) [closed]
- [PR #556] feat: honor AJOA_RESULTS_DIR in the Makefile, scripts, preview and workflows (2026-12-06) [closed]
- [PR #555] docs: plan 014 shortened-id fix; learnings note on a restated mid-run message (2026-12-06) [closed]
- [PR #554] chore(ci): pin lint-md-links to qte77/.github v0.1.3 (2026-12-05) [closed]
- [PR #553] docs: learnings for the #552 CV check and pack wording leaks; plan 014 pack status (2026-12-04) [closed]
- [PR #552] fix(tailor): clean the CV draft and retry when it does not open with the name line (2026-12-04) [closed]
- [PR #551] fix(persist-offer): link-check the must_haves cells (#541) (2026-12-04) [closed]
- [PR #550] chore(deps): bump the python-deps group with 2 updates (2026-12-03) [closed]
- [PR #549] chore(ci): bump qte77/.github/.github/workflows/lint-md-links.yml from 3c640766af5a07e671ad1e904f620c0ef6811597 to 211883188e9cac2d13239d3ae240ce7c6d87bd5e (2026-12-03) [closed]
- [PR #548] chore(sources): monthly source freshness (20261201) (2026-12-01) [closed]
- [PR #547] chore(settings): allow a bare actionlint without a prompt (2026-11-30) [closed]
- [PR #546] docs(plans): drop token-unsetting gh wrappers from plans 001-010 (2026-11-30) [closed]
- [PR #543] ci: re-pin qte77/.github reusable workflows to v0.1.3 (2026-11-30) [closed]

</details>

<details><summary>2026-11-30</summary>

- [ISSUE #530] Link-check the CV, cover letter, match and gap report like the prefill pack (2026-11-25) [closed]
- [ISSUE #526] Enforce the Apply via link rule in code, not only in the prompt (2026-11-25) [closed]
- [ISSUE #515] persist --merge: a JD the re-screen drops keeps its old score (2026-11-24) [closed]
- [ISSUE #514] ingest: write jobs-raw.json and corpus.json atomically (2026-11-24) [closed]
- [ISSUE #513] persist: match screened rows to their batch records instead of trusting the agent's id and url (2026-11-24) [closed]
- [ISSUE #490] chore(sources): triage default-seed boards that 404 on ingest (2026-11-11) [closed]
- [ISSUE #489] relevance: screen leaves deal_breaker empty for location, language and export limits (2026-11-11) [closed]
- [PR #542] chore(settings): compact at a 200K window instead of a 50% override (2026-11-29) [closed]
- [PR #540] fix(persist-offer): link-check the match, CV, cover letter and gap report (#530) (2026-11-27) [closed]
- [PR #539] docs(changelog): note the qte77/.github v0.1.2 re-pin (#538) (2026-11-26) [closed]
- [PR #538] chore(ci): pin qte77/.github reusable workflows to v0.1.2 (2026-11-26) [closed]
- [PR #537] chore(deps): bump the python-deps group with 3 updates (2026-11-26) [closed]
- [PR #536] chore(ci): bump qte77/.github/.github/workflows/publish-release.yml from 5ab0cecea3fee43a9c8f5858f7970a088313115e to 3c640766af5a07e671ad1e904f620c0ef6811597 (2026-11-26) [closed]
- [PR #535] chore(ci): bump qte77/.github/.github/workflows/bump-version.yml from 5ab0cecea3fee43a9c8f5858f7970a088313115e to 3c640766af5a07e671ad1e904f620c0ef6811597 (2026-11-26) [closed]
- [PR #534] chore(ci): bump qte77/.github/.github/workflows/lint-md-links.yml from 5ab0cecea3fee43a9c8f5858f7970a088313115e to 3c640766af5a07e671ad1e904f620c0ef6811597 (2026-11-26) [closed]
- [PR #533] chore(ci): bump qte77/.github/.github/workflows/tag-release.yml from 5ab0cecea3fee43a9c8f5858f7970a088313115e to 3c640766af5a07e671ad1e904f620c0ef6811597 (2026-11-26) [closed]
- [PR #532] chore(ci): bump the github-actions group across 1 directory with 4 updates (2026-11-26) [closed]
- [PR #531] fix(ingest): replace jobs-raw, corpus and jobs-scored atomically (2026-11-25) [closed]
- [PR #529] fix(persist): match rows to batch records, remove re-screen drops on merge (2026-11-25) [closed]
- [PR #528] chore(sources): re-point moved boards, defer the dead ones (2026-11-25) [closed]
- [PR #527] fix(persist-offer): enforce the Apply via link rule in code (#526) (2026-11-25) [closed]
- [PR #525] fix(persist): match rows to batch records, remove re-screen drops on merge (2026-11-25) [closed]
- [PR #524] fix(agents): harden the JD reader: result-as-data rule, credential read denies, apply route without query (2026-11-25) [closed]
- [PR #523] chore(sources): re-point moved boards, defer the dead ones (2026-11-25) [closed]
- [PR #522] fix(workflows): run tailor and relevance agents read-only, treat job ads as data (2026-11-25) [closed]
- [PR #521] docs: record jobup.ch as BLOCKED; refresh plan 014 pack count (2026-11-25) [closed]
- [PR #520] feat(chunk): carry JD constraints that scoping and the cap cut (for #489) (2026-11-25) [closed]
- [PR #519] fix(ingest): replace jobs-raw, corpus and jobs-scored atomically (2026-11-25) [closed]
- [PR #518] feat(tailor): contact placeholders, apply-via line, ignore chat, retry stub CVs (2026-11-25) [closed]
- [PR #517] feat(chunk): carry JD constraints that scoping and the cap cut (for #489) (2026-11-24) [closed]
- [PR #516] fix(workflows): run tailor and relevance agents read-only, treat job ads as data (2026-11-24) [closed]
- [PR #512] docs: record jobup.ch as BLOCKED; refresh plan 014 pack count (2026-11-24) [closed]
- [PR #511] feat(tailor): contact placeholders, apply-via line, ignore chat, retry stub CVs (2026-11-23) [closed]

</details>

<details><summary>2026-11-23</summary>

- [ISSUE #499] slug_probe: check host before treating a redirect as a board-listing bounce (2026-11-15) [closed]
- [PR #510] chore(deps): bump wcmatch from 10.1 to 11.2 (2026-11-22) [closed]
- [PR #509] ci: pin action version comments to exact tags (2026-11-22) [closed]
- [PR #508] chore(claude): set Claude Code output and autocompact env (2026-11-22) [closed]
- [PR #507] chore(ci): bump qte77/.github/.github/workflows/tag-release.yml from a32769a925e4d056b5d389ad727f7831973f7161 to 5ab0cecea3fee43a9c8f5858f7970a088313115e (2026-11-19) [closed]
- [PR #506] chore(ci): bump qte77/.github/.github/workflows/bump-version.yml from a32769a925e4d056b5d389ad727f7831973f7161 to 5ab0cecea3fee43a9c8f5858f7970a088313115e (2026-11-19) [closed]
- [PR #505] chore(ci): bump qte77/.github/.github/workflows/publish-release.yml from a32769a925e4d056b5d389ad727f7831973f7161 to 5ab0cecea3fee43a9c8f5858f7970a088313115e (2026-11-19) [closed]
- [PR #504] chore(deps): bump complexipy from 8.3.0 to 9.0.0 in the python-deps-major group (2026-11-19) [closed]
- [PR #503] chore(ci): bump qte77/.github/.github/workflows/lint-md-links.yml from 5dfff1f73ac7241ef37b6103e04d2a8373ff68a4 to 5ab0cecea3fee43a9c8f5858f7970a088313115e (2026-11-19) [closed]
- [PR #502] chore(deps): bump the python-deps group with 3 updates (2026-11-19) [closed]
- [PR #501] chore(ci): bump qte77/gha-issue-triage from 0.7.1 to 0.7.2 in the github-actions group (2026-11-19) [closed]
- [PR #500] fix(slug_probe): count a redirect as a listing bounce only on the same host (2026-11-17) [closed]

</details>

<details><summary>2026-11-16</summary>

- [ISSUE #488] bug: refresh treats a redirect to the board listing as a live posting (2026-11-11) [closed]
- [ISSUE #487] bug: re-persisting a pack keeps a stale coverage-report.md (2026-11-11) [closed]
- [PR #498] fix(refresh): treat a redirect to the board listing as gone (2026-11-15) [closed]
- [PR #497] fix(persist): remove stale coverage-report.md when pack has no must_haves (2026-11-15) [closed]
- [PR #496] docs: neutral wording for operator commands in older plans (2026-11-14) [closed]
- [PR #495] ci(release): re-pin qte77/.github release workflows to main a32769a (2026-11-13) [closed]
- [PR #494] ci: bump gha-issue-triage to v0.7.1 (2026-11-12) [closed]
- [PR #493] chore(deps): bump the python-deps group with 3 updates (2026-11-12) [closed]
- [PR #492] chore(ci): bump the github-actions group with 3 updates (2026-11-12) [closed]
- [PR #491] docs: fold each docs/handoffs file into its plan (2026-11-12) [closed]
- [PR #486] docs: architecture notes that persist-offer removes stale check files (2026-11-11) [closed]
- [PR #485] fix: persist-offer removes a stale check file when the re-check is clean (2026-11-11) [closed]
- [PR #484] ci: bump gha-issue-triage to v0.6.0 (2026-11-11) [closed]
- [PR #483] fix: tailor CVs state each fact once (2026-11-11) [closed]

</details>

<details><summary>2026-11-10</summary>

- [PR #481] fix: match robots.txt rules per RFC 9309 on every Python (2026-11-10) [closed]
- [PR #480] fix: run headless relevance slices read-only; record headless-run learnings (2026-11-10) [closed]
- [PR #479] chore: git-ignore .claude/settings.local.json in the repo itself (2026-11-09) [closed]
- [PR #478] chore(deps): bump the python-deps group with 8 updates (2026-11-05) [closed]
- [PR #477] chore(ci): bump the github-actions group with 2 updates (2026-11-05) [closed]
- [ISSUE #414] feat: detect evidence-library drift (gapNarrative and other fields change wording across rebuilds) (2026-09-01) [closed]
- [ISSUE #366] offers: drift check — detect hand-edited or stale packs against their source (2026-08-09) [closed]
- [ISSUE #341] docs: publish polyfetch-scrape source and setup (+ make doctor preflight) (2026-07-22) [closed]
- [PR #476] feat: run the relevance screen headless and collect it from workflow journals (2026-11-02) [closed]
- [PR #475] chore(sources): monthly source freshness (20261101) (2026-11-01) [closed]
- [PR #474] docs: describe one more private repo by role (2026-10-29) [closed]
- [PR #473] docs: describe private projects by role, not name (2026-10-29) [closed]
- [PR #472] feat: stamp packs with their evidence-library version; add evidence-diff (2026-10-29) [closed]
- [PR #471] feat: drift-check reports offer packs that no longer match result.json (2026-10-29) [closed]
- [PR #470] feat: make doctor preflight for polyfetch, Chromium and the evidence library (2026-10-29) [closed]
- [PR #469] docs: pause plan 014 and point its open work at issues (2026-10-28) [closed]
- [PR #466] chore(deps): bump pillow from 12.3.0 to 13.0.0 (2026-10-24) [closed]
- [PR #465] chore(deps): bump the python-deps group across 1 directory with 6 updates (2026-10-22) [closed]
- [PR #456] chore(ci): bump the github-actions group across 1 directory with 5 updates (2026-10-15) [closed]
- [PR #482] fix: refresh marks postings that polyfetch reports as gone stale (2026-11-10) [closed]

</details>

<details><summary>2026-06-14</summary>

- [ISSUE #57] docs: structural-integrity pass (rigor, DRY, scope separation) (2026-06-14) [closed]
- [ISSUE #56] feat(prefill): application-question schema reach beyond Greenhouse (2026-06-14) [open]
- [ISSUE #55] feat(stage3): structured JD must-have coverage report in the tailor pass (2026-06-14) [open]
- [ISSUE #54] chore: full L1 org-settings apply (branch protection + broader SHA allowlist) (2026-06-14) [open]
- [ISSUE #53] test: per-adapter error/edge handling + error-branch coverage for ingest adapters (2026-06-14) [open]
- [ISSUE #52] feat: pseudonymize-text helper (PII-gate enabler for shared/public corpora) (2026-06-14) [open]
- [ISSUE #50] Stage-3: build the prefill-pack artifact (human-submit, no auto-apply) (2026-06-14) [closed]
- [ISSUE #45] Consolidate markdownlint config: why both .markdownlint-cli2.jsonc and .markdownlint.jsonc? (2026-06-14) [closed]
- [ISSUE #38] Reference the canonical Apache-2.0 license URL (2026-06-14) [closed]
- [ISSUE #35] Add CONTRIBUTING.md (2026-06-13) [closed]
- [ISSUE #34] CI: paths-ignore for docs-only changes (without breaking required checks) (2026-06-13) [closed]
- [ISSUE #33] Add a coverage gate (pytest-cov) to make check (2026-06-13) [closed]
- [ISSUE #31] Support i18n / locale-aware pre-filter keywords (2026-06-13) [open]
- [ISSUE #22] Align root README badges with the qte77 default badge set (2026-06-13) [closed]
- [ISSUE #19] Make ingest/chunk/persist/slug_probe workspace-root aware (consistent with cc-workflow-relevance rootDir) (2026-06-13) [closed]
- [ISSUE #16] Stage 3: tailor CVs/letters in the user's writing style or a set tone (user CV + cover-letter config inputs) (2026-06-13) [closed]
- [ISSUE #12] Spec locale-aware document conventions (CV / cover letter) (2026-06-12) [open]
- [ISSUE #11] Static gh-pages dashboard: job-market keyword/skill trends over time (2026-06-12) [open]
- [ISSUE #10] Add a structured job-sources catalog to research.md (2026-06-12) [closed]
- [ISSUE #9] Build the ats-check: resume parse-safety verification (2026-06-12) [closed]
- [ISSUE #8] Stage-3 delivery: pre-fill pack (human-submit) over auto-apply — verify the ToU/CFAA claims (2026-06-12) [closed]
- [ISSUE #7] Specify the relevance stage: three-piece Stage-2 + batched per-lane scoring fan-out (2026-06-11) [closed]
- [ISSUE #6] Add ATS slug-discovery tool for building the ingest seed (2026-06-11) [closed]
- [ISSUE #5] Build lib/ingest.py: no-auth ATS/feed adapters + structured pre-filter + tier monitoring (2026-06-11) [closed]
- [ISSUE #4] Adopt cc-workflow-*.js naming + document batch-control invocation args (2026-06-11) [closed]
- [PR #70] docs: add docs/plans/backlog.md execution plan + reconcile roadmap (2026-06-14) [closed]
- [PR #69] ci: use the org reusable lint-md-links workflow (2026-06-14) [closed]
- [PR #68] docs: move writing-style usage to README (#57 SEP-3) (2026-06-14) [closed]
- [PR #67] docs: add structured job-sources board catalog (#10) (2026-06-14) [closed]
- [PR #66] docs: align README badges with the qte77 default set (#22) (2026-06-14) [closed]
- [PR #65] docs: add CONTRIBUTING.md (#35) (2026-06-14) [closed]
- [PR #64] docs: add scope cross-references for AGENTS/README boundaries (#57) (2026-06-14) [closed]
- [PR #63] docs: dedup shared invariants to single sources of truth (#57) (2026-06-14) [closed]
- [PR #62] docs: fix stale Stage-3 claims that contradicted shipped code (#57) (2026-06-14) [closed]
- [PR #61] ci: skip CI/CodeQL for docs-only changes (#34) (2026-06-14) [closed]
- [PR #60] test(ci): add pytest-cov coverage floor to make check (#33) (2026-06-14) [closed]
- [PR #59] ci(docs): fix links job — exclude EU citation URLs that 403 CI runners (2026-06-14) [closed]
- [PR #58] chore(lint): consolidate markdownlint config (#45) (2026-06-14) [closed]
- [PR #51] feat(stage3): prefill-pack artifact + Stage-3 docs sync (#50) (2026-06-14) [closed]
- [PR #49] docs(readme): reflect shipped Stage-3 + full CLI subcommand set (2026-06-14) [closed]
- [PR #48] docs: drop Apache LICENSE APPENDIX section (end at END OF TERMS AND CONDITIONS) (2026-06-14) [closed]
- [PR #47] docs: drop Apache LICENSE APPENDIX section (end at END OF TERMS AND CONDITIONS) (2026-06-14) [closed]
- [PR #46] feat(stage3): writing style / tone for the tailor pass (#16) (2026-06-14) [closed]
- [PR #44] docs(research): cited Delivery safety note (#8) (2026-06-14) [closed]
- [PR #43] docs: trim Apache LICENSE appendix (remove how-to-apply instructions) (2026-06-14) [closed]
- [PR #42] docs(research): no-auth ATS feed/API endpoint table (#5) (2026-06-14) [closed]
- [PR #41] feat(stage3): ats-check résumé parse-safety (#9) (2026-06-14) [closed]
- [PR #40] feat(stage3): tailor-offer application pack — first vertical slice (2026-06-14) [closed]
- [PR #39] chore: fill Apache-2.0 LICENSE copyright line (2026 qte77) (2026-06-14) [closed]
- [PR #37] ci: bump markdownlint-cli2-action v23.0.0 -> v23.2.0 (latest stable) (2026-06-13) [closed]
- [PR #36] docs: align tooling docs + backfill changelog fragments (#26/#27/#29/#30) (2026-06-13) [closed]
- [PR #32] refactor: English-only pre-filter keywords (drop hardcoded DE; i18n -> #31) (2026-06-13) [closed]
- [PR #30] ci: add lint-md-links workflow (org reusable) + split markdownlint config (2026-06-13) [closed]
- [PR #29] build: add pyright + complexipy quality gates (wired into make check) (2026-06-13) [closed]
- [PR #28] chore(deps): bump pytest from 9.0.3 to 9.1.0 in the python-deps group across 1 directory (2026-06-13) [closed]
- [PR #27] chore: repo hygiene — SECURITY.md, .editorconfig, CODEOWNERS, dependabot (2026-06-13) [closed]
- [PR #26] ci: harden GitHub Actions (deny-all permissions, concurrency, timeouts) (2026-06-13) [closed]
- [PR #25] build: adopt scriv changelog.d/ fragments (mirror analyze-stock-kpi) (2026-06-13) [closed]
- [PR #24] docs: align roadmap/architecture/README/userstory with ADR-0001 L1/L2 (2026-06-13) [closed]
- [PR #23] feat: AppSettings backend + ajoa-kit CLI (ADR-0001 L1/L2 separation) (2026-06-13) [closed]
- [PR #21] docs: drive README How with make recipes (user run + example) (2026-06-13) [closed]
- [PR #20] build: concise Makefile (.ONESHELL/.SILENT, default help); CI via make check (2026-06-13) [closed]
- [PR #18] refactor: self-contained example workspace (config/ + results/) under examples/alexis-doe (2026-06-13) [closed]
- [PR #17] docs: track #16 (style/tone tailoring) in roadmap, userstory, architecture (2026-06-13) [closed]
- [PR #15] chore: docs (roadmap/userstory/architecture) + config/examples relocation + drop NOTICE (2026-06-13) [closed]
- [PR #14] chore(ci): bump the github-actions group with 2 updates (2026-06-13) [closed]
- [PR #13] feat: slice core pipeline (ingest → relevance) into the kit, baseline-conformant (2026-06-13) [closed]
- [PR #3] docs: link polyfetch-scrape repo in ad-hoc usage note (2026-06-11) [closed]
- [PR #2] docs: run polyfetch without installing (uv run --directory) (2026-06-11) [closed]
- [PR #1] docs: concept — Stage-1 workflow + design for the application kit (2026-06-11) [closed]

</details>
