# qte77/polyfetch-scrape — Timeline

<!-- activity-svg-embed -->
![activity](../../assets/qte77/polyfetch-scrape-activity.svg)
<!-- open-section-start -->
## Open

- [ISSUE #320] Concepts from triage: site-to-API adapters, persistent CDP REPL, per-site adapters as CLI and skill (inbox_2, 2026-12-04) (2026-12-04) [open]
- [ISSUE #318] Setup without a devcontainer: how the polyforge host sets up polyfetch-scrape, plus a `make setup` target (2026-11-30) [open]
- [ISSUE #314] A 200 page behind an in-page sign-in modal can still carry the full content in JSON-LD; surface it instead of only the @types (2026-11-28) [open]
- [ISSUE #313] fetch --output on the patchright tier: save the rendered page to a file (headed runs under xvfb-run mix errors into --show-body) (2026-11-28) [open]
- [ISSUE #311] render: read-only interaction mode for surveying untrusted pages (abort non-GET and off-page navigation) + hover/scroll/mouse capture helpers (2026-11-27) [open]
- [ISSUE #292] Persistent browser profile (user_data_dir) for session continuity across runs (2026-11-12) [open]
- [ISSUE #282] Analyse a page's embedded video: find the media URL, download it, extract frames (2026-11-12) [open]
- [ISSUE #240] security(ssrf): DNS-rebinding TOCTOU, multi-hop redirects, browser subresources (follow-up to #181) (2026-09-30) [open]
- [ISSUE #228] Datacenter-egress bot-challenges survive all three tiers — proxy passthrough proposal (2026-09-25) [open]
- [ISSUE #218] Third-party project mentions need manual redaction (2026-09-21) [open]
- [ISSUE #183] E2E: headless Chromium crashes (SIGSEGV / page-crash) under resource pressure on repeated runs (2026-07-21) [open]
- [ISSUE #179] feat: diagnostic report of browser automation-fingerprint signals (why a target flags the session) (2026-07-19) [open]
- [ISSUE #144] Add a reusable headless ui-check helper (dedupe across consumers) (2026-07-11) [open]
- [ISSUE #59] feat(backend): headed-browser manual-takeover handoff for captcha / hardened blocks (2026-06-22) [open]
- [PR #319] chore(deps): bump the python-deps group across 1 directory with 2 updates (2026-12-03) [open]
<!-- open-section-end -->

## History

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
