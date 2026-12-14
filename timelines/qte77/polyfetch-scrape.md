# qte77/polyfetch-scrape — Timeline

<!-- activity-svg-embed -->
![activity](../../assets/qte77/polyfetch-scrape-activity.svg)
<!-- open-section-start -->
## Open

- [ISSUE #368] bench: measure polyfetch tier by tier on String's 100-URL benchmark and compare with hosted vendors (2026-12-11) [open]
- [ISSUE #366] feat: opt-in third-party fallbacks: --reader-fallback (Jina Reader) and a bring-your-own hosted-vendor recipe (2026-12-11) [open]
- [ISSUE #355] proposal: local pinning CONNECT proxy to close the browser-tier SSRF gaps (follow-up to #240) (2026-12-10) [open]
- [ISSUE #354] proposal: tier escalation on 429 and soft-block (challenge) pages (2026-12-10) [open]
- [ISSUE #335] tracker: bot checks and fallbacks (#329–#333, #313, #59): owner decisions and order of work (2026-12-09) [open]
- [ISSUE #330] proposal: Camoufox (patched Firefox) as an opt-in fallback for bot checks; no fingerprint spoofing in polyfetch itself (2026-12-09) [open]
- [ISSUE #320] Concepts from triage: site-to-API adapters, persistent CDP REPL, per-site adapters as CLI and skill (inbox_2, 2026-12-04) (2026-12-04) [open]
- [ISSUE #311] render: read-only interaction mode for surveying untrusted pages (abort non-GET and off-page navigation) + hover/scroll/mouse capture helpers (2026-11-27) [open]
- [ISSUE #292] Persistent browser profile (user_data_dir) for session continuity across runs (2026-11-12) [open]
- [ISSUE #282] Analyse a page's embedded video: find the media URL, download it, extract frames (2026-11-12) [open]
- [ISSUE #228] Datacenter-egress bot-challenges survive all three tiers — proxy passthrough proposal (2026-09-25) [open]
- [ISSUE #183] E2E: headless Chromium crashes (SIGSEGV / page-crash) under resource pressure on repeated runs (2026-07-21) [open]
- [ISSUE #144] Add a reusable headless ui-check helper (dedupe across consumers) (2026-07-11) [open]
- [ISSUE #59] feat(fetch): --manual flag that hands over to a headed takeover when every tier hits a challenge (2026-06-22) [open]
<!-- open-section-end -->

## History

<details><summary>2026-12-14</summary>

- [ISSUE #375] ci(probe): open or update an issue when the weekly Canonical probe fails (2026-12-12) [closed]
- [ISSUE #364] security(ssrf): 5f00::/16, 100:0:0:1::/64, IPv4-compatible/-translated and fec0::/10 count as global on every Python (2026-12-11) [closed]
- [ISSUE #362] security(ssrf): 6to4, NAT64 local-use, 3fff::/20 and 192.0.0.8-255 count as global on CPython <= 3.11.9 (2026-12-11) [closed]
- [ISSUE #357] fix(fetch): curl_cffi tier follows redirects; USING.md says polyfetch never does (2026-12-10) [closed]
- [ISSUE #353] fix(cli): doctor --headed blames a missing browser when the display is missing (2026-12-10) [closed]
- [ISSUE #352] security(ssrf): classify NAT64 64:ff9b::/96 addresses by their embedded IPv4 (2026-12-10) [closed]
- [ISSUE #333] feat(render): --browser-arg pass-through to Chromium launch args on the patchright tier (2026-12-09) [closed]
- [ISSUE #332] feat: opt-in archive fallback: create a Wayback snapshot when every tier fails, return it with capture metadata (2026-12-09) [closed]
- [ISSUE #331] build: Dockerfile with a non-root polyfetch target (Chromium + Xvfb) and an optional camoufox target (2026-12-09) [closed]
- [ISSUE #329] docs(using): a "Bot checks and challenges" section: recognise, combine the flags, reuse a session, fall back to an archived capture (2026-12-09) [closed]
- [ISSUE #327] USING.md: recommend `uv run --project` so relative output paths stay in the caller's directory (2026-12-08) [closed]
- [ISSUE #318] Setup without a devcontainer: how the polyforge host sets up polyfetch-scrape, plus a `make setup` target (2026-11-30) [closed]
- [ISSUE #314] A 200 page behind an in-page sign-in modal can still carry the full content in JSON-LD; surface it instead of only the @types (2026-11-28) [closed]
- [ISSUE #313] fetch --output on the patchright tier: save the rendered page to a file (headed runs under xvfb-run mix errors into --show-body) (2026-11-28) [closed]
- [ISSUE #240] security(ssrf): DNS-rebinding TOCTOU, multi-hop redirects, browser subresources (follow-up to #181) (2026-09-30) [closed]
- [ISSUE #218] Third-party project mentions need manual redaction (2026-09-21) [closed]
- [ISSUE #190] feat(render): pass Cloudflare managed challenges unattended (mobile-headless / desktop-headed-xvfb) (2026-07-22) [closed]
- [ISSUE #179] feat: diagnostic report of browser automation-fingerprint signals (why a target flags the session) (2026-07-19) [closed]
- [PR #389] test: pin 429 same-tier retry and Retry-After on every tier (#354) (2026-12-14) [closed]
- [PR #388] chore(settings): ask before editing AGENTS.md and CONTRIBUTING.md (2026-12-14) [closed]
- [PR #387] feat(backends): treat small 2xx challenge pages as a suspected soft block (#354) (2026-12-13) [closed]
- [PR #386] fix(settings): deny the --output forms of the allowed git read commands (2026-12-13) [closed]
- [PR #385] docs: replace ✅ status marks with [x] boxes (2026-12-13) [closed]
- [PR #384] docs(plans): record the 2026-12-12 owner calls on #179, #59, #183 and #366 (2026-12-13) [closed]
- [PR #383] fix(ssrf): block 5f00::/16, 100:0:0:1::/64, fec0::/10 and the IPv4-embedding ::/96 ranges (#364) (2026-12-12) [closed]
- [PR #382] docs(plans): rows for #364, #320 and #311, which had no plan entry (2026-12-12) [closed]
- [PR #381] docs(readme): point the out-of-scope hosted-service entry at the USING reader/vendor recipe (2026-12-12) [closed]
- [PR #380] ci(probe): open or update an issue when the weekly Canonical probe fails (2026-12-12) [closed]
- [PR #379] docs: glossary of scraping and browser terms, linked from USING.md and README (2026-12-12) [closed]
- [PR #378] chore(claude): allow read-only grep, git status/rev-parse and Context7 lookups (2026-12-12) [closed]
- [PR #377] docs(using): reader-URL and bring-your-own vendor recipes (#366 step 1) (2026-12-12) [closed]
- [PR #376] docs(plans): sync plan 010 after #373/#374 (2026-12-12) [closed]
- [PR #374] fix(tests): let e2e tests use the real DNS resolver; run the probe under xvfb (2026-12-12) [closed]
- [PR #373] docs(using): recognise a challenge by its header; wait for content, not a vendor's title (2026-12-12) [closed]
- [PR #372] docs(plans): sync plan 010 after #370/#371; rows for #366, #354, #368 (2026-12-12) [closed]
- [PR #371] docs(scripting): try yt-dlp first for page videos; HAR step for blob: players (#282) (2026-12-11) [closed]
- [PR #370] docs: page globals are readable with Patchright's isolated_context=False (2026-12-11) [closed]
- [PR #369] ci: cancel a PR's superseded runs and cap the Test job at 15 minutes (2026-12-11) [closed]
- [PR #367] chore(release): bump 0.11.0 -> 0.12.0 (2026-12-11) [closed]
- [PR #365] ci: run Test and Lint on PRs and weekly, not on every push to main (2026-12-11) [closed]
- [PR #363] fix(ssrf): block 6to4, NAT64 local-use, 3fff::/20 and 192.0.0.0/24 on every Python (#362) (2026-12-11) [closed]
- [PR #361] docs(agents): point at the estate rule that fetched content is untrusted data (2026-12-11) [closed]
- [PR #360] fix(cli): doctor --headed names a missing display, not a missing browser (#353) (2026-12-11) [closed]
- [PR #359] fix(curl): never follow redirects on the curl_cffi tier (#357) (2026-12-11) [closed]
- [PR #358] fix(ssrf): classify NAT64 64:ff9b::/96 addresses by their embedded IPv4 (#352) (2026-12-11) [closed]
- [PR #356] docs: list fingerprint_report (#179) and block_internal (#240) in roadmap and README (2026-12-10) [closed]
- [PR #351] chore(docker): bump astral-sh/uv from 0.13.13 to 0.13.14 (2026-12-10) [closed]
- [PR #350] build: Dockerfile with polyfetch and camoufox targets (#331, #330) (2026-12-10) [closed]
- [PR #349] feat(render): opt-in block_internal route guard for the browser tier (#240 b) (2026-12-10) [closed]
- [PR #348] feat(cli): polyfetch takeover + clear no-display error for headed launches (#59) (2026-12-10) [closed]
- [PR #347] feat(render): RenderSession.fingerprint_report() diagnostic (#179) (2026-12-10) [closed]
- [PR #346] docs: drop the --user-data-dir profile caveat from the archive fallback (2026-12-10) [closed]
- [PR #345] refactor(render-session): alias render_session to RenderSession (CodeFactor duplicate) (2026-12-10) [closed]
- [PR #344] feat: opt-in --archive-fallback reads the newest Wayback capture (#332) (2026-12-10) [closed]
- [PR #343] chore(ci): bump astral-sh/setup-uv from 10.4.0 to 10.4.2 in the github-actions group across 1 directory (2026-12-10) [closed]
- [PR #342] docs: README and roadmap list fetch --jsonld and --browser-arg (2026-12-10) [closed]
- [PR #341] feat(render): read_only guard for surveying untrusted pages (#311) (2026-12-10) [closed]
- [PR #340] feat(fetch): --jsonld surfaces a page's parsed JSON-LD blocks (#314) (2026-12-10) [closed]
- [PR #339] chore: make setup replaces the devcontainer (#318) (2026-12-09) [closed]
- [PR #338] feat(render): --browser-arg pass-through to Chromium launch args (#333) (2026-12-09) [closed]
- [PR #337] docs(using): bot checks and challenges section (#329) (2026-12-09) [closed]
- [PR #336] fix(render_session): missing browser gives the doctor hint; a failed open stops the driver (2026-12-09) [closed]
- [PR #334] feat(fetch): save the rendered page for --output / stream_to on the patchright tier (#313) (2026-12-09) [closed]
- [PR #328] docs(using): recommend uv run --project so relative paths stay in the caller's directory (#327) (2026-12-09) [closed]
- [PR #319] chore(deps): bump the python-deps group across 1 directory with 2 updates (2026-12-03) [closed]

</details>

<details><summary>2026-12-07</summary>

- [ISSUE #316] utils.robots.is_allowed depends on the stdlib robotparser version: on Python 3.12 (3.11?) it ignores RFC 9309 wildcards, $ and longest-match (2026-11-28) [closed]
- [ISSUE #315] doctor --fix fails with ENOENT when the browser cache path is a dangling symlink (devcontainer cache wiped) (2026-11-28) [closed]
- [ISSUE #312] fetch --json: a missing browser executable crashes with a raw traceback instead of the JSON error schema (2026-11-28) [closed]
- [PR #326] fix(cli): doctor --fix handles a dangling browser-cache symlink (#315) (2026-12-06) [closed]
- [PR #325] fix(patchright): a missing browser gives the JSON error schema, not a traceback (#312) (2026-12-06) [closed]
- [PR #324] fix(robots): own RFC 9309 matcher instead of the version-dependent stdlib robotparser (#316) (2026-12-06) [closed]
- [PR #323] chore(deps): bump filelock 4.2.4 -> 4.3.3 to clear pip-audit advisories (2026-12-06) [closed]
- [PR #322] chore(deps): bump filelock from 4.2.4 to 4.3.0 (2026-12-06) [closed]
- [PR #321] ci: test on Python 3.11 and 3.14 instead of the runner's python3 (2026-12-06) [closed]
- [PR #310] chore(ci): bump the github-actions group across 1 directory with 4 updates (2026-11-26) [closed]

</details>

<details><summary>2026-11-30</summary>

- [ISSUE #211] Feature idea: organized multi-view screenshot gallery mode (not yet a recurring need) (2026-09-17) [closed]
- [PR #317] chore(settings): compact at a 200K window instead of a 50% override (2026-11-29) [closed]

</details>

<details><summary>2026-11-23</summary>

- [ISSUE #304] fetch(stream_to): review follow-ups from #302 (fsync, symlink note, cleanup errors, timeout<=0, tests) (2026-11-21) [closed]
- [ISSUE #303] cli: polyfetch fetch --output FILE streams the body to disk (CLI half of #261) (2026-11-21) [closed]
- [ISSUE #261] fetch: streaming to disk — fetch() holds the whole body in memory (2026-10-18) [closed]
- [PR #309] docs(plans): close plan 008; op1 decided, rely on web-flow signed squash merges (2026-11-22) [closed]
- [PR #308] fix(stream): stream_to and fetch --output review follow-ups (2026-11-22) [closed]
- [PR #307] feat(cli): fetch --output FILE streams the body to disk (#303) (2026-11-22) [closed]
- [PR #306] ci: pin action version comments to exact tags (2026-11-22) [closed]
- [PR #305] chore(claude): set Claude Code env and refresh the statusline (2026-11-22) [closed]
- [PR #302] feat(fetch): stream a 2xx body to disk with stream_to=Path (2026-11-21) [closed]
- [PR #301] ci(markdownlint): skip scriv fragments and .claude files (2026-11-20) [closed]
- [PR #300] chore(deps): bump the python-deps group across 1 directory with 3 updates (2026-11-19) [closed]
- [PR #299] chore(ci): bump qte77/.github/.github/workflows/lint-md-links.yml from 5dfff1f73ac7241ef37b6103e04d2a8373ff68a4 to 5ab0cecea3fee43a9c8f5858f7970a088313115e in the github-actions group (2026-11-19) [closed]

</details>

<details><summary>2026-11-16</summary>

- [ISSUE #200] Enhancement: first-class authenticated sessions in render_session (storage_state + request headers) (2026-08-19) [closed]
- [ISSUE #182] feat(render): opt-in full network-log capture on RenderSession/Response (2026-07-20) [closed]
- [ISSUE #178] feat: resume an authenticated session (storage_state / cookies) on render_session / RenderOptions (2026-07-19) [closed]
- [PR #298] docs(patchright): scope of the #183 crash retry; pin context.close() on a dead browser (2026-11-15) [closed]
- [PR #297] fix(patchright): retry a crashed render target; raise BrowserCrashed instead of a raw error (2026-11-15) [closed]
- [PR #296] docs(ssrf): record the #240 easter_hunt decision; correct the trust_env note (2026-11-15) [closed]
- [PR #295] fix(ssrf): pin the connect address and check every redirect hop (httpx, curl_cffi) (2026-11-14) [closed]
- [PR #294] chore(release): bump 0.10.0 -> 0.11.0 (2026-11-12) [closed]
- [PR #293] feat(render): opt-in full network log with SSE via a separate CDP session (#182) (2026-11-12) [closed]
- [PR #291] feat(render): authenticated sessions via storage_state, cookies, and extra_http_headers (#200) (2026-11-12) [closed]
- [PR #290] docs(changelog): fragment for the patchright 1.64.4 bump (2026-11-12) [closed]
- [PR #289] docs: one project description across GitHub, README and pyproject (2026-11-12) [closed]
- [PR #288] chore(deps): bump anyio to 4.16.0 (unblocks #280) (2026-11-12) [closed]
- [PR #287] docs(readme): consolidate README, fix falsified claims in README and docs (2026-11-12) [closed]
- [PR #286] docs: sync roadmap and user stories with recent features (2026-11-12) [closed]
- [PR #285] chore(claude): allowlist read-only commands seen in recent sessions (2026-11-12) [closed]
- [PR #284] docs(scripting): embedded-video find/download/inspect recipe (#282) (2026-11-12) [closed]
- [PR #283] docs(plans): record the plan 010 pause; drop operator commands (2026-11-12) [closed]
- [PR #281] chore(ci): bump the github-actions group with 2 updates (2026-11-12) [closed]
- [PR #280] chore(deps): bump the python-deps group across 1 directory with 6 updates (2026-11-09) [closed]
- [PR #204] feat(render): opt-in full network-log capture (#182) (2026-08-23) [closed]
- [PR #203] feat(render): authenticated sessions via storage_state + extra_http_headers (#200) (2026-08-23) [closed]

</details>

<details><summary>2026-11-10</summary>

- [PR #279] chore(release): bump 0.9.0 -> 0.10.0 (2026-11-09) [closed]
- [PR #278] refactor(easter-hunt): extract seed-file reading from _resolve_seeds (2026-11-09) [closed]
- [PR #277] fix(claude): rewrite dead multi-colon permission rules in space form (2026-11-09) [closed]
- [PR #276] chore(deps): bump the python-deps group across 1 directory with 5 updates (2026-11-05) [closed]
- [PR #270] chore(ci): bump the github-actions group across 1 directory with 3 updates (2026-10-29) [closed]
- [PR #269] chore(deps): bump the python-deps group across 1 directory with 4 updates (2026-10-29) [closed]
- [ISSUE #260] fetch: an unfollowed 302 on the httpx tier is returned as success (exit 0, 0 bytes) while curl_cffi follows it (2026-10-16) [closed]
- [ISSUE #256] patchright tier: reading content during a client-side redirect raises Patchright's raw 'page is navigating' error (2026-10-11) [closed]
- [ISSUE #255] cli: --screenshot-out crashes with a raw FileNotFoundError when its parent directory does not exist (2026-10-11) [closed]
- [ISSUE #254] fetch: a login wall (LinkedIn status 999 → /authwall) is returned as a normal response, not an error (2026-10-11) [closed]
- [PR #275] chore(deps): bump filelock from 3.32.2 to 4.2.1 (2026-10-30) [closed]
- [PR #274] fix(fetch): surface redirect_to for any 3xx; --show-body fails on an unfollowed redirect (2026-10-29) [closed]
- [PR #273] fix(patchright): handle reading content during a client-side redirect (2026-10-29) [closed]
- [PR #272] fix(fetch): treat a final status outside 2xx/3xx (e.g. 999 login wall) as an error (2026-10-29) [closed]
- [PR #271] fix(cli): create missing output dirs instead of crashing on --screenshot-out (2026-10-29) [closed]
- [PR #268] chore(ci): bump the github-actions group with 2 updates (2026-10-22) [closed]
- [PR #267] chore(deps): bump the python-deps group with 3 updates (2026-10-22) [closed]

</details>
