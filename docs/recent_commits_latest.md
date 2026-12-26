# Recent Activity in Starred Repositories
_146 active repos with 4428 new commits_

## [125khz](https://github.com/topics/125khz), [iso14443a](https://github.com/topics/iso14443a), [mifare](https://github.com/topics/mifare), [nfc](https://github.com/topics/nfc), [rfid](https://github.com/topics/rfid), [simulate](https://github.com/topics/simulate)
- [RfidResearchGroup/proxmark3](https://github.com/RfidResearchGroup/proxmark3) [60](https://github.com/RfidResearchGroup/proxmark3/commits): hf mf ndefwrite: add -k custom key, -2 for --mad2

-k is tried on the MAD sectors after the default MAD key, like
hf mf ndefread, and replaces the default keys for NDEF block writes.
-2 is short for --mad2 in hf mf mad, ndefread and ndefwrite.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
- [RfidResearchGroup/ChameleonUltra](https://github.com/RfidResearchGroup/ChameleonUltra) [2](https://github.com/RfidResearchGroup/ChameleonUltra/commits): Merge pull request #606 from RfidResearchGroup/feat/command-id-reservations

feat(ci): reserve command IDs through issues to avoid conflicts between PRs

## [ai](https://github.com/topics/ai)
- [BasedHardware/omi](https://github.com/BasedHardware/omi) [655](https://github.com/BasedHardware/omi/commits): feat(batch): count vendor replies by the language they came back in (#30542)

## What changed and why

Batch vendors are asked for one language and can answer in another.
Nothing counts that today, so a routing change for one language can only
be judged on test recordings.

`omi_batch_pipeline_vendor_language_total{provider, language, outcome}`
now counts one per Modulate or Soniox reply with words, in Python and in
workerd:

- `language` is the requested language. Only the fixed list of languages
that our own model cannot serve is counted. Automatic, multilingual and
our own model's languages are not.
- `outcome` is `same`, `other` or `unknown`. The reported language with
the most text decides. `unknown` means that the vendor named none.

The stored result language cannot answer this: it falls back to the
requested language when the vendor names none, and for Soniox it is the
last language heard. So both clients now pass on what the vendor
reported, and that mark is dropped before the result is stored.

The labels hold no text, account or recording. The stored transcript,
routing and the requests to vendors do not change.

Limits:
- The outcome is the vendor's own label. It says nothing about whether
the words are right.
- A reply that is refused later (for example, because the recording was
deleted meanwhile) can still be counted in Python. Workerd counts after
that check.

**Live after** a deploy of the Python batch services and workerd. Every
series starts at zero, because the exporter drops a series' first
sample. The export allowlists already cover the name.

**Rollback:** revert. Nothing reads the counter.

## Product invariants affected

- none

## How it was verified

- `test_batch_vendor_language_metric.py` runs both real Python clients
on synthetic replies through `transcribe_async`. It covers aliases,
mixed replies, no reported language, uncounted languages, the closed set
of series and the unchanged stored words.
- `TestOutcomeInMatchesPythonForBothVendors` runs the same rows through
both Go reply parsers. `TestVendorReplyCountsReportedLanguage` runs one
reply through workerd with Postgres and the Firestore emulator.
- With a count that uses the fallback language, tests on both sides
fail.
- Not run against a live vendor or a deployed service.

## UI evidence

UI-Evidence: none -- backend only

## Failure class (fixes)

Failure-Class: none

Line-Count-Exception: backend/utils/batch_pipeline/provider_stt.py |
1956 -> 1960 | one import, one call and the set of marks that are
dropped before the result is stored

🤖 Generated with [Claude Code](https://claude.com/claude-code)

<!-- This is an auto-generated description by cubic. -->
<a
href="https://cubic.dev/pr/BasedHardware/omi/pull/30542?utm_source=github"
target="_blank" rel="noopener noreferrer"
data-no-image-dialog="true"><picture><source
media="(prefers-color-scheme: dark)"
srcset="https://www.cubic.dev/buttons/review-in-cubic-dark.svg"><source
media="(prefers-color-scheme: light)"
srcset="https://www.cubic.dev/buttons/review-in-cubic-light.svg"><img
alt="View guided diff"
src="https://www.cubic.dev/buttons/review-in-cubic-light.svg"></picture></a>
<a
href="https://www.cubic.dev/action/auto-fix/pr/BasedHardware/omi/30542?returnTo=https%3A%2F%2Fgithub.com%2FBasedHardware%2Fomi%2Fpull%2F30542&source=description"
target="_blank" rel="noopener noreferrer"
data-no-image-dialog="true"><picture><source
media="(prefers-color-scheme: dark)"
srcset="https://www.cubic.dev/buttons/turn-on-auto-fix-dark.svg"><source
media="(prefers-color-scheme: light)"
srcset="https://www.cubic.dev/buttons/turn-on-auto-fix-light.svg"><img
alt="Turn on auto-fix"
src="https://www.cubic.dev/buttons/turn-on-auto-fix-light.svg"></picture></a>
<!-- End of auto-generated description by cubic. -->
- [unslothai/unsloth](https://github.com/unslothai/unsloth) [532](https://github.com/unslothai/unsloth/commits): CI: the new embedding dtype test runs in the Core job, not in the installer job (#26765)

## Problem

`Studio installer tests` fails on every pull request that starts it and
has the current main:

```
tests/python/test_sentence_transformer_full_finetuning_dtype.py (5 tests)
PermissionError: [Errno 13] Permission denied: '.../unsloth/__init__.py'
```

Seen in the run for #26733, which does not touch this test.

## Cause

#26714 added this test. It imports `unsloth`.

On a pull request, the installer job makes every file it does not watch
unreadable, so that a test which needs such a file shows up. Tests in
`tests/python` that import `unsloth` belong to the Core job and are
listed in `core-repo-tests-ci.yml`. The new file was not listed, so the
installer job still ran it. On main nothing is locked, so main stays
green.

## Change

The file is added to the list in `core-repo-tests-ci.yml`, next to the
other `test_sentence_transformer_*` files. The installer job then leaves
it out by itself (`scripts/ci_run_elsewhere.py`).

## Verification

| Run | Result |
|---|---|
| `unsloth/__init__.py` unreadable, as in the installer job | 5 failed,
the same error |
| run as the Core job does, with sentence-transformers installed | 5
passed |
| flags for the installer job before the change | file not left out |
| flags for the installer job after the change | file left out |

The 125 tests of the CI layout and the workflow trigger lint pass.

The other files in `tests/python` and `tests/studio` that import
`unsloth` without being listed need a GPU, or a model named by hand, and
skip before the import. No product code or test changes.
- [openclaw/openclaw](https://github.com/openclaw/openclaw) [277](https://github.com/openclaw/openclaw/commits): fix(sessions): keep Code Mode replay incremental after large saves (#233120)

Count store writes separately so a large save can reuse the previous checkpoint. Fall back to full replay when writes exceed 8 MiB or other rows exceed 1 MiB.

Co-authored-by: daniel-lxs <57051444+daniel-lxs@users.noreply.github.com>
- [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) [251](https://github.com/NousResearch/hermes-agent/commits): fix(desktop): picking your chosen model while a backup is answering switches back to it

During a rate-limit cooldown the model menu checks the chosen model while the backup is still answering,
and the menu ignores a pick of the checked row. So clicking the chosen model did nothing and the chat
stayed on the backup until the cooldown ended, which can take hours.

The menu now ignores a pick of the checked row only when the chat is really running on that model. A pick
made while a backup stands in is sent like any other and ends the cooldown skip for that chat. Pressing
Enter on a menu that was only just opened still just closes it.

Refs #174389
- [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code) [127](https://github.com/QwenLM/qwen-code/commits): test(core): await the MCP pool's background close in session tests (#22506)

An abandoned remote MCP connect closes in a pool-tracked promise. The restart-while-connecting test and its sibling awaited only the fixed settle() budget, so on a loaded runner they could assert while the transport was still open.

Co-authored-by: Qwen-Coder <qwen-coder@alibabacloud.com>
- [kortix-ai/CompanyOS](https://github.com/kortix-ai/CompanyOS) [46](https://github.com/kortix-ai/CompanyOS/commits): perf(api): a turn-stream frame reads its box and session in one statement (KRTX-6102) (#15147)

## Demo video

No demo video: code-only change (API response time, no visible surface).

## Quick verification

Outcome: every frame a session's computer sends (runtime pin, turn
begin, turn end, boot claim) runs 2 statements fewer. With the database
4.2 ms away a pin goes from 58 to 41 ms and a turn begin from 134 to 116
ms at the median. Same answers and refusals. KRTX-6102.

**Review in 60 seconds**
- `turn-stream.ts`: a sandbox credential reads its box joined with the
box's session. The two checks that followed the old reads stay, in the
same order: a box outside the workspace, then a box of another session.
- A person's token still reads the session by id and workspace, after
the same access checks.

**Risk:** Medium — it is the scope check of a sandbox credential.

**Verified:**
- 750 paired answers equal to dev: every kind, missing fields, bad JSON,
an unknown kind, another session's id, another workspace, people's
tokens, no valid token. The 120 rows these frames leave (boxes,
sessions, turns, queued prompts) are equal too.
- 2 new tests against PostgreSQL: the statement count (5, dev runs 7, so
it fails there), and a stopped or foreign box is refused and writes
nothing (passes on dev as well). The mocked unit tests now answer one
read in place of three; their assertions are unchanged.

Four alternating load rounds of 240 s per version, same cores, 40
sessions, 5 sequences of three frames a second:

| Frame | Database | p50 before | p50 after | p99 before | p99 after |
p99 verdict |
|---|---|---|---|---|---|---|
| runtime_session | 4.2 ms away | 57 to 59 ms | 41 ms | 118 to 124 ms |
101 to 105 ms | 11% |
| turn_begin | 4.2 ms away | 132 to 136 ms | 114 to 118 ms | 175 to 181
ms | 157 to 166 ms | 5.0% |
| end | 4.2 ms away | 151 to 155 ms | 134 to 137 ms | 194 to 200 ms |
174 to 177 ms | 8% |
| all three | same machine | 9 to 19 ms | 8 to 20 ms | 26 to 37 ms | 22
to 40 ms | none |

- `turn_begin` is at the 5% line: 8.83 ms gained, 8.75 needed.
- A first run at 10 sequences a second overloaded the old code and is
void.
- From the sixth distant round on, the test server's idle sweep had
parked one of the 40 boxes; its frames were refused at sign-in on both
versions, at most 90 of 3,600 a round.
- Local synthetic data, not a production claim. The boot claim was not
load tested.

<details><summary>How was this tested?</summary>

```sh
# each on its own clone of a freshly migrated PostgreSQL 17
bun test --isolate <11 files that send or check turn-stream frames>   # 212 pass 0 fail
tsgo --noEmit && eslint src/projects/routes/turn-stream.ts            # exit 0
```

suna-skills: contributing, create-pr

Self-review: 0 items
</details>

<!-- codesmith:footer -->
---
<a
href="https://dashboardbackend.blacksmith.sh/track/run-proof?expires=1800837005&installation_model_id=434224&pr_number=15147&ref=codesmith_pr_footer&repository=kortix-ai%2FCompanyOS&return_to=https%3A%2F%2Fgithub.com%2Fkortix-ai%2FCompanyOS%2Fpull%2F15147&variant=show_it_working&signature=670adb1b319a2fc106b55770c0668568ca0d84ec37210d0d6da9a59e9f278953"><picture><source
media="(prefers-color-scheme: dark)"
srcset="https://pr-comments-assets.blacksmith.sh/codesmith/proof-show-it-working-v2-dark.svg"><source
media="(prefers-color-scheme: light)"
srcset="https://pr-comments-assets.blacksmith.sh/codesmith/proof-show-it-working-v2-light.svg"><img
alt="Show it working"
src="https://pr-comments-assets.blacksmith.sh/codesmith/proof-show-it-working-v2-dark-3x.png"
width="140" height="28"></picture></a>
<sup><a
href="https://app.blacksmith.sh/kortix-ai/codesmith/CompanyOS/pr/15147?autoLogin=true&ref=codesmith_pr_footer">Open
in [code]smith</a> · Need help on this PR? Tag
<code>@codesmith-bot</code> with what you need.</sup>

<!-- codesmith:autofix:disabled -->
<!-- /codesmith:footer -->

---------

Co-authored-by: Kortix Agent <292857086+agent-kortix@users.noreply.github.com>
- [langgenius/dify](https://github.com/langgenius/dify) [44](https://github.com/langgenius/dify/commits): refactor(web): keep stateful values in state instead of the compiler cache (#49567)
- [pykeio/ort](https://github.com/pykeio/ort) [30](https://github.com/pykeio/ort/commits): feat!: `extract_array` with dimensionality
- [t8y2/dbx](https://github.com/t8y2/dbx) [29](https://github.com/t8y2/dbx/commits): feat(sqlserver): show database status in the sidebar
- [openai/openai-agents-python](https://github.com/openai/openai-agents-python) [4](https://github.com/openai/openai-agents-python/commits): fix: defer manual compaction for pending tool calls and MCP approvals (#7023)
- [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) [3](https://github.com/XiaomiMiMo/MiMo-Code/commits): perf(session): incremental TextNgramMonitor and bypass inline base64 data URL decoding (#2941)

* perf(session): incremental TextNgramMonitor and bypass inline base64 data URL decoding

* fix(session): harden inline data URL unwrapping, full base64 scan, and linear pending tokenization
- [Lightning-AI/pytorch-lightning](https://github.com/Lightning-AI/pytorch-lightning) [2](https://github.com/Lightning-AI/pytorch-lightning/commits): Fix `weights_only` being ignored when loading FSDP checkpoints (#22377)

* Honor `weights_only=True` for local full checkpoints in `FSDPStrategy`

`FSDPStrategy.load_checkpoint` read local full checkpoints with `_lazy_load`, whose
unpickler does not apply torch's `weights_only` allowlist, so an explicit
`weights_only=True` had no effect on that path. Load with
`torch.load(..., mmap=True, weights_only=True)` in that case, as
`ModelParallelStrategy` already does, and forward `weights_only` when loading a
checkpoint directly into a module.

* Load FSDP full checkpoints with mmap and forward `weights_only` from `Trainer`

- Replace `_lazy_load` with `torch.load(mmap=True)` for local full checkpoints in both
  `FSDPStrategy`s, as `ModelParallelStrategy` does, so torch's `weights_only` handling
  (including `TORCH_FORCE_WEIGHTS_ONLY_LOAD`) applies to every value of the flag.
- Forward `weights_only` in `Trainer` for strategies that restore after setup
  (FSDP, DeepSpeed, ModelParallel), which previously dropped it.
- Note that `weights_only` doesn't cover the `.metadata` file of sharded checkpoints.

* Copy remaining tensors out of the mapped checkpoint and tidy tests

- After loading the module, copy the tensors left in a local full checkpoint so the
  returned state doesn't keep the memory-mapped file open, matching the previous behaviour.
- Fold the mmap call assertion into the weights_only test and drop duplicate parameters.
- Fix CHANGELOG wording for DeepSpeed and remove a stray placeholder.

* Add PR number to CHANGELOG entries

* Deep-copy leftover mapped tensors, merge CHANGELOG entries, and simplify docstrings and tests

* Match the torch error, assert only relevant load args, and cover the default Trainer path in tests
- [lutzroeder/netron](https://github.com/lutzroeder/netron) [2](https://github.com/lutzroeder/netron/commits): Update to 9.4.2
- [screenpipe/screenpipe](https://github.com/screenpipe/screenpipe) [2](https://github.com/screenpipe/screenpipe/commits): Bump app version to 2.7.228
- [docling-project/docling](https://github.com/docling-project/docling) [1](https://github.com/docling-project/docling/commits): fix(latex): keep the units of siunitx macros (#6187)

* fix(latex): keep the units of siunitx macros

The parser does not know siunitx, so the unit macros gave no text and
\SI{5}{\milli\gram} and \SI{5}{\gram} both became "5".

Read the braced arguments of \SI, \si, \qty, \unit and the list and range
forms, and turn the unit macros into text.

Signed-off-by: yassinnouh21 <70436855+YassinNouh21@users.noreply.github.com>
Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

* fix(latex): read declared siunitx units and format lists

Use the definitions from \DeclareSIUnit, add missing units and prefixes, and
write \SIlist as "1 m, 2 m and 3 m". When a document redefines a siunitx macro
with fewer arguments, keep the group that follows it.

Signed-off-by: yassinnouh21 <70436855+YassinNouh21@users.noreply.github.com>
Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

* fix(latex): avoid slow search for siunitx unit declarations

A long run of whitespace after \DeclareSIUnit made the pattern backtrack in
cubic time. Also keep a braced subscript in a unit together, as in V_{pp}.

Signed-off-by: yassinnouh21 <70436855+YassinNouh21@users.noreply.github.com>
Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

---------

Signed-off-by: yassinnouh21 <70436855+YassinNouh21@users.noreply.github.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
- [PetoiCamp/OpenCat-Quadruped-Robot](https://github.com/PetoiCamp/OpenCat-Quadruped-Robot) [1](https://github.com/PetoiCamp/OpenCat-Quadruped-Robot/commits): Treat beep notes <= 0 as rest to match BiBoard and docs.

NyBoard previously treated -1 as a playable pitch (~988 Hz); use note > 0 so 0 and -1 are silence like BiBoard and guide.petoi.com.

Co-authored-by: Grok Build <cursoragent@cursor.com>

## [ai-agents](https://github.com/topics/ai-agents)
- [yetone/magpie](https://github.com/yetone/magpie) [218](https://github.com/yetone/magpie/commits): gateway: a chat with tools goes to Mistral without another vendor's marks in its messages (lumi__88 on X, #7639)

Mistral's Chat Completions refuses a member it doesn't know with a 422
("extra_forbidden"), inside a message as well as on the request. magpie
took the unknown ones off the request only, so an agent's prompt cache
mark (cache_control) beside an assistant's tool calls went out as
written: a plain chat worked, and every turn after a tool call failed.
CodeBuddy's skipRun on a message (#7639) failed the same way.

A Chat request to Mistral now has these taken out before it goes:
- cache_control and extra_content on a message, a content part, a tool
  call and a tool, and cache_control on the request;
- members of a message Mistral has no name for (skipRun, annotations, a
  user's name …), and refusal, function_call, audio and images when they
  are empty. One that holds something stays, so nothing said is lost
  without a word from Mistral.

A tool call's arguments, a tool's parameters and every text go as they
came, byte for byte. prompt_cache_key, which Mistral's cache goes by, is
as before. No other vendor's request changes.

Not in this change: the second half of #7639, a thinking part with no
"type".
- [lycorp-jp/sim-use](https://github.com/lycorp-jp/sim-use) [162](https://github.com/lycorp-jp/sim-use/commits): Merge pull request #281 from onevcat/fix/lazy-resize-session
- [gptme/gptme](https://github.com/gptme/gptme) [108](https://github.com/gptme/gptme/commits): fix(webui): end an unclosed $$ or \( at the next list, quote or heading line (#7266)

* fix(webui): end an unclosed $$ or \( at the next list, quote or heading line

Git-Session-Id: 6ab86a4c-7b20-4141-975b-e429895e17a1

* fix(webui): only the first line after an unclosed equation opener can end it, and keep the opener through a code span

Git-Session-Id: f6ffcba0-0c77-5596-9825-8d62da76bc16

* fix(webui): a bracket equation unwraps without its newline, and only a dot makes a numbered marker

Git-Session-Id: f6ffcba0-0c77-5596-9825-8d62da76bc16

* fix(webui): an indented sub-item also ends an unclosed equation

Git-Session-Id: f6ffcba0-0c77-5596-9825-8d62da76bc16

* fix(webui): a quote line without a space ends the equation; keep wrapped \( math whole

A '>more' line opens a blockquote too, so it now ends an unclosed $$
the same way '> more' does. An unclosed \( is no longer unwrapped at a
'- ' or '+ ' line: since #7191 a \( equation spans lines, and wrapped
inline math that continues with an operator is far more common than
an unclosed \( before a list item.

Git-Session-Id: 2e657699-cfc1-4b42-8d90-284497fa496b

* fix(webui): unwrap a $ equation nested in the unclosed $$ too

'- pid: $$ $PPID' opens an inline equation inside the block one. At the
next list item only the inner one was unwrapped, so the block kept the
item. Unwrap every open equation and reset dollar_len.

Git-Session-Id: 2e657699-cfc1-4b42-8d90-284497fa496b

* fix(webui): preserve nested dollar equation newline termination

Git-Session-Id: 11004892-2630-5799-9686-5c445b578dba

* fix(webui): don't hold a long indent while looking for a block marker

Git-Session-Id: fd3eb866-7f7f-4201-a024-3b6290421d36
- [slopus/happy](https://github.com/slopus/happy) [40](https://github.com/slopus/happy/commits): iOS: the new sidebar draws only what the server places

Beside the server's layout nothing is drawn outside it any more: the pages,
the Inbox and the vaults home drew above it are gone (the server places
them by default), the phone's drawer is Home and Settings alone, and Happy
Agent's projects never show there. The Projects section is the nav:projects
item: its heading and its rows, in the person's own order, as a card of its
own wherever the layout places it, and nowhere it doesn't. Every Surface's
screen, a vault's folders and files opened by a link or search included,
visits surface:<id>, and the Artifacts page's Spaces tab visits nav:spaces.

## [computer-use](https://github.com/topics/computer-use)
- [CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio) [126](https://github.com/CherryHQ/cherry-studio/commits): fix(mcp): read fresh resource content when reopening previews (#29314)

<!-- Template from
https://github.com/kubevirt/kubevirt/blob/main/.github/PULL_REQUEST_TEMPLATE.md?-->
<!--  Thanks for sending a pull request!  Here are some tips for you:
1. Consider creating this PR as draft:
https://github.com/CherryHQ/cherry-studio/blob/main/CONTRIBUTING.md
-->

### What this PR does

Before this PR: Reopening a resource after Refresh failed silently
reused an old body until its TTL expired.

After this PR: Reopening requests current content and shows an error if
the resource is still unavailable. Refresh recovers when the server
does.

<!-- (optional, in `fixes #<issue number>(, fixes #<issue_number>, ...)`
format, will close the issue(s) when PR gets merged)*: -->

Fixes #29262

### Why we need it and why it was done in this way

The following tradeoffs were made: Each preview mount requests a fresh
read, even within the cache TTL. The composer and normal SDK caching
remain unchanged.

The following alternatives were considered: Tracking failed URIs
separately would duplicate the SDK cache lifecycle.

Links to places where the discussion took place:
https://github.com/CherryHQ/cherry-studio/issues/29262

### Agent Note / Spec

<!-- Link the note and Spec PR, or write `N/A — <reason>` for a
local/mechanical change. -->

Agent Note: N/A — Each preview mount requests a fresh read, even within
the cache TTL. The composer and normal SDK caching remain unchanged.

Spec PR: N/A — direct regression fix.

Acceptance criteria: Regression — Reopening requests current content and
shows an error if the resource is still unavailable. Refresh recovers
when the server does.

### Verification

**Verification at `2e4309156a`** ·
[McpResourcePreview.test.tsx](https://github.com/ZKunZhang/cherry-studio/blob/2e4309156afabd93febc94b509ae65f715d64896/src/renderer/pages/extensions/mcp/__tests__/McpResourcePreview.test.tsx#L75)
· [Checks](https://github.com/CherryHQ/cherry-studio/pull/29314/checks)

<!-- List only evidence actually run. Map Spec work to AC IDs; use
Regression/N/A for direct fixes or process changes. -->
<!--
Summarize results and gaps here. Link the verification PR Artifact for
the tested head, including for text-only checks.
Publish after draft creation and refresh after head changes. See
.agents/skills/verification/SKILL.md.
In the report, for each material claim, identify what was checked, the
revision, replay steps, and the observed result.
For every user-visible change, include labeled before/after screenshots
or a video that shows both states. Use the same scenario and relevant
settings on the baseline and PR revisions. Use video when still images
cannot show the behavior.
For every performance optimization, provide measured baseline and PR
results for the claimed improvement under the same workload and
environment. Include the revisions, scenario, measurement method, metric
and units, before/after values, and delta. Include sample count and
statistic for repeated measurements.
If both apply, include both kinds of evidence. Evidence links must be
accessible to reviewers.
-->

- Regression: Open a resource with a 120-second TTL and no subscription.
Make reads fail, refresh and reopen twice across versions. Reopening
previously left read counts at 2 and 4. It now increments them from 2 to
3 and 5 to 6, with an alert and no stale content. Refresh recovered v2
and v3.
- `pnpm test:renderer
src/renderer/pages/extensions/mcp/__tests__/McpResourcePreview.test.tsx
src/renderer/pages/extensions/mcp/__tests__/McpSettings.test.tsx
src/renderer/components/composer/tools/definitions/__tests__/mcpResourceTool.test.tsx`
passed 42 tests. The new regression failed on the baseline. Scoped
Oxlint and Oxfmt passed.
- The before/after captures were checked locally. GitHub requires
upstream write access to attach them to the verification artifact.
Publication is pending.

### Breaking changes

<!-- optional -->

None.

### Special notes for your reviewer

Chromium exercised the production component and real SDK connection with
a local HTTP bridge in place of Electron IPC.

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
[MCP] Reopening a resource preview checks for fresh content after a failed refresh.
```

Signed-off-by: ZKunZhang <50540342+ZKunZhang@users.noreply.github.com>
- [trycua/cua](https://github.com/trycua/cua) [67](https://github.com/trycua/cua/commits): refactor(cua-driver): move single-OS focus mechanics out of core desktop_state into OS crates (#10439)
- [browser-use/browser-use](https://github.com/browser-use/browser-use) [52](https://github.com/browser-use/browser-use/commits): Handle dialogs during page_info and update the development filelock pin (#6810)

Two consecutive Chrome CI runs hit the same race in
test_page_info_waiting_for_the_document_still_reports_a_dialog. Include
#6663 unchanged so page_info reports an alert that opened mid-call.
Preserve the original error when there is no dialog. The existing Chrome
test stays in place.

Move the filelock cutoff just past 4.3.0 for pre-commit via virtualenv.
The global freeze stays in place. Verified both PyPI artifact hashes,
the lock, package compatibility, pre-commit, Ruff and focused Pyright.

## [embedded](https://github.com/topics/embedded)
- [rhaiscript/rhai](https://github.com/rhaiscript/rhai) [22](https://github.com/rhaiscript/rhai/commits): Merge pull request #1282 from RaahilRussell/fix/grain-fn-name-receiver

Find script functions by bare name as a method receiver in Grain
- [adafruit/circuitpython](https://github.com/adafruit/circuitpython) [17](https://github.com/adafruit/circuitpython/commits): Merge pull request #12163 from mikeysklar/esp-idf-early-errno

Fix Feather HUZZAH32 starting in safe mode

## [esp32](https://github.com/topics/esp32)
- [schreibfaul1/ESP32-audioI2S](https://github.com/schreibfaul1/ESP32-audioI2S) [7](https://github.com/schreibfaul1/ESP32-audioI2S/commits): add millis()
- [xinnan-tech/xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server) [6](https://github.com/xinnan-tech/xiaozhi-esp32-server/commits): MCP 接入点文档改对端口并去掉重复提示 (#3508)

* MCP 接入点文档改对端口并去掉重复提示

单模块的 http 端口是 8003，文档里写的 8002 是智控台的端口，照抄会跟智控台撞上；同一句提示连写三遍，只留一句。

* 接入点文档的日志样例改成真实输出

两段样例按各自服务的实际格式写，token统一用abc占位。

* 接入点文档的地址提示跟外部项目当前输出对齐

那句改成多模块，并提醒措辞随镜像版本变化。

* 接入点文档里那句指代改清楚

样例有四行日志，只有第一行的措辞会跟着镜像版本变，原来说「这行」读者对不上是哪一行，改成明说第一行。

* 调整

---------

Co-authored-by: Sakura-RanChen <1908198662@qq.com>

## [firmware](https://github.com/topics/firmware)
- [arendst/Tasmota](https://github.com/arendst/Tasmota) [4](https://github.com/arendst/Tasmota/commits): Shutter command lost while another one waits for the motor to stop (#25486)

A shutter that changes direction waits ShutterMotorStop ms before it
switches the other relay on. The wait calls loop() from inside the command,
so a newer command for the same shutter runs nested in it. ShutterStop did
nothing there as the direction is 0 during the wait, and a newer start was
undone when the older command continued: it switched the relays to its own
direction without a pause.

Let ShutterWaitForMotorStart() return false if a newer start, position,
stop or relay change for the shutter was executed during the wait. The
older command then leaves the relays and the shutter state as they are.
- [Community-PIO-CH32V/platform-ch32v](https://github.com/Community-PIO-CH32V/platform-ch32v) [3](https://github.com/Community-PIO-CH32V/platform-ch32v/commits): Merge pull request #199 from Community-PIO-CH32V/feat/petros-ch32-community-core

Petros CH32V467: ch32-community Arduino core at 100 MHz; F_CPU without PLL
- [crosspoint-reader/crosspoint-reader](https://github.com/crosspoint-reader/crosspoint-reader) [2](https://github.com/crosspoint-reader/crosspoint-reader/commits): fix: widen the Lyra button hints so fewer labels wrap (#4956)

## [go](https://github.com/topics/go)
- [d2lang/d2](https://github.com/d2lang/d2) [225](https://github.com/d2lang/d2/commits): Merge pull request #3570 from d2lang/svg-size-budget

ci: raise the SVG size budget to 166,627 bytes
- [wader/fq](https://github.com/wader/fq) [20](https://github.com/wader/fq/commits): Merge pull request #1530 from arturict/fix/tiff-types

tiff: Decode values of signed byte, signed short, float and double entries
- [gin-gonic/gin](https://github.com/gin-gonic/gin) [13](https://github.com/gin-gonic/gin/commits): fix(binding): apply collection defaults to pointer fields (#4837)

* fix(binding): apply collection defaults to pointer fields

Signed-off-by: Alexandre Rodrigues <alexandre3ylf@gmail.com>

* fix(binding): keep raw defaults for pointers with custom unmarshalers

Pointer fields whose slice or array type implements BindUnmarshaler or
encoding.TextUnmarshaler must still receive the default value as written.

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

---------

Signed-off-by: Alexandre Rodrigues <alexandre3ylf@gmail.com>
Co-authored-by: appleboy <appleboy.tw@gmail.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
- [chromedp/chromedp](https://github.com/chromedp/chromedp) [4](https://github.com/chromedp/chromedp/commits): Run the macOS tests on an Intel runner

GitHub is always short of arm64 runners for macOS, so macos.yml now uses
macos-15-intel. No CI job runs the tests on Apple silicon. The Linux job
still builds and vets the code for arm64.

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_014ByCekvsqYT4fEGsuT7NFx
- [maruel/panicparse](https://github.com/maruel/panicparse) [2](https://github.com/maruel/panicparse/commits): Suggest index splits that need no pass-through indexes

Update the index script from maruel/tagline. For a large index it now suggests
the deepest directory of a single-child chain, and the children of a directory
that would itself be too large, instead of an index that only links another one.
- [gorse-io/gorse](https://github.com/gorse-io/gorse) [1](https://github.com/gorse-io/gorse/commits): batch session recommendation lookups and parallelize vector searches (#1461)
- [majd/ipatool](https://github.com/majd/ipatool) [1](https://github.com/majd/ipatool/commits): feat: decrypt macOS packages natively

## [golang](https://github.com/topics/golang)
- [ClickHouse/clickhouse-go](https://github.com/ClickHouse/clickhouse-go) [3](https://github.com/ClickHouse/clickhouse-go/commits): chore: refresh CI ClickHouse server version matrix (#2388)
- [tidwall/gjson](https://github.com/tidwall/gjson) [1](https://github.com/tidwall/gjson/commits): update match dependency

## [ios](https://github.com/topics/ios)
- [ly05010419/MacNativeGames](https://github.com/ly05010419/MacNativeGames) [31](https://github.com/ly05010419/MacNativeGames/commits): fix(mods): a Breath of the Wild screen made for another version no longer ends the game at its start (reports 1738-1740)

An animation names the groups of panes it moves, and the game binds them without asking. The merge, file by file, put a
mod's screen under this version's animations; a screen that lacks a group its animations name is now the game's own,
with its animations. The rest of the mod is used as before.

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
- [DIYgod/pinky](https://github.com/DIYgod/pinky) [18](https://github.com/DIYgod/pinky/commits): chore(release): 2026.1226.3

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
- [tw93/MiaoYan](https://github.com/tw93/MiaoYan) [18](https://github.com/tw93/MiaoYan/commits): test: lower AGENTS.md budget ceiling and guard restart/key-monitor fixes

Lower CEILINGS['AGENTS.md'] from 14421 to 14399 after tightening AGENTS.md so check_guidance_budget --self-test passes again; add syntax-aware gates and incident rows I-227 and I-228 for the f505a5d9 fixes (restart keeps window size, no hidden keyDown monitor in AppDelegate).
- [onevcat/Kingfisher](https://github.com/onevcat/Kingfisher) [4](https://github.com/onevcat/Kingfisher/commits): Merge pull request #2684 from DaniilPak/fix/animated-image-view-orientation

Stop animating when AnimatedImageView gets a still image
- [doronz88/pymobiledevice3](https://github.com/doronz88/pymobiledevice3) [3](https://github.com/doronz88/pymobiledevice3/commits): Merge pull request #2313 from doronz88/feature/tunneld-status-page

tunneld: Add a status page
- [permissionlesstech/bitchat](https://github.com/permissionlesstech/bitchat) [1](https://github.com/permissionlesstech/bitchat/commits): Run the push gateway tests one at a time in CI (#3091)

All tests start together on the few threads of the runner, and some of
them block a thread. Others then miss their time limits, most often the
third try of the retry test. One at a time, no test waits for a thread.

Co-authored-by: jack <212554440+jackjackbits@users.noreply.github.com>

## [linux](https://github.com/topics/linux)
- [LewisOrton/tailremote](https://github.com/LewisOrton/tailremote) [54](https://github.com/LewisOrton/tailremote/commits): Remove installer size lines from v2.5.0 changelog
- [Gogh-Co/Gogh](https://github.com/Gogh-Co/Gogh) [21](https://github.com/Gogh-Co/Gogh/commits): Merge pull request #590 from Gogh-Co/fix/wcag-address

docs: use the WCAG page's new address
- [emirmrkaljevic/usb-rea](https://github.com/emirmrkaljevic/usb-rea) [10](https://github.com/emirmrkaljevic/usb-rea/commits): Add ASUS ROG Ryujin II/III (0b05:1988) case study from liquidctl
- [gojue/ecapture](https://github.com/gojue/ecapture) [1](https://github.com/gojue/ecapture/commits): build: upgrade Go to 1.26.12 and enforce the patch version (#1167)

* *: upgrade Go to 1.26.12 across modules, builds and CI

Read the minimum Go version from go.mod so the bootstrap script downloads
the required patch and Make rejects older toolchains. Cover the version
boundary in the build regression suite.

Refresh x/crypto and x/net, tidy module metadata, and align the build
guides and workflows. Update CodeQL to v4 so its actions use a supported
runtime.

* builder: handle the Ubuntu 6.8 folio warning in Loong64 builds

Ubuntu 6.8.0-163 passes a const folio to a non-const folio_size(). Clang
treats the qualifier warning as an error and stops the BTF kernel build.

Keep that warning visible for mm/memory.o in affected cross-builds.
Test the flag scope across objects, kernel versions and fixed headers.

## [llm](https://github.com/topics/llm)
- [jjang-ai/vmlx](https://github.com/jjang-ai/vmlx) [14](https://github.com/jjang-ai/vmlx/commits): Publish vMLX 1.6.105 updater manifest
- [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) [5](https://github.com/OpenHands/OpenHands/commits): fix(chat): keep Send in step with text Canvas writes into the composer (#21068)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

## [machine-learning](https://github.com/topics/machine-learning), [deep-learning](https://github.com/topics/deep-learning), [computer-vision](https://github.com/topics/computer-vision)
- [alexsosn/iOS_ML](https://github.com/alexsosn/iOS_ML) [4](https://github.com/alexsosn/iOS_ML/commits): Merge pull request #17 from alexsosn/docs/citation-orcid

Add CITATION.cff with the author's ORCID
- [Developer-Y/cs-video-courses](https://github.com/Developer-Y/cs-video-courses) [3](https://github.com/Developer-Y/cs-video-courses/commits): Add Freie Universität Berlin Machine Learning (#573)

## [macos](https://github.com/topics/macos)
- [acsandmann/rift](https://github.com/acsandmann/rift) [6](https://github.com/acsandmann/rift/commits): chore: purge redundant, flaky, and low-value tests (#792)
- [MarkEdit-app/MarkEdit](https://github.com/MarkEdit-app/MarkEdit) [5](https://github.com/MarkEdit-app/MarkEdit/commits): Improve folder search (#2018)
- [consolelabs/hidden](https://github.com/consolelabs/hidden) [4](https://github.com/consolelabs/hidden/commits): fix(native): restore Visible on drag right with Always Hidden on (#681)
- [steipete/RepoBar](https://github.com/steipete/RepoBar) [2](https://github.com/steipete/RepoBar/commits): chore(release): prepare 0.13.2 (#184)

Set RepoBar and its bundled CLI to 0.13.2 (build 45). Document installation from folders with punctuation, single-line Git labels in CLI tables, and Sparkle 2.11.1 (#183). Keep Unreleased open.
- [pqrs-org/Karabiner-Elements](https://github.com/pqrs-org/Karabiner-Elements) [1](https://github.com/pqrs-org/Karabiner-Elements/commits): Update vendor

## [markdown](https://github.com/topics/markdown)
- [markedjs/marked](https://github.com/markedjs/marked) [23](https://github.com/markedjs/marked/commits): perf: add fast-path dispatch and masking guards in Lexer (#4508)

* perf: add fast-path dispatch and masking guards in Lexer

* fix: guard in-place rule mutations and use named char constants
- [rzashakeri/beautify-github-profile](https://github.com/rzashakeri/beautify-github-profile) [2](https://github.com/rzashakeri/beautify-github-profile/commits): Merge pull request #128 from commits-sh/add-commits-sh

## [python](https://github.com/topics/python)
- [dbcli/mycli](https://github.com/dbcli/mycli) [26](https://github.com/dbcli/mycli/commits): Reject a bad /watch interval up front (#2623)

/watch -1 select 1 ran the query once and then failed with "sleep
length must be non-negative". nan and inf failed the same way. Check
the interval before running anything and print a clear message.

Co-authored-by: Roland Walker <walker@pobox.com>
- [huangjunsen0406/py-xiaozhi](https://github.com/huangjunsen0406/py-xiaozhi) [9](https://github.com/huangjunsen0406/py-xiaozhi/commits): chore: release v2.2.5
- [vinta/awesome-python](https://github.com/vinta/awesome-python) [9](https://github.com/vinta/awesome-python/commits): refactor: move PyPI name helpers into pypi_names.py

The site build imported a download-fetching script only for its PyPI name helpers, so it depended on an HTTP client it never uses and that script had to import the client inside a function.

Co-Authored-By: Claude <noreply@anthropic.com>
- [kurigram-org/kurigram](https://github.com/kurigram-org/kurigram) [8](https://github.com/kurigram-org/kurigram/commits): feat(auth): implement enhanced DH parameter exchange with nonce validation and retry logic (#601)

Co-authored-by: Danipulok <danipulok@gmail.com>
- [microsoft/FLAML](https://github.com/microsoft/FLAML) [8](https://github.com/microsoft/FLAML/commits): Treat sample_weight=None as omitted in AutoML holdout splits (#1743)

* Treat sample_weight=None as omitted in AutoML holdout splits

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

* Keep per estimator sample_weight in retrain_from_log, compare finite losses

Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com>

---------

Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
- [vacanza/holidays](https://github.com/vacanza/holidays) [5](https://github.com/vacanza/holidays/commits): Refactor `if/elif/else` to `match` statements (#4893)
- [arnegiacomo/fugleramme](https://github.com/arnegiacomo/fugleramme) [4](https://github.com/arnegiacomo/fugleramme/commits): fix: keep the birds on the web page during Wi-Fi setup while online

The panel shows the setup screen. Offline, the web page shows it too, as before.
- [esphome/esphome](https://github.com/esphome/esphome) [3](https://github.com/esphome/esphome/commits): [api] Call the generated Home Assistant import functions directly (#24770)
- [borb-pdf/borb](https://github.com/borb-pdf/borb) [2](https://github.com/borb-pdf/borb/commits): handle form xobjects with the Do operator
- [mangiucugna/json_repair](https://github.com/mangiucugna/json_repair) [1](https://github.com/mangiucugna/json_repair/commits): Merge pull request #269 from mangiucugna/dependabot/uv/mypy-2.5.0

Bump mypy from 2.4.1 to 2.5.0
- [norvig/pytudes](https://github.com/norvig/pytudes) [1](https://github.com/norvig/pytudes/commits): Clarify hover description in README

Updated README to clarify hover functionality for titles.
- [rushter/selectolax](https://github.com/rushter/selectolax) [1](https://github.com/rushter/selectolax/commits): Return each node once for a selector list (#239)

Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
- [serhii-londar/open-source-mac-os-apps](https://github.com/serhii-londar/open-source-mac-os-apps) [1](https://github.com/serhii-londar/open-source-mac-os-apps/commits): Update README, repo stats and thumbnails

## [rust](https://github.com/topics/rust)
- [BerriAI/litellm](https://github.com/BerriAI/litellm) [31](https://github.com/BerriAI/litellm/commits): fix(gemini): count grounding citation offsets in characters, not UTF-8 bytes (#61733)

* fix(gemini): count grounding citation offsets in characters, not UTF-8 bytes

Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

* test(gemini): expect character offsets for the degree sign fixture

Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

* perf(gemini): append streamed answer chunks instead of copying the whole answer on each one

Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

* fix(gemini): keep the grounding citation for a span that starts at byte 0

Gemini leaves startIndex out of a segment that begins at the start of the answer, so the first cited sentence got no url_citation.

Co-authored-by: Kropiunig <48442031+Kropiunig@users.noreply.github.com>
Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

* test(gemini): check url_citation offsets on continued long answers

Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

* revert(gemini): leave the span that starts at byte 0 out of this change

It is a separate fix from the byte to character conversion.

Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

---------

Co-authored-by: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>
Co-authored-by: Kropiunig <48442031+Kropiunig@users.noreply.github.com>
- [rmk-rs/rmk](https://github.com/rmk-rs/rmk) [26](https://github.com/rmk-rs/rmk/commits): Merge pull request #1623 from rmk-rs/feat/state-event
- [Ephemeral-AI-Lab/layerfs](https://github.com/Ephemeral-AI-Lab/layerfs) [23](https://github.com/Ephemeral-AI-Lab/layerfs/commits): fix(sandbox): end the FUSE connections a killed daemon still waits on (#1557)

A daemon that brings others' changes into a mount tells the kernel to drop
what it cached of them. That write to `/dev/fuse` waits, where no signal
ends it, for a program's request that only the daemon could answer. A
daemon killed then never ended, and `sandbox remove --force` and `machine
stop` failed.

Ending a Sandbox now starts the helper's new `free` stage once, when
something of it still runs 200 ms after `cgroup.kill`: it forces the
LayerFS mounts off in the mount namespaces of the threads that are left,
but for a connection the machine's own namespace mounts too. The `clear`
stage forces the mounts of a dead daemon off instead of only detaching
them. In host mode on Linux the connection's `abort` control is written
before the lazy unmount.

In host mode a `--path` folder can be named by the record of a dead daemon
and by a later Workspace of another Store. The mount there is the newer
one's: closing the older one leaves it alone, and an unmount closes the
Workspace it names.

`machine stop --force` still only calls the provider, so it can still fail
this way. Sandboxes made by an earlier build keep their helper.

Closes #1553

Production LOC: 296,519 -> 296,723 (delta +204)
  core      54,973 ->  54,973 (0)
  engine   135,129 -> 135,129 (0)
  control   91,874 ->  92,078 (+204)
  api       14,543 ->  14,543 (0)
  reference absent (retired R9c; last counted 65,417 at tree 498dd1917812)
  Method: tools/production_loc.py on main 61e0830d9e and on this tree

LayerFS-Branch: shared/layerfs gh-1553-killed-daemon-ends
LayerFS-Commit: 12ff0a52335283432b0b3ec2fe27558de79a41b8c37c561ae869223af6c64ce59d
LayerFS-Evidence: sha256:cf716e11af60014beb56a82ab5f15a2d5b3c87c9362999455d5773a53957fd4b
- [embassy-rs/embassy](https://github.com/embassy-rs/embassy) [15](https://github.com/embassy-rs/embassy/commits): Merge pull request #7893 from embassy-rs/stm32-remove-usb-host-feature

stm32: remove usb-host cargo feature.
- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) [8](https://github.com/wrong-nebula/sculta/commits): chore(release): prepare Sculta v0.5.1
- [sigoden/dufs](https://github.com/sigoden/dufs) [6](https://github.com/sigoden/dufs/commits): chore: release v0.49.0 (#866)
- [ast-grep/ast-grep](https://github.com/ast-grep/ast-grep) [5](https://github.com/ast-grep/ast-grep/commits): fix(cli): apply all rewrites in files with several embedded languages (#3218)

* fix(cli): apply all rewrites in files with several embedded languages

* fix(cli): preserve edits saved during interactive rewrites

Check the file against the source used to generate the diffs just before replacing it. Abort stale rewrites and count changes only after a successful write.

---------

Co-authored-by: HerringtonDarkholme <2883231+HerringtonDarkholme@users.noreply.github.com>
- [lakehq/sail](https://github.com/lakehq/sail) [4](https://github.com/lakehq/sail/commits): fix: propagate statement snapshot pins to Iceberg writes (#3429)
- [notify-rs/notify](https://github.com/notify-rs/notify) [3](https://github.com/notify-rs/notify/commits): fix(fsevent): keep existing watches when a new stream cannot start (#1150)
- [mozilla/sccache](https://github.com/mozilla/sccache) [2](https://github.com/mozilla/sccache/commits): config: reject a zero SCCACHE_SERVER_STARTUP_TIMEOUT_MS

A value of 0 makes every server auto-start report TimedOut immediately.
The variable fails at config load instead, with an error that names it.
`server_startup_timeout_ms = 0` in a configuration file loads as before.
- [ratatui/mousefood](https://github.com/ratatui/mousefood) [1](https://github.com/ratatui/mousefood/commits): chore(examples): remove unused esp32-std-demo lockfile (#270)

`esp32-std-demo` is a workspace member, so Cargo builds it from the root
`Cargo.lock` and ignores the nested
`examples/esp32-std-demo/Cargo.lock`. The nested file is out of date (it
still lists ratatui 0.29 and mousefood 0.2.1) and is the only source of
three open Dependabot alerts:

| Crate | Unused nested lockfile | Fixed in | Root lockfile |
| :---- | :--------------------- | :------- | :------------ |
| time  | 0.3.41                 | 0.3.47   | 0.3.55        |
| rand  | 0.9.1                  | 0.9.3    | 0.10.5        |
| lru   | 0.12.5                 | 0.16.3   | 0.18.0        |

This deletes the nested file. The example already builds with the
patched versions, and `cargo tree --locked -p esp32-std-demo --target
xtensa-esp32-espidf` gives identical output before and after.

## [semantic-search](https://github.com/topics/semantic-search)
- [lancedb/lancedb](https://github.com/lancedb/lancedb) [134](https://github.com/lancedb/lancedb/commits): fix(python): let empty iterators overwrite a table (#7403)

Fixes #7402

If an iterator has no rows, `add` with `mode="overwrite"` now uses the
schema of the table, as it does for an empty list. So a generator
without rows now empties the table instead of raising an error.
`create_table` still needs a schema.

1259 tests passed locally.

Co-authored-by: Birajit Saikia <184142102+biru-codeastromer@users.noreply.github.com>
- [brianpetro/obsidian-smart-connections](https://github.com/brianpetro/obsidian-smart-connections) [9](https://github.com/brianpetro/obsidian-smart-connections/commits): up

## [sqlite](https://github.com/topics/sqlite)
- [coleifer/peewee](https://github.com/coleifer/peewee) [10](https://github.com/coleifer/peewee/commits): Better handling of constraints, indexes and model diffs in migrator.
- [xo/dbtpl](https://github.com/xo/dbtpl) [10](https://github.com/xo/dbtpl/commits): Write row types only for Azure Cosmos DB

The loader reads a container as a table, and a column with no type becomes
any. The Go template writes no func for Cosmos DB (D036).

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_014ByCekZBcgMFtFdxfu2Azo
- [benbjohnson/litestream](https://github.com/benbjohnson/litestream) [7](https://github.com/benbjohnson/litestream/commits): fix(s3): disable automatic request checksums when SignPayload is false (#1774)
- [xyproto/algernon](https://github.com/xyproto/algernon) [7](https://github.com/xyproto/algernon/commits): Update changelog
- [sqlc-dev/sqlc](https://github.com/sqlc-dev/sqlc) [4](https://github.com/sqlc-dev/sqlc/commits): Carry schema comments through the analysis core (#4791)

COMMENT ON TABLE, VIEW, COLUMN and SCHEMA were ignored by the analysis
core, and so were the comments MySQL and ClickHouse write inline, so the
models it generated had none.

The catalog now keeps them on namespaces, relations and columns. They
come from COMMENT ON in PostgreSQL and DuckDB, from the definition or
ALTER TABLE in MySQL and ClickHouse.

A view's comment belongs on the view's model, and the core generated no
model for a view or for a table created from a query. It does now, except
for the system views a dialect comes with, so a query that selects a whole
view returns that model rather than a row type of its own.


Claude-Session: https://claude.ai/code/session_01LuRZ4GTYbkkaqZ1zsgV7Gz

Co-authored-by: Claude <noreply@anthropic.com>

## Other
- [buildroot/buildroot](https://github.com/buildroot/buildroot) [86](https://github.com/buildroot/buildroot/commits): docs/website/news.html: drop the wrong item class

"timeline" is the class of the list. On an item it adds the list
padding and a second vertical line, so these entries are spaced
differently from the others.

The items on the left side take no class.

Signed-off-by: Angelo Compagnucci <angelo.compagnucci@gmail.com>
Signed-off-by: Thomas Petazzoni <thomas.petazzoni@bootlin.com>
- [earendil-works/pi](https://github.com/earendil-works/pi) [75](https://github.com/earendil-works/pi/commits): feat(pi-roam): a machine's port forwards are people's to see and close whatever tools the agents have

Who saw a machine's forwards, and whether an owner could close them, came from the roles on the agents' port forward
tools: disabling those at a place hid the open forwards from everybody there. Now the machine rule decides: whoever may
use or watch the machine sees them (`ForwardsOn { workspace, machine }`), and an owner with Use on it opens, makes public
and closes them, through that object's own methods. The transcript's cards and the link in Global -> Radius go the same
way.

`pi.ports.forwards` version 2 loses people's three methods and Manage; `ForwardsOn` version 2 loses its `forwards`
parameter and gains the methods. Nothing stored changes.
- [merbanan/rtl_433](https://github.com/merbanan/rtl_433) [59](https://github.com/merbanan/rtl_433/commits): Add tests for the DBPSK demodulation and LaCrosse-TX63UIT

Generated signals with several bit rates, sample rates and carrier offsets, and
a good and a corrupted message for the decoder.
- [ccusage/ccusage](https://github.com/ccusage/ccusage) [58](https://github.com/ccusage/ccusage/commits): perf(claude): overlap Windows file checks for date-filtered reports (#2646)

Checking dates on the directory walker can leave every reader waiting
for Windows to scan each file. Run the probe in the existing readers
and keep the same session grouping and restored-record checks.

Refresh the cutoff for each job and limit the buffers each reader
retains. Check parity across 514 files, mixed sessions and large
records. Keep discovery serial for --single-thread and other platforms.

Co-authored-by: ryoppippi <1560508+ryoppippi@users.noreply.github.com>
- [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) [58](https://github.com/THU-MAIC/OpenMAIC/commits): fix(library): do not offer changes to a course another owner has (#2821)

## Summary

A library provider (`configurePersistenceHooks({ library })`) can add
courses of other owners to someone's list. My courses still offered to
rename, move and delete them, and opening one offered to edit it. The
server refuses all of that, so each of these ended in an error.

The Runtime already reports such a course with `owned: false`; the web
app dropped the field.

## Related Issues

Related to #2605

## Changes

- `listStages` keeps it, as the `isOwner: false` the workspace already
understands: the course opens read-only.
- The course's menu in My courses offers only to pin it. It can still be
put in another order, but not dropped into a folder. The classic home
leaves out rename, move and delete as well.
- Another owner's copy of the guide course no longer counts as this
owner's, which kept them from getting their own.
- Nothing changes for a course of one's own, so nothing changes without
a library provider.

## Type of Change

- [x] Bug fix (non-breaking change that fixes an issue)
- [ ] New feature (non-breaking change that adds functionality)
- [ ] Breaking change (fix or feature that would cause existing
functionality to change)
- [ ] Documentation update
- [ ] Refactoring (no functional changes)
- [ ] CI/CD or build changes

## Verification

### What you personally verified

- In Chromium with a library provider that adds two courses of other
owners: the menu offers pinning only, and the opened course says it is
read-only and cannot be switched to Edit.
- Without one: My courses, a course's menu and the home page are
identical to `main`, compared pixel by pixel.
- New unit tests for the list, the menu, dropping into a folder and the
guide course.
- Windows: the change adds no process, signal, path or permission code.

### Evidence

Screenshots were taken locally and handed to the maintainer.

- [ ] CI passes (`pnpm check && pnpm lint && npx tsc --noEmit`)
- [x] Manually verified locally (or against a real model for
prompt/orchestration changes)
- [ ] Full contextual screenshots / recordings attached in PR
description (if UI changes)
- [ ] All Codex / review threads replied to and resolved before
requesting maintainer review

## Checklist

- [x] My code follows the project's coding style
- [x] I have performed a self-review of my code
- [x] I have added/updated documentation as needed
- [x] My changes do not introduce new warnings

## Changelog entry

Fixed: courses of other owners that a library provider adds to My
courses no longer offer to be renamed, moved, deleted or edited, which
the server refused.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
- [jdx/mise](https://github.com/jdx/mise) [39](https://github.com/jdx/mise/commits): fix(dotfiles): do not replace a whole directory when applying one path in it (#17585)

<!-- entire-trail-link-start -->
https://entire.com/gh/jdx/mise/-/trails/8495/changes/2721
<!-- entire-trail-link-end -->

`mise dot apply <path>` can apply one path inside a directory that
`copy` deploys, and leaves the rest of that directory alone. With
`--force` it could still replace the whole directory, if an entry
applied first in the same run had turned the source from a directory
into a file:

```toml
[dotfiles]
"~/tree" = { source = "./tree", mode = "copy", depends = ["./tree"] }
"./tree" = { source = "./single-file", mode = "copy" }
```

`mise dot apply --force ./tree ~/tree/a` moved all of `~/tree` to the
backup folder and put a single file in its place, although only
`~/tree/a` was asked for. It is now an error, and `~/tree` stays as it
is:

```
[dotfiles]."~/tree/a": ./tree is no longer a directory; apply ~/tree as a whole
```

Applying `~/tree` itself, or everything, works as before.

This was reported in a review of #17567, which added paths to `mise dot
apply` and has not been released yet.

*AI-assisted — Tool: Claude Code; model: anthropic/claude-opus-5-6;
version: 2.1.355.*

🤖 Generated with [Claude Code](https://claude.com/claude-code)

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Medium Risk**
> Changes core dotfiles apply ordering, stale-link removal, and
pending-path tracking; mistakes could cause data loss or leave broken
symlinks, though behavior is heavily covered by new e2e tests.
> 
> **Overview**
> Fixes a bug where **`mise dot apply <path>`** with **`--force`** could
replace an entire destination tree when another entry in the same run
turned the directory **source** into a single file. Those applies now
fail with a explicit message to apply the whole target instead, and
existing siblings/links are left unchanged.
> 
> Planning and execution both enforce this: narrowed requests are
rejected when the source is not a directory or when an earlier request
in the same round would replace that source with a non-walking (file)
deploy. **`created_paths`** centralizes “what this round creates” and
skips **`create_if_missing`** entries that **`keeps_existing`** leaves
on disk, so dependency ordering does not treat them as overwriting a
directory source.
> 
> **Symlink-each** reconciliation is adjusted so stale links overlapping
**only** narrowed applies are held until that request runs (after the
source is re-checked), via extracted **`remove_reconciled_link`**. E2E
coverage adds scenarios for dependent/independent entries, aliases,
chained copies, absent sources, nested paths, and writing through staged
links.
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit
2e0fc6780e8d52f43dda43bf33a5b185d7e3e245. Bugbot is set up for automated
code reviews on this repo. Configure
[here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Targeted dotfiles applies now report a clear error if a source is no
longer a directory, including when another request in the same apply
would replace it with a file.
* This check applies whether entries are explicitly dependent or
independent. Failed applies leave existing destination siblings and
source contents unchanged.
* Targeted applies preserve existing symlink targets for entries
configured to create files only when missing.
* Entries that will leave an existing target untouched are no longer
treated as targets that an earlier apply round will create.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
- [anthropics/buffa](https://github.com/anthropics/buffa) [32](https://github.com/anthropics/buffa/commits): release: v0.10.0 (#950)

This sets the version of all nine crates to 0.10.0 and turns the changelog entries into the 0.10.0 release notes.

It is a breaking release. The notes open with what most users will notice, and which changes matter if you read untrusted input. Code generated by 0.9 or earlier must be regenerated, also if it still compiles, because several fixes are in generated code.

I wrote two entries here, because #786 and #787 had none. Pull requests without an entry change only tests, docs or CI, or fix a fault that was never released.

After the merge: start a dry run of `publish-crates.yml` on `main`, then sign and push `v0.10.0` on the merge commit. Push `historical-benchmark/v0.10.0` from the tag, and publish the BSR plugin.
- [public-apis/public-apis](https://github.com/public-apis/public-apis) [31](https://github.com/public-apis/public-apis/commits): Merge pull request #10685 from JeremJ/add-gainflow

Add Gainflow API
- [espressif/esp-idf](https://github.com/espressif/esp-idf) [25](https://github.com/espressif/esp-idf/commits): fix(wifi): touch mac register then disable clock to fix tx issue
- [Rockbox/rockbox](https://github.com/Rockbox/rockbox) [22](https://github.com/Rockbox/rockbox/commits): text_viewer: replace TV_PAGE_DOWN2 with TV_SCROLL_DOWN2. Patch 3 of 20.

TV_PAGE_DOWN2 doesn't exist.

Change-Id: Ia74f2ec55e9020816176c985d722ff82d7a704ca
- [ravindu644/Droidspaces-OSS](https://github.com/ravindu644/Droidspaces-OSS) [13](https://github.com/ravindu644/Droidspaces-OSS/commits): app: let Zygone Display be on in more than one container

The switch was greyed out while another installed container had it on,
so moving the screen from one container to another meant editing the
first one's config before the second could be touched. The install
wizard turned it off the same way in a recommended or imported config.

The backend no longer keeps the folder to one container, and Zygone
itself shows the first desktop that connects, so the app has nothing
left to guard. The check, its string and the two path constants it
needed are gone, and the docs say how the screen is shared.

Signed-off-by: ravindu644 <droidcasts@protonmail.com>
- [sigp/lighthouse](https://github.com/sigp/lighthouse) [10](https://github.com/sigp/lighthouse/commits): Add v9.0.0 to database schema version tables
- [Mentra-Community/MentraOS](https://github.com/Mentra-Community/MentraOS) [9](https://github.com/Mentra-Community/MentraOS/commits): Release: iPhone signing comes from Doppler, not from match (#4024)

The signed iOS jobs now load the distribution certificate and the App
Store and ad hoc profiles from the mentra-ios-signing Doppler project,
with a token that only the dev, staging and prod environments have. The
certificate goes into the job's own keychain, which the last step deletes.

The release jobs no longer clone the match repository or create profiles
while they run. Pull request builds don't change.

Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
GitOrigin-RevId: 39647bb9d8210f1138b4ed0221ab8cfeec4efa4e
- [LCAV/pyroomacoustics](https://github.com/LCAV/pyroomacoustics) [8](https://github.com/LCAV/pyroomacoustics/commits): Fix TOPS mixing up the frequencies in the rank test (#536)
- [kirmisaki/FrameFilm](https://github.com/kirmisaki/FrameFilm) [7](https://github.com/kirmisaki/FrameFilm/commits): fix: 修复正式版日志级别低于INFO时目录切换调用被裁剪的问题
- [anthropics/claude-code](https://github.com/anthropics/claude-code) [6](https://github.com/anthropics/claude-code/commits): chore: Update mods/
- [babysor/UniversalThroat](https://github.com/babysor/UniversalThroat) [6](https://github.com/babysor/UniversalThroat/commits): docs: point hero banner and watch-film links to Universal-Throat-Atlas-Web.mp4 on GCS
- [meta/muse-gadget-sdk](https://github.com/meta/muse-gadget-sdk) [6](https://github.com/meta/muse-gadget-sdk/commits): esp32: Traditional Chinese captions in Noto Sans TC (#952)

* esp32: CONFIG_MUSE_CJK_FONT_NOTO_TC, Traditional Chinese captions in Noto Sans TC
- [antirez/ds4](https://github.com/antirez/ds4) [5](https://github.com/antirez/ds4/commits): Keep ds4-agent compaction thinking out of the summary and its budget

Mistral can emit a thinking block even when asked to summarize directly. Let it reason in spare context, closing the block before it can consume space reserved for the summary. Only publish and retain the visible summary.

Allow an empty thinking block on a full Mistral session, recognize each model's tool marker and reject empty summaries. Test long and repeated thinking blocks and literal tag text.
- [fluidd-core/fluidd](https://github.com/fluidd-core/fluidd) [5](https://github.com/fluidd-core/fluidd/commits): refactor: move file search out of the table (#2134)

Signed-off-by: Pedro Lamas <pedrolamas@gmail.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
- [GameTec-live/ChameleonUltraGUI](https://github.com/GameTec-live/ChameleonUltraGUI) [5](https://github.com/GameTec-live/ChameleonUltraGUI/commits): feat: let plugins set or decline a T55xx password (#1165)

* feat: let plugins set or decline a T55xx password

* fix: accept nil T55xx write options, clarify the docs example

* refactor: a given newKey sets the T55xx password, drop setPassword
- [openclaw/imsg](https://github.com/openclaw/imsg) [5](https://github.com/openclaw/imsg/commits): refactor: remove the duplicate mutation stamp explanation (#532)
- [ophub/amlogic-s9xxx-armbian](https://github.com/ophub/amlogic-s9xxx-armbian) [5](https://github.com/ophub/amlogic-s9xxx-armbian/commits): Adjust the method for checking the modules directory
- [SCons/scons](https://github.com/SCons/scons) [5](https://github.com/SCons/scons/commits): Merge pull request #4998 from McDingleBob/docs/ninja-noclean

Document NoClean when cleaning Ninja builds
- [alibaba/open-code-review](https://github.com/alibaba/open-code-review) [4](https://github.com/alibaba/open-code-review/commits): fix(session): avoid resolving findings during running reviews (#2430)
- [cherry-embedded/CherryUSB](https://github.com/cherry-embedded/CherryUSB) [4](https://github.com/cherry-embedded/CherryUSB/commits): docs: release v1.7.0

Signed-off-by: sakumisu <1203593632@qq.com>
- [espressif/esp-dl](https://github.com/espressif/esp-dl) [4](https://github.com/espressif/esp-dl/commits): Merge branch 'refactor/reduce-norm' into 'master'

refactor(dl/reduce,norm): unify 1-arg self-contained PIE and C kernels for...

See merge request ai/esp-dl!377
- [so-fancy/diff-so-fancy](https://github.com/so-fancy/diff-so-fancy) [4](https://github.com/so-fancy/diff-so-fancy/commits): Add (#564) to quoted file name test names
- [spelabs-ai/tstt](https://github.com/spelabs-ai/tstt) [4](https://github.com/spelabs-ai/tstt/commits): Merge pull request #17 from spelabs-ai/fix/release-ci

tests: pass where Accelerate differs, and under GCC 13 ASan
- [TactilityProject/Tactility](https://github.com/TactilityProject/Tactility) [4](https://github.com/TactilityProject/Tactility/commits): App lifetime fixes, app-built windows, and safer file and app updates (#879)
- [verl-project/verl](https://github.com/verl-project/verl) [4](https://github.com/verl-project/verl/commits): [veomni, doc] feat: add a Qwen4-35B-A3B GRPO example with the VeOmni backend on Ascend A3 (#9520)

### What does this PR do?

Add a [Qwen4-35B-A3B GRPO
launcher](https://github.com/JeffDamon/verl/blob/dcbdb975a4da72533e899a61cc3a13831c7ced87/examples/ascend_extras/grpo_trainer/run_qwen4_35b_veomni.sh)
and [quick
start](https://github.com/JeffDamon/verl/blob/dcbdb975a4da72533e899a61cc3a13831c7ced87/examples/grpo_trainer/README.md#qwen4-35b-a3b-on-ascend-a3)
for the VeOmni backend on Ascend A3. [VeOmni
#1616](https://github.com/ByteDance-Seed/VeOmni/pull/1616) provides the
model support. [verl
#9338](https://github.com/verl-project/verl/pull/9338) covers the
separate FSDP-Turbo backend.

### Checklist Before Starting

- [x] Checked [open Qwen4
PRs](https://github.com/verl-project/verl/pulls?q=is%3Apr+is%3Aopen+Qwen4)
for an existing VeOmni example.
- [x] Verified the title with the repository checker.

### Test

- `bash -n "$script"` and `bash "$script" --cfg job` passed on [verl
0cdfe250](https://github.com/verl-project/verl/commit/0cdfe250d1318722924b2d517f823770f4296776)
with [VeOmni
6534aae3](https://github.com/ByteDance-Seed/VeOmni/commit/6534aae35e474e5379877a2ec7b637bbabcd3892).
All 1,000 default configuration fields matched the previous launcher.
Meta initialization verified the FP32 output head and 128 frozen PLE
tables.
- The [original A3
run](https://github.com/ByteDance-Seed/VeOmni/pull/1616) on verl
`eb5e6920` and VeOmni `7780f636` kept
`training/rollout_logprobs_diff_mean` below 0.01 for all ten steps (peak
0.009531) with zero actor mismatches. The new revision was checked
without starting a distributed run.

### API and Usage Example

Set `MODEL_PATH`, `TRAIN_FILE` and `TEST_FILE` as shown in the guide.
Enable `TRUST_REMOTE_CODE` only for reviewed checkpoints.

```bash
script=examples/ascend_extras/grpo_trainer/run_qwen4_35b_veomni.sh
bash "$script" --cfg job
bash "$script"
```

### Design & Code Changes

The launcher groups the settings by component. It uses one node with 16
logical NPUs, R3, frozen BF16 PLE tables and four TP4 vLLM replicas.
Each step samples five responses for each of 16 prompts. Only the
launcher and GRPO README change.

### Checklist Before Submitting

- [x] Read the [contribution
guide](https://github.com/verl-project/verl/blob/main/CONTRIBUTING.md)
and updated the example documentation.
- [x] Ran `pre-commit run --files "$script"
examples/grpo_trainer/README.md`. The license and test layout checks
failed on Windows and passed separately on Linux. All other applicable
hooks passed.
- [ ] No new CI job. The distributed example needs 16 Ascend devices and
external model and dataset files.
- [ ] CI channel notification pending. The recipe submodule is
unchanged.

Prepared with assistance from OpenAI Codex.

---------

Co-authored-by: JeffDamon <332810888+JeffDamon@users.noreply.github.com>
- [Arksine/moonraker](https://github.com/Arksine/moonraker) [3](https://github.com/Arksine/moonraker/commits): application: bypass cors check for all file requests

Rely on authentication to prevent unauthorized users from downloading
files.

Signed-off-by:  Eric Callahan <arksine.code@gmail.com>
- [dtolnay/cargo-expand](https://github.com/dtolnay/cargo-expand) [3](https://github.com/dtolnay/cargo-expand/commits): Release 1.0.131
- [Y2Z/monolith](https://github.com/Y2Z/monolith) [3](https://github.com/Y2Z/monolith/commits): update to dataurl 0.4.0 and drop base64 dependency
- [databendlabs/openraft](https://github.com/databendlabs/openraft) [2](https://github.com/databendlabs/openraft/commits): change: openraft: store the entry timestamp in `Entry`

# Summary

Each log entry holds its timestamp in a new field, `Entry::timestamp`,
of the config's timestamp type, instead of in its payload. A config
enables timestamps by setting `RaftTypeConfig::Timestamp` alone: the
default `EntryPayload` works with every timestamp type.

# Details

- `Entry` takes the timestamp type as a new last type parameter,
  `Entry<CLID, P, T = NoTimestamp>`, and declares `timestamp` after
  `payload`, so serde derives write and read it last. `EntryOf<C>`
  passes `TimestampOf<C>`.
- `P` need not implement `RaftPayload`, except for the methods that
  build or inspect a payload, so an `Entry` can hold another value,
  such as a membership, with a log ID and a timestamp.
- `Timestamped` is removed, with the `C::Payload: Timestamped` bounds
  of `UnstartedRaft::with_timestamp_source()`. Both are new in 0.10.3,
  which is not released. So is `AsRef<Entry>` for `Entry`, which
  nothing used.
- The engine's `Stamper`, which wrote timestamps into entries, becomes
  `LogClock`, which returns them: the leader sets `entry.timestamp`
  itself. `LogClock` keeps `last`, the greatest timestamp in the log,
  so that `now()` does not go back across batches, leaders and
  restarts.
- serde skips `timestamp` for `NoTimestamp` and reads a record without
  it as the default, through `#[serde(default, skip_serializing_if)]`.
  With `NoTimestamp` the serialized form is that of 0.10.2 in every
  format, which the golden tests check. Only the last position keeps
  every format readable: before the payload, `rmp_serde::to_vec` reads
  the payload as the timestamp.
- `Entry` displays its timestamp after the log ID, as `log_id@time`,
  only when it is not the default, so logs without timestamps do not
  change.

Upgrade tip: a struct literal of `Entry` adds
`timestamp: Default::default()`, and a pattern adds `..`.
`Entry<CLID, P>` still names the entry of a config without timestamps.
Replace `entry.as_ref()` with `&entry`.

Fixes: #2870
- [espressif/esp-adf](https://github.com/espressif/esp-adf) [2](https://github.com/espressif/esp-adf/commits): Merge branch 'feature/upgrade_bmgr_1_0_0_beta1' into 'master'

feat(esp-adf): Update esp_board_manager to 1.0.0-beta2

See merge request adf/esp-adf-internal!1663
- [fr-ser/grafana-sqlite-datasource](https://github.com/fr-ser/grafana-sqlite-datasource) [2](https://github.com/fr-ser/grafana-sqlite-datasource/commits): docs: record how old Grafana versions pick a plugin version (#201)
- [Huanshere/VideoLingo](https://github.com/Huanshere/VideoLingo) [2](https://github.com/Huanshere/VideoLingo/commits): Merge pull request #659 from farisbasha/fix-remerged-source-alignment

fix: keep remerged translations next to their source lines
- [pqrs-org/osx-event-observer-examples](https://github.com/pqrs-org/osx-event-observer-examples) [2](https://github.com/pqrs-org/osx-event-observer-examples/commits): Update vendor
- [pqrs-org/osx-hid-inspector](https://github.com/pqrs-org/osx-hid-inspector) [2](https://github.com/pqrs-org/osx-hid-inspector/commits): Update vendor
- [scinfu/SwiftSoup](https://github.com/scinfu/SwiftSoup) [2](https://github.com/scinfu/SwiftSoup/commits): Match attribute values with uppercase letters outside ASCII (#529)

Lowercase non-ASCII attribute values with Unicode String.lowercased() in both attribute value indexes and Evaluator.AttributeKeyPair while keeping the ASCII fast path, so [attr=value], [attr!=value], and getElementsByAttributeValue match uppercase letters outside ASCII.
- [awesomedata/awesome-public-datasets](https://github.com/awesomedata/awesome-public-datasets) [1](https://github.com/awesomedata/awesome-public-datasets/commits): Update README sha: 184f0acb98183567de6aacb094a04a917fb1c608
- [FoloToy/ai-passport](https://github.com/FoloToy/ai-passport) [1](https://github.com/FoloToy/ai-passport/commits): docs(readme): route English readers to setup and playable examples (#163)
- [JADE-Jerry/jcalendar](https://github.com/JADE-Jerry/jcalendar) [1](https://github.com/JADE-Jerry/jcalendar/commits): 2.0.0
- [KOP-XIAO/QuantumultX](https://github.com/KOP-XIAO/QuantumultX) [1](https://github.com/KOP-XIAO/QuantumultX/commits): Improve filter and rewrite imports and preserve valid rules in partial configurations
- [moonlight-stream/moonlight-android](https://github.com/moonlight-stream/moonlight-android) [1](https://github.com/moonlight-stream/moonlight-android/commits): Switch to mini-sps-patcher for H.264 SPS patching
- [nkanaev/yarr](https://github.com/nkanaev/yarr) [1](https://github.com/nkanaev/yarr/commits): chore: update changelog
- [openclaw/gogcli](https://github.com/openclaw/gogcli) [1](https://github.com/openclaw/gogcli/commits): fix: pin release workflow to verified source checkout (#1450)
- [pvvx/ATC_MiThermometer](https://github.com/pvvx/ATC_MiThermometer) [1](https://github.com/pvvx/ATC_MiThermometer/commits): utils/ble_ota.py: wait for reboot after OTA end marker and document --stock pairing

- After the Telink OTA end marker, keep the connection open until the device
  disconnects by itself (up to 20 s), with a 0.5 s settle before the pre-end
  status read for write-without-response transfers.
- On Mi activation timeout, explain the MJWSD05MMC button-pairing window and
  competing BLE centrals instead of printing an empty TimeoutError.
- README: document the MJWSD05MMC pairing window, activating Mi Home-bound
  units in place (no unbind needed beforehand; do not re-pair afterwards),
  and matching (en)/(ch) images BTE_v59.bin / BTH_v59.bin.
- [qmk/qmk_firmware](https://github.com/qmk/qmk_firmware) [1](https://github.com/qmk/qmk_firmware/commits): Update CI matrix to remove deprecated OS versions (#26653)
- [react/yoga](https://github.com/react/yoga) [1](https://github.com/react/yoga/commits): Count children of display: contents in a flex item’s automatic minimum size (#2237)

Walk through contents wrappers with the enclosing flex direction and gap. Retain the parent and index so shared nodes can be cloned before measuring their descendants.

Signed-off-by: shreyam1008 <shreyam1008@gmail.com>
- [sushi-labs/sushiswap](https://github.com/sushi-labs/sushiswap) [1](https://github.com/sushi-labs/sushiswap/commits): fix(web): limit RPC proxy to configured networks (#2364)
- [wasmi-labs/wasmi](https://github.com/wasmi-labs/wasmi) [1](https://github.com/wasmi-labs/wasmi/commits): Pass the index type's maximum to `ResourceLimiter::{memory,table}_growing` (#2197)

* pass the index type's maximum to the ResourceLimiter

* document the maximum passed to the ResourceLimiter

* add changelog entry for the index type maximum

* add 2 new tests

* add PR link to changelog entry

* reuse MemoryType::maximum_byte_size for the ResourceLimiter maximum

* move the table maximum for the ResourceLimiter to TableType

* add tests for 64-bit and 1-byte page index type maximums

* note Wasmtime mirroring in changelog entry

* deduplicate the memory maximum passed to the ResourceLimiter

* describe the memory maximum as an upper bound given by the index type

* fix ResourceLimiter docs claiming 64KiB pages

* deduplicate the index type maximum tests

* remove the ignore reason from memory64 test gates

* fix stale MaximumSizeOverflow deprecation notes

* test that a maximum exceeding usize is reported as None