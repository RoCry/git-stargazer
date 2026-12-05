# Recent Activity in Starred Repositories
_176 active repos with 4662 new commits_

## [agent-skills](https://github.com/topics/agent-skills)
- [alibaba/open-code-review](https://github.com/alibaba/open-code-review) [8](https://github.com/alibaba/open-code-review/commits): llmloop: feed zero-tool-call rounds to the empty-round guard (#2011)

Co-authored-by: Batianxieshen1 <280706568+Batianxieshen1@users.noreply.github.com>
Co-authored-by: Kite <254839944+lizhengfeng101@users.noreply.github.com>
- [anthropics/skills](https://github.com/anthropics/skills) [1](https://github.com/anthropics/skills/commits): Update claude-api skill: harness audit, vision, and SDK examples (#2335)

* Update claude-api skill: harness audit, image coordinates, and SDK examples

Add guides for auditing agent harnesses and working with image coordinates, and expand the SDK examples. Update API guidance to match current behavior, including tool approvals, thinking-block checks, and platform support.

Co-authored-by: lance <lance@anthropic.com>

* Fix tool loop, approval, and container handling in claude-api skill

Prevent the updated examples from running cut-off or unapproved tool calls, and preserve containers, citations, and caller data between requests. Also correct code execution results, eval retries, file limits, and combined audit rules.

Co-authored-by: lance <lance@anthropic.com>

---------

Co-authored-by: Claude <noreply@anthropic.com>

## [ai](https://github.com/topics/ai)
- [openclaw/openclaw](https://github.com/openclaw/openclaw) [634](https://github.com/openclaw/openclaw/commits): fix: keep Gateway connections working after an expired certificate rollback (#212837)

Co-authored-by: daniel-lxs <57051444+daniel-lxs@users.noreply.github.com>
- [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) [578](https://github.com/NousResearch/hermes-agent/commits): chore(catalog): re-pin hermes-tag to v0.5.1 (loads again where Feishu/DingTalk are plugins)

The listed v0.5.0 pin imports core platform modules that moved to plugins,
so the entry carried an upper version bound and a known issue. v0.5.1
finds the platform through the published registry and fails closed.
- [BasedHardware/omi](https://github.com/BasedHardware/omi) [361](https://github.com/BasedHardware/omi/commits): SCA-6801: Scope the retired Sync env ratchet exception (#27397)

## What changed and why

Follow-up to #27370 (SCA-6801). Its only PR-owned commit after the
approved commit `85994a070abdc` dropped every bare uppercase list item
in backend YAML from the retired-artifact scan. A retired environment
key in an unrelated list could therefore evade the ratchet.

Confine the exception to bare service-level `forbidden_env` entries in
the runtime manifest and its prod overlay. Both carry the retired keys
so Cloud Run removes them on deploy. The scanner continues to inspect
active env mappings, other lists, and other YAML files.

## Product invariants affected

none

## How it was verified

- On Apple Silicon with Python 3.11, `backend/test.sh` passed all 63
tests across `test_sync_legacy_import_ratchet.py` and
`test_cloud_run_forbidden_env_deploy.py`. The two cases for unrelated
YAML lists reproduced the false negative before narrowing the exception.
- `make preflight` passed all 38 checks.
- At the original merge `c6422dca0e1e`, the Listen epoch inventory
passed with 150 writers and all 10 focused tests passed. [Main Release
Eligibility run
47402261370](https://github.com/BasedHardware/omi/actions/runs/47402261370)
succeeded.

## Tests

The parameterized regression covers removals in both files, a list
following the removal block, a legacy key in an env mapping, and bare
list items elsewhere.

UI-Evidence: none

Failure-Class: none

<!-- This is an auto-generated description by cubic. -->
<a
href="https://cubic.dev/pr/BasedHardware/omi/pull/27397?utm_source=github"
target="_blank" rel="noopener noreferrer"
data-no-image-dialog="true"><picture><source
media="(prefers-color-scheme: dark)"
srcset="https://www.cubic.dev/buttons/review-in-cubic-dark.svg"><source
media="(prefers-color-scheme: light)"
srcset="https://www.cubic.dev/buttons/review-in-cubic-light.svg"><img
alt="View guided diff"
src="https://www.cubic.dev/buttons/review-in-cubic-light.svg"></picture></a>
<a
href="https://www.cubic.dev/action/auto-fix/pr/BasedHardware/omi/27397?returnTo=https%3A%2F%2Fgithub.com%2FBasedHardware%2Fomi%2Fpull%2F27397&source=description"
target="_blank" rel="noopener noreferrer"
data-no-image-dialog="true"><picture><source
media="(prefers-color-scheme: dark)"
srcset="https://www.cubic.dev/buttons/turn-on-auto-fix-dark.svg"><source
media="(prefers-color-scheme: light)"
srcset="https://www.cubic.dev/buttons/turn-on-auto-fix-light.svg"><img
alt="Turn on auto-fix"
src="https://www.cubic.dev/buttons/turn-on-auto-fix-light.svg"></picture></a>
<!-- End of auto-generated description by cubic. -->
- [unslothai/unsloth](https://github.com/unslothai/unsloth) [180](https://github.com/unslothai/unsloth/commits): Studio: re-land Qwen-Image-2.1 16 GB text encoder residency, with idle-only 16384-row CUTLASS races (#21515)

* Studio: re-land Qwen-Image-2.1 16 GB text encoder residency between text-to-image requests (#21422)

Re-applies #21422 (reverted in #21462) on current main, keeping #21457's module-id keyed release bookkeeping and
#21460's single _chain_restores.

* Studio: the deferred 16384-row CUTLASS race runs only while idle and gives way to a render

After the first Qwen-Image-2.1 edit on an L4, each 8192+ row weight shape queued a 16384-row race as the next
render's quota unit: the text-to-image after the edit waited ~2.9 s for it and the next one ~1.6 s, and each race
emptied the allocator cache. With the text encoder resident (#21422) the race fit after every first edit; on main
it fit when the edit left enough driver-free memory.

- 16384-row units go to an idle-only job: no render waits on them as its quota.
- An idle unit stops at its next timing check once a render begins and is retried in a later idle spell.
- UNSLOTH_DIFFUSION_INT8_CUTLASS_HUGE_IDLE=0 restores the quota unit that runs to the end.

* Reduce comments
- [kortix-ai/CompanyOS](https://github.com/kortix-ai/CompanyOS) [109](https://github.com/kortix-ai/CompanyOS/commits): fix(ui): frame embedded child show card previews from their own session (KRTX-5445) (#13785)

## Demo video

After: a helper's show card, opened inside the lead's session, frames
the helper's own app ("CHILD COMPUTER"), not the lead's app on the same
port. Recorded on the local stack with synthetic data.

https://github.com/user-attachments/assets/90cc79d3-a479-4418-8746-fd1acafb1e1d

![Before: on origin/dev the helper's card frames the lead's app on port
3000](https://github.com/user-attachments/assets/6268ec7b-cffd-4cc3-8e9a-2771e9f0fc7a)
![After: with this PR the helper's card frames the helper's own app on
port
3000](https://github.com/user-attachments/assets/5569cfc4-8ebc-4608-9ea8-5fc761508913)

## Quick verification

- Outcome: a `show` card inside an embedded child transcript (a helper
session shown beside its lead, `SessionPeek`) now frames a `localhost`
URL or a `/workspace/*.html` file from the child session's computer.
Before, it went through the active session's proxy and showed the lead's
service (or nothing). Main-session cards are unchanged. Closes
KRTX-5445.
- Root cause: `useProxyUrl`
(packages/ui/src/session/tool/shared/infrastructure-preview.tsx) always
built the frame URL from the active runtime's sandbox id. It now reads
the transcript's owner (`useFilePreview().owner`, set only while
embedded), loads that session's row through the shared
`useWorkspaceSession` query and swaps in its sandbox id. Until the row
loads, or when the child has no computer, the URL stays unproxied and
the card waits; it never frames the active computer. All callers
(`useServicePreview`, the show-card actions in `show-helpers.tsx`) go
through this one hook.
- Try it: in a session, ask the agent to start a helper in a separate
session that serves a page on port 3000 and shows
`http://localhost:3000/`, while the lead serves a different page on the
same port. Open the helper beside the lead: the card shows the helper's
page.
- Regression test
`packages/ui/src/session/agents/child-show-preview.test.tsx` renders the
real `ShowTool` inside `ProjectScope` for a child while the parent is
the active computer (fetch faked at the network edge). Red at
origin/dev, before the fix (3 of 4 fail and frame `parent-box`):

```
$ bun test --isolate src/session/agents/child-show-preview.test.tsx   # infrastructure-preview.tsx at origin/dev
Received: "https://api.example.test/v1/p/parent-box/3000/"
(fail) an embedded child show card frames its localhost app from the child computer
Received: "https://api.example.test/v1/p/parent-box/3211/open?path=/workspace/site/index.html"
(fail) an embedded child show card frames its /workspace HTML file from the child computer
Received: "https://api.example.test/v1/p/parent-box/3000/"
(fail) a child with no computer never frames the active parent computer
(pass) a main-session show card keeps the active computer
 1 pass
 3 fail
```

With the fix, plus every test file that renders the changed hook (show
tool, service preview, child file preview, subagent dialog):

```
$ bun test --isolate src/session/agents/child-show-preview.test.tsx src/session/tool/tools/show-tool.test.tsx src/session/tool/shared/infrastructure.test.tsx src/session/agents/child-file-preview.test.tsx src/session/agents/subagent-dialog.test.tsx
 69 pass
 0 fail
Ran 69 tests across 5 files. [5.86s]
```

Whole `@kortix/ui` unit suite (`cd packages/ui && pnpm test`): `10082
pass, 1 fail, Ran 10083 tests across 925 files`. Pre-existing:
`workspace-settings-route.test.ts` ("every renamed tab lands on its
workspace section") fails the same at origin/dev 3df8c8e38d (Expected
`/workspaces/p1/admin/security`, Received
`/workspaces/p1/admin/general`); this PR does not touch it.

- `pnpm --filter @kortix/ui typecheck` (tsgo) → exit 0; `npx eslint` on
both changed files → exit 0.
- Local stack (`pnpm worktree start`, web :13000): a lead session and a
helper session on two separate computers. With
`infrastructure-preview.tsx` at origin/dev the helper's card iframe
pointed at the lead's sandbox and showed "PARENT COMPUTER". With this PR
it points at the helper's sandbox and shows "CHILD COMPUTER" (the
before/after screenshots above).
- **Risk:** low. The change only touches embedded transcripts, where
`useFilePreview().owner` is set. A board peek with no active session
still has no owner and keeps today's behavior (the card waits). The
extra session-row read shares the `qk.project.session` cache entry that
the subagent dialog already loads. Undo by reverting the commit.
- Self-review: 1 item found and fixed (the deprecated
`useProjectSession` alias replaced with `useWorkspaceSession`).
- suna-skills: contributing, create-pr, worktree, testing, learnings,
agent-browser
- ponytail: full · review: Lean already. Ship. · markers: 0

---------

Co-authored-by: Kortix Agent <292857086+agent-kortix@users.noreply.github.com>
- [t8y2/dbx](https://github.com/t8y2/dbx) [85](https://github.com/t8y2/dbx/commits): Add an expanded editor for long filter values (#15943)

* Add an expanded editor for long filter values

* Respect dialog order and restore focus after editing long filter values

---------

Co-authored-by: ThugKd <19286886+ThugKd@users.noreply.github.com>
Co-authored-by: wangqiurongbj <wangqiurongbj@kanyun.com>
- [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code) [45](https://github.com/QwenLM/qwen-code/commits): docs(e2e): move hosted shell guide out of root (#19189)

* docs(e2e): move hosted shell guide out of root

Co-authored-by: Qwen-Coder <qwen-coder@alibabacloud.com>

* docs: track committed E2E plans

Co-authored-by: Qwen-Coder <qwen-coder@alibabacloud.com>

* docs(e2e): link back to design docs with relative paths

Co-authored-by: Qwen-Coder <qwen-coder@alibabacloud.com>

* docs: keep E2E relocation focused

Co-authored-by: Qwen-Coder <qwen-coder@alibabacloud.com>

* docs: limit directory cleanup to required changes

Co-authored-by: Qwen-Coder <qwen-coder@alibabacloud.com>

* fix(e2e): drop redundant gitignore negation that defeats secret ignores

The `!.qwen/e2e-tests/**` negation was unnecessary — the directory line
alone keeps nested plans trackable — and, because Git applies rules in
order, it overrode the `.env` and `node_modules` ignores inside
`.qwen/e2e-tests/`. Pin the test to the load-bearing directory line so
it cannot be satisfied by the redundant `**` rule.

Co-authored-by: Qwen-Coder <qwen-coder@alibabacloud.com>

* fix(e2e): keep the runbook directory out of Prettier's scan

`.qwen/*` only excludes the `.qwen/e2e-tests` directory entry itself, so
un-ignoring that directory next to its parent makes every runbook below it
visible again. `scripts/lint.js` treats a `.gitignore` change as full-scope
lint, so Prettier scans the directory and fails on 23 files whose formatting
predates this PR.

Tracked files are unaffected by ignore rules: the relocated runbook stays in
the tree and `git ls-files` still reports it. Dropping the negation restores
the directory's previous ignored-but-tracked state.

* fix(e2e): revert stale trackability claims after gitignore revert

dee005be72 dropped both `.gitignore` negations back to the merge-base but
left two artifacts from the abandoned trackable-directory feature: the
install-script assertion still expects `!.qwen/e2e-tests/` (now absent, so
the test fails) and AGENTS.md still lists the directory under the committed
table. Revert both to base so the PR is only the guide relocation.

---------

Co-authored-by: test <test@example.com>
Co-authored-by: Qwen-Coder <qwen-coder@alibabacloud.com>
Co-authored-by: yiliang114 <yiliang114@users.noreply.github.com>
- [langgenius/dify](https://github.com/langgenius/dify) [44](https://github.com/langgenius/dify/commits): refactor(api): migrate console audio handlers to with_session (#47666)

Signed-off-by: Daemon4444 <172460322+Daemon4444@users.noreply.github.com>
Co-authored-by: Daemon4444 <172460322+Daemon4444@users.noreply.github.com>
Co-authored-by: Asuka Minato <i@asukaminato.eu.org>
- [screenpipe/screenpipe](https://github.com/screenpipe/screenpipe) [41](https://github.com/screenpipe/screenpipe/commits): Bump app to 2.7.207
- [Kiln-AI/Kiln](https://github.com/Kiln-AI/Kiln) [18](https://github.com/Kiln-AI/Kiln/commits): Merge pull request #2123 from Kiln-AI/claude/serene-babbage-jpfdg1

fix: send PostHog event requests to Kiln endpoint
- [google/adk-python](https://github.com/google/adk-python) [11](https://github.com/google/adk-python/commits): fix(workflow): preserve item rerun_on_resume across Node.model_copy

Initializing a `Node` subclass with `parallel_worker=True` previously assigned `self.rerun_on_resume = inner.rerun_on_resume`, which marked an unset `rerun_on_resume` in `model_fields_set` and overwrote the per-item default (`False`) with `True`. Cloning that node via `model_copy()`, `copy.deepcopy()`, or `pickle` then passed `rerun_on_resume=True` into the inner item node (or kept it when unwrapping with `parallel_worker=False`), causing items to rerun on resume.

- Store the per-item `rerun_on_resume` value in `_item_rerun_on_resume`, extract `_configure_parallel_worker()` (narrowing `_inner_node` to `_ParallelWorker | None` and clearing `max_parallel_workers` on the inner clone), and sync outer `rerun_on_resume` via `self.__dict__` without polluting `model_fields_set`.
- Update `Node.model_copy()` to carry `_item_rerun_on_resume` into the clone when `rerun_on_resume` is not explicitly overridden, keep unset `rerun_on_resume` out of `model_fields_set`, and reconfigure `_inner_node`.

Co-authored-by: Thomas Zettl <zettlt@google.com>
PiperOrigin-RevId: 1036622673
- [docling-project/docling](https://github.com/docling-project/docling) [4](https://github.com/docling-project/docling/commits): fix(docx,xlsx,pptx): keep every level of multi-level chart categories (#5683)

* fix(docx,xlsx,pptx): keep every level of multi-level chart categories

Signed-off-by: kartsan03 <kartsan03@gmail.com>

* fix(charts): keep at most 16 category levels in a chart table

Signed-off-by: kartsan03 <kartsan03@gmail.com>

---------

Signed-off-by: kartsan03 <kartsan03@gmail.com>
- [github/spec-kit](https://github.com/github/spec-kit) [4](https://github.com/github/spec-kit/commits): chore: release 1.4.8, begin 1.4.9.dev0 development (#5712)

* chore: bump version to 1.4.8

* chore: begin 1.4.9.dev0 development

---------

Co-authored-by: github-actions[bot] <41898282+github-actions[bot]@users.noreply.github.com>
- [JerryZLiu/Dayflow](https://github.com/JerryZLiu/Dayflow) [4](https://github.com/JerryZLiu/Dayflow/commits): release: update appcast for v2.9.10
- [openai/openai-agents-python](https://github.com/openai/openai-agents-python) [4](https://github.com/openai/openai-agents-python/commits): fix(models): explain unexpected responses to non-streaming Chat Completions calls (#6426)

* fix(models): explain unexpected responses to non-streaming Chat Completions calls

* fix(models): preserve the error for unexpected non-streaming responses
- [steel-dev/steel-browser](https://github.com/steel-dev/steel-browser) [4](https://github.com/steel-dev/steel-browser/commits): fix(api): queue DuckDB statements on the log storage connection (#469)

@duckdb/node-api fails a statement that starts while another is still
running on the same connection, with "Failed to execute prepared
statement". The previous duckdb-async bindings queued them. DuckDBStorage
shares one connection between buffered writes, queries, stats, export
and maintenance, so a log read that overlapped a flush could fail, and
so could the flush.

Wrap the connection so every statement runs one at a time, in call
order. This restores the old behaviour at the same throughput. Add a
regression test that overlaps writes, queries and stats.

Bump the version to 0.5.6.
- [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) [2](https://github.com/google-gemini/gemini-cli/commits): chore(deps): update workspace dependencies and sandbox runtime pins (#30594)
- [google/magika](https://github.com/google/magika) [2](https://github.com/google/magika/commits): Release Rust crates (#1656)
- [lutzroeder/netron](https://github.com/lutzroeder/netron) [1](https://github.com/lutzroeder/netron/commits): Update to 9.3.9
- [steipete/oracle](https://github.com/steipete/oracle) [1](https://github.com/steipete/oracle/commits): fix: harden browser selection and service authentication (#638)

All checks green at this head.

## [ai-agents](https://github.com/topics/ai-agents)
- [yetone/magpie](https://github.com/yetone/magpie) [243](https://github.com/yetone/magpie/commits): quota: a card still being read keeps its reading, never turns into a balance key (#9061)

`magpie quota agy-cli --json` flipped one agy-cli account between
kind subscription with 4 windows and kind balance with none ("no
balance endpoint known"), 5 of 8 calls to 3 (shrekcg, magpie 0.1.5692,
agy-cli 0.1.214).

Cause: `magpie quota` is a process of its own. Its first
SubscriptionUsage waits for a full read of every account, which now
includes agy-cli's read of the account agy is on (bun plus `agy usage`,
due again in a new process once the kept reading is 10 minutes old).
The CLI waits 15s. When that ran out first, SubscriptionUsage returned
nil and every account's card was gone. withUntold then made a card for
the provider named, and it made every such card kind balance, a key
with no balance endpoint. Whether the read beat 15s decided the kind.
Not the plugin: shrekcg saw it on older agy-cli too, and agy-cli
0.1.214's one-read-at-a-time only adds wait.

- SubscriptionUsage, when the caller stops waiting before the first read
  lands, gives the cards as kept (keptCards: each account's reading kept,
  plus agy-cli's and agy-tui's, which LoginUsage's accounts leave out).
  Each says "still being read" (ReadError) unless it already says why it
  stands.
- CachedCards (status line, /v1/magpie/quotas, other magpies) gives the
  same kept cards before a restarted magpie's first read lands. It had
  no agy-cli or agy-tui card till then.
- withUntold: a subscription's account with no card is kind
  subscription, saying nothing is read yet (or why its usage isn't read,
  UsageUnread). Never "no balance endpoint known".

Run, at 3c67f27451 (before the final rebase onto origin/main):
- mote: go test -timeout 45m ./internal/provider ./internal/cli
  ./internal/gateway ok; go vet ./... and GOOS=linux go vet -tags nogui
  ./... clean; -race -count=10 of the new test with TestAgyAutoRead* ok.
- xiaomi-gpu Windows: go vet ./... clean. go test ./... (full suite):
  the new tests pass. Every red in internal/cli and internal/provider is
  red the same on Windows at e4efebf70e, run there, and filed:
  TestLibraryProjectCmd (#7119), the Codex keychain tests (#2808),
  TestCodexSignInKnown and TestGitOnDisk* (#4446), TestLANNeighbours
  (#6025), TestPricerAllocatesNothingPerModel (#6024), TestQianwenSignIn
  (#8466), TestResolveKeptAcrossRequests (#4633), TestCodexUsageSaysWhy
  (#5341). Other reds are in packages this doesn't touch (#6068; Windows
  CI only compiles tests).
- gofmt -l clean.
- After rebasing onto origin/main e45bef708d (upstream touched only
  internal/provider/keys.go here), at e298d8de87 on mote: go vet of both
  packages clean; TestQuotaReportKeepsCardsWhileStillReading,
  TestAgyAuto*, TestAgyAsked*, TestQuota*, *Kept*, *Cached* in
  internal/provider and internal/cli ok.

Broken by hand: SubscriptionUsage's ctx.Done back to `return nil` makes
TestQuotaReportKeepsCardsWhileStillReading red (agy-cli's card []); the
CachedCards line back to withAccountReadings(nil) makes its
KeptQuotaReport check red; withUntold's kind back to balance makes
TestQuotaUntoldSubscriptionIsNoBalanceKey red.

Not tried: a full macOS go test ./... (mote had ~6 suites queued on its
lock, mica was at load 160+ on 12 cores, and WSL's disk wouldn't mount);
a real agy account (fakes only: the fake plugin and a held usage reply);
the GUI, which reads the gateway's long-lived cache and was not changed.
- [gptme/gptme](https://github.com/gptme/gptme) [60](https://github.com/gptme/gptme/commits): fix: address 5 deferred follow-ups from #5657 (lock guard, grok fsync, dedup-session, recovery deadline, webui baseUrl confirm) (#5658)

* fix(cli): don't trust lock-file PID to append terminal error under a foreign flock

Git-Session-Id: cfb07cd6-a756-4f91-bf0f-9ccb65645b27

* fix(grok): fsync refreshed token file before publishing it

Git-Session-Id: cfb07cd6-a756-4f91-bf0f-9ccb65645b27

* fix(memory): reject --dedup-session with plain-text stdin and no session id

Git-Session-Id: cfb07cd6-a756-4f91-bf0f-9ccb65645b27

* fix(llm): cap independent recovery scope by the enclosing request deadline

Git-Session-Id: cfb07cd6-a756-4f91-bf0f-9ccb65645b27

* fix(webui): confirm only a parsed http(s) baseUrl from link fragments

Git-Session-Id: cfb07cd6-a756-4f91-bf0f-9ccb65645b27

* fix(llm): cap selector provider timeouts to recovery allowance

Git-Session-Id: 23e4aa98-217d-52f6-8d7d-dc4f97d3b1bf

* test(llm): support timeout copies in degeneration client stub

Git-Session-Id: 23e4aa98-217d-52f6-8d7d-dc4f97d3b1bf

* fix: align stdin dedup and persisted server URL with review contracts

Treat non-object JSON stdin as non-hook input, while explicitly requested hook-json output stays fail-open on malformed input. Persist the parsed URL shown at approval instead of the raw control-character spelling. Pin POSIX terminal-error ownership with a real locked LogManager rather than restoring unsafe PID checks.

Git-Session-Id: fa4d47e2-05f0-526e-85af-820f0dc36a43
- [slopus/happy](https://github.com/slopus/happy) [56](https://github.com/slopus/happy/commits): ios: Happy Cloud steps share one pill width (welcome's 280-min rule) and the ⋯ Get help; waitlist harness opens over the first screen with Back
- [CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio) [36](https://github.com/CherryHQ/cherry-studio/commits): fix(topic-naming): bound manual title generation input (#26453)

<!-- Template from
https://github.com/kubevirt/kubevirt/blob/main/.github/PULL_REQUEST_TEMPLATE.md?-->
<!--  Thanks for sending a pull request!  Here are some tips for you:
1. Consider creating this PR as draft:
https://github.com/CherryHQ/cherry-studio/blob/main/CONTRIBUTING.md
-->

### What this PR does

Before this PR: On-demand title generation could send the full text of
each of the last five conversation messages to the title model.

After this PR: The text field for each message has a 2,000 UTF-16
code-unit limit and ends at a complete Unicode code point. Short
messages and non-image attachment names remain available to the title
model.

<!-- (optional, in `fixes #<issue number>(, fixes #<issue_number>, ...)`
format, will close the issue(s) when PR gets merged)*: -->

Refs #26400. This covers on-demand title input. #26441 covers automatic
naming. Reply completion state is outside this PR.

### Why we need it and why it was done in this way

The following tradeoffs were made: Reuse the automatic-title budget for
each message and keep the existing five-message window.

The following alternatives were considered: Reducing the message count
would still allow a single pasted document to dominate the title
request.

Links to places where the discussion took place: #26400 and #26441. <!--
optional: slack, other GH issue, mailinglist, ... -->

### Agent Note / Spec

<!-- Link the note and Spec PR, or write `N/A — <reason>` for a
local/mechanical change. -->

Agent Note: N/A — applies the automatic title budget to the existing
on-demand request path.

Spec PR: N/A

Acceptance criteria: N/A — direct regression fix.

### Verification

<!-- List only evidence actually run. Map Spec work to AC IDs; use
Regression/N/A for direct fixes or process changes. -->
<!--
For each material claim, identify what was checked, the revision, replay
steps, and the observed result.
For every user-visible UI fix, embed or link labeled before/after
screenshots or a video that shows both states. Use the same scenario and
relevant settings on the baseline and PR revisions. Use video when still
images cannot show the behavior.
For every performance optimization, provide measured baseline and PR
results for the claimed improvement under the same workload and
environment. Include the revisions, scenario, measurement method, metric
and units, before/after values, and delta. Include sample count and
statistic for repeated measurements.
If both apply, include both kinds of evidence. Evidence links must be
accessible to reviewers.
-->

- Regression: Both payload assertions fail on the baseline. After the
fix, a long ordinary message is capped at 2,000 code units, an emoji
straddling that boundary is omitted whole, and the short reply and
attachment filename remain in the same request.
- 329 tests passed across the six scoped renderer test files for AI
generation, export, topic actions, session actions, and the two history
views. Changed-file Oxfmt, Oxlint, and git diff checks passed.

### Breaking changes

<!-- optional -->

If this PR introduces breaking changes, please describe the changes and
the impact on users.

None.

### Special notes for your reviewer

<!-- optional -->

This changes the title request payload, with no UI changes. Tests
capture the IPC request and do not contact a live provider.

### Checklist

This checklist is not enforcing, but it's a reminder of items that could
be relevant to every PR.
Approvers are expected to review this list.

- [x] Branch: This PR targets `main`
- [x] PR: The PR description is expressive enough and will help future
contributors
- [x] Code: [Write code that humans can
understand](https://en.wikiquote.org/wiki/Martin_Fowler#code-for-humans)
and [Keep it simple](https://en.wikipedia.org/wiki/KISS_principle)
- [ ] Refactor: You have [left the code cleaner than you found it (Boy
Scout
Rule)](https://learning.oreilly.com/library/view/97-things-every/9780596809515/ch08.html)
- [x] Upgrade: Impact of this change on upgrade flows was considered and
addressed if required
- [x] Documentation: A [user-guide update](https://cherryai.com/docs)
was considered and is present (link) or not required. Check this only
when the PR introduces or changes a user-facing feature or behavior.
- [x] Self-review: I have reviewed my own code (e.g., via
[`/gh-pr-review`](/.claude/skills/gh-pr-review/SKILL.md), `gh pr diff`,
or GitHub UI) before requesting review from others

### Release note

<!--  Write your release note:
1. Enter your extended release note in the below block. If the PR
requires additional action from users switching to the new release,
include the string "action required".
2. If no release note is required, just write "NONE".
3. Only include user-facing changes (new features, bug fixes visible to
users, UI changes, behavior changes). For CI, maintenance, internal
refactoring, build tooling, or other non-user-facing work, write "NONE".
-->

```release-note
Keep on-demand title requests small when conversation messages are long.
```

Signed-off-by: ZKunZhang <zhaokun_zhang@icloud.com>
- [jandyx/muster](https://github.com/jandyx/muster) [10](https://github.com/jandyx/muster/commits): Show free disk on the worktree line, highlighted when short

muster.py worktrees now reports free space on the session's worktree volume
and minFreeGB. The pane's worktree line always shows it; under twice the
limit it turns warning, under the limit error with new tasks held.

Claude-Session: https://claude.ai/code/session_01KV43hafHnMx6RMiir82LEa
- [earthtojake/text-to-cad](https://github.com/earthtojake/text-to-cad) [4](https://github.com/earthtojake/text-to-cad/commits): A broken CAD_PRINTER fails only an FDM check, and a vertical value is boxed as turned (#1020)

Two follow-ups to #1017 (printer profiles from `CAD_PRINTER`) and #946
(text printed across a dimension's line).

## A broken `CAD_PRINTER` fails only an FDM check

With `CAD_PRINTER` set to a missing or unreadable file, every
manufacturing check run without `--process` failed with exit 2, even
when the parts declare CNC or SLA and no printer is ever used.
`default_printer` read the file before anyone knew which process the
check would be.

Now, with no `--process`, a refusal waits in the snapshot (`refused`)
and `options` raises it only when the check resolves to FDM printing,
where the printer would be applied. An explicit `--process` still reads
the printer up front, so `--process printing` with a broken file fails
as before. The dfm README says so.

## A vertical dimension's value is boxed as it is turned

`claim_rendered` measured each dimension value's box as if the text lay
flat. A vertical dimension's value is drawn turned 90°, so its flat box
reached sideways across the neighbouring parallel dimension's line. Two
stacked vertical dimensions on one edge (a tolerance with a fit next to
an overall size) then reported `'…' is printed over the line of '60'`,
though nothing on the sheet overlaps. The box now turns with the text's
rotation.

## Tests

-
`SheetWarningTests.test_a_vertical_dimension_value_is_boxed_as_it_is_turned`:
two vertical dimensions at offsets 12 and 18 or 20 give no notice. At
-12 and -18 the notice is still given once, because there the value
really sits across the other line.
-
`DefaultPrinterTest.test_a_broken_default_fails_only_a_check_the_parts_declare_as_fdm`:
with `CAD_PRINTER` naming a missing file, machined and vat parts check
cleanly, and an FDM part still fails naming `CAD_PRINTER`.
- Both tests fail on main and pass here. The drawing, printing,
manufacturing-check and core suites pass (226 cad, 68 cad-server), and
so does `scripts/test/test-global.sh` (360).

No version bump.

---
_Generated by [Claude Code](https://claude.ai/code)_

Co-authored-by: Claude <noreply@anthropic.com>
- [steipete/agent-scripts](https://github.com/steipete/agent-scripts) [1](https://github.com/steipete/agent-scripts/commits): build(deps): update puppeteer and patch zod validation (#69)

Update Puppeteer Core to 25.19.0 and its matching protocol dependencies. Resolve Zod 4.6.7 to remove the constrained-collection memory exhaustion advisory (GHSA-mrhx-c7xc-m3w5), taking the dependency audit from one high finding to zero.

Keep repository versions, runtime floors, and skill safety policies unchanged. Hold Puppeteer 26's target/click behavior migration for dedicated compatibility proof.

Proof: 54 skill metadata checks, 23 browser regression tests, Bun 1.4.0 frozen install, standalone build/help, clean audit, and independent P0-P2 review.

## [ble](https://github.com/topics/ble)
- [OpenStrap/edge](https://github.com/OpenStrap/edge) [28](https://github.com/OpenStrap/edge/commits): Merge pull request #1083 from OpenStrap/fix/session-steady-rhr

sessions: price strain and kcal on the steady median rhr, not the newest night
- [Community-PIO-CH32V/platform-ch32v](https://github.com/Community-PIO-CH32V/platform-ch32v) [6](https://github.com/Community-PIO-CH32V/platform-ch32v/commits): Examples: rv003usb composite HID on the latest rv003usb

- rv003usb 6972921 -> 7f78d7b (latest master, 32 commits newer).
- ch32fun a3ceb50 -> a824204, the commit rv003usb now links as its
  ch32fun submodule, fetched as an archive instead of a full git clone.
- Sources are upstream's demo_composite_hid as-is: drops our
  commented-out blink code and the CH32V003 define (the board sets it),
  and gains upstream's #ifndef STR_SERIAL guard.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
- [tsl0922/EPD-nRF5](https://github.com/tsl0922/EPD-nRF5) [2](https://github.com/tsl0922/EPD-nRF5/commits): update ota  script

## [cli](https://github.com/topics/cli)
- [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) [7](https://github.com/OpenHands/OpenHands/commits): fix(runtime): suppress service restarts during stack shutdown (#19387)
- [openclaw/imsg](https://github.com/openclaw/imsg) [2](https://github.com/openclaw/imsg/commits): fix: keep watch attachments and bridge readiness reliable (#414)

Wait up to 15 seconds for downloading attachment files before emitting attachment-enabled watch events, preserving ordering with a bounded missing-file fallback. Probe the v2 request queue before reusing a helper so a responsive legacy timer cannot hide a stuck send queue. Fixes #407; completes the readiness portion of #408 alongside #411.

Update Commander to 0.3.1 and PhoneNumberKit to 5.0.16, verify the pinned SwiftLint archive checksum, and align the documented Swift and Node toolchains with CI.

Validation: 43 focused Swift tests, clean lint, synthetic readiness and attachment regressions, and the Linux production-build/archive/docs gate on Crabbox. No live messages, account identity changes, or live Messages database reads.

## [distributed-systems](https://github.com/topics/distributed-systems)
- [databendlabs/openraft](https://github.com/databendlabs/openraft) [31](https://github.com/databendlabs/openraft/commits): docs: openraft: record what the #2602 and #2603 experiments measured

# Summary

Note the measured results beside the code that #2602 and #2603 propose
to change, so that the conclusions stay with the code after the
experiment branches are gone.

# Details

- `io_completion_forwarder()`: forwarding each completion without the
  1 µs batching sleep changed no write-path row of `benchmarks/minimal`;
  removing the task gave 3.4 to 4.6% more writes/s only without storage
  or network delays, and stops ordering a completion after the
  notifications sent before it.
- `notify_heartbeat_progress()` of the replication stream: carrying the
  send time in `ReplicationProgress` instead removed 35 to 40% of the
  leader's notifications and up to 5% of RaftCore's busy time, but
  changed no writes/s or latency; many groups in one process were not
  measured.

Each note links its report, whose `results/` holds the experiment's
diff.
- [bloomberg/blazingmq](https://github.com/bloomberg/blazingmq) [10](https://github.com/bloomberg/blazingmq/commits): Fix: apply clang-tidy performance-unnecessary-copy-initialization fixes

Automated fixes for clang-tidy check `performance-unnecessary-copy-initialization`.

Signed-off-by: Taylor Foxhall <tfoxhall@bloomberg.net>

## [esp-idf](https://github.com/topics/esp-idf)
- [kirmisaki/FrameFilm](https://github.com/kirmisaki/FrameFilm) [13](https://github.com/kirmisaki/FrameFilm/commits): feat(ark): 自动休眠默认时间改为 5 分钟
- [espressif/idf-extra-components](https://github.com/espressif/idf-extra-components) [4](https://github.com/espressif/idf-extra-components/commits): Merge pull request #935 from espressif/docs/add-nand-dhara-registry-badges

docs: add Component Registry badges to NAND and dhara READMEs

## [firmware](https://github.com/topics/firmware)
- [arendst/Tasmota](https://github.com/arendst/Tasmota) [5](https://github.com/arendst/Tasmota/commits): Berry `tasmota.yield()` not feeding the watchdog and timeout lost after a nested Berry call (#25377)

* Berry `tasmota.yield()` not feeding the watchdog and timeout lost after a nested Berry call

* remove .agents
- [crosspoint-reader/crosspoint-reader](https://github.com/crosspoint-reader/crosspoint-reader) [3](https://github.com/crosspoint-reader/crosspoint-reader/commits): chore(settings): remove inert quick return setting (#4102)

Co-authored-by: Phạm Bình An <phambinhanctb2004@gmail.com>
- [OpenStickCommunity/GP2040-CE](https://github.com/OpenStickCommunity/GP2040-CE) [1](https://github.com/OpenStickCommunity/GP2040-CE/commits): Drive SPI chip select instead of toggling pulls (ADS1256) (#1834)

Drive SPI chip select instead of toggling pulls

PeripheralSPI::select() and deselect() switched the pin's pull-down and
pull-up, but the ADS1256 driver configures CS as an output. Pulls have no
effect on a driven output, so CS stayed at the low level gpio_init()
leaves it at and never toggled. Use gpio_put() instead and start CS high.

The ADS1256 RESET and SYNC pins had the same pattern and get the same fix.
The add-on doesn't use those pins today.

Fixes #1619

## [golang](https://github.com/topics/golang)
- [d2lang/d2](https://github.com/d2lang/d2) [51](https://github.com/d2lang/d2/commits): Merge pull request #3209 from d2lang/feat/modern-minimal-defaults

feat: modernize default visual styling and add H2 frosted edge-label wash (86%)
- [tidwall/gjson](https://github.com/tidwall/gjson) [2](https://github.com/tidwall/gjson/commits): Return empty result for Get on top-level non-nested json

fix #409
- [cshum/imagor](https://github.com/cshum/imagor) [1](https://github.com/cshum/imagor/commits): build: vipsgen v2.1.4 and imagor-base vips8.18.8-r22 (#912)

* build: imagor-base vips8.18.8-r22

* build: vipsgen v2.1.4

## [ios](https://github.com/topics/ios)
- [DIYgod/pinky](https://github.com/DIYgod/pinky) [54](https://github.com/DIYgod/pinky/commits): chore(release): 2026.1205.5

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
- [fastlane/fastlane](https://github.com/fastlane/fastlane) [18](https://github.com/fastlane/fastlane/commits): [deliver] keep sync_screenshots' log lines apart from the spinner, and name deleted screenshots by path (#30760)

The processing status was printed on the spinner's line, and "Deleted" showed the remote id and a stray " - " instead of the locale and file name (#30742).
- [Snapchat/Valdi](https://github.com/Snapchat/Valdi) [10](https://github.com/Snapchat/Valdi/commits): Internal Change

GitOrigin-RevId: bf9c90831864dce6e20ceb10af2dceba63dad691
- [supabase/supabase-swift](https://github.com/supabase/supabase-swift) [5](https://github.com/supabase/supabase-swift/commits): fix(auth): check nbf in claims only after local verification, with 60s skew (#1934)

## [linux](https://github.com/topics/linux)
- [nelvko/clashctl](https://github.com/nelvko/clashctl) [6](https://github.com/nelvko/clashctl/commits): Merge pull request #645 from nelvko/codex/fix-540-643

修复严格路由下的 DHCPv6 租约获取和旧版 yq 兼容性
- [Gogh-Co/Gogh](https://github.com/Gogh-Co/Gogh) [2](https://github.com/Gogh-Co/Gogh/commits): Merge pull request #577 from navarasu/rename-onedark-classic

theme: Rename the onedark.nvim themes to One Dark Classic - <style>

## [machine-learning](https://github.com/topics/machine-learning)
- [s60sc/ESP32-CAM_MJPEG2SD](https://github.com/s60sc/ESP32-CAM_MJPEG2SD) [21](https://github.com/s60sc/ESP32-CAM_MJPEG2SD/commits): v10.10.4
- [skypilot-org/skypilot](https://github.com/skypilot-org/skypilot) [7](https://github.com/skypilot-org/skypilot/commits): [Dashboard] Include AWS EFA error and retransmit counters in RDMA Errors by NIC table (#11610)

* [Dashboard] Include AWS EFA error and retransmit counters in RDMA Errors by NIC table

* Chain single-field sortBy transforms so Grafana 12.0.1 sorts EFA NICs
- [stefan-jansen/machine-learning-for-trading](https://github.com/stefan-jansen/machine-learning-for-trading) [2](https://github.com/stefan-jansen/machine-learning-for-trading/commits): README: carry ML4T-WS-50 on the Dec 12 workshop link through Dec 12 (#1219)

Stefan paused the code Dec 1 and resumed it Dec 4 for the run's last week.
- [EthicalML/awesome-production-machine-learning](https://github.com/EthicalML/awesome-production-machine-learning) [1](https://github.com/EthicalML/awesome-production-machine-learning/commits): Add traceroot to Evaluation and Monitoring (#859)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

## [macos](https://github.com/topics/macos)
- [permissionlesstech/bitchat](https://github.com/permissionlesstech/bitchat) [57](https://github.com/permissionlesstech/bitchat/commits): Fix strict concurrency capture in QR preview rotation observer
- [ly05010419/MacNativeGames](https://github.com/ly05010419/MacNativeGames) [15](https://github.com/ly05010419/MacNativeGames/commits): feat(oot): mods for Ocarina of Time: data mods on the Mods page, code mods through the build

Data mods (RomFS): MNG Launcher's Mods page now has Ocarina of Time. The backend
loads each game's own mod tools (mod_tools.tools(repo, version): games/oot/scripts
for version oot, under their own module names), and Ocarina of Time's copies of
make_mod_manifest.py / mod_folder.py know only oot and OcarinaOfTime/mods/oot, the
folder app/launcher.m gives the game. Tested with Playable Zelda (796 files
replaced, 70 added): the player is Zelda in Castle Town.

Code mods (.pchtxt / .ips for main): build.py --mod merges them into a copy of the
retail main before the rewrite (scripts/mod_exefs.py --version oot); the Launcher
passes the mods whose code is switched on to every full build (no update file:
the dump holds it); an express update keeps a merged main the same rewriter made.
- main is a Switch 2 SDK module: its segments are ZBIC (NSO flag bit 7), decoded
  with the rewriter's own nso_decode.
- A mod puts data into main's text (Fast Travel: 40,432 words of fonts and
  tables in the zero padding; 327 of them read like x18 instructions). The merge
  recovers the mod's code from its hooks along branches and adr / adrp+add
  pointers (code_map) and writes the rest as <merged main>.data, which the
  rewriter and structck leave as it is (structck checks it unchanged). A hook
  path through code the Switch 2's CPU does not run, or a computed jump, refuses
  the mod.
- At every start the runtime compares the merged ranges before and after its
  own game patches (mod_edits_guard.h) and stops, naming the patch, if one of
  its patches touched them.
- A body of an nn::fs function the runtime serves, reached without an import,
  now jumps to the runtime's function (loader.c redirect_fs_bodies; before, it
  asked for Horizon's fsp-srv and the game stopped), and nn::fs::MountSdCard
  mounts the data folder's sdmc.
Tested with Fast Travel (15,717 edits): L3+R3 opens its menu, A warps Link to
Kokiri Forest; the 15,717 ranges untouched by the runtime's patches. Its picture
menu stays off here: it checks MountSdCard's first words, which the redirect
changes, and falls back to the list as its source says it does on another SDK.
The retail rewrite is unchanged byte for byte (2573dd00...). structck.py stays
one file for both games (the .data map is never written for Tears of the
Kingdom).

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01WYKg7sK8xcEdJGGqiEDB7t
- [acsandmann/rift](https://github.com/acsandmann/rift) [9](https://github.com/acsandmann/rift/commits): chore: fmt
- [jundot/omlx](https://github.com/jundot/omlx) [8](https://github.com/jundot/omlx/commits): fix(mac): keep the bundled Python off the user site-packages (#5950)
- [electrikmilk/cherri](https://github.com/electrikmilk/cherri) [5](https://github.com/electrikmilk/cherri/commits): Error when a conditional does not start with a variable

A literal or action call as the first value of a condition was accepted
while parsing, then panicked when the plist was generated because it
expects a variable there.

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
- [tw93/MiaoYan](https://github.com/tw93/MiaoYan) [5](https://github.com/tw93/MiaoYan/commits): test(gates): add repo-wide bug-class source gates and bug-guard skill

Distil the 155 recorded incidents in `docs/incidents.md` into five repo-wide
structural gates in `scripts/test_source_gates.py` (offline bundle assets and
JS namespace contracts, `renderPage` vs `renderBlocks` live-patch step parity
and `loadFileURL` confinement, `EditTextView` buffer ownership and undo
bracketing, 4-locale `.lproj` key symmetry and `PBXVariantGroup` coverage,
and Storyboard-to-Shell menu selector parity plus full-width escape checks),
record `I-155` (`84e105c4`), and add `.claude/skills/bug-guard` (routed via
`.agents/skills/`).

Verified: Red-Green gate check on `84e105c4^` and `f8d997b1^`, 43 Python
gate tests, `check_incidents.py`, and `check_guidance_budget.py --self-test`.
- [openai/tart](https://github.com/openai/tart) [4](https://github.com/openai/tart/commits): Add an optional @PPI to --display for HiDPI macOS VMs (#1449)

* Add --display-ppi to set the pixel density of a macOS VM's display

* Move the display pixel density into --display as @PPI

Replace --display-ppi with an optional @PPI suffix on --display, for example 2880x1800px@144, as asked in review. A malformed @PPI fails to parse, @PPI needs a macOS VM with a resolution in pixels, and --display without @PPI resets the density to the default of 72. tart get prints the suffix, so its value can be passed back to --display.
- [syncthing/syncthing-macos](https://github.com/syncthing/syncthing-macos) [4](https://github.com/syncthing/syncthing-macos/commits): fix: resolve deprecation warnings with macOS 12 deployment target (#315)

* build: raise macOS deployment target to 12.0

Current Xcode only supports deployment targets from macOS 12.0, so the
project no longer builds with MACOSX_DEPLOYMENT_TARGET = 10.13. Since
v2.0.14 the bundled syncthing binary needs macOS 12 anyway (#275).

LSMinimumSystemVersion is derived from the deployment target, so the
app now also declares macOS 12 as its minimum. Update the outdated
"macOS 11" statement in the README accordingly.

* fix: use SMAppService for the login item on macOS 13+

LSSharedFileList has been deprecated since macOS 10.11 and is marked
"No longer supported". On macOS 13 and later, register the app as a
login item with SMAppService.mainAppService instead.

macOS 12 has no SMAppService, so it keeps the LSSharedFileList code,
with the deprecation warnings silenced for that fallback only. The
fallback also no longer reads an uninitialized CFErrorRef and releases
the resolved URLs it used to leak.

* chore: remove unused sendNotification:, use button.toolTip

sendNotification: was never called and used the deprecated
NSUserNotification API. Clearing the tooltip on quit now goes through
the status item's button, like setting it already did.

* fix: drop deprecated installUpdatesIfAvailable call

checkForUpdates: already shows Sparkle's update dialog, where the user
can install the update. Calling the deprecated installUpdatesIfAvailable
right after it is not needed.
- [MarkEdit-app/MarkEdit](https://github.com/MarkEdit-app/MarkEdit) [3](https://github.com/MarkEdit-app/MarkEdit/commits): Reduce tint level for readability
- [trycua/cua](https://github.com/trycua/cua) [3](https://github.com/trycua/cua/commits): fix(cua-vmm): a fork of a memory checkpoint keeps the source's mounts (#9202)

gVisor refuses to restore a checkpoint into a container whose mounts differ
from the checkpoint's ("Mounts does not match across checkpoint restore"). The
checkpoint record kept no mounts, so every fork of a Space that had the repo
cache bind (every Space the daemon starts) or a mount of its own failed to
start: `cua sb fork` of a memory checkpoint did not work.

The record now keeps the source's bind mounts (read back from its
HostConfig.binds, never the Space's own resolv.conf), and the fork's start spec
carries them. Records from before have none and read as before.

Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>
- [Clipy/Clipy](https://github.com/Clipy/Clipy) [2](https://github.com/Clipy/Clipy/commits): Build signed DMGs and create draft releases from version tags (#815)
- [square/Valet](https://github.com/square/Valet) [2](https://github.com/square/Valet/commits): Merge pull request #365 from square/efoster/actions-lockfile

chore(ci): lock GitHub Actions workflow dependencies
- [serhii-londar/open-source-mac-os-apps](https://github.com/serhii-londar/open-source-mac-os-apps) [1](https://github.com/serhii-londar/open-source-mac-os-apps/commits): Update README, repo stats and thumbnails
- [steipete/RepoBar](https://github.com/steipete/RepoBar) [1](https://github.com/steipete/RepoBar/commits): build(deps): refresh packages and resolve cross-spawn advisories

Resolve the cross-spawn critical/high advisories and refresh Apollo, GRDB, and Kingfisher within the existing runtime and release-age constraints.

Validation: frozen install, 24 tooling tests, 11 release-validator tests, 28 focused Swift tests, independent P2 review, and exact-head macOS CI 47428651314 passed. Application versions and release configuration are unchanged.

## [markdown](https://github.com/topics/markdown)
- [RivoLink/leaf](https://github.com/RivoLink/leaf) [2](https://github.com/RivoLink/leaf/commits): Merge pull request #372 from kumaa-n/fix/crlf-frontmatter-detection

fix: crlf frontmatter detection
- [foambubble/foam](https://github.com/foambubble/foam) [1](https://github.com/foambubble/foam/commits): Update readme with Foam mobile announcement

## [python](https://github.com/topics/python)
- [confident-ai/deepeval](https://github.com/confident-ai/deepeval) [99](https://github.com/confident-ai/deepeval/commits): Merge pull request #3910 from confident-ai/docs/content-only

chore(docs): keep content only
- [adafruit/circuitpython](https://github.com/adafruit/circuitpython) [83](https://github.com/adafruit/circuitpython/commits): Merge pull request #12043 from tannewt/newxie_nine

Add Adafruit Newxie Nine
- [binance/binance-connector-python](https://github.com/binance/binance-connector-python) [33](https://github.com/binance/binance-connector-python/commits): Release algo v4.0.1

### Changed (1)

- Fixed the release of version `4.0.0`, which could not be published to PyPI because a previous, yanked release already used that version number. This version contains all the changes listed under `4.0.0`.
- [esphome/esphome](https://github.com/esphome/esphome) [23](https://github.com/esphome/esphome/commits): [usb_uart] Send `configure` result only after settings have been applied (#23785)
- [vacanza/holidays](https://github.com/vacanza/holidays) [15](https://github.com/vacanza/holidays/commits): Update Solomon Islands holidays: add l10n support (#4383)
- [norvig/pytudes](https://github.com/norvig/pytudes) [8](https://github.com/norvig/pytudes/commits): Add files via upload
- [microsoft/FLAML](https://github.com/microsoft/FLAML) [5](https://github.com/microsoft/FLAML/commits): Fix release deployment package listing (#1695)

* Initial plan

* Fix release deployment package listing

Co-authored-by: copilot-swe-agent[bot] <198982749+Copilot@users.noreply.github.com>

---------

Co-authored-by: copilot-swe-agent[bot] <198982749+Copilot@users.noreply.github.com>
- [danielgatis/rembg](https://github.com/danielgatis/rembg) [4](https://github.com/danielgatis/rembg/commits): feat: add ben3 session (#873)

* feat: add the open BEN3 foreground mask session

* Check optional OpenCV before loading and verify cached BEN3 assets

* Drop the OpenCV extra and align ben3 with the other sessions

- Use BaseSession.normalize (PIL LANCZOS resize, ImageNet mean/std) instead
  of cv2, so no new dependency or extra is needed and the PyInstaller build
  keeps working
- Reuse an existing download through resolve_existing like the other sessions
- Stop downloading the DINOv3 license file into the model directory; the
  README entry states the license terms instead
- Add the ben3 phash fixture and list it in tests/test_remove.py

Co-Authored-By: Claude Fable 5.1 <noreply@anthropic.com>

* Serve ben3.onnx from the v0.0.0 release like the other models

Same file as the pinned Crealika export (sha256 798ff57f...), mirrored
so every local model downloads from one place.

Co-Authored-By: Claude Fable 5.1 <noreply@anthropic.com>

---------

Co-authored-by: aiBabai <185545832+ai-babai@users.noreply.github.com>
Co-authored-by: Daniel Gatis <danielgatis@gmail.com>
Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>
- [pyodide/pyodide](https://github.com/pyodide/pyodide) [4](https://github.com/pyodide/pyodide/commits): Mention micropip in zoneinfo tzdata hint (#6623)
- [pymupdf/PyMuPDF](https://github.com/pymupdf/PyMuPDF) [3](https://github.com/pymupdf/PyMuPDF/commits): docs/: clarified description of document permissions and user password.

Make it clearer that document permissions are specifically for authentication
with the user password.
- [arnegiacomo/fugleramme](https://github.com/arnegiacomo/fugleramme) [2](https://github.com/arnegiacomo/fugleramme/commits): fix: #447 stop the usb gadget step looping on a 3A+
- [dbcli/mycli](https://github.com/dbcli/mycli) [2](https://github.com/dbcli/mycli/commits): Merge pull request #2495 from pcbeingused33/fix/mycli-c9029

Use MySQL tokenization for Polars input
- [kurigram-org/kurigram](https://github.com/kurigram-org/kurigram) [2](https://github.com/kurigram-org/kurigram/commits): refactor(docs): improved document handling
- [simonw/sqlite-utils](https://github.com/simonw/sqlite-utils) [1](https://github.com/simonw/sqlite-utils/commits): Default `insert-files --text` to UTF-8 for files on disk (#953)

* Default insert-files text decoding to UTF-8
* Test insert-files UTF-8 default under the C locale

## [rust](https://github.com/topics/rust)
- [BerriAI/litellm](https://github.com/BerriAI/litellm) [119](https://github.com/BerriAI/litellm/commits): fix(router): count embedding pre-call tokens without chat framing (#56183)

* test(router): add xfail regression for embedding pre-call token overcount

The pre-call check rejects an embedding input of exactly max_input_tokens
because it counts more tokens than the model's tokenizer.

Refs #55572

* fix(router): count embedding context tokens exactly

Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

* test(router): verify exact embedding counts and provider input

Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

---------

Co-authored-by: Jimmy Chen <269825375+jimmychen-p72@users.noreply.github.com>
Co-authored-by: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>
- [embassy-rs/embassy](https://github.com/embassy-rs/embassy) [105](https://github.com/embassy-rs/embassy/commits): Merge pull request #7733 from xoviat/crypto-sha3

crypto: add SHA-3, HMAC-SHA3 and SHAKE drivers
- [Ephemeral-AI-Lab/layerfs](https://github.com/Ephemeral-AI-Lab/layerfs) [46](https://github.com/Ephemeral-AI-Lab/layerfs/commits): Serve demo media from its pinned public snapshot (#1040)

Keep the GIF animated in the README and link the unchanged MP4s from
the release-media guide. Use GitHub's existing public delivery so the
move needs no deployment or paid storage.

Production LOC: 260,991 -> 260,991 (delta 0)
  core       49,056 ->   49,056 (0)
  engine    119,226 ->  119,226 (0)
  control    79,671 ->   79,671 (0)
  api        13,038 ->   13,038 (0)
  reference absent (retired R9c; last counted 65,417 at tree 498dd1917812)
  Method: python3 -B tools/production_loc.py --detail on parent 333ce373d2
  and staged tree a11b33299ef9ec3cdc5c7e7923dfd7f793296fe0.
- [ZingerLittleBee/ServerBee](https://github.com/ZingerLittleBee/ServerBee) [40](https://github.com/ZingerLittleBee/ServerBee/commits): chore: release v1.0.0-beta.10
- [lakehq/sail](https://github.com/lakehq/sail) [18](https://github.com/lakehq/sail/commits): perf: use core-affine oversized Zstd slots and isolate small pages (#3203)
- [Dicklesworthstone/coding_agent_usage_tracker](https://github.com/Dicklesworthstone/coding_agent_usage_tracker) [10](https://github.com/Dicklesworthstone/coding_agent_usage_tracker/commits): feat(monitor): automate saved-account rotation and deliver durable budget alerts
- [dora-rs/dora](https://github.com/dora-rs/dora) [8](https://github.com/dora-rs/dora/commits): ci: bump the Rust Semantic Review action (#4426)

Claude-Session: https://claude.ai/code/session_017Yk5WK56UTUVeZFzikPyYN

Co-authored-by: Claude <noreply@anthropic.com>
- [probe-rs/probe-rs](https://github.com/probe-rs/probe-rs) [7](https://github.com/probe-rs/probe-rs/commits): Plan statement steps from the unwound stack and test the targets with snapshots (#4818)
- [tealdeer-rs/tealdeer](https://github.com/tealdeer-rs/tealdeer) [7](https://github.com/tealdeer-rs/tealdeer/commits): Remove redundant package.homepage in Cargo.toml
- [retsimx/tlsr8266_mesh](https://github.com/retsimx/tlsr8266_mesh) [6](https://github.com/retsimx/tlsr8266_mesh/commits): feat(hil): add stage 6 for the fixture product (#166)

The acceptance matrix gains a fourth image and a seventh stage, so the
non-shipping fixture product is booted on the bench instead of only
being linked and gated.

tests/fixtures/hil_matrix.json names the fixture image (package
fixture-product, image fixture_switch, its own version file, features
rtt), lists stages 0-6, adds stage 6's seven assertions, and runs the
12mhz profile over 0-6 while 16mhz keeps 0-4.

sdk/hil_acceptance.py replaces the three-image build ladder with one
ordered pass over ImageSpec, merging the top-level build selection into
images that declare none. A spec with its own version file is gated: it
owns _build/stack-baseline-<name>.json, produced by the same stack-check
and image-size-check goals with STACK_BASELINE pointed at that image,
and staged as <name>.stack.json beside the four .elf/.bin pairs. The
stack analyser's llvm-objdump and llvm-nm are passed explicitly and
required by validate_toolchain, because their defaults name a build
that has neither. STAGE_COUNT=7 drives validation, parse_stages and
full-run detection.

utilities/meshutils/mesh_add.py gains --factory_name and
--factory_password, used only for the by-name scan and the first
authenticate and defaulting to the existing factory credentials, so
lamp behaviour is unchanged. The fixture advertises its own factory
defaults, so stage 6 can reach it without a new host helper.

The bench runner (/root/hil-accept/run.sh, accept.py and its meshutils
copy) stays off-repo and is recorded in the issue's verification
comment. The fixture image is staged to the bench artifacts directory
only; it is not a CI upload and not a release artifact.

Closes #154
- [rmk-rs/rmk](https://github.com/rmk-rs/rmk) [6](https://github.com/rmk-rs/rmk/commits): Merge pull request #1539 from mvanhorn/fix/1421-pio-uart-rx-drive

feat(lib): make PIO UART receive-side high drive optional
- [mozilla/sccache](https://github.com/mozilla/sccache) [5](https://github.com/mozilla/sccache/commits): prepare 0.21.0
- [EspressoSystems/jellyfish](https://github.com/EspressoSystems/jellyfish) [2](https://github.com/EspressoSystems/jellyfish/commits): ci: partition nextest run across 4 jobs (#947)

Separate build and test steps for per-step timings.
- [denoland/rusty_v8](https://github.com/denoland/rusty_v8) [1](https://github.com/denoland/rusty_v8/commits): fix: correct the length calc for `String::write_v2` (#2115)
- [notify-rs/notify](https://github.com/notify-rs/notify) [1](https://github.com/notify-rs/notify/commits): inotify: find the walk barriers once per batch (#1126)

* inotify: find the walk barriers once per batch

Each walk of a new directory first collects the user watches on links
that don't dereference them, with a scan of every watch, so that the
walk stops at the links. A batch of events with many new directories
then scans every watch once for each of them.

The walks of new directories add no user watches, so let's collect the
barriers once for all the new directories of a batch of events. We walk
a new directory directly instead of going through add_watch(). When the
directory is replaced by a file before its walk, add_watch() watched
the file as a user watch of its own. The walk skips the file like any
other file.

Signed-off-by: Daan De Meyer <daan@amutable.com>

* minor fixes

---------

Signed-off-by: Daan De Meyer <daan@amutable.com>
Co-authored-by: Yuki Okushi <huyuumi.dev@gmail.com>
- [rust-ml/linfa](https://github.com/rust-ml/linfa) [1](https://github.com/rust-ml/linfa/commits): fix: linfa-clustering failing to build with the `blas` feature
- [sharkdp/fd](https://github.com/sharkdp/fd) [1](https://github.com/sharkdp/fd/commits): Merge pull request #2249 from sharkdp/dependabot/cargo/anyhow-1.0.105

build(deps): bump anyhow from 1.0.104 to 1.0.105

## [sqlite](https://github.com/topics/sqlite)
- [benbjohnson/litestream](https://github.com/benbjohnson/litestream) [3](https://github.com/benbjohnson/litestream/commits): fix(retention): bound idle L0 polling (#1577)
- [canonical/dqlite](https://github.com/canonical/dqlite) [1](https://github.com/canonical/dqlite/commits): fix(raft): increment term on single-voter self-election (#928)

## [usb](https://github.com/topics/usb), [usb-host](https://github.com/topics/usb-host)
- [cherry-embedded/CherryUSB](https://github.com/cherry-embedded/CherryUSB) [1](https://github.com/cherry-embedded/CherryUSB/commits): update(port/dwc2/usb_hc_dwc2): update intr code for common period transfer

Signed-off-by: sakumisu <1203593632@qq.com>
- [hathach/tinyusb](https://github.com/hathach/tinyusb) [1](https://github.com/hathach/tinyusb/commits): Pin agentrc 7d7b357c, check PR comment freshness with gh_pr_comment.py (#4623)

* Check PR comment freshness with gh_pr_comment.py fresh, drop code_size_ci.py is-current

* Pin agentrc 7d7b357c

* Share the agentrc fetch string between the PR-comment step tests

## [vector-database](https://github.com/topics/vector-database)
- [pingcap/autoflow](https://github.com/pingcap/autoflow) [33](https://github.com/pingcap/autoflow/commits): Remove the OSS Insight stats widget from the README (#769)

Removes the OSS Insight "Performance Stats" widget from the Contributing
section of `README.md` and of `docs/src/content/README.md`, which the
autoflow.tidb.ai home page renders.

OSS Insight is shutting down
([announcement](https://ossinsight.io/blog/ossinsight-is-shutting-down)).
On December 4, 2026, ossinsight.io becomes a read-only archive and its
live widgets stop: the stats image freezes with a "shut down" bar.

Please merge on or after December 4, 2026, when the live service stops.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
- [lancedb/lancedb](https://github.com/lancedb/lancedb) [24](https://github.com/lancedb/lancedb/commits): fix(python): handle Azure OpenAI endpoint, api_version and unset dimensions (#5072)

Fixes https://github.com/lancedb/lancedb/issues/2589

Use `azure_endpoint` with `use_azure=True` to configure an Azure
resource root. The resource URL accepts an optional trailing slash, and
the SDK builds the `/openai/deployments/<name>/embeddings` route.
LanceDB passes `base_url` verbatim to the SDK, preserving routes for
pathless gateways restored from table metadata. Restored custom
endpoints use the existing endpoint approval mechanism.

Azure callers can set `api_version` explicitly. When it is unset, the
SDK reads `OPENAI_API_VERSION`. Embedding requests omit `dimensions`
when `dim` is unset. For models that accept dimensions, explicit values
use the SDK’s `extra_body` option and appear as a top-level `dimensions`
field in the JSON payload, including with OpenAI 1.6.1.

This PR retains cicada0007’s contribution and builds on dutchfarao’s
earlier Azure client and API version work. [Contributor
commit](https://github.com/lancedb/lancedb/commit/0319a3fb536321bf70afcfd59dbe2edaf3827e8d)
· [Earlier PR](https://github.com/lancedb/lancedb/pull/2588)

## Validation

| OpenAI SDK | HTTP transport | Targeted embedding tests |
| --- | --- | --- |
| 1.6.1 | HTTPX 0.27.2 | 53 passed |
| 2.44.0 (lockfile) | HTTPX 0.28.1 | 53 passed |
| 3.60.0 | HTTPX2 2.16.2 | 53 passed |

The Azure regression tests reopen tables and use real SDK clients with
in-memory HTTP transports and dummy credentials. They verify that
unapproved endpoints receive zero requests, then check the approved
gateway and resource URLs, the Azure API-key header, API version
selection, and omitted and explicit dimensions in the request JSON.

OpenAI 1.6.1’s default client constructor fails with HTTPX 0.28.1
because HTTPX removed the `proxies` argument. When using that SDK’s
`AZURE_OPENAI_ENDPOINT` environment variable, supply a resource URL
without a trailing slash.

---------

Signed-off-by: cicada0007 <101625652+cicada0007@users.noreply.github.com>
Co-authored-by: Xuanwo <github@xuanwo.io>

## Other
- [earendil-works/pi](https://github.com/earendil-works/pi) [372](https://github.com/earendil-works/pi/commits): fix(p4-mac): scripts/bounded: a cancelled step's group gets 10 s, then is killed (ERNDL-1376)
- [openai/codex](https://github.com/openai/codex) [91](https://github.com/openai/codex/commits): Include file-backed tool audio transcripts in Guardian context (#65817)

## Why

Guardian could see transcripts for user-submitted audio but lacked the
spoken content of file-backed recordings returned by tools.

## What changed

Capture host-provided transcripts in conversation history after tool audio
is prepared, and carry them into child sessions that inherit the recordings.
Attribute each transcript to its tool call or, for standalone results, its
qualified tool name.

Limit transcript text to approximately 1,000 tokens per result. Keep the
recordings when the transcript budget runs out and show one omission notice
in Guardian. When transcript capture is enabled, replace audio without an
available transcript in tool-call results with a diagnostic while preserving
the other output. Standalone results can keep audio without a transcript.

## Testing

Add coverage for Guardian receiving tool-attributed transcripts, child
sessions inheriting them, and tool results preserving sibling content when
a transcript is unavailable or the budget is exhausted.

GitOrigin-RevId: b5b5a42ed2e30dece1d1bd5e96f8633ee1a03471
- [RfidResearchGroup/proxmark3](https://github.com/RfidResearchGroup/proxmark3) [74](https://github.com/RfidResearchGroup/proxmark3/commits): flash: reset unit buffer once per START_FLASH, keep bootloader in the write failure paths

Follow-up to #3994: one unit buffer reset ahead of the session check, and
keep_bootloader set where the write or finish fails, like the verify path,
with the same warning.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
- [thingsboard/thingsboard](https://github.com/thingsboard/thingsboard) [40](https://github.com/thingsboard/thingsboard/commits): Merge pull request #16901 from thingsboard/rc

Merge rc into master
- [embassy-rs/stm32-data](https://github.com/embassy-rs/stm32-data) [38](https://github.com/embassy-rs/stm32-data/commits): Merge pull request #1012 from YORROY123/adc-cal-wb-wl

adc: use the WB and WL VREFINT/TS calibration voltages from their datasheets
- [block/buzz](https://github.com/block/buzz) [31](https://github.com/block/buzz/commits): chore(mobile): remove the mobile app, now in block/buzz-mobile (#9901)

The mobile app now lives in
[block/buzz-mobile](https://github.com/block/buzz-mobile), extracted
from this repository with its history. This PR removes it from
block/buzz: the `mobile/` tree, its scripts, CI jobs, hooks, recipes and
docs, and leaves a README pointer to the new repository.

Merged at the cut-over, after the final extraction into
block/buzz-mobile.

### What is removed

- `mobile/`, `scripts/mobile-*.sh`, `scripts/test-mobile-*.sh`, and
`scripts/release-rulesets.sh` (only the mobile release script used it).
- The Hermit `flutter`/`dart` pins.
- CI: the `mobile` and `mobile-native` path filters and selection
outputs, the Mobile and Mobile Swift lanes in `_ci-clients.yml` (and the
`lane` input that only existed to isolate Mobile Swift), the `Mobile`
required-gate job, the mobile release and worktree contract steps, the
Flutter flake-check lane, and the matching cases in the CI self-tests.
- `docker.yml`'s `!mobile/**` exclusion and `.dockerignore`'s `mobile/`.
- lefthook's mobile pre-commit and pre-push lanes, the Justfile mobile
section, and mobile references in `check`, `ci`, `fmt-all`, `fix-all`
and `file-size-check`.
- The mobile client from the security review prompt.
- Mobile setup, release and agent guidance from README, AGENTS,
CONTRIBUTING and RELEASING.

Kept: `CONTEXT.md`, `VISION_MOBILE.md`, `docs/` (including the ADRs and
mobile specs), shared `test-fixtures/`, and the push gateway, which
stays here. The security review's `Desktop/Mobile` finding category is
unchanged so its output contract stays stable.

### Before merging

- [ ] Remove `Mobile` from the required status checks in the `main`
branch ruleset at the same time as merging. Otherwise every later PR
waits on a check that no longer reports.
- [ ] Rebase onto final `main` after the last mobile commit is
extracted.

### Regressions

None expected for what stays here. Relay, desktop and web CI keep their
filters and gates unchanged; PRs that only touched mobile paths stop
running anything, as intended. The only coupling removed is the shared
CI plumbing (`ci.yml`, `_ci-*.yml`, `Justfile`, `ci-hermit-retry.sh`),
which no longer also selects mobile lanes.

### Validation

- Ran every contract step from the `changes` job locally (release ref,
relay image eligibility, desktop release candidate, OSS promotion,
desktop instance detection, Rust cache, CI required-context isolation,
CI path selection against the pinned paths-filter action, flake-check,
file-size policy, security review contract), plus `actionlint` and `just
--list`.

---------

Signed-off-by: Tom Brow <tomb@block.xyz>
Co-authored-by: studio <dc2fc481343672df31a689840c09299972e704dac592e0da6f18486646a7ee3e@buzz.block.builderlab.xyz>
- [jdx/mise](https://github.com/jdx/mise) [25](https://github.com/jdx/mise/commits): ci: build mise with mbx in build-ubuntu instead of caching with rust-cache (#16496)

The `build-ubuntu` job now builds mise through mbx 2.0 and caches with
[`jdx/mr-boxington-action`](https://github.com/jdx/mr-boxington-action)
v1.8.0 instead of `Swatinem/rust-cache`. This only changes CI. mise
itself does not change.

## Why

`build-ubuntu` compiles the debug binary that `lint`, `e2e` and the
bootstrap job download, so they all wait for it. With rust-cache it
restored Cargo's `target/`, and after a commit every workspace crate
that changed was compiled from nothing.

mbx 2.0 keeps rustc's incremental state per crate, so a crate that has
to be recompiled after a commit starts from the previous build's state,
the way a rebuild on your own machine does. Crates that did not change
come out of mbx's store. `unit` already builds this way on macOS.

## What changes

```yaml
build-ubuntu:
  runs-on: ${{ !inputs.trusted && 'ubuntu-latest' || 'namespace-profile-endev-linux-amd64-large;overrides.cache-tag=mise-build-ubuntu' }}
  env:
    MBX_TARGET_VIEWS: "0"
    MBX_GC_MAX_SIZE: 20GiB
  steps:
    - name: Cache mbx objects and Cargo downloads on Namespace
      if: inputs.trusted
      uses: namespacelabs/nscloud-cache-action@1124a6f3ce44e5cf84cc22111530961f4d2a15f9 # v1
      with:
        path: |
          ~/.cache/mbx
          ~/.cargo/registry
          ~/.cargo/git
          ~/.cargo/.global-cache
    - run: rustup update stable --no-self-update && rustup default stable && rustup component add rustfmt clippy
    - uses: jdx/mr-boxington-action@135272c4f3b4a44642b52dab5df66a49403b8dd9 # v1.8.0
      with:
        backend: ${{ inputs.trusted && 'local' || 'github' }}
        cache-generation: build-ubuntu-v1
    - run: |
        mbx build --all-features --ignore-rust-version
        echo "$PWD/target/debug" >> "$GITHUB_PATH"
```

- **Trusted runs** (the maintainer's pushes and pull requests, on
Namespace runners) use the action's `local` backend. mbx's store and
Cargo's downloads sit on a Namespace cache volume and nothing is
uploaded to GitHub's cache. This repository's GitHub cache is already at
the 10 GB limit, and rust-cache's `build` entry there (about 1.2 GB) is
no longer written.
- **A cache tag of its own.** The job's runner label changes from
`overrides.cache-tag=cache` to `overrides.cache-tag=mise-build-ubuntu`.
Every job on these runner profiles that names the tag `cache` shares one
volume, in every repository, and a volume that outgrows its configured
size is not handed on to the next job. With its own tag the volume holds
this job's store and downloads and nothing else.
- **`MBX_GC_MAX_SIZE: 20GiB`** on the job. mbx's default store budget is
5% of the cache disk with a floor of 5 GiB. The job stores 7.8 GiB, so
on a volume smaller than 156 GB mbx's cleanup would evict objects the
next run needs. The setting can go once mbx's default fits a dedicated
cache volume.
- **Untrusted runs** (fork and bot pull requests, on GitHub-hosted
runners) use the GitHub cache backend, which restores on pull requests
and saves only on pushes to `main`. The maintainer's pushes to `main`
run trusted and save nothing there, so untrusted runs usually find no
entry and build cold. They were cold with rust-cache as well: the two
latest untrusted `build-ubuntu` runs before this change logged `No cache
found.`, and `cargo build` took 7m50s in one of them ([run
47234094912](https://github.com/jdx/mise/actions/runs/47234094912/job/144778980154),
[run
47234027559](https://github.com/jdx/mise/actions/runs/47234027559)).
- The build command is `mbx build` because mise is not installed at that
point in the job, so there is no `cargo` wrapper. The action installs
the latest mbx itself.
- The job sets `MBX_TARGET_VIEWS: "0"`, so the binary stays at
`target/debug/mise` with either backend. Later steps add that directory
to PATH and upload from it.
- **Release branch and tag pushes no longer save a GitHub cache entry.**
rust-cache saved on pushes to `main`, `release` and `v*` tags.

### Jobs that stay as they are

The workflow-wide `MBX_DISABLE: "1"` moves onto the jobs that still need
it: `lint`, `e2e`, `check-freebsd`, `bootstrap-linux-host` and
`windows-e2e`. `build-windows`, `unit`, `windows-unit` and
`windows-lint` already set their own value, and `classify-changes` and
`test-ci` run neither mise nor cargo.

`lint` keeps rust-cache. It checks the MSRV with a second toolchain,
runs cargo-deny, and builds clippy into target directories under
`runner.temp`, so it is not a drop-in.

`actions.lock` does not change: both actions were already used by this
workflow.

## When it takes effect

The runner profiles let only `main` save a volume. Pull request runs
read the copy `main` saved. So the first push to `main` after this
merges builds with an empty store and saves it, and runs after that
start from it.

## Validation

The Namespace volume could not be verified on this pull request: a pull
request run cannot save a volume, so the job starts with an empty store
on the new tag whatever the change does. With an empty store
`build-ubuntu` took 335 s and 485 s in two runs here, against 238 s with
rust-cache. I will re-run the `main` workflow after the merge and report
here whether the second run mounts a store, its hit counts and its time.
The eviction that `MBX_GC_MAX_SIZE` prevents was read from mbx's source
and not observed in a run.

`actionlint` reports nothing on the changed lines; what it does report
(the `parallel:` steps and the `$/` action references) is on `main` too.
`mise run lint-fix` was not run locally for this change.

*AI-assisted — Tool: Claude Code; model: anthropic/claude-fable-5-2;
version: 2.1.331.*

🤖 Generated with [Claude Code](https://claude.com/claude-code)

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> CI-only workflow changes to caching and the Ubuntu build job;
application code and runtime behavior are unchanged, with some risk of
slower or mis-cached builds until main seeds the new Namespace volume.
> 
> **Overview**
> **`build-ubuntu`** no longer uses `Swatinem/rust-cache` or plain
`cargo build`. It builds with **`mbx build`**, wires caching through
**`jdx/mr-boxington-action`** (trusted Namespace runs: `local` backend +
`nscloud-cache-action` for `~/.cache/mbx` and Cargo registries;
untrusted: GitHub backend), uses a dedicated runner cache tag
**`mise-build-ubuntu`**, and sets **`MBX_TARGET_VIEWS: "0"`** and
**`MBX_GC_MAX_SIZE: 20GiB`** so incremental mbx state fits the volume
without evicting needed objects.
> 
> The workflow-level **`MBX_DISABLE: "1"`** is removed; **`lint`**,
**`e2e`**, **`check-freebsd`**, **`bootstrap-linux-host`**, and
**`windows-e2e`** set it per-job so those paths still bypass the mise
Cargo wrapper. **`lint`** and other jobs keep rust-cache where they
already used it.
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit
affbec03d2a56e0e92393a623852a89a4e22a6de. Bugbot is set up for automated
code reviews on this repo. Configure
[here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
- [fr-ser/grafana-sqlite-datasource](https://github.com/fr-ser/grafana-sqlite-datasource) [23](https://github.com/fr-ser/grafana-sqlite-datasource/commits): chore(release): 4.1.2
- [ghostty-org/ghostty](https://github.com/ghostty-org/ghostty) [20](https://github.com/ghostty-org/ghostty/commits): ci: set up the FreeBSD VM with less memory while the tests build

The test-lib-vt-freebsd job sets up the VM in the background while it
compiles the test binary. With an empty cache, setup boots the VM for
the first time, at full size: every CPU and three quarters of the
runner's memory. Compiling the test binary takes about 10 GB on its
own, and on a 16 GB runner the compiler was killed for lack of memory.

Give that first boot 2 GB and two CPUs. The VM's size is chosen each
time it boots, so the test run still gets the full size.
- [input-output-hk/daedalus](https://github.com/input-output-hk/daedalus) [17](https://github.com/input-output-hk/daedalus/commits): Merge pull request #3501 from input-output-hk/sl/hardware-wallet-repair

feat(hardware-wallets): repair lost pairings and use live connection state
- [Mentra-Community/MentraOS](https://github.com/Mentra-Community/MentraOS) [17](https://github.com/Mentra-Community/MentraOS/commits): Merge pull request #2306 from Mentra-Community/claude/wifi-direct-dead-link

Bluetooth SDK: no glasses hotspot for a phone with Wi-Fi off, and a Wi-Fi link that stops answering is lost

GitOrigin-RevId: 6754327698b01096dcd26c39e5497859c9666371
- [buildroot/buildroot](https://github.com/buildroot/buildroot) [15](https://github.com/buildroot/buildroot/commits): package/eudev: bump version to 3.3.0

- bump version to 3.3.0 (for details see [1] and [2])
- disable new/optional systemd-hwdb (not needed on target/host)
- add '--enable-tpm2' for target and '--disable-tpm2' for host compile
- new group 'clock' (see [3], [4]) already moved to common udev package by
  previous commit
- add upstream patch 0001-blockdev-util.c-add-missing-import-linux-fs.h.patch
  to fix compile with toolchains using kernel headers <= 5.10.x
- change sysv start script usage 'udevadm control --start-exec-queue' to
  'udevadm control --ping'
- builds with glibc toolchain need glibc >= 2.34 (see NEWS)

[1] https://github.com/eudev-project/eudev/releases/tag/v3.3.0
[2] https://github.com/eudev-project/eudev/blob/v3.3.0/NEWS.md
[3] https://github.com/eudev-project/eudev/commit/bce05987bfea5cda8060f59159becb7de7353a46
[4] https://github.com/eudev-project/eudev/commit/82956a47e9191f4c1d8a8ceacaeaf1a9d7581847

Signed-off-by: Peter Seiderer <ps.report@gmx.net>
[Fiona: note glibc >= 2.34 requirement]
Signed-off-by: Fiona Klute <fiona.klute@gmx.de>
- [loro-dev/loro](https://github.com/loro-dev/loro) [15](https://github.com/loro-dev/loro/commits): chore: release rust crates v1.20.0 (#1380)
- [rstacruz/cheatsheets](https://github.com/rstacruz/cheatsheets) [13](https://github.com/rstacruz/cheatsheets/commits): [RL-8NSP] Add Antigravity cheatsheet and snippets (#2648)

### Add an Antigravity sheet with six task-focused snippets.

## What
- Also codifies the muscle-memory ordering check in `_docs/rules.md` and
the devhints-cook workflow.

- New `/antigravity` sheet covers install, shortcuts, CLI commands,
Agent Manager, artifacts, browser control, and settings.
- Shortcuts and daily CLI commands sit above reference material; install
links replace version tables.
- Six snippets cover install, agents, artifacts, browser control, and
both comparisons.
- Commands checked against Google docs and the real `agy` binary.

## Live preview

Base:
https://rico-antigravity-cheatsheet-devhints-io-web.rstacruz.workers.dev

| Page | Preview |
| --- | --- |
| Antigravity |
[`/antigravity`](https://rico-antigravity-cheatsheet-devhints-io-web.rstacruz.workers.dev/antigravity)
|
| Install |
[`/antigravity-install`](https://rico-antigravity-cheatsheet-devhints-io-web.rstacruz.workers.dev/antigravity-install)
|
| Agent Manager |
[`/antigravity-agent-manager`](https://rico-antigravity-cheatsheet-devhints-io-web.rstacruz.workers.dev/antigravity-agent-manager)
|
| Artifacts |
[`/antigravity-artifacts`](https://rico-antigravity-cheatsheet-devhints-io-web.rstacruz.workers.dev/antigravity-artifacts)
|
| Browser control |
[`/antigravity-browser-control`](https://rico-antigravity-cheatsheet-devhints-io-web.rstacruz.workers.dev/antigravity-browser-control)
|
| vs Claude Code |
[`/antigravity-vs-claude-code`](https://rico-antigravity-cheatsheet-devhints-io-web.rstacruz.workers.dev/antigravity-vs-claude-code)
|
| vs Cursor |
[`/antigravity-vs-cursor`](https://rico-antigravity-cheatsheet-devhints-io-web.rstacruz.workers.dev/antigravity-vs-cursor)
|
| Snippets |
[`/snippets`](https://rico-antigravity-cheatsheet-devhints-io-web.rstacruz.workers.dev/snippets)
|
| Homepage |
[`/`](https://rico-antigravity-cheatsheet-devhints-io-web.rstacruz.workers.dev/)
|

## Live verification

**🟢 No regressions.** All 9 preview URLs return 200 and serve the latest
commit; the removed CLI page returns 404.

| | Result | Check |
| --- | --- | --- |
| 🟢 | 470/470 tests | `pnpm vitest run src/lib/sheetValidation` |
| 🟢 | Build clean | `pnpm build` |
| 🟢 | Format, lint, CSS lint clean | `pnpm fmt:check`, `pnpm
lint:check`, `pnpm lint:css:check` |
| 🟢 | 9/9 preview pages | Cloudflare branch alias, latest commit content
|
| 🟢 | Four figures | Parallel agents, browser takeover, CLI and App
artifact review |

<details>
<summary>Snippet candidate evidence</summary>

- Ticket RL-8NSP: `google antigravity` 50k/mo US, `antigravity cli` 5k,
`antigravity ide` 5k; +9,900% YoY.
- Snippets: install, Agent Manager, artifacts, browser control, vs
Claude Code, vs Cursor.
- Cross-links: `/gemini-cli`, `/claude-code`, `/cursor-cli`, `/vscode`
are linked from the sheet.
</details>
- [mattpocock/skills](https://github.com/mattpocock/skills) [11](https://github.com/mattpocock/skills/commits): grilling: stop asking questions while sub-agents explore (#1553)

Co-authored-by: Matt Pocock <bot@x>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
- [facebookincubator/muse-gadget-sdk](https://github.com/facebookincubator/muse-gadget-sdk) [10](https://github.com/facebookincubator/muse-gadget-sdk/commits): esp32: optionally run remote OTA updates in a boot of their own (#605)

* esp32: run remote OTA updates in a boot of their own (optional)

A running session can leave too little internal RAM for an update: after
BLE pairing a fragmented heap can fail the OTA task's 16 KB stack with
"could not start ota task" until a power cycle. With
CONFIG_HOMEHUB_OTA_BOOT (off by default), a product's remote update
(app_start_remote_ota) keeps the request (url, force) in retained RAM,
reports OTA_RESULT_RESTARTING and restarts holding the operation gate.
Right after Wi-Fi init the next boot takes the request, joins Wi-Fi and
runs the update before the control session, BLE or the tunnel start.
An image that installs reboots into the normal verify window; otherwise
the outcome is kept and the next request reports it ("after restart:
...") instead of restarting again. The OTA boot gives up after 10
minutes.

Retained RAM survives a restart but not a power cycle, and the request is
consumed before the update starts, so a reset in the OTA boot never
repeats it. A PENDING_VERIFY image (which a restart would roll back), a
busy updater, a refused Wi-Fi OTA and BLE setup updates still run in the
session. error_report.c now leads libmain so its crash record stays at
the start of RTC no-init memory.

* esp32: keep the crash record's address with the OTA boot on

libmain's objects link in the order they're listed, as main.c pulls them
in, so error_report.c listed first still linked after ota.c and the OTA
boot request moved the crash record. List it just before ota.c: the
record keeps the address it has without the option.

* esp32: read otadata plainly before an OTA boot restart

The remote update decides on the control session's task, whose stack can
be in PSRAM (CONFIG_MUSE_STACKS_IN_PSRAM), whether a restart would roll
the running image back. esp_ota_get_state_partition() maps otadata there,
and a flash mapping on a PSRAM stack asserts. Read both otadata copies
with esp_partition_read(), as running_image_rollback_pending() in app.c
does, and run the update in the session when they can't be read, not
restart an image that may still roll back. The stack test covers the
decision; app.h and ota.h name RESTARTING and the URL limit.

---------

Co-authored-by: Anant Narayanan <anant@kix.in>
- [ravindu644/Droidspaces-OSS](https://github.com/ravindu644/Droidspaces-OSS) [10](https://github.com/ravindu644/Droidspaces-OSS/commits): docs: fix, group and point to the searchable devices list

Three rows rendered wrong, on GitHub and on the site. Two Redmi rows had
their notes split into two cells by a stray pipe, so the second half was
dropped. The Redmi K60 Pro row carried a baseband cell the GKI table has
no column for, which shifted every later cell by one: its status read
"Turnip". Its build string now sits with the ROM.

Two rows sat in the wrong place. The Motorola razr fold row was added
under "Contribution guidelines", outside the table, and the Redmi K60
Pro, a 5.15 kernel, sat at the end of the 6.12 group. Both are in their
own kernel's group now; every GKI row is checked against its group.

The non-GKI table gets the GKI table's kernel-version headings: 3.18,
4.4, 4.9, 4.14 and 4.19, each device under its own kernel, in its
existing order. 3.18 and 4.9 have no devices yet; the headings say
where they go, and the site leaves them out until they do.

On GitHub the page now points to droidspaces.org, where the list can be
filtered and each device opened for its details. The note is a
github-only paragraph, which the site's build drops so the page does
not link to itself.

Signed-off-by: ravindu644 <droidcasts@protonmail.com>
- [verl-project/verl](https://github.com/verl-project/verl) [10](https://github.com/verl-project/verl/commits): [ci] feat: recommend Ascend PR workflows from nightly coverage (#8947)

### What does this PR do?

Collect per-workflow coverage from Ascend CI and publish a map with its
source snapshot. For each PR, combine coverage recommendations with the
existing path filters and run each selected workflow once.

Limit nightly coverage collection and PR recommendations to three
workflows:
- e2e_ppo_trainer_megatron_vllm_ascend.yml
- e2e_sft_llm_ascend.yml
- reward_model_vllm_ascend.yml

Other Ascend workflows keep their original PR triggers.

### Checklist Before Starting

- [x] Search for similar PRs. Paste at least one query link here: ...
- [x] Format the PR title as `[{modules}] {type}: {description}` (This
will be checked by the CI)
- `{modules}` include `fsdp`, `megatron`, `veomni`, `sglang`, `vllm`,
`rollout`, `trainer`, `ci`, `training_utils`, `recipe`, `hardware`,
`deployment`, `ray`, `worker`, `single_controller`, `misc`, `perf`,
`model`, `algo`, `env`, `tool`, `ckpt`, `doc`, `data`, `cfg`, `reward`,
`fully_async`, `one_step_off`
- If this PR involves multiple modules, separate them with `,` like
`[megatron, fsdp, doc]`
  - `{type}` is in `feat`, `fix`, `refactor`, `chore`, `test`
- If this PR breaks any API (CLI arguments, config, function signature,
etc.), add `[BREAKING]` to the beginning of the title.
  - Example: `[BREAKING][fsdp, megatron] feat: dynamic batching`
- [anthropics/claude-code](https://github.com/anthropics/claude-code) [9](https://github.com/anthropics/claude-code/commits): chore: Update mods/
- [ccusage/ccusage](https://github.com/ccusage/ccusage) [7](https://github.com/ccusage/ccusage/commits): fix(adapter): list the most expensive session first in every agent's session report (#2658)
- [espressif/esp-adf](https://github.com/espressif/esp-adf) [7](https://github.com/espressif/esp-adf/commits): Merge branch 'feat/add_led_vision' into 'master'

feat(adf_examples): Add vision/led_vision ambient sampling example

See merge request adf/esp-adf-internal!1586
- [public-apis/public-apis](https://github.com/public-apis/public-apis) [7](https://github.com/public-apis/public-apis/commits): Merge pull request #9893 from heyOnuoha/readme-apilayer-header

Readme apilayer marketer header update
- [signalapp/libsignal](https://github.com/signalapp/libsignal) [7](https://github.com/signalapp/libsignal/commits): Add AvatarCdnUrlValidationConfig.validateUrl()
- [openclaw/acpx](https://github.com/openclaw/acpx) [6](https://github.com/openclaw/acpx/commits): test: remove scheduling race from guard identity fixtures (#1069)

Separate owner preservation and post-exit recovery in the process-identity fixture so a slow snapshot loop cannot race the two-second production guard timeout. Keep production lock behavior unchanged and add a deterministic slow-snapshot regression.

The prior fixture fails on Node 26.13.1 with the injected snapshot delay. The repaired identity suite passes 56/56; pnpm run check passes 3,275 tests (3,259 passed, 16 skipped) and all 259 coverage tests. Independent P0–P2 review, GitHub Codex review, and ClawSweeper review are clean.

Exact-head CI: https://github.com/openclaw/acpx/actions/runs/47444404264
- [pqrs-org/osx-event-observer-examples](https://github.com/pqrs-org/osx-event-observer-examples) [5](https://github.com/pqrs-org/osx-event-observer-examples/commits): Update vendor
- [smithy-lang/smithy](https://github.com/smithy-lang/smithy) [5](https://github.com/smithy-lang/smithy/commits): blobs no pad
- [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) [5](https://github.com/THU-MAIC/OpenMAIC/commits): release: v1.6.1 (#2484)

## Summary

Prepare the `v1.6.1` release:

- Bump `package.json` version from `1.6.0` to `1.6.1`.
- Cut the `1.6.1` section in `CHANGELOG.md` covering all 19 PRs merged
since `v1.6.0` (workbench file attachments and context-limit new-chat
recovery, GLM-5.4 / MiniMax Flash effort controls, retired image model
removal, per-model video option validation for Seedance and Kling,
classroom failure toasts and Pi Director loop guard, graceful
agent-runtime shutdown, multi-replica PBL sandbox maintenance, malformed
table rendering fix, and Brazilian Portuguese i18n updates) along with
the three published package updates (`@openmaic/dsl@0.13.1`,
`@openmaic/generation@0.3.36`, `@openmaic/renderer@0.2.6`).
- Add the `v1.6.1` release entry to the News section in `README.md` and
`README-zh.md`.

## Verification

- Verified `CHANGELOG.md`, `README.md`, `README-zh.md`, and
`package.json` against all commits in `v1.6.0..main` (`ef6cca35e3`).
- Verified core workbench, attachment, model settings, and classroom
playback flows in a test environment built from `ef6cca35e3`.
- [cjpais/Handy](https://github.com/cjpais/Handy) [4](https://github.com/cjpais/Handy/commits): chore: bump transcribe-cpp to 0.5.2 (#2619)

* chore: bump transcribe-cpp to 0.5.2

0.5.2 makes ggml-vulkan keep the physical devices from its one
enumeration instead of re-enumerating and indexing by position. Windows
can reorder GPUs while a process runs, so the device created could be a
different GPU than the one listed and reported (#2358).

* chore: log the bound device's UUID at model load

So a report shows which physical GPU a model really ran on, without
per-process GPU counters (#2358).
- [schreibfaul1/ESP32-audioI2S](https://github.com/schreibfaul1/ESP32-audioI2S) [4](https://github.com/schreibfaul1/ESP32-audioI2S/commits): Merge pull request #1445 from schreibfaul1/millis

make more idf like
- [shaarli/Shaarli](https://github.com/shaarli/Shaarli) [4](https://github.com/shaarli/Shaarli/commits): Merge pull request #2323 from shaarli/doc-disable-plugins

doc: add troubleshooting step to disable third-party plugins
- [TactilityProject/Tactility](https://github.com/TactilityProject/Tactility) [4](https://github.com/TactilityProject/Tactility/commits): Fix for Posix SDK and impove manual publishing of develop builds (#802)
- [espressif/esp-adf-libs](https://github.com/espressif/esp-adf-libs) [3](https://github.com/espressif/esp-adf-libs/commits): Merge branch 'bugfix/fix_image_effects_issue_list' into 'master'

bugfix(esp_image_effects): [ad5cfac9] Fixed resolution validation and processing issues

See merge request adf/esp-adf-libs!379
- [meta/idb](https://github.com/meta/idb) [3](https://github.com/meta/idb/commits): Check `idb audio inject` against an independent recorder

Summary:
Exercise microphone injection through an installed, signed public-API `AVAudioRecorder` fixture launched by the ordinary app RPC. The captured 997 Hz tone must dominate a 733 Hz control, without simulator-wide arming or empty-WAV preparation.

Separately check that foregrounding a running `ReplHost` preserves its PID under an explicit opt-out. Compare recorder outcomes with no shim, a loaded but unarmed shim, and an opted-out ordinary app launch, including hosts without a microphone. Processes, apps and temporary captures are cleaned up on failure as well as success.

___

landed-with-radar-review

Differential Revision: D124146343

fbshipit-source-id: 0987e0ef13f7a2368bad5fe284dc50644cbe2759
- [pqrs-org/osx-hid-inspector](https://github.com/pqrs-org/osx-hid-inspector) [3](https://github.com/pqrs-org/osx-hid-inspector/commits): Update for cpp-json v2
- [swiftlang/swift-subprocess](https://github.com/swiftlang/swift-subprocess) [3](https://github.com/swiftlang/swift-subprocess/commits): Close the created pipes when a later pipe can't be created (#394)
- [android/skills](https://github.com/android/skills) [2](https://github.com/android/skills/commits): Bump plugin version to v1.0.25
- [anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python) [2](https://github.com/anthropics/claude-agent-sdk-python/commits): fix(transport): start fresh when a session store has nothing to continue (#1388)

## Summary

With `session_store` set, `continue_conversation=True` is resolved
against the store before spawn and rewritten to `--resume=<id>`. When
the store has no session to continue, `materialize_resume_session`
returns `None` and documents that as a fresh session. The CLI still got
`--continue` though, so it continued the newest local transcript for the
cwd. That can be a session from another store, so another user's
conversation.

Now `_build_command` only passes `--continue` when no `session_store` is
set. A store that has the session still resumes it as before
(`--resume=<id>`), and without a store nothing changes.

Fixes #1387

## Test plan

- New `test_continue_not_forwarded_with_session_store` in
`tests/test_transport.py`. Fails on main (`--continue` is in the
command), passes with the fix.
- `python -m pytest tests/`: 1606 passed, 6 skipped
- `python -m ruff check src/ tests/ scripts/`, `python -m ruff format
--check src/ tests/`, `python -m mypy src/ scripts/`: clean
- e2e against Claude Code 2.1.294, model haiku. Alice's store gets a
session, then Bob continues with an empty store in the same cwd:

  ```
  # main
  bob continued alice's session: True
  bob got answer: PELICAN

  # this branch
  bob continued alice's session: False
  bob got answer: NONE
  ```

Continuing from a store that has the session still works on this branch:
same session id back, and the model recalls the earlier word.
- [espressif/esp-matter](https://github.com/espressif/esp-matter) [2](https://github.com/espressif/esp-matter/commits): Merge branch 'fix/jenkins-daily-firmware-build' into 'main'

tools/jenkins: fix daily firmware build failures

See merge request app-frameworks/esp-matter!1851
- [guysoft/OctoPi](https://github.com/guysoft/OctoPi) [2](https://github.com/guysoft/OctoPi/commits): Trigger OctoPi-CI publishing when the nightly build passes
- [herdrdev/herdr-core](https://github.com/herdrdev/herdr-core) [2](https://github.com/herdrdev/herdr-core/commits): feat: herdr home
- [huggingface/smolagents](https://github.com/huggingface/smolagents) [2](https://github.com/huggingface/smolagents/commits): document the smolagent Docker command (#3396)
- [jeromefroe/lru-rs](https://github.com/jeromefroe/lru-rs) [2](https://github.com/jeromefroe/lru-rs/commits): Merge pull request #261 from tonycoder-hub/gb/fix-put-hash-panic

Fix list/map divergence when Hash panics on insert
- [LCAV/pyroomacoustics](https://github.com/LCAV/pyroomacoustics) [2](https://github.com/LCAV/pyroomacoustics/commits): Respect OMP_NUM_THREADS and MKL_NUM_THREADS in get_num_threads (#471)

get_num_threads() read the variables with getattr(os.environ, var, ...),
which looks up an attribute instead of a key, so both variables were
always ignored and num_threads defaulted to the CPU count. Read them from
os.environ and skip values that are not a single integer.
- [mulaRahul/keyviz](https://github.com/mulaRahul/keyviz) [2](https://github.com/mulaRahul/keyviz/commits): Merge pull request #531 from sleepdecidehair/fix/traditional-chinese-locale-case-530

fix(i18n): match the Traditional Chinese locale path casing
- [openclaw/gogcli](https://github.com/openclaw/gogcli) [2](https://github.com/openclaw/gogcli/commits): build(deps): refresh Go clients and preserve backup keys (#1365)

Refresh ten existing Go modules, including age, JOSE, MCP, and the Google API/auth clients. Keep the Go 1.26.0 source minimum and Go 1.27.4 toolchain.

Preserve the documented X25519 backup key and recipient format when age 1.4 deprecates those APIs: use two narrow, explained lint exceptions and strengthen the existing format assertion. A hybrid-key migration remains separate work.

Validation: Linux make ci, go mod verify, and govulncheck passed with no vulnerabilities; independent P0–P2 review was clean. Exact-head CI passed Linux, minimum-Go, Windows, macOS, worker, Docker, and CodeQL checks. No live Google calls were made.
- [OpenEPaperLink/OpenEPaperLink](https://github.com/OpenEPaperLink/OpenEPaperLink) [2](https://github.com/OpenEPaperLink/OpenEPaperLink/commits): Added 2.13 BWRY 250x122
- [Piebald-AI/claude-code-system-prompts](https://github.com/Piebald-AI/claude-code-system-prompts) [2](https://github.com/Piebald-AI/claude-code-system-prompts/commits): Update changelog for v2.1.337
- [pvvx/ZigbeeTLc](https://github.com/pvvx/ZigbeeTLc) [2](https://github.com/pvvx/ZigbeeTLc/commits): Merge pull request #327 from nielstron/pir-motion-led

PIR: attribute to switch off the motion LED
- [square/kotlinpoet](https://github.com/square/kotlinpoet) [2](https://github.com/square/kotlinpoet/commits): Merge pull request #2449 from square/efoster/actions-lockfile

chore(ci): lock GitHub Actions workflow dependencies
- [synthetos/g2](https://github.com/synthetos/g2) [2](https://github.com/synthetos/g2/commits): Guard the mixed-deceleration shortcut against a changed entry speed (#544)

* Validate mixed-deceleration entry speed before taking the shortcut

The MIXED_DECELERATION shortcut emits a cruise body followed by a braking tail and no acceleration
head. It assumes the block enters at its cruise velocity. When the previous block exits slower, as
after a feed increase, the block starts at its cruise velocity anyway: an instantaneous speed step.
Take the shortcut only when the entry velocity equals the cruise velocity; otherwise use the general
ramp calculation.

Fixes #535.

* Update simulator expectations for the mixed-deceleration guard

Three programs move differently (the feed-override tests that reproduce the speed step); their lock
entries carry the new hashes and facts. Each takes 19 more segments and ends 19 ms later, with the same
final step counts. The three speed-step entries leave the known list: 10 entries to 7.
- [adafruit/Adafruit_nRF52_Bootloader](https://github.com/adafruit/Adafruit_nRF52_Bootloader) [1](https://github.com/adafruit/Adafruit_nRF52_Bootloader/commits): Pin agentrc 7d7b357c (#424)
- [apple/swift-log](https://github.com/apple/swift-log) [1](https://github.com/apple/swift-log/commits): Escape control characters in `StreamLogHandler` (#548)

Escape control characters in `StreamLogHandler`

#### Motivation:

A newline in a log message, source, or metadata value splits one entry
into several lines. `StreamLogHandler` should write one line per entry.

### Modifications:

`StreamLogHandler` now escapes control characters by default. A new
`lineBreakHandling` property, set to `.preserved`, turns off the
escaping of `\n`, `\r`, and `\t`.

### Result:

One log emits one line by default. Multiline lines are now opt-in.

Note: while this is not a semver breaking change, it does change the
default format of the log strings.

Fixes #512
- [awesomedata/awesome-public-datasets](https://github.com/awesomedata/awesome-public-datasets) [1](https://github.com/awesomedata/awesome-public-datasets/commits): Update README sha: 57036f3534ea961c096b58938746fb069bfde42d
- [bumptech/glide](https://github.com/bumptech/glide) [1](https://github.com/bumptech/glide/commits): Add opt-in option to discard Cronet response buffers and skip coalescing on cancel

When a Glide Cronet request is cancelled, ChromiumRequestSerializer.Job keeps its BufferQueue.Builder alive until onRequestFinished runs on the single-threaded serializer executor, and a racing onSucceeded callback still calls coalesceToBuffer() to allocate a second full-response buffer. Adds Options.Builder.setDiscardBuffersOnCancel(boolean) (defaulting to false) to discard queued BufferQueue.DiscardableBuilder chunks immediately on cancellation, skip coalesceToBuffer() for already-cancelled responses, expedite terminal cleanup, and isolate unpooled Job lifecycles.

PiperOrigin-RevId: 1035972002
- [cel-expr/cel-spec](https://github.com/cel-expr/cel-spec) [1](https://github.com/cel-expr/cel-spec/commits): Document timestamp(int) conversion from Unix epoch seconds
- [daijro/camoufox](https://github.com/daijro/camoufox) [1](https://github.com/daijro/camoufox/commits): Backport Bug 2062341: Windows import libraries under their DIST_SUBDIR (#1164)

* Backport Bug 2062341: Windows import libraries under their DIST_SUBDIR

The v159.0-beta.44 release's Windows x86_64 build failed linking:

  nsinstall: cannot make symbolic link .../dist/lib/InstallationDirLayout.lib: File exists

browser/app/installation_dir_layout/ builds two DLLs named
InstallationDirLayout, single/ and versioned/ (under DIST_SUBDIR), and
Firefox 159 installs both import libraries to dist/lib. A build
cross-compiled from Linux installs with `nsinstall -R`, which unlinks and
symlinks, so when the two directories build in parallel one finds the
other's link. Mozilla fixed it in Firefox 160 (Bug 2062341): the import
library goes under dist/lib plus its DIST_SUBDIR, as the DLL already does.
This carries that one line until upstream.sh moves to 160. It changes only
the build backend; nothing links against InstallationDirLayout.lib.

The race only fails when the timing lines up, so preflight now checks its
cause instead: after configure, make resolves where every directory
installs its import library, and two directories installing one path fail
the target's preflight every time. On 159 without the patch that is
installation_dir_layout/{single,versioned}.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* Generators: write into camoucore's flattened python/camoufox/src

DRIVER_SOURCE still named python/camoucore/src/camoucore/camoufox, which
camoucore's layout change (CamouBrowser/camoucore#17) removed, so a
generator given a camoucore checkout (--camoucore, CAMOUCORE_DIR,
../camoucore) refused it as missing. #1154 missed it: the path is built
from Path segments, not written as one string.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
- [dawidd6/action-download-artifact](https://github.com/dawidd6/action-download-artifact) [1](https://github.com/dawidd6/action-download-artifact/commits): node_modules: update (#447)

Co-authored-by: dawidd6 <9713907+dawidd6@users.noreply.github.com>
- [dilshod/xlsx2csv](https://github.com/dilshod/xlsx2csv) [1](https://github.com/dilshod/xlsx2csv/commits): Merge pull request #327 from zzoraemon043/fix/minutes-after-hours

Read m and mm next to hours or seconds as minutes in date formats
- [git-up/GitUp](https://github.com/git-up/GitUp) [1](https://github.com/git-up/GitUp/commits): Remove redundant update alert (#2848)
- [latex-lsp/texlab](https://github.com/latex-lsp/texlab) [1](https://github.com/latex-lsp/texlab/commits): Allow disabling passing configurated line length to tex-fmt (#1637)

Following #1518, disable passing --wraplen to tex-fmt when texlab.formatterLineLength = 0. This provide a way to use tex-fmt configuration file setting.
- [libvips/libvips](https://github.com/libvips/libvips) [1](https://github.com/libvips/libvips/commits): meson: make generated marshal code reproducible (#5369)

Skip source location comments to help ensure reproducible builds, as
build paths can vary between builds.
- [mdbootstrap/mdb-ui-kit](https://github.com/mdbootstrap/mdb-ui-kit) [1](https://github.com/mdbootstrap/mdb-ui-kit/commits): Release: 9.4.0
- [mikf/gallery-dl](https://github.com/mikf/gallery-dl) [1](https://github.com/mikf/gallery-dl/commits): release version 1.32.22
- [moretension/duti](https://github.com/moretension/duti) [1](https://github.com/moretension/duti/commits): Merge pull request #65 from jsvk/handle-missing-uti

Add validation for dynamic UTI registration
- [NabuCasa/silabs-firmware-builder](https://github.com/NabuCasa/silabs-firmware-builder) [1](https://github.com/NabuCasa/silabs-firmware-builder/commits): Add a storage slot to the ZWA-2 bootloader (#264)

* Add a storage slot to the ZWA-2 bootloader

Bootloader 3.2.2 has a storage slot at 0x08044000-0x08074000, so the controller firmware can receive an update while it keeps running. The bootloader installs a valid file from the slot when it is entered, and an interrupted install runs again on the next entry.

A new component adapts the stock bootloader to the slot:

- The stock bootloader installs any valid file in the slot whenever it is entered, so it would install the same file on every later entry and never show the XMODEM menu. The component wraps storage_main and erases the file's first page once it is installed.
- The slot turns on the SDK's reset counter, which counts every entry with an empty slot and stops the bootloader in a busy loop on the third. Without a valid application, two "run"s from the menu would reach it. The component wraps reset_resetWithReason and clears the counter when "run" resets with GO or BADIMAGE.

* Remove Python bytecode committed by accident

* Clear the ZWA-2 bootloader's reset counter when the menu commits an upgrade

A bootloader or SE commit from the XMODEM menu sets its reset reason with reset_setResetReason, which the reset_resetWithReason wrap doesn't see. Two bootloader updates in a row without an application could still reach the SDK's busy loop. The two commit functions now clear the counter too.

* Keep main's storage base address and comment the slot instead

With a single slot, the bootloader never reads BTL_STORAGE_BASE_ADDRESS, so the line stays as it is on main. The layout comment moves to SLOT0_START.

* Reword the storage slot comment in the ZWA-2 bootloader manifest

* Inline the reset counter helper and explain each step where it happens

* Keep only changes since 3.2.1 in the 3.2.2 changelog entry

* Say which bootloader the 3.2.2 changelog entry is about

* Fail the build when a required wrapper is dropped

The wrap check only fails when a call bypasses a wrapper. If every call to a wrapped symbol disappears, for example because LTO inlines it, the linker drops the wrapper too and the check passes. Components can now list symbols under metadata.nabucasa.required_wraps, whose wrapper must be in the image and be called. The ZWA-2 bootloader's slot component lists its four wraps.

* Format build_project.py

* Let components require their linker wraps

The wrap check only fails when a call bypasses a wrapper. If every call to a wrapped symbol disappears, for example because LTO inlines it, the linker drops the wrapper too and the check passes. Components can now list symbols under metadata.nabucasa.required_wraps, whose wrapper must be in the image and be called.

* Check wrap metadata in components without wraps

A component with required_wraps or wrap_definitions but no --wrap settings was skipped, so its metadata was never checked against its wraps.

* Treat empty wrap metadata keys as empty

An empty `required_wraps:` loaded as None and crashed with a TypeError. (PR #266 review)

* Retry the slot erase once and document the storage path and the app limit

If erasing the installed file fails, every later bootloader entry installs it again. One retry covers a transient failure. The changelog says the bootloader drops application data past 0x08044000, and the component description says the slot install's commits also clear the reset counter. (PR #264 review)

* Say which application writes the bootloader drops

The SDK drops the whole write block that reaches past the slot start, including its bytes below it. (PR #264 review)
- [panva/jose](https://github.com/panva/jose) [1](https://github.com/panva/jose/commits): chore: bump packages
- [swiftlang/swift-format](https://github.com/swiftlang/swift-format) [1](https://github.com/swiftlang/swift-format/commits): Remove imports made redundant by a `@testable` import (#1351)

* Remove imports made redundant by a `@testable` import

When a file imports a module both with and without `@testable`, the plain import adds nothing, because the `@testable` import already provides everything it does. `OrderedImports` now diagnoses the plain import as a duplicate and removes it, moving any comments on it to the `@testable` import.

Imports that differ from the `@testable` import in any other way, such as another attribute, an access level, or an import kind, are kept.

* Avoid a deprecated initializer when dropping `@testable`

Remove the `@testable` attribute from the attribute list in place instead of rebuilding the list from a filtered array. Newer swift-syntax deprecates that initializer, which produced a warning when building against swift-syntax `main`.
- [swiftlang/swift-source-compat-suite](https://github.com/swiftlang/swift-source-compat-suite) [1](https://github.com/swiftlang/swift-source-compat-suite/commits): XFAIL Doggie on Darwin for all branches (#1095)

Temporarily disable Doggie so we can uninstall metal toolchain from CI nodes

rdar://194290803
- [TelegramMessenger/Telegram-Android](https://github.com/TelegramMessenger/Telegram-Android) [1](https://github.com/TelegramMessenger/Telegram-Android/commits): update to 13.4.4 (7407)