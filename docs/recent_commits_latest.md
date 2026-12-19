# Recent Activity in Starred Repositories
_185 active repos with 4616 new commits_

## [3d-printing](https://github.com/topics/3d-printing)
- [nicklockwood/ShapeScript](https://github.com/nicklockwood/ShapeScript) [8](https://github.com/nicklockwood/ShapeScript/commits): Update for 1.13.1 release
- [fluidd-core/fluidd](https://github.com/fluidd-core/fluidd) [2](https://github.com/fluidd-core/fluidd/commits): build: fix build warnings and bump tooling (#2105)

Signed-off-by: Pedro Lamas <pedrolamas@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

## [ai](https://github.com/topics/ai)
- [openclaw/openclaw](https://github.com/openclaw/openclaw) [648](https://github.com/openclaw/openclaw/commits): fix: honor resolution and duration for fal video models (#227383)

Map video controls to each fal endpoint and report adjusted or ignored settings in CLI and tool results. Preserve custom endpoint forwarding.

Co-authored-by: daniel-lxs <57051444+daniel-lxs@users.noreply.github.com>
- [BasedHardware/omi](https://github.com/BasedHardware/omi) [300](https://github.com/BasedHardware/omi/commits): SCA-9678: workerd admits native Record and emits route depth in prod (#29138)

## What changed and why

SCA-9678. Prod workerd answers 403 to every native Record admission:
`GO_BATCH_SESSION_NATIVE_RECORD` is not rendered by the workerd chart,
and the `workerd-install` "Admit isolated claims" preflight would refuse
the new env anyway. #29079/#29087 assume workerd already admits Record,
so workerd has to go first.

- Chart: `intake.nativeRecord` renders `GO_BATCH_SESSION_NATIVE_RECORD`
and `intake.routeMetrics` renders `GO_BATCH_ROUTE_METRICS_ENABLED`, only
while intake is on. Both are closed-valued (render fails on anything the
binary would not read). Prod values: `on` / `true`. Defaults: empty (not
rendered).
- `gcp_backend.yml` (existing workflow, no new workflow): both names
join the env-name allowlist and are left out of the live-vs-candidate
env comparison, so these two toggles may change on a running worker.
Every other env change is still refused (tested).
- Note: route metrics read `GO_BATCH_ROUTE_METRICS_ENABLED == "true"` in
`session_config.go`, so the prod value is `true`, not `on`.

### Why this changes nothing for users on its own

workerd only admits `native_record`/`wal` when a caller sends that kind.
On main the only sender is Python `go_native_record.route`, gated by
`GO_BATCH_NATIVE_RECORD_ROUTE=on` plus
`GO_BATCH_NATIVE_RECORD_UID_ALLOWLIST`; neither is set in any checked-in
prod config (#29079's `GO_BATCH_EXTERNAL_NATIVE_RECORD_ROUTE` is also
default off). apid never sends record kinds. With the gate on, workerd
also runs the promote pass: one indexed query per second per pod
(`013_session_poll_indexes.sql` partial index on `kind='native_record'
AND finish IS NOT NULL AND finished_at IS NULL`), empty until Record is
routed.

### Route metrics cost

`omi_go_batch_route_*`: 4 fleet gauges x 3 routes + 3 counters x 2
routes + `route_chunks_total` 3x3 = 27 series per pod, ~54 total (well
under the 1k cap). Each scrape runs one `RouteDepths` aggregate on
prod-jobs over pending/reserved `session_chunks` (active partial index).

## Rollout

- DEPLOY_AFTER: none needed (workerd goes first, before #29079/#29087
serve).
- Release runs `workerd-install` after merge (new release identity;
ordinary roll, `release_version` empty).
- Kill switch / rollback: set `intake.nativeRecord: "off"` (or `""`) in
`values-prod.yaml` and reinstall, or `workerd-rollback` to the previous
Helm revision/digest. Keep the gate on while any Go-owned recordings are
still settling (feature-flags.yaml GO_BATCH_NATIVE_RECORD_ROUTE notes).
- Metric:
`omi_go_batch_session_steps_total{job="prod-omi-workerd",phase="promote"}`
(0 until Record routes), `omi_go_batch_intake_total{outcome!="ok"}`
stays 0, new `omi_go_batch_route_oldest_runnable_age_seconds`.
- Owner: Golang Rewrite lead. Date: 2026-12-20.

ISSUE: SCA-9678
ISSUE_PR_SPLIT: workerd chart/workflow enablement is a separate deploy
surface (workerd-install) that must serve before #29079/#29087; those
PRs are owned by the SCA-9678 assignee and not touched here.

## Product invariants affected

- INV-DATA-1: unchanged. The workflow edit only widens the workerd
env-name allowlist for two non-routing toggles; no endpoint, project,
Firestore database or authority changes.

## How it was verified

- `bash backend-go/deploy/workerd/test-render.sh`: passes. New cases:
prod intake render carries both env lines; empty values render neither;
`nativeRecord=true` and `routeMetrics=on` fail render; the workflow's
own claims jq (extracted from `gcp_backend.yml`) admits adding/removing
the two toggles and still refuses `GO_BATCH_VENDOR_CONCURRENCY` or a
changed `SHUTDOWN_SECONDS`.
- Red proof: the same test against main's `gcp_backend.yml` fails with
`claims preflight refused adding the native Record toggles`.
- `check_backend_deploy_source_admission.py` + its 48 fixtures,
`go_runtime_contract.py` (0 violations), release-ring, deploy-lever,
release-floor, auto-admission and production-boundary checks pass.
`test_run_go_batch_step0.py` fails locally only on macOS `mktemp
--suffix` (untouched script).
- Layer: chart render + workflow jq fixture. Not installed; Release owns
the install.

## UI evidence

UI-Evidence: none -- deploy config only

## Failure class (fixes)

Failure-Class: none

🤖 Generated with [Claude Code](https://claude.com/claude-code)

<!-- This is an auto-generated description by cubic. -->
<a
href="https://cubic.dev/pr/BasedHardware/omi/pull/29138?utm_source=github"
target="_blank" rel="noopener noreferrer"
data-no-image-dialog="true"><picture><source
media="(prefers-color-scheme: dark)"
srcset="https://www.cubic.dev/buttons/review-in-cubic-dark.svg"><source
media="(prefers-color-scheme: light)"
srcset="https://www.cubic.dev/buttons/review-in-cubic-light.svg"><img
alt="View guided diff"
src="https://www.cubic.dev/buttons/review-in-cubic-light.svg"></picture></a>
<a
href="https://www.cubic.dev/action/auto-fix/pr/BasedHardware/omi/29138?returnTo=https%3A%2F%2Fgithub.com%2FBasedHardware%2Fomi%2Fpull%2F29138&source=description"
target="_blank" rel="noopener noreferrer"
data-no-image-dialog="true"><picture><source
media="(prefers-color-scheme: dark)"
srcset="https://www.cubic.dev/buttons/turn-on-auto-fix-dark.svg"><source
media="(prefers-color-scheme: light)"
srcset="https://www.cubic.dev/buttons/turn-on-auto-fix-light.svg"><img
alt="Turn on auto-fix"
src="https://www.cubic.dev/buttons/turn-on-auto-fix-light.svg"></picture></a>
<!-- End of auto-generated description by cubic. -->
- [t8y2/dbx](https://github.com/t8y2/dbx) [13](https://github.com/t8y2/dbx/commits): fix(sponsors): repair WorkAider links in READMEs
- [docling-project/docling](https://github.com/docling-project/docling) [5](https://github.com/docling-project/docling/commits): fix(latex): expand commands in zero-argument macro definitions (#5757)

* fix(latex): expand commands in zero-argument macro definitions

Signed-off-by: wangshun <96341168+xixi-box@users.noreply.github.com>

* fix(latex): preserve whitespace in zero-argument macro expansions

Assisted-by: OpenAI ChatGPT Dot
Signed-off-by: wangshun <96341168+xixi-box@users.noreply.github.com>

---------

Signed-off-by: wangshun <96341168+xixi-box@users.noreply.github.com>
Signed-off-by: Peter Staar <taa@zurich.ibm.com>
Co-authored-by: Peter Staar <taa@zurich.ibm.com>
- [pykeio/ort](https://github.com/pykeio/ort) [5](https://github.com/pykeio/ort/commits): fix: only let a session run its own `IoBinding`s
- [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) [3](https://github.com/google-gemini/gemini-cli/commits): fix(sandbox): apply folder trust to project sandbox files and adjust launch defaults (#30917)
- [lutzroeder/netron](https://github.com/lutzroeder/netron) [3](https://github.com/lutzroeder/netron/commits): Update to 9.4.1
- [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) [3](https://github.com/XiaomiMiMo/MiMo-Code/commits): feat(session): track real TTFT/decode timing, whole-session TPS, and UTF-8 token estimate (#2922)

* feat(session): track real TTFT/decode timing, whole-session TPS, and UTF-8 token estimate

* fix(session): slice checkpoint user truncation by UTF-8 bytes and guard incomplete step timing

* docs(spec): finalize session-tps-ttft feature spec

* docs(spec): record PR URL in session-tps-ttft spec

* fix(session): treat missing or zero TTFT/decode timing as unavailable
- [Lightning-AI/pytorch-lightning](https://github.com/Lightning-AI/pytorch-lightning) [1](https://github.com/Lightning-AI/pytorch-lightning/commits): docs: Fix broken and misdirected links in the Fabric and PyTorch docs (#22373)

docs: fix broken and misdirected links in the Fabric and PyTorch docs


Agent-Harness: claude-code

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

## [android](https://github.com/topics/android)
- [gojue/ecapture](https://github.com/gojue/ecapture) [4](https://github.com/gojue/ecapture/commits): kern: preserve process attribution for IPv4-mapped sockets (#1163)

* kern: preserve process attribution for IPv4-mapped sockets

A dual-stack socket can send IPv4 packets with both addresses stored as
IPv4-mapped IPv6. The send hook used the IPv6 slots in network_map while
TC looked up the wire IPv4 tuple. Decryption succeeded but both directions
lost the sender's PID and command name.

Use the low 32 bits in network order only when both endpoints have the
full mapped prefix. Compare the complete key in a native regression test
to guard against residual IPv6 bytes and near-matching prefixes.

* test/e2e: decode GoTLS QUIC fixtures on their server port

A random client port can select a different UDP dissector before TShark
tries QUIC. In the failing DATAGRAM v2 capture, it selected PROFINET and
left the version output empty despite valid v2 long headers.

Decode the known fixture server port as QUIC for version and CID checks,
HTTP/3 connection enumeration and stream following. Keep all wire and
plaintext assertions intact.
- [fastlane/fastlane](https://github.com/fastlane/fastlane) [1](https://github.com/fastlane/fastlane/commits): [spaceship] wait for an app preview to finish processing before setting its frame time code (#30895)

* [spaceship] wait for an app preview to finish processing before setting its frame time code

* [spaceship] wait for the video delivery state too, and stop waiting for an app preview after a timeout

assetDeliveryState is deprecated on appPreviews, and videoDeliveryState has an
extra PROCESSING state. A preview is now done processing when every delivery
state it has is COMPLETE, and failed when either is FAILED, with that state's
errors.

Waiting for processing now stops after 20 minutes, which
SPACESHIP_PREVIEW_PROCESSING_TIMEOUT can raise, and raises with the last states
seen. In verbose mode each poll logs both states.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
- [Julow/Unexpected-Keyboard](https://github.com/Julow/Unexpected-Keyboard) [1](https://github.com/Julow/Unexpected-Keyboard/commits): Remove the Internet permission (#1510)

* Download dictionaries using the browser

Clicking on a dictionary download button no longer triggers a download
but opens the browser.
The user must then import the dictionary using a file picker.

The goal is to remove the Internet permission, which is not legitimate.

* Utils.read_all_bytes: Properly close the streams

* List installed dictionaries at the top

To more easily see what's installed and to avoid uninstalling by
mistake.

* Fix invisible download button

* Remove the Internet permission

* Add instruction to download dictionaries
- [Snapchat/Valdi](https://github.com/Snapchat/Valdi) [1](https://github.com/Snapchat/Valdi/commits): Internal Change

GitOrigin-RevId: 11d7fe00859324fad058bbe8a06de656497b7114

## [c-plus-plus](https://github.com/topics/c-plus-plus), [shaders](https://github.com/topics/shaders)
- [AcademySoftwareFoundation/OpenShadingLanguage](https://github.com/AcademySoftwareFoundation/OpenShadingLanguage) [2](https://github.com/AcademySoftwareFoundation/OpenShadingLanguage/commits): test: Add fmod cases to icx derivs ref output (#2240)

PR #2205 (fixing fmod derivs) changed ref output for the "derivs"
test, but we never updated the ref output that's only used for
Intel CPUs when built by icx. It took a while before luck of the
draw got us one of those runners. This patch updates the special
ref output for that combination.

Assisted-by: Claude Code / Claude Opus 5.5

Signed-off-by: Larry Gritz <lg@larrygritz.com>
- [patriciogonzalezvivo/glslViewer](https://github.com/patriciogonzalezvivo/glslViewer) [2](https://github.com/patriciogonzalezvivo/glslViewer/commits): documentation

## [claude-code](https://github.com/topics/claude-code)
- [slopus/happy](https://github.com/slopus/happy) [41](https://github.com/slopus/happy/commits): Private tasks: Shared | Private in new work's bar

The single Private lock becomes a native two-mode segmented control,
Shared (people glyph, picked by default) | Private (lock glyph): a
UISegmentedControl in the navigation bar on iOS, Material 3's
SingleChoiceSegmentedButtonRow in the top app bar on Android. Each
segment is read by its name alone. 'Shared' is added in all ten
languages in place of the toggle's 'On'.
- [jandyx/muster](https://github.com/jandyx/muster) [15](https://github.com/jandyx/muster/commits): ci: trim checks to two platform jobs
- [DIYgod/pinky](https://github.com/DIYgod/pinky) [9](https://github.com/DIYgod/pinky/commits): chore(release): 2026.1218.4

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

## [deep-learning](https://github.com/topics/deep-learning)
- [mlfoundations/open_clip](https://github.com/mlfoundations/open_clip) [14](https://github.com/mlfoundations/open_clip/commits): Merge pull request #1318 from mlfoundations/training-losses

Update distributed CLIP and SigLIP losses, contrastive precision and training intervals
- [EthicalML/awesome-production-machine-learning](https://github.com/EthicalML/awesome-production-machine-learning) [7](https://github.com/EthicalML/awesome-production-machine-learning/commits): Add Off Grid AI Mobile to Industry Strength Natural Language Processing (#857)

## [embedded-systems](https://github.com/topics/embedded-systems)
- [wasmi-labs/wasmi](https://github.com/wasmi-labs/wasmi) [4](https://github.com/wasmi-labs/wasmi/commits): Avoid parsing function locals twice (#2179)

* avoid parsing function locals twice

* add changelog follow-up entry
- [HQarroum/awesome-iot](https://github.com/HQarroum/awesome-iot) [2](https://github.com/HQarroum/awesome-iot/commits): Merge pull request #192 from Zacarias-thequimo/patch-1

Add ESPHome to Frameworks

## [esp32](https://github.com/topics/esp32)
- [schreibfaul1/ESP32-audioI2S](https://github.com/schreibfaul1/ESP32-audioI2S) [7](https://github.com/schreibfaul1/ESP32-audioI2S/commits): Merge pull request #1476 from gitarzysta/aac-garbage-crash

HLS with fMP4 segments: no crash in the AAC decoder, and the playlist is refused
- [rmk-rs/rmk](https://github.com/rmk-rs/rmk) [4](https://github.com/rmk-rs/rmk/commits): Merge pull request #1575 from rmk-rs/daily_review/20261218-test-raw-values

test(rynk): drop raw command self-roundtrip
- [xinnan-tech/xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server) [4](https://github.com/xinnan-tech/xiaozhi-esp32-server/commits): Merge pull request #3628 from xinnan-tech/test-report

fix: 上报队列满时丢最旧保留最新，修复并发取空竞态
- [platformio/platformio-core](https://github.com/platformio/platformio-core) [3](https://github.com/platformio/platformio-core/commits): Protect PIO Home from other local users and from web pages (#5616)

PIO Home's RPC reads and writes the user's files and runs programs, and
two gaps let others reach it:

- The IDE passes the session ID to `pio home --session-id`, and on Linux
  any user of the computer can read a process's command line. Another
  user could take the ID and drive PIO Home as the developer. Accept the
  ID in the PLATFORMIO_HOME_SESSION_ID environment variable as well, and
  drop the variable before PIO Home starts other programs.
- Browsers let any page open a WebSocket to 127.0.0.1, and plain
  `pio home` served the RPC without a session at the default port 8008.
  Refuse a WebSocket whose Origin isn't PIO Home's own, and, on a
  loopback server, a Host that isn't a loopback name (DNS rebinding).
  Refuse a shutdown request sent cross-site; the IDE's own shutdown
  sends no Origin or Sec-Fetch-Site and keeps working.

Plain `pio home` now uses a random session ID, so it is never open at
`/`. When the port is taken, it no longer opens a URL it can't know.

`core.exec` passed the client's `spawn` options to the process start,
which let a client pick the executable and environment; take only `cwd`,
the one option PIO Home needs.
- [crosspoint-reader/crosspoint-reader](https://github.com/crosspoint-reader/crosspoint-reader) [2](https://github.com/crosspoint-reader/crosspoint-reader/commits): feat: Hide "My Clippings.txt" and "crash_report.txt" from Library, Cover Grid, and "Next Book" suggestions (#4471)
- [arendst/Tasmota](https://github.com/arendst/Tasmota) [1](https://github.com/arendst/Tasmota/commits): Fix HRG15 stops reporting data some minutes after a restart (#25422)
- [espressif/arduino-esp32](https://github.com/espressif/arduino-esp32) [1](https://github.com/espressif/arduino-esp32/commits): feat(openthread): adds backcompatibility from IDF 5.3 to 6.1.1 (#13263)

* feat(openthread): adds backcompatibility from IDF 5.3 to 6.1.1

* fix(openthread): set correct otInstanceIsInitializedCompat for API version 630

Updated compatibility check for otInstanceIsInitialized() to support OpenThread API version 630 and above.

* fix(openthread): Add compatibility function for deprecated otInstanceIsInitialized

Define a compatible version of otInstanceIsInitialized for older OpenThread versions due to deprecation.

Co-authored-by: Copilot Autofix powered by AI <175728472+Copilot@users.noreply.github.com>

* fix(openthread): fixes duplicated commentaty

Removed deprecated otInstanceIsInitialized() references and added compatibility function for OpenThread API version 630 and above.

* fix(othread): typo

* fix(othread): Remove unnecessary openthread/version.h include

Removed inclusion of openthread/version.h as it is no longer needed due to API changes.

* ci(pre-commit): Apply automatic fixes

---------

Co-authored-by: Copilot Autofix powered by AI <175728472+Copilot@users.noreply.github.com>
Co-authored-by: pre-commit-ci-lite[bot] <117423508+pre-commit-ci-lite[bot]@users.noreply.github.com>

## [go](https://github.com/topics/go), [live-reload](https://github.com/topics/live-reload)
- [air-verse/air](https://github.com/air-verse/air) [3](https://github.com/air-verse/air/commits): fix: stop polling a watch when it is removed (#979)

* fix: stop polling a watch when it is removed

* fix: wait for poll watch goroutine to exit on remove

* fix: keep watch when directory is restored before Remove is handled

* fix: continue walk past already-watched directories
- [xyproto/algernon](https://github.com/xyproto/algernon) [1](https://github.com/xyproto/algernon/commits): Update dependencies

## [golang](https://github.com/topics/golang)
- [d2lang/d2](https://github.com/d2lang/d2) [13](https://github.com/d2lang/d2/commits): Merge pull request #3491 from d2lang/fix/parallel-branch-order

TALA: swap parallel routes to clear branch crossings

- sent from alixander's Codex
- [nadoo/glider](https://github.com/nadoo/glider) [8](https://github.com/nadoo/glider/commits): fix(http): preserve chunked request framing (#451)
- [electrikmilk/cherri](https://github.com/electrikmilk/cherri) [3](https://github.com/electrikmilk/cherri/commits): Update version number
- [esimov/pigo](https://github.com/esimov/pigo) [3](https://github.com/esimov/pigo/commits): Upgraded build version number
- [xo/dbtpl](https://github.com/xo/dbtpl) [3](https://github.com/xo/dbtpl/commits): Publish releases to Homebrew, apt and rpm

homebrew.yml keeps Formula/dbtpl.rb in xo/homebrew-xo at the latest
release. apt.yml and rpm.yml build a deb and an rpm package from the static
archive of each release, and publish them to apt.xoxo.sh and rpm.xoxo.sh.
Those are one repository for every program of xo, so the two workflows are
copies of the ones of zuzu that share it: a run writes and deletes only the
files of dbtpl, and indexes every program. The workflows run every 12 hours,
at the minutes 7, 47 and 57.

D031 records the decision. The README says how to install dbtpl with
Homebrew.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
- [segmentio/kafka-go](https://github.com/segmentio/kafka-go) [2](https://github.com/segmentio/kafka-go/commits): fix(deps): upgrade root and nested modules; raise go to 1.26.0 (#1466)

* fix(deps): raise go to 1.26.0 and bump x/net, x/text, klauspost/compress

x/net >= 0.60.0 (Critical CVE-2026-78663) requires go >= 1.26.0, so the go directive must be raised. Needs owner sign-off: breaking for consumers on older Go.

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>

* fix(deps): bump nested modules (sasl/*, examples/*) to fixed dependency versions

Bumps kafka-go to v0.4.51 and x/crypto, x/net, x/text, klauspost/compress,
yaml.v3 in sasl/aws_msk_iam, sasl/aws_msk_iam_v2 and the four example
modules. Their go directives rise to 1.26.0 because x/net v0.62.0 requires it.
consumer-mongo-db moves from the archived github.com/mongodb/mongo-go-driver
v0.3.0 to go.mongodb.org/mongo-driver v1.17.4 (mongo.Connect now takes
options.Client().ApplyURI).

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>

* fix(deps): pin toolchain go1.26.11 in nested modules

Their go directive is 1.26.0, which Xray reads as the stdlib version; the
toolchain line (as in the root module) records the patched release.

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>

* chore: drop toolchain directive from all modules

The scan result is the same with and without it when Go 1.26.11 is the
installed toolchain, and the line forces toolchain downloads on consumers.

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>

* fix(deps): bump x/net to v0.64.0 and compress to v1.20.5; use Go 1.26.12 in CI

Fixes the findings published after the earlier bumps: x/net CVE-2026-97044 and
CVE-2026-97047, klauspost/compress CVE-2026-116591, and the Go 1.26.11 standard
library CVE-2026-97044, CVE-2026-97047 and CVE-2026-97048 (fixed in 1.26.12).
All seven modules updated; toolchain directive left out.

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>

---------

Co-authored-by: Eric Rushing <eric.rushing@segment.com>
Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>
- [wader/fq](https://github.com/wader/fq) [2](https://github.com/wader/fq/commits): Merge pull request #1478 from wader/decode-shared-buf

decode: More correctly share read buffer
- [ClickHouse/clickhouse-go](https://github.com/ClickHouse/clickhouse-go) [1](https://github.com/ClickHouse/clickhouse-go/commits): fix(http): reject HTTP redirects (#2370)

* fix(http): reject HTTP redirects by default

* fix(http): reject redirects in transport before Location parsing
- [daptin/daptin](https://github.com/daptin/daptin) [1](https://github.com/daptin/daptin/commits): Verify TLS for ACME certificate issuance

Require TLS 1.2 and authenticate the ACME server using system trust. Return from client initialization failures before proceeding to issuance.

Addresses GHSA-694c-53gm-4f4q.
- [tidwall/gjson](https://github.com/tidwall/gjson) [1](https://github.com/tidwall/gjson/commits): Use decoded keys for ForEachRaw

See #408

## [iot](https://github.com/topics/iot)
- [thingsboard/thingsboard](https://github.com/thingsboard/thingsboard) [24](https://github.com/thingsboard/thingsboard/commits): Merge branch 'rc'
- [theyosh/TerrariumPI](https://github.com/theyosh/TerrariumPI) [10](https://github.com/theyosh/TerrariumPI/commits): Update CHANGELOG

## [llm](https://github.com/topics/llm)
- [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) [889](https://github.com/NousResearch/hermes-agent/commits): Merge pull request #172921 from NousResearch/fix/gateway-media-delivery-attach-claude

fix(gateway): keep Codex home files out of replies and uploads
- [unslothai/unsloth](https://github.com/unslothai/unsloth) [198](https://github.com/unslothai/unsloth/commits): [Bug] AMD: Unsloth Studio fit badges keep memory free for the OS on APUs, so a "fits" model no longer OOM-kills the desktop (#23727)

* Unsloth Studio: keep an OS reserve in GGUF fit badges on non-Apple unified-memory pools

On a Strix Halo, iGPU or DGX Spark the OS lives in the same pool the fit
badge measures against, so a quant read green up to the 97% VRAM Budget and
left nothing for the system (#13947). Feed min(pool, free) - max(2 GiB, 20%)
(the backend's unified_memory reserve) into unifiedLoadBudgetGb, so past it
the existing Tight fit warning applies. Carve-out, discrete and mixed hosts
are unchanged. The tight-fit hint no longer says 'this Mac'.

* Unsloth Studio: keep the APU OS reserve with a BIOS carve-out; credit only a measured unload

* Unsloth Studio: never credit a system-wide used reading to a shared-pool unload

* Unsloth Studio: take the APU OS reserve out of host RAM, not a GTT pool capped below it

* Reduce comments
- [yetone/magpie](https://github.com/yetone/magpie) [139](https://github.com/yetone/magpie/commits): settings: a routing card's hidden lines are this computer's own, never brought in by a sync

chen on Discord (v0.1.6712, Docker, web UI from the LAN): the routing
groups' Tokens row and saving line, hidden with Hide this line, came
back after updates, and Settings › General › Advanced › Savings on group
cards turned On didn't bring the line back after a refresh.

Cause: the six switches behind those lines (NoSavings, NoSavingsCard,
NoSavingsPanel, NoGroupSavings, NoGroupTokens, NoNameLinks) were synced
settings, not this computer's own (Settings.KeepOwn). A sync pull, a
join, an Undo or a Restored backup (backup.Restore keeps only KeepOwn
from the settings here) wrote another copy's values over them: a hide
made here was undone by a copy that had the lines shown, and an On made
here was undone by a copy that had them hidden. The hashes counted them
too, so a hide here was a change pushed to the others.
KeepOwn now keeps all six, as it keeps the menu bar's (yoooo's tray
usage came back from another box the same way), and hashes blank them.

Not reproduced from a plain update: in a sandbox HOME, `magpie web` of
one version with the flags saved, swapped for another binary over the
same config folder, kept every flag, and the page drew without the
lines. No migration, settings default, env override of the config
folder, Settings page save (prefsKeep + settingsapi.Merge) or boot.js
cache changes them. So this fixes the one path found that undoes either
switch; if chen's box doesn't sync or restore, the cause is still open.

What happens to chen's state: a flag saved on this box stays as saved.
A line that came back was un-hidden by a copy brought in; hide it once
more and it now stays.

Tests: TestCardLinesStayOnEachComputer (davsync: b joins with its lines
hidden and keeps them, its hide pushes nothing, a's later change comes in
without them, and a's hide doesn't hide b's again after b's On) and
TestCardLinesAreThisComputers (settings: KeepOwn keeps each of the six).

Run on mote at 2f3f3ca319 + this change: gofmt -l; go vet with GOOS
linux, windows and darwin for settings, davsync and backup; go test
-count=1 of internal/settings, davsync, backup and settingsapi (ok) and
internal/gui (every settings test ok; 15 real-window AppKit tests killed
at their 20-120s bars at load ~45-70, the filed #2645/#4125/#6919/#5786/
#4924/#1936, none reads settings). The full ./... suite was not run:
mote had ~100 runs waiting on its suite lock (some 8h) and mica was at
load 60 of 12 cores. KeepOwn's only callers are davsync and backup, both
run above. No GUI asset changed, so no Playwright file is reachable.

Rebased onto 53fb3613d3 (4 commits, none in settings, davsync, backup
or settingsapi) and run there on mote: go build ./..., and the
TestCardLines, TestSync, Kept/KeepOwn and Budget tests of settings,
davsync, backup and gui, all ok.

Broken by hand: with the two KeepOwn lines taken out, both tests are
red (settings: "another computer's hide came in", davsync: "b joining:
theme dark, lines hidden [false ...]"); green with them back.

Not tried: chen's Docker box; the full ./... suite; whether chen syncs or restored a backup;
a real WebDAV/S3/GitHub server (the fake DAV of TestSync stands in).

Reported by chen on Discord.
- [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code) [113](https://github.com/QwenLM/qwen-code/commits): test(integration-tests): mock core SessionService leaf module in export artifact contract test (#21332)
- [BerriAI/litellm](https://github.com/BerriAI/litellm) [112](https://github.com/BerriAI/litellm/commits): fix(guardrails): replace NUL with a space in the guard_input sent to CrowdStrike AIDR (#59097)

* fix(guardrails): strip NUL from the guard_input sent to CrowdStrike AIDR

AIDR rejects any guard_input string holding U+0000, so with fail_on_error on
by default a Claude Code tool result or message with a NUL failed the request
with a 400 before it reached the model. Strip NUL from the copy sent to AIDR.
The model still gets the original request.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* test(guardrails): use a non-secret api key placeholder in the AIDR NUL test

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* refactor(guardrails): reuse safe_json_structure to strip NUL from the AIDR payload

Replaces the new unbounded recursive helper, which the recursive_detector
code-quality check rejects, with the shared depth-bounded walker that already
strips NUL from strings and keys.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* fix(guardrails): keep AIDR scanning tool text nested past the depth bound

safe_json_structure replaces anything past DEFAULT_MAX_RECURSE_DEPTH with a
marker string, so tool schema text nested that deep never reached AIDR while
the model still got it. Walk the payload with a depth-bounded helper that
leaves deeper values unchanged instead.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* test(guardrails): nest the deep tool schema below pydantic's own dump limit

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* fix(guardrails): send AIDR a space for each NUL so neighbouring fields stay apart

Deleting NUL glued NUL-separated fields together, so a value like an SSN
in env -0 style tool output could reach the model without being redacted.
A space keeps the fields apart and keeps text offsets unchanged.

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
- [kortix-ai/CompanyOS](https://github.com/kortix-ai/CompanyOS) [69](https://github.com/kortix-ai/CompanyOS/commits): docs(learnings): typecheck every package after the last edit, a test-only edit included (#14802)
- [CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio) [68](https://github.com/CherryHQ/cherry-studio/commits): fix(messages): downgrade empty turns to terminal error with structured sentinels (#21340)

### What this PR does

Consolidates and rebuilds the empty-turn and terminal-error persistence
fixes (replacing #20713) on top of current `main`'s
`agent_session_message_part` and `ReplyLedger` architecture:

1. **Unified empty-turn downgrade (`PersistenceListener` +
`AiStreamManager`)**:
- Introduces `hasRenderableTurnContent` built on
`@shared/data/types/uiParts` (`isStaticHiddenPart`, `cherry.hidden`,
non-blank text/reasoning, visible plans, tools/files/media, and
completed manual compaction anchors; auto-compaction/skipped anchors do
not exempt an empty answer).
- Unless explicitly exempted (explicit `/compact` turns on non-headless
interactive agent sessions), an empty `onDone` (zero chunks or
non-renderable parts only) is downgraded to **`status: 'error'`** with a
structured local sentinel (`i18nKey: 'turn.no_content'`, `errorSource:
'local'`), preventing silent blank `success` rows and preventing
ordinary-chat `pending` placeholders from being stranded.
- Re-runs `prepareMessage(withError, 'error')` before persistence so
`ReplyLedger` / `partBody` writes the `data-error` part into
`agent_session_message_part`; skips `forkAnchor` capture and
`afterPersist` auto-rename; keeps ordinary-chat rows eligible for
`resetAssistantForRetry`.
- Propagates the downgrade inside `AiStreamManager.dispatchToListeners`
so `WebContentsListener`, `TopicMessageProjection`,
`ChannelAdapterListener`, `AgentSessionRuntimeTerminalListener`, and
`_onConversationUnsuccessful` observe `error`, and stops ordinary chat
from chaining pending steers onto an errored turn.
- Updates `AgentSessionRuntimeTerminalListener.onError` to always call
`markTurnTerminal(..., 'error', ...)` so chained follow-ups /
`run-handoff` cannot deadlock when an empty turn downgrades while
`isTopicDone === false`.
2. **Structured sentinels on all 6 P3 zero-part error writers**:
- Adds `src/main/data/services/utils/terminalSentinel.ts`
(`turn.no_content`, `turn.persist_failed`, `turn.orphaned_by_restart`,
`turn.interrupted`) with idempotent attachment.
- Updates `AgentSessionMessageService.markAssistantMessageTerminalError`
(preserving existing part IDs/positions via
`MessagePartBody.fromEntries` + `replaceAgentSessionMessagePartsTx`),
`AgentSessionMessageService.resolveCrashOrphanedMessages`,
`MessageService.markMessagesError`,
`MessageService.markAssistantMessageTerminalError` (preserving
`notifyAssistantRow`), `MessageService.copyPathRowsTx`, and
`AgentSessionRuntimeService.closeEntry` (skipping already-persisted
`settled` turns and attaching `reply.deliveryFailure.error` or
`turn.interrupted` when saving `error`).
3. **Legacy fallback, i18n, and docs**:
- Updates `agentMessageListAdapter.tsx` so whitespace-only
text/reasoning in legacy DB rows is treated as empty and legacy empty
`success` vs missing-part `error` rows receive distinct localized
fallback keys.
- Adds
`error.turn.{interrupted,no_content,orphaned_by_restart,persist_failed}`
across all 18 locales and updates
`docs/dev/references/ai/agent-session-runtime.md`.

Related: #18151; consolidates and supersedes #20713.

### Why we need it and why it was done in this way

Persisting empty turns as `status: 'success'` (or skipping ordinary-chat
persistence on zero chunks) left blank bubbles, frozen `pending`
placeholders, broken retry eligibility (`resetAssistantForRetry`),
invalid `forkAnchor` checkpoints, and false `outcome: 'success'`
cross-session deliveries. Downgrading once at the persistence boundary
with `status: 'error'` and structured `i18nKey` sentinels keeps DB
state, live subscribers, deliveries, and retry UX consistent across all
three backends (`agents-db`, `sqlite`, `temp`).

### Verification

- `pnpm exec oxfmt --check` & `pnpm exec oxlint --deny-warnings` on all
19 touched TS/TSX files — passed
- `pnpm typecheck:node` & `pnpm typecheck:web` — passed
- `pnpm i18n:check` (155,154 translations across 18 locales) — passed
- `pnpm docs:check` — passed
- `pnpm test:main` (16 files / 1,100 tests across `streamManager`,
`agentSession`, and `data/services`) — passed
- `pnpm test:renderer` (2 files / 189 tests:
`agentMessageListAdapter.test.tsx`, `ErrorBlock.test.tsx`) — passed

### Release note

```release-note
Downgrade empty assistant completions to terminal error state with clear localized diagnostics, and attach structured diagnostics when interrupted or failed turns are terminalized.
```

Signed-off-by: NatsUIJM <NatsUIJM@users.noreply.github.com>
Co-authored-by: NatsUIJM <NatsUIJM@users.noreply.github.com>
- [langgenius/dify](https://github.com/langgenius/dify) [53](https://github.com/langgenius/dify/commits): chore: follow multi-person branches forward when naming code owners (#48899)
- [gptme/gptme](https://github.com/gptme/gptme) [41](https://github.com/gptme/gptme/commits): docs(acp): show how to use gptme as an agent and a client (#6538)

* docs(acp): show both agent and client roles beyond editors

* docs(acp): clarify Python installation and credential forwarding

* docs(acp): align the FAQ, extras table and agent package guide
- [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) [23](https://github.com/OpenHands/OpenHands/commits): feat(factories): save the Overview layout in the automation service (#20867)

Co-authored-by: openhands <openhands@all-hands.dev>
- [google/adk-python](https://github.com/google/adk-python) [21](https://github.com/google/adk-python/commits): feat(vmaas): add pause and opt-in idle pause to AgentEngineEnvironment

Adds AgentEngineEnvironment.pause(), which pauses the sandbox but keeps the
environment initialized, so the next command resumes it. It waits for commands
already running, and commands sent while the pause is under way wait for it and
then resume the sandbox, so no command is cut off or run twice. A file read or
write of several commands counts as one operation, so a pause never lands
between its commands.

Adds an opt-in idle_pause_seconds parameter (default None) to
AgentEngineEnvironment.__init__(). When set, completing the last active
operation schedules a background pause after the sandbox has gone unused for
idle_pause_seconds, and the next command cancels it. Because the timer lives
in local process memory, use it only in single-process or sticky-session
deployments.

PiperOrigin-RevId: 1048458556
- [jundot/omlx](https://github.com/jundot/omlx) [19](https://github.com/jundot/omlx/commits): chore: bump version to 0.8.7
- [screenpipe/screenpipe](https://github.com/screenpipe/screenpipe) [13](https://github.com/screenpipe/screenpipe/commits): Bump app version to 2.7.222
- [jjang-ai/vmlx](https://github.com/jjang-ai/vmlx) [8](https://github.com/jjang-ai/vmlx/commits): Merge pull request #436 from Pybsama/fix/api-models-finite-float-and-timeout-validation

fix(api): reject non-finite floats and non-positive timeouts in request models
- [openai/openai-agents-python](https://github.com/openai/openai-agents-python) [6](https://github.com/openai/openai-agents-python/commits): feat: add an optional A2A Agent executor (#6670)

feat: expose Agents SDK runs through an optional A2A executor
- [Ephemeral-AI-Lab/layerfs](https://github.com/Ephemeral-AI-Lab/layerfs) [4](https://github.com/Ephemeral-AI-Lab/layerfs/commits): file calls: say a later Commit merges past --expected and --unchanged-since (#1306) (#1309)

A file call checks its guards against the head its private Workspace binds
to, and only there; a Commit that lands after the bind merges with the
change, and only that merge's Conflict refuses the call. The help for a
file call's --expected, --unchanged-since and --create, the SDK reference's
per-call rows, and the guard.rs module comment said otherwise.

- api/crates/layerfs-api/src/dispatch/guide.rs: the file calls get their
  own words for expected (write, edit, rm, mkdir, mv, cp, apply) and
  unchanged_since (the same but mkdir): checked when the call starts; a
  later Commit merges and refuses Conflict only where it cannot. Other
  calls keep theirs (branch publish and workspace commit are strict).
- docs/architecture/api/sdk/file.md: the 7 expected and 6 unchanged_since
  option rows say the same.
- engine/crates/layerfs-store-service/src/filesystem/change/guard.rs:
  comment only; a later Commit merges as a Workspace Commit does, and only
  a merge Conflict (ConflictKind) refuses the call: a writer of other
  lines of the same text file is merged, a .lww path is overwritten, and
  the same bytes added at a create path are not refused.
- file write --create gets the same correction in the help and the SDK
  row: the path is checked when the call starts.
- api/crates/layerfs-cli/tests/help/topics.rs: a test that the file
  guards' words say a later Commit merges and the strict calls' do not;
  it fails on the parent.

Production LOC: 282,003 -> 282,018 (delta +15)
  core     49,805 -> 49,805 (0)
  engine  127,147 -> 127,147 (0)
  control  90,552 -> 90,552 (0)
  api      14,499 -> 14,514 (+15)  layerfs-api +15
  reference absent (retired R9c; last counted 65,417 at tree 498dd1917812)
  Method: tools/production_loc.py --detail on parent 13bafe42bc and the staged tree

LayerFS-Branch: project/layerfs gh-1306-guard-words
LayerFS-Commit: 12f8a9a756b84026ef2a209e38c450da9373a8d582c802da44b7eeb04c6b14f0ee
LayerFS-Evidence: sha256:82c2a5f8a83d6e19aec892c415378a7c7475ba931eb54b01825e41458d0883aa
- [icip-cas/PPTAgent](https://github.com/icip-cas/PPTAgent) [1](https://github.com/icip-cas/PPTAgent/commits): docs: compare both review setups and recommend native multimodal models such as Sage (#266)

* docs: make Sage S2.1 Flash and multimodal review the default quick start

* docs: compare native multimodal review with a separate vision model

---------

Co-authored-by: zealww <175185623+zealww@users.noreply.github.com>
- [steel-dev/steel-browser](https://github.com/steel-dev/steel-browser) [1](https://github.com/steel-dev/steel-browser/commits): feat(session): add an option to end a session without relaunching the browser (#496)

## [macos](https://github.com/topics/macos)
- [LewisOrton/tailremote](https://github.com/LewisOrton/tailremote) [26](https://github.com/LewisOrton/tailremote/commits): Update GitHub issue templates with security notice and triage guidance
- [mattt/iMCP](https://github.com/mattt/iMCP) [8](https://github.com/mattt/iMCP/commits): Bump version to 1.10.0 (#461)
- [acsandmann/rift](https://github.com/acsandmann/rift) [7](https://github.com/acsandmann/rift/commits): fix: place a newly discovered foreground window on the selected empty display

When an app inventory discovers a new window before AXWindowCreated
fires, reuse the pointer placement path for a single new visible
standard window of a running foreground app when the command and pointer
displays agree and the selected workspace is empty, and dispatch
WindowFocused on the window's resolved post-move space.

Co-authored-by: Evan Ezell <evanezell595@gmail.com>
- [ly05010419/MacNativeGames](https://github.com/ly05010419/MacNativeGames) [7](https://github.com/ly05010419/MacNativeGames/commits): chore: shader lists, rows that came in during the 2026-12-18 evening round (totk +34, fefw +89, botw +4)

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
- [GeoPortApp/geoport-desktop](https://github.com/GeoPortApp/geoport-desktop) [1](https://github.com/GeoPortApp/geoport-desktop/commits): chore(broadcast): update Desktop broadcast message [gp-ops]

## [markdown](https://github.com/topics/markdown)
- [markedjs/marked](https://github.com/markedjs/marked) [6](https://github.com/markedjs/marked/commits): docs(demo): keep the header logo visible in dark mode (#4451)
- [foambubble/foam](https://github.com/foambubble/foam) [1](https://github.com/foambubble/foam/commits): Release

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

## [protocol-buffers](https://github.com/topics/protocol-buffers)
- [nanopb/nanopb](https://github.com/nanopb/nanopb) [3](https://github.com/nanopb/nanopb/commits): Add test case for nanopb_api_updater.py (#1247)

Convert the nanopb 0.4 version of examples/simple with the updater
script, and check that the result builds and runs with nanopb 1.0.
- [bufbuild/buf](https://github.com/bufbuild/buf) [1](https://github.com/bufbuild/buf/commits): CI delete .github/workflows/add-to-project.yaml (#4841)

## [python](https://github.com/topics/python)
- [esphome/esphome](https://github.com/esphome/esphome) [24](https://github.com/esphome/esphome/commits): [hoermann_hcp] Add second code owner (#24541)
- [vacanza/holidays](https://github.com/vacanza/holidays) [17](https://github.com/vacanza/holidays/commits): Update Kuwait holidays: add 2027 New Year and Isra' and Mi'raj changes (#4649)

Signed-off-by: Taza <info@taza.ae>
- [lakehq/sail](https://github.com/lakehq/sail) [13](https://github.com/lakehq/sail/commits): feat: improve Iceberg file pruning and gate identifier inference on identifier-fields.rely (#3359)
- [borb-pdf/borb](https://github.com/borb-pdf/borb) [9](https://github.com/borb-pdf/borb/commits): add implementation for radio_button.py
- [enactic/openarm](https://github.com/enactic/openarm) [9](https://github.com/enactic/openarm/commits): docs: Update the MuJoCo page for OpenArm 2.0 (#672)

The MuJoCo page still described OpenArm 1.0: it downloaded the MuJoCo
binaries, opened the 1.0 model by drag and drop, described the actuators
as torque-controlled, and said that a ROS 2 package would be available
after the v1 release.

This rewrites it for OpenArm 2.0:

* Try OpenArm Cell in the browser demo.
* Install the `openarm-mujoco` package from PyPI and open OpenArm Cell
with `openarm-mujoco-launch`. The default scene accepts joint position
targets.
* Open `v2/pedestal/pedestal_effort.xml` from the model repository for
direct arm torque control. Its arm actuators accept torques in N·m.
* Inspect the collision shapes of the arms and the Cell with the geom
groups of the viewer.
* ROS 2 integration is under development.
  
The OpenArm 1.0 example (the image, the video, and the drag-and-drop
steps) is removed. The 1.0 docs already have it at
`/1.0/simulation/mujoco`, and the page links to it.
  
The heading ID `#ros2-bridge-via-docker-and-websockets` is kept.
`#mujoco-tutorial` is removed with the 1.0 example, and no page in the
docs links to it.
  
The Simulation menu is still shown only for 1.0. Where to show this page
in the 2.0 docs will be decided separately.

---------

Co-authored-by: Sutou Kouhei <kou@clear-code.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
- [microsoft/ML-For-Beginners](https://github.com/microsoft/ML-For-Beginners) [8](https://github.com/microsoft/ML-For-Beginners/commits): [Notebooks] Clear obsolete warning outputs (#1136)

* [Notebooks] Clear obsolete warning outputs

Remove stale library warnings without changing lesson code or plots.

Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>

* [Notebooks] Restore current classifier metrics

Re-execute the Flask lesson classifier and retain its report, predicted labels and accuracy while dropping stale warnings.

Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>

---------

Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>
- [pymupdf/PyMuPDF](https://github.com/pymupdf/PyMuPDF) [8](https://github.com/pymupdf/PyMuPDF/commits): Docs: Adds PyMuPDF and pypdf comparison page.
- [KoljaB/RealtimeSTT](https://github.com/KoljaB/RealtimeSTT) [6](https://github.com/KoljaB/RealtimeSTT/commits): Merge pull request #355 from Chorispora/docs/clarify-external-pcm-sample-rate

docs: clarify sample-rate handling for external PCM
- [pyodide/pyodide](https://github.com/pyodide/pyodide) [5](https://github.com/pyodide/pyodide/commits): TST Refactor test-cpp-exceptions to build normal Python packages (#6664)
- [adafruit/circuitpython](https://github.com/adafruit/circuitpython) [4](https://github.com/adafruit/circuitpython/commits): Merge pull request #12122 from MakerClassCZ/picodvi-audio-flash-write

picodvi: fix hard fault when flash is written while I2S audio plays
- [chdb-io/chdb](https://github.com/chdb-io/chdb) [4](https://github.com/chdb-io/chdb/commits): Merge pull request #819 from dirtyvanity/fix/merge-row-order

Keep pandas merge row order for SQL joins of file sources
- [danielgatis/rembg](https://github.com/danielgatis/rembg) [3](https://github.com/danielgatis/rembg/commits): Warn when SAM's encoder or decoder falls back to CPU (#897)

SamSession builds its own encoder and decoder sessions instead of
inner_session, so the CPU fallback warning from BaseSession never ran
for it. Let _warn_on_provider_fallback check a list of sessions and
call it from SamSession with both.
- [arnegiacomo/fugleramme](https://github.com/arnegiacomo/fugleramme) [2](https://github.com/arnegiacomo/fugleramme/commits): chore(assets): add 10 Australian birds

- Acanthiza apicalis / Inland Thornbill
- Anthochaera paradoxa / Yellow Wattlebird
- Ceyx azureus / Azure Kingfisher
- Columba leucomela / White-headed Pigeon
- Daphoenositta chrysoptera / Varied Sittella
- Edolisoma tenuirostre / Common Cicadabird
- Myzomela obscura / Dusky Myzomela
- Petroica phoenicea / Flame Robin
- Ptilotula fusca / Fuscous Honeyeater
- Trichoglossus rubritorquis / Red-collared Lorikeet

All from the Kansas copy of Gould's Birds of Australia.
- [sherlock-project/sherlock](https://github.com/sherlock-project/sherlock) [2](https://github.com/sherlock-project/sherlock/commits): update link to site list
- [aceinnolab/Inkycal](https://github.com/aceinnolab/Inkycal) [1](https://github.com/aceinnolab/Inkycal/commits): Merge pull request #444 from aceinnolab/dependabot/pip/python-dependencies-3f780e0445

Bump icalendar from 7.3.2 to 7.3.3 in the python-dependencies group
- [coleifer/peewee](https://github.com/coleifer/peewee) [1](https://github.com/coleifer/peewee/commits): Remove implicit LIMIT 1 from .scalar(), refs #3068, fixes #3133
- [InstaPy/InstaPy](https://github.com/InstaPy/InstaPy) [1](https://github.com/InstaPy/InstaPy/commits): Update README.md
- [serhii-londar/open-source-mac-os-apps](https://github.com/serhii-londar/open-source-mac-os-apps) [1](https://github.com/serhii-londar/open-source-mac-os-apps/commits): Update README, repo stats and thumbnails

## [raft](https://github.com/topics/raft)
- [databendlabs/openraft](https://github.com/databendlabs/openraft) [10](https://github.com/databendlabs/openraft/commits): test: membership: check the serde decoders with property tests

# Summary

A new `serde_prop_test` module, built with the `serde` feature, checks
every decoder of this crate, in `serde_json` and in `bincode`:

- `ExplicitQuorumSet`, `GridQuorumSet`, `WeightedQuorumSet` and
  `HierarchicalQuorumSet` decode from any fields, invalid ones included,
  exactly when their `new()` accepts them, to the rule that it builds. A
  `ThresholdQuorumSet` decodes unless its quorum size is 0.
- A `ThresholdMembership` decodes exactly when each write size is from 1
  to the voter count of its config and every voter has a node. One
  config decodes to the membership that `ThresholdMembership::new()`
  builds.
- A config of explicit, grid, weighted or hierarchical rules decodes
  only when it keeps the invariants of these memberships, which the test
  checks by enumerating every set of the 5 IDs that it draws from: every
  voter has a node, each rule accepts some set, and every read quorum
  meets every write quorum. A pair of rules that the constructor of the
  membership builds, with a node for each voter, decodes.

# Details

The rules of a generated config are random, or the pair that the
constructor derives, so the test covers configs that keep the
invariants and configs that break them. A pair that keeps them, but
that `intersects_with()` cannot prove to meet, may fail to decode, as
482f72ee4 chose.
- [canonical/dqlite](https://github.com/canonical/dqlite) [2](https://github.com/canonical/dqlite/commits): feat(perf): improve allocation pattern for wal frames (#937)

## [rust](https://github.com/topics/rust)
- [probe-rs/probe-rs](https://github.com/probe-rs/probe-rs) [13](https://github.com/probe-rs/probe-rs/commits): Let CommonCoreState hold values instead of references (#4925)
- [sigoden/dufs](https://github.com/sigoden/dufs) [7](https://github.com/sigoden/dufs/commits): feat(server): limit connections and add header timeouts (#821)

Add max-connections (default 1024; 0 unlimited), header-read-timeout
(default 30s), and tls-handshake-timeout (default 10s) advanced settings.

Enforce a shared connection semaphore across TCP, TLS, and Unix socket
listeners, including TLS handshakes. Enable HTTP/1 header read timeouts and
bound hyper-util's protocol detection phase so idle or slow-header clients
cannot hold connections indefinitely without affecting slow transfers.
- [tokio-rs/tracing](https://github.com/tokio-rs/tracing) [6](https://github.com/tokio-rs/tracing/commits): tracing: show how to start a new root span (#3717)

## Motivation

The `span` module shows how to choose a different parent, but not how to start a new trace while another span is entered.

## Solution

Extend the existing example with `span!(parent: None, ...)` to show how to create an independent root span. No runtime behavior changes.

Checked the two ancestry tests and the `tracing` crate doctests (86 passed, 6 ignored). The new example also rendered in the local documentation build.

Fixes #2485.
- [mozilla/sccache](https://github.com/mozilla/sccache) [4](https://github.com/mozilla/sccache/commits): ci: build the benchmarks two jobs at a time (#3138)

The memory and simulation benchmark jobs regularly fail in "Build
benchmarks" with "The runner has received a shutdown signal": 11 of the
last 60 runs, on main too. The release profile, which benches inherit,
uses LTO and one codegen unit, and on the 4 CPU runner cargo builds the
sccache library, binaries and benchmarks four at a time. Measured
locally, that peaks at about 16.8 GB of rustc memory, more than the
runner's 16 GB; with two jobs it peaks at about 13.8 GB.

The code that is benchmarked doesn't change.
- [rust-ml/linfa](https://github.com/rust-ml/linfa) [4](https://github.com/rust-ml/linfa/commits): fix(bayes): compute naive Bayes log-probabilities with logsumexp (#497)
- [ast-grep/ast-grep](https://github.com/ast-grep/ast-grep) [2](https://github.com/ast-grep/ast-grep/commits): fix(config): report empty transform argument values as syntax errors (#3189)
- [lsd-rs/lsd](https://github.com/lsd-rs/lsd) [2](https://github.com/lsd-rs/lsd/commits): docs: fix dead Hack Nerd Font link in README (#1264)

The PuTTY/KiTTY FAQ links to `patched-fonts/Hack/Regular/complete/Hack
Regular Nerd Font Complete Mono Windows Compatible.ttf` in the
nerd-fonts repository. That path returns 404 because Nerd Fonts renamed
its font files and flattened the folder.

The link now points to
`patched-fonts/Hack/HackNerdFontMono-Regular.ttf`, the Mono variant with
single-width icons, which is what the FAQ asks for. The link text is
updated to match.

Checked with curl: the old URL returns 404 and the new URL returns 200.

#### TODO

- [x] Update README (if applicable)
- [rust-itertools/itertools](https://github.com/rust-itertools/itertools) [2](https://github.com/rust-itertools/itertools/commits): fix: fuse the source iterator in flatten_ok

Treat a source gap as exhaustion, matching the standard flatten adaptor and preventing out-of-order results when switching iteration directions. Restore the specialized folds.
- [google/comprehensive-rust](https://github.com/google/comprehensive-rust) [1](https://github.com/google/comprehensive-rust/commits): Add the Everyday Unsafe course (#3378)

This is a two-day course on reading, writing, and reviewing the sort of
unsafe code that a dev will run across in everyday unsafe Rust
development.

Its development was supported by a contract between
[explain.rs](https://explain.rs) and Google.

It does not aim to be an authoritative source on safety in Rust or to
get into the nuance of all details of unsafe Rust, but rather the 80% of
typical unsafe that can be simply reasoned about.

- **Day 1** goes over what `unsafe` means, UB, unsafe v. unsound, and
safety docs themselves. It builds the infrastructure for...
- **Day 2** goes over the most common rules of unsafe Rust: type
validity, initialization, panics and leaks, raw pointers, aliasing,
`Send`/`Sync`, borrow lifetimes, ABI, pinning, FFI, and reviewing an
unsound diff.

Exercises with solutions are included in every section. Loose speaker
notes are throughout.

- It has been demo'd at Google twice, in November and December 2026. I
intend to demo it further and use these teaching sessions to improve the
course content in follow-up PRs.
- `theme/miri.js` adds Miri and optimized-run buttons to everyday-unsafe
code blocks.
- Tested with `mdbook build` and ran code samples locally under Miri.
- [google/wasefire](https://github.com/google/wasefire) [1](https://github.com/google/wasefire/commits): Make markdownlint hermetic (#1193)

## [s3](https://github.com/topics/s3)
- [Altinity/clickhouse-backup](https://github.com/Altinity/clickhouse-backup) [4](https://github.com/Altinity/clickhouse-backup/commits): Merge pull request #1739 from Totara-thib/ci-token-scopes

ci: token writes only in the ghcr.io and release jobs, checkouts without credentials, actions.lock
- [benbjohnson/litestream](https://github.com/benbjohnson/litestream) [2](https://github.com/benbjohnson/litestream/commits): fix(s3lease): send unquoted ETags for Hetzner conditional PUTs (#1728)

## [swift](https://github.com/topics/swift)
- [Beingpax/VoiceInk](https://github.com/Beingpax/VoiceInk) [8](https://github.com/Beingpax/VoiceInk/commits): Don't focus the search field when the window opens
- [trycua/cua](https://github.com/trycua/cua) [7](https://github.com/trycua/cua/commits): fix(ci): ignore node_modules, .git and .venv when scanning Cargo manifests in the dependency-boundary test (#9767)

pnpm install places third-party Rust fixtures under node_modules, which the
walk counted as repository crates and failed test_client_dependency_boundary.
Prune installed-package and VCS directories during the walk, and add a
regression test showing real crates outside them are still discovered.
- [Clipy/Clipy](https://github.com/Clipy/Clipy) [5](https://github.com/Clipy/Clipy/commits): Move the screenshot history setting from Beta to Type (#844)
- [supabase/supabase-swift](https://github.com/supabase/supabase-swift) [4](https://github.com/supabase/supabase-swift/commits): feat(typegen): make columns marked @hasDefault optional in Draft (#1981)

* feat(typegen): make columns marked @hasDefault optional in Draft

A NOT NULL column that a BEFORE INSERT trigger fills has no default, so
the generated Draft required it. postgrest-typegen now sets has_default
on a column whose comment has an @hasDefault line; the generator reads
it, and falls back to a non-null default_value for older documents.

The fixtures move to postgrest-typegen 0.9.0, which infers NOT NULL view
columns. Every column of a view that accepts inserts is now @Default, so
its Draft stays optional, as the TypeScript generator's view Insert does.

Refs SDK-3417

* docs(agents): note the tracked lock lease and fixture provenance

* test(typegen): refresh the fixtures from postgrest-typegen 0.11.0

Regenerate both fixtures from the postgrest-typegen/v0.11.0 tag, the first
release with has_default, and record the goldens again. The upstream
fixture gains a domain_columns table and a mood enum, so the model tests
count one more relation and one more enum.

Refs SDK-3417

* test(typegen): keep an update-only view column without a default

Also name the lease path in the restore command, and say that the fixture
refresh leaves the goldens to a separate record run.

Refs SDK-3417

* docs(agents): restore the lease from HEAD, index and working tree

Refs SDK-3417

* chore(typegen): stop the fixture refresh on uncommitted postgrest-typegen changes

provenance.json records only the sdk commit, so fixtures from a dirty tree
would name a commit that did not produce them.

Refs SDK-3417

* chore(typegen): check the sdk tree again before the fixture refresh writes provenance

Stop when git status fails, count untracked files whatever the git config
says, and record the commit read before introspection only if it is still
checked out at the end.

Refs SDK-3417

* chore(typegen): stage the refreshed fixtures until the sdk checks pass

Refs SDK-3417
- [MarkEdit-app/MarkEdit](https://github.com/MarkEdit-app/MarkEdit) [3](https://github.com/MarkEdit-app/MarkEdit/commits): ASSETCATALOG_COMPILER_SKIP_APP_STORE_DEPLOYMENT = YES (#1986)
- [consolelabs/hidden](https://github.com/consolelabs/hidden) [2](https://github.com/consolelabs/hidden/commits): chore(repo): keep agent folders local and move changelog fragments

Verdict: ready for Han to merge.
Proof: `repokit check` passes 33 of 33 controls; `git ls-files` shows nothing under `.claude`, `.codex`, `.cursor`, `.gemini` or `changelog.d`.
Risk: other clones lose the agent folders from disk on pull until they run `repokit sync`.
Needs Han: merge (protected and harness paths).

## What

Syncs the repo to repokit v0.12.0. Sets `agent_files = "local"` and `changelog_dir = ".changes/"` in `kit.toml`, so the repo root no longer shows `.claude`, `.codex`, `.cursor`, `.gemini` or `changelog.d`. No app code changes.

Untracked with `git rm --cached` (files stay on disk, now in the `.gitignore` block):
- `.claude/settings.json`, five `.claude/skills/*/SKILL.md`, `.codex/hooks.json`, `.gemini/settings.json`, `.cursor/rules/repokit.mdc` (repokit's own copies, plus their `.repokit/base` copies).
- `.claude/memory/MEMORY.md` and `.claude/memory/live-host-test-boundary.md` (team files repokit did not write).

Moved with `git mv`: `changelog.d/*` to `.changes/` (one fragment plus `README.md`).

Where the memory notes went:
- `live-host-test-boundary.md`: the rule is in the `Never` section of `AGENTS.md` (shortened, same meaning) and in full in the new `docs/team/host-tests.md`.
- `MEMORY.md` was only the index of that one note, so nothing else moved.

Rule text kept: app-hosted `HiddenTests` and launching `Hidden Bar.app` never run on the Mini host; only `HiddenBarTests` may run there; UI checks run in a Lume VM or CI.

Repokit v0.10.0 to v0.12.0 also updates the managed scripts, workflows, issue template and `docs/verification/README.md`. `AGENTS.md`, `TEAM-WORKFLOW.md` and `release.md` now say `.changes/`. The managed scripts keep their own `changelog.d` fallback, left as repokit ships it.

Other clones: after you pull this, run `repokit sync` to write the agent folders back.

## Demo

`repokit check` (final run):

```
Level: M2 enforced
warn: AGENTS.md agents_size_max: always-loaded agent text is 10416 B (soft limit 10000 B) (BLD-01)
warn: contributor-cold-start README.md has no runnable build or test command
Controls: 33 of 33 pass (profile public-app)
S1 Design 2/2, S2 Plan 2/2, S3 Build 8/8, S4 Verify 6/6, S5 Merge 5/5, S6 CI 6/6, S7 Release 4/4
```

The two warns are soft. The size warn counts the local agent folders on disk.

- [ ] This PR changes something users see, and the proof is above
- [x] This PR changes nothing users see

## Proof

`docs/verification/keep-agent-folders-local.md` (green run plus negative control) and the `repokit check` output above. CI runs the suites; no app tests run locally (host test boundary).

## Bookkeeping

no-board-row: repo housekeeping requested directly by the maintainer, no issue
- [FluidInference/FluidAudio](https://github.com/FluidInference/FluidAudio) [1](https://github.com/FluidInference/FluidAudio/commits): feat(asr/cohere): INT8 v5 decoder weights for 2.0 Nano q8 (#1237) (#1281)

## Summary

Part of #1237 (8-bit export). Nano's `q8` folder quantized the encoder
only; its v5 decoder step shipped FP16 weights (151 MB read per token).
`cohere_decoder_cache_external_v5_int8.mlmodelc` is the same graph with
per-channel symmetric INT8 weights in all 37 matrices (embedding / LM
head, self- and cross-attention, FFN), 144 MB → 72 MB, same inputs and
outputs. It ships next to the FP16 v5 in the Nano `q8` folder.

HF commit:
[`1293c4e2`](https://huggingface.co/FluidInference/cohere-transcribe-2.0-nano-coreml/commit/1293c4e296deb4c9a36e29d8cd45ab90a974e101)
(`q8/`; card
[`e7abe352`](https://huggingface.co/FluidInference/cohere-transcribe-2.0-nano-coreml/commit/e7abe35295a4d6e7cea3d8c81655f7223f10b31f)).
Quantization script and measurements: [model-lab
`models/cohere-transcribe-2.0-coreml`](https://github.com/Alex-Wengg/model-lab/tree/main/models/cohere-transcribe-2.0-coreml)
(`quant_decoder_int8.py`).

## Code

- `DecoderVariant.v5Int8` (static mask, takes the cross-attention K/V),
the default for 2.0 Nano. `loadModels` falls back to the FP16 v5 when
the file is missing (older downloads, the `f16` folder), then to v4 / v3
as before. CLI `--decoder-variant v5-int8`.
- `ModelNames`: Nano's default download takes the INT8 v5 in place of
the FP16 one; the 2.0 download is unchanged.
- `Cohere.md` section and Files row.

## Verification

- `swift test --filter Cohere`: 128 tests, 0 failures. swift-format 601:
no diff.
- `ModelHub.download` with this branch's file list fetches
`cohere_decoder_cache_external_v5_int8` and not the FP16 v5, loads it as
`v5Int8`, and transcribes the 28 upstream clips identically to the local
build.
- Loading with real files: a folder with both decoders loads `v5Int8`; a
folder without it logs the fallback and loads `v5`; an explicit
`v5-int8` without the file fails with `modelNotFound`.
- Accuracy, FP16 → INT8 v5:

| Set | FP16 | INT8 | Transcripts changed |
|---|---|---|---|
| LibriSpeech test-clean WER (2,620) | 2.17% | 2.17% | 11 |
| FLEURS en / fr / de / es WER (100 each) | 3.83 / 5.67 / 4.97 / 3.31% |
3.83 / 5.58 / 4.75 / 3.31% | 6 |
| 28 upstream clips, token-exact vs transformers | 26 | 24 | 2 (zh
comma, el article) |

- Speed on an M5 Pro: unchanged. 15 min LibriSpeech composite with word
timestamps, 16 alternating processes: decode 7.78 → 7.72 s; the decoder
step is the same on ANE, GPU and CPU. That machine is not bound by
weight reads; chips with less memory bandwidth (MacBook Air, iPhones)
are where halving the bytes per token can help.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Signed-off-by: Alex-Wengg <36247722+Alex-Wengg@users.noreply.github.com>
- [modelcontextprotocol/swift-sdk](https://github.com/modelcontextprotocol/swift-sdk) [1](https://github.com/modelcontextprotocol/swift-sdk/commits): fix: build the MCP target on Windows (#496)

* fix: build the MCP target on Windows

OAuthURLValidator imported no socket API on Windows, and Windows has no
inet_aton. Import WinSDK there, and read the numbers-and-dots notation
with parseNumbersAndDots, which follows glibc's inet_aton and Windows'
inet_addr. Other platforms keep inet_aton, so the check still reads a
host the way their resolver does.

* docs: point the IPv4 doc comments to numericIPv4Address

* test: compare parseNumbersAndDots with glibc's inet_aton

* ci: build the MCP target on Windows

* test: share the parser test inputs with the glibc comparison

* ci: say what the Windows job's pin covers

* docs: note the Windows build in VERSIONING.md

* refactor: trim and filter the host once, in numericIPv4Address
- [quoid/userscripts](https://github.com/quoid/userscripts) [1](https://github.com/quoid/userscripts/commits): ci: add manual workflow dispatch for debug

## [usb](https://github.com/topics/usb), [usb-host](https://github.com/topics/usb-host)
- [hathach/tinyusb](https://github.com/hathach/tinyusb) [20](https://github.com/hathach/tinyusb/commits): README: add CH569 and CH32H417, show max USB speed per family (#4716)

* README: add CH569 and CH32H417, replace Highspeed with Max Speed column

* README: drop redundant legend text, order WCH drivers slow to fast

* README: move the speed legend above the CPU table
- [cherry-embedded/CherryUSB](https://github.com/cherry-embedded/CherryUSB) [1](https://github.com/cherry-embedded/CherryUSB/commits): fix(security): fix many security vulnerabilities

Signed-off-by: sakumisu <1203593632@qq.com>

## [wearable](https://github.com/topics/wearable), [wearables](https://github.com/topics/wearables)
- [OpenStrap/edge](https://github.com/OpenStrap/edge) [137](https://github.com/OpenStrap/edge/commits): Merge pull request #1338 from paradix86/feat/italian-exercise-names

Italian names for every exercise
- [Mentra-Community/MentraOS](https://github.com/Mentra-Community/MentraOS) [51](https://github.com/Mentra-Community/MentraOS/commits): Mentra QC: the pairing hint is a 5 s hold on Mentra Live 2, three presses on Mentra Live 1 (#3511)

Co-authored-by: PhilippeFerreiraDeSousa <philippe@mentraglass.com>
GitOrigin-RevId: 0cb848217306cb38ffd58ae88b6de947564e38c0

## Other
- [SecretiveShell/Awesome-llms-txt](https://github.com/SecretiveShell/Awesome-llms-txt) [300](https://github.com/SecretiveShell/Awesome-llms-txt/commits): Merge pull request #801 into master

Add 2 new URL(s) and normalize the index.
- [earendil-works/pi](https://github.com/earendil-works/pi) [270](https://github.com/earendil-works/pi/commits): feat(pi-roam): open compaction summaries and handoff notes in read-only tabs
- [lancedb/lancedb](https://github.com/lancedb/lancedb) [128](https://github.com/lancedb/lancedb/commits): fix(python): serialize Python objects in Map JSON columns (#6324)

## Summary

Writing Python `dict` or `list` values into `Map<K, JSON>` columns now
serializes nested JSON objects before Arrow conversion, matching
existing struct, list, and read-side (`to_list(parse_json=True)`)
behavior in both LanceDB Embedded and LanceDB Enterprise.

Previously, `_JsonSerializationPlan` and `_serialize_json_value` only
traversed struct and list containers and returned `None` for
`pa.types.is_map`. As a result:

- `create_table` and `add` failed on Python objects inside `Map<K,
JSON>` columns instead of JSON-encoding them.
- `mode="overwrite"` on a `Map<K, JSON>` column silently replaced
`lance.json` with an inferred struct type when given non-null Python
dicts via an iterator.
- `mode="overwrite"` with all-null row or DataFrame inputs dropped
`item_field` metadata (`lance.json`) because `_map_input_type` stripped
field metadata and `pa.array(..., type=map_type)` drops map child
metadata in PyArrow.
- `_preserve_overwrite_field` lost `Map<K, JSON>` typing on all-null
fallback because `_json_serialization_plan` returned `None`.

## Changes

- `python/python/lancedb/table.py`:
- Extended `_JsonSerializationPlan` with `map_key` and `map_item`
optional plans.
- Updated `_json_serialization_plan` to recurse into
`field.type.key_field` and `field.type.item_field` for
`pa.types.is_map`.
- Updated `_json_text_field_from_plan` to reconstruct
`pa.map_(key_field, item_field, keys_sorted=field.type.keys_sorted)`.
- Updated `_serialize_json_value` to serialize JSON values inside both
Python `dict` mappings (`{k: v}`) and Arrow-style entry sequences (`[(k,
v), ...]`, `(("k", v),)`), passing through pre-serialized JSON strings,
`None` entries, and malformed entries unchanged without mutating caller
inputs.
- Updated `_preserve_overwrite_field` to preserve `key_field`,
`item_field`, and `keys_sorted` on map fields.
- Updated `_map_input_type` and `_set_map_columns` to preserve map child
field metadata and `keys_sorted` on all-null and null-item overwrite
inputs, working around PyArrow dropping map child metadata in
`pa.array(..., type=map_type)`.
- `python/python/tests/test_table.py`:
- Added `test_json_serialization_plan_handles_map_fields`,
`test_serialize_json_value_map_cases`,
`test_create_and_add_python_objects_in_map_json`, and
`test_add_nested_map_json_containers`.
- Covered `dict` and `list[tuple]` inputs, pandas DataFrames,
pre-serialized string passthrough, null entries, `Map<K, Struct<JSON>>`,
`List<Map<K, JSON>>`, `Map<K, List<JSON>>`, `map_key` serialization,
`keys_sorted` preservation, and `_preserve_overwrite_field` on
`pa.null()`.
- `python/python/tests/test_overwrite_schema.py`:
- Extended `test_overwrite_preserves_nested_json` to cover `map` and
verify `lance.json` metadata is preserved.
- Added `test_overwrite_all_null_map_json_preserves_schema` for `rows`,
`dataframe`, and `iterator` in both sync and async modes.

## Parity and Downstream Callers

- Both `Table` and `AsyncTable` in LanceDB Embedded and LanceDB
Enterprise route through `_serialize_json_values` in
`python/python/lancedb/table.py` (`RemoteTable` delegates `add` to
`AsyncTable`), so this fix applies uniformly with no separate Enterprise
path change.
- Pre-serialized JSON strings inside map values continue to pass through
untouched via the early `isinstance(value, str)` check.
- Explicit Arrow `pa.Table` inputs keep their declared Arrow schema on
`mode="overwrite"`, matching existing overwrite behavior.
- Downstream callers that previously worked around this gap by manually
calling `json.dumps(...)` on `Map<K, JSON>` values can keep doing so or
pass Python `dict` and `list` values directly.

## Verification

- RED before production edits: `12 failed, 6 passed` on the new and
extended map JSON tests (log: `d30-red.log`).
- GREEN after production edits: `261 passed, 912 deselected` across
`test_overwrite_schema.py`, JSON roundtrip tests in `test_query.py`, and
JSON/map/overwrite tests in `test_table.py` (log: `d30-green.log`).
- `ruff format --check` and `ruff check` passed on all three touched
files.
- Pure-Python change; no Rust or binding rebuild required.
- [meta/muse-gadget-sdk](https://github.com/meta/muse-gadget-sdk) [89](https://github.com/meta/muse-gadget-sdk/commits): Beken Device SDK: the BK7258 AI Toy dev board (#699)

* Beken Device SDK: the BK7258 AI Toy dev board
* beken: check the CP reset reason for the SAFE key; keep a refused control request's stall
* beken: sample the heartbeat before the clock in the progress watchdog; count CP-side failures
* beken: patch the SDK's Bluetooth host archive at fetch time: refuse ATT Read Multiple, widen its handle-walk counter
* beken: refuse Read Multiple before the authorization walk; clamp GATT write lengths
* beken: refuse Prepare Write too, and stub the archive's ATT authorization walk
* beken: bound the archive's Find By Type Value retry loop
* beken: the archive's attribute searches compare with the stored lengths, not the request's
* beken: fix the two appended islands: byte order and the length field
* beken: the archive answers a request shorter than its fixed header Invalid PDU, unread
* beken: lwIP's input hook drops a packet whose IPv4 header isn't whole
* beken: the vibration motor and its state change together, under the motor's lock
* beken: match reply-text-v1 in the chat core
* beken: advertising starts again after a connection that came while a start completed
* beken: lwIP's input hook drops a UDP packet without the 4 bytes after its header
* beken: a Response whose status is no HTTP status fails its request
* beken: a frame on stream 0 is no request's, and an unsent request holds no stream
* beken: the link policy's hooks are defined as the voice core declares them
* beken: link modes aren't offered until they exist
* beken: LWIP_TCPIP_CORE_LOCKING_INPUT is defined for the whole build
* beken: the archive reads an Error Response or an Exchange MTU Response only from a PDU that holds it
* beken: a reply's caption pages break where the right eye shows them whole
* beken: the chat vector test checks every caption the core gives, in order
* beken: no refreshed pair while a setup commit's journal is open
* beken: the USB disk's SYNCHRONIZE CACHE puts the host's writes on the card
* beken: a reply taken for another's on a user row stays open to our row
* beken: a reply the tunnel has to fragment reaches the VM whole
* beken: a pairing press carries its key's up evidence at the prompt's showing
* beken: a pairing prompt back on the eyes takes its showing again
* beken: the eyes' test pattern's label has room for any panel and SPI number

Co-authored-by: Jeremy Payne <jerpay@meta.com>
Co-authored-by: Anant Narayanan <anant@kix.in>
- [openai/codex](https://github.com/openai/codex) [55](https://github.com/openai/codex/commits): Preview collapsed questions above the TUI composer (#69270)

## Why

A question count alone leaves users guessing what needs an answer. The answer shortcut also doubles as queue recall, so pressing it while the question editor is unavailable could overwrite a hidden draft.

## What changed

Show question progress, a compact Markdown preview, answer choices, and the configured answer shortcut above the composer. Keep queued messages separate and trim optional choices first when space is tight.

Reserve the shortcut for pending questions even when the editor cannot open, so queued input leaves the draft intact.

## Testing

Add snapshots for collapsed questions with choices and queued messages, and a regression test for draft preservation when questions are blocked.

GitOrigin-RevId: 03b71ff562555bf9817d9863a2334feafff308d7
- [espressif/esp-idf](https://github.com/espressif/esp-idf) [51](https://github.com/espressif/esp-idf/commits): Merge branch 'feat/s31_dac_sample_hold' into 'master'

feat(dac): support sample-and-hold on ESP32-S31

See merge request espressif/esp-idf!56167
- [wandergis/coordtransform](https://github.com/wandergis/coordtransform) [23](https://github.com/wandergis/coordtransform/commits): Merge pull request #63 from wandergis/feat/coordinate-single-input

Use single smart coordinate input in map example
- [jdx/mise](https://github.com/jdx/mise) [19](https://github.com/jdx/mise/commits): chore: use the hk arbitre builtin (#17163)

The `arbitre` lint step in `hk.pkl` was a hand-written step (glob,
`arbitre {{ files }}`, `arbitre --fix {{ files }}`). hk 2.18.0 ships
`Builtins.arbitre`, which runs `arbitre --format sarif` and parses the
result, so this PR switches to it. This only affects how mise's own
workflows are linted; it changes nothing in the mise CLI.

- `hk.pkl`: `["arbitre"] = Builtins.arbitre` replaces the custom step.
`hk:/Builtins.pkl` was already imported. The builtin's default glob
(`.github/workflows/*.y*ml`, `.github/actions/**/action.y*ml`,
`.github/dependabot.y*ml`) covers the same files as the old list, and
mise has no root `action.yml`, so no glob override is needed.
- `mise.lock`: hk 2.17.0 → 2.18.0 (the first release with the builtin).
Only the hk entry changed.
- `mise.toml`: `arbitre = { version = "latest", minimum_release_age =
"0s" }`, matching `hk`, so new arbitre releases are picked up right
away. `hk` already had it.

Verification, with hk 2.18.0 and arbitre 3.0.0:

- `hk validate` reports `hk.pkl` valid.
- `hk check --step arbitre --all` passes on this branch and on `main`.
arbitre reports no findings on any workflow, action or dependabot file
in either case, so the builtin raises nothing new.
- `hk check` on the changed files (taplo, oxfmt) passes.

Note: hk 2.18.0 was released today and `mise lock` hides it behind the
default release-age window, so I locked it with `mise lock hk@2.18.0`
and set the entry's `specifiers` back to `["latest"]` by hand.

*AI-assisted — Tool: Claude Code; model: anthropic/claude-sonnet-5-5;
version: 2.1.348.*

🤖 Generated with [Claude Code](https://claude.com/claude-code)

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> Dev-tooling and workflow lint config only; hk/arbitre version bumps
with verified equivalent coverage and no new findings reported.
> 
> **Overview**
> Replaces the hand-written **arbitre** hk step with
**`Builtins.arbitre`** from hk 2.18.0, which lints GitHub Actions
workflows/actions/dependabot via SARIF instead of raw `arbitre {{ files
}}` / `arbitre --fix` commands. Scope is unchanged (same default globs
as before).
> 
> **`mise.lock`** pins **hk** at **2.18.0**. **`mise.toml`** sets
**`arbitre`** to `minimum_release_age = "0s"` (like `hk`) so fresh
arbitre releases are not delayed by the default release-age window.
> 
> No changes to the mise CLI; only local pre-commit/CI workflow linting
behavior.
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit
02f5e50b348a9e821ec03886ea6bd7209570db7a. Bugbot is set up for automated
code reviews on this repo. Configure
[here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->

Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>
- [RfidResearchGroup/proxmark3](https://github.com/RfidResearchGroup/proxmark3) [17](https://github.com/RfidResearchGroup/proxmark3/commits): Merge pull request #4133 from Musashii-kun/pr/holo-desfire-support

client: recognize and inspect Honolulu HOLO DESFire cards
- [adafruit/Adafruit_Blinka](https://github.com/adafruit/Adafruit_Blinka) [16](https://github.com/adafruit/Adafruit_Blinka/commits): Merge pull request #1178 from makermelissa-ai-assistant/assistant/supervisor-usb-status

Add supervisor USB enumeration status
- [buildroot/buildroot](https://github.com/buildroot/buildroot) [13](https://github.com/buildroot/buildroot/commits): package/boost: drop Test dependency on Timer

Since 1.70.0 Boost.Test no longer builds or links the compiled Timer
library.

See:
https://www.boost.org/releases/1.70.0/

Signed-off-by: Michael Nosthoff <buildroot@heine.tech>
Signed-off-by: Marcus Hoffmann <buildroot@bubu1.eu>
- [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) [13](https://github.com/THU-MAIC/OpenMAIC/commits): fix(video): check OpenRouter options against the selected model (#2565)

## Summary

Closes #2524. OpenMAIC used to send 480p and 4 s to Veo 3.1 even when
the caller supplied neither, while letting unsupported ratios through.
It now checks the selected model against [OpenRouter’s video
catalog](https://openrouter.ai/api/v1/videos/models) and lets OpenRouter
[choose defaults for omitted
options](https://github.com/THU-MAIC/OpenMAIC/issues/2335#issuecomment-7366218894).
This can change the cost.

## What happens to an unsupported video

- **During planning**, OpenMAIC gives the outline model the allowed
ratios and [checks each proposed
video](https://github.com/THU-MAIC/OpenMAIC/pull/2565#discussion_r4937052117)
before streaming or saving the scene. If no ratios overlap, the prompt
asks to omit the field. The existing outline schema still treats values
outside its four ratios, such as `21:9`, as absent.
- If a scene proposes both 4:3 and 9:16 for Veo 3.1, OpenMAIC logs a
warning and skips only the 4:3 video. The scene, images and 9:16 video
stay. The rejected proposal creates no job or Retry button. This avoids
regenerating the outline or paying for a different video at the default
ratio.
- **At submission and retry**, model limits still apply. If an edit or a
catalog change makes an accepted request invalid, [only that media item
fails](https://github.com/THU-MAIC/OpenMAIC/issues/2335#issuecomment-7234529284).
The video API returns 400 with the supported values. The agent uses the
same limits for its schema and execution.

## Catalog and usage

- The public catalog is fetched without credentials and cached for five
minutes. Custom gateways use the slot’s credentials and transport
without sharing results across callers.
- The [legacy
fallback](https://github.com/THU-MAIC/OpenMAIC/issues/2524#issuecomment-7729733441)
applies only to unlisted models and gateways that return 404. During
outages, only explicit options are sent, including Seedance’s `-1` for
automatic duration.
- OpenMAIC reads dimensions and duration independently from the MP4
track, including on resume. It estimates missing dimensions from the
aspect ratio. If neither the track nor the request gives a positive
duration, OpenMAIC delivers the clip, logs a warning and skips the usage
entry.

The settings picker, deployment allowlists and native providers’ 16:9
course default are unchanged.

## Verification

- [x] Replayed a three-scene course through the local Next.js API from
Chromium, with PostgreSQL, scripted model replies and a local video
gateway. Given the same mixed-ratio scene, `3d29a5d2` paused after three
outline calls. On `7c55257e`, all three scenes completed with one
outline call and one 9:16 submission. A separate run with only the
invalid proposal completed without submitting a video.
- [x] Changed the gateway’s supported ratios after planning. Only the
4:3 video failed. The 9:16 video completed, and Retry submitted just the
4:3 video once support returned.
- [x] Both outline regression tests failed on `3d29a5d2` and passed on
`7c55257e`. All 2,338 related tests and 350 generation package tests
passed, along with TypeScript, Prettier and i18n. ESLint reported 18
warnings in unchanged files and no errors.
- [x] CI passes on `7c55257e`.

<details>
<summary>Earlier live OpenRouter checks and local replays</summary>

- [x] Generated a four-scene Classic lesson on `821bd179` with Gemini
3.8 Flash and Veo 3.1 Lite via OpenRouter. Both video requests sent only
`model` and `prompt`. OpenRouter rejected the first with `402
in_flight_budget_exhausted` while the next slide was generating. After
the text requests settled, I clicked Retry once. The 1280×720 clip
played to the end before and after reloading the classroom. OpenMAIC
logged one 8 s video, matching `ffprobe`.
- [x] Checked 33 live catalog entries against the validator, agent
schema and locally captured requests. All 667 advertised values passed.
An out-of-list value was rejected for each of the 86 populated fields.
- [x] Verified one agent lookup per run for 404, unlisted, 503 and
portrait-only responses. On a gateway without a catalog, a valid 720p
choice was preserved while an unsupported 7 s fell back to 4 s. Also
checked timeout, recovery and rejection before submission.
- [x] A live call to `google/veo-3.1-lite` on `0fbee605` produced a 4 s,
1280×720 clip. Standard Veo 3.1 returned 402. Seven local samples
matched `ffprobe`.
- [x] Replayed the saved clip through a local gateway on `821bd179`. The
video API, agent tool and resumed job each recorded 4 s. Resume did not
resubmit the job.
- [x] On `3d29a5d2`, the API, agent and resumed job all preserved a
fragmented MP4’s 144×256 dimensions. With no usable duration, each
warned once and skipped usage. An explicit 4 s was recorded without a
warning. The saved Veo clip from the classroom run below still reported
1280×720 and 8 s on all three paths.
- [x] Earlier app checks used two single-slide courses with scripted
model replies and local video files. A 9:16-only gateway narrowed the
prompt to 9:16. A 2:1-only gateway prompted omission. In Chromium,
clicking Retry after a forced failure submitted once without a ratio.
The video played to the end and reloaded without another submission.

</details>

<details>
<summary>Live classroom run on 821bd179</summary>

The first slide plays the generated video during the lesson. Both the
standalone HTML and the classroom ZIP contain the same MP4.

![Veo 3.1 Lite playing in the first slide of the lesson on water
ripples](https://github.com/user-attachments/assets/969b9efd-7c53-4c7b-ac50-ba100d90d6dd)

![The same lesson after completing all four scenes and answering both
quiz
questions](https://github.com/user-attachments/assets/ab3225c2-7c37-4be6-89b3-b4bf1a3e8032)

</details>

AI-assisted. @YizukiAme will follow up on review and integration.
- [gperftools/gperftools](https://github.com/gperftools/gperftools) [11](https://github.com/gperftools/gperftools/commits): ci: add bazel configs
- [antirez/ds4](https://github.com/antirez/ds4) [10](https://github.com/antirez/ds4/commits): Show Mistral tool calls as they stream and preserve the preceding reply

Decode string fragments for the terminal using the shared JSON reader. Leave the raw calls alone until end of turn so a broken second call still prevents execution of the first.
- [daijro/camoucat](https://github.com/daijro/camoucat) [10](https://github.com/daijro/camoucat/commits): Merge pull request #1273 from daijro/ubo-memory

Collect an extension's startup garbage once it has started
- [input-output-hk/daedalus](https://github.com/input-output-hk/daedalus) [10](https://github.com/input-output-hk/daedalus/commits): Merge pull request #3519 from input-output-hk/ad/node-11.2.4-wallets

chore(release): prepare 11.7.0 with cardano-node 11.2.4
- [anthropics/claude-code](https://github.com/anthropics/claude-code) [9](https://github.com/anthropics/claude-code/commits): chore: Update mods/
- [Community-PIO-CH32V/platform-ch32v](https://github.com/Community-PIO-CH32V/platform-ch32v) [8](https://github.com/Community-PIO-CH32V/platform-ch32v/commits): Merge pull request #187 from Community-PIO-CH32V/feat/arduino-ch57x-deqingsun

Arduino on the CH570, CH572 and CH573 with Deqing Sun's core
- [usetrmnl/trmnl-firmware](https://github.com/usetrmnl/trmnl-firmware) [8](https://github.com/usetrmnl/trmnl-firmware/commits): Fix blank truecolor PNGs on the E1004 and missed double clicks (#951)

PNGdec's line buffer held two 800 px RGBA lines, so a 1200 px truecolor PNG on the reTerminal E1004 overran it and left the screen blank. It now holds two 1600 px RGBA lines, as portrait PNGs are rotated.

After a button wake, a first press released within 50 ms of the button check was dropped without waiting for a second press, so a quick double click was missed on boards that start fast, such as the E1002.
- [block/buzz](https://github.com/block/buzz) [7](https://github.com/block/buzz/commits): feat(db): add source-agnostic channel import sessions, event map, and replica writer pinning (#10555)

## Summary

Adds the source-agnostic database schema, transactional session store,
replica freshness fencing, and community/user deletion support for
opt-in historical channel imports (PR 1 of 3 in the refactored OSS
import stack).

### Stack
- **PR 1 (this PR):** [#10555](https://github.com/block/buzz/pull/10555)
— `buzz-db` push-session schema, event map, replica writer pinning,
transactional moderation/NIP-FI guards, and PostgreSQL regression tests
- **PR 2:** [#10556](https://github.com/block/buzz/pull/10556) —
`crates/buzz-import` lightweight wire crate + source-agnostic
`/buzz/v1/imports` HTTP session API, Blossom media authorization, and
`docs/channel-import.md`
- **PR 3:** [#10557](https://github.com/block/buzz/pull/10557) —
Standard Slack export `.zip` converter (`buzz-import`
`slack`/`slack-zip` features) + `buzz import slack <export.zip>` CLI

### What Changed
- **Additive schema
(`migrations/20261217200000_channel_import_jobs.sql`,
`schema/tables/public/`):**
- `channel_import_jobs`: durable, resumable push sessions per
`(community_id, id)` with at-most-one active session per `(community_id,
channel_id)`, monotonic `last_batch_seq` + 32-byte `last_batch_digest`
idempotency CAS, `require_private_target` visibility guard, `warm_until`
/ `session_expires_at` / `writer_pinned_until` replica-fence timestamps.
- `channel_import_event_map`: immutable `(community_id, job_id,
source_message_id) -> (event_id, event_created_at)` mapping for
cross-batch thread resolution and atomic duplicate-source-ID rejection.
- No foreign keys, triggers, functions, or data backfills; all primary
keys and indexes lead with `community_id`.
- **Replica freshness fence
(`crates/buzz-db/src/runtime/replica_fence.rs`, `runtime/mod.rs`,
`store/channel_import.rs`):**
- Adds `MAX_ACCEPTED_PROOF_AGE = 60s` (`> FENCE_STALENESS = 30s`) in
`ReplicaFence::resolve()` so lagging readers fail closed to the writer.
- Enforces two-phase post-commit warm-up anchoring (`IMPORT_WARMUP_SECS
= 75s`), `IMPORT_PIN_EXPIRY_GRACE_SECS = 75s` reader grace window past
`session_expires_at`, `IMPORT_EXPIRY_COMMIT_MARGIN_SECS = 5s` writer
commit margin (re-checked before commit), and
`IMPORT_POST_COMMIT_PIN_SECS = 75s` post-commit pin.
- Covered replica reads check `is_channel_writer_pinned_on` on the exact
proved `REPEATABLE READ` reader snapshot and fail closed to the writer.
- **Transactional authorization, locking, and integrity
(`crates/buzz-db/src/store/channel_import.rs`):**
- Enforces serialized NIP-FI disconnect/grant locks + late
authority-deadline re-check before commit, transactional community
moderation (`lock_admission_shared` +
`moderation::restriction_state_on`) for all callers (including
allowlisted operators), active permanent `stream` channel check
(rejecting TTL channels to preserve a single lock order with live
replies), `require_private_target` under `channels FOR NO KEY UPDATE`,
live `FOR SHARE` parent/root locking, `+900s` future timestamp cap,
transactional `media_publications` recording, and fresh primary-DB read
queries excluding unlisted channels from non-members.
- **Deletion & parity registration:** Registered both tables in
`deletion.rs`, `user_deletion/table_registry.rs`, and `migration.rs`
catalog parity checks, with PostgreSQL regression tests in
`crates/buzz-db/src/store/channel_import/postgres_tests.rs` and
`crates/buzz-db/src/store/deletion.rs`.

### Rolling Deployment & Rollback
1. **Phase 1:** Apply the migration and roll out the updated
`buzz-relay` and deletion-executor binaries across all pods with
`BUZZ_CHANNEL_IMPORT_ENABLED=false` so every reader enforces
`channel_import_jobs` writer pinning and `MAX_ACCEPTED_PROOF_AGE`.
2. **Phase 2:** Enable `BUZZ_CHANNEL_IMPORT_ENABLED=true` only after
100% of pods are upgraded.
3. **Rollback:** Disable `BUZZ_CHANNEL_IMPORT_ENABLED=false` on all pods
first and wait for active sessions + grace/post-commit pin windows
(`375s` idle + grace, or completion + `75s`) to drain before rolling
back binaries.

### Database Review Checklist
- [x] Additive migration with `SET LOCAL lock_timeout = '5s'`; no
triggers, functions, foreign keys, or backfills (`just migration-lint`
passed)
- [x] All primary keys and indexes lead with `community_id` (`just
scope-lint-check` passed)
- [x] `schema/tables/public/` and `schema/schema.sql` match the
migration and `migration.rs` catalog parity tests include both new
tables
- [x] Community deletion admission refusal, `PURGE_SCOPED_TABLES`
(child-before-parent), and user-deletion table registry updated with
PostgreSQL regression tests
- [x] Historical `created_at` writes gated through
`guard_event_created_at_floor_for_channel_import`,
`after_admitted_import_insert` (search outbox only; no push/mentions),
and `guard_channel_roster_event`

### Verification
- `cargo clippy -p buzz-db --tests -- -D warnings`
- `cargo test -p buzz-db --lib` & `cargo test -p buzz-db --test
observability_source` (48 passed)
- `just migration-lint`, `just scope-lint-check`, `just file-size-check`
- Full workspace `rust-tests` pre-push suite passed (`#[ignore =
"requires Postgres"]` regression tests execute in GitHub Postgres CI)
- Human runtime testing pending before adding `buzz-review-completed`

---------

Signed-off-by: damienrj <damien@squareup.com>
- [kirmisaki/FrameFilm](https://github.com/kirmisaki/FrameFilm) [5](https://github.com/kirmisaki/FrameFilm/commits): chore(ark): 准备 2026.12.18.1 版本发布
- [astral-sh/ty](https://github.com/astral-sh/ty) [4](https://github.com/astral-sh/ty/commits): Document the inlay hint setting for return types (#5364)

## Summary

Document `inlayHints.returnTypes` and show how to hide inferred return
types in VS Code, Neovim, and Zed. The setting defaults to `true`, but
[return type
inference](https://docs.astral.sh/ty/reference/configuration/#return-type-inference)
is opt-in. The reference now explains how to enable inference and
control the hints separately.

Companion to https://github.com/astral-sh/ty-vscode/pull/736.
- [fishjar/kiss-translator](https://github.com/fishjar/kiss-translator) [4](https://github.com/fishjar/kiss-translator/commits): fix(providers): fall back to page docInfo when omitted in translation (#1566)
- [meta/idb](https://github.com/meta/idb) [4](https://github.com/meta/idb/commits): Idle sync: track animations resumed when CALayer speed leaves zero

Summary:
Idle sync previously discarded Core Animation animations added while a layer or any ancestor had `speed == 0`, and never re-measured attached animations when `-[CALayer setSpeed:]` later resumed the layer. During transitions that pause a window layer while attaching animations and then unpause it (such as UIKit's `_UINavigationParallaxTransition` keyboard-snapshot animation), the shim reported the process idle while those resumed animations were still running and covering taps.

`FBIdleSync.m` now attaches a bounded weak pointer-identity watch set (up to 256 descendants per paused ancestor) directly to each paused ancestor via an associated object, and moves watched layers into a separate weak pending-drain set (up to 1,024 entries) when that ancestor's `-[CALayer setSpeed:]` leaves zero. Isolating watches per paused ancestor prevents an unrelated paused/scrubbed subtree from crowding out a transition window, and separating pending drains from paused watches prevents new paused adds from evicting resumed layers before `kCFRunLoopBeforeWaiting` drains them. Normal unpaused `addAnimation:forKey:` calls remain lock-free, recording main-thread layers into a 64-layer weak ring deduplicated per layer via allocation-free pointer tags verified against the weak slot on hits (reusing expired slots before evicting the least-recently-used live layer, resetting deadlines on address reuse, and flushing `fromCommit` deadlines at commit only when pending main-thread animations exist) so pausing an ancestor on the main thread promotes still-live descendants without walking the layer tree. After inserting on an ancestor, `FBIdleWatchLayerOnAncestor` re-checks `ancestor.speed != 0` outside the lock so concurrent resumes still drain; layers still paused by an outer ancestor or re-paused in the same wake re-attach to their active paused ancestor, and `FBIdleDrainResumedLayers` schedules at most 2 bounded main-thread follow-up wakes if a concurrent resume re-enqueues on its final pass (preventing both stranded drains and busy-spins). Permanently paused, scrubbed (`speed == 0`), infinite/looping, expired (`removedOnCompletion = NO`), nil-keyed, and >2 s rescaled animations remain untracked.

Older peers: no wire protocol change; `animation` simply holds until resumed tracked animations complete.

Differential Revision: D139810177

fbshipit-source-id: fe0203c884aac3ef435e62234678cf655a401687
- [openclaw/acpx](https://github.com/openclaw/acpx) [4](https://github.com/openclaw/acpx/commits): fix: test acpx with the Node 26.15.1 security patch (#1154)
- [signalapp/libsignal](https://github.com/signalapp/libsignal) [4](https://github.com/signalapp/libsignal/commits): Implement PQ device provisioning
- [zhaohongxuan/obsidian-weread-plugin](https://github.com/zhaohongxuan/obsidian-weread-plugin) [4](https://github.com/zhaohongxuan/obsidian-weread-plugin/commits): Merge pull request #530 from zhaohongxuan/fix/weread-skill-1-0-7

fix: 适配微信读书 Skill 1.0.7，修复无有效 Cookie 时仍同步公众号 (3.7.1)
- [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) [3](https://github.com/Alishahryar1/free-claude-code/commits): patch: forward disable_parallel_tool_use to OpenAI Chat and Responses upstreams (#2701)

A Messages request whose tool_choice sets disable_parallel_tool_use was
converted to a bare tool_choice for OpenAI Chat and Responses providers,
so the upstream could still return several tool calls in one turn. Send
parallel_tool_calls=false alongside the converted choice, matching the
Chat and Responses entry points, which already map parallel_tool_calls
to disable_parallel_tool_use. Profiles that list parallel_tool_calls as
unsupported (Cohere) still strip it.

Co-authored-by: dajiaohuang <mikewushuwen@outlook.com>
- [espressif/esp-sr](https://github.com/espressif/esp-sr) [3](https://github.com/espressif/esp-sr/commits): Merge branch 'publish/esp-sr-lib-1930113' into 'master'

feat: update prebuilt libs and docs (1930113)

See merge request speech-recognition-framework/esp-sr!267
- [ghostty-org/ghostty](https://github.com/ghostty-org/ghostty) [3](https://github.com/ghostty-org/ghostty/commits): po/zh_TW: translate new strings (#15398)

56de3f0f6786a3ff4f971d075a28f73409212983
- [huggingface/AnyLanguageModel](https://github.com/huggingface/AnyLanguageModel) [3](https://github.com/huggingface/AnyLanguageModel/commits): Keep a large sampling seed from crashing the Llama and Ollama models (#460)
- [libvips/libvips](https://github.com/libvips/libvips) [3](https://github.com/libvips/libvips/commits): thumbnail: prefer ICC for unspecified CICP (#5397)
- [pointfreeco/swift-composable-architecture](https://github.com/pointfreeco/swift-composable-architecture) [3](https://github.com/pointfreeco/swift-composable-architecture/commits): Run swift-format
- [pqrs-org/osx-event-observer-examples](https://github.com/pqrs-org/osx-event-observer-examples) [3](https://github.com/pqrs-org/osx-event-observer-examples/commits): Update dist/osx-event-observer-examples.dmg
- [pvvx/ATC_MiThermometer](https://github.com/pvvx/ATC_MiThermometer) [3](https://github.com/pvvx/ATC_MiThermometer/commits): clean code, rebuid
- [react/yoga](https://github.com/react/yoga) [3](https://github.com/react/yoga/commits): Consolidate vendored Yoga tests in the Yoga suite (#2231)

Summary:
X-link: https://github.com/react/react-native/pull/60963


The vendored copy had a separate suite for Yoga baseline and intrinsic-size behavior. Keep existing upstream coverage, move the remaining cases into the Yoga suite, and remove the redundant build targets.

The selective-clone fixtures use a row so the root width still affects the width probe when height probes use the fixed-width item. This tests copy-on-write without relying on the old height-probe behavior.

Changelog: [Internal]

Reviewed By: christophpurrer

Differential Revision: D136758607

Pull Request resolved: https://github.com/react/yoga/pull/2231

Signed-off-by: Pieter De Baets <pieterdb@meta.com>
- [adafruit/Adafruit_CircuitPython_SSD1608](https://github.com/adafruit/Adafruit_CircuitPython_SSD1608) [2](https://github.com/adafruit/Adafruit_CircuitPython_SSD1608/commits): Merge pull request #21 from dhalbert/display-runtime-primary

Release a kept display with `deinit()` on CircuitPython 11
- [binwiederhier/ntfy](https://github.com/binwiederhier/ntfy) [2](https://github.com/binwiederhier/ntfy/commits): FID send path for iOS with per-device delivery (#2315)

* Token send path for iOS with per-device delivery

New firebase package: a fanout that looks up the devices registered for a
topic whose app reports token delivery, checks read access at send time,
and sends one APNs alert per device through a bounded worker pool, with
429 pauses, dead token deletes behind a fleet guard, and metrics.

Replace the global experimental-firebase-token-delivery switch with
fcm_delivery_server (what ntfy wants, set from firebase-default-delivery
when a row is created) and fcm_delivery_client (what the app reports);
sends follow the client value. Drop muting, min_priority, user_token and
refresh_interval. Migration 11 -> 12 is unreleased and changed in place.

Topic sends get the same apns-collapse-id as token sends, and device
topic rows are deleted explicitly, since SQLite does not enforce the
cascade on every pooled connection.

* Rename the delivery columns to delivery and requested_delivery, double the device bursts

* Re-add RemoveWithToken for dead tokens, use Create in the fanout tests

RemoveWithToken deletes the device row before its topics, like Remove, and
deletes the topics explicitly since SQLite only cascades on some connections.

* Drop leftover token wording from the device code and tests

* Simplify device sends and address review findings

Build each payload once per platform, check expiry after a project-wide
pause, use a fixed 60s pause and drop the per-device 429 skip. Rename the
firebase package's main file to service.go, test the sender's error
classification and remove leftover token wording.

* Read device users with the targets instead of per send

The target lookup joins the user (name, role, sync topic) on the replica,
so the fanout no longer queries the primary for each device user. Deleted
or unknown users read as anonymous.

* Use a neutral topic name in tests

* Remove the delete guard

A wrong project or credentials never classify as permanent, and a wrongly
deleted row comes back with the app's next refresh. Spikes in unregistered
results are better caught by an alert on the existing metric.

* Rename the device fanout to firebase.Service and drop the project-wide pause

64 workers doing one blocking send each stay far below FCM's project quota, so a
project 429 is now just a lost send like any other, recovered by the app's poll.

* Fold handleResult into process

* Make device send error handling explicit

* Classify FCM errors by code only

Only UNREGISTERED deletes a device. INVALID_ARGUMENT and the quota split were
told apart by guessed message text; they are now invalid_argument and
quota_exceeded.

* Simplify toDeviceMessage and pin device payloads with a golden test

One switch maps an event to its data fields, and the platform cases are explicit.
The golden test was generated from the previous code; the payloads are unchanged.

* Do not send deletes and clears to iOS devices

The iOS app ignores them, and silent pushes use up Apple's budget for
background pushes. The topic path is unchanged.

* Hash the collapse ID, time out device sends and stop workers after the drain timeout

* Document per-device Firebase delivery in the internal docs
- [dfu-programmer/dfu-programmer](https://github.com/dfu-programmer/dfu-programmer) [2](https://github.com/dfu-programmer/dfu-programmer/commits): Merge pull request #122 from dfu-programmer/test/launch-runs-app

Hardware tests: check that launch runs the application (flashes PC7)
- [embassy-rs/stm32-data](https://github.com/embassy-rs/stm32-data) [2](https://github.com/embassy-rs/stm32-data/commits): Merge pull request #1020 from StarBTackD3v/fix/wb0-dma-channels

stm32wb0: fix DMA1 channel names and add the missing channel 8
- [espressif/esp-webrtc-solution](https://github.com/espressif/esp-webrtc-solution) [2](https://github.com/espressif/esp-webrtc-solution/commits): Merge branch 'feature/add_v1.6.0' into 'main'

esp_peer: Added v1.6.0

See merge request adf/esp-webrtc-solution!115
- [huggingface/lerobot](https://github.com/huggingface/lerobot) [2](https://github.com/huggingface/lerobot/commits): feat(datasets): discover installed lerobot_dataset_* reader plugins automatically (#4576)

* feat(datasets): discover storage backends through entry points

A storage format is currently reachable only if something in the running
process has already called register_dataset_reader(). That works for the
built-in formats, which storage.py registers itself, but not for a backend
shipped as a separate package: the code that opens the dataset
(lerobot-dataset-viz, lerobot-train, a user's training script) has no reason
to import it, so an installed third-party backend is simply never found.

Let a package advertise its format instead:

    [project.entry-points."lerobot.dataset_readers"]
    my_format = "my_package.my_reader"

Entry points are scanned on first registry lookup, not at import, so the
default format pays nothing. They are read for their names only -- the module
is still imported lazily on first use -- so a backend's optional dependencies
stay optional. Registration goes through register_dataset_reader(), whose
existing validation is what keeps built-ins safe: an entry point cannot claim
"lerobot" or "lance". A plugin that fails to register is skipped with a
warning rather than breaking dataset loading for everything else.

Adds seven tests, including one that puts a real .dist-info on sys.path so
the importlib.metadata plumbing is covered rather than mocked, and documents
the backend contract under "Bring your own storage backend".

* fix(datasets): fail on a contested storage format instead of picking one

Review catch: two installed packages declaring the same entry point name
both reached register_dataset_reader(), the second was rejected, and
discovery swallowed the rejection as a warning. Whichever package
entry_points() listed first therefore won -- and that order follows
sys.path, so the same set of installed packages could read a dataset
differently on different machines. A library warning nobody has configured
logging for is effectively silent.

Collect claims per format before touching the registry, so the outcome no
longer depends on scan order at all. A format claimed by exactly one module
registers as before; a format claimed by two different modules registers
nothing and is recorded as contested.

The conflict is warned about at discovery and raised when that format is
actually opened, rather than at discovery itself: a conflict between two
unrelated plugins must not stop a "lerobot" dataset from loading. The error
names every claimant by distribution, version and module, so the user knows
what to uninstall, and register_dataset_reader() now clears a conflict --
on either side of discovery -- so the documented way out actually works.

Three smaller robustness fixes fall out: a malformed entry point value is
caught where .module is parsed rather than masked by the register call, two
packages naming the same module is not a conflict, and localize_remote_root
reports unresolved conflicts instead of letting them read as "no dataset
found".

Adds eight tests, including two real .dist-info directories on sys.path so
the message is built from genuine importlib.metadata rather than a fake.

* fix(datasets): run plugin discovery once under a lock

Discovery is triggered by first registry lookup, so two threads opening
datasets at the same time can reach it together. The scan-once flag was set
before the scan, which meant the second thread skipped discovery and went
straight to the registry -- reading it while the first thread was still
filling it in, and raising "Unknown storage_format" for a format that was
about to be registered.

Guard the scan with a lock and set the flag after it, in a finally: a thread
arriving mid-scan now waits for the registry to be built, and a failing scan
still is not retried on every subsequent lookup.

The scan body moves to _scan_plugin_readers() so the locking stays readable.
No behavior change for single-threaded callers.

The new test starts eight threads on a barrier against a deliberately slow
scan; it fails on the previous flag-before-scan version.

* feat(datasets): discover storage backends through entry points

A storage format is currently reachable only if something in the running
process has already called register_dataset_reader(). That works for the
built-in formats, which storage.py registers itself, but not for a backend
shipped as a separate package: the code that opens the dataset
(lerobot-dataset-viz, lerobot-train, a user's training script) has no reason
to import it, so an installed third-party backend is simply never found.

Let a package advertise its format instead:

    [project.entry-points."lerobot.dataset_readers"]
    my_format = "my_package.my_reader"

Entry points are scanned on first registry lookup, not at import, so the
default format pays nothing. They are read for their names only -- the module
is still imported lazily on first use -- so a backend's optional dependencies
stay optional. Registration goes through register_dataset_reader(), whose
existing validation is what keeps built-ins safe: an entry point cannot claim
"lerobot" or "lance". A plugin that fails to register is skipped with a
warning rather than breaking dataset loading for everything else.

Adds seven tests, including one that puts a real .dist-info on sys.path so
the importlib.metadata plumbing is covered rather than mocked, and documents
the backend contract under "Bring your own storage backend".

* fix(datasets): fail on a contested storage format instead of picking one

Review catch: two installed packages declaring the same entry point name
both reached register_dataset_reader(), the second was rejected, and
discovery swallowed the rejection as a warning. Whichever package
entry_points() listed first therefore won -- and that order follows
sys.path, so the same set of installed packages could read a dataset
differently on different machines. A library warning nobody has configured
logging for is effectively silent.

Collect claims per format before touching the registry, so the outcome no
longer depends on scan order at all. A format claimed by exactly one module
registers as before; a format claimed by two different modules registers
nothing and is recorded as contested.

The conflict is warned about at discovery and raised when that format is
actually opened, rather than at discovery itself: a conflict between two
unrelated plugins must not stop a "lerobot" dataset from loading. The error
names every claimant by distribution, version and module, so the user knows
what to uninstall, and register_dataset_reader() now clears a conflict --
on either side of discovery -- so the documented way out actually works.

Three smaller robustness fixes fall out: a malformed entry point value is
caught where .module is parsed rather than masked by the register call, two
packages naming the same module is not a conflict, and localize_remote_root
reports unresolved conflicts instead of letting them read as "no dataset
found".

Adds eight tests, including two real .dist-info directories on sys.path so
the message is built from genuine importlib.metadata rather than a fake.

* fix(datasets): run plugin discovery once under a lock

Discovery is triggered by first registry lookup, so two threads opening
datasets at the same time can reach it together. The scan-once flag was set
before the scan, which meant the second thread skipped discovery and went
straight to the registry -- reading it while the first thread was still
filling it in, and raising "Unknown storage_format" for a format that was
about to be registered.

Guard the scan with a lock and set the flag after it, in a finally: a thread
arriving mid-scan now waits for the registry to be built, and a failing scan
still is not retried on every subsequent lookup.

The scan body moves to _scan_plugin_readers() so the locking stays readable.
No behavior change for single-threaded callers.

The new test starts eight threads on a barrier against a deliberately slow
scan; it fails on the previous flag-before-scan version.

* test(datasets): preserve reader plugin contracts after rebase

* no-mistakes(review): Isolate broken plugin probes and sanitize errors

* no-mistakes(review): Restore fixed probe hints; contested is inconclusive

* no-mistakes(review): Treat missing optional deps as not found again

* feat(datasets): discover storage backends through entry points

A storage format is currently reachable only if something in the running
process has already called register_dataset_reader(). That works for the
built-in formats, which storage.py registers itself, but not for a backend
shipped as a separate package: the code that opens the dataset
(lerobot-dataset-viz, lerobot-train, a user's training script) has no reason
to import it, so an installed third-party backend is simply never found.

Let a package advertise its format instead:

    [project.entry-points."lerobot.dataset_readers"]
    my_format = "my_package.my_reader"

Entry points are scanned on first registry lookup, not at import, so the
default format pays nothing. They are read for their names only -- the module
is still imported lazily on first use -- so a backend's optional dependencies
stay optional. Registration goes through register_dataset_reader(), whose
existing validation is what keeps built-ins safe: an entry point cannot claim
"lerobot" or "lance". A plugin that fails to register is skipped with a
warning rather than breaking dataset loading for everything else.

Adds seven tests, including one that puts a real .dist-info on sys.path so
the importlib.metadata plumbing is covered rather than mocked, and documents
the backend contract under "Bring your own storage backend".

* fix(datasets): fail on a contested storage format instead of picking one

Review catch: two installed packages declaring the same entry point name
both reached register_dataset_reader(), the second was rejected, and
discovery swallowed the rejection as a warning. Whichever package
entry_points() listed first therefore won -- and that order follows
sys.path, so the same set of installed packages could read a dataset
differently on different machines. A library warning nobody has configured
logging for is effectively silent.

Collect claims per format before touching the registry, so the outcome no
longer depends on scan order at all. A format claimed by exactly one module
registers as before; a format claimed by two different modules registers
nothing and is recorded as contested.

The conflict is warned about at discovery and raised when that format is
actually opened, rather than at discovery itself: a conflict between two
unrelated plugins must not stop a "lerobot" dataset from loading. The error
names every claimant by distribution, version and module, so the user knows
what to uninstall, and register_dataset_reader() now clears a conflict --
on either side of discovery -- so the documented way out actually works.

Three smaller robustness fixes fall out: a malformed entry point value is
caught where .module is parsed rather than masked by the register call, two
packages naming the same module is not a conflict, and localize_remote_root
reports unresolved conflicts instead of letting them read as "no dataset
found".

Adds eight tests, including two real .dist-info directories on sys.path so
the message is built from genuine importlib.metadata rather than a fake.

* fix(datasets): run plugin discovery once under a lock

Discovery is triggered by first registry lookup, so two threads opening
datasets at the same time can reach it together. The scan-once flag was set
before the scan, which meant the second thread skipped discovery and went
straight to the registry -- reading it while the first thread was still
filling it in, and raising "Unknown storage_format" for a format that was
about to be registered.

Guard the scan with a lock and set the flag after it, in a finally: a thread
arriving mid-scan now waits for the registry to be built, and a failing scan
still is not retried on every subsequent lookup.

The scan body moves to _scan_plugin_readers() so the locking stays readable.
No behavior change for single-threaded callers.

The new test starts eight threads on a barrier against a deliberately slow
scan; it fails on the previous flag-before-scan version.

* test(datasets): preserve reader plugin contracts after rebase

* no-mistakes(review): Isolate broken plugin probes and sanitize errors

* no-mistakes(review): Restore fixed probe hints; contested is inconclusive

* no-mistakes(review): Treat missing optional deps as not found again

* feat(datasets): discover reader plugins by package convention

* fix: Resolve late dataset plugin claims and isolate CLI discovery

* fix: Defer all plugin claims to lookup and always release discovery

* fix: Resolve finished plugin claims before explicit registration

* fix: Document claim resolution on explicit dataset reader registration

* fix: Note private dataset plugin scanner import in datasets init

* Simplify dataset plugin discovery and keep remote probe errors in scope

* fix: Match documented plugin conflict error to actual message

* Trim redundant dataset plugin tests and surface real backend errors

- Log plugin import failures with logger.exception.
- When no backend recognizes a remote root, re-raise the first error that is
  not FileNotFoundError/ImportError, with the attempts added as a note, and
  list attempts one per line.
- Drop tests already covered elsewhere and fold the same-module case into the
  conflict test; keep only the local entry of the installed-plugin test.

* fix: Document how localize_root errors surface when no backend matches

---------

Co-authored-by: Caroline Pascal <caroline8.pascal@gmail.com>
- [LCAV/pyroomacoustics](https://github.com/LCAV/pyroomacoustics) [2](https://github.com/LCAV/pyroomacoustics/commits): Fix ray-tracing scattering energy double-counting, diffuse-rain cutoff, and tail bias (#509)
- [OpenEPaperLink/OpenEPaperLink](https://github.com/OpenEPaperLink/OpenEPaperLink) [2](https://github.com/OpenEPaperLink/OpenEPaperLink/commits): Better Json Template refresh trigger
- [rhaiscript/rhai](https://github.com/rhaiscript/rhai) [2](https://github.com/rhaiscript/rhai/commits): Merge pull request #1254 from rhaiscript/syntax-gen

Add custom syntax generator
- [Rockbox/rockbox](https://github.com/Rockbox/rockbox) [2](https://github.com/Rockbox/rockbox/commits): shortcuts: simplify slightly

Should cause no change in behavior

* readline_cb: replace comments with enum for shortcut options
* shortcut_menu_speak_item: handle voicing of name for all
  shortcut types at beginning of function only, reduce nesting
* shortcut_menu_get_action: begin by checking all actions,
  eliminate duplicated code for the confirmation prompt
* shortcut_menu_get_icon: reduce nesting
* remove/rearrange/combine some lines, and rename
  shortcuts_ata_idle_callback to write_shortcuts_file

Change-Id: Ia2a700ad5e0b7a035af0cf8668414a742c62c6e5
- [TactilityProject/Tactility](https://github.com/TactilityProject/Tactility) [2](https://github.com/TactilityProject/Tactility/commits): Improvements for e-paper and other displays (#842)
- [verl-project/verl](https://github.com/verl-project/verl) [2](https://github.com/verl-project/verl/commits): [ckpt, hardware] feat: unified ShardedP2PCheckpointEngine over pluggable P2PEngine (#9140)

### What does this PR do?

Part of Phase 1 (`PR2`) of RFC
[#8919](https://github.com/verl-project/verl/issues/8919): evolves
[#8395](https://github.com/verl-project/verl/pull/8395)'s `sharded_nixl`
checkpoint engine into a hardware-neutral **`ShardedP2PCheckpointEngine`
(`sharded_p2p`)** composed over the pluggable L0 `P2PEngine` transport
merged in [#8940](https://github.com/verl-project/verl/pull/8940)
(`nixl` on CUDA/ROCm, `hixl` on Ascend NPU, and `loopback` for
deterministic CPU CI).

1. **Unified `ShardedP2PCheckpointEngine` over L0 `P2PEngine`
(`verl/checkpoint_engine/sharded_p2p_checkpoint_engine.py`):**
- Replaces `sharded_nixl` (`ShardedNixlCheckpointEngine`) with
`sharded_p2p` (`ShardedP2PCheckpointEngine`, no legacy `sharded_nixl`
alias) and renames `sharded_nixl_layout.py` to `sharded_p2p_layout.py`,
reusing ownership filtering, static bucket layout, and rank-local TP box
slicing across NVIDIA/AMD GPUs and Ascend NPUs.
- **Relies on P2P WRITE completion for payload delivery.** Trainers keep
their per-slice write tables local and exchange only plan keys. Each SNX
is a fixed 19-byte payload (tag, sync ID, bucket, trainer rank),
independent of slice count. A failed WRITE propagates without sending
its SNX. Rollout waits for all trainers and only ACKs after consuming
the bucket.
- Removes per-slice `torch.hash_tensor` reductions, device-to-host hash
synchronization and checksum traffic. Sync IDs, layout and plan-key
checks, buffer reuse ordering and fail-closed retries remain in place.
There is no independent runtime detection of silent payload corruption;
end-to-end tests compare received weights bit-for-bit. The L0
`P2PEngine` interface is unchanged.
- Removes all direct `NixlAgent` / NIXL-specific coupling from the
checkpoint engine, delegating one-sided `WRITE` transfers and DMA
quiescence (`quiesce()`) to `PlatformBase.new_p2p_engine(role="target",
backend=p2p_backend, ...)` and deriving `peer_id` strictly from
`mem.remote_region.peer` so asymmetric backends without `.name` (such as
`HixlEngine`) work out of the box.
- Introduces `_ZmqSideChannel` for transport-agnostic control messages
(`hello`, `sync`, `plan`) and binary notifications (`SNX` sent strictly
after `await p2p.write_ranges(...)` completes, and `ACK` after rollout
bucket consumption), removing the NIXL-only inline-notification
dependency.
- Makes staging buffer allocation and synchronization device-neutral:
selects host staging for Host-RoCE-only Ascend 950 with `device="auto"`
and otherwise prefers the available accelerator, delegates host slabs to
`platform.alloc_pinned_host()` and non-CUDA accelerator slabs (e.g.
Ascend NPU `MemPool` slabs for HIXL HCCS IPC, plus CUDA fallback when
`cupy` is absent) to `platform.alloc_p2p_device()`, and uses
`platform.synchronize()` + `hccl`/`nccl`-aware metric reduction.
- Supports grouped Megatron MoE exports by expanding 3D expert slots and
coalescing row-parallel shards for expert tensor parallelism (`ETP >
1`).
2. **Host-staged oversized weight IPC handling
(`verl/workers/rollout/vllm/utils/bucketed_weight_transfer.py`):**
- When `BucketedWeightSender._direct_send_large_weight` receives a
multi-bucket reassembled CPU tensor from host-staged engines
(`device="cpu"`) in IPC mode (`not self.use_shm`), stages it onto the
accelerator and synchronizes before `reduce_tensor` so `rebuild_ipc`
receives a valid accelerator IPC handle.
3. **Config, guards, docs, and test coverage:**
- Updates `rollout.yaml`, `verl/checkpoint_engine/__init__.py`,
`verl/trainer/utils/config.py`,
`verl/workers/qat/compressed_tensors.py`,
`verl/workers/rollout/vllm/vllm_async_server.py`,
`verl/workers/rollout/base.py`,
`verl/workers/rollout/vllm/utils/rank_local_bake.py`,
`verl/checkpoint_engine/README.md`, `docs/index.rst`, and
`docs/advance/sharded_p2p_weight_sync.md` from `sharded_nixl` to
`sharded_p2p`.
- Adds a full end-to-end CPU test suite
(`tests/checkpoint_engine/test_sharded_p2p_on_cpu.py`) exercising
multi-trainer/multi-generator sync, oversized tensors, fixed-size SNX
and cached plan keys, rank-local TP=2 buffer growth, MoE EP ownership +
Megatron indexed HF-shard export, P2P WRITE failure and retry recovery,
and strict `P2PEngine` / `alloc_p2p_device` contract compliance over
`LoopbackEngine`, and updates `test_sharded_p2p_layout_on_cpu.py` and
`test_sharded_p2p_on_gpu.py`.

**Why this does not duplicate an existing PR:** Searched open PRs for
`sharded_p2p`, `sharded_nixl`, and `#8919`; `#8939` (`PR0`) extracts
rollout helpers and `#8940` (`PR1`) introduces the L0 `P2PEngine`
capability, while `#9000` implements a separate Mooncake sparse weight
resharding backend. No open PR replaces `sharded_nixl` with
`ShardedP2PCheckpointEngine` over `verl/plugin/platform/p2p`.

### Checklist Before Starting

- [x] Search for similar PRs. Paste at least one query link here:
https://github.com/verl-project/verl/pulls?q=is%3Apr+is%3Aopen+sharded_p2p
- [x] Format the PR title as `[{modules}] {type}: {description}` (This
will be checked by the CI)

### Test

**Fixed-size completion protocol:**

- **181 passed** on CPU: layout and Loopback tests, including fixed-size
notifications for fragmented writes, cached plan keys without wire
tables, no SNX on a failed WRITE, and bit-exact same-step recovery.
- **4 passed** on 2× NVIDIA H20 (NIXL, Qwen3-0.6B, 1 trainer → 1
rollout): bit-exact CUDA and host staging, sync-ID mismatch, and an
injected second WRITE failure that blocks generation until a same-step
retry succeeds.
- **29 passed** on Ascend NPU (HIXL): 2 functional gates (A5
`Qwen3-0.6B` WRITE fault injection + same-step retry + next-step update,
311/311 tensors bit-exact; A3 cross-board real vLLM 2× consecutive
reloads, 48 buckets / 1,433.6 MiB each in 1.26 s & 0.36 s, 226/226
tensors bit-exact), 25/25 cross-node 16× Ascend 950 (A5) topologies, and
2/2 single-node 16-die Ascend A3 topologies (detailed below).
- `ruff check`, `ruff format --check`, import boundaries, documentation
date and `git diff --check` passed.

```bash
pytest -q tests/checkpoint_engine/test_sharded_p2p_{on_cpu,layout_on_cpu}.py
SHARDED_P2P_TEST_MODEL=/path/to/Qwen3-0.6B pytest -q tests/checkpoint_engine/test_sharded_p2p_on_gpu.py \
  -k '(correctness and 1-1) or retry_after_failure or version_mismatch'
```

#### Cross-node 16×H20 Validation & Benchmarks (8 Trainer GPUs → 8
Rollout GPUs)

Evaluated strictly disaggregated cross-node weight sync (**Node A: 8×H20
trainer → Node B: 8×H20 vLLM rollout**, 8×200 Gb/s RoCEv2 per node,
`bucket_mb=512`, steady-state median of Sync 2–4) across both **VeOmni**
and **Megatron-Core** trainers against:
- `sharded_p2p` (`nixl`)
- `sharded_nixl` (`main` baseline with
[#9209](https://github.com/verl-project/verl/pull/9209) &
[#9210](https://github.com/verl-project/verl/pull/9210) applied for
functional parity)
- `nccl` (`NCCLCheckpointEngine`, `multi_sender=True`)

**Key Highlights:**
- **100% Bit-Exact & Greedy Parity across all 23 topologies:**
- `Qwen3.5-35B-A3B` (70.21 GB BF16, real weights; 7 VeOmni + 9 Megatron
topologies): **7,248 / 7,248** parameters across 8 rollout GPUs matched
bit-for-bit (192-bit hash, 0 mismatches) with 100% greedy token
reproduction after zeroing rollout weights; vLLM `DP > 1` ownership
reported `8/8`.
- `Qwen3-235B-A22B` (470.19 GB BF16, 94L / 128 experts, deterministic
synthetic weights with real architecture & safetensors headers; 3 VeOmni
+ 4 Megatron topologies): **6,792 / 6,792** parameters matched
bit-for-bit across `sharded_p2p` / `sharded_nixl` / `nccl` (0
mismatches).
- **Consistent speedup over `sharded_nixl` (1.26×–8.54× faster):**
`sharded_p2p` outperformed `sharded_nixl` in every tested topology
across both models (CUDA staging: **1.39×–2.21×** on 35B,
**1.26×–1.62×** on 235B).
- **Removing payload checksums unlocked host staging and heavy-traffic
syncs:**
- Cross-node CPU pinned staging dropped from **17.75 s → 3.39 s**
(**5.24×** vs. pre-removal, **8.54×** vs. `sharded_nixl`) on VeOmni (V7,
nearly matching CUDA staging at 3.19 s) and **17.10 s → 5.14 s**
(**3.33×** / **4.51×**) on Megatron (M9).
- Heavy CUDA syncs also saw major gains: Megatron M8 (509.9 GB wire)
**8.73 s → 5.89 s (-32.5%)**, VeOmni V2 **4.24 s → 3.19 s (-24.7%)**,
VeOmni V235-2 **12.60 s → 9.65 s (-23.4%)**, and Megatron M235-4
(`ETP=2`) **8.75 s → 6.61 s (-24.4%)**.
- **2×–3× faster than `nccl` on high-EP MoE rollouts:**
- On `1×(TP=8, EP=8)`, `sharded_p2p` reached **1.08 s** (Megatron M2,
**2.07×** vs. `nccl` 2.23 s) and **1.39 s** (VeOmni V3, **2.17×** vs.
`nccl` 3.01 s) on 35B, scaling to **3.62 s** (**129.7 GB/s** effective
model rate, **3.06×** vs. `nccl` 11.11 s) on Megatron 235B (M235-1).
- On 4-replica `EP=2` rollouts, `sharded_p2p` matched/beat `nccl`
(Megatron M1: 2.82 s vs. 2.82 s; M4 `PP=2`: **2.69 s** vs. 3.30 s,
**1.23×**; VeOmni V2: **3.19 s** vs. 3.31 s, **1.04×**). Only
full-expert 4-replica broadcast without EP (`V4`, 518.5 GB unicast vs.
70.2 GB multicast) still favors `nccl` multicast (3.04 s vs. 4.15 s).
- **Zero-config multi-NIC reliability:** On 42-RDMA-NIC hosts (34
non-PIX + 8 PIX), `sharded_p2p` auto-bound all 8 GPUs 1:1 to their PIX
RoCE NICs via [#9185](https://github.com/verl-project/verl/pull/9185)
with no manual network env vars, whereas `sharded_nixl` required
`UCX_TLS=rc,cuda_copy,cuda_ipc,tcp` (otherwise `NIXL_ERR_BACKEND`) and
`nccl` required `NCCL_CUMEM_ENABLE=0` (otherwise `ibv_reg_mr_iova2
EINVAL`).

**1. VeOmni × vLLM — `Qwen3.5-35B-A3B` (70.21 GB BF16, steady-state
median, 8T → 8R)**

| Case | Trainer (`SP/EP/FSDP`) | Rollout (8 GPUs) | Staging / Wire |
`sharded_nixl` | **`sharded_p2p`** | Speedup vs `nixl` |
|---|---|---|---|---:|---:|---:|
| **V1** | `2/4/2` (`rep=2`) | `4×(TP=2, EP=2)` | CUDA / 272.7 GB | 5.61
s | **3.27 s** | **1.71×** |
| **V2** | `2/8/4` | `4×(TP=2, EP=2)` | CUDA / 272.7 GB | 5.23 s |
**3.19 s** | **1.64×** |
| **V3** | `2/8/4` | `1×(TP=8, EP=8)` | CUDA / 75.6 GB | 2.21 s | **1.39
s** | **1.59×** |
| **V4** | `2/8/4` | `4×(TP=2, EP=1)` | CUDA / 518.5 GB | 7.88 s |
**4.15 s** | **1.90×** |
| **V5** | `2/2/4` (`ep_fsdp=4`) | `1×(TP=2, DP=4, EP=8)` | CUDA / 89.4
GB | 2.48 s | **1.42 s** | **1.74×** |
| **V6** | `2/8/4` | `1×(TP=1, DP=8, EP=8)` | CUDA / 105.6 GB | 2.50 s |
**1.60 s** | **1.56×** |
| **V7** | `2/8/4` | `4×(TP=2, EP=2)` | **CPU** / 272.7 GB | 28.93 s |
**3.39 s** | **8.54×** |

**2. Megatron × vLLM — `Qwen3.5-35B-A3B` (70.21 GB BF16, 3D Grouped MoE,
steady-state median, 8T → 8R)**

| Case | Trainer (`TP/CP/PP/DP/EP/ETP`) | Rollout (8 GPUs) | Staging /
Wire | `sharded_nixl` | **`sharded_p2p`** | Speedup vs `nixl` |
|---|---|---|---|---:|---:|---:|
| **M1** | `2/1/1/4/4/1` | `4×(TP=2, EP=2)` | CUDA / 272.7 GB | 4.19 s |
**2.82 s** | **1.49×** |
| **M2** | `2/1/1/4/8/1` | `1×(TP=8, EP=8)` | CUDA / 75.6 GB | 1.50 s |
**1.08 s** | **1.39×** |
| **M3** | `2/2/1/2/4/1` (`CP=2`) | `4×(TP=2, EP=2)` | CUDA / 272.7 GB |
6.44 s | **3.27 s** | **1.97×** |
| **M4** | `2/1/2/2/4/1` (`PP=2`) | `4×(TP=2, EP=2)` | CUDA / 272.7 GB |
4.16 s | **2.69 s** | **1.55×** |
| **M5** | `2/2/2/1/4/1` (4D) | `2×(TP=4, EP=4)` | CUDA / 141.3 GB |
2.87 s | **1.96 s** | **1.47×** |
| **M6** | `1/1/2/4/4/1` (`PP=2`) | `1×(TP=2, DP=4, EP=8)` | CUDA / 89.4
GB | 2.68 s | **1.91 s** | **1.41×** |
| **M7** | `2/1/1/4/4/2` (`ETP=2`) | `1×(TP=8, EP=8)` | CUDA / 75.6 GB |
2.24 s | **1.43 s** | **1.57×** |
| **M8** | `2/1/2/2/1/2` (`PP=2, EP=1, ETP=2`) | `2×(TP=4, EP=1)` | CUDA
/ 509.9 GB | 13.01 s | **5.89 s** | **2.21×** |
| **M9** | `2/1/1/4/8/1` | `4×(TP=2, EP=2)` | **CPU** / 272.7 GB | 23.20
s | **5.14 s** | **4.51×** |

**3. Large-Scale 235B — `Qwen3-235B-A22B` (470.19 GB BF16, steady-state
median, 8T → 8R)**

| Case | Framework & Trainer | Rollout (8 GPUs) | Wire / Rank |
`sharded_nixl` | **`sharded_p2p`** | `nccl` | Speedup vs `nixl` / `nccl`
|
|---|---|---|---|---:|---:|---:|---:|
| **V235-1** | VeOmni `SP=1, EP=8, FSDP=8` | `1×(TP=8, EP=8)` | 56.2 GB
(`rank_local`) | 12.11 s | **9.63 s** (48.8 GB/s) | 11.04 s | **1.26×**
/ **1.15×** |
| **V235-2** | VeOmni `SP=1, EP=4, FSDP=8` (`ep_fsdp=2`) | `1×(TP=2,
DP=4, EP=8)` | 61.8 GB (`rank_local`) | 15.65 s | **9.65 s** (48.7 GB/s)
| 11.08 s | **1.62×** / **1.15×** |
| **V235-3** | VeOmni `SP=2, EP=8, FSDP=4` | `1×(TP=1, DP=8, EP=8)` |
69.4 GB (`named_tensors`) | 12.79 s | 9.42 s (49.9 GB/s) | **9.36 s** |
**1.36×** / 0.99× |
| **M235-1** | Megatron `TP=2, DP=4, EP=8` | `1×(TP=8, EP=8)` | 56.2 GB
(`rank_local`) | 5.07 s | **3.62 s** (129.7 GB/s) | 11.11 s | **1.40×**
/ **3.06×** |
| **M235-2** | Megatron `TP=2, PP=2, DP=2, EP=4` | `1×(TP=8, EP=8)` |
56.2 GB (`rank_local`) | 8.24 s | **6.02 s** (78.2 GB/s) | 10.92 s |
**1.37×** / **1.82×** |
| **M235-3** | Megatron `TP=2, PP=2, DP=2, EP=4` | `1×(TP=2, DP=4,
EP=8)` | 61.8 GB (`rank_local`) | 9.23 s | **6.83 s** (68.9 GB/s) |
11.04 s | **1.35×** / **1.62×** |
| **M235-4** | Megatron `TP=2, DP=4, EP=4, ETP=2` | `1×(TP=8, EP=8)` |
56.2 GB (`rank_local`) | 8.97 s | **6.61 s** (71.1 GB/s) | 11.38 s |
**1.36×** / **1.72×** |

*(VeOmni 235B `named_tensors` fallback without safetensors headers also
verified bit-exact: V235-1 **10.22 s** vs. `nixl` 13.14 s / `nccl` 11.04
s; V235-2 **10.00 s** vs. `nixl` 14.52 s / `nccl` 11.08 s.)*

#### Cross-node 16×Ascend 950 (A5) & Single-node 16-Die Ascend A3
Validation & Benchmarks (8 Trainer NPUs → 8 Rollout NPUs)

Evaluated strictly disaggregated cross-node weight sync (**Node A:
8×Ascend 950 trainer → Node B: 8×Ascend 950 vLLM rollout**, Device UB
transport, `bucket_mb=512`, steady-state median of Sync 2–4) plus
single-node 16-die Ascend A3 (**8 trainer dies → 8 rollout dies**,
HCCS_SW/SIO transport) across both **VeOmni** and **Megatron-Core**
trainers against:
- `sharded_p2p` (`hixl`)
- `hccl` (HCCL broadcast checkpoint engine)

**Key Highlights:**
- **100% Bit-Exact & Greedy Parity across all 29 Ascend acceptance items
(25 A5 + 2 A3 + 2 functional gates):**
- `Qwen3.5-35B-A3B` (70.21 GB BF16, real weights; 7 VeOmni + 9 Megatron
on A5, plus A3-V3 & A3-M2): **7,488 / 7,488** parameters across 8
rollout NPUs matched bit-for-bit (SHA-256, 0 mismatches; includes 240
`ascend_conv1d_weight` tensors) with **4 / 4** greedy token reproduction
after zeroing rollout weights; vLLM `DP > 1` ownership reported `8/8`.
- `Qwen3-235B-A22B` (470.19 GB BF16, fixed random-init full-size
weights; 5 VeOmni runs across 3 topologies + 4 Megatron topologies on
A5): **6,792 / 6,792** parameters matched bit-for-bit against
independent / HCCL snapshots (0 mismatches) with generation smoke
passing.
- **3.69×–7.08× speedup on Ascend HIXL from removing payload checksums
(35B):** Across all 16 cross-node A5 35B topologies, steady-state
latency dropped vs. pre-removal by **4.49×–7.08×** on NPU staging (e.g.,
Megatron M6 **23.63 s → 3.34 s**, VeOmni V4 **55.22 s → 8.14 s**,
Megatron M8 **57.18 s → 8.53 s**) and **3.69×–3.73×** on CPU host
staging (V7 **27.61 s → 7.40 s**, M9 **27.78 s → 7.53 s**).
- **2.31×–4.24× faster than `hccl` on 235B and up to 2.67× faster on 35B
high-EP / multi-DP rollouts:**
- On 235B, `sharded_p2p` beat `hccl` in **all 9/9** A5 runs: Megatron
M235-1 reached **3.77 s** (**124.6 GB/s** effective model rate,
**4.24×** vs. `hccl` 16.00 s), M235-2/3/4 reached **5.44–6.01 s**
(**2.72×–2.96×**), and VeOmni V235-1/2/3 reached **6.36–7.22 s**
(**2.31×–2.40×**).
- On 35B, `sharded_p2p` outperformed `hccl` on **14/16** A5 topologies
(up to **2.67×** on VeOmni V6 and **2.19×** on Megatron M7) and **2/2**
single-node A3 topologies (**1.96×** on A3-V3, **1.93×** on A3-M2).
- Exceptions where `hccl` remained faster or tied: `M4` (5.72 s vs. 4.82
s, 0.84×) and `M9` (CPU staging 7.53 s vs. Device `hccl` 4.36 s, 0.58×;
same-host NPU staging drops M9 from 7.99 s → 5.72 s, with remaining gap
traced to per-expert mapping scan in vLLM 0.30.0 — 15,853 vs. 1,026 load
entries/worker/sync); `V4` (506.3 GiB full-expert 4-replica unicast) was
within run-to-run variance of `hccl` (8.14 s vs. 8.29 s; same-host 7.94
s vs. 8.29 s).

**1. VeOmni × vLLM — `Qwen3.5-35B-A3B` (70.21 GB BF16, steady-state
median, 8T → 8R, Ascend 950 A5)**

| Case | Trainer (`SP/EP/FSDP`) | Rollout (8 NPUs) | Staging / Wire |
`hccl` | **`sharded_p2p` (`hixl`)** | Speedup vs `hccl` |
|---|---|---|---|---:|---:|---:|
| **V1** | `2/4/2` (`rep=2`) | `4×(TP=2, EP=2)` | NPU / 266.3 GiB | 7.98
s | **5.27 s** | **1.51×** |
| **V2** | `2/8/4` | `4×(TP=2, EP=2)` | NPU / 266.3 GiB | 8.19 s |
**5.14 s** | **1.59×** |
| **V3** | `2/8/4` | `1×(TP=8, EP=8)` | NPU / 73.8 GiB | 7.51 s | **2.96
s** | **2.54×** |
| **V4** | `2/8/4` | `4×(TP=2, EP=1)` | NPU / 506.3 GiB | 8.29 s | 8.14
s | 1.02× |
| **V5** | `2/2/4` (`ep_fsdp=4`) | `1×(TP=2, DP=4, EP=8)` | NPU / 86.3
GiB | 8.15 s | **3.27 s** | **2.49×** |
| **V6** | `2/8/4` | `1×(TP=1, DP=8, EP=8)` | NPU / 103.1 GiB | 7.77 s |
**2.91 s** | **2.67×** |
| **V7** | `2/8/4` | `4×(TP=2, EP=2)` | **CPU** / 266.3 GiB | 8.41 s |
**7.40 s** | **1.14×** |

**2. Megatron × vLLM — `Qwen3.5-35B-A3B` (70.21 GB BF16, 3D Grouped MoE,
steady-state median, 8T → 8R, Ascend 950 A5)**

| Case | Trainer (`TP/CP/PP/DP/EP/ETP`) | Rollout (8 NPUs) | Staging /
Wire | `hccl` | **`sharded_p2p` (`hixl`)** | Speedup vs `hccl` |
|---|---|---|---|---:|---:|---:|
| **M1** | `2/1/1/4/4/1` | `4×(TP=2, EP=2)` | NPU / 266.3 GiB | 6.50 s |
**5.45 s** | **1.19×** |
| **M2** | `2/1/1/4/8/1` | `1×(TP=8, EP=8)` | NPU / 73.8 GiB | 4.22 s |
**2.46 s** | **1.72×** |
| **M3** | `2/2/1/2/4/1` (`CP=2`) | `4×(TP=2, EP=2)` | NPU / 266.3 GiB |
7.88 s | **5.56 s** | **1.42×** |
| **M4** | `2/1/2/2/4/1` (`PP=2`) | `4×(TP=2, EP=2)` | NPU / 266.3 GiB |
**4.82 s** | 5.72 s | 0.84× |
| **M5** | `2/2/2/1/4/1` (4D) | `2×(TP=4, EP=4)` | NPU / 138.0 GiB |
6.20 s | **3.71 s** | **1.67×** |
| **M6** | `1/1/2/4/4/1` (`PP=2`) | `1×(TP=2, DP=4, EP=8)` | NPU / 86.3
GiB | 5.40 s | **3.34 s** | **1.62×** |
| **M7** | `2/1/1/4/4/2` (`ETP=2`) | `1×(TP=8, EP=8)` | NPU / 73.8 GiB |
7.69 s | **3.51 s** | **2.19×** |
| **M8** | `2/1/2/2/1/2` (`PP=2, EP=1, ETP=2`) | `2×(TP=4, EP=1)` | NPU
/ 498.0 GiB | 11.83 s | **8.53 s** | **1.39×** |
| **M9** | `2/1/1/4/8/1` | `4×(TP=2, EP=2)` | **CPU** / 266.3 GiB |
**4.36 s** | 7.53 s | 0.58× |

**3. Large-Scale 235B — `Qwen3-235B-A22B` (470.19 GB BF16, steady-state
median, 8T → 8R, Ascend 950 A5)**

| Case | Framework & Trainer | Rollout (8 NPUs) | Total Wire / Format |
`hccl` | **`sharded_p2p` (`hixl`)** | Speedup vs `hccl` |
|---|---|---|---|---:|---:|---:|
| **V235-1** | VeOmni `SP=1, EP=8, FSDP=8` | `1×(TP=8, EP=8)` | 439.3
GiB (`rank_local`) | 16.24 s | **6.97 s** (67.5 GB/s) | **2.33×** |
| **V235-2** | VeOmni `SP=1, EP=4, FSDP=8` (`ep_fsdp=2`) | `1×(TP=2,
DP=4, EP=8)` | 483.0 GiB (`rank_local`) | 17.32 s | **7.22 s** (65.2
GB/s) | **2.40×** |
| **V235-3** | VeOmni `SP=2, EP=8, FSDP=4` | `1×(TP=1, DP=8, EP=8)` |
542.2 GiB (`named_tensors`) | 14.68 s | **6.36 s** (73.9 GB/s) |
**2.31×** |
| **M235-1** | Megatron `TP=2, DP=4, EP=8` | `1×(TP=8, EP=8)` | 439.3
GiB (`rank_local`) | 16.00 s | **3.77 s** (124.6 GB/s) | **4.24×** |
| **M235-2** | Megatron `TP=2, PP=2, DP=2, EP=4` | `1×(TP=8, EP=8)` |
439.3 GiB (`rank_local`) | 16.07 s | **5.44 s** (86.5 GB/s) | **2.96×**
|
| **M235-3** | Megatron `TP=2, PP=2, DP=2, EP=4` | `1×(TP=2, DP=4,
EP=8)` | 483.0 GiB (`rank_local`) | 16.83 s | **5.89 s** (79.9 GB/s) |
**2.86×** |
| **M235-4** | Megatron `TP=2, DP=4, EP=4, ETP=2` | `1×(TP=8, EP=8)` |
439.3 GiB (`rank_local`) | 16.36 s | **6.01 s** (78.2 GB/s) | **2.72×**
|

*(VeOmni 235B `named_tensors` runs also verified bit-exact: V235-1
**6.91 s** / 68.0 GB/s vs. `hccl` 16.24 s, **2.35×**; V235-2 **7.21 s**
/ 65.2 GB/s vs. `hccl` 17.32 s, **2.40×**.)*

**4. Single-Node 16-Die Ascend A3 — `Qwen3.5-35B-A3B` (70.21 GB BF16,
steady-state median, 8T → 8R, HCCS_SW/SIO)**

| Case | Framework & Trainer | Rollout (8 dies) | Staging / Wire |
`hccl` | **`sharded_p2p` (`hixl`)** | Speedup vs `hccl` |
|---|---|---|---|---:|---:|---:|
| **A3-V3** | VeOmni `SP=2, EP=8, FSDP=4` | `1×(TP=8, EP=8)` | NPU /
73.8 GiB | 8.95 s | **4.57 s** | **1.96×** |
| **A3-M2** | Megatron `TP=2, DP=4, EP=8` | `1×(TP=8, EP=8)` | NPU /
73.8 GiB | 7.52 s | **3.91 s** | **1.93×** |

*(Notes: Multi-DP cases (`V5`, `V6`, `M6`, `V235-2`, `V235-3`, `M235-3`)
used a test-entry compatibility shim for the container's vLLM 0.30;
`V235-3` used `0.90` memory utilization with `1536/1536 MiB` HCCL
buffers to clear KV-cache init; A3 runs retained the test-entry IPC init
guard. Sync 1 includes one-time layout planning/export (9.8–15.7 s on
VeOmni A5; 24.2–86.3 s on Megatron A5; 210.1 s on A3-M2), and 235B
`rank_local` ownership prep takes ~96–112 s outside the sync timer
(`named_tensors` <0.06 s).)*

#### Earlier validation (before the fixed-size completion protocol)

**CPU unit tests (223 passed):**

```bash
pytest -sv \
  tests/checkpoint_engine/test_sharded_p2p_layout_on_cpu.py \
  tests/checkpoint_engine/test_sharded_p2p_on_cpu.py \
  tests/checkpoint_engine/test_vllm_weight_transfer_on_cpu.py \
  tests/workers/rollout/test_vllm_cli_args_on_cpu.py
```

**L0 P2P capability CPU + 8xH20 GPU contract tests (44 passed):**

```bash
pytest -sv \
  tests/plugin/test_p2p_capability_on_cpu.py \
  tests/plugin/test_p2p_contract_on_gpu.py
```

**Bucketed weight transfer IPC tests (12 passed, 5 SHM skipped on
CUDA):**

```bash
pytest -sv tests/utils/test_bucketed_weight_transfer.py
```

**8xH20 GPU `sharded_p2p` E2E tests (13/13 scenarios verified):**

```bash
SHARDED_P2P_TEST_MODEL=/data/jackjjzhong/models/Qwen3-0.6B \
SHARDED_P2P_MOE_TEST_MODEL=/data/jackjjzhong/models/Qwen3-30B-A3B \
pytest -sv tests/checkpoint_engine/test_sharded_p2p_on_gpu.py

SHARDED_P2P_MOE_TEST_MODEL=/data/jackjjzhong/models/tiny-qwen3-moe \
pytest -sv tests/checkpoint_engine/test_sharded_p2p_on_gpu.py -k "fake_ep_ownership and fsdp"
```

- `test_sharded_p2p_correctness` (`[1-1-cuda]`, `[1-1-cpu]`,
`[2-2-cuda]`, `[2-2-cpu]`, `[2-6-cuda]`, `[2-6-cpu]`): **6 passed** —
bit-exact weights across 311 tensors (`2 -> 6` CUDA steady-state sync of
`8.60 GiB` in `0.123 s`).
- Previous fault-injection, retry, and sync-ID mismatch tests: **3
passed**. WRITE failure injection now replaces the earlier
byte-corruption tests.
- `test_sharded_p2p_fake_ep_ownership[megatron]` on `Qwen3-30B-A3B`
(`TP=2, EP=2` -> 2 mock `EP=2` generators, `58.2 GiB` / `6,483` params):
**1 passed** (steady-state `5.55 s`, metadata `8.85 MB -> 1.54 KB`).
- `test_sharded_p2p_fake_ep_ownership[fsdp]` on `tiny-qwen3-moe`
(single-GPU FP32 FSDP on `Qwen3-30B-A3B` exceeds 96 GiB H20 HBM): **1
passed**.
- `test_sharded_p2p_rank_local_tp2` (`[1]`, `[2]`): **2 passed**
(steady-state `0.075 s` / `0.113 s`, exact `0.5x` rank-local layout).

**Sanity checks:** `ruff check`, `ruff format --check`,
`check_device_api_usage.py`, `check_import_boundaries.py`,
`check_docs_time_info.py`, `check_license.py`, `validate_structure.py`,
`check_docstrings.py`, and `compileall` all pass.

### API and Usage Example

```yaml
actor_rollout_ref:
  rollout:
    checkpoint_engine:
      backend: sharded_p2p
      update_weights_bucket_megabytes: 512
      engine_kwargs:
        sharded_p2p:
          device: auto             # prefer accelerator; use CPU for Host-RoCE-only backends
          p2p_backend: auto        # L0 P2P transport: auto (nixl on GPU, hixl on NPU), nixl, hixl, loopback
          rollout_dtype: bfloat16  # wire dtype of floating-point weights; match the rollout dtype
          ownership: adapter       # send each rollout worker only what it loads; "all" sends everything
```

### Design & Code Changes

- `verl/checkpoint_engine/sharded_p2p_checkpoint_engine.py` (renamed
from `sharded_nixl_checkpoint_engine.py`): implements
`ShardedP2PCheckpointEngine` (`sharded_p2p`) over
`verl.plugin.platform.p2p.P2PEngine` and `_ZmqSideChannel`, with
device-neutral buffer allocation (`alloc_pinned_host` /
`alloc_p2p_device`), `MemHandle.remote_region`-based peer addressing,
and `p2p.quiesce()` retry safety.
- `verl/checkpoint_engine/sharded_p2p_layout.py` (renamed from
`sharded_nixl_layout.py`) & `verl/checkpoint_engine/__init__.py`:
renames layout module and registers `ShardedP2PCheckpointEngine` under
`"sharded_p2p"`.
- `verl/workers/rollout/vllm/utils/bucketed_weight_transfer.py`: stages
CPU-resident large weights onto the accelerator before `reduce_tensor`
in IPC mode.
- `verl/trainer/config/rollout/rollout.yaml`,
`verl/trainer/utils/config.py`,
`verl/workers/qat/compressed_tensors.py`,
`verl/workers/rollout/base.py`,
`verl/workers/rollout/vllm/vllm_async_server.py`,
`verl/workers/rollout/vllm/utils/rank_local_bake.py`: updates backend
name, LoRA/quantization/EPLB startup guards, and docstrings to
`sharded_p2p`.
- `docs/advance/sharded_p2p_weight_sync.md`, `docs/index.rst`,
`verl/checkpoint_engine/README.md`: updates architecture and usage
documentation for `sharded_p2p` over NIXL and Ascend HIXL.
- `tests/checkpoint_engine/test_sharded_p2p_on_cpu.py`,
`test_sharded_p2p_layout_on_cpu.py`, `test_sharded_p2p_on_gpu.py`,
`test_utils.py`, `test_vllm_weight_transfer_on_cpu.py`,
`tests/workers/rollout/test_vllm_cli_args_on_cpu.py`: adds end-to-end
CPU `LoopbackEngine` tests and updates layout, GPU/NPU, and vLLM unit
tests.

### Checklist Before Submitting

- [x] Read the [Contribute
Guide](https://github.com/verl-project/verl/blob/main/CONTRIBUTING.md).
- [x] Apply [pre-commit
checks](https://github.com/verl-project/verl/blob/main/CONTRIBUTING.md#code-linting-and-formatting).
- [x] Add / Update [the
documentation](https://github.com/verl-project/verl/tree/main/docs).
- [x] Add unit or end-to-end test(s) to [the CI
workflow](https://github.com/verl-project/verl/tree/main/.github/workflows)
to cover all the code
(`tests/checkpoint_engine/test_sharded_p2p_on_cpu.py` and
`test_sharded_p2p_layout_on_cpu.py` are auto-discovered by
`cpu_unit_tests.yml`; `test_sharded_p2p_on_gpu.py` is auto-discovered by
accelerator unit test workflows).
- [ ] Once your PR is ready for CI, send a message in [the `ci-request`
channel](https://verl-project.slack.com/archives/C091TCESWB1).
- [ ] Recipe submodule: not affected.

AI assistance was used for rebasing, implementation adaptation, test
authoring, and drafting this PR description. The earlier CPU and 8xH20
GPU validation and the fixed-size protocol rerun are reported separately
above.

---------

Co-authored-by: Cursor <cursoragent@cursor.com>
- [Y2Z/monolith](https://github.com/Y2Z/monolith) [2](https://github.com/Y2Z/monolith/commits): add man/monolith.1 manual page and drift check test
- [alibaba/open-code-review](https://github.com/alibaba/open-code-review) [1](https://github.com/alibaba/open-code-review/commits): fix(gitlab_ci): send old_line for unchanged line_range endpoints (#2299)

Co-authored-by: qac <qac@747868.xyz>
- [anthropics/anthropic-sdk-python](https://github.com/anthropics/anthropic-sdk-python) [1](https://github.com/anthropics/anthropic-sdk-python/commits): Merge pull request #1272 from anthropics/synced/published

release: 2.23.0
- [anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python) [1](https://github.com/anthropics/claude-agent-sdk-python/commits): chore: bump bundled CLI version to 2.1.353
- [awesomedata/awesome-public-datasets](https://github.com/awesomedata/awesome-public-datasets) [1](https://github.com/awesomedata/awesome-public-datasets/commits): Update README sha: 153156412769d794c66844b72e6d835a5818665f
- [bumptech/glide](https://github.com/bumptech/glide) [1](https://github.com/bumptech/glide/commits): Add an experiment to stop holding the EngineJob lock while calling Glide request callbacks.

Clearing or starting a load takes the request lock, then Engine, then EngineJob. Delivering a result took the request lock and EngineJob and then called the callback while holding both. Callbacks can go back into Engine (a finished full-size request clears its thumbnail, a failed request starts its error fallback), which reverses the order. When callbacks run on Glide's own threads, for example with submit() or a direct executor, two threads can each hold one lock and wait for the other.

With the new GlideBuilder.experimentalSetReleaseEngineJobLockBeforeCallbacks option (default off), EngineJob checks that the callback is still registered and copies the result fields under the EngineJob lock, releases it, and then calls the callback (and unregisters it afterwards, as before) while still holding the request lock. SingleRequest.cancel runs under the same request lock, so a cleared request still cannot receive a result. GlideException's origin field is now volatile because callbacks for different requests sharing a failed job are no longer serialized, and each calls setOrigin on the same exception. With the option off, behaviour is unchanged.

PiperOrigin-RevId: 1047640891
- [cel-expr/cel-spec](https://github.com/cel-expr/cel-spec) [1](https://github.com/cel-expr/cel-spec/commits): Update .bcr/presubmit.yml to test Bazel 9.x and 8.x (#550)

Mirror the changes from bazelbuild/bazel-central-registry#12323:
- Replace Bazel 7.x with 9.x in matrix.bazel (latest two stable majors).
- Pass --incompatible_autoload_externally=+@rules_cc for Bazel 9 until
  rules_go is bumped past 0.53.0.
- [cnlohr/rv003usb](https://github.com/cnlohr/rv003usb) [1](https://github.com/cnlohr/rv003usb/commits): Merge pull request #146 from tanakamasayuki/v00x-keepalive-t0

Fix t0 clobbered by SE0 keepalive on CH32V00x
- [cv-cat/Spider_XHS](https://github.com/cv-cat/Spider_XHS) [1](https://github.com/cv-cat/Spider_XHS/commits): docs: add AdsPower sponsor ad (#199)

Co-authored-by: cloud-1104 <a694967190@gmail.com>
- [geerlingguy/mini-rack](https://github.com/geerlingguy/mini-rack) [1](https://github.com/geerlingguy/mini-rack/commits): Issue #354: Add MikroTik CRS804-DDQ and FS.COM S3240C/S3400C half-width switches. (#355)

Co-authored-by: geerlingbot <geerlingbot@users.noreply.github.com>
- [gibbok/typescript-book](https://github.com/gibbok/typescript-book) [1](https://github.com/gibbok/typescript-book/commits): TypeScript 7.1 stable localized labels (#317)

* news: add TypeScript 7.1 stable release (root)

* news: add TypeScript 7.1 stable release (zh-cn)

* news: add TypeScript 7.1 stable release (it-it)

* news: add TypeScript 7.1 stable release (pt-br)

* news: add TypeScript 7.1 stable release (sv-se)

* news: add TypeScript 7.1 stable release (bg-bg)

* news: add TypeScript 7.1 stable release (es-es)

* news: add TypeScript 7.1 stable release (ja-jp)

* news: add TypeScript 7.1 stable release (fr-fr)

* news: add TypeScript 7.1 stable release (ko-kr)

* news: add TypeScript 7.1 stable release (id-id)

* news: add TypeScript 7.1 stable release (de-de)

* news: add TypeScript 7.1 stable release (pl-pl)

* news: add TypeScript 7.1 stable release (tr-tr)

* news: add TypeScript 7.1 stable release (cs-cz)

* news: add TypeScript 7.1 stable release (vi-vn)

* news: add TypeScript 7.1 stable release (th-th)

* news: add TypeScript 7.1 stable release (ru-ru)

* news: add TypeScript 7.1 stable release (ar)

* news: localize publication label (zh-cn)

* news: localize publication label (pt-br)

* news: localize publication label (it-it)

* news: localize publication label (sv-se)

* news: localize publication label (bg-bg)

* news: localize publication label (es-es)

* news: localize publication label (ja-jp)

* news: localize publication label (fr-fr)

* news: localize publication label (ko-kr)

* news: localize publication label (id-id)

* news: localize publication label (de-de)

* news: localize publication label (pl-pl)

* news: localize publication label (tr-tr)

* news: localize publication label (cs-cz)

* news: localize publication label (vi-vn)

* news: localize publication label (th-th)

* news: localize publication label (ru-ru)

* news: localize publication label (ar)
- [herdrdev/herdr-core](https://github.com/herdrdev/herdr-core) [1](https://github.com/herdrdev/herdr-core/commits): fix(windows): report win32 input mode so codex preserves pasted messages
- [lbeckman314/mdbook-latex](https://github.com/lbeckman314/mdbook-latex) [1](https://github.com/lbeckman314/mdbook-latex/commits): Merge pull request #24 from lbeckman314/feat/modernize

Feat/modernize
- [mattpocock/skills](https://github.com/mattpocock/skills) [1](https://github.com/mattpocock/skills/commits): wizard: re-prompt on an undecodable .env value instead of wiping it (#1504)

* fix(wizard): re-prompt on undecodable .env values instead of wiping them

* wizard: style pass on the undecodable .env fix

Shorter comments, a one-line retry guard in ask and ask_secret, and the
contributor credited in the changeset. Behaviour unchanged.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* wizard: changeset says the value is no longer wiped, not that it is kept

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

---------

Co-authored-by: shuhuNB515 <3255846136@qq.com>
Co-authored-by: Matt Pocock <bot@x>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
- [merbanan/rtl_433](https://github.com/merbanan/rtl_433) [1](https://github.com/merbanan/rtl_433/commits): Fix expand_topic_string length tracking (closes #3858)
- [meta/TextLayoutBuilder](https://github.com/meta/TextLayoutBuilder) [1](https://github.com/meta/TextLayoutBuilder/commits): Test Arabic counts after Android 15 reuses a layout builder

Summary:
Subscriber Hub showed short Arabic counts on two lines. Existing tests check the pooled builder flags. This regression checks the rendered line count for ٨٨ and ٦٩٧ at their measured width on two consecutive layouts. It uses the existing reset and changes no production code.

___

landed-with-radar-review

Differential Revision: D139671674

fbshipit-source-id: e2ffe61c52d25eb81b132a49b2916c9cf0ce6987
- [openclaw/gogcli](https://github.com/openclaw/gogcli) [1](https://github.com/openclaw/gogcli/commits): fix: use patched Node 26 for worker CI and documentation builds (#1392)

* fix: use patched Node 26 for worker CI and documentation builds

* docs: record the Node patch for worker CI and documentation builds
- [openclaw/imsg](https://github.com/openclaw/imsg) [1](https://github.com/openclaw/imsg/commits): fix: use patched Node 26 for documentation tests and release builds (#432)
- [sbarex/SourceCodeSyntaxHighlight](https://github.com/sbarex/SourceCodeSyntaxHighlight) [1](https://github.com/sbarex/SourceCodeSyntaxHighlight/commits): Merge pull request #274 from dnicolson/patch-1

Check if CLI tool is a symlink
- [servo/html5ever](https://github.com/servo/html5ever) [1](https://github.com/servo/html5ever/commits): Add `<search>` to the list of special tags (#823)

This is parts of the specification, so the addition here seems pretty
straight-forward.

Fixes #822.

Signed-off-by: Martin Robinson <mrobinson@igalia.com>