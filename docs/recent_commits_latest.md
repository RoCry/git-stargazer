# Recent Activity in Starred Repositories
_143 active repos with 4981 new commits_

## [3d-printing](https://github.com/topics/3d-printing)
- [fluidd-core/fluidd](https://github.com/fluidd-core/fluidd) [3](https://github.com/fluidd-core/fluidd/commits): fix: use the right bed mesh confirm messages (#2163)

Assisted-by: Claude:claude-opus-5-6
Signed-off-by: Iain <iain1970@protonmail.com>
- [Donkie/Spoolman](https://github.com/Donkie/Spoolman) [1](https://github.com/Donkie/Spoolman/commits): chore: update sponsors image

## [ai](https://github.com/topics/ai)
- [openclaw/openclaw](https://github.com/openclaw/openclaw) [732](https://github.com/openclaw/openclaw/commits): fix: use the channel's default bot for group tool limits (#238835)

A chat app's default bot can have its own name. If a group chat has no saved
bot, or its saved bot was removed or switched off, web chat now follows the
limits of that default bot instead of a bot called "default". A default bot that
is switched off or no longer set up is skipped, and then the limits of
"default" apply as before.

Co-authored-by: obviyus <22031114+obviyus@users.noreply.github.com>
- [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) [423](https://github.com/NousResearch/hermes-agent/commits): fix(market): resolve plugins on Add from the catalog setup reads

Add and Update look up every plugin in the live catalog only, and look
all of them up again after an early refresh. That refresh is skipped
for a minute after a failed download or a newly saved copy.

Validation judges plugins by this checkout's catalog and downloads
nothing, so an agent can be admitted together with its plugin.
- [unslothai/unsloth](https://github.com/unslothai/unsloth) [279](https://github.com/unslothai/unsloth/commits): Studio: Qwen4 on 8 GB NVIDIA cards gets 65,536 tokens of context instead of 32,768, at the same speed (#29622)

Qwen4-35B-A3B on an 8 GB RTX 30, 40 or 50 card now starts with 65,536
tokens of context instead of 32,768, on native Linux and on Windows.
Writing stays as fast as before, and so does reading prompts.

Studio stopped at 32,768 because it wants 75% of the experts on the card
before it gives a longer context. An 8 GB card can never hold that much
of Qwen4, so the context was always the shortest one.

Now the chat memory starts small and grows when a chat needs it. Until
then its video memory holds experts. 12 and 16 GB cards, and one launch
of 8 GB cards (UD-Q4_K_XL on RTX 40 and 50 with 64 GB of RAM, 131,072
tokens), already work this way.

**From how much free video memory**, on a card of 8 GB in total: more
than 7,168 MiB on Linux and about 6,000 MiB on Windows, as nvidia-smi
reports it. With less the context stays at 32,768. UD-IQ3_XXS stays too.

| | drafter | kept free by the planner |
|---|---|---|
| Linux, UD-IQ2_S from about 7,500 MiB free, UD-IQ2_M with somewhat more
| MTP, as before | 1,104 MiB (1,024 before) |
| Linux, UD-IQ2_S, UD-IQ2_M and UD-Q3_K_XL without a drafter | none, as
before | 704 MiB (512 before) |
| Linux, UD-Q4_K_XL | none, as before | 864 MiB, as before |
| Windows, all four files | none, as before | 1,280 MiB and what CUDA
counts too much; 1,024 MiB on an empty card |

The number of chats, the 8-bit K/V cache and the micro-batch stay the
same. In a computer with two cards this also applies when one of them is
chosen in the settings, and the reserve on Windows is then read from
that card.

## Measured

Linux: speed against the launch from before, with the same words in
every reply. Two starts of each launch in turned order. "12 chats" are
real texts of 300 to 28,000 tokens.

| | short texts | after 8K | after 30K | 12 chats | reading prompts |
|---|---|---|---|---|---|
| RTX 3070, PCIe 3, UD-IQ2_S with drafter | 1.02x (102 tokens/s) | 1.02x
| 0.97x | 0.99x | 0.97x to 1.00x |
| RTX 5060, UD-IQ2_S with drafter | 1.01x (127 tokens/s) | 1.00x | 0.99x
| 1.00x | 1.00x |
| RTX 3070, UD-Q4_K_XL | 1.03x (57 tokens/s) | 1.01x | 1.01x | 1.00x |
0.98x to 0.99x |
| RTX 3070, UD-IQ2_S without drafter, 7,300 MiB free | 1.01x (97
tokens/s) | 1.00x | 0.98x | 1.00x | 1.25x to 1.26x |

After 40,000 and 58,000 tokens the new launch writes as fast as a launch
that keeps all of its chat memory on the card (0.99x to 1.01x).

Lowest free video memory, read every millisecond, with the context
filled to 64,000 tokens, in three orders of work (a long prompt first
and a picture at the end, a picture near the start, 12 chats of up to
44,000 tokens). No request failed.

| Linux | before | now |
|---|---|---|
| RTX 3070, UD-IQ2_S with drafter | 315, 377 and 409 MiB | 321, 357 and
361 MiB |
| RTX 5060, UD-IQ2_S with drafter | 306, 380 and 404 MiB | 304, 328 and
330 MiB |
| RTX 3070, UD-Q4_K_XL | 471, 483 and 501 MiB | 355, 421 and 443 MiB |
| RTX 3070, UD-IQ2_S, 7,300 MiB free | 127, 129 and 131 MiB | 263, 287
and 287 MiB |

The last line was a fault of the old launch: only about 130 MiB stayed
free beside a desktop. The new launch keeps more free there.

**Windows 11** (an RTX 5090 that plays an RTX 5060, launches planned by
Studio on that PC). Free memory is what nvidia-smi reports:

| | free at the start | writing | reading prompts | lowest free, context
full |
|---|---|---|---|---|
| UD-IQ2_S | 7,300 MiB | 1.00x to 1.07x | 1.11x to 1.30x | 696 MiB (714
before) |
| UD-Q4_K_XL | 7,300 MiB | 1.04x | 0.97x to 0.98x | 580 MiB (670 before)
|
| UD-IQ2_S, larger reserve | 6,600 MiB | 0.97x | 1.09x to 1.14x | 634
MiB (12 before) |
| UD-IQ2_S | 6,300 MiB | 1.03x | 0.96x to 0.99x | 627 MiB (637 before) |
| UD-Q4_K_XL | 6,300 MiB | 1.10x | 0.98x and more | 575 MiB (679 before)
|
| UD-IQ2_S | 5,800 MiB | 1.05x | 1.00x and more | 628 MiB (634 before) |

The mean of eight kinds of text, and the same words in every reply.

On Windows CUDA counts the memory of other programs as free. Studio adds
that to the reserve, but only from 512 MiB on. Just below that step the
old launch left 12 MiB of the card. The new launch always adds it, and
256 MiB more. That costs 3% of the writing speed there, and with the
same reserve the old launch would be 2% slower than the new one.

## Who keeps the launch from before

- Settings by hand: another context, two chats, another K/V type,
micro-batch or drafter, any argument and any `LLAMA_*` variable.
Studio's own values, typed in the settings (65,536 tokens, one chat,
8-bit K/V, micro-batch 1,024), get Studio's launch. So 65,536 tokens
typed without a K/V type now run with 8-bit K/V. Before, that took
16-bit K/V and lost the drafter of the small files.
- A second start after a failed one, and restarts after the card ran out
of memory: 32,768 tokens and nothing lent, as before.
- RTX 20 cards, AMD cards, Vulkan, WSL2, a model split over two cards,
slower links than PCIe 3 x16 or PCIe 4 x8, and larger cards that other
programs fill up to 8 GB.
- A few corners around the drafter, for example Windows with more than
about 8,000 MiB free (UD-IQ2_S), where Studio adds the drafter: not
timed there.
- Windows when CUDA's free memory cannot be read, or not clearly for the
chosen card: 32,768 tokens.
- Builds of llama.cpp without the parts this needs.

`UNSLOTH_QWEN4_8GB_LONG_CONTEXT=off` keeps 32,768 tokens.

## Not measured

- RTX 40 cards. They get the longer context too: the same launch works
on RTX 30 and RTX 50, and their link (PCIe 4 x8) is as fast as the one
of the RTX 3070 used here (PCIe 3 x16).
- A real 8 GB card under Windows.
- The other files: UD-IQ2_M and UD-Q3_K_XL lie between the two that were
timed, UD-IQ1_M and UD-IQ2_XXS are smaller.
- RTX 20 and AMD cards, which keep 32,768 tokens.

## Tests

`test_qwen4_8gb_64k_context.py` plans the launches above on both
systems, every kind of setting by hand, neighbour cards, two cards with
either one chosen, a missing CUDA reading, a failed first start and two
restarts after a memory crash. In the stored table of 2,122 launches ten
change, all Qwen4 on 8 GB cards. CI runs of this commit: 15,436 tests
passed on Ubuntu and 3,959 on Windows, none failed.

Part of #28094

UI evidence skipped (ui_impact MAYBE, head `0a9eb2af2ee7`): No frontend
file changes: only the automatic context number differs, and only on a
real 8 GB NVIDIA card with Qwen4, which this host cannot render
- [BasedHardware/omi](https://github.com/BasedHardware/omi) [212](https://github.com/BasedHardware/omi/commits): fix(android): back off 24h on any upload 409 and clear kept-on-device job handles (#31889)

Follow-up to PR-7 (`#31529`, `SCA-11601` / `SCA-7843`), preserving
`#31529`'s strict `stored` + matching SHA-256 deletion rule unchanged
(never loosening `covered` or `silence_proved`).

### What changed (6 files, +62/-21)
1. **Android background batch uploader
(`AndroidBackgroundBatchUploadWorker.kt`,
`NativeBatchUploadState.kt`):**
- Backs off 24 hours after **any** HTTP `409` on upload (previously only
`record_capture_conflict` backed off, leaving other 409s retrying hot).
- Clears the job handle when polling returns `kept_on_device` instead of
continuing to poll indefinitely (`keepOnDevice`).
   - Keeps `android_bg_batch_journal_enabled` strictly OFF.
2. **Tests & docs (`NativeBatchDispositionTest.kt`,
`wal_transcript_only_release_test.dart`, `CUSTODY.md`,
`sync-and-recovery.md`):**
- Adds unknown-disposition test coverage through Dart reconciliation and
unit coverage for generic 409 backoff + polled `kept_on_device` handle
drop.

### Product invariants affected
- `INV-CAP-1` — Audio capture custody remains fail-closed: local
recordings stay on disk until the server returns
`audio_disposition=stored` with a matching SHA-256; generic 409
responses back off 24h without deleting audio, and `kept_on_device` poll
results clear the job handle while retaining the file on device.

### Verification
- `flutter test` across 10 WAL/sync files (Flutter 3.44.5): **433
passed, 0 failed**
- Standalone Kotlin JVM unit tests over production sources
(`NativeBatchDispositionTest`, `NativeBatchUploadStateTest`,
`AndroidBackgroundBatchJournalTest`): **21 passed, 0 failed** (CI runs
full `:app:testDevDebugUnitTest`)
- Python sync/custody unit tests (`test_audio_disposition`,
`test_record_wal_handoff`, `test_sync_go_batch_status`,
`test_sync_capture_time_skew`, `test_sync_future_early_parity`): **220
passed, 0 failed**
- `make preflight`: **20 checks passed**; `git diff --check`: clean

UI-Evidence: none -- background Android batch upload worker logic only
- [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code) [108](https://github.com/QwenLM/qwen-code/commits): test(managed-agent): isolate crash proxy traffic and delegation MySQL database (#23785)
- [t8y2/dbx](https://github.com/t8y2/dbx) [64](https://github.com/t8y2/dbx/commits): fix(sqlite): preserve generated columns in metadata and writes
- [kortix-ai/CompanyOS](https://github.com/kortix-ai/CompanyOS) [32](https://github.com/kortix-ai/CompanyOS/commits): fix(cli): keep session connector calls in their workspace (KRTX-6424) (#15431)

## Demo video

No demo video: code-only change.

## Quick verification

Outcome: session connector calls keep their injected workspace when run
inside another linked checkout. Explicit separately authenticated hosts
still work; explicit workspace mismatches stop before making a connector
request. KRTX-6424.

- Run the black-box CLI test against its synthetic HTTP server: plain,
Git-linked and legacy-linked directories use the same session token and
workspace, including with an ambient workspace alias.
- No server permission, connector grant, token grant or production
configuration changes. Rollback: revert this commit.
- Self-review: 1 items found and fixed (session detection uses the
supported environment interface). Checks A–H complete; ponytail: full ·
review: Lean already. Ship. · markers: 0.

<details><summary>Commands and actual results</summary>

```text
bun test --timeout 15000 apps/cli/src/__tests__/connectors-workspace-pin.blackbox.test.ts
1 pass; 0 fail; 33 expect() calls
Red run without fix: 0 pass; 1 fail; expected session-workspace path, received ambient-alias path.

cd apps/cli && bash scripts/test.sh src/__tests__/connector-gateway-context.test.ts src/__tests__/connector-gateway-pin.test.ts src/__tests__/connector-policy-sets.test.ts src/__tests__/connector-call-denial.test.ts src/__tests__/connectors-parity.test.ts src/__tests__/host-account-context.test.ts src/__tests__/connector-call-input.test.ts src/__tests__/connectors-agents.test.ts src/__tests__/connectors-connect.test.ts src/__tests__/connectors-revoke.blackbox.test.ts
150 pass; 0 fail; 571 expect() calls

cd apps/cli && bash scripts/test.sh
3665 pass; 0 fail; 16362 expect() calls; 284 files

cd apps/cli && bash scripts/test.sh src/__tests__/sandbox-auth.test.ts
28 pass; 0 fail; 55 expect() calls

pnpm --filter @kortix/cli typecheck
exit 0

node apps/cli/scripts/sdk-boundary.mjs
CLI SDK boundary: 0 violations.

.agents/skills/learnings/scripts/index.sh --check
git diff --check
exit 0

curl -sf http://localhost:13008/v1/health
{"status":"ok","version":"dev"} (selected fields)
```

Merged current dev into the existing branch at d056a65805; the conflict
is resolved. Feedback: 1 addressed · 0 answered without a change. Re-ran
self-review A–H and ponytail-review on the resulting diff; no new
findings.

ESLint attempted on both changed TypeScript files: unavailable because
the CLI/root has no eslint.config file (ESLint exits 2). No lint pass
claimed.

`pnpm worktree start krtx-6424` now runs the local API; its health
endpoint answers successfully. The connector routing behavior was
exercised through actual CLI subprocesses and a synthetic HTTP server;
no deployed foreign workspace was contacted.

suna-skills: worktree, testing, learnings, contributing (attachments
reference), create-pr. No UI or SDK change.
</details>

<!-- codesmith:footer -->
---
<a
href="https://dashboardbackend.blacksmith.sh/track/run-proof?expires=1801421784&installation_model_id=434224&pr_number=15431&ref=codesmith_pr_footer&repository=kortix-ai%2FCompanyOS&return_to=https%3A%2F%2Fgithub.com%2Fkortix-ai%2FCompanyOS%2Fpull%2F15431&variant=show_it_working&signature=1fff0c5fbab48b0f50c59bd88b8b114df203f70c57aee4b71a56c1d44ea4689b"><picture><source
media="(prefers-color-scheme: dark)"
srcset="https://pr-comments-assets.blacksmith.sh/codesmith/proof-show-it-working-v2-dark.svg"><source
media="(prefers-color-scheme: light)"
srcset="https://pr-comments-assets.blacksmith.sh/codesmith/proof-show-it-working-v2-light.svg"><img
alt="Show it working"
src="https://pr-comments-assets.blacksmith.sh/codesmith/proof-show-it-working-v2-dark-3x.png"
width="140" height="28"></picture></a>
<sup><a
href="https://app.blacksmith.sh/kortix-ai/codesmith/CompanyOS/pr/15431?autoLogin=true&ref=codesmith_pr_footer">Open
in [code]smith</a> · Need help on this PR? Tag
<code>@codesmith-bot</code> with what you need.</sup>

<!-- codesmith:autofix:disabled -->
<!-- /codesmith:footer -->

Co-authored-by: Kortix Agent <292857086+agent-kortix@users.noreply.github.com>
- [openai/openai-agents-python](https://github.com/openai/openai-agents-python) [9](https://github.com/openai/openai-agents-python/commits): fix: preserve existing snapshots when fresh sandbox runs fail (#7184)

* fix: preserve existing snapshots when fresh sandbox runs fail

* fix: preserve live edits across shared sandbox handoffs
- [pykeio/ort](https://github.com/pykeio/ort) [4](https://github.com/pykeio/ort/commits): ci: expand coverage (#688)
- [lutzroeder/netron](https://github.com/lutzroeder/netron) [2](https://github.com/lutzroeder/netron/commits): Add GGUF support (#1209)
- [docling-project/docling](https://github.com/docling-project/docling) [1](https://github.com/docling-project/docling/commits): fix(latex): drop the repeated page rows of longtable (#6193)

* fix(latex): drop the repeated page rows of longtable

A longtable starts with the heads and feet to repeat at its page breaks. All of them became data rows, such as "Continued on next page", and the captions of both heads were kept. Keep the first head and the last foot, as LaTeX prints on one page, and put the foot after the body. A section marker now also ends a row.

Signed-off-by: gogul098 <171481603+gogul098@users.noreply.github.com>

* Update docstring for _table_sections method

Clarify docstring to specify grouping of table nodes.

Co-authored-by: Copilot Autofix powered by AI <175728472+Copilot@users.noreply.github.com>
Signed-off-by: Gogulakrishnan  <kgogul38@gmail.com>

* DCO Remediation Commit for Gogulakrishnan <kgogul38@gmail.com>

I, Gogulakrishnan <kgogul38@gmail.com>, hereby add my Signed-off-by to this commit: e5c739d683d678239f61de2f7819f22cfd8ebd57

Signed-off-by: Gogulakrishnan <kgogul38@gmail.com>

---------

Signed-off-by: gogul098 <171481603+gogul098@users.noreply.github.com>
Signed-off-by: Gogulakrishnan  <kgogul38@gmail.com>
Signed-off-by: Peter Staar <taa@zurich.ibm.com>
Signed-off-by: Gogulakrishnan <kgogul38@gmail.com>
Co-authored-by: gogul098 <171481603+gogul098@users.noreply.github.com>
Co-authored-by: Copilot Autofix powered by AI <175728472+Copilot@users.noreply.github.com>
Co-authored-by: Peter Staar <taa@zurich.ibm.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

## [ai-agents](https://github.com/topics/ai-agents)
- [stablyai/orca](https://github.com/stablyai/orca) [1098](https://github.com/stablyai/orca/commits): fix(automations): don't run a prompt twice when a retry follows a failed start (#102689)

* fix(automations): take back a failed start's queued prompt before its retry

A bot automation run whose start failed could leave its prompt in the chat's
queue. Each retry sends the prompt again under its own id, so the left copy
could run the same work a second time. A retry now withdraws the copies its
own occurrence's failed starts left queued before it sends.

Refs #102632

* fix(automations): withdraw a failed start's prompt only once its retry is in a chat
- [yetone/magpie](https://github.com/yetone/magpie) [121](https://github.com/yetone/magpie/commits): gateway: what the heap held before long requests is read before they are

Memory is handed back 3 s after the last of a burst of long requests, when the
heap has grown by 32 MB (settleWorth) since before they came. "Before" was
read once the first of them had been read whole (longRead). Of requests that
come together the others are half read by then, so what they took was counted
as there before, and with three requests of 4 MB the growth came out under
32 MB: nothing was handed back while they were answered.

It is read before the body now (longComes), for a request that says 1 MB or
more, doesn't say its length, or is compressed. Not while a look is to come:
then others came before. Reading the heap takes 0.2 us and allocates 80 bytes;
a request that says it is short reads nothing.

Three such requests then grow it by about 30 MB, right at the bar: in one run
of two nothing was handed back still. The bar is 16 MB now. One request alone
takes about 10 and stays under it: handing that back would spend the minute
others may need. Giving back at a heap this small takes about 5 ms of CPU, and
it still happens once a minute, twice when requests were still held.

Measured on an M4 Pro: made-up conversations of 4.1 MB in Codex's format, sent
at once, the first word after 9 s and the end 9 s later; what the main process
holds 15 s in, v0.1.8247's code and this one in turns:

  three at once, the app's GOGC of 25, 4 pairs
    before  47 46 60 63 MB    now  33 34 34 33 MB
  three at once, serve (GOGC unset), 2 pairs
    before  77 77 MB          now  36 35 MB
  two at once, GOGC 25, 3 pairs
    before  52 51 51 MB       now  31 31 31 MB
  five at once, GOGC 25, 3 pairs
    before  36 39 36 MB       now  35 36 39 MB
  three in the Messages format for a Chat provider, GOGC 25, 3 pairs
    before  34 33 33 MB       now  32 34 33 MB

Before, memory was handed back while the requests were there in none of the
nine runs with two or three in Codex's format; now twice in each. With five,
the old code missed the first of its two in one run of three. The highest
footprint is the same (51 to 53 MB with two, 62 to 64 with three, 77 to 78 in
serve). CPU time overlaps, 0.21 to 0.33 s a run, but there is a cost: 2.5 to
5% more instructions (two 1923 M to 1990 M, three 2697 M to 2764 M, serve
2145 M to 2252 M, middle values).

Tests: TestLongRequestsSettleTheirOwnBodies wants nothing handed back after
one request that took 10 MB and memory handed back once after three, with
their length said, not said, and compressed, and the heap counted from what it
held before them; it is red on v0.1.8247's code in all three.
TestLongRequestsLookAtTheHeapOnce wants no reading of the heap for a short
request and one for three long ones that come before the look.

Broken by hand, 7 ways of this part, each red: the heap not read before a
body, read after it, read for short requests too, not read for one that
doesn't say its length, not for a compressed one, read again for each that
comes before the look, a later and higher reading taken. So are the 27 of
70d5d8565f, 93711de07e and 6a648acbc0, run again on this.

Run with this change, at 985d9fa68a on b7baaaba1b:
- Apple M5 Pro: the tests named here and those of the requests let go of
  (37) five times under -race: 185 passed, none skipped, no race; the 34
  mutations; the whole gateway package, 8,713 tests: 8,691 passed, 22
  skipped, none failed. An earlier whole run, at e0fb72cfe5 with the bar
  still at 32 MB, had seven tests with a Claude Code account red in one of
  its four parts; the same part run again passed, 2,172 of them. They took an
  earlier test's read of the keychain, still hanging, for theirs: shown by
  having one read hang, which turns the same seven red (#9878).
- Apple M6: the 37 three times: 111 passed, none skipped; go vet for macOS,
  Linux and Windows; the guard tests of 17 packages.
- Windows 11: 39 tests, nearly the same ones, three times: 102 passed, 15
  skipped (its Bun, 1.4.2, is older than the 1.5.0 four of them need; one has
  a shell script stand in for Claude Code); the 34 mutations; go vet.

Rebased on 86b10ce2e6, which changes project_mask.go here, and run there:
- Apple M6: the 37 and those of the project's mask three times: 174 passed,
  none skipped; go vet for the three systems; the guard tests.
- Ubuntu 24.04: the 37 three times: 99 passed, 12 skipped (Bun 1.4.2 there
  too), and five times under -race: 165 passed, 20 skipped, no race.

Rebased again on 5aea853fe1, which adds claude_office.go and its routes, and
run there on the M6: the 37, the mask's and the office's three times: 186
passed, none skipped.

Not tried in the app's own window.
- [gptme/gptme](https://github.com/gptme/gptme) [105](https://github.com/gptme/gptme/commits): fix(subagent): a subagent's question reaches its parent, whole and from every model (#7557)

* fix(subagent): a subagent's question reaches its parent, whole and from every model

Models with native tool calls were never offered clarify, XML calls were not
read, and a question or report was cut at its first code block.

Git-Session-Id: fa261648-5d93-4dfc-8112-d00e1da2f753

* fix(subagent): a report that quotes clarify stays a report in every tool format

Git-Session-Id: fa261648-5d93-4dfc-8112-d00e1da2f753

* fix(subagent): complete wins over clarify in markdown too, and the first report counts

Git-Session-Id: fa261648-5d93-4dfc-8112-d00e1da2f753

* fix(subagent): a question that quotes a complete call stays a question

Git-Session-Id: fa261648-5d93-4dfc-8112-d00e1da2f753

* fix(subagent): only take out questions that quote a complete call

Git-Session-Id: fa261648-5d93-4dfc-8112-d00e1da2f753

* fix(subagent): exclude quoted signals by source span

Git-Session-Id: 50d583f6-a9cd-5bfb-af39-68f8c77dc6fa

* fix(subagent): preserve signal spans and mixed-format source order

Git-Session-Id: bc8b8ba8-a308-5926-b0fe-5a660a15c8e3

* fix(subagent): use parser-owned source spans for signal detection

Git-Session-Id: bc8b8ba8-a308-5926-b0fe-5a660a15c8e3

* fix(subagent): preserve exact signal spans through parser recovery

Git-Session-Id: be734429-2cf4-5a12-9bfa-43a91f41b5cc

* fix(subagent): do not recover a bare question as a completion summary

Git-Session-Id: be734429-2cf4-5a12-9bfa-43a91f41b5cc

* fix(subagent): exclude empty XML envelopes from summary detection

Git-Session-Id: be734429-2cf4-5a12-9bfa-43a91f41b5cc

* fix(subagent): recognise a child's tool blocks as work without the parent loading them

Git-Session-Id: 5e507f25-7a3c-5af4-89d8-10bfb549ec7b

* fix(subagent): XML call examples inside reasoning are not signals

Git-Session-Id: 5e507f25-7a3c-5af4-89d8-10bfb549ec7b

* test(tools): clarify's question is read from the child's log

Git-Session-Id: ae2b6996-291b-4dec-b98c-89b3cd0d9461

* fix(subagent): a native completion quoted in reasoning does not hide a question

Git-Session-Id: ae2b6996-291b-4dec-b98c-89b3cd0d9461

* fix(subagent): a call quoted in reasoning never replaces the real question or report

Git-Session-Id: ae2b6996-291b-4dec-b98c-89b3cd0d9461

* fix(subagent): a question beside an empty completion is a second call, not a report gap

Git-Session-Id: 8bfa412d-a032-5e5f-a507-1a2fc83834ce

* fix(subagent): keep ACP messages apart when joining a reply

The parent joined every text update of an ACP turn without a separator. A
status line such as "Stopped: reached max steps limit (1)" landed right
behind the closing fence of a clarify block, so the question was not read.
Text before a tool call followed by a question in the next step lost it the
same way.

Start a new line where one message ends and the next begins. Pieces of one
streamed reply are still joined as they are.

Git-Session-Id: 93985c80-ca6a-478d-ba45-be627e86d598

* fix(acp): start a corrected reply on a new line

After a correction the agent writes a second reply without a tool call in
between, so a client could not tell where it starts. Also move the tests of
how the parent joins messages out of the slow module, so that they run on
every pull request.

Git-Session-Id: 93985c80-ca6a-478d-ba45-be627e86d598
- [Ephemeral-AI-Lab/layerfs](https://github.com/Ephemeral-AI-Lab/layerfs) [41](https://github.com/Ephemeral-AI-Lab/layerfs/commits): fix(store): take an exported entry's name only when it is plain (#2033)

An export of one file or link from a Store on a machine gets that entry's name
from the machine's worker. The caller now takes it only when it is one plain
name, as it already does for every path in the exported data. Any other answer
is refused before anything is written.

The rule is the one the staging folder's writer has; it has a name now, and
both use it.

Durable: NOT_RUN — disabled by owner until explicit reauthorization

Production LOC: 292,773 -> 292,779 (delta +6)
  core      55,822 ->  55,822 (0)
  engine   131,440 -> 131,440 (0)
  control   90,691 ->  90,697 (+6)  layerfs-store +6
  api       14,820 ->  14,820 (0)
  Method: tools/production_loc.py on main ceff54e62e and on this tree
- [slopus/happy](https://github.com/slopus/happy) [30](https://github.com/slopus/happy/commits): iOS tests: the iPad's chat screens, beside home

An iPad shows a chat in the panel beside home, not pushed over it. These tests
find the panel's Back and bar there, swipe inside the panel, and open what a
phone opens from its drawer. The agent tools harness puts its chat in the panel,
over a page to go back to.

What an iPad's tests check that differs:
- A chat opened from home is the panel's first page: a swipe back moves nothing,
  and home stays beside it.
- A swipe back starts 10 points into the panel, whose first 5 answer none.
- From Activity a swipe from the panel's edge turns to the chat, and the next one
  goes back: the system's swipe from the edge is the window's.
- The live chat gets turns before its own, as an iPad shows that one whole.
- Code wider than the column is panned in a launch of its own, where it is the
  newest message.

## [android](https://github.com/topics/android)
- [DIYgod/pinky](https://github.com/DIYgod/pinky) [27](https://github.com/DIYgod/pinky/commits): chore(release): 2027.102.1

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
- [ravindu644/Droidspaces-OSS](https://github.com/ravindu644/Droidspaces-OSS) [11](https://github.com/ravindu644/Droidspaces-OSS/commits): droidspaces: bump v8.1.0

Signed-off-by: ravindu644 <droidcasts@protonmail.com>
- [fastlane/fastlane](https://github.com/fastlane/fastlane) [8](https://github.com/fastlane/fastlane/commits): [gem] build: move to fastlane-sirp 1.2.0 (#30969)
- [Julow/Unexpected-Keyboard](https://github.com/Julow/Unexpected-Keyboard) [5](https://github.com/Julow/Unexpected-Keyboard/commits): Fix various lint issues and run linting in CI (#1563)

* Fix NewApi lint issues

* Use @RequiresApi instead of @TargetApi

* Update dictionaries.xml

It ignores unfixable lints.

* Ignore MissingTranslation lint issues

Translations are handled by Weblate, which already tracks missing
translations.

* Disable NewApi lints in styles.xml and themes.xml

These don't pose problem.

* Remove obsolete SDK_INT checks

* Add lint-baseline

It lists the current lint issues and allow noticing new issues with:

    gradle updateLintBaseline

* CI: Run 'gradle lint'

## [awesome](https://github.com/topics/awesome)
- [JStumpp/awesome-android](https://github.com/JStumpp/awesome-android) [3](https://github.com/JStumpp/awesome-android/commits): Merge pull request #514 from JStumpp/cursor/january-2027-curation-ac25

January 2027 curation: add nine libraries
- [EthicalML/awesome-production-machine-learning](https://github.com/EthicalML/awesome-production-machine-learning) [2](https://github.com/EthicalML/awesome-production-machine-learning/commits): Add NumDrift under Evaluation and Monitoring (#871)
- [papers-we-love/papers-we-love](https://github.com/papers-we-love/papers-we-love) [1](https://github.com/papers-we-love/papers-we-love/commits): docs: link the Hall and Knuth paper to its JSTOR record (#981)

The Wayback capture the entry used now returns 404, and no free copy
of the paper was found.

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

## [clickhouse](https://github.com/topics/clickhouse)
- [ClickHouse/adsb.exposed](https://github.com/ClickHouse/adsb.exposed) [2](https://github.com/ClickHouse/adsb.exposed/commits): Merge pull request #94 from ClickHouse/iceberg-rebuild

Iceberg: rebuild the tables with files of limited size, copy the history in ranges of equal size
- [Altinity/clickhouse-backup](https://github.com/Altinity/clickhouse-backup) [1](https://github.com/Altinity/clickhouse-backup/commits): Merge pull request #1764 from Neaj-Morshad-101/fix/api-config-load-fatal

api: don't exit the server when a command can't load the config

## [computer-use](https://github.com/topics/computer-use)
- [trycua/cua](https://github.com/trycua/cua) [145](https://github.com/trycua/cua/commits): ci(cua-spacesd): give the docker relay build enough memory (#12013)

The relay e2e Docker jobs can kill rustc or the linker under the 4 GiB
container limit when four jobs run in parallel, which sccache surfaces
as exit status 2. Raise the build container limit to 12 GiB RAM plus
4 GiB swap via a shared DOCKER_BUILD_MEMORY setting, leaving headroom
on the 16 GiB hosted Ubuntu runner.

Split linux-core-tests.sh into a build container and a test container
sharing the same mounts, environment, and cargo flags so nothing
recompiles while the tests keep their 4 GiB cap. In relay-e2e.sh, raise
only the build container and keep the runtime containers at 4 GiB.

Report container memory limits, peak usage, and cgroup oom_kill counts
from an exit trap helper (guarded so diagnostic failures never trip
set -e or skip sccache shutdown), and log host memory, disk, and
matching dmesg lines when a relay-e2e job fails. Update the spacesd CI
script test for the split build and test phases.
- [CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio) [42](https://github.com/CherryHQ/cherry-studio/commits): fix(local-model): keep model downloads out of the browser cache (#31579)

Keep model downloads out of the browser cache to avoid storing a second copy on disk.

## [cross-platform](https://github.com/topics/cross-platform)
- [longbridge/nsh](https://github.com/longbridge/nsh) [85](https://github.com/longbridge/nsh/commits): rich_editor: Let a table grip's bar follow the hover of its grip (#9708)

## Description

In a `RichEditor`, the bar on a table's row or column grip (`tableGrip`) cannot have a hover style. `hover:bg-primary` on it does nothing, although the pointer turns into a hand and a press selects the column.

**Cause.** The grip that takes the pointer is a 24 × 12 point box. The styled part is the 16 × 4 bar inside it, which takes no pointer, so its own `hover:` never applies. The box is not a group, so `group-hover:` has nothing to follow either. An app can give the bar the pointer with `pointer-events-auto`, but then it only lights when the pointer is right on those 4 points.

**Fix.** The grip is now a group, as the resize band beside it already is. With `tableGrip: "bg-muted-foreground/60 group-hover:bg-primary"` the bar lights wherever the grip can be pressed.

Nothing changes for an app that does not use `group-hover:` on the part. I left the default look alone.

## Design record

`None`: one more state for a part that is already public. `docs/dev/rich-editor.md` and the website's RichEditor page (both languages) say it.

## How to Test

Give `tableGrip` a `group-hover:` background, put the pointer on a cell, then move it to the edge of that column's grip, beside the bar.

One new test in `rich_editor/tables.rs`, `a_table_grips_bar_follows_the_hover_of_its_grip`: for a column's grip and a row's, the bar has its own look while a cell is hovered, the hover style while the grip is, and its own look again afterwards.

Runs on macOS:

- `cargo test -p nsh-base --test base rich_editor::`: 582 passed, 3 ignored.
- `cargo clippy -p nsh-base --lib --test base -- -D warnings`: clean.

Not covered: I did not run the new test against `main`, nor the change in an app's window. The test gives the style as a typed one, not as a class.

## Checklist

- [x] I have read the CONTRIBUTING document and followed the guidelines.
- [x] Reviewed the changes in this PR and confirmed AI generated code (if any) is accurate.
- [ ] Passed `cargo test --workspace`, `cargo +nightly fmt --all` and clippy: only the runs above, and the format of the files changed here; the rest is left to CI.
- [jackharvest/shapecraft](https://github.com/jackharvest/shapecraft) [29](https://github.com/jackharvest/shapecraft/commits): Japanese text on Windows stands on one line with the other fonts' letters too: Yu Gothic's offset is calculated like every other font's (#262)

## [curl](https://github.com/topics/curl)
- [binwiederhier/ntfy](https://github.com/binwiederhier/ntfy) [20](https://github.com/binwiederhier/ntfy/commits): Add ntfy-android#203 to the release notes
- [vi/websocat](https://github.com/vi/websocat) [3](https://github.com/vi/websocat/commits): Merge pull request #334 from harmless-bot/fix-server-protocol-matching

Match --server-protocol against all client-offered WebSocket protocols

## [embedded](https://github.com/topics/embedded)
- [rhaiscript/rhai](https://github.com/rhaiscript/rhai) [33](https://github.com/rhaiscript/rhai/commits): Merge pull request #1338 from yuvalrakavy/compact-script-keep-lines

Add Engine::compact_script_keep_lines
- [hathach/tinyusb](https://github.com/hathach/tinyusb) [7](https://github.com/hathach/tinyusb/commits): Merge pull request #3782 from rhgndf/ch32h41x_usb3

CH32H417 USB3: bulk OUT bursts, isochronous IN fix, UAC2 headset
- [nanopb/nanopb](https://github.com/nanopb/nanopb) [3](https://github.com/nanopb/nanopb/commits): pb_decode_double_as_float: round halfway cases to even

With PB_CONVERT_DOUBLE_FLOAT, a double that lies exactly halfway between
two floats was always rounded up, while IEEE 754 and a plain (float) cast
round to the even neighbour. For example 16777217.0 decoded as 16777218.0f
instead of 16777216.0f, and 2^-150 decoded as the smallest denormal instead
of zero.

Track whether any of the discarded low bits are set, and when the value is
an exact tie, round to even.

## [esp32-s3](https://github.com/topics/esp32-s3), [opus](https://github.com/topics/opus)
- [schreibfaul1/ESP32-audioI2S](https://github.com/schreibfaul1/ESP32-audioI2S) [2](https://github.com/schreibfaul1/ESP32-audioI2S/commits): Merge pull request #1507 from diywave108/fixtask/seek-before-audio-data

setAudioFilePosition(): keep the position inside the audio data
- [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) [1](https://github.com/78/xiaozhi-esp32/commits): fix(audio): use recommended wake threshold when omitted in JSON config (#2585)

## [firmware](https://github.com/topics/firmware)
- [arendst/Tasmota](https://github.com/arendst/Tasmota) [8](https://github.com/arendst/Tasmota/commits): Add FileSettings valid control
- [Community-PIO-CH32V/platform-ch32v](https://github.com/Community-PIO-CH32V/platform-ch32v) [1](https://github.com/Community-PIO-CH32V/platform-ch32v/commits): Merge pull request #201 from Community-PIO-CH32V/feat/ch32v4x7-vector

CH32V407/V467: vector instructions; board_build.memory_split
- [crosspoint-reader/crosspoint-reader](https://github.com/crosspoint-reader/crosspoint-reader) [1](https://github.com/crosspoint-reader/crosspoint-reader/commits): feat: tap an author in Library search results to see all their books (#5037)

## [go](https://github.com/topics/go)
- [pranshuparmar/witr](https://github.com/pranshuparmar/witr) [49](https://github.com/pranshuparmar/witr/commits): Merge pull request #307 from pranshuparmar/staging

feat: v0.6.0 Main PR
- [wader/fq](https://github.com/wader/fq) [37](https://github.com/wader/fq/commits): Merge pull request #1613 from dholakashyap/mp4-dops

mp4: Decode dOps box as Opus specific box instead of as a packet
- [air-verse/air](https://github.com/air-verse/air) [24](https://github.com/air-verse/air/commits): fix: do not rerun the old bin when a rebuild starts during rerun_delay (#1071)

* fix: do not rerun the old bin when a rebuild starts during rerun_delay

* test: cover a stop that comes when rerun_delay ends

* fix: stop a bin that was rerun without a delay

With rerun_delay = 0 the exit of the old bin came after the start of the
new one and cleared its stop channel, so stopBin left it running.

---------

Co-authored-by: Sadiq Khan <sadiqkhan795@gmail.com>
- [gin-gonic/gin](https://github.com/gin-gonic/gin) [13](https://github.com/gin-gonic/gin/commits): perf(binding): copy string slices without per-element reflection (#5068)

Copy the parsed form values directly into fresh storage for ordinary []string fields. Keep collection splitting, custom unmarshaling and conversion of other types on their existing paths.

Co-authored-by: Jeshua Castro <217301438+JeshuaCastro@users.noreply.github.com>
- [sqlc-dev/sqlc](https://github.com/sqlc-dev/sqlc) [6](https://github.com/sqlc-dev/sqlc/commits): Analyze MySQL window functions (#4836)

* core: analyze MySQL window functions

The MySQL converter dropped every window function call, so the core
analyzer typed the result any, lost the placeholders in it and never
checked its columns. Convert the calls and the WINDOW clause for the
core analyzer only; the original analyzer's parser still leaves them out.

Type the value of an INTERVAL too, so a placeholder there is kept, and
correct the types and nullability MySQL's window functions are seeded with.

Fixes #4833

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01LuRZ4FLHzaFAYYG8MN3MTQ

* mysql: convert window functions for every parser

Drop the flag that limited the conversion to the core analyzer. The
original analyzer now sees window functions too, and sqlc fmt formats the
ones it can print; the rest stay as written.

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01LuRZ4FLHzaFAYYG8MN3MTQ

---------

Co-authored-by: Claude <noreply@anthropic.com>
- [nicksnyder/go-i18n](https://github.com/nicksnyder/go-i18n) [3](https://github.com/nicksnyder/go-i18n/commits): goi18n extract: find messages in maps with imported keys (#429)

Since v2.7.0 `goi18n extract` leaves out messages in a map whose keys
come from another package:

```go
var messages = map[int]*i18n.Message{
	http.StatusNotFound: {ID: "notFound", Other: "Not found"},
}
```

Imports are not loaded, so the type checker cannot resolve the key and
then skips the value too. v2.6.1 found these messages. A following
`goi18n merge` then removes their translations. I saw this with the five
game phases of
[automuteus](https://github.com/automuteus/automuteus/blob/master/pkg/amongus/phase.go),
which disappear from all nine language files.

The change type checks the skipped values separately.

I added a test case that fails without the change, and `go test ./...`
passes. I also ran `extract` on 204 public projects that use the
library: automuteus has all its messages again, and the output of the
others is unchanged.
- [gorse-io/gorse](https://github.com/gorse-io/gorse) [1](https://github.com/gorse-io/gorse/commits): index MongoDB items by category and timestamp (#1497)
- [mattn/go-colorable](https://github.com/mattn/go-colorable) [1](https://github.com/mattn/go-colorable/commits): Merge pull request #87 from baimocn/fix/noncolorable-string-sequences

fix: strip OSC/DCS/APC and nF escape sequences in NonColorable

## [golang](https://github.com/topics/golang)
- [tidwall/gjson](https://github.com/tidwall/gjson) [3](https://github.com/tidwall/gjson/commits): Remove unused type
- [daptin/daptin](https://github.com/daptin/daptin) [2](https://github.com/daptin/daptin/commits): Return a recoverable tool error for unavailable agent discovery (#410)

Keep empty catalog pages as arrays and reject top-level null results before attempt persistence. Cover discovery visibility and continuation with a single attempt.
- [esimov/caire](https://github.com/esimov/caire) [2](https://github.com/esimov/caire/commits): Merge pull request #134 from wycoding/docs/canny-high-default

docs: correct the default value of `cannyHigh` in the README
- [esimov/pigo](https://github.com/esimov/pigo) [1](https://github.com/esimov/pigo/commits): Merge pull request #87 from esimov/dependabot/go_modules/golang.org/x/text-0.39.0

build(deps): bump golang.org/x/text from 0.37.0 to 0.39.0

## [homelab](https://github.com/topics/homelab), [terraform](https://github.com/topics/terraform)
- [khuedoan/homelab](https://github.com/khuedoan/homelab) [6](https://github.com/khuedoan/homelab/commits): fix(k3s): scrape etcd metrics directly
- [mkuthan/homelab-public](https://github.com/mkuthan/homelab-public) [1](https://github.com/mkuthan/homelab-public/commits): Update PV docs

## [local-first](https://github.com/topics/local-first)
- [elvin-li/xiaomihub](https://github.com/elvin-li/xiaomihub) [30](https://github.com/elvin-li/xiaomihub/commits): Merge pull request #13 from elvin-li/fix/native-audit-hardening

fix(native): harden election, auth, fileSync, HA and BLE caches
- [loro-dev/loro](https://github.com/loro-dev/loro) [1](https://github.com/loro-dev/loro/commits): docs: mention Lody as Special Sponsor & flagship Loro app in README (#1484)

* docs: mention Lody as Special Sponsor & flagship Loro app in README

* docs: place Lody line below Sponsors banner

## [macos](https://github.com/topics/macos)
- [ly05010419/MacNativeGames](https://github.com/ly05010419/MacNativeGames) [60](https://github.com/ly05010419/MacNativeGames/commits): chore: shader lists: 8 rows that came in while the last ones were marked

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
- [jundot/omlx](https://github.com/jundot/omlx) [46](https://github.com/jundot/omlx/commits): feat(vlm): support Ling 3.3 Flash with oQ, DSpark and the Prefill Accelerator (#7096)

* feat(vlm): add Ling 3.3 Flash support

* perf(vlm): fuse Ling 3.3 sparse attention and oQh prefill

* feat(vlm): support Ling 3.3 Flash DSpark through Lightning MTP

* Fix Ling 3.3 Flash quantization, loading, and speculative decoding

* Isolate Ling conversion recovery, validate DSpark consistently, and preserve the existing dashboard

* Harden Ling publication and scale validation, retire queued cancellations, and resume verified oQh shards

* refactor(oqh): quantize Ling with the shared oQh writer

* perf(bailing_hybrid): run Ling 3.3 on the shared prefill, decode and DSpark kernels

* feat(prefill-helper): split Ling 3.3 prompts with a Mac or CUDA helper

---------

Co-authored-by: Hygaard <16346389+Hygaard@users.noreply.github.com>
Co-authored-by: jundot <jundot@users.noreply.github.com>
- [LewisOrton/tailremote](https://github.com/LewisOrton/tailremote) [19](https://github.com/LewisOrton/tailremote/commits): docs: update signed installer sizes for v2.6.2
- [onevcat/Kingfisher](https://github.com/onevcat/Kingfisher) [5](https://github.com/onevcat/Kingfisher/commits): Merge pull request #2698 from onevcat/docs/cache-serializer-retry

Document the second serialization of a processed GIF
- [MarkEdit-app/MarkEdit](https://github.com/MarkEdit-app/MarkEdit) [4](https://github.com/MarkEdit-app/MarkEdit/commits): Fix typewriter initial offset (2nd try) (#2053)

Measure the first caret to set top padding and account for the padding adjustment when aligning the last line. Leave initial scroll restoration unchanged.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
- [modelcontextprotocol/swift-sdk](https://github.com/modelcontextprotocol/swift-sdk) [4](https://github.com/modelcontextprotocol/swift-sdk/commits): fix: skip zero-delay initial reconnect backoff and eliminate CI timeout races in NetworkTransportTests (#547)

Under concurrent CI test load (e.g. macOS job 164673556145),
`testReconnectDialTimeoutWithoutWaitingErrorFallsBackToETIMEDOUT` failed with
`ECONNRESET` and `made.count == 1` instead of `ETIMEDOUT` and `made.count == 2`.
Its 80 ms `connectTimeout` raced against the 10 ms initial backoff plus actor
hop in `NetworkTransport.runReconnect(_:on:)`, so `ContinuousClock.now < plan.deadline`
failed before `runDialLoop` ever started the second connection.

- Guard the initial reconnect backoff sleep and pre-dial deadline check in
  `NetworkTransport.runReconnect(_:on:)` with `if firstDelay > .zero`, matching
  initial `dial(until:)` when no initial delay is requested while keeping
  non-zero initial backoff behavior unchanged.
- Use `initialDelay: .zero` (and assert `reconnectBackoffCount == 0`) in
  `testReconnectDialTimeoutWithoutWaitingErrorFallsBackToETIMEDOUT` so it is
  deterministic regardless of scheduler stalls.
- Widen the margin between the initial backoff (`1 ms`) and `connectTimeout`
  (`1 s`) in Case 2 of `testReconnectMultiAttemptSuccessAndRetryBackoffTimeout`
  so the sibling test cannot hit the same race under CI load.
- Document the no-competing-tight-timers rule for loaded CI runners in `AGENTS.md`.

Assisted-by: Gemini
- [Clipy/Clipy](https://github.com/Clipy/Clipy) [2](https://github.com/Clipy/Clipy/commits): Add a timeout to waitUntil in tests (#868)

Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
- [tw93/MiaoYan](https://github.com/tw93/MiaoYan) [2](https://github.com/tw93/MiaoYan/commits): Simplify the Mac menu and keep both links in About

Put attachment cleanup with the other File actions and leave it accessible without a note. Verify localized About link targets and layout in eight languages, menu routing and notices. The full macOS and core suites passed on rerun.

## [markdown](https://github.com/topics/markdown)
- [RivoLink/leaf](https://github.com/RivoLink/leaf) [7](https://github.com/RivoLink/leaf/commits): 1.29.5
- [markedjs/marked](https://github.com/markedjs/marked) [2](https://github.com/markedjs/marked/commits): docs(demo): preserve the Quick Reference scroll position during slow parses (#4648)

Warnings reset the active pane on every tick. Quick Reference still shows the same document, so leave its scroll position under the reader's control even when the result arrives.

## [open-source](https://github.com/topics/open-source)
- [public-apis/public-apis](https://github.com/public-apis/public-apis) [30](https://github.com/public-apis/public-apis/commits): Merge pull request #10840 from pedro-blablagues/patch-1

Add Blablagues API
- [OpenStrap/edge](https://github.com/OpenStrap/edge) [20](https://github.com/OpenStrap/edge/commits): Merge pull request #1518 from pipiche38/fix/oura-double-beats

oura: store each heartbeat once, not from two light sensors

## [python](https://github.com/topics/python)
- [esphome/esphome](https://github.com/esphome/esphome) [67](https://github.com/esphome/esphome/commits): [esp8266] Bump the Arduino core to 3.1.2-esphome.8 (fixes restarts when memory runs out) (#25214)
- [serhii-londar/open-source-mac-os-apps](https://github.com/serhii-londar/open-source-mac-os-apps) [66](https://github.com/serhii-londar/open-source-mac-os-apps/commits): Update README, repo stats and thumbnails
- [dbcli/mycli](https://github.com/dbcli/mycli) [25](https://github.com/dbcli/mycli/commits): Merge pull request #2704 from dbcli/RW/ignore-changelog-files-in-doc-check-action

Skip Doc Check in CI for changelog-only PRs
- [arnegiacomo/fugleramme](https://github.com/arnegiacomo/fugleramme) [19](https://github.com/arnegiacomo/fugleramme/commits): chore: #463 flush only the style's own files on install
- [vinta/awesome-python](https://github.com/vinta/awesome-python) [19](https://github.com/vinta/awesome-python/commits): Merge pull request #3479 from thejesh23/docs/mutagen-easy-tags

docs: fix the Mutagen tagging example for MP3 and MP4
- [shorepine/tulipcc](https://github.com/shorepine/tulipcc) [9](https://github.com/shorepine/tulipcc/commits): Merge pull request #1480 from shorepine/host-sequencer

The sequencer and the editor's control link are Tulip's own, on AMY's host hooks
- [adafruit/circuitpython](https://github.com/adafruit/circuitpython) [7](https://github.com/adafruit/circuitpython/commits): Merge pull request #12207 from mikeysklar/enable-load-native-zephyr-mimxrt

Turbo : Load native .mpy files on i.MX RT, nRF54L and CH32V4 boards
- [emirmrkaljevic/usb-rea](https://github.com/emirmrkaljevic/usb-rea) [7](https://github.com/emirmrkaljevic/usb-rea/commits): Explain what works in WSL in the FAQ
- [borb-pdf/borb](https://github.com/borb-pdf/borb) [6](https://github.com/borb-pdf/borb/commits): add get_tables
- [vacanza/holidays](https://github.com/vacanza/holidays) [4](https://github.com/vacanza/holidays/commits): Update Liberia holidays: add 2026 special holidays (#5034)
- [pymupdf/PyMuPDF](https://github.com/pymupdf/PyMuPDF) [3](https://github.com/pymupdf/PyMuPDF/commits): Fix zero-width spans in dict text extraction
- [rushter/selectolax](https://github.com/rushter/selectolax) [2](https://github.com/rushter/selectolax/commits): perf: avoid decoding unrelated attribute values in length filters (#254)

* perf: avoid decoding unrelated attribute values in length filters

Refactor _attribute_longer_than function to use direct attribute access instead of node.attributes dictionary.

* Add tests for attribute length filter in selectors
- [coleifer/huey](https://github.com/coleifer/huey) [1](https://github.com/coleifer/huey/commits): Add test and log warning for lost lease.
- [kurigram-org/kurigram](https://github.com/kurigram-org/kurigram) [1](https://github.com/kurigram-org/kurigram/commits): fix: schema

Closes #610
- [pyodide/pyodide](https://github.com/pyodide/pyodide) [1](https://github.com/pyodide/pyodide/commits): MNT Add skip-changelog label to Dependabot PRs (#6717)

## [pytorch](https://github.com/topics/pytorch)
- [remsky/Kokoro-FastAPI](https://github.com/remsky/Kokoro-FastAPI) [6](https://github.com/remsky/Kokoro-FastAPI/commits): feat(docker): add CUDA 13.2 arm64 build option for Jetson Orin (#645)

feat: add CUDA 13.2 arm64 build option for Jetson Orin
- [deepinsight/insightface](https://github.com/deepinsight/insightface) [1](https://github.com/deepinsight/insightface/commits): update banner

## [rust](https://github.com/topics/rust)
- [W-Mai/mirui](https://github.com/W-Mai/mirui) [81](https://github.com/W-Mai/mirui/commits): 🔧(docs): prevent gh api ENOBUFS in site.mjs release assembly
- [BerriAI/litellm](https://github.com/BerriAI/litellm) [57](https://github.com/BerriAI/litellm/commits): fix(router): run content policy fallbacks for streams filtered before any output (#63004)

* fix(router): run content policy fallbacks for streams filtered before any output

A streamed chat completion that the provider filters before any output now raises the same
content policy violation a non-streamed one does, so content_policy_fallbacks answer it.

Co-authored-by: IshaanNene <ishaannene@gmail.com>
Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

* fix(router): only fail a filtered stream over when a fallback hop is left

The stream policy now checks the remaining fallback depth and the targets already tried before it reports
a content policy fallback, and the blocked stream is read to its end first so its usage is still logged.

Co-authored-by: IshaanNene <ishaannene@gmail.com>
Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

* test(router): a stream filtered before output is read to its end before the fallback answers

Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

* fix(router): keep the content policy error when reading the rest of a blocked stream fails

Co-authored-by: IshaanNene <ishaannene@gmail.com>
Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

* fix(router): bill a blocked stream on its fallback and keep its ending when the fallback fails

Co-authored-by: IshaanNene <ishaannene@gmail.com>
Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

* refactor(router): keep the stream fallback wrappers under the complexity limit

Co-authored-by: IshaanNene <ishaannene@gmail.com>
Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

* fix(router): bill a blocked stream the usage its provider sends after the finish

Co-authored-by: IshaanNene <ishaannene@gmail.com>
Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

* fix(router): leave a blocked sync stream's trailing usage unread so it logs no success

Co-authored-by: IshaanNene <ishaannene@gmail.com>
Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

* fix(router): keep a blocked stream's usage chunk when its fallback fails

Co-authored-by: IshaanNene <ishaannene@gmail.com>
Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

* fix(router): log a blocked stream's usage when its fallback fails

Co-authored-by: IshaanNene <ishaannene@gmail.com>
Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

* fix(router): keep a blocked stream open until its fallback answers

Co-authored-by: IshaanNene <ishaannene@gmail.com>
Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

* fix(router): log a blocked stream as its own attempt when its fallback fails

Co-authored-by: IshaanNene <ishaannene@gmail.com>
Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

* fix(router): end the first-output wait at a content_filter finish

Co-authored-by: IshaanNene <ishaannene@gmail.com>
Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

* test(proxy): name the model on the disconnect billing stream attempt

Co-authored-by: IshaanNene <ishaannene@gmail.com>
Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

* fix(router): log a blocked stream itself when its fallback logs apart

Co-authored-by: IshaanNene <ishaannene@gmail.com>
Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

* fix(router): send a fallback's answer before reading the blocked stream to its end

Co-authored-by: IshaanNene <ishaannene@gmail.com>
Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

* fix(router): keep the first-output read as it was without a content policy fallback

Co-authored-by: IshaanNene <ishaannene@gmail.com>
Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

* fix(router): log a blocked stream's own attempt when the caller closes its fallback early

Co-authored-by: IshaanNene <ishaannene@gmail.com>
Co-Authored-By: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

---------

Co-authored-by: IshaanNene <ishaannene@gmail.com>
Co-authored-by: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>
- [babysor/UniThroat](https://github.com/babysor/UniThroat) [42](https://github.com/babysor/UniThroat/commits): feat(analytics): capture and persist minimal ?s= attribution tag into GA4 campaign_source and events
- [rmk-rs/rmk](https://github.com/rmk-rs/rmk) [30](https://github.com/rmk-rs/rmk/commits): Merge pull request #1716 from rmk-rs/daily_review/20270102-pointing-subscribers

refactor(config): share pointing device counts across subscriber budgets
- [sunng87/handlebars-rust](https://github.com/sunng87/handlebars-rust) [16](https://github.com/sunng87/handlebars-rust/commits): fix: accept quoted partial names as handlebars.js does (#844)
- [probe-rs/probe-rs](https://github.com/probe-rs/probe-rs) [8](https://github.com/probe-rs/probe-rs/commits): run, attach: add rtt-raw: prefix to --target-output-file (#5030)
- [mozilla/sccache](https://github.com/mozilla/sccache) [5](https://github.com/mozilla/sccache/commits): rust: skip caching rustc --test builds (#3344)

* rust: skip caching rustc --test builds

* docs: explain why sccache skips rustc --test builds
- [crate-ci/typos](https://github.com/crate-ci/typos) [4](https://github.com/crate-ci/typos/commits): chore: Release
- [rust-itertools/itertools](https://github.com/rust-itertools/itertools) [3](https://github.com/rust-itertools/itertools/commits): Specialize Zip::fold for multizip
- [nextest-rs/nextest](https://github.com/nextest-rs/nextest) [2](https://github.com/nextest-rs/nextest/commits): Update Rust crate indexmap to 2.15.0 (#3829)

This PR contains the following updates:

| Package | Type | Update | Change |
|---|---|---|---|
| [indexmap](https://redirect.github.com/indexmap-rs/indexmap) |
workspace.dependencies | patch | `2.14.2` → `2.15.0` |

---

### Configuration

📅 **Schedule**: (in timezone America/Los_Angeles)

- Branch creation
  - "after 8pm,before 6am"
- Automerge
  - "after 8pm,before 6am"

🚦 **Automerge**: Enabled.

♻ **Rebasing**: Whenever PR is behind base branch, or you tick the
rebase/retry checkbox.

🔕 **Ignore**: Close this PR and you won't be reminded about this update
again.

---

- [ ] <!-- rebase-check -->If you want to rebase/retry this PR, check
this box

---

This PR has been generated by [Mend
Renovate](https://redirect.github.com/renovatebot/renovate).

<!--renovate-debug:eyJjcmVhdGVkSW5WZXIiOiI0My4yODguMCIsInVwZGF0ZWRJblZlciI6IjQzLjI4OC4wIiwidGFyZ2V0QnJhbmNoIjoibWFpbiIsImxhYmVscyI6WyJkZXBlbmRlbmNpZXMiXX0=-->
- [dtolnay/quote](https://github.com/dtolnay/quote) [1](https://github.com/dtolnay/quote/commits): Update ui test suite to nightly-2027-01-01
- [lakehq/sail](https://github.com/lakehq/sail) [1](https://github.com/lakehq/sail/commits): feat: implement query analysis in unified planner (#3476)

## [swift](https://github.com/topics/swift)
- [yonaskolb/XcodeGen](https://github.com/yonaskolb/XcodeGen) [20](https://github.com/yonaskolb/XcodeGen/commits): Add changelog entries for #1688, #1694, #1703 and #1705

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01237XKtxLqpP3zkSnjLa1sr
- [SwiftOldDriver/iOS-Weekly](https://github.com/SwiftOldDriver/iOS-Weekly) [2](https://github.com/SwiftOldDriver/iOS-Weekly/commits): fix #5526
- [mattt/ollama-swift](https://github.com/mattt/ollama-swift) [1](https://github.com/mattt/ollama-swift/commits): Use current models in the documentation comments (#53)

## Other
- [jdx/mise](https://github.com/jdx/mise) [71](https://github.com/jdx/mise/commits): chore: release 2027.1.0 (#18117)

<!-- entire-trail-link-start -->
https://entire.com/gh/jdx/mise/-/trails/9640/changes/3135
<!-- entire-trail-link-end -->

### 🚀 Features

- **(bootstrap)** keep a Mac awake while bootstrap remote sets it up by
@jdx in [#18060](https://github.com/jdx/mise/pull/18060)
- **(bootstrap)** take OWNER/REPO@REF for --from and --adopt by @jdx in
[#18059](https://github.com/jdx/mise/pull/18059)
- **(bootstrap)** manage system files and directories on Windows by @jdx
in [#18058](https://github.com/jdx/mise/pull/18058)
- **(bootstrap)** show brew and fleet progress and share task updates
with clx 4 by @jdx in [#18076](https://github.com/jdx/mise/pull/18076)
- **(bootstrap)** review a --from repository before running it by @jdx
in [#18061](https://github.com/jdx/mise/pull/18061)
- **(bootstrap)** leave global repositories out with `repos --no-global`
by @jdx in [#18094](https://github.com/jdx/mise/pull/18094)
- **(bootstrap)** pass the whole declared section to settings plugins on
writes by @jdx in [#18100](https://github.com/jdx/mise/pull/18100)
- **(bootstrap)** list outdated packages with `packages outdated` by
@jdx in [#18069](https://github.com/jdx/mise/pull/18069)
- **(bootstrap)** manage Windows services by @jdx in
[#18082](https://github.com/jdx/mise/pull/18082)
- **(bootstrap)** manage Windows users and groups by @jdx in
[#18087](https://github.com/jdx/mise/pull/18087)
- **(bootstrap)** show remote progress and brew waits in shared runs by
@jdx in [#18096](https://github.com/jdx/mise/pull/18096)
- **(bootstrap)** load conf.d folders from multiple Git repositories in
one run by @jdx in [#18072](https://github.com/jdx/mise/pull/18072)
- **(bootstrap)** allow explicitly skipping pull signature verification
by @jdx in [#18108](https://github.com/jdx/mise/pull/18108)
- **(bootstrap)** manage Windows firewall rules by @jdx in
[#18098](https://github.com/jdx/mise/pull/18098)
- **(bootstrap)** set the computer name and time zone on Windows by @jdx
in [#18101](https://github.com/jdx/mise/pull/18101)
- **(deps)** keep action tags that actions.lock covers by @jdx in
[#18033](https://github.com/jdx/mise/pull/18033)
- **(deps)** let arbitre keep the tags that actions.lock covers by @jdx
in [#18047](https://github.com/jdx/mise/pull/18047)
- **(doctor)** show the output of a failed project check with
show_output by @jdx in [#18097](https://github.com/jdx/mise/pull/18097)
- **(dotfiles)** tell local edits from source updates in `mise dot
status --json` by @jdx in
[#18067](https://github.com/jdx/mise/pull/18067)
- **(dotfiles)** prune files that left the source of a directory copy by
@jdx in [#18068](https://github.com/jdx/mise/pull/18068)
- **(env)** name each worktree's database with a worktree_name template
filter by @jdx in [#18079](https://github.com/jdx/mise/pull/18079)
- **(install)** run mise with the arguments of the install script by
@jdx in [#18055](https://github.com/jdx/mise/pull/18055)
- **(lock)** lock the common platforms with --platform common by @jdx in
[#18078](https://github.com/jdx/mise/pull/18078)
- **(mcp)** find commands by query and name the project's tasks on
connect by @jdx in [#18084](https://github.com/jdx/mise/pull/18084)
- **(nix)** warn before a flake builds a hundred packages here by @jdx
in [#17997](https://github.com/jdx/mise/pull/17997)
- **(nix)** evaluate trusted flakes with larger limits by @jdx in
[#17971](https://github.com/jdx/mise/pull/17971)
- **(nix)** download pinned sources of a trusted flake with --no-build
by @jdx in [#18028](https://github.com/jdx/mise/pull/18028)
- **(nix)** show what mise does while it prepares a flake shell by @jdx
in [#17996](https://github.com/jdx/mise/pull/17996)
- **(nix)** download public Go modules for trusted flakes by @jdx in
[#17975](https://github.com/jdx/mise/pull/17975)
- **(skills)** share skills between projects through config includes by
@jdx in [#18066](https://github.com/jdx/mise/pull/18066)
- **(upgrade)** check and upgrade the tools of tasks with
--include-task-tools by @jdx in
[#18102](https://github.com/jdx/mise/pull/18102)

### 🐛 Bug Fixes

- **(bootstrap)** remove a user and the group of the same name in one
run by @jdx in [#18015](https://github.com/jdx/mise/pull/18015)
- **(bootstrap)** keep a declared group when removing the user of the
same name by @jdx in [#18018](https://github.com/jdx/mise/pull/18018)
- **(bootstrap)** read the macOS firewall while block-all is on by @jdx
in [#18044](https://github.com/jdx/mise/pull/18044)
- **(bootstrap)** stop rewriting macOS power settings that are set or
unsupported by @jdx in [#18057](https://github.com/jdx/mise/pull/18057)
- **(bootstrap)** set the login shell in Termux on Android by @jdx in
[#18064](https://github.com/jdx/mise/pull/18064)
- **(bootstrap)** pass `mise bootstrap --dry-run` to every subcommand by
@jdx in [#18105](https://github.com/jdx/mise/pull/18105)
- **(dotfiles)** keep showing a refused publish until it can publish
again by @jdx in [#17992](https://github.com/jdx/mise/pull/17992)
- **(dotfiles)** replace the link when a directory changes from symlink
to copy by @jdx in [#18045](https://github.com/jdx/mise/pull/18045)
- **(dotfiles)** finish a pull when a tracked file changed since the
last save by @jdx in [#18046](https://github.com/jdx/mise/pull/18046)
- **(github)** stop git credential lookups from crashing at random on
macOS by @jdx in [#18077](https://github.com/jdx/mise/pull/18077)
- **(implode)** name the startup lines that still activate mise by @jdx
in [#18037](https://github.com/jdx/mise/pull/18037)
- **(install)** count the version lookup in "installed 1 tool in ..." by
@jdx in [#18039](https://github.com/jdx/mise/pull/18039)
- **(install)** leave links in shared_install_dirs alone unless the
command names the folder by @jdx in
[#18093](https://github.com/jdx/mise/pull/18093)
- **(install)** install from zip archives that link to an absolute path,
such as vlang on macOS by @jdx in
[#18111](https://github.com/jdx/mise/pull/18111)
- **(lock)** name the right environment and scope in lockfile hints by
@jdx in [#18023](https://github.com/jdx/mise/pull/18023)
- **(lock)** use each locked platform's os() and arch() in tool options
by @jdx in [#18051](https://github.com/jdx/mise/pull/18051)
- **(lockfile)** don't lock other platforms for a tool that failed to
install by @jdx in [#18031](https://github.com/jdx/mise/pull/18031)
- **(nix)** stop without a crash on Ctrl+C during an install, and clean
up after it by @jdx in [#17983](https://github.com/jdx/mise/pull/17983)
- **(nix)** say what to do when a flake shell has a package mise can't
move by @jdx in [#17991](https://github.com/jdx/mise/pull/17991)
- **(nix)** find the fonts of macOS in programs from nixpkgs by @jdx in
[#17993](https://github.com/jdx/mise/pull/17993)
- **(nix)** say how to select a developer folder if Apple's git can't
start in a flake shell by @jdx in
[#17995](https://github.com/jdx/mise/pull/17995)
- **(nix)** keep a flake shell's libraries away from mise's own git by
@jdx in [#17999](https://github.com/jdx/mise/pull/17999)
- **(nix)** check the library paths of more languages in flake shells by
@jdx in [#18010](https://github.com/jdx/mise/pull/18010)
- **(nix)** don't use a flake shell whose packages were moved or removed
by @jdx in [#18009](https://github.com/jdx/mise/pull/18009)
- **(nix)** fetch Git sources of local flake builds by @jdx in
[#17998](https://github.com/jdx/mise/pull/17998)
- **(nix)** evaluate a flake shell again after a commit if it asks for
the revision by @jdx in [#18002](https://github.com/jdx/mise/pull/18002)
- **(nix)** lock the other platforms if nixpkgs lacks a tool on one by
@jdx in [#18000](https://github.com/jdx/mise/pull/18000)
- **(nix)** say how to add a platform that mise.lock lacks by @jdx in
[#18001](https://github.com/jdx/mise/pull/18001)
- **(nix)** clean up after an interrupted build on macOS too by @jdx in
[#18024](https://github.com/jdx/mise/pull/18024)
- **(nix)** say what to do when MISE_NIX_ROOT can't be created by @jdx
in [#18032](https://github.com/jdx/mise/pull/18032)
- **(nix)** shorten the trust question of --flake and preselect No by
@jdx in [#18038](https://github.com/jdx/mise/pull/18038)
- **(nix)** flake errors say what to do next by @jdx in
[#18005](https://github.com/jdx/mise/pull/18005)
- **(nix)** say what may fail without a flake shell's LD_LIBRARY_PATH,
and how to set it by @jdx in
[#17994](https://github.com/jdx/mise/pull/17994)
- **(nix)** free the flake shells and downloads of deleted projects by
@jdx in [#18040](https://github.com/jdx/mise/pull/18040)
- **(nix)** say how to install Bubblewrap when a flake shell needs it by
@jdx in [#18048](https://github.com/jdx/mise/pull/18048)
- **(nix)** suggest `git add -f flake.lock` only if Git ignores the file
by @jdx in [#18049](https://github.com/jdx/mise/pull/18049)
- **(packages)** let Ctrl+C stop the look-up and installation of Nix
packages by @jdx in [#18012](https://github.com/jdx/mise/pull/18012)
- **(packslip)** keep a too-new release with a bad signature from
breaking latest by @jdx in
[#18050](https://github.com/jdx/mise/pull/18050)
- **(registry)** find broot 1.64 in its new archives by @jdx in
[#18080](https://github.com/jdx/mise/pull/18080)
- **(registry)** find broot on musl systems by @jdx in
[#18089](https://github.com/jdx/mise/pull/18089)
- **(skills)** fail `mise skills sync` when a declared skill cannot be
linked by @jdx in [#18020](https://github.com/jdx/mise/pull/18020)
- **(unuse)** say that a tool stays installed when nobody can confirm
its removal by @jdx in [#18030](https://github.com/jdx/mise/pull/18030)
- **(zig)** move to the next mirror when one is down or crawling by @jdx
in [#18013](https://github.com/jdx/mise/pull/18013)
- keep the exit code of `--missing` and `--dry-run-code` without a
reader by @jdx in [#17990](https://github.com/jdx/mise/pull/17990)
- stop commands from being killed at random on macOS by @jdx in
[#18081](https://github.com/jdx/mise/pull/18081)

### 📚 Documentation

- **(nix)** start with a first command and tell cleanup as one story by
@jdx in [#18042](https://github.com/jdx/mise/pull/18042)

### ⚡ Performance

- **(flake)** use the shell of the last --flake command again if nothing
changed by @jdx in [#18025](https://github.com/jdx/mise/pull/18025)
- **(nix)** keep the built packages of a flake shell after an edit by
@jdx in [#18011](https://github.com/jdx/mise/pull/18011)
- **(nix)** share local builds between a project's flake shells and
packages by @jdx in [#18041](https://github.com/jdx/mise/pull/18041)
- **(nix)** don't evaluate nixpkgs again for a platform that lacks a
tool by @jdx in [#18052](https://github.com/jdx/mise/pull/18052)

### 🧪 Testing

- **(bootstrap)** use a uid no account has in the user removal test by
@jdx in [#18056](https://github.com/jdx/mise/pull/18056)
- **(nix)** empty the log before a killed build starts by @jdx in
[#17988](https://github.com/jdx/mise/pull/17988)
- **(nix)** delete the folders of the shared package tests by @jdx in
[#18022](https://github.com/jdx/mise/pull/18022)
- delete the temporary folders of the tests by @jdx in
[#18035](https://github.com/jdx/mise/pull/18035)
- make Nix and PyPI e2e tests pass on GitHub-hosted runners by @jdx in
[#18070](https://github.com/jdx/mise/pull/18070)

### 📦️ Dependency Updates

- update jdix to 1.13.0 by @jdx in
[#17989](https://github.com/jdx/mise/pull/17989)
- make mise installable with cargo install again by @jdx in
[#18043](https://github.com/jdx/mise/pull/18043)
- update cargo-jdx dependencies by @jdx-aube-lock[bot] in
[#18029](https://github.com/jdx/mise/pull/18029)
- update jdix to 1.14.0 by @jdx in
[#18110](https://github.com/jdx/mise/pull/18110)

### Chore

- **(ci)** use hosted runners for versioned release branch pushes by
@jdx in [#18119](https://github.com/jdx/mise/pull/18119)
- **(env)** stop looking in the cache for unfinished age plugin installs
by @jdx in [#18099](https://github.com/jdx/mise/pull/18099)
- **(install)** remove the expired incomplete-install migration so
2027.1.0 builds by @jdx in
[#18092](https://github.com/jdx/mise/pull/18092)
- remove Entire's Brain from the agent setup by @jdx in
[#18085](https://github.com/jdx/mise/pull/18085)

### Ci

- **(release)** release from a fixed branch after a confirmation by @jdx
in [#17915](https://github.com/jdx/mise/pull/17915)
- take the update rules from jdx/workflows by @jdx in
[#18027](https://github.com/jdx/mise/pull/18027)
- add a workflow that checks one self-hosted runner by @jdx in
[#18054](https://github.com/jdx/mise/pull/18054)
- deploy the mise.run Worker behind a passkey by @jdx in
[#18073](https://github.com/jdx/mise/pull/18073)
- let the runner check use any runner of a machine, before it joins the
pool by @jdx in [#18075](https://github.com/jdx/mise/pull/18075)

---

This release was made from 306c27ee26676295fa5b524a42713484419235aa.
Later merges to `main` don't change it.

It is published from this branch first. Then `communique release finish
2027.1.0` merges it back with a merge commit. Don't squash or rebase it:
`v2027.1.0` has to stay part of the history.
- [buildroot/buildroot](https://github.com/buildroot/buildroot) [52](https://github.com/buildroot/buildroot/commits): package/python-iwlib: remove package

python-iwlib is unmaintained upstream: the last commit dates back to
December 2019 [1] and the last release (1.7.0) has not been followed
by any other.

It also fails to cross-compile: it uses the deprecated cffi verify()
mode, which builds the C extension with the target compiler and then
imports it into the host Python, which fails as soon as the target
differs from the host:

  ImportError: .../build/python-iwlib-1.7.0/iwlib/__pycache__/_cffi__x89ce3654x8235dda6.cpython-314-x86_64-linux-gnu.so: wrong ELF class: ELFCLASS32

So drop the package and add a legacy entry.

[1] https://github.com/nhoad/python-iwlib/commits/master/

Fixes:
https://autobuild.buildroot.org/results/c5553cd71935d29fd8ca52e1392b1ec9a540ed56

Assisted-by: Claude:claude-opus-5-5
Signed-off-by: Yegor Yefremov <yegorslists@googlemail.com>
Signed-off-by: Thomas Petazzoni <thomas.petazzoni@bootlin.com>
- [earendil-works/pi](https://github.com/earendil-works/pi) [45](https://github.com/earendil-works/pi/commits): fix(pi-roam): a key typed in a session no longer has WebKit check the whole conversation

Two rules had a `*` inside their `:has()`, so WebKit checked them anew against the session's
elements for each key. Both name the class now: the frame asks for the dock in `.stripChat`,
where a phone's Chat is always drawn, and the row below the composer for its `.entry`s, its only
children. Typed through the editor in WKWebView on macOS 26.4, a key took 6 ms instead of 16 at
13,191 elements, 4 instead of 6 at 1,509.

The frame's rule got more specific by that, so the one for a shown view repeats `.frame`: a
session's frame drawn inside a view would otherwise take the outer frame's room at its foot.

for #13943: what streaming costs stays open.
- [highlightjs/highlight.js](https://github.com/highlightjs/highlight.js) [34](https://github.com/highlightjs/highlight.js/commits): fix(php): highlight the backing type of an enum (#4998)

* fix(php): highlight the backing type of an enum

`enum` also starts an enum only before a name, so `$table->enum('suit')`
no longer opens a class header.

Split from #4914.

Assisted-by: Claude Code

* refactor(php): simplify ENUM_BACKING_TYPE to int|INT|string|STRING

Mixed-case forms like StRiNg are pathological; lowercase and
full-uppercase cover real code.

* refactor(php): name the enum declaration lookahead

Build ENUM_BEGIN from ENUM_TRIVIA with regex helpers instead of
one opaque literal. Same accepted inputs, verified by markup tests.

Assisted-by: Muse Glimmer 1.5

* refactor(php): drop comment trivia from the enum declaration lookahead

Only whitespace may stand between enum and its name now, matching
Prism. Comments between the two fall back to plain keyword/comment
highlighting; comments after the colon are unaffected.

Assisted-by: Muse Glimmer 1.5

* refactor(php): drop the class wrapper, flatten enum declarations

Enum declarations are now flat multi-match rules (keyword + title.class,
backing type as keyword). The class/interface/trait mode keeps its
header handling but emits no outer class span; header titles use
title.class on the spot.

Assisted-by: Muse Glimmer 1.5

* fix(php): keep uppercase backing types and qualified implements titled

Backing-type variants now cover whitespace and comments around the
colon. INHERITANCE is a mode so qualified names, line breaks, and
comments in the list keep title.class scope per name segment.

Assisted-by: Muse Glimmer 1.5

* fix(php): keep enum header modes bounded to declarations

Assisted-by: GPT-6.2 Sol

* refactor(php): restore flat enum multi-match, one comment before name

Repeated comments between enum and its name are purposely not
supported and fall back to the plain keyword rule.

Assisted-by: Muse Glimmer 1.5

* fix(php): compose optional spacing and comments in enum headers

Allow whitespace before the colon in comment variants, a line break
after a pre-name comment, and guard enum/implements against
->, ::, and qualified-name prefixes.

Assisted-by: Muse Glimmer 1.5

* fix(php): guard enum and inheritance against member access

Require a word boundary after extends/implements and use a
trivia-skipping lookbehind so ->, ::, and qualified prefixes defeat
the declaration match even with whitespace or comments in between.

Assisted-by: Muse Glimmer 1.5

* refactor(php): multi-match inheritance with fixed-width member guards

Drop the inheritance mode and the trivia-skipping lookbehind.
Comments in implements lists are not handled; the list is one
title.class span including commas.

Assisted-by: Muse Glimmer 1.5

* fix(php): use whitespace lookbehinds for member-access guards

(?<!->\s*) / (?<!::\s*) cover the no-space, multi-space, and
newline-indented spellings that the single-character guard missed.

Assisted-by: Muse Glimmer 1.5

* refactor(php): inheritance as a title mode, not one span

Each name segment gets its own title.class span; backslashes and
commas stay plain. Member-access guards unchanged.

Assisted-by: Muse Glimmer 1.5

* refactor(php): trailing \s boundary for extends/implements

A comment directly after the keyword with no whitespace
(implements/* c */ HasLabel) is purposely not supported.

Assisted-by: Muse Glimmer 1.5

* refactor(php): ASCII separator for extends/implements boundary

[ \t\n] instead of \s; \r is stripped by core normalization.

Assisted-by: Muse Glimmer 1.5

* Simplify PHP enum declaration variants

---------

Co-authored-by: Josh Goebel <me@joshgoebel.com>
- [linux-can/can-utils](https://github.com/linux-can/can-utils) [23](https://github.com/linux-can/can-utils/commits): asc2log: support UTF-8 locales and systems without locales

To parse the date in the ASC logfile the locales 'de_DE' and 'en_US' were
required, which are the ISO-8859-1 variants. Today's systems usually only
provide 'de_DE.UTF-8' and 'en_US.UTF-8' (if any). In this case the current
time was used instead of the date in the logfile.

Try the UTF-8 locales too and finally use the C locale, which is always
available and supports the English names.

Assisted-by: Claude Opus 5.6
Signed-off-by: Oliver Hartkopp <socketcan@hartkopp.net>
- [Y2Z/monolith](https://github.com/Y2Z/monolith) [15](https://github.com/Y2Z/monolith/commits): Only follow redirects of the wanted URL when needed
- [daijro/camoucat](https://github.com/daijro/camoucat) [12](https://github.com/daijro/camoucat/commits): Merge pull request #1330 from daijro/autoupdate/firefox-162.0.2

Update to Firefox 162.0.2
- [jmoiron/sqlx](https://github.com/jmoiron/sqlx) [10](https://github.com/jmoiron/sqlx/commits): Add Tx.NamedQueryContext and more named query tests (#580)
- [meta/muse-gadget-sdk](https://github.com/meta/muse-gadget-sdk) [10](https://github.com/meta/muse-gadget-sdk/commits): linux: skip padding-only RTP in the Opus receive path (#1061)

* linux: skip padding-only RTP in the Opus receive path
- [RfidResearchGroup/proxmark3](https://github.com/RfidResearchGroup/proxmark3) [10](https://github.com/RfidResearchGroup/proxmark3/commits): hf mfu dump: no ASCII mirror warning if the tag mirrors nothing

The warning also showed when the mirror bits are set but the mirror
page is below 4, and when only the NFC counter mirror is set and the
counter is disabled. The tag sends its memory in both cases, same
checks as in hf mfu info.

Co-Authored-By: Claude Mythos 5.2 <noreply@anthropic.com>
- [kirmisaki/FrameFilm](https://github.com/kirmisaki/FrameFilm) [9](https://github.com/kirmisaki/FrameFilm/commits): feat(framefilm): FILM 页面旋转按钮支持四档循环
- [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) [8](https://github.com/THU-MAIC/OpenMAIC/commits): docs: define testing expectations for coding agents (#3014)

## Summary

Document when contributors and reviewers should add unit tests. This PR
is AI-assisted.

## Changes

- Add a Testing section to `AGENTS.md` before the Windows guidance.
- Define the regressions that justify unit tests and the expected
verification for application, CLI, and UI changes.

## Type of Change

- [x] Documentation update

## Verification

- Compared the new section with the approved wording and confirmed that
`AGENTS.md` is the only changed file.
- Ran `git diff --check` and Prettier 3.8.1 on `AGENTS.md`.
- Left the full lint, typecheck, and test suite to CI for this
documentation-only change.

## Checklist

- [x] I have reviewed the diff.
- [x] I have updated the relevant documentation.
- [dtolnay/thiserror](https://github.com/dtolnay/thiserror) [7](https://github.com/dtolnay/thiserror/commits): Release 2.0.31
- [fishjar/kiss-translator](https://github.com/fishjar/kiss-translator) [7](https://github.com/fishjar/kiss-translator/commits): fix(rules): save and match HTTP(S) site rules with URL host pattern (#1650)

* fix(rules): save and match HTTP(S) site rules with URL host pattern

* fix(rules): drop non-matching apex wildcard and inherit legacy personal rule on popup save

* fix(rules): only inherit covering personal rules and keep narrower rules ahead

* fix(rules): update matched site rules in place and respect legacy case sensitivity

* refactor(rules): simplify site rule save with in-place exact and legacy-host updates
- [kofrasa/mingo](https://github.com/kofrasa/mingo) [7](https://github.com/kofrasa/mingo/commits): fix($indexOfArray): return -1 when value is not found with non-zero start (#687)
- [Rockbox/rockbox](https://github.com/Rockbox/rockbox) [7](https://github.com/Rockbox/rockbox/commits): x1600: UART:  Add TX DMA support, add in tx_timeout/rx_timeout variations

Structurally identical to the x1000 uart code now.  No reason why
we can't just merge the two, honestly..

Change-Id: Id02400825c8b09b211cc9e44ced6f4ee4362b62e
- [huggingface/AnyLanguageModel](https://github.com/huggingface/AnyLanguageModel) [6](https://github.com/huggingface/AnyLanguageModel/commits): Run time-limited test work ahead of other tests (#535)
- [espressif/esp-idf](https://github.com/espressif/esp-idf) [4](https://github.com/espressif/esp-idf/commits): Merge branch 'bugfix/ai_review_fixes_1.10.0' into 'master'

fix(nimble): Enforce configured SM level on selected pairing method

See merge request espressif/esp-idf!56847
- [eternnoir/pyTelegramBotAPI](https://github.com/eternnoir/pyTelegramBotAPI) [4](https://github.com/eternnoir/pyTelegramBotAPI/commits): Merge pull request #2699 from charlie-morrison/async-get-my-commands

Make the arguments of the async get_my_commands optional
- [TactilityProject/Tactility](https://github.com/TactilityProject/Tactility) [4](https://github.com/TactilityProject/Tactility/commits): Use registered text fonts in themes (#912)
- [Developer-Y/cs-video-courses](https://github.com/Developer-Y/cs-video-courses) [3](https://github.com/Developer-Y/cs-video-courses/commits): Add NYU CS-GA 3033 (SP22) (#579)
- [gperftools/gperftools](https://github.com/gperftools/gperftools) [3](https://github.com/gperftools/gperftools/commits): drop now unused glob.h detection

Removal of old heap profiles uses readdir() now, so nothing checks
HAVE_GLOB_H anymore.

Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com>
- [adafruit/Adafruit_Blinka](https://github.com/adafruit/Adafruit_Blinka) [2](https://github.com/adafruit/Adafruit_Blinka/commits): Merge pull request #1190 from makermelissa-ai-assistant/retire-website-board-publishing

Retire Blinka-side website board data publishing
- [anthropics/claude-code](https://github.com/anthropics/claude-code) [2](https://github.com/anthropics/claude-code/commits): chore: Update mods/
- [cherry-embedded/CherryUSB](https://github.com/cherry-embedded/CherryUSB) [2](https://github.com/cherry-embedded/CherryUSB/commits): fix(ci): bind hpm sdk to v1.13.0

Signed-off-by: sakumisu <1203593632@qq.com>
- [databendlabs/openraft](https://github.com/databendlabs/openraft) [2](https://github.com/databendlabs/openraft/commits): feat: membership: provide retry-safe learner promotion

# Summary

Add an operator workflow that admits learners, waits for replication,
and promotes them against the current committed membership.

# Details

Retry /promote-learners with the intended IDs, not a replacement voter
set. Report committed admission and uniform membership separately from
catch-up, joint membership, rejection, and an unknown write outcome.

Guard the derived voter edit with LastMembershipLogId and the observed
leadership. Resume only a matching joint config; leave unrelated joint
changes to their owners. Jepsen bootstrap uses the same workflow and
keeps track of admitted IDs so it does not re-add them on retry.

Fixes: #2914
- [herdrdev/herdr-core](https://github.com/herdrdev/herdr-core) [2](https://github.com/herdrdev/herdr-core/commits): fix(network): remove departing admins from the herd
- [libvips/libvips](https://github.com/libvips/libvips) [2](https://github.com/libvips/libvips/commits): magick6load: fix DEBUG build
- [OpenEPaperLink/Tag_FW_nRF52811](https://github.com/OpenEPaperLink/Tag_FW_nRF52811) [2](https://github.com/OpenEPaperLink/Tag_FW_nRF52811/commits): OEPL2 0249: battery type (BATTERY, identify TLV 19); what pictures cost (identify TLV 1A); a bigger identify buffer

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01GG9KjtxTaJoSLw51A9WCJY
- [alibaba/open-code-review](https://github.com/alibaba/open-code-review) [1](https://github.com/alibaba/open-code-review/commits): feat(cli): show analysis elapsed time in text and JSON output (#2562)
- [awesomedata/awesome-public-datasets](https://github.com/awesomedata/awesome-public-datasets) [1](https://github.com/awesomedata/awesome-public-datasets/commits): Update README sha: 7945f3af7dcc9dd3c315e37896227c6e27874398
- [biliup/biliup](https://github.com/biliup/biliup) [1](https://github.com/biliup/biliup/commits): perf(docker): copy build artifacts after static Chromium and FFmpeg layers (#1982)
- [bojand/ghz](https://github.com/bojand/ghz) [1](https://github.com/bojand/ghz/commits): Refresh certificates
- [dfu-programmer/dfu-programmer](https://github.com/dfu-programmer/dfu-programmer) [1](https://github.com/dfu-programmer/dfu-programmer/commits): Merge pull request #124 from dfu-programmer/dependabot/npm_and_yarn/test-harness-e0387f4a3b

Bump the test-harness group with 3 updates
- [FreeRTOS/FreeRTOS](https://github.com/FreeRTOS/FreeRTOS) [1](https://github.com/FreeRTOS/FreeRTOS/commits): Remove queue set members before deleting them in queue_in_set and semaphore_in_set tests (#1459)
- [jiangotto/Pomo](https://github.com/jiangotto/Pomo) [1](https://github.com/jiangotto/Pomo/commits): Guard CKV pulses, latch neutral source data on shutdown and build the board LP image

Derive gate pulses from panel limits. Finish the last row before shutting down and keep a separate clamp on lost video. Validate panel timing and the routed Lane 0 pins before publishing Pomo-LP.fs.
- [KOP-XIAO/QuantumultX](https://github.com/KOP-XIAO/QuantumultX) [1](https://github.com/KOP-XIAO/QuantumultX/commits): Expand filter and subscription arguments, refine relay rules and preserve Loon script parameters
- [lancedb/lancedb](https://github.com/lancedb/lancedb) [1](https://github.com/lancedb/lancedb/commits): chore: update lance dependency to v17.0.0-beta.9 (#7760)

Updates the Rust workspace and Java lance-core to [Lance
v17.0.0-beta.9](https://github.com/lance-format/lance/releases/tag/v17.0.0-beta.9)
and pins Python tests to pylance 17.0.0b9.

The IVF-HNSW-SQ row-order test supplies a decoded-size estimate for its
in-memory shuffle partition. The Rust and Python Blob tests check the
missing count and ID in Lance's diagnostic for deleted stable row IDs.

Lance beta.9 chose a full scan when the indexed delete test's original
`IN` list touched all 64 BTree pages, yielding zero index comparisons.
The test now spreads values across the first half of the table and
checks index work at runtime. The spread covered 32 pages and produced
131,072 comparisons, compared with 4,096 for the clustered predicate.
The spread-to-clustered allocation ratio on the current thread was
1.019. Two instrumented negative controls that rematerialized the `IN`
list per page failed the 1.5 limit with ratios of 2.648 and 1.872.

---------

Co-authored-by: Xuanwo <github@xuanwo.io>
- [OpenEPaperLink/OpenEPaperLink](https://github.com/OpenEPaperLink/OpenEPaperLink) [1](https://github.com/OpenEPaperLink/OpenEPaperLink/commits): Update newproto.cpp
- [panva/jose](https://github.com/panva/jose) [1](https://github.com/panva/jose/commits): fix(jwks): isolate custom fetch headers across reloads
- [sonocotta/esp32-audio-dock](https://github.com/sonocotta/esp32-audio-dock) [1](https://github.com/sonocotta/esp32-audio-dock/commits): Build ESPHome factory firmware
- [urob/zmk-config](https://github.com/urob/zmk-config) [1](https://github.com/urob/zmk-config/commits): Drop support for Intel Macs

Nix no longer provides installers and binaries for x86_64-darwin, and
Nixpkgs 26.05 is the last release to support it.