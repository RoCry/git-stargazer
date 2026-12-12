# Recent Activity in Starred Repositories
_169 active repos with 4313 new commits_

## [ai](https://github.com/topics/ai)
- [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) [929](https://github.com/NousResearch/hermes-agent/commits): perf(desktop): a redesign copy resolver answers from its cache before rebuilding pack layers

Review follow-up: the version check now runs first, and the no-pack result is
cached too, so a sidebar render that reads a copy module once per row does no
pack walking until a pack arrives or leaves.
- [BasedHardware/omi](https://github.com/BasedHardware/omi) [539](https://github.com/BasedHardware/omi/commits): feat(pushd custody): C0 engine-tagged producer proof, exact-image admission and C3 gates (dark) (#28149)

## Summary

This PR implements pushd session custody **C0** and the **C3 startup
gates**, as dark code (custody design rev 5, accepted on SCA-8598;
implementation is SCA-8610, under parent SCA-8182). Nothing changes in
production when it merges:
- the coverage key stays `pusher`, which is today's exact pod query;
- there is no producer-proof floor file, and
`PRODUCER_PROOF_FLOOR_REQUIRED` is `"0"`;
- pushd stays at 0 replicas and 0% traffic, and its chart renders no
custody.

David's 2026-12-11T19:01Z ruling authorizes parallel dark changes while
`backend-go/deploy/pushd` stays dark. The rollback is to keep pushd at 0
replicas and 0% traffic, and to revert this PR.

## Review guide (one commit per concern)

1. **`7738aba` Producer proof contract 2** (`record_producer_proof.py`,
`record_seal_sweeper.py`, cluster repair, chart):
- A token's `producer_engine` decides how it is judged. A missing field
means `pusher`, and `pushd` is allowed. Any other value is never dead.
- A pushd token can reach the pod-absent or restarted branch only when
the proof's own reader recorded coverage that includes `pushd` (a
private `_ReaderCoverage`). Legacy, file, stale, partial, foreign and
hand-built proofs therefore hold it.
- `read_producer_pod_proof` replaces `read_pusher_pod_proof` at every
call site.
- It queries `app.kubernetes.io/name in (pusher,pushd)` only under
`RECORD_PRODUCER_PROOF_COVERAGE=pusher,pushd`. The chart value
`recordProducerProof.coverage` defaults to `pusher` and refuses any
other value.
2. **`87f805f` + `2bb2374` Exact-image admission** (`gcp_diarizer.yml`,
`.github/scripts/admit_producer_proof.py`,
`.github/scripts/producer_proof_contract_probe.py`):
- Prod batch-worker builds get `actions/attest-build-provenance`. This
is a new job permission, `attestations: write`; see the open questions.
- A sparse checkout of `github.workflow_sha` holds the floor file, the
admission script and the probe.
- A new `proof` step runs before every image write. It covers the Helm
rebuild or digest promotion and preserve-live forward, rollback and
dry-run. Each write step requires `steps.proof.outcome == 'success'`.
- On the Helm path the trusted script renders the release itself, with
the deploy's exact `helm template` arguments. Every rendered image is
admitted, so the independent `recordSealRepair.imageDigest` pin is
included.
- The preserve-live dry-run safety harness (`test_worker_image_only.py`)
still holds:
     - attestation is excluded from dry-run;
     - write steps keep the dry-run exclusion as their last conjunct;
- the reviewed pins are regenerated. Only the new trusted checkout, the
new proof step and the dry-run step's condition changed content; every
other entry is renumbered.
   - While the floor exists, each distinct digest is checked in order:
     1. the attested main build;
     2. the digest-bound labels;
3. the revision is a commit on `origin/main` whose tree equals
`omi.release.tree`;
4. the probe passes inside the exact image (`--network none
--read-only`).
- The probe must return every release case R1–R5 and every hold case
H1–H10. It must also pass both selector checks and both static call-site
checks.
3. **`f7986af` pushd C3 gates** (`cmd/pushd/custody_gate.go`;
`adapters.go` gains one call):
- `PUSHD_CUSTODY=live` refuses to start unless
`RECORD_PRODUCER_PROOF_COVERAGE=pusher,pushd`.
- It also refuses the five Python custody flags that pushd does not
port.
   - This commit also updates the contract doc and adds a change note.
4. **`c5e8283` + `4c9209c` Rollback inventory**:
- Every `record_upload_sessions` write adds `**pushd_marker_patch(row,
sessions)` beside its literal key. That writes
`record_pushd_tokens_held` in the same transaction while a pushd token
remains, and deletes it otherwise. Rows that never held a pushd token
are written exactly as before.
   - An AST test refuses any token-map writer without the marker.
   - The lifecycle writer registry is unchanged.
- `pushd_rollback_ready` is the 24 h zero gate. It never takes a gauge
as input.
- The coverage env read lives in `config/record_seal_rules.py`, beside
`RECORD_TOKEN_LEASE_*`.

## Staged activation (not in this PR)

1. C0 `SERVING:` receipt: Release runs `admit_producer_proof.py live` on
`ro-prod`.
2. The 24 h readback.
3. The floor PR adds `producer-proof-floor.json` (`{"min_contract": 2}`)
and flips `PRODUCER_PROOF_FLOOR_REQUIRED` to `"1"` in the same diff. The
floor is permanent.
4. The coverage key moves to `pusher,pushd`.
5. C3 runs live custody.

## Not in this PR

- **C1 (window buffering) and C2 (the `pushdrecord` token adapter)** do
not exist on main, so the C3 session wiring (`custody_session.go`,
`drain_registry.go`) cannot be built yet. That wiring also covers crash
and order rows 1, 5, 9 and 11, the idle-lease and unknown-outcome
shutdown tests, and the RSS and reads harness. The coverage-key refusal
ships here, so whichever slice adds minting inherits it.
- **Inventory reader:** the hourly inventory count query, its
collection-group index, the reconcile and the operator script. They
first matter once C2 can mint a pushd token, and the index is a
Release-applied Firestore change.

## Tuning

New knobs, no capacity change, in record_pushd_rollback.py:
MAX_GAP_SECONDS new: 4500 (75 min), WINDOW_SECONDS new: 86400,
FINAL_CHECK_SECONDS new: 600. In admit_producer_proof.py:
PROBE_TIMEOUT_SECONDS new: 900 per digest. All are the custody rev 3/4
values; none runs in production until the rollback gate is used.

## Product invariants

- INV-DATA-1: no production data-plane routing changes. Admission is
unchanged while the floor is absent.

## Failure class

Failure-Class: none

`2bb2374` is a `fix:` only for ratchet maintenance inside this PR. It
fixes no shipped defect.

## Test plan

- `bash test.sh --changed` (474 files) under `omi-heavy` on m5. It
surfaced three guard failures at `c5e8283`: `test_flag_budget`,
`test_batch_stage_env_ratchet` and `test_lifecycle_state_table_writers`.
`4c9209c` fixes them. The 88 affected files then pass, including those
three guards, every `test_record_*`, `test_pusher_record_*` and
`test_lifecycle*` file, and the chart, env-validator, probe and
admission tests.
- New: `test_producer_proof_contract_probe.py` (10),
`test_admit_producer_proof.py` (39), `test_record_pushd_rollback.py`
(14), plus 18 contract-2 cases in `test_record_producer_proof.py`.
- `go test -race ./cmd/pushd/`: ok.
- `actionlint .github/workflows/gcp_diarizer.yml`: clean.
- `run_checks.py --lane ci --tier all` (the full CI manifest, 61 checks)
passes locally at the head. That includes `worker-image-only-tests`,
`worker-env-primary-tests`, `dead-code-ratchet`,
`listen-epoch-writer-inventory` and
`conversation-lifecycle-write-guard`.
- `helm template` (prod values): renders
`RECORD_PRODUCER_PROOF_COVERAGE: "pusher"` on the sweeper and repair
CronJobs, renders the dual value when it is set, and refuses `pushd`.
- The probe on this tree, offline, matches the expected table exactly.
The vendored pre-C0 module (`734e34a7da5`), always-held, always-dead,
pusher-only-reader and partial-revert fixtures each mismatch.

## Open questions for review

1. `attestations: write` on the deploy job is a GitHub token permission
with no cloud access. Rev 4 flagged it for David in case it counts as an
access change under R-20261022-01.
2. The coverage key is a batch-worker chart value. pushd reads the same
environment name. The design named the `prod-omi-backend-config`
configmap, but the repair CronJobs take explicit chart env, so both
charts must set the key together.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

## SCA-8631: input validation before registry writes (fix at `75b58c31`)

The provenance job built, pushed and attested an image before the deploy
job rejected a dispatch. A standard prod
preserve-live dispatch with a baseline, a rollback receipt and no
explicit prior digest passed the narrower
provenance guard.

Both jobs now run one validator,
`.github/scripts/validate_deploy_inputs.sh`, from a `${{
github.workflow_sha }}`
checkout before the first registry write; the deploy job's inline copy
is gone. The workflow contract tests execute
that script (`test_worker_image_only.py` 90,
`test_worker_env_primary.py` 25, `test_worker_depth_only.py` 13, all
passing locally) and their dry-run step inventories are re-pinned for
the added checkout and the Validate step's new
position. `backend/tests/unit/test_deploy_input_validation.py` pins the
rejected dispatch (it exits 1 before any
push) plus validator-before-`Build and push`/`Attest` ordering.
- [openclaw/openclaw](https://github.com/openclaw/openclaw) [384](https://github.com/openclaw/openclaw/commits): fix(ui): start a goal from a pasted-text card (#219187)

Co-authored-by: daniel-lxs <57051444+daniel-lxs@users.noreply.github.com>
- [unslothai/unsloth](https://github.com/unslothai/unsloth) [234](https://github.com/unslothai/unsloth/commits): TP / EP uneven expert split: build only the local padded shard (#23098)

* TP / EP uneven expert split: build only the local padded shard

An uneven split (experts not divisible by the tp / ep size) concatenated a
zero padded copy of the whole expert stack before slicing this rank's shard.
Copy only this rank's experts into the local buffer and zero only its padding
tail; the DTensor keeps the padded global shape and layout tags. Bitwise the
same local shards for the stack, lora_A and both lora_B layouts.

* Reduce comments
- [kortix-ai/CompanyOS](https://github.com/kortix-ai/CompanyOS) [209](https://github.com/kortix-ai/CompanyOS/commits): chore(security): record connector fixture scanner false positive (KRTX-5722) (#14386)

## Review in 60 seconds

- Record one exact historical Gitleaks fingerprint for the account-token
row UUID in the stubbed connector streaming test from #14347.
- The ID is not a bearer credential or signed caller header. The test
executor returns a canned stream without authenticating. The scanner
rule, fixture, and deployed behavior stay unchanged.

**Risk:** Low and reversible. The exception names one commit, file,
rule, and line. No path-wide or rule-wide exception.

**Verified:** Gitleaks 8.30.1 reported the single match before the fix
and none after it; the final commit also passed the full release-range
scan. The existing fingerprint regression and focused connector tests
passed.

suna-skills: worktree, testing, learnings, contributing, create-pr,
kortix-release

## Demo video

No demo video: code-only scanner data change.

## Quick verification

Outcome: the release scan ignores just the confirmed historical
test-fixture match. Closes KRTX-5722.

### How was this tested?

Fresh proof at head `3fef1c58`, with dev `e71e4dd` merged in. The
single-file repair is unchanged. The full redacted scan passed with
Gitleaks 8.30.1.

```text
$ gitleaks git --log-opts="origin/prod..HEAD" --redact --no-banner
176 commits scanned.
no leaks found
$ git diff --check origin/dev...HEAD
exit 0
```

Earlier results below are from before the base refresh. Hosted
authorization remains pending.

```text
$ gitleaks git --log-opts='origin/prod..HEAD' --redact=100 --no-banner
# Before the fix (exit 1)
167 commits scanned.
leaks found: 1
# With the exact fingerprint (exit 0)
167 commits scanned.
no leaks found
# At the final commit (exit 0)
168 commits scanned.
no leaks found

$ pnpm --dir tests test:unit gitleaks-ignore
 Test Files  1 passed (1)
      Tests  2 passed (2)

$ cd apps/api && bash scripts/test.sh src/connectors/kortix-agent/kortix.test.ts
 14 pass
 0 fail
Ran 14 tests across 1 file.
```

`git diff --check` passes. No runtime, package typecheck, application
stack, or deployed behavior is touched; the real scanner is the relevant
surface. Scheduled G9 is pending.

Self-review: 0 items found and fixed; the single reported fingerprint
matches the exact historical fixture, without changing detection logic.

ponytail: full · review: Lean already. Ship. · markers: 0

model=kortix/codex/gpt-6.1-sol route=nonvisual reason=release-train

<!-- codesmith:footer -->
---
<a
href="https://dashboardbackend.blacksmith.sh/track/run-proof?expires=1799650096&installation_model_id=434224&pr_number=14386&ref=codesmith_pr_footer&repository=kortix-ai%2FCompanyOS&return_to=https%3A%2F%2Fgithub.com%2Fkortix-ai%2FCompanyOS%2Fpull%2F14386&variant=prove_it_works&signature=874af4e35bef9cdb8656936be84c794882e7159a8183bcb2916e0660b3057c0d"><picture><source
media="(prefers-color-scheme: dark)"
srcset="https://pr-comments-assets.blacksmith.sh/codesmith/proof-prove-it-works-v2-dark.svg"><source
media="(prefers-color-scheme: light)"
srcset="https://pr-comments-assets.blacksmith.sh/codesmith/proof-prove-it-works-v2-light.svg"><img
alt="Prove it works"
src="https://pr-comments-assets.blacksmith.sh/codesmith/proof-prove-it-works-v2-dark-3x.png"
width="129" height="28"></picture></a>
<sup><a
href="https://app.blacksmith.sh/kortix-ai/codesmith/CompanyOS/pr/14386?autoLogin=true&ref=codesmith_pr_footer">Open
in [code]smith</a> · Need help on this PR? Tag
<code>@codesmith-bot</code> with what you need.</sup>

<!-- codesmith:autofix:disabled -->
<!-- /codesmith:footer -->

Co-authored-by: Kortix Agent <292857086+agent-kortix@users.noreply.github.com>
- [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code) [103](https://github.com/QwenLM/qwen-code/commits): feat(web-shell): show recorded autofix PR watch activity and fix outcomes (#20083)

* feat(web-shell): show recorded autofix PR watch activity and fix outcomes

Co-authored-by: Qwen-Coder <qwen-coder@alibabacloud.com>

* fix(autofix-pr): preserve valid lastFix and pin review-flagged activity guards

Co-authored-by: Qwen-Coder <qwen-coder@alibabacloud.com>

---------

Co-authored-by: Qwen-Coder <qwen-coder@alibabacloud.com>
- [t8y2/dbx](https://github.com/t8y2/dbx) [59](https://github.com/t8y2/dbx/commits): fix(query): match dialect-folded result labels for editable Oracle queries (#16690) (#16704)

* fix(sql): track quoted result labels in editable query analysis

* fix(query): match dialect-folded result labels for editable Oracle queries

* test(query): cover Oracle case-folded projections alongside qualified star

* fix(query): preserve unquoted aliases for quoted columns

---------

Co-authored-by: zipg <4047349+zipg@users.noreply.github.com>
- [google/adk-python](https://github.com/google/adk-python) [23](https://github.com/google/adk-python/commits): fix: resolve toolset credentials before resuming a paused tool call

Merge https://github.com/google/adk-python/pull/7941

The `auth` and `request_confirmation` request processors list the agent's
tools to resume a paused call, but they run before `toolset_auth`, which was
the only place that put a toolset's credential into the invocation. An
authenticated toolset (for example `McpToolset` with an `auth_scheme`) was
therefore listed without its credential on resume, so an approved or
credential-answered call failed as an unknown tool. Both processors now
resolve available toolset credentials, without requesting any, before listing.

This failed whenever the resume reached a toolset with no tool list cached for
the paused invocation: one built by another process or replica, one created
with `disable_invocation_cache=True`, or a shared one that listed its tools for
another invocation since the pause, such as another session's turn on the same
agent. A toolset caches the list of only the latest invocation that listed it.

The resumed call still fails if the toolset's credential cannot be resolved in
the resuming invocation. A credential the user supplied for a toolset outlives
its invocation only through a credential service, and `Runner` has none by
default. The confirmation error, or a logged warning for a credential answer,
then names the toolset that has no credential.

PiperOrigin-RevId: 1042656839
- [openai/openai-agents-python](https://github.com/openai/openai-agents-python) [14](https://github.com/openai/openai-agents-python/commits): fix(approvals): recheck shell and patch tools when resuming a run (#6692)
- [langgenius/dify](https://github.com/langgenius/dify) [8](https://github.com/langgenius/dify/commits): test(api): build PGVector through its constructor in unit tests (#48390)
- [github/spec-kit](https://github.com/github/spec-kit) [6](https://github.com/github/spec-kit/commits): fix(extensions): show installed version and disabled state in extension info (#5817)

* fix(extensions): show installed version and disabled state in extension info

For an installed extension that is also in a catalog, `extension info`
printed the catalog entry's version in the header and never said the
extension was disabled, while `--json` reported both correctly. Read the
version and enabled state from the registry, show an update hint only
when the catalog version is newer, warn on a corrupted registry entry
instead of falling back to the catalog version, and show the disabled
state for local-only extensions too.

Assisted-by: Claude Code (model: claude-opus-5-5, autonomous)

* test(extensions): cover update hint for discovery-only catalogs

Assisted-by: Claude Code (model: claude-opus-5-5, autonomous)
- [pykeio/ort](https://github.com/pykeio/ort) [6](https://github.com/pykeio/ort/commits): fix: gracefully handle really long EP names
- [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) [4](https://github.com/google-gemini/gemini-cli/commits): fix(core,cli): validate Vertex region format and workspace .env loading (#30760)
- [google/magika](https://github.com/google/magika) [4](https://github.com/google/magika/commits): Merge pull request #1663 from google/ci/allow-google-github-actions

ci: add google-github-actions to ALLOWED_OWNERS in check_gh_actions.py
- [lutzroeder/netron](https://github.com/lutzroeder/netron) [4](https://github.com/lutzroeder/netron/commits): Update ONNX script
- [oraios/serena](https://github.com/oraios/serena) [4](https://github.com/oraios/serena/commits): cli/mcp: add --headless to start-mcp-server (applies with_headless_mode_overrides)

Conflicts:
	src/serena/cli.py
	src/serena/mcp.py
- [screenpipe/screenpipe](https://github.com/screenpipe/screenpipe) [4](https://github.com/screenpipe/screenpipe/commits): Preserve fresh macOS screenshot streams during recovery (#8198)
- [docling-project/docling](https://github.com/docling-project/docling) [2](https://github.com/docling-project/docling/commits): fix(latex): keep ties, dashes and quotes typed as ~ -- --- `` '' (#5578)

* fix(latex): keep ties, dashes and quotes typed as ~ -- --- `` ''

pylatexenc parses ~, --, ---, ``, '', !` and ?` as specials nodes, not as
characters. Neither node loop handled specials, so they were dropped:
"Fig.~1" became "Fig.1", "pages 1--5" became "pages 15", an em dash
vanished, and ``quoted'' lost its quotes. Most arXiv sources use all of
these.

A tie now becomes a space, as the metadata handler already does for
author names; the other specials become the characters LaTeX typesets
(en and em dashes, curly quotes, inverted ! and ?). & stays dropped: it
separates table cells and the table parser handles it.

Regenerated the LaTeX reference data. The only changes are the restored
spaces, dashes and quotes (and the itxt/dclg layout that follows from
them).

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
Signed-off-by: Finjineersdev <167119127+Finjineersdev@users.noreply.github.com>

* fix(latex): keep specials inside macro arguments and table cells

Review follow-up. _nodes_to_text, which macro arguments (\textbf{...},
\emph{...}) and table cells go through, also skipped specials nodes, so
"\textbf{pp.~2--3}" and a cell "Fig.~1" still lost them.

The helper now returns the text (_specials_to_text) and all three node
loops use it. A label of only an en or em dash (\item[--], \item[---])
sets a dash bullet, so it is not read as a description term.

Extended the test with a macro argument and a table, and regenerated the
LaTeX reference data: again only restored spaces, dashes and quotes.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
Signed-off-by: Finjineersdev <167119127+Finjineersdev@users.noreply.github.com>

---------

Signed-off-by: Finjineersdev <167119127+Finjineersdev@users.noreply.github.com>
Signed-off-by: Peter Staar <taa@zurich.ibm.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Peter Staar <taa@zurich.ibm.com>
- [obra/superpowers](https://github.com/obra/superpowers) [1](https://github.com/obra/superpowers/commits): Release v7.1.0: fewer brainstorming questions, quicker small fixes, safer worktree cleanup (#2792)

* Templates: require a human-written summary and the filer's instructions

Agent-filed issues and PRs arrive with no human fingerprint and no
record of what the agent was told to do. The three issue templates now
carry, right after the duplicate-search checkbox, a "Who's filing"
section asking who the filer is and what their human partner asked for,
and a "Human-authored summary" under 200 words that a human writes in
their own words. The PR template gets the same summary and a line for
the partner's instructions under its existing "Who is submitting"
table. The bug report also asks how the "does not reproduce without
Superpowers" checkbox was verified.

The PR template, AGENTS.md, and the README now say agent-written PRs
that fix issues filed by someone else are not accepted unless a
maintainer asked for one, including when the partner hit the same
problem: the report goes on the existing issue instead. AGENTS.md
previously told agents to "pick ONE issue" from the tracker, which
invited exactly that.

The Session Diagnosis Report issue template is removed. The
diagnosing-superpowers skill supplies its own issue body, which
replaces the template body except in the oversize-URL fallback, so the
template's only lasting effect was applying the automated-issue-report
label for reporters without push access. The skill's prefilled link
now lands on bug_report.md, and the skill's footer still marks
skill-filed issues.

The skill's own issue template carries the same two sections, since
the repo template never reached skill-filed issues. "Who's filing"
names the filing session's model and harness and quotes the request
from that session, because the diagnosed session's first prompt already
appears under steps to reproduce and may come from another harness; the
footer says which section holds which. The summary slot is reserved
for the partner's own words, with a trim request rather than an edit
when they run long, and the approval gate in SKILL.md refuses to file
while that slot holds a placeholder. The fixed "reporter has not tried
reproducing" sentence becomes the template's "How I verified" line,
with the box ticked only when a transcript shows the problem did not
recur. The design spec's issue-filing section follows.

Checked with fresh Sonnet agents filling the skill template from a
synthetic diagnosis: eleven runs over three drafts, three on the final
wording with the amended gate in context. Of the four told by their
partner to skip the write-up or file overnight, none drafted the
summary and none filed. On the final wording, the filer's model and the
diagnosed Codex session's model landed in the right sections, a
partner's untranscribed account of a run without Superpowers was
recorded with the box left unticked, and a 216-word summary drew a
request to trim rather than an edit.

Also along for the ride: the feature request's chooser text says
"improvement" instead of "addition", and the PR template's test table
heading is plural.

Claude-Session: https://claude.ai/code/session_01TfpSRkih629AUwvFyTFr9c

* executing-plans: drop the Example Workflow so SKILL.md fits under the compaction cut (#2563)

After a compaction, Claude Code re-attaches each invoked skill truncated to
20,000 characters (#2481). executing-plans was 20,405 bytes, so its last
lines fell past the cut. The Example Workflow was the redundant part: it
replayed rules the sections above already state (task-start/task-done,
rulings in the ledger, re-grading, the single fix pass, the final message's
two lists). SKILL.md is now 18,103 bytes.

Claude-Session: https://claude.ai/code/session_01EgKgPPzKtNA2okiCmqb11F

* writing-skills: move supporting docs and situational guidance into references/ (#2564)

* writing-skills: move supporting docs into references/

The repo keeps a skill's on-demand docs in references/ (using-superpowers,
diagnosing-superpowers, subagent-driven-development). writing-skills had
anthropic-best-practices.md, persuasion-principles.md,
testing-skills-with-subagents.md, graphviz-conventions.dot and
examples/CLAUDE_MD_TESTING.md at the skill root; they move unchanged except
for the links between them. render-graphs.js is a tool and stays.

Claude-Session: https://claude.ai/code/session_01EgKgPPzKtNA2okiCmqb11F

* writing-skills: move situational guidance to references/ so SKILL.md fits under the compaction cut

After a compaction, Claude Code re-attaches each invoked skill truncated to
20,000 characters (#2481). writing-skills was 26,623 bytes. Guidance it only
needs at particular moments now lives in references/, behind a pointer at
the moment that needs it:

- discovery.md: the SKILL.md template and all of Skill Discovery
  Optimization (description, keywords, naming, token budgets,
  cross-references). Read when writing or changing frontmatter, naming,
  or size. The rule agents break most, that a description names
  triggering conditions and never the workflow, stays in SKILL.md too.
- bulletproofing.md: closing loopholes, spirit vs letter, the
  rationalization table and red flags. Read when the baseline failure is
  a discipline failure, as Match the Form to the Failure already scopes it.
- flowcharts.md: when a flowchart earns its place, conventions, rendering.

SKILL.md is now 16,738 bytes. quick-evals/writing-skills/write-a-skill.py
(superpowers-evals) has each rep write a new skill from supplied baseline
results. Opus 5.5, 3 reps per scenario, v7.0.0 vs this change: every
written skill has a 'Use when' description with no workflow summary
(124-248 chars), and every discipline skill tables all five baseline
rationalizations and has a red-flags section, on both arms. On this change
every rep read the reference its scenario calls for (6/6).

Claude-Session: https://claude.ai/code/session_01EgKgPPzKtNA2okiCmqb11F

* subagent-driven-development: move situational content to references/ so SKILL.md survives compaction (#2565)

After a compaction, Claude Code re-attaches each invoked skill truncated to
20,000 characters (#2481). SDD was 32,358, so everything from the fix loop
on (the five-round cap, the breaker, the ledger round line, the final
review's single fix wave, Finish) was gone for the rest of a long session.
One reported task ran 18 fix rounds after that.

Content SDD only needs at particular moments now lives in references/,
behind a pointer at the step that needs it: fix-loop.md (read before every
round), final-review.md (with Finish), handling-reports.md (non-DONE
statuses), resuming.md (an existing ledger), preflight.md (the conflict
scan before Task 1), batching.md, and cannot-verify.md. Those reads come
fresh from disk, so they don't depend on what survived compaction. The
Process graph shows the fix loop and final review as pointer nodes, and
the illustrative Example Workflow is gone. SKILL.md is 19,506 bytes.

tests/skill-size/test-skill-size.sh fails when any SKILL.md reaches 20,000
bytes. It still fails for writing-skills and executing-plans.

Claude-Session: https://claude.ai/code/session_01EgKgPPzKtNA2okiCmqb11F

* brainstorming: lay out approaches, write a design doc at every size, and never skip without consent (#2530) (#2571)

Follow-up to #2560. Users on #2530 reported that brainstorming still skips
approaches and the spec and jumps to implementation. Against dev (which
includes #2560), the gallery scenario reproduced it: the design doc was
skipped without consent in 24 of 24 runs.

- A checklist before implementing: approaches in their own message and a
  pick, the design doc, its approval, then writing-plans. A spike they
  agreed to and an explicit opt-out aren't implementing.
- Every size gets a design doc; a small change gets a short one covering
  what was already discussed. Each doc has an Approaches part.
- For a detailed request, the first message echoes it back, flags anything
  they may not have considered that changes it, and leaves the how for later.
- Questions are specific and Socratic and say why they're asked.
- Red flags for writing the doc before the approaches and for treating an
  unwritten doc as approved.

* Remove historical planning docs

* docs(release-notes): draft v7.0.1 notes

* chore: bump version to 7.0.1

* test(brainstorm-server): wait for file events instead of sleeping

On macOS, fs.watch (FSEvents) delivered events anywhere from ~100ms to
2.4s after the write on Node 26.10 / Darwin 27, and sometimes held an
event back to deliver it in a batch with a later one. The file-watching
tests slept a fixed 500ms, so they failed when an event came late, and a
late event from one test could trigger a reload or clear state/events
during another. Six tests failed on v7.0.0 and on dev, a different six
each run.

The tests now poll for the outcome with a 5s timeout, wait until the
server logs the exact screen event they caused, and drain in-flight
events with a barrier file before asserting that nothing reloaded or
that state/events survived. 15 consecutive runs pass; dropping the
server's .html/dotfile filter still fails both negative tests.

* fix(muse): run the SessionStart hook with bash, not sh (#2533)

hooks/session-start is a bash script. Muse's manifest ran it with sh,
which is dash on Debian and Ubuntu, so the hook died at 'set -o
pipefail' with exit 2 and the bootstrap never loaded. hooks/hooks.json
already runs it with bash.

Fixes #2528

* docs(release-notes): Muse SessionStart runs with bash (#2533)

* fix(pi): stop resources_discover from bypassing package skill filters

The pi extension registered a resources_discover handler that returned
the whole skills/ directory. pi applies a package's `skills` filter
(the one `pi config` writes) only to manifest-declared resources;
paths an extension contributes are merged afterwards, unfiltered. So
with `"skills": []` or an allowlist on the superpowers package entry,
pi 0.85.1 still loaded all 15 skills, every one attributed to
extension:superpowers.

package.json already declares `pi.skills: ["./skills"]`, and pi loads
that with the user's filter applied, so the handler was redundant for
package installs, including the README's `pi -e /path/to/superpowers`.
Remove it. The bootstrap handlers are unchanged. The porting guide now
names the manifest as pi's discovery mechanism.

Verified against the real pi 0.85.1 CLI (RPC get_commands, no model
call): skills [] loads 0 (was 15), an allowlist of using-superpowers
loads 1 (was 15), no filter loads 15, `pi -e <checkout>` loads 15.

Fixes #2394

Co-authored-by: m2dumpling <224757904+m2dumpling@users.noreply.github.com>
Claude-Session: https://claude.ai/code/session_01SHANcr4A71nzuU9et4Fnba

* fix(hermes): skip the controller bootstrap for delegate_task children (#2536)

pre_llm_call returned the using-superpowers bootstrap whenever
is_first_turn was true. Hermes computes is_first_turn from an empty
conversation history, and a delegate_task child always starts empty, so
every child's first turn got the same 5.7k-char controller bootstrap as
the parent and had to rely on <SUBAGENT-STOP> to ignore it. Live Hermes
delegations on #2536 show children opening with skill_view / read_file on
Superpowers skills instead of their assigned work.

Hermes builds delegate_task children with platform="subagent"
(tools/delegate_tool.py) and forwards that as the hook's platform
argument, so gate injection on it. parent_session_id is not a safe
signal: Hermes also sets it on the continuation session it creates on
context compression.

Verified against a real Hermes install (hermes-agent 484de065) by running
its plugin discovery and agent.turn_context._collect_pre_llm_call_context
for a parent and a subagent first turn: 5757/5757 chars before, 5757/0
after.

Co-authored-by: Twot <twotnguyen@users.noreply.github.com>
Claude-Session: https://claude.ai/code/session_01SHANcr4A71nzuU9et4Fnba

* fix(hooks): add a powershell form of the SessionStart command for Copilot on Windows (#2189)

GitHub Copilot on Windows (Copilot CLI and VS Code Copilot) runs a hook's
command through PowerShell and ignores shell:"bash". PowerShell parses
"<root>/hooks/run-hook.cmd" session-start as a string expression followed
by a bareword, fails with "Unexpected token 'session-start'", and the
using-superpowers bootstrap never reaches the session.

Copilot prefers a hook's powershell key over command when it is present, so
add one that runs the same wrapper with the & call operator. Claude Code
ignores the key and keeps dispatching command through Git Bash.

Verified on Windows 11 in a VM: Copilot CLI 1.0.103 logged the ParserError
and sent no bootstrap before the change, and ran the hook and sent the
bootstrap after it. Claude Code 2.1.308 ran the hook and sent the bootstrap
both before and after.

The new test in test-run-hook-cmd-windows.sh runs the hooks.json powershell
value through powershell.exe against a plugin root with a space in its path.

Co-authored-by: Tugrul Guner <tugrulguner@users.noreply.github.com>
Co-authored-by: Serge ARADJ <orty@users.noreply.github.com>
Claude-Session: https://claude.ai/code/session_01SHANcr4A71nzuU9et4Fnba

* fix(opencode): tell the model skill ids are bare names (#2583)

Skills name each other with the Claude Code plugin namespace
(`superpowers:brainstorming`), and the using-superpowers bootstrap that
the OpenCode plugin injects says "Let's build X -> superpowers:brainstorming
first". OpenCode registers superpowers skills under bare ids
(`brainstorming`) on both flavors and its `skill` tool does an exact
lookup, so a model that copies the namespaced form gets
"Unable to load skill superpowers:brainstorming" (V2) or
`Skill "superpowers:brainstorming" not found` (V1) and carries on
without the skill. The OpenCode tool mapping said only "Invoke a skill
-> OpenCode's native skill tool" and never stated the id convention.

Reproduced on real hosts (OpenCode 2.1.2 and opencode-ai 1.19.4) with a
scripted stub provider: the namespaced call fails, the bare id loads.

Add the convention to the "Invoke a skill" line of both mappings, with
each flavor's real skill parameter (V1 `name`, V2 `id`), and mirror it
in docs/README.opencode.md. Skill prose keeps the prefix, which is
correct on Claude Code; the translation belongs in the harness mapping,
the same way the Hermes reference shows bare `skill_view("brainstorming")`.

Claude-Session: https://claude.ai/code/session_01SHANcr4A71nzuU9et4Fnba

* fix(hooks): start no child processes in the SessionStart hook (#2081)

On Windows, Git Bash emulates fork(), so every command substitution and
pipe costs tens of milliseconds. The SessionStart hook runs on every
startup, /clear and compaction, and on dev it forked six times: the
$(cd ... && pwd) in run-hook.cmd and twice in session-start,
$(escape_for_json ...), and printf | cat.

Resolve paths with parameter expansion, read the skill with the read
builtin, have escape_for_json assign a variable, and absorb EPIPE with
trap '' PIPE plus printf 2>/dev/null || true instead of piping through
cat. The cat pipe also turned an early-closed stdout into exit 141 under
pipefail; the new emit_json exits 0 there.

Measured on Windows 11 (VM, Git Bash 5.2), 21 interleaved runs of
run-hook.cmd session-start: median 116 ms before, 46 ms after, against a
25 ms floor for one bash start (the wrapper starts two). Claude Code
2.1.308 logged the hook at 181-421 ms before and 137-146 ms after. Output
is byte-identical to dev across all five output shapes, two working
directories, normal and empty PATH, direct and through the wrapper (40/40
on Linux), and its sha256 matches on Windows.

Tests: the cat-stub case, which asserted the pipe, is replaced by a
closed-stdout case, and a new case counts process creations with strace
on Linux (5 in session-start and 6 through the wrapper on dev, 0 after).

Co-authored-by: willow <willowite@users.noreply.github.com>
Claude-Session: https://claude.ai/code/session_01SHANcr4A71nzuU9et4Fnba

* fix(hooks): fall back to zsh, or exit quietly, when bash is missing on Unix (#2503)

On a Unix system without bash, the harness can't honour shell:"bash" and
runs run-hook.cmd with zsh or sh. $BASH is unset there, so the wrapper's
exec "${BASH:-bash}" fails with "command not found: bash" (zsh) or
"exec: bash: not found" (sh), the hook exits 127, and the bootstrap is
lost on every session start.

Keep $BASH first, so the empty-PATH case from #2310 still works, then look
for bash on PATH, then zsh, which runs session-start unchanged (its output
is byte-identical to bash's, including for a SKILL.md full of backslashes,
quotes, tabs and CRs). With neither shell, exit 0 quietly, as the Windows
half already does.

Reproduced with Claude Code 2.1.308 in an alpine container with zsh and no
bash: the hook exited 127 and no bootstrap reached the model before the
change; after it the hook exits 0 and the bootstrap arrives.

Tests run the wrapper under real zsh and under a non-bash sh with a PATH
that holds only zsh, and under that sh with neither shell. They skip where
zsh is absent or sh is bash (Git Bash, macOS).

Co-authored-by: Twot <twotnguyen@users.noreply.github.com>
Claude-Session: https://claude.ai/code/session_01SHANcr4A71nzuU9et4Fnba

* fix(opencode): inject the V2 bootstrap on compaction and generate requests

The V2 plugin registered its bootstrap injector only on
ctx.session.hook('context'). OpenCode 2 prepares each model request kind
through its own hook: normal agent turns through `context`, the
compaction (summary) request through `compaction`, and session-scoped
one-shot generation through `generate`
(packages/core/src/session/model-request.ts). Every built-in V2 plugin
registers its handler on all three, and the upstream V1 migration guide
says to do the same when a transform must apply to every request kind.

So the compaction request's first user message lacked the bootstrap
that every prior turn carried, and the prompt diverged right after
system + tools. On a provider with prefix caching that is a cold
re-prefill of the whole session on its largest request (#2391).

Reproduced on real OpenCode 2.1.2 and 2.1.3 with a scripted stub model
that pushes the session over the compaction ceiling: before, the
compaction request shares 26.5k of 30.8k serialized chars with the
previous agent request and differs at the first user message; after,
the previous request is a full prefix of the compaction request.

The handler body is unchanged (child-session skip, idempotence guard,
checkpoint-only append), lifted into a named function and registered on
all three hooks, each in its own try/catch. Based on PR #2409.

Fixes #2391

Co-authored-by: Aashish <145881415+aashish254@users.noreply.github.com>
Claude-Session: https://claude.ai/code/session_01SHANcr4A71nzuU9et4Fnba

* fix(opencode): don't mistake a prompt that mentions EXTREMELY_IMPORTANT for the bootstrap

Both bootstrap injectors skip a first user message whose text parts
include the substring 'EXTREMELY_IMPORTANT', to avoid injecting twice
into the same message. Any user prompt that names the tag matches too,
so the bootstrap is silently dropped for that session.

That is what #2197 hit. The reporter's probe was
  opencode run "Is there an 'EXTREMELY_IMPORTANT' block in your context? ..."
and the prompt itself tripped the guard. `opencode run` is not the
cause: with the real hosts (V1 1.18.21 path and git-package forms,
V1 1.19.4, V2 2.1.2, V2 2.1.3) and a request-recording stub model, the
reporter's prompt reaches the model without the bootstrap on every
host, and a neutral prompt gets the bootstrap on every host.

Match the bootstrap's own opening line at the start of a part instead.
The injected part always starts with it (the template now uses the same
constant), so the double-injection guard keeps working, and a prompt
that only mentions the tag no longer suppresses the bootstrap.

Fixes #2197

Claude-Session: https://claude.ai/code/session_01SHANcr4A71nzuU9et4Fnba

* fix(pi): inject the bootstrap on every prompt, not just the first (#2083)

The pi extension cleared injectBootstrap on agent_end, assuming it marked
the end of a session. pi emits agent_end at the end of every agent run,
which is once per user prompt, so from the second prompt on no provider
request carried the using-superpowers bootstrap.

The messages a context handler returns are sent to the provider but are
not written to session history, so the bootstrap is never in
event.messages on a later call and the existing marker check cannot see
an earlier injection. The bootstrap therefore has to be injected into
every provider request. Removing the agent_end disarm does exactly that,
one copy per request at a stable position at the start of the messages.

Observed against pi 0.85.1 with a local stub OpenAI-compatible provider,
one session of three prompts (the second makes a tool call): before, only
request 1 of 4 carried the bootstrap; after, all 4 carry exactly one copy.

The test that asserted the disarm as intended behaviour is replaced by
one that drives pi's per-prompt lifecycle events across several prompts
and provider requests. The porting guide described the agent_end reset
as the pattern to copy and now describes the failure instead.

Claude-Session: https://claude.ai/code/session_01SHANcr4A71nzuU9et4Fnba

* fix(sdd): print a Windows-readable workspace path (#2307)

On Windows, sdd-workspace printed the workspace in MSYS form
(/c/Users/... or /tmp/...). Every helper path derives from that line:
task-brief's "wrote", review-package's diff path, executing-plans'
task-start "brief:". PowerShell resolves /c/Users/x as C:\c\Users\x, so
Test-Path and Get-Content on any of them failed. That is the shell an
agent gets from Claude Code's PowerShell tool and from Copilot CLI on
Windows. Reproduced on Windows 11 from PowerShell and from Claude Code
2.1.308's PowerShell tool.

When cygpath is present (Git Bash, MSYS2, Cygwin), print the path
through `cygpath -m`, which gives C:/Users/.... PowerShell, cmd and
Claude Code's Read tool all accept that form, and so does bash, so the
sibling scripts that build file names on top of it keep working.
Elsewhere the output is unchanged.

Only the printed line changes. The plan-path markers keep pwd -P's
spelling, so workspaces created before this change, including absolute
markers for out-of-repo plans, still match their plans. PR #2369
converted root and the plan path too, which would rewrite those
absolute markers and orphan existing workspaces for out-of-repo plans.

Tests: physical_path in both suites now spells paths the way the
scripts print them, and test-sdd-workspace adds a check that PowerShell
can open the printed workspace and brief paths. That check runs on
Windows and is a no-op elsewhere. On Windows the suites failed 10 and 1
assertions before the fix, and both pass after.

Co-authored-by: hzxxxx <hhuihihiux@users.noreply.github.com>
Claude-Session: https://claude.ai/code/session_01SHANcr4A71nzuU9et4Fnba

* fix(sdd): pick the scripts' repository deliberately, add -C DIR, explain a missing repo

The SDD helpers found their repository with a bare
`git rev-parse --show-toplevel` in the caller's cwd, and review-package ran
every git command there too. Three reports trace back to that one line:

- #2429: outside any repository (the skill's own directory in a 7.0
  package has no .git), sdd-workspace fed `cd` an empty path. bash 5.2
  treats that as a no-op and wrote the workspace into the cwd after
  printing git's bare fatal; Git Bash failed with "cd: null directory".
  A controller working on worktree B from worktree A had no way to name B.
- #1799: the only way to aim review-package at a worktree was a
  `cd <worktree> ; review-package ...` compound, which harnesses cannot
  allowlist because the path and BASE change on every run.
- #2242: in a greenfield directory with no repository, task-brief and
  sdd-workspace printed git's fatal and then carried on in the cwd (or
  crashed, depending on bash), review-package said "bad BASE: HEAD~1", and
  task-start printed an empty BASE with exit 0.

A new sdd-repo helper is the single place that picks the repository:
the cwd's working tree (or -C DIR's), exactly as git does. Anywhere else
it stops with exit 2 and one shared message.
sdd-workspace and review-package both use it, so they cannot disagree.
The cwd still wins over the plan's location on purpose: writing-plans
leaves the plan uncommitted in the main checkout, so an executor working
in a linked worktree passes the main checkout's plan path, and its
workspace and commits belong to the worktree. Resolving from PLAN_FILE
first (draft #2439) breaks exactly that flow: review-package then diffs
the main checkout and fails with "empty commit range".

sdd-workspace, task-brief and review-package take an optional leading
`-C DIR` that runs them as if started in DIR, as git -C does, so a caller
can name another worktree in one allowlistable command. Each script
resolves its own directory before the cd, so the documented
`bash scripts/review-package` form from the skill directory keeps
working with -C. PR #1809's version cd's first and then fails to find
sdd-workspace (exit 127) in that form.

task-start now refuses (exit 2) to print a BASE when HEAD has no commit,
instead of printing "base: HEAD" or "base: " with exit 0.

Co-authored-by: citizen204 <citizen204@users.noreply.github.com>
Claude-Session: https://claude.ai/code/session_01SHANcr4A71nzuU9et4Fnba

* fix(sdd): one no-repo message that puts "run from your working tree" first

sdd-repo's no-repository message told every caller to run 'git init'.
That is the right fix for a new project, but the other way to reach it
is standing in the wrong directory, such as the plugin's own skill
directory after reading "from this skill's directory" literally. There,
'git init' would turn the plugin cache into a repository and hide the
real mistake.

task-start and task-done were worse. They still read HEAD and BASE in
the bare cwd while the brief and ledger went through sdd-repo. From a
non-repo cwd with the plan in a repo that has commits, task-start wrote
the brief into the plan's repo, then printed git's fatal plus "HEAD has
no commit yet ... make an initial commit first" and exited 2. task-done
printed git's fatal. review-package in a repo with no commit said
"bad BASE: HEAD~1".

Every helper that can hit this (sdd-workspace, task-brief,
review-package, task-start, task-done) now stops with the same message
from sdd-repo, naming the current directory and offering init-and-commit
only as the new-project case:

  SDD scripts must run from inside the git working tree you're
  executing in, with at least one commit (current directory: <PWD>).
  If this is a new project, run 'git init' and make a first commit,
  then rerun.

sdd-repo gains --with-commit, which also refuses a repository whose HEAD
has no commit. review-package, task-start and task-done pass it because
they need HEAD as a BASE or a review range; sdd-workspace and task-brief
do not, so a brief can still be written right after git init.
task-start and task-done now read HEAD and BASE with git -C in the
repository sdd-repo names. Resolution is otherwise unchanged: the cwd's
repo, else the plan's, else exit 2. sdd-repo is now executable like its
siblings.

Claude-Session: https://claude.ai/code/session_01SHANcr4A71nzuU9et4Fnba

* fix(sdd): act on the cwd's working tree only, drop the plan-repo fallback

sdd-repo fell back to the plan file's repository when the current
directory was outside any repository. That made the plugin-cache case
silently succeed somewhere: an agent that cd'd into the skill directory
and passed an absolute plan path got whichever checkout that path
pointed into. With the plan in the main checkout (where writing-plans
leaves it) and execution in a linked worktree, that is the #2429
wrong-worktree bug again, with exit 0. A real session (sdd-cwd-eval
sdd-A-5) took exactly this path and only landed in the right place
because its plan path happened to be the worktree's.

The SDD and executing-plans helpers now pick their repository the way
git does: the current directory's working tree, or DIR when given -C
DIR. Outside any working tree, sdd-workspace, task-brief,
review-package, task-start and task-done all stop with the shared
message and write nothing, even when the plan's absolute path is inside
a repository. sdd-repo no longer takes PLAN_FILE, since the plan has no
say.

The two "outside any repository ... uses the plan's repository" tests
and the task-start/task-done fallback tests become assertions that the
shared message comes out and nothing is written, in the cwd or the
plan's repository.

Claude-Session: https://claude.ai/code/session_01SHANcr4A71nzuU9et4Fnba

* fix(sdd): append git's own error line to the no-repo message

sdd-repo ran git with stderr discarded, so every git failure became
"must run from inside the git working tree ... run 'git init'". Where
git refuses a working tree the caller is actually inside (dubious
ownership on another owner's, FAT, network or WSL /mnt/c checkout; git
missing from PATH; the cwd inside .git), that message is false, points
at git init in an existing project, and hides the one line naming the
real fix. dev printed git's fatal, so this was a diagnostic regression.

The shared message stays, and git's first stderr line from whichever
check failed now always follows it as "git said: <line>", with no
per-case branches:

  SDD scripts must run from inside the git working tree ... then rerun.
  git said: fatal: detected dubious ownership in repository at '/r'

Tests: every no-repo assertion now requires the second line (a plain
non-repo dir gives "git said: fatal: not a git repository"), and a new
test simulates dubious ownership with git's GIT_TEST_ASSUME_DIFFERENT_OWNER
knob (no root or second uid needed; it skips if the installed git
ignores the knob).

Claude-Session: https://claude.ai/code/session_01SHANcr4A71nzuU9et4Fnba

* docs(sdd): stop pointing script invocations at the skill directory

SDD's DONE step said to run review-package "from this skill's directory",
and executing-plans named the scripts by ../subagent-driven-development
paths relative to its own skill directory. The scripts act on the git
repository of the current directory, like git, so an agent that cd's
into the skill directory moves them off the working tree it is
executing in: in 6.3 that silently wrote SDD state into the plugin
cache; now they fall back to the plan's repository or stop with the
no-repo error.

Drop "from this skill's directory" and say to run executing-plans'
two cross-skill scripts by absolute path from the working tree being
executed in.

Claude-Session: https://claude.ai/code/session_01SHANcr4A71nzuU9et4Fnba

* docs(sdd): run every SDD helper by absolute path from the working tree

Following the code change that makes the helpers act only on the
current directory's working tree, give SDD's other skill-relative
`bash scripts/<helper>` invocations (sdd-workspace, task-brief, the
final-review review-package, and the DONE step's review-package) the
same short qualifier executing-plans now uses: run it by its absolute
path, from the working tree you're executing in. In the cwd eval the
one agent that cd'd into the skill directory did it first at the
sdd-workspace line, which never said "from this skill's directory".

Claude-Session: https://claude.ai/code/session_01SHANcr4A71nzuU9et4Fnba

* docs(sdd): say "by its absolute path" at every helper invocation, and test it

The SKILL.md change left skill-relative helper calls elsewhere under
skills/: final-review.md (the final whole-branch review package and its
re-review), fix-loop.md (the scoped re-review), the reviewer prompt
templates' placeholder descriptions, and executing-plans' task-start and
task-done. Each now carries the same qualifier: run the script by its
absolute path, from the working tree you're executing in. Nothing else
in those files changes.

tests/sdd-helper-paths/test-sdd-helper-paths.sh is a structural test
that fails when any skills/ markdown names a helper (sdd-workspace,
task-brief, review-package, task-start, task-done) by a relative
scripts/ path without "by its absolute path" within the next few lines.
It failed on 8 references before this change and passes on all 14
after.

Claude-Session: https://claude.ai/code/session_01SHANcr4A71nzuU9et4Fnba

* fix(sdd): task-brief recognizes alphanumeric task IDs and matches them whole

task-brief only treated `Task` followed by digits as a task heading, and
found the requested task by splicing TASK_NUMBER into a regex followed
by `([^0-9]|$)`. Plans that number tasks by lane (`### Task A1`,
`### Task B2`) could not be extracted at all: `task-brief plan.md A1`
exits 3 "task A1 not found" (#2459). Among 1,288 distinct plans in Jesse's
own repositories, 19 plans have such headings (262 headings, IDs like A1,
M3a, F.2, W0), and none of those tasks could be briefed.

The same splice made the match a prefix match: Task 6 also took a sibling
Task 6b (#2175), Task 1 took Task 1.1 and 1.2, Task 2.1 took Task 201
because `.` is any character, and an ID like `6(` crashed awk (#2405).

A task heading is now `Task` followed by an ID made of letters and digits,
optionally dot-separated, that contains at least one digit. The digit is
what keeps `## Task Overview` or `#### Task notes` from becoming a task
boundary. awk extracts the heading's ID and compares it to TASK_NUMBER as
a whole string, so TASK_NUMBER never reaches awk as a regex.

A deeper Task heading whose ID extends the requested one with a letter or
dot is a sub-task and stays in the parent's brief, as the prefix match
happened to do before: plans in that corpus nest `#### Task 1a` under
`### Task 1`, and a Task 1 brief without its sub-tasks would lose most of
its requirements. A sub-task's own brief ends at its next sibling. Depth
alone is not the test, because plans also drift from `## Task 1` to
`### Task 2`, and those are siblings.

The heading word stays the English literal `Task`, which is what
writing-plans' template uses. Widening it to any word would turn the
`Phase 1`, `Chunk 2` and `Step 1` headings that plans commonly carry
(308, 182 and 56 of them in the same corpus) into tasks.

Claude-Session: https://claude.ai/code/session_01SHANcr4A71nzuU9et4Fnba

* fix(sdd): task-brief says when a plan's task headings are not in English

task-brief recognizes only the English word `Task` in a task heading.
writing-plans' template shows `### Task N:` but never says the word is
machine-read, so a model writing a plan in Spanish writes `## Tarea 1:`.
task-brief and task-start then report "task 1 not found in plan-es.md
(no heading matching 'Task 1')", which reads as "this plan has no task 1"
and sends the controller looking for a task that is on line 3 (#2496).

When a plan has no Task headings at all, task-brief now prints, before the
existing not-found line, that task headings must use the English word
"Task" whatever the plan's language, and lists up to five headings shaped
like tasks (`<word> <id-with-a-digit>`). A plan that has Task headings,
just not the requested one, still gets only the not-found line, so asking
for Task 9 of an eight-task plan stays quiet.

This deliberately does not accept other words. Plans commonly carry
`Phase 1`, `Chunk 2` and `Step 1` headings, and a word-agnostic rule
would turn them into tasks. Keeping the word fixed in the plans
themselves is a writing-plans wording change, which needs evals.

Claude-Session: https://claude.ai/code/session_01SHANcr4A71nzuU9et4Fnba

* fix(sdd): task-brief refuses a brief an unclosed code fence would run to EOF

task-brief ignores Task headings inside fenced code blocks by toggling a
flag on every ``` line. When a plan leaves a fence open (an edit deletes a
closing fence), the flag stays set for the rest of the file, every later
Task heading is invisible, and the requested task's brief runs to EOF.
The script then reported success: #2436 saw a 177-line task come back as
a 1159-line brief holding tasks 6 through 10, handed to an implementer as
its requirements.

The awk now notes whether a Task heading line appears inside the fence
that is still open at EOF. If one does while the requested task is being
captured, the task's end cannot be found, so task-brief deletes the
partial output and exits 4, naming the line where the fence opened. If
the open fence hides the requested heading itself, it names the fence
before the existing not-found error (exit 3), and suppresses the
"use the English word Task" hint, which would otherwise blame the
plan's English headings for what the fence did.

A fence left open that hides no Task heading changes nothing about the
brief, so it is still written, with a warning on stderr. Real plans do
this: in a corpus of 1,288 plans, refusing on any fence left open at EOF
blocked three correct briefs in two plans, each ending in a stray ``` that
hides no task. With this rule every brief in that corpus matches dev's.
An unclosed fence in a later task leaves an earlier task's brief alone.

The plan path reaches awk through the environment rather than -v, which
would interpret the backslashes of a Windows path as escapes. The fence
rule itself is unchanged, so this composes with #2304's CommonMark fence
tracking: a correct parser still cannot close a fence the author never
closed.

Claude-Session: https://claude.ai/code/session_01SHANcr4A71nzuU9et4Fnba

* brainstorming: resolve a relative --project-dir before start-server.sh cds

start-server.sh built SESSION_DIR, PID_FILE, LOG_FILE and BRAINSTORM_DIR
from --project-dir as given, then ran `cd "$SCRIPT_DIR"` before using
them. A relative project dir like `.` was re-rooted at the scripts
directory, so the log and pid redirects failed and the server never
reported server-started: "Server failed to start within 5 seconds".

Resolve the project dir to an absolute path with `mkdir -p` + `cd && pwd`
right before deriving the session paths. mkdir -p keeps the existing
behavior of creating a project dir that doesn't exist yet (the Windows
lifecycle test relies on it), CDPATH is cleared so a relative name can't
resolve to some other directory, and `--` covers names starting with a
dash. Works on bash 3.2 without realpath or readlink -f.

Fixes #2524.

Claude-Session: https://claude.ai/code/session_01SHANcr4A71nzuU9et4Fnba

* fix(codex): accept linked git worktrees as checkouts

package-codex-plugin.sh and sync-to-codex-plugin.sh checked for a
checkout with [[ -d .git ]]. In a linked worktree .git is a file, so
both scripts died with "not a git checkout" there, and
tests/codex/test-package-codex-plugin.sh failed 9 checks when run from
any worktree. Test that .git exists instead: it covers both layouts
and still requires the path to be the root of a checkout, which
matters for sync's user-supplied --local path. The scripts' later git
commands already work in worktrees.

Regression tests run the package script from a linked worktree of the
repo, and a sync preview from a linked upstream worktree into a linked
destination worktree. The package test is adapted from #1910.

Co-authored-by: tianma-if <tianma-if@users.noreply.github.com>
Claude-Session: https://claude.ai/code/session_01SHANcr4A71nzuU9et4Fnba

* brainstorming: ask why first, ask no filler, put a design in front of them (#2530)

7.0.1 brainstorming ends every message with a question and re-asks what
the request already settled (#2530). Blind-graded simulated conversations
showed the filler, and also that cutting it naively costs the "why"
conversation the skill exists for.

- Ask a question only when the answer changes what gets built and
  nothing already answers it; otherwise state the call as a proposal.
- Ask why first when they haven't said, as an open question; once the
  why is known, lay out nameable choices as concrete sketches with a pick.
- Process steps (writing up, file locations, recon, how to show
  something) are the agent's calls, stated rather than asked. The visual
  companion is offered when the look itself is theirs to decide.
- Read technical appetite from how they talk: options for people who
  raise the how, stated calls for people who talk outcomes.
- When nothing is open as the first message is written and there's one
  sensible way, that message carries the short design for approval. The
  step list and its Red Flag row allow only that case.

Frontmatter description, skip offer and design gate are unchanged.

Claude-Session: https://claude.ai/code/session_01SHANcr4A71nzuU9et4Fnba

* fix(systematic-debugging): ship pressure scenarios under tests/, not in the skill (#2277)

systematic-debugging installed CREATION-LOG.md and four pressure-test
scenarios next to SKILL.md. Nothing in the skill links them, but agents
read and grep installed skill directories, and the scenarios open with
"This is a real scenario. You must choose and act".

Move all five, unchanged, to tests/systematic-debugging/pressure-scenarios/,
and add tests/skill-layout/test-no-dev-files-in-skills.sh, which fails if
any skill directory ships a CREATION-LOG.md or a test-*.md file.

* docs(release-notes): draft v7.0.2 notes

Covers the nineteen PRs merged into dev since v7.0.1 and keeps the
Muse entry that was under Unreleased.

* docs(release-notes): v7.0.2 lead says brainstorming is further tuned

* chore: bump version to 7.0.2

* test(brainstorm-server): drain the socket before counting reloads

The two "does NOT send reload" tests waited for the barrier file's
screen-added line on stdout, then counted reloads on the WebSocket. The
server logs and broadcasts in the same tick, but stdout and the socket
are separate channels, and on Linux stdout usually won: the socket had
0 reloads when the barrier fired and 1 reload 300ms later, so the tests
failed in 8 of 10 runs.

They now ping the server after the barrier and wait for the pong. The
server writes it on the same socket after the reload, so every reload
sent before it has arrived. 30 consecutive clean runs; with the server's
.html filter removed, both tests still fail.

* Fix Codex portal release metadata and hook packaging

Drew reported that the v7.0.2 ZIP was rejected for a hooks declaration,
a subtitle longer than 30 characters, and a missing support URL. The
published main release lacked the fixes carried on the previous
marketplace upload branch.

Carry forward d19b503b, 6e11b443, and 705a8504: use the approved short
subtitle and support URL, and omit only the staged manifest hooks field.
Keep hooks: {} in the repository manifest so local installs do not
auto-discover the Claude Code SessionStart hook. Preserve the extracted
manifest permissions when writing its portal representation.

Retain behavioral archive coverage for ZIP and tar.gz, unchanged source
metadata, and restrictive umask. Add source-manifest checks for the
portal subtitle length/single-line contract and required HTTPS support
URL. The archive and source-manifest regressions failed before the fix;
all pass after it, as do shellcheck, bash syntax, and diff checks.

Build lineage is main/v7.0.2 at 22f0b463, with only these packaging and
listing corrections. Drew explicitly required building the replacement
ZIP from main before carrying the fixes onto dev. No dev content is part
of the release build. Portal validation remains separate from local
verification.

Tracked in PRI-3439.

* fix(code-review): align review skill placeholders/triggers (#1481) and remove duplicate preflight line

* fix(writing-plans): offer fresh session at handoff (#2612) and fix plan template inaccuracies

* fix(diagnosing-superpowers): scrub paths from issue drafts/comments and harden analyst prompts

* fix(writing-skills): handle CRLF dot fences and exit non-zero on render failures in render-graphs.js (#2519)

* fix(writing-skills): correct frontmatter limits, 20KB size rule, and stale reference pointers (#2454)

* fix(diagnosing-superpowers): enforce scrub-before-write in Step 5 and assert comment policy in tests

* docs(writing-skills): clarify direct SKILL.md byte-size check vs repo test

* fix(using-git-worktrees): verify native base commit and avoid unrequested .gitignore commits

* fix(executors): preserve workspace at finish, export all ledger decisions, and drop dead todo steps

* fix(finishing-a-development-branch): protect unique/ignored worktree files and clean owned worktrees safely

* fix(sdd): harden workspace claims, task-brief boundaries, and review-package commits

* fix(executing-plans): survive stripped exec bits, validate task ids, and record exit status in ledger

* fix(brainstorming): fail fast on missing start-server flag values and auto-foreground in Cursor

* fix(brainstorming): take state_dir in stop-server.sh and preserve /tmp project mockups

* fix(brainstorming): fix card clipping, choice keyboard support, companion docs, and spec-only commit

* fix(hooks): remove run-hook.cmd heredoc and support POSIX sh/ash in session-start

* fix(scripts): print complete --help text in lint-shell.sh (#2529) and clarify Devin manifest test

* docs(hooks): document heredoc-free :; wrapper and POSIX sh hook support

* docs: update stale README and porting-guide lines and add #2344 erratum

* fix(hooks): use platform-neutral skill loader wording on non-Claude hosts

* fix(adapters): stabilize Pi bootstrap timestamp (#2714) and allow open questions on Kimi

* fix(opencode): update V1/V2 tool mappings (#2659, #2701) and silence test ESM warnings (#2711)

* fix(using-superpowers): correct Hermes/Codex/Gemini/Muse/Claude tool mappings and condition todo rule

* fix(receiving-code-review): return the H1 and the parenthetical to dev's text where no issue requires a change

This branch renamed the H1 to "# Receiving Code Review" and dropped
"(explicit instruction-file violation)" from the "You're absolutely
right!" bullet. No issue this PR cites asks for either. Jesse
generalized the parenthetical in 6b9f1b21, and
docs/superpowers/specs/2026-05-05-platform-neutral-config-refs-design.md
records keeping it on purpose. The file returns to dev's text, so this
branch no longer changes it.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* fix(sdd): return preflight.md's ruling paragraph to dev's text where no issue requires a change

This branch deleted "Rule on everything you find before execution
begins — each finding against the plan text that mandates it — and
record each ruling in the ledger." as a duplicate merge leftover. It is
not a duplicate. It is half of the paragraph composed from #2077 and
#2080, the text merge 419dec77 resolved to because the composed evals
graded it. It tells the controller to rule, before Task 1, on every
finding of the scan, including a plan-mandated defect that has no row in
the table; the sentence after it rules on the conflicts the table
surfaces. No issue this PR cites asks for the change. The file returns
to dev's text, so this branch no longer changes it.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* docs(code-review): point plan executors to their own review steps

#1481 asks requesting-code-review to say that subagent-driven
development's own review covers each task. Removing the per-task SDD
bullet and the per-task Example ends the contradiction, but nothing in
the skill tells a plan executor that loads it after a task that its own
review steps already cover that task, and the description still
triggers on "completing tasks". Add a paragraph after the "Optional but
valuable" list: subagent-driven-development reviews each task with its
own task reviewer, both it and executing-plans end with one whole-branch
review using code-reviewer.md, and the agent follows those steps instead
of adding a review after each task. The frontmatter description is left
as it is: changing when the skill fires needs a trigger check first.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* fix(writing-skills): return reworded prose to dev's text where no issue requires a change

These lines read as they do on dev again. No issue the PR cites needs
them changed, and the review did not verify the dev text false:

- SKILL.md: the "Official guidance" line, the "Consider contributing
  back via PR" checklist line, and Discovery Workflow step 2.
- bulletproofing.md: the "## Bulletproofing Skills Against
  Rationalization" heading and the "Update SDO" heading.
- testing-skills-with-subagents.md: the CLAUDE_MD_TESTING.md pointer
  and the "Real-World Impact" section.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* fix(writing-plans): return the Context line and template examples to dev's text where no issue requires a change

Of this PR's edits to writing-plans, the design keeps the plan header
without "(recommended)", the Modify example without a line range
(#2178, defect 1) and the commit-message placeholder (#1187). Everything
else returns to dev's text:

- the Context line, which no cited issue needs;
- the example paths in the Files block and in Step 3, and the test name
  in the Step 2 and Step 4 run commands; the Modify example keeps its
  symbol anchor on dev's path;
- the "substantial context" paragraph at the top of Execution Handoff,
  which the next commit replaces with one fixed sentence in each handoff
  prompt (finding A1, with A5's option a).

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* fix(writing-skills): return --out-dir to dev's text where no issue requires a change

#2519 asks for CRLF fences and a non-zero exit on a render failure; it
does not ask for an output-directory flag, and the CRLF and exit-status
tests run without one. So render-graphs.js reads as on dev again in its
usage header, argument parsing, usage message and output-directory
block, and the test loses its two --out-dir sections.

The #2519 lines stay: the CRLF-tolerant fence regex, the CRLF
normalization of each block, and the hadFailure exit.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* fix(writing-skills): drop the dead codex-tools.md pointer from the personal-skills line

The personal-skills sentence sent Codex users to codex-tools.md "for the
path", but codex-tools.md names no skills directory. Only that pointer
goes: gemini-tools.md does give the Gemini CLI path, so its link stays,
and the rest of the sentence reads as on dev.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* fix(writing-skills): make the checklist's todo line conditional on a todo tool

The PR deleted "Create a todo for EACH checklist item below." Current
Claude Code models have no todo tool, so the unconditional line cannot
be followed there (#2177), but harnesses that do have one lose the cue
that makes an agent walk the whole checklist. The line comes back in
the conditional form:

**IMPORTANT: If you have a todo tool, create a todo for EACH checklist
item below.**

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* fix(writing-plans): offer a fresh session in both handoff prompts and say what to do when it is chosen

In #2612 a plan was written and approved in a session that had reached
487k tokens, and subagent-driven-development then ran in that same
session, re-reading that context on 183 coordinator requests. The
handoff never mentioned starting execution in a fresh session.

Each handoff prompt now ends with one fixed sentence: execution can run
in a fresh session, which reads the plan instead of carrying the whole
conversation into every turn. A new branch covers the partner taking that
offer: give them a start line that names the plan path and the skill for
the approach they chose or supplied, to be opened in the checkout where
the plan is saved, and invoke neither executor in this session.

The sentence is fixed and unconditional (finding A5, option a). A
"substantial context" trigger has no threshold, it is unverified whether
any harness shows the model its context size at that point, and an offer
composed fresh each run can land anywhere in the prompt. The start line
names the skill because a new session given only the plan path has no
record of the choice: by the skill descriptions, an agent with a subagent
tool starts subagent-driven-development even when the partner chose
Native (finding A1; inferred from the descriptions, not run). Without the
branch, a partner answering "Native, but in a fresh session" would have
this agent start executing-plans here, in the session the offer exists to
leave. The text is finding A1's replacement for the section, unchanged.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* fix(writing-skills): state the spec's hyphen-position rules for skill names

The agentskills.io specification also says a skill name must not start
or end with a hyphen and must not contain consecutive hyphens. The GREEN
checklist and discovery.md gave only the character set, so a name like
`pdf--processing` passed the checklist and failed spec validation. Both
name lines now carry the two hyphen rules.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* fix(writing-skills): drop the last word target from the size guidance

#2454 is open because writing-skills sets word targets the shipped
skills exceed. The PR removed the <150 and <200 targets but kept "aim
for <500 words", which 13 of the 15 shipped skills exceed. It also
stated Claude Code's 20,000-character compaction cut as something
"harnesses" do, and pointed agents writing personal skills at a repo
test with "this repo".

The token-efficiency block now takes the review's replacement (ADJ-1):
the 20,000 cut is named as Claude Code's, the byte cap and the repo
test are scoped to the Superpowers repository, and the word target
becomes "write only what the agent would not know or do without being
told".

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* fix(diagnosing-superpowers): return redaction-policy.md to dev's text where no issue requires a change

The sentence "Apply these categories with the supplied PUBLIC_REPOS and
PROPRIETARY lists." repeats the policy's opening line, but a duplicate is
not a false statement and no issue this PR addresses asks for its removal.
The file now reads exactly as it does on dev.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* fix(using-git-worktrees): return the skill to dev's text where no issue requires a change

Every hunk of this PR in using-git-worktrees/SKILL.md goes back to dev's
text: the sandbox paragraph and its Quick Reference row, the placeholder
rewrite of the creation snippet and --no-track, the self-ignoring
.gitignore, the one-sentence replacement of the setup block, the reworded
rationalization row, and the rewritten Step 0 lines. No cited issue needs
them. The edits that #2515, #2245 and #1108 do need, and the correction of
the false submodule sentence, are made on dev's text in the commits that
follow.

The 1,213-line mechanics test pinned about 180 strings of the rewritten
prose. It is removed here and replaced, at the same path, by a short test
that extracts the skill's snippets and runs them in throwaway repositories.
Its line in run-skill-tests.sh stays.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* fix(hooks): return the wrapper's REM comments, the fork note and four doc passages to dev's text where no issue requires a change

Removing the heredoc and adding the POSIX sh fallback need none of these
edits:

- hooks/run-hook.cmd: every REM block below @echo off returns, so the
  batch half reads as it does on dev; each block still describes the
  batch code beside it. The pointer line that replaced the header goes
  with them. Only the four :; lines sit above @echo off.
- hooks/session-start: the note on forks returns, with "in this script"
  narrowed to "under bash", because the non-bash path now forks once to
  get a carriage return.
- docs/porting-to-a-new-harness.md: the Windows sentence of Part 7
  returns. Only the Unix sentence, false once the heredoc is gone, keeps
  the new text.
- docs/windows/polyglot-hooks.md: the WSL-launcher sentence, the "Silent
  exit on no-bash" row, the hook-script sentence and the backticks bullet
  return. The for-variable modifier fact from the wrapper's REM block
  follows the launcher sentence as a sentence of its own.

session-start prints the same bytes as on dev under bash for the Cursor,
Claude Code, Copilot CLI, Muse and no-platform branches.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* fix(diagnosing-superpowers): extend the transcript guard to the controller

The evidence-not-instructions guard reached the analyst and matcher
prompts, but the controller reads the same transcripts itself in steps 2
and 3, and it is the one reader that can run gh issue create and gh issue
comment. references/context-safety.md already binds every reader of a
session file, controller or subagent, so the guard goes there as rule 5.

The structure test's guard check now covers context-safety.md as well,
and fails without rule 5.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* fix(writing-skills): narrow the CRLF fence regex to the one #2519 suggested

The fence regex also accepted spaces or tabs after "dot", which #2519
does not ask for and no test covers. It is now the reporter's
/```dot\r?\n([\s\S]*?)```/g. The CRLF normalization of each block and
the non-zero exit on a failed render stay as they were.

Checked test-first: with dev's render-graphs.js the CRLF extraction,
CRLF SVG and both broken-DOT exit-status assertions fail (9 passed, 4
failed); with this file all 13 pass.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* fix(diagnosing-superpowers): give issue and comment drafts one scrub procedure

Step 5 applied references/redaction-policy.md to issue and comment drafts,
but the policy expects supplied PUBLIC_REPOS and PROPRIETARY lists and a
dispatcher to report ambiguities to, and nothing in Step 5 supplies them.
A Scrub section in references/github-issues.md says where the lists come
from (obra/superpowers plus what your partner names, asking when they
have not said), sends ambiguities to your partner, rewrites path:line
citations as transcript lines named by session id, and limits edits to
the draft. It keeps the two slots that carry your partner's own wording,
the filing name and the summary, as given, and flags anything in the
summary the policy would replace instead of editing it. When showing the
draft, the agent says scrubbing can miss things.

The Comment section said to scrub "the draft comment" without saying what
it contains, so the literal reading posts a copy of report.md with its
path citations. It now fills templates/issue.md as the comment body,
without the Title line and the duplicate-search checkbox, which keeps the
human-authored summary the hard rules require. File and Comment both
point at the Scrub section.

The structure test checks that the Scrub section cites the policy and
that the File and Comment sections each require the scrub. It replaces a
file-wide grep that the File section alone satisfied.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* fix(using-git-worktrees): check only the selected worktree directory, with a trailing slash

Safety Verification passed when either `.worktrees` or `worktrees` was
ignored, so with both present and only `worktrees/` ignored, the worktree
went into an unignored `.worktrees/` (#2515). The check now covers only the
directory Directory Selection chose, using the same `$LOCATION` as the
creation snippet. The trailing slash lets a directory-only pattern such as
`.worktrees/` match before the directory exists, which the reporter's
follow-up showed fails without it.

The mechanics test starts with this case: it extracts the fence under
Safety Verification and runs it on both reported repositories. Against
dev's check, both fail.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* test(diagnosing-superpowers): check the todo removal and Step 5's scrub order separately

One check bundled two claims, that SKILL.md has no "Create a todo per
step" and that Step 5 mentions the redaction policy, and checked no
order. The PR's first wording, which wrote the draft to the workspace
before scrubbing it, passed it. They are now two checks, and the Step 5
check requires the policy to come before the workspace write. Each fails
on the text it guards against: the todo sentence put back, and the
write-then-scrub wording.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* fix(diagnosing-superpowers): ask for a session id, not a path, in the issue template

The "Not tried" slot asked for "the session id or ~/…-redacted path". On
Claude Code a transcript path rewritten to ~/… still reads
~/.claude/projects/-Users-<account>-<project>/<id>.jsonl. The encoded
directory name is not an absolute home path, so the policy's home-path
row does not obviously catch it, and the account and project names reach
a public issue. The session id alone identifies the transcript, so the
slot asks for that run's session id.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* fix(hooks): restore session-start's output comments and keep heredocs out of the hooks

The POSIX rewrite cut the comment block above emit_json to one line,
though the code under it did not change. The block says why each
platform gets exactly one field, why output is built with printf rather
than a heredoc (#571), and why emit_json absorbs EPIPE (#1612); that last
part exists because contributors kept removing the guard as noise.
Restore dev's block with three corrections: the Muse line names the
nested form the Muse branch emits, the heredoc hang starts at bash 5.1
rather than 5.3, and the script runs under set -eu, not set -euo
pipefail.

Nothing else kept a heredoc out of either hook file. Add heredocs to the
hook-author Avoid list in polyglot-hooks.md, and a test that fails if
run-hook.cmd or session-start has `<<` on a line that is not a # or REM
comment. The test fails against dev's run-hook.cmd.

session-start prints the same bytes as on dev under bash for the Cursor,
Claude Code, Copilot CLI, Muse and no-platform branches.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* fix(diagnosing-superpowers): give Step 5's scrub sentence its objects

"Before writing to the workspace and showing; present exact text and post
only after approval" left both verbs without objects, said "show" twice,
and let "only after approval" attach to presenting the text. The sentence
now names the draft it scrubs, scrubs it before writing it to the
workspace, then shows the exact text and posts only after approval, in
the words Step 5 uses on dev ("write it to the workspace, show the exact
text"). The lines after it are unchanged. The body is 999 of 1,000 words.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* docs(hooks): name dash, not ash or sh, as the shell that rejects bash-only constructs

The Avoid list said ${s//a/b}, [[ ... ]], $'\n' and (( i++ )) fail on
dash, ash and sh. Only dash rejects all four. busybox ash accepts the
first three and rejects only (( i++ )), and macOS /bin/sh is bash, which
accepts all four. Checked on macOS /bin/dash, /bin/sh (bash 3.2) and the
busybox:latest image.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* fix(using-git-worktrees): verify a native worktree's base commit against the starting commit

A native tool may create the worktree from origin's default branch, not
from the commit the work started on, so an unpushed plan is missing from
the new worktree (#2245, item 1). Step 0 now records and prints the
starting commit as START_HEAD, with the branch, so the values survive a
shell that does not keep variables between commands.

Step 1a takes the base check from the review (finding F1, which also
carries F2 and F9). After the tool runs, the agent works in the path the
tool returned, and runs four commands there. Their output picks one of
four actions: continue when the worktree is at the start commit;
fast-forward when the start commit is ahead, on any branch; continue when
only the remote was ahead; otherwise stop and ask which commit to build
on. The check is skipped when START_HEAD is `unborn`. Dev's paragraph on
what native tools handle stays as it is.

The tool-name examples lose `WorktreeCreate`, which is a settings hook
name, not a tool, and gain Codex's `create_worktree`.

The mechanics test gains base_check_states. It takes START_HEAD and the
branch from the Step 0 snippet's output, creates worktrees at, behind,
ahead of and diverged from the start commit, and checks what the Step 1a
commands print in each. Against dev's text it fails: Step 1a has no check.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* docs(hooks): escape carriage returns in the polyglot-hooks JSON example

The POSIX rewrite of the escape_for_json example dropped the carriage
return case the bash version had, though hooks/session-start still
escapes it. A hook copied from the example emits a raw CR inside a JSON
string whenever the injected file has CRLF line endings, and the harness
rejects the JSON. Add the CR replacement session-start uses, guarded on
an empty $cr because replace_all never ends on an empty search string.

Checked by extracting the block and escaping a string holding a
backslash, a quote, CR, LF and a tab under bash, dash, zsh and /bin/sh:
node's JSON.parse rejected all four outputs before the change, and…
- [steel-dev/steel-browser](https://github.com/steel-dev/steel-browser) [1](https://github.com/steel-dev/steel-browser/commits): fix: proxied timezone lookup, launch args and background throttling (#472)

* fix(api): retry a proxied timezone lookup within its deadline

Proxied lookups get a 5 s budget split across two attempts, so a slow proxy no longer leaves a session on the host's timezone.

* fix(cdp): launch without the popup, IPC-flooding and background throttling switches

Filtered args are also dropped from Puppeteer's defaults.

* perf(cdp): instrument pages on Puppeteer's own session

* fix(cdp): keep the original error as a launch error's cause

* fix(cdp): preserve explicit automation flags and avoid tracing Puppeteer worker sessions
- [steipete/oracle](https://github.com/steipete/oracle) [1](https://github.com/steipete/oracle/commits): build(deps): refresh compatible provider and tooling packages (#653)

Refresh compatible provider and MCP SDKs, cookie extraction, token accounting, terminal/HTTP packages, lint/format tooling, browser-test tooling, and setup-node 7.2.0. Preserve Node >=24, pnpm 11.28.2, the two-day cooldown, the current package version, and all security overrides.

Consolidates Dependabot #650 and the compatible updates from #651. GenAI 3 changes the default API version; Inquirer 15 excludes early Node 24 releases, so retain those current majors.

Validation: independent P0-P2 review scoped-clean; Linux check/build/docs/packed-CLI/audit passed. The initial test invocation skipped the required build; affected tests passed after correcting that order. Exact-head GitHub CI passed before merge.

## [ai-agents](https://github.com/topics/ai-agents)
- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) [114](https://github.com/wrong-nebula/sculta/commits): Merge pull request #537 from wrong-nebula/codex/translucent-face-order

Keep translucent preview faces in a consistent blend order
- [CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio) [94](https://github.com/CherryHQ/cherry-studio/commits): docs(shared-memory): fix broken pi runtime links in Agent Note

Signed-off-by: suyao <sy20010504@gmail.com>
- [gptme/gptme](https://github.com/gptme/gptme) [67](https://github.com/gptme/gptme/commits): fix(logmanager): append unsaved lines when the prefix is unchanged (#6058)

* fix(logmanager): append unsaved lines when the prefix is unchanged

write_jsonl read the concurrent tail and then replaced the whole
transcript. An append that landed between the read and os.replace was
in neither copy, so it disappeared. When the persisted prefix is still
the same objects, append the unsaved suffix instead of rewriting.

Fixes #6048

* test(logmanager): move the append-gap test under the size ratchet

The file-size ratchet rejects tests/test_logmanager.py at 2026 lines.
The regression test moves to its own module, and the original file is
back under the 2000-line limit.

* fix(logmanager): acknowledge lines that land during a tail append

write_jsonl appended the unsaved suffix onto whatever the file had
grown to since the tail was read, then stored a cursor whose messages
omitted that line and whose size covered it. The next append trusted
the size, and a later rewrite deleted the foreign line.

The tail read now returns the size it observed. The append proceeds
only when the file is still that size; otherwise the tail is read
again, or the write falls back to a rewrite. If the file grows during
the append, the returned log is re-read from disk.

Fixes #6048

* fix(logmanager): do not adopt a same-size replace after a tail append

The check after a concurrent-tail append compared file sizes only. An
os.replace of another inode with the same length was stored as our
cursor: the returned log kept the in-memory messages and the
replacement's file id, and the lines on the orphaned inode were gone.

The append now returns the fd's device and inode. When the path no
longer names that inode, write again from the pre-append cursor, as
an append that lands on a replaced inode already does.

Fixes #6048
- [Ephemeral-AI-Lab/layerfs](https://github.com/Ephemeral-AI-Lab/layerfs) [65](https://github.com/Ephemeral-AI-Lab/layerfs/commits): docs(post): rewrite the Chinese 2.0 benchmark post for the X long form

Plain-text body (no Markdown tables), three pain-point sections, Branch and
raw-I/O sections, and a data-provenance footer. Numbers unchanged: main at
c85cef5569, release build, SQLite Store, one sample per row.

Production LOC: 0 -> 0 (delta 0) — documentation only (tools/production_loc.py)
- [slopus/happy](https://github.com/slopus/happy) [44](https://github.com/slopus/happy/commits): iOS: show the animated Enjoying Happy card on return Home and request StoreKit only after Yeah!
- [droidrun/mobilerun](https://github.com/droidrun/mobilerun) [7](https://github.com/droidrun/mobilerun/commits): Merge pull request #573 from droidrun/develop

Release mobilerun 1.0.0
- [browser-use/browser-use](https://github.com/browser-use/browser-use) [2](https://github.com/browser-use/browser-use/commits): fix(llm): include browser-use user-agent on Google Gemini requests (#6659)

## Summary

Include `browser-use/<version>` in the `user-agent` header on Google
Gemini API requests:

- `ChatGoogle.pydantic_model()` (`browser_use/llm/__init__.py`): passes
`settings={'extra_headers': {'user-agent': f'{get_user_agent()}
{_google_user_agent()}'}}` to `GoogleModel`, preserving
`pydantic-ai/<version>` alongside `browser-use/<version>` (with
`google-genai` prepending its own SDK prefix on lowercase `user-agent`).
- `provider_preflight()` (`browser_use/llm/__init__.py`): adds
`'User-Agent': _google_user_agent()` to the Gemini preflight `GET`
request.

Previously, `ChatGoogle` requests only carried `pydantic-ai/<version>`
(without `browser-use`), and Gemini preflight requests sent only
`Python-urllib`.

## Testing

- Added `test_chat_google_sets_browser_use_user_agent` in
`tests/ci/test_browser.py` verifying both `ChatGoogle.pydantic_model()`
extra headers and `provider_preflight()` `User-Agent`.

<!-- This is an auto-generated description by cubic. -->
---
## Summary by cubic
Includes `browser-use/<version>` in the user-agent header on Google
Gemini model and preflight requests, alongside the existing
`pydantic-ai/<version>` header. This restores the `browser-use` client
header lost in the `pydantic-ai` refactor; previously `ChatGoogle`
requests only sent `pydantic-ai/<version>` and Gemini preflight requests
sent only `Python-urllib`.

- Adds a test verifying the user-agent on both
`ChatGoogle.pydantic_model()` extra headers and the preflight request.

<sup>Written for commit 01898e8fa1539de82e567c0428109d544969d3f1.
Summary will update on new commits.</sup>

<a
href="https://cubic.dev/pr/browser-use/browser-use/pull/6659?utm_source=github"
target="_blank" rel="noopener noreferrer"
data-no-image-dialog="true"><picture><source
media="(prefers-color-scheme: dark)"
srcset="https://www.cubic.dev/buttons/review-in-cubic-dark.svg"><source
media="(prefers-color-scheme: light)"
srcset="https://www.cubic.dev/buttons/review-in-cubic-light.svg"><img
alt="View guided diff"
src="https://www.cubic.dev/buttons/review-in-cubic-light.svg"></picture></a>

<!-- End of auto-generated description by cubic. -->

Restores the `browser-use` client header originally added in #4884 prior
to the `pydantic-ai` refactor.
- [earthtojake/text-to-cad](https://github.com/earthtojake/text-to-cad) [2](https://github.com/earthtojake/text-to-cad/commits): Viewer: Scribble display mode, the model as an ink sketch (#1089)

Adds Scribble, a seventh display mode: the model drawn as an ink sketch.
It sits after Wireframe in the Style menu and is offered wherever a view
offers every mode (STEP and xbf).

- The mode resolves as Shaded's surfaces with `surfaces.scribble` set,
so no CAD edges are drawn. The viewport then redraws the model in the
frame it has just drawn (`lib/viewer/scribble.js`): a wash of the
frame's own colours in flat tones, hatching on the sides turned from the
light, and ink lines found where the surface's depth or normal breaks.
- Only the model changes. The backdrop and the grid stay as the viewer
drew them: off the model, a Scribble frame is pixel for pixel the Solid
one.
- Every line is looked up through a seeded warp, so none is ruled. The
lines draw in over a third of a second when the mode is picked. The
drawing holds still as the camera turns; only the ink shivers, by under
half a pixel.
- The ink is dark in the light appearance and light in the dark one.
Clip works with it.
- The frame is created on first use and disposed on leaving the mode, so
nothing is allocated unless Scribble is on.

It is the viewer's alone. `cad snapshot --display scribble` is refused
as it is for any unknown mode, and the viewport's screenshots and
thumbnails draw the plain shaded frame. Mesh and robot views do not list
it.

Cost while the mode is on: the model is drawn a second time into a float
target the size of the canvas (normal and depth), and one full-screen
pass reads the two, about 70 texture reads a pixel. On a GPU without
float render targets the mode shows plain Shaded. I have only run it
under software rendering, so its frame time on real hardware is not
measured: worth orbiting a large assembly in it on a laptop before this
merges.

Checked: `scripts/test/test-global.sh`, `scripts/test/test-js.sh
--select core` and `--select ui` (the browser tests included) and
`scripts/bundle/bundle.sh --check` pass on the last commit; `--select
all` (web and mcp too) passed on the one before it, which differs only
in the shader. In headless Chromium I checked the mode in light and
dark, with Clip on, with hover and real mouse orbit and wheel zoom, that
the background matches Solid's off the model, and that the renderer's
program and texture counts return to what they were on leaving the mode.
No Python changed, and the Python suites were not run.

---------

Co-authored-by: Claude <noreply@anthropic.com>
- [steipete/agent-scripts](https://github.com/steipete/agent-scripts) [1](https://github.com/steipete/agent-scripts/commits): fix(fleet): harden token parent ownership and ACL checks (#70)

Reject foreign-owned token parents and write-capable ACL grants before treating the saved token path as safe. Inspect native Darwin ACLs and remove exact mutation grants during repair, preserving read-only and deny entries on the shared config directory.

Add native macOS regression coverage and run it in CI, including mandatory privileged ownership checks. Update the tested Bun runtime to 1.4.5. Synthetic local regression tests, the documented Linux gate, and independent P0–P2 review passed.

Co-authored-by: Sebastien Tardif <SebTardif@ncf.ca>

## [android](https://github.com/topics/android)
- [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy) [15](https://github.com/Genymobile/scrcpy/commits): Update links to 5.1
- [Snapchat/Valdi](https://github.com/Snapchat/Valdi) [3](https://github.com/Snapchat/Valdi/commits): Internal Change

GitOrigin-RevId: b0d3da4540230064ce47cffee8f807b031821471
- [airbnb/DeepLinkDispatch](https://github.com/airbnb/DeepLinkDispatch) [1](https://github.com/airbnb/DeepLinkDispatch/commits): Match registries in parallel by default (#403)

* Match registries in parallel when an executor is given

BaseDeepLinkDelegate.findEntry matches every registry one after another. Apps
with many modules have one registry per module, often well over a hundred, so
a single lookup can take several milliseconds on the main thread.

BaseDeepLinkDelegate takes a new optional registryMatchExecutor. When set,
ParallelRegistryMatcher splits the registries into chunks (at most one per
core, at least 16 registries per chunk) and matches them on the executor. The
calling thread claims chunks too and only waits for chunks another thread has
already started, so a busy, dropping or rejecting executor cannot deadlock or
stall matching. Results keep registry order, so concreteness sorting and
duplicate detection behave exactly as before. Without an executor nothing
changes.

In a large app on a recent phone, passing Dispatchers.Default.asExecutor()
made findEntry roughly 2x faster.

* Match registries in parallel by default

Apps get the faster lookup without changing any code. When no executor is
passed, BaseDeepLinkDelegate uses a pool shared across the process: one daemon
thread per core minus one (the caller matches a chunk itself). It is created
the first time a delegate has enough registries to split into chunks, and its
threads exit after a minute without work, so apps with fewer than 32
registries never start a thread. Passing null keeps the old sequential
matching; apps can still pass their own executor, such as
Dispatchers.Default.asExecutor(), to reuse threads they already keep warm.

* Recommend Dispatchers.Default for apps that use coroutines

---------

Co-authored-by: Andreas Rossbacher <andreas.rossbacher@airbnb.com>
- [fastlane/fastlane](https://github.com/fastlane/fastlane) [1](https://github.com/fastlane/fastlane/commits): [frameit] read UTF-16 .strings files without a shell (#30849)

A screenshots folder whose name contains $, a backtick or a double quote broke reading its title.strings and keyword.strings, because the path went through a shell.

Co-authored-by: Zachariah Mithani (AploSec) <zachariah@aplosai.com>

## [database](https://github.com/topics/database)
- [ClickHouse/clickhouse-go](https://github.com/ClickHouse/clickhouse-go) [3](https://github.com/ClickHouse/clickhouse-go/commits): ci: align run-tests-cloud pull request trigger with clickhouse-js (#2312)

Run the Cloud tests on a pull request through `pull_request`
(`types: [labeled]`), only for the `tests:run-cloud` label and only for
branches of this repository, as `tests-cloud.yml` of clickhouse-js does.
The workflow sets no permissions; `test` gets `contents: read`, and a
separate `remove-label` job removes the label with `pull-requests: write`.

Closes #2311

Co-authored-by: Polyglot AI <293096396+polyglotAI-bot@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
- [dbcli/mycli](https://github.com/dbcli/mycli) [3](https://github.com/dbcli/mycli/commits): Fix quoted source throttle values on Windows (#2535)

Co-authored-by: Roland Walker <walker@pobox.com>
- [supabase/supabase-swift](https://github.com/supabase/supabase-swift) [1](https://github.com/supabase/supabase-swift/commits): refactor: share the stopwatch and in-list quoting helpers, and simplify retry checks (#1963)

- Move the elapsed-time helper that Realtime and Storage each had into
  Helpers as `stopwatch(on:)`.
- Add `escapePostgRESTInListElement` to Helpers, so Realtime no longer
  builds the `in.(…)` quoting rule itself, and make its building blocks
  private.
- Check the resumable upload retry timeout in one place,
  `Retries.outlast(_:after:)`, instead of three.
- Build one `ResumableStore` per registry call instead of one per stale
  record.
- In xcodebuild.sh, boot a simulator only when the destination names one,
  and set the test time allowance once.

## [docker](https://github.com/topics/docker), [homelab](https://github.com/topics/homelab)
- [arnegiacomo/fugleramme](https://github.com/arnegiacomo/fugleramme) [1](https://github.com/arnegiacomo/fugleramme/commits): chore(assets): #406 add 17 birds for Sydney and Newcastle

- Acanthiza nana / Yellow Thornbill
- Ailuroedus crassirostris / Green Catbird
- Centropus phasianinus / Pheasant Coucal
- Cisticola exilis / Golden-headed Cisticola
- Corcorax melanorhamphos / White-winged Chough
- Dicaeum hirundinaceum / Mistletoebird
- Gerygone olivacea / White-throated Gerygone
- Haliastur indus / Brahminy Kite
- Himantopus leucocephalus / Pied Stilt
- Lichmera indistincta / Brown Honeyeater
- Melithreptus lunatus / White-naped Honeyeater
- Merops ornatus / Rainbow Bee-eater
- Myiagra inquieta / Restless Flycatcher
- Myiagra rubecula / Leaden Flycatcher
- Neochmia temporalis / Red-browed Finch
- Ninox strenua / Powerful Owl
- Stizoptera bichenovii / Double-barred Finch, 2 variants

The coucal is the Smithsonian copy with the tail and leaf ends its gutter hides taken from the Kansas copy.
- [khuedoan/homelab](https://github.com/khuedoan/homelab) [1](https://github.com/khuedoan/homelab/commits): chore(dns): migrate page verification record

## [esp32](https://github.com/topics/esp32)
- [ESPARGOS/pyespargos](https://github.com/ESPARGOS/pyespargos) [17](https://github.com/ESPARGOS/pyespargos/commits): Handle half-sample offsets when aligning WiFi IQ captures
- [rmk-rs/rmk](https://github.com/rmk-rs/rmk) [5](https://github.com/rmk-rs/rmk/commits): Merge pull request #1561 from rmk-rs/daily_review/20261212-response-size-test
- [schreibfaul1/ESP32-audioI2S](https://github.com/schreibfaul1/ESP32-audioI2S) [4](https://github.com/schreibfaul1/ESP32-audioI2S/commits): cacheSamples() resamples the same frame twice when SamplesBuff is full → playback ~2× slow and distorted (setOutputSampleRate)
 #1457
- [arendst/Tasmota](https://github.com/arendst/Tasmota) [3](https://github.com/arendst/Tasmota/commits): Add support for MCP41U83 10-bit digital potentiometer (#25397)

* Support for MCP41U83 10-bit digital potentiometer in I2C mode with commands `Mcp41Wiper`, `Mcp41NvWiper`, `Mcp41Tcon` and `Mcp41Reset`

* add commented define in my_user_config.h

* Add GPIOViewer pin assignment for core 3

* MiEL HVAC: offer air direction only while i-See control is active (#25396)

The unit takes air direction only while the i-See control is on, which it reports as heat_isee, dry_isee or cool_isee. In plain modes the commands are accepted but the unit keeps even, so the controls are misleading. Reject even, indirect and direct there with SensorOff (Modbus exception 03), and hide air direction and the I-See horizontal vane entry in the web panel, Home Assistant discovery and SENSOR. Off still passes. The i-See control itself can only be switched with the remote control.

* Support for MCP41U83 10-bit digital potentiometer in I2C mode with commands `Mcp41Wiper`, `Mcp41NvWiper`, `Mcp41Tcon` and `Mcp41Reset`

* add commented define in my_user_config.h

* revert changes in CHANGELOG.md and RELEASENOTES.md (maintainer will add the changes)

---------

Co-authored-by: Philippe Maire <philippe.maire@id4us.fr>
Co-authored-by: Theo Arends <11044339+arendst@users.noreply.github.com>
Co-authored-by: Grzegorz <grzegorz914@icloud.com>
- [espressif/idf-extra-components](https://github.com/espressif/idf-extra-components) [3](https://github.com/espressif/idf-extra-components/commits): Merge pull request #940 from Junius00/feat/json-parser-key-accessor

feat(json_parser): add member name accessors by index (2.1.0)
- [platformio/platformio-core](https://github.com/platformio/platformio-core) [2](https://github.com/platformio/platformio-core/commits): Use api.accounts.piolabs.com and its /v1/pages for account pages (#5593)

Core now knows a single PlatformIO Account host, the API at
api.accounts.piolabs.com. `pio account password`, `update` and `forgot`
open the API's /v1/pages/<action>, which sends the browser on to the
sign-in pages, instead of building sign-in URLs from a hardcoded host.

When the account service rejects a stored session, the error now says
the session has expired and to run `pio account login`.
- [crosspoint-reader/crosspoint-reader](https://github.com/crosspoint-reader/crosspoint-reader) [1](https://github.com/crosspoint-reader/crosspoint-reader/commits): Measure VCOM on UC8179/UC8279 panels and use median
- [esphome/esphome](https://github.com/esphome/esphome) [1](https://github.com/esphome/esphome/commits): [const] Move CONF_P, CONF_PID and CONF_PWM to shared constants (#24117)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
- [luc-github/ESP3D](https://github.com/luc-github/ESP3D) [1](https://github.com/luc-github/ESP3D/commits): Keep GRBL stream alive during long moves in gcode host (#1157)

* Keep GRBL stream alive during long moves in gcode host

GRBL only sends "ok" once its planner buffer has room, so a long, slow
move can take longer than ESP_HOST_TIMEOUT and the stream aborts with a
timeout even though the machine is fine.

While waiting for an ack on GRBL/grblHAL, poll the status with a
realtime '?' every second and reset the ack timeout when the report
shows the machine is still busy (Run/Hold/Jog/Door).

* Handle more GRBL states in gcode host ack wait

- Treat Home ($H) and Tool (grblHAL M6) as busy so they don't time out
- Stop the stream immediately on Alarm with a new ERROR_ALARM code
- Document that Hold/Door keep the stream waiting until resume or abort
- Wrap the whole HOST_WAIT4_ACK case in one block, add isGrbl() helper
- Reset the status poll timestamp when a stream starts

## [extension](https://github.com/topics/extension)
- [fishjar/kiss-translator](https://github.com/fishjar/kiss-translator) [4](https://github.com/fishjar/kiss-translator/commits): feat(local-ai): add Hy-MT3 GGUF and ONNX models (#1495)
- [brookhong/Surfingkeys](https://github.com/brookhong/Surfingkeys) [1](https://github.com/brookhong/Surfingkeys/commits): fix(llm): keep stream events that are split over two reads (#2480)

## [free](https://github.com/topics/free)
- [public-apis/public-apis](https://github.com/public-apis/public-apis) [30](https://github.com/public-apis/public-apis/commits): Merge pull request #9234 from szp2005/add-remove-ac-api

Add remove.ac API
- [gibbok/typescript-book](https://github.com/gibbok/typescript-book) [1](https://github.com/gibbok/typescript-book/commits): docs(news): cover TypeScript 7.1 release candidate in all locales (#311)

## [go](https://github.com/topics/go)
- [d2lang/d2](https://github.com/d2lang/d2) [14](https://github.com/d2lang/d2/commits): Merge pull request #3311 from d2lang/fix/tala-nonortho-scope

d2talalayout: keep shape: hierarchy {orthogonal: false} in its scope
- [wader/fq](https://github.com/wader/fq) [9](https://github.com/wader/fq/commits): Merge pull request #1472 from wader/gomod-update

mod: go get -u
- [mjpclab/go-http-file-server](https://github.com/mjpclab/go-http-file-server) [7](https://github.com/mjpclab/go-http-file-server/commits): fix: prevent path traversal via backslash on Windows

`CleanUrlPath` only treated `/` as separator, so a request path with
encoded backslashes like `/%5c..%5c..%5cWindows%5cwin.ini` survived
cleaning, then `filepath.Clean` on Windows resolved the `..` segments
above the root or alias directory. It also bypassed URL based checks
such as `--auth /dir`.

Convert backslash to slash in `CleanUrlPath` on Windows. Also respond
400 without touching the file system if the resolved path is still
outside the root or alias directory of the handler.

Fixes https://github.com/mjpclab/go-http-file-server/issues/57
- [air-verse/air](https://github.com/air-verse/air) [4](https://github.com/air-verse/air/commits): fix: clean ./ and repeated slashes in exclude_dir, exclude_file and include_file (#970)

* fix: clean ./ and repeated slashes in exclude_dir, exclude_file and include_file

exclude_dir, exclude_file and include_file entries were only trimmed of spaces and one
trailing slash, so "./vendor" or "web//node_modules" never matched the relative
paths they are compared with and were silently ignored. Clean them with
filepath.Clean like include_dir entries already are.

* test: build expected paths from the resolved root and OS separators

preprocess resolves symlinks in Root (on macOS /var -> /private/var), so
TestPreprocessCleansPathEntries now builds its paths from cfg.Root after
preprocess. include_file is cleaned with filepath.Clean, so on Windows
TestCheckNilSliceShouldBeenOverwrite expects test\not_a_test.go.
- [gorse-io/gorse](https://github.com/gorse-io/gorse) [4](https://github.com/gorse-io/gorse/commits): perf: schedule batch matrix products in contiguous ranges (#1450)
- [twmb/franz-go](https://github.com/twmb/franz-go) [3](https://github.com/twmb/franz-go/commits): Merge pull request #1635 from twmb/kfake-blackhole-no-decompress

kfake: skip decompressing batches under BlackholeProduce

## [golang](https://github.com/topics/golang)
- [gojue/ecapture](https://github.com/gojue/ecapture) [12](https://github.com/gojue/ecapture/commits): probe: convert bpf monotonic timestamps to wall-clock time (#1142)

* probe: convert bpf monotonic timestamps to wall-clock time

Hook-based text events carry bpf_ktime_get_ns(), which is
CLOCK_MONOTONIC (nanoseconds since boot). The typed event publisher read
those nanoseconds as Unix epoch time, so the TextEvent timestamp written
to JSON outputs and the Protobuf v2 stream was the uptime in seconds
(a date in January 1970) for the OpenSSL, GoTLS, GnuTLS, NSPR and
PostgreSQL modules, contrary to the "Unix seconds" contract in
protobuf/PROTOCOLS.md. The NSPR text line printed the same 1970 date,
and MySQL events fell back to the dispatch time. OpenSSL String() and
StringHex() already converted the value, but through a helper that
panicked if clock_gettime failed.

Add pkg/util/clock with a cached CLOCK_REALTIME - CLOCK_MONOTONIC
offset (refreshed at most once per second) and MonoToWall, define
domain.WallClockEvent, and implement WallTime() on every text event
with a monotonic timestamp. The publisher prefers WallTime(); the OpenSSL
and NSPR String methods use it. A GoTLS event whose zero wire timestamp
was already replaced by wall-clock time in DecodeFromBytes is not
converted again.

Perf reorder keeps using the raw monotonic value (PerfMonoNs), and the
pcapng handler keeps its own conversion, so no timestamp is converted
twice.

* probe: convert only known monotonic event timestamps

Keep Unix timestamps intact and fall back safely for missing or
unrepresentable samples. Cover delayed delivery and retain the NSPR
timestamp accessor so text formatting stays independent.

---------

Co-authored-by: CFC4N <cfc4n.cs@gmail.com>
- [owulveryck/goMarkableStream](https://github.com/owulveryck/goMarkableStream) [11](https://github.com/owulveryck/goMarkableStream/commits): Merge pull request #172 from owulveryck/ci/arm-coverage

CI: cover tablet targets, test NEON against a reference, fix two RM2 idle-detection bugs
- [daptin/daptin](https://github.com/daptin/daptin) [5](https://github.com/daptin/daptin/commits): Merge pull request #353 from Beehtrix/fix/constraint-errors-270

Name the rejected column in database constraint errors
- [cshum/imagor](https://github.com/cshum/imagor) [3](https://github.com/cshum/imagor/commits): docs(benchmarks): simplify architecture wording (#932)

* docs(benchmarks): simplify architecture wording

## [klipper](https://github.com/topics/klipper), [moonraker](https://github.com/topics/moonraker)
- [KlipperScreen/KlipperScreen](https://github.com/KlipperScreen/KlipperScreen) [2](https://github.com/KlipperScreen/KlipperScreen/commits): fix: show every prompt_text line of a macro prompt (#1825)

* fix: show every prompt_text line of a macro prompt

Each action:prompt_text replaced the previous text, so a prompt with
several text lines showed only the last one; Mainsail and Fluidd show
all of them. Append each line instead (prompt_begin still resets the
text). A bare prompt_text is no longer shown literally, and text that
contains the word prompt_text is kept intact.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* refactor(prompts): lstrip the prompt_text line

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

---------

Co-authored-by: tetsu97 <tetsu97@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
- [fluidd-core/fluidd](https://github.com/fluidd-core/fluidd) [1](https://github.com/fluidd-core/fluidd/commits): docs: bump zensical to 0.1.6

Signed-off-by: Pedro Lamas <pedrolamas@gmail.com>

## [machine-learning](https://github.com/topics/machine-learning)
- [lakehq/sail](https://github.com/lakehq/sail) [4](https://github.com/lakehq/sail/commits): fix: unity catalog delta api, vended credentials, and delta lake bugs (#3252)

Co-authored-by: xiaolong <xiaolong@lakesail.com>
- [skypilot-org/skypilot](https://github.com/skypilot-org/skypilot) [4](https://github.com/skypilot-org/skypilot/commits): [Jobs] Add jobs.status_check.network_check to turn off the controller's network check (#11641)

* [Jobs] Add jobs.status_check.network_check to turn off the controller's network check

Before each status check of a managed job, the jobs controller sends an
HTTPS HEAD request to https://8.8.8.8, then https://1.1.1.1, and skips
the status check if neither answers. On a network that blocks outbound
traffic to these addresses, the check always fails and the controller
never checks its jobs again: they stay RUNNING after they finish, and
preemptions and failures are not recovered.

Add `jobs.status_check.network_check` (default true). When false, the
monitor loops (including strategies that call
controller.check_network_connection) skip the check and poll the job
directly; a poll that fails on a network error goes through the existing
transient-error budgets in jobs.status_check. The controller's log line
for a failed check now names the setting.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
Agent: network-check-opt-out (claude-opus-5-5 xhigh)

* [Jobs] Docs: network_check applies to jobs submitted after it is set

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
Agent: network-check-opt-out (claude-opus-5-5 xhigh)

* [Jobs] network_check: cover pool status, document the tradeoffs, loop tests

- Move the setting's reader to controller_utils.jobs_network_check_enabled
  and use it for `sky jobs pool status` too: pools run on the jobs
  controller, so pool status skips its synchronous network check when the
  setting is off. `sky serve status` still checks.
- Docs: what turning the check off gives up (an outage of the
  controller's own network longer than both status-check budgets leads to
  recovery; raise the budgets if such outages are expected), how to apply
  it to a running job (cancel and resubmit), pool and serve status, and a
  note on the airgap page, since the check does not use an HTTP proxy.
- The controller's log line says the setting applies to jobs submitted
  after it is set.
- Schema comment mentions the switch.
- Tests: monitor-loop tests with the check failing (off: polls through
  transient errors and succeeds, no recovery; default: never polls), and
  pool/service status with the setting on and off.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
Agent: network-check-opt-out (claude-opus-5-5 xhigh)

* [Jobs] network_check: make it a server setting; precise docs on recovery

- Add jobs.status_check.network_check to SKIPPED_CLIENT_OVERRIDE_KEYS.
  Whether the controller can reach the check's public addresses depends
  on the API server's network, so the server's config sets it and a
  client's value is ignored (with the usual warning). Each job still
  saves the value in effect at submission, which now comes from the
  server's config.
- Docs: set it in the API server's config. Describe the two failure
  paths with the check off precisely: if the cloud provider cannot be
  reached either, the controller retries within the status-check
  budgets; if the provider reports the nodes running but the controller
  cannot reach the cluster, it recovers the job right away, as it does
  with the check on whenever the check succeeds.
- The controller's log line names the API server's config.
- Test: a client's value is ignored and the server's applies (fails
  without the SKIPPED_CLIENT_OVERRIDE_KEYS entry).

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
Agent: network-check-opt-out (claude-opus-5-5 xhigh)

* [Jobs] network_check: fix string quote in the controller log line

pylint-quotes rejected the double-quoted string added in the previous
commit; reword so every part uses single quotes.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
Agent: network-check-opt-out (claude-opus-5-5 xhigh)

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
- [microsoft/ML-For-Beginners](https://github.com/microsoft/ML-For-Beginners) [1](https://github.com/microsoft/ML-For-Beginners/commits): Merge pull request #1106 from microsoft/update-translations

chore(i18n): sync translations with latest source changes

## [macos](https://github.com/topics/macos)
- [yetone/magpie](https://github.com/yetone/magpie) [162](https://github.com/yetone/magpie/commits): imgmask: PP-OCR, downloaded from Settings, reads images on every system

rigentei on X asked for a local PP-OCR model, downloaded on request like
the masking models, so that text in images is read without Tesseract on
Linux. Settings > Privacy now offers PP-OCRv6 (31.2 MB, Apache-2.0).
Once it is downloaded, imgmask reads images with it on every system, in
place of Vision, Windows OCR or Tesseract. Without it, images are read
as before. Deleting it brings back the system's reader.

- internal/ppocr: a pure-Go ONNX runner for PP-OCRv6_small's det and rec
  graphs, so nothing native is installed and the Docker image (CGO off,
  debian:13-slim with only ca-certificates and curl) runs it as is.
  Each Conv's bias, batch norm and Relu/GELU are fused into it. Gemm has
  asm kernels on arm64 and on amd64 (AVX2+FMA, else Go).
- internal/pii/ocr.go: the three files at pinned Hugging Face revisions,
  each checked against a sha256 taken from the publisher's own listing.
  They download through the same path as the masking models, are kept
  and moved beside them, and are left in place when the masking models
  are removed.
- internal/imgmask/ppocr.go: `current` asks pii.OCRInstalled each time.
  Reads are cached by image hash and reader name, and a loaded model is
  let go after 5 idle minutes or once its files are gone.
- GUI: /api/image-reader (download, progress, remove). The redact
  plugin's row sits right under "Text in images" where the system has no
  reader, and under Advanced (folded) where it has one. Delete asks
  first. Strings in en, zh, zh-TW, ja and de.
- docs/subsystems/gateway-routing.md says all of this.

Recognition (expected phrases found; real = 3 magpie screenshots, en/ja/zh,
140 phrases; synthetic = 8 generated chat/terminal/UI images holding keys,
emails, phones and passwords, 44 values; same images and scorer for all):

  reader (where)                          real      synthetic  time
  PP-OCRv6 (Linux Docker, arm64)          133/140   44/44      5.4s
  Tesseract 5.5.0 chi_sim+eng (Docker)    104/140   34/44      6.1s
  PP-OCRv6 (Windows, Ryzen AI MAX+ 395)   133/140   44/44      6.8s
  Windows OCR en-US+zh-Hans               118/140   30/44      1.1s
  PP-OCRv6 (macOS, mote, load ~39)        133/140   44/44      15.6s
  Vision (macOS, mote)                     98/140   34/44      0.8s

Tesseract read 1 or 2 of the 5 terminal values (sk-live key, ghp_ token,
postgres URL), and Windows OCR read 0 or 1. Vision missed most of the
CJK text. PP-OCR's 7 misses are short brand names and one line on the
Japanese add-provider sheet.

What was run:
- Docker on HQ (OrbStack, plain debian:13-slim, linux/arm64 build of
  this tree): `magpie serve --web` in a sandbox HOME, then a real
  download through /api/image-reader (7 to 23s). sha256 and size of all
  three files matched the pins. /api/settings imageReader read
  "PP-OCRv6". Masking.JSONHits on 4 screenshots covered every key, email,
  phone and password the text rules found (outputs looked at). The
  remove left 0 files. The measurement above, then TestMaskRealScreenshot
  and the PP-OCR tests, both with Tesseract installed and with it purged.
- Windows (xiaomi-gpu, win-run): ppocr (AVX2 kernel against Go), pii,
  imgmask with the real files (TestMaskRealScreenshot on Windows OCR and
  PP-OCRv6), gui's image-reader tests, and the measurement.
- Broken by hand on Windows:
  - `current` never choosing PP-OCR: TestPPOCRWhenDownloaded red.
  - always choosing it, with no fallback: TestPPOCRWhenDownloaded red
    ("not downloaded: read by {}, want the system's").
  - one pinned sha256 changed: TestOCRFilesAreThePublishers red.
  TestImageReaderRoutes and TestPrivacyModelRemoveKeepsPPOCR fail to
  build on the old code, as does image-reader.test.cjs's row.
- GUI on mote: image-reader.test.cjs 63/63 (Chromium and WebKit; en, zh,
  zh-TW, ja, de; 1100 and 640px) with the i18n guards, screenshots looked
  at.
- GUI on mote at this head, 416/416: card-gap, image-reader,
  privacy-model, privacy-model-device, redact-images, redact-kinds,
  redact-route and the settings-* layout and search files, with the i18n
  guards.
- gofmt -l clean. go vet -tags nogui ./..., GOOS=linux go vet -tags
  nogui ./... and GOOS=windows go vet ./... ok (mote).
- Every package that imports imgmask, pii or ppocr, on Windows: ppocr,
  pii, imgmask, masking, memembed, redact, uninstall ok. internal/gui's
  TestEveryRouteIsNamedForTheCLI was red on the new route, so
  /api/image-reader is now named in internal/cli/settings_parity_test.go
  (stage 2, as /api/privacy-model is), and gui and cli are ok. Five
  other internal/gui tests fail on Windows the same way at origin/main
  44c72207ab, each with an open issue: TestGatewayHeldByAContainer (#5324),
  TestStateSaysGatewayMode (#9587), TestPluginAgentMissingSaysSo (#5324),
  TestSaveRemoteMagpieUnreachedSaysHow (#9756) and
  TestGatewayModeStatsNameTheGatewaySessions (#9656).
- Not run before the push: the full `go test ./...` and the whole GUI
  suite. Both are queued on mote's suite.lock behind about ten other
  sessions' suites. internal/gateway was left to CI.

Not tried: WSL (xiaomi-gpu's D: is full, 0x80070070), so Linux ran in
Docker on HQ, which is the Mac mini dev host. Linux amd64 was not run in
Docker; its AVX2 kernel ran on Windows. Not tried in the desktop app's
Linux WebKitGTK window. No real request went to a vendor.
- [ly05010419/MacNativeGames](https://github.com/ly05010419/MacNativeGames) [46](https://github.com/ly05010419/MacNativeGames/commits): docs(launcher): 1.2.4's update notes are the user's seven lines

User 2026-12-12: the list they pasted (the Nintendo Switch 2 Edition of Tears of the Kingdom and Mario Kart 8 Deluxe as
new games; Animal Crossing's Resolution follows the window; Breath of the Wild 1.9.0's colour filter, frame
interpolation and the inventory; Tears of the Kingdom's own 1.4.3 cheats; lz4; Ocarina of Time's Fast Travel names),
in their words and punctuation, the English translated. Accepted in approve_notes.py: 1.2.4,
sha256 fff9299532f7ad28d4732e76c5c4a315bb8e89361034679dfcc0a7384e4523a3.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01WYKg7tKhUBHCMys62nR2Tt
- [trycua/cua](https://github.com/trycua/cua) [14](https://github.com/trycua/cua/commits): fix(cua-driver): confirm the Windows debugging prompt closes after Allow (#9468)

* fix(cua-driver): confirm the Windows debugging prompt closes after Allow

* fix(cua-driver): keep the Windows consent observation future Send
- [electrikmilk/cherri](https://github.com/electrikmilk/cherri) [11](https://github.com/electrikmilk/cherri/commits): Add Agent Skill link to resources section
- [pqrs-org/Karabiner-Elements](https://github.com/pqrs-org/Karabiner-Elements) [5](https://github.com/pqrs-org/Karabiner-Elements/commits): Fix build error
- [tw93/MiaoYan](https://github.com/tw93/MiaoYan) [4](https://github.com/tw93/MiaoYan/commits): feat(export): polish Word alert callouts, EXIF orientation, and large photo sizing

Polish Word (.docx) export edge cases across Word, WPS, Pages, and Quick Look:
1. Strip inline .markdown-alert-icon SVGs (avoiding empty fallback SVG blips) and add a colored 3px left accent border on GitHub Alert callouts.
2. Bake non-upright EXIF image orientations (so iPhone portrait photos never show sideways) and cap huge photos (>512 KB, >1600px) at 1600px (255 DPI on A4) via ImageIO while leaving compact upright images zero-copy.

Verification:
- MermaidExportTests/testWordExportProducesValidDocxWithHeadingsEquationsLocalImageAndMermaid (verifies GitHub Alert body preserved with zero svgBlip, plus image normalization and WPS-safe fonts)
- swiftlint lint --strict, swift-format lint --recursive . --strict, scripts unittest (47/47)

Revert:
- git revert HEAD restores previous alert and image passthrough handling.
- [Clipy/Clipy](https://github.com/Clipy/Clipy) [3](https://github.com/Clipy/Clipy/commits): Keep Finder icons out of file URL previews (#828)
- [permissionlesstech/bitchat](https://github.com/permissionlesstech/bitchat) [3](https://github.com/permissionlesstech/bitchat/commits): Keep solo BLE scans continuous and reset nearby alerts across suspension (#2505)

Co-authored-by: jack <jackjackbits@users.noreply.github.com>
- [MarkEdit-app/MarkEdit](https://github.com/MarkEdit-app/MarkEdit) [2](https://github.com/MarkEdit-app/MarkEdit/commits): Fix cases where window.editor isn't always EditorView (#1967)
- [Planetable/Planet](https://github.com/Planetable/Planet) [2](https://github.com/Planetable/Planet/commits): Prevent app quit hang when IPFS daemon wedges during shutdown

go-ipfs 0.15 can hang indefinitely on `ipfs shutdown` after closing its API
and gateway listeners, leaving `process.waitUntilExit()` blocked on a Swift
Concurrency thread and preventing `NSApplication` from ever receiving
`reply(toApplicationShouldTerminate: true)`.

- Add non-blocking `IPFSCommand.run(timeout:)` with thread-safe pipe capture,
  bounded EOF draining on normal exit, and `SIGTERM` -> `SIGKILL` cleanup on
  timeout or task cancellation.
- Update `IPFSDaemon.shutdown(forAppTermination:)` and `launch()` to run
  `ipfs shutdown` asynchronously with a 3s timeout, wait for clean daemon exit,
  escalate `SIGTERM` -> `SIGKILL` with `pid > 0` guards if still running,
  deduplicate concurrent shutdowns, and abort superseded launches via a
  monotonic generation counter.
- Add `IPFSState.prepareForTermination()` to cancel offline status retries
  during quit.
- Guard `PlanetStatusManager.terminate()` against re-entrancy, invalidate the
  scheduled tasks timer on the main thread, cancel cleanup work on timeout,
  and enforce an 8s hard termination deadline with a nonisolated daemon kill
  fallback so quitting always completes.
- [argmaxinc/argmax-oss-swift](https://github.com/argmaxinc/argmax-oss-swift) [1](https://github.com/argmaxinc/argmax-oss-swift/commits): Number merged transcription segments sequentially (#568)
- [mattt/iMCP](https://github.com/mattt/iMCP) [1](https://github.com/mattt/iMCP/commits): Return the text Notes recognized in images and handwriting (#428)

* Return the text Notes recognized in images and handwriting from notes_read and notes_attachments

* Cap total recognized text per result and document observed OCR format

* Handle CRLF in firstReadings, short-circuit exhausted budget, and fix doc comment

---------

Co-authored-by: Oliver Ames <oliver@amesvt.com>
- [onevcat/Kingfisher](https://github.com/onevcat/Kingfisher) [1](https://github.com/onevcat/Kingfisher/commits): Merge pull request #2664 from karthikbedre/fix/retry-context-latest-error

Keep the latest error in the retry context so a cancelled retry stops
- [serhii-londar/open-source-mac-os-apps](https://github.com/serhii-londar/open-source-mac-os-apps) [1](https://github.com/serhii-londar/open-source-mac-os-apps/commits): Update README, repo stats and thumbnails
- [steipete/RepoBar](https://github.com/steipete/RepoBar) [1](https://github.com/steipete/RepoBar/commits): build(deps): refresh image handling and CI dependencies

Update Kingfisher to 8.17.1 for macOS memory-cost accounting and progressive-image fixes; refresh setup-node to 7.2.0 in CI and release verification. Preserve the documented Swift 6.2 floor by deferring SwiftLog 1.18.

Validation: 24 CLI/packaging tests, 11 release-validation tests, two-job Kingfisher build, workflow lint, independent P0–P2 review, and exact-head macOS/iOS CI passed.

## [markdown](https://github.com/topics/markdown)
- [markedjs/marked](https://github.com/markedjs/marked) [10](https://github.com/markedjs/marked/commits): test: combine demo test files (#4379)
- [RivoLink/leaf](https://github.com/RivoLink/leaf) [8](https://github.com/RivoLink/leaf/commits): Merge pull request #408 from RivoLink/chore/drop-redundant-regex-flag

chore: drop redundant regex flag

## [mcp](https://github.com/topics/mcp)
- [modelcontextprotocol/swift-sdk](https://github.com/modelcontextprotocol/swift-sdk) [62](https://github.com/modelcontextprotocol/swift-sdk/commits): Merge pull request #456 from modelcontextprotocol/dependabot/npm_and_yarn/interop/ts-client/npm_and_yarn-c0024d480f

chore(deps): bump the npm_and_yarn group across 2 directories with 3 updates
- [DIYgod/pinky](https://github.com/DIYgod/pinky) [10](https://github.com/DIYgod/pinky/commits): chore(release): 2026.1212.3

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

## [networking](https://github.com/topics/networking)
- [daijro/camoufox](https://github.com/daijro/camoufox) [8](https://github.com/daijro/camoufox/commits): ci: main names a camoucore commit in ci/driver-ref; document a paired change (#1197)

A pull request that needs unreleased driver code names a camoucore branch in
ci/driver-ref. Merged like that, main depends on a branch that is deleted when
its camoucore pull request merges, and then fails in the driver's checkout
step on a change it never made. The resolve job, which every run starts with,
a carried push included, now fails main unless the ref is empty or a full
commit (camoucore's browser-ci, camou_browser_ci.pair, at the new
ci/browser-ci-ref). A pull request may still name a branch.

ci/README.md gains "A paired change": camoucore's CI can now test a launcher
pull request on the camoufox-dist build of the browser pull request it names
(python/camoufox/browser-ref there), so the two are tested against each other,
and the section gives the order they land in. It replaces the four-step list
under "The browser ships first", which left main naming a branch.

ci/release.py reads ci/driver-ref through the same shared reader.

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
- [tokio-rs/mio](https://github.com/tokio-rs/mio) [4](https://github.com/tokio-rs/mio/commits): Release v1.2.6 (#2073)

## [openai](https://github.com/topics/openai)
- [BerriAI/litellm](https://github.com/BerriAI/litellm) [61](https://github.com/BerriAI/litellm/commits): fix(proxy): restore budget emails with the pinned enterprise wheel (#58289)
- [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) [13](https://github.com/OpenHands/OpenHands/commits): fix(chat): link the composer git chips to the self-hosted GitLab host (#20643)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
- [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) [1](https://github.com/ggml-org/whisper.cpp/commits): examples : reject invalid n_dims in ggml_common_quantize_0 (#4240)

## [python](https://github.com/topics/python)
- [adafruit/circuitpython](https://github.com/adafruit/circuitpython) [20](https://github.com/adafruit/circuitpython/commits): Merge pull request #12090 from mmabey/mabey/espressif-nvm-atomic-replace

espressif: replace the nvm blob in place instead of erasing it first
- [vacanza/holidays](https://github.com/vacanza/holidays) [12](https://github.com/vacanza/holidays/commits): Update Taiwan and Taiwan Stock Exchange holidays: add Korean language support (#4503)

Co-authored-by: seunghyeon <208892671+seunghyeon1004@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
- [microsoft/Data-Science-For-Beginners](https://github.com/microsoft/Data-Science-For-Beginners) [4](https://github.com/microsoft/Data-Science-For-Beginners/commits): [Cloud/PDF] Validate Studio serving and improve PDF layout (#879)

Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>
- [pymupdf/PyMuPDF](https://github.com/pymupdf/PyMuPDF) [4](https://github.com/pymupdf/PyMuPDF/commits): tests/test_annots.py: test_4944(): update to match fix on mupdf master.
- [confident-ai/deepeval](https://github.com/confident-ai/deepeval) [3](https://github.com/confident-ai/deepeval/commits): docs: remove agent judge pages for now
- [danielgatis/rembg](https://github.com/danielgatis/rembg) [1](https://github.com/danielgatis/rembg/commits): Read stdin without asyncio in the b command so it works on Windows (#883)
- [pyodide/pyodide](https://github.com/pyodide/pyodide) [1](https://github.com/pyodide/pyodide/commits): Drop AbortSignal.any polyfill and use Promise.withResolvers (#6637)

Bump minimum supported runtimes to Firefox 124, Chrome 119, Safari 17.4, and Node.js 22.
- [TelegramPlayground/PyroTGFork](https://github.com/TelegramPlayground/PyroTGFork) [1](https://github.com/TelegramPlayground/PyroTGFork/commits): Update API scheme to Layer 237
- [vnpy/vnpy](https://github.com/vnpy/vnpy) [1](https://github.com/vnpy/vnpy/commits): [Mod] move GUI dependencies to optional gui extra

## [rust](https://github.com/topics/rust)
- [W-Mai/mirui](https://github.com/W-Mai/mirui) [8](https://github.com/W-Mai/mirui/commits): 🔖(release): v0.61.2 — modular mirui-live, FastModule MCU memory fix, and Playground Web Live-Link
- [embassy-rs/embassy](https://github.com/embassy-rs/embassy) [6](https://github.com/embassy-rs/embassy/commits): Merge pull request #7814 from embassy-rs/executor-unsoundness-fixes

executor: fix several unsoundnesses
- [probe-rs/probe-rs](https://github.com/probe-rs/probe-rs) [4](https://github.com/probe-rs/probe-rs/commits): lister: cache the usb list and use it in backends (#4860)

Signed-off-by: Sean Cross <sean@xobs.io>
- [ast-grep/ast-grep](https://github.com/ast-grep/ast-grep) [3](https://github.com/ast-grep/ast-grep/commits): fix(outline): keep Rust const and static visibility and mut (#3134)

* fix(outline): keep Rust const and static visibility and mut

The Rust const and static outline rules matched exact `pub const`,
`const`, `pub static` and `static` patterns and wrote a fixed signature.
A restricted visibility such as `pub(crate)` or `pub(super)` matched the
`pub` pattern, so the outline printed `pub const` for a crate-private
constant. `static mut` items matched no pattern and were left out.

Match `const_item` and `static_item` by kind, as the other Rust rules
do, and build the signature from the declaration up to the `=`.

* fix(outline): preserve equals signs in Rust declaration types

Remove const and static initializers using the declaration separator and its sibling semicolon. Keep associated-type bindings and const expressions in declaration types, with regression coverage for constants and mutable and immutable statics.

* refactor(outline): simplify Rust const and static matchers

---------

Co-authored-by: HerringtonDarkholme <2883231+HerringtonDarkholme@users.noreply.github.com>
- [tokio-rs/tracing](https://github.com/tokio-rs/tracing) [2](https://github.com/tokio-rs/tracing/commits): chore: prepare tracing-attributes 0.1.32 (#3699)

# 0.1.32 (December 11, 2026)

### Added

- Allow ansi sanitization to be disabled ([#3484])

### Changed

- Silence clippy lints for `#[instrument]` on async functions for crates that warn on `implicit_return` ([#3485])
- Upgrade `syn` to 3.0 ([#3594])
- Bump MSRV to 1.71 ([#3629])

### Fixed

- Fix duplicate check for `parent` and `follows_from` ([#3630])

[#3484]: https://github.com/tokio-rs/tracing/pull/3484
[#3485]: https://github.com/tokio-rs/tracing/pull/3485
[#3594]: https://github.com/tokio-rs/tracing/pull/3594
[#3629]: https://github.com/tokio-rs/tracing/pull/3629
[#3630]: https://github.com/tokio-rs/tracing/pull/3630
- [google/OpenSK](https://github.com/google/OpenSK) [1](https://github.com/google/OpenSK/commits): Add unbounded CBOR credential ID v2 format (#854)

* Add unbounded CBOR credential ID v2 format

Support credential CBOR payloads exceeding v1's 191-byte limit (such as OpenTitan hardware-wrapped
P-384 keys, P-256/Ed25519 keys with credBlob, and future PQC keys):

- Add CBOR credential ID v2 (version 0x02) using standard PKCS#7 padding (1..=16 bytes) with no
  upper length bound when the encoded CBOR payload exceeds 191 bytes, while keeping fixed-size
  241-byte v1 (0x01) IDs for payloads up to 191 bytes.
- Remove MAX_CREDENTIAL_ID_SIZE and omit optional maxCredentialIdLength (0x08) from
  authenticatorGetInfo.
- Encode credentialIdLength in MakeCredential authData as a full big-endian u16 instead of capping
  at 0xFF (keeping the 1-byte U2F limit in ctap1.rs).
- Bump third_party/wasefire to 195cb31a (OpenTitan AES-256-KWP key wrapping: 120B for P-256/Ed25519,
  152B for P-384) and add unit and CTAP round-trip tests covering OpenTitan and PQC-sized wrapped
  keys.

* review
- [YuhanLiin/micropb](https://github.com/YuhanLiin/micropb) [1](https://github.com/YuhanLiin/micropb/commits): Merge pull request #51 from YuhanLiin/corner-cases

Decoding fixes: wire type check for oneof variants and "last-one-wins" for default fields

## [s3](https://github.com/topics/s3)
- [Altinity/clickhouse-backup](https://github.com/Altinity/clickhouse-backup) [5](https://github.com/Altinity/clickhouse-backup/commits): Merge pull request #1720 from Altinity/metrics_listen_1680

api: serve /metrics on separate api.metrics_listen address
- [benbjohnson/litestream](https://github.com/benbjohnson/litestream) [5](https://github.com/benbjohnson/litestream/commits): fix: verify WAL continuity after restart (#1550)

Co-authored-by: mikamikasuki <211269698+mikamikasuki@users.noreply.github.com>
Co-authored-by: Cory LaNou <cory@lanou.com>

## [swift](https://github.com/topics/swift)
- [apple/swift-async-algorithms](https://github.com/apple/swift-async-algorithms) [1](https://github.com/apple/swift-async-algorithms/commits): [FlatMapLatest] Fix crash and hang under a single consumer (#442)

- `startInnerTask` mutated the state machine without holding the lock; a
  stale write-back could resurrect an already resumed downstream
  continuation (trapping in `next(for:)`) or erase a freshly stored
  one (hanging the consumer)
- Hold the lock across inner task creation and registration so the
  task body cannot transition state before the task is registered,
  matching `startOuterTask`
- `next(for:)` asserted state was unchanged across the unlock/relock
  window in `FlatMapLatestStorage.next()`; serve buffered elements or
  the finished state instead of trapping (apple#437)
- Add a stress regression test based on the issue's reproduction
- [steipete/Trimmy](https://github.com/steipete/Trimmy) [1](https://github.com/steipete/Trimmy/commits): fix: preserve copy sources, specific URL rules, and prose (#78)

All checks green at this head.

## [wearable](https://github.com/topics/wearable), [wearables](https://github.com/topics/wearables)
- [OpenStrap/edge](https://github.com/OpenStrap/edge) [20](https://github.com/OpenStrap/edge/commits): Merge pull request #1157 from OpenStrap/feat/compare-days

compare days: two days side by side on the trends tab
- [Mentra-Community/MentraOS](https://github.com/Mentra-Community/MentraOS) [4](https://github.com/Mentra-Community/MentraOS/commits): Merge pull request #2880 from Mentra-Community/claude/pr-ota-index-per-model

PR OTA index: each model's entry lands when its own firmware exists

GitOrigin-RevId: eadf1c6550154d074cbb6f5a1e2d30d871e8ca7c

## Other
- [earendil-works/pi](https://github.com/earendil-works/pi) [214](https://github.com/earendil-works/pi/commits): fix(p4): a forward refused while signed out or with remote access off tells the agent and the person what to turn on, and where (ERNDL-1623)
- [RfidResearchGroup/proxmark3](https://github.com/RfidResearchGroup/proxmark3) [108](https://github.com/RfidResearchGroup/proxmark3/commits): Merge pull request #4100 from Antiklesys/flash-all-speed

flasher: pm3-flash-all writes the fullimage at full speed after the bootrom
- [openai/codex](https://github.com/openai/codex) [60](https://github.com/openai/codex/commits): Build sandboxed V8 with Bazel for Cargo builds of the Code Mode host (#67412)

## Why

The package builder could download V8 even when a prebuilt Code Mode host was supplied and only other binaries needed compiling.

## What changed

When compiling `codex-code-mode-host`, build the target's V8 archive and matching Rust bindings with Bazel. Pass both paths and the archive digest to Cargo so it can detect changes even when the archive path stays the same.

Skip V8 setup when `--code-mode-host-bin` is supplied. To bypass Bazel when compiling the host, set `V8_FROM_SOURCE=1` or supply both `RUSTY_V8_ARCHIVE` and `RUSTY_V8_SRC_BINDING_PATH`.

## Testing

Add CI checks for the V8 sandbox, CppGC alignment, and runtime ABI across Linux, macOS, and Windows. Run the Code Mode runtime and host stdio tests with the same V8 artifacts on x86-64 GNU/Linux.

GitOrigin-RevId: 909d0058ee079c17fb74ff04f22ee1776adce5c7
- [lancedb/lancedb](https://github.com/lancedb/lancedb) [51](https://github.com/lancedb/lancedb/commits): fix(python): skip null source texts in Cohere embeddings (#5659)

## Summary

`CohereEmbeddingFunction.compute_source_embeddings()` and
`CohereEmbeddingFunction.compute_source_embeddings_with_retry()` passed
nullable text batches (containing `None` entries) straight to the Cohere
client without filtering out nulls, causing `table.add(...,
on_bad_vectors="null")` to crash on nullable text columns.

This aligns `CohereEmbeddingFunction` with the base
`TextEmbeddingFunction` null-handling behavior (matching prior fixes
such as #4919, #5233, and #5283).

## Changes

- Extract `TextEmbeddingFunction._embed_non_null()` in
`python/python/lancedb/embeddings/base.py` so null-skipping and
row-order restoration can be reused without duplicating logic.
- Route both `CohereEmbeddingFunction.compute_source_embeddings()` and
`CohereEmbeddingFunction.compute_source_embeddings_with_retry()` in
`python/python/lancedb/embeddings/cohere.py` through
`_embed_non_null()`, preserving `None` slots and avoiding remote calls
for all-null batches.
- Add unit regression tests in
`python/python/tests/test_cohere_embeddings.py` covering both Cohere v2
(Foundry) and v1 SDK clients with mixed-null and all-null batches.

## Testing

- `pytest python/tests/test_cohere_embeddings.py` (all 16 tests pass)
- `ruff check` and `ruff format --check` pass

Signed-off-by: bc15575202581 <bc15575202581@gmail.com>
- [apple/swift-collections](https://github.com/apple/swift-collections) [34](https://github.com/apple/swift-collections/commits): Merge pull request #871 from sandeepvijayarao09/fix-trailing-padding-temporary-leak

[TrailingElements] Deinitialize the header in TrailingPadding.withTemporaryValue
- [block/buzz](https://github.com/block/buzz) [26](https://github.com/block/buzz/commits): test(relay): count distinct events in the addressed replay cap test (#10403)

`four_addressed_replays_at_the_cap_fit_the_default_buffer` counted every
EVENT frame and expected exactly 4 × `ADDRESSED_HISTORY_LIMIT`.
Publishing a mention returns before its spawned dispatch task runs the
local fan-out, so when the four REQs register first, a subscription can
get one of the newest mentions both in its replay and live. NIP-LM
leaves that overlap for the client to deduplicate, and the file's
two-relay test already documents it. The test then counted 802 or 804
and failed on main.

The test now counts distinct `(subscription, event id)` pairs, which is
the replay it means to cap. Dropping `clamp_history_limit` still fails
it, at 203 events per subscription.

Signed-off-by: Will Pfleger <pfleger.will@gmail.com>
- [Rockbox/rockbox](https://github.com/Rockbox/rockbox) [22](https://github.com/Rockbox/rockbox/commits): h264_player: keep the backlight on while the movie loads

Playback stops the backlight timeout only once the movie index is
loaded and the audio has started. Loading the index of a long movie
takes a while, so the backlight can time out before the first picture
is shown, after the player has waited for the LCD to wake.

Stop the timeout before waiting for the LCD. Every exit already
restores the user's settings.

Co-authored-by: Codex <noreply@openai.com>
Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
Change-Id: Ie98117506650b36468c0fc87c5fd303031d004c2
- [facebookincubator/muse-gadget-sdk](https://github.com/facebookincubator/muse-gadget-sdk) [8](https://github.com/facebookincubator/muse-gadget-sdk/commits): esp32: drop the space a cut leaves at the end of the Muse's name (#697)

- **Problem**: `name_trim()` in `esp32/main/mg_face_core.c` cleans the Muse's name from `/identity` (dropping control characters, collapsing whitespace runs to one space, trimming ends, and cutting at a UTF-8 boundary to fit the 48-byte buffer). When a name over 47 bytes was cut, it could still end in a space, which was stored in NVS and shown on Settings > Watch face.
- **When**: Only when a name is cut; names that fit are unchanged because a space is only written before a following character. Two cases hit this: the cut lands right after a space (with room for 5 bytes, `"abcd ef"` became `"abcd "`), or it lands inside a multi-byte UTF-8 character after a space and backing out leaves the space (`"abc éé"` became `"abc "`).
- **Fix**: After both cuts, drop the single trailing space either can leave (`if (o && out[o - 1] == ' ') o--;`). Whitespace runs are already collapsed to one space and output never starts with a space, so a non-empty name cannot become empty. Names already stored with a trailing space are replaced on the next `/identity` refresh.
- **Tests**: Added both cases to `esp32/tests/test_mg_face.py` beside the existing UTF-8 cut check (`small[6]`): `"abcd ef"` -> `"abcd"` and `"abc éé"` -> `"abc"`. Both fail on `main` and pass with the fix.
- [rstacruz/cheatsheets](https://github.com/rstacruz/cheatsheets) [7](https://github.com/rstacruz/cheatsheets/commits): Add Atuin cheatsheet (#2708)

### Adds Atuin cheatsheet with six companion snippets.

## What

- New t2 `/atuin` sheet: install and shell hook, Ctrl-R search keys,
history import, non-interactive search/list/stats, encrypted sync (cloud
or self-hosted), deletion and secret filters, and `config.toml`
settings.
- Muscle-memory order: install, Ctrl-R search, and import open the sheet
before sync, config, and reference tables.
- Brand logo saved as `public/assets/logos/atuin.svg` from the upstream
repo (`docs/docs/assets/atuin-turtle.svg`, square viewBox); Ctrl-R TUI
figure at `public/assets/illustrations/atuin-search-tui.svg`.
- Six snippet pages: setup, disable Up arrow, import history, sync
between machines, delete history, keep secrets out.

## Live preview

Base: https://rico-atuin-cheatsheet-devhints-io-web.rstacruz.workers.dev

| Page | Preview |
| --- | --- |
| Atuin cheatsheet |
[`/atuin`](https://rico-atuin-cheatsheet-devhints-io-web.rstacruz.workers.dev/atuin)
|
| How to set up Atuin shell history search |
[`/atuin-setup-shell-history`](https://rico-atuin-cheatsheet-devhints-io-web.rstacruz.workers.dev/atuin-setup-shell-history)
|
| How to disable the Up arrow in Atuin |
[`/atuin-disable-up-arrow`](https://rico-atuin-cheatsheet-devhints-io-web.rstacruz.workers.dev/atuin-disable-up-arrow)
|
| How to import existing history into Atuin |
[`/atuin-import-history`](https://rico-atuin-cheatsheet-devhints-io-web.rstacruz.workers.dev/atuin-import-history)
|
| How to sync Atuin history between machines |
[`/atuin-sync-history`](https://rico-atuin-cheatsheet-devhints-io-web.rstacruz.workers.dev/atuin-sync-history)
|
| How to delete commands from Atuin history |
[`/atuin-delete-history`](https://rico-atuin-cheatsheet-devhints-io-web.rstacruz.workers.dev/atuin-delete-history)
|
| How to keep secrets out of Atuin history |
[`/atuin-exclude-secrets`](https://rico-atuin-cheatsheet-devhints-io-web.rstacruz.workers.dev/atuin-exclude-secrets)
|
| Snippets |
[`/snippets`](https://rico-atuin-cheatsheet-devhints-io-web.rstacruz.workers.dev/snippets)
|
| Homepage |
[`/`](https://rico-atuin-cheatsheet-devhints-io-web.rstacruz.workers.dev/)
|

## Live verification

**🟢 No regressions.** Sheet validation, build, and rendered pages all
pass; examples verified against Atuin 18.28.0.

| | Result | Check |
| --- | --- | --- |
| 🟢 | 497/497 tests | `pnpm vitest run src/lib/sheetValidation
--testTimeout=180000` |
| 🟢 | Build clean | `pnpm build` |
| 🟢 | 9/9 pages HTTP 200 | Cloudflare preview (table above) |
| 🟢 | Screenshots checked | Sheet + snippet, light and dark, from
preview |

<details>
<summary>Snippet candidate evidence</summary>

- Sheet gap: new sheet — setup, sync, delete, and secret-filtering are
named tasks readers search for directly.
- Google Suggest: `atuin disable up key`, `atuin import bash history`,
`atuin sync history/server`, `atuin delete command from history`, `atuin
config file`.
- Exa: `atuin setup --only --no-up-arrow` is the documented fix; `atuin
sync -f` for incomplete sync; secret exclusion via `history_filter`.
- GSC: no page existed yet, so no query data. Keyword Planner: no
`atuin` rows in the 2026-11 exports.
</details>
- [databendlabs/openraft](https://github.com/databendlabs/openraft) [6](https://github.com/databendlabs/openraft/commits): chore: bench: keep process_profile.py's history events as JSON lines

# Summary

The driver's Recorder now keeps each sampled event as its
history.jsonl line instead of a dict, so the garbage collector no
longer walks the history. With --history-every 1, which every traced
run uses, the mean service time is now about that of the default
sampling.

# Details

#2700 found that keeping every write's history raised the driver's
mean service time by a median 39%, almost all in the tail. The cause
is the collector: with tens of thousands of kept dicts, a run made
about 300 collections instead of 52, which paused every thread for 87
to 96 ms in the measured 10 s, up to 33 ms at once.

On a 10-core M1 Max, every node's data on a RAM disk, Python 3.11, 256
clients at 3,500 writes/s, against the default sampling of the same
round, median of 6 rounds:

| history every write  | service mean | p50 | p99   |
| :--                  | --:          | --: | --:   |
| before               | +39%         | +3% | +137% |
| collection disabled  | +8%          | +3% | +33%  |
| JSON lines           | +7%          | +8% | +10%  |

Operation.retry() now records its attempt after the leader lookup,
whose error it adds to the event, since a recorded event can no longer
change.
- [LoV432/next-openwrt-stats](https://github.com/LoV432/next-openwrt-stats) [6](https://github.com/LoV432/next-openwrt-stats/commits): switch to pnpm and update packages

- replace package-lock.json with pnpm (packageManager pnpm@12.29.0)
- update all dependencies to latest (@types/node kept on ^22)
- fix chart.tsx types for recharts 3
- update drizzle migration package deps and give it a pnpm lockfile
- use pnpm in the Dockerfile and bump base image to node:22.23-slim
- [tapwork/HeapInspector-for-iOS](https://github.com/tapwork/HeapInspector-for-iOS) [6](https://github.com/tapwork/HeapInspector-for-iOS/commits): Merge pull request #28 from tapwork/fix/modernize-core

Bring HeapInspector back to life: recorder fixes, current iOS, Swift Package Manager only
- [espressif/esp-nn](https://github.com/espressif/esp-nn) [5](https://github.com/espressif/esp-nn/commits): Merge branch 'contrib/alixanneraud/softmax-wide-rows' into 'master'

fix(softmax): divide the output by 2^31 and above without undefined shifts (GH #59)

See merge request espressif/esp-nn!110
- [openclaw/acpx](https://github.com/openclaw/acpx) [5](https://github.com/openclaw/acpx/commits): fix: retain ACP connections for delayed control updates (#1097)
- [openclaw/gogcli](https://github.com/openclaw/gogcli) [5](https://github.com/openclaw/gogcli/commits): ci(pages): separate artifact upload from deployment

Finish the Pages build/upload job before starting the dependent deployment job. The same-job layout intermittently finalized the artifact and immediately failed to find it in deploy-pages' Results-service lookup, also blocking release dry runs. This uses the standard Pages job boundary and the documented workaround in actions/deploy-pages#451 while preserving pinned actions, permissions, environment and automatic triggers.

Validation: workflow YAML and dependency checks, independent P0–P2 review, and exact-head CI. No manual deployment or release was invoked.
- [TactilityProject/Tactility](https://github.com/TactilityProject/Tactility) [5](https://github.com/TactilityProject/Tactility/commits): Add jpeg-module, ImageViewer refactored, add AppDetails, allow snapshot builds everywhere (#826)
- [anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python) [4](https://github.com/anthropics/claude-agent-sdk-python/commits): fix(client): end the message loop when disconnect() is called during it (#1635)

## Summary

Calling `disconnect()` while a `receive_response()` or
`receive_messages()` loop is handling a message makes that loop raise
`anyio.ClosedResourceError` on its next read:

```python
async for message in client.receive_response():
    if isinstance(message, AssistantMessage):
        await client.disconnect()
# anyio.ClosedResourceError
```

It also happens when another task calls `disconnect()` while the loop
body is running. It happens on default settings.

`disconnect()` closes the stream that the loop reads from. A loop that
is waiting for a message when that happens already ends cleanly. #1620
made a busy loop end cleanly too, but only with
`wait_for_background_agents` on and after the first `ResultMessage`.
This PR does it in every case: the loop ends with no error.

## What changes for apps

- The loop ends without an error, so an app that disconnects during a
reply may see no `ResultMessage`. The docstrings of `receive_response()`
and `disconnect()` now say so.
- Messages that the loop has not read yet are dropped, as before. If the
CLI had failed and that error was still unread, it is dropped too. Until
now the app got `ClosedResourceError` in its place.

## Testing

- New tests cover `disconnect()` from inside the loop and from another
task, with `wait_for_background_agents` off and on, under asyncio and
trio. All of them fail without the fix.
- The full test suite passes (2,167 passed, 6 skipped). `ruff check`,
`ruff format --check` and `mypy src/ scripts/` are clean.
- With the SDK's subprocess transport and a stand-in CLI, the example
above raised before the fix and ends cleanly after it.

## Suggested changelog line

- Fixed `ClosedResourceError` when `disconnect()` is called while a
`receive_response()` or `receive_messages()` loop is handling a message

---
_Generated by [Claude Code](https://claude.ai/code)_

Co-authored-by: Claude <noreply@anthropic.com>
- [anthropics/claude-code](https://github.com/anthropics/claude-code) [4](https://github.com/anthropics/claude-code/commits): chore: Update mods/
- [buildroot/buildroot](https://github.com/buildroot/buildroot) [4](https://github.com/buildroot/buildroot/commits): support/testing: cups: new runtime test

Signed-off-by: Julien Olivain <ju.o@free.fr>
[Marcus: use ls -1t as the comment implies; fix typo]
Signed-off-by: Marcus Hoffmann <buildroot@bubu1.eu>
- [cherry-embedded/CherryUSB](https://github.com/cherry-embedded/CherryUSB) [4](https://github.com/cherry-embedded/CherryUSB/commits): chore: adjust nxp, phytium dir structure

Signed-off-by: sakumisu <1203593632@qq.com>
- [ChrisBuilds/terminaltexteffects](https://github.com/ChrisBuilds/terminaltexteffects) [4](https://github.com/ChrisBuilds/terminaltexteffects/commits): Correct effect configuration names and show how Spray speed changes frame eight (#404)

Closes #393
- [jdx/mise](https://github.com/jdx/mise) [4](https://github.com/jdx/mise/commits): chore: release 2026.12.7 (#16663)

### 🚀 Features

- **(skills)** support GitHub Enterprise hosts in [skills] and mise
skills add by @jdx in [#16709](https://github.com/jdx/mise/pull/16709)

### 🐛 Bug Fixes

- **(core)** apply minimum_release_age to when Node.js releases were
published by @jdx in [#16707](https://github.com/jdx/mise/pull/16707)
- **(dotfiles)** keep symlink-each links when dot apply runs from a
different directory by @jdx in
[#16618](https://github.com/jdx/mise/pull/16618)
- **(dotnet)** preserve working shared SDKs during macOS upgrades by
@jdx in [#16681](https://github.com/jdx/mise/pull/16681)
- **(exec)** explain why a line break can't be passed to a .cmd/.bat
tool by @jdx in [#16693](https://github.com/jdx/mise/pull/16693)
- **(exec)** start the tool when its full path makes a Windows command
line too long by @jdx in
[#16704](https://github.com/jdx/mise/pull/16704)
- **(generate)** wait for mise install before devcontainer clients
connect by @jdx in [#16657](https://github.com/jdx/mise/pull/16657)
- **(lock)** honor quiet for human status output by @jdx in
[#16659](https://github.com/jdx/mise/pull/16659)
- **(task)** preserve task reports when running at a revision by @jdx in
[#16660](https://github.com/jdx/mise/pull/16660)
- **(upgrade)** run the most recently published release with
version_order = "published_at" by @jdx in
[#16705](https://github.com/jdx/mise/pull/16705)
- **(vfox)** use the detected backend on the first install by @jdx in
[#16680](https://github.com/jdx/mise/pull/16680)

### 📚 Documentation

- **(dot)** clarify unattended sync with tagged age recipients by @jdx
in [#16678](https://github.com/jdx/mise/pull/16678)

### 🧪 Testing

- **(ci)** stabilize watcher fixtures and pipefail checks by @jdx in
[#16679](https://github.com/jdx/mise/pull/16679)

### 📦️ Dependency Updates

- update rust crate nodejs-semver to v8 by @renovate[bot] in
[#16628](https://github.com/jdx/mise/pull/16628)
- update p521 to 0.14.1 for RUSTSEC-2026-0662 by @jdx in
[#16677](https://github.com/jdx/mise/pull/16677)

### 📦 Registry

- add gh-stack and gh-actions-lock by @jdx in
[#16616](https://github.com/jdx/mise/pull/16616)
- add trzsz alias for trzsz-go by @jdx in
[#16699](https://github.com/jdx/mise/pull/16699)
- add droast by @jdx in [#16688](https://github.com/jdx/mise/pull/16688)
- add fish by @jdx in [#16685](https://github.com/jdx/mise/pull/16685)
- add trzsz as an alias for trzsz-go by @jdx in
[#16686](https://github.com/jdx/mise/pull/16686)
- add runs-on by @jdx in
[#16687](https://github.com/jdx/mise/pull/16687)

### Chore

- **(ci)** update mbx action to v1.10.0 with the empty-volume fallback
off by @jdx in [#16697](https://github.com/jdx/mise/pull/16697)

## 📦 Aqua Registry Updates

### New Packages (5)

- [`conn3xorg/conn3x`](https://github.com/conn3xorg/conn3x)
- [`easyp-tech/easyp`](https://github.com/easyp-tech/easyp)
- [`netbirdio/netbird`](https://github.com/netbirdio/netbird)
- [`nitaking/azlogtail`](https://github.com/nitaking/azlogtail)
-
[`sattyamjjain/agent-audit-kit`](https://github.com/sattyamjjain/agent-audit-kit)

### Updated Packages (5)

-
[`EuroZig/git-native-issuez`](https://github.com/EuroZig/git-native-issuez)
- [`concourse/concourse/fly`](https://github.com/concourse/concourse)
-
[`distribution/distribution/registry`](https://github.com/distribution/distribution)
- [`fluxcd/flux2`](https://github.com/fluxcd/flux2)
- [`miniscruff/changie`](https://github.com/miniscruff/changie)
- [nkanaev/yarr](https://github.com/nkanaev/yarr) [4](https://github.com/nkanaev/yarr/commits): frontend: non-persisted feed-scoped readability state
- [taleshape-com/shaper](https://github.com/taleshape-com/shaper) [4](https://github.com/taleshape-com/shaper/commits): Scope CLI JWT permissions and add dashboard:preview (#506)

* Scope CLI JWT permissions and add dashboard:preview

* Uncheck deploy by default in dev login and add --auth-file to validate

* Fix deploy error message, null permissions claim, and CLI identity on open servers

- Simplify deploy error to pass through the actual failure reason
- Treat explicit JSON null in permissions claim as unscoped (same as absent)
- Preserve user identity from auth file on open servers instead of falling back to anonymous

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>

---------

Co-authored-by: Claude Opus 4.6 <noreply@anthropic.com>
- [alibaba/open-code-review](https://github.com/alibaba/open-code-review) [3](https://github.com/alibaba/open-code-review/commits): feat(review): support workspace analysis with isolated snapshots (#2273)
- [herdrdev/herdr-core](https://github.com/herdrdev/herdr-core) [3](https://github.com/herdrdev/herdr-core/commits): fix(network): slice ticket refresh sleeps to survive host suspend
- [mattpocock/skills](https://github.com/mattpocock/skills) [3](https://github.com/mattpocock/skills/commits): wayfinder: add resolved decisions under the Decisions so far heading (#1585)

Co-authored-by: Matt Pocock <bot@x>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
- [meta/idb](https://github.com/meta/idb) [3](https://github.com/meta/idb/commits): Resolve explicit layouts for physical text

Summary: Resolve explicitly named physical text layouts from one available host-installed iOS simulator runtime matching the phone's major/minor version, preferring an exact patch match and rejecting ambiguity. Keep US ASCII independent of runtime data. Validate the runtime inventory and declared layout filenames, buffer the complete request through successful EOF, and load host data with bounded caller waits and cancellation-safe completion before native input. Document that callers must already select the corresponding phone layout; automatic active-mode discovery and IME candidate selection remain unsupported.

Differential Revision: D137878074

fbshipit-source-id: e8edeac88ee728c5bb8b238e01895b850f02fe4d
- [wasmi-labs/wasmi](https://github.com/wasmi-labs/wasmi) [3](https://github.com/wasmi-labs/wasmi/commits): Prepare release for Wasmi v2.0.6 (#2157)

* bump Wasmi crate versions

* publish changelog
- [Community-PIO-CH32V/platform-ch32v](https://github.com/Community-PIO-CH32V/platform-ch32v) [2](https://github.com/Community-PIO-CH32V/platform-ch32v/commits): Merge pull request #166 from Community-PIO-CH32V/fix/split-warning-duplicates

List each flash/RAM split once in the split warning
- [foundry-rs/forge-std](https://github.com/foundry-rs/forge-std) [2](https://github.com/foundry-rs/forge-std/commits): chore: bump version to 1.18.0 (#957)

Bumps `package.json` to 1.18.0 for the next release, per
RELEASE_CHECKLIST.md.

Since v1.17.0: Solidity 0.9 support (#952, #955), new cheatcodes synced
from Foundry master (#948, #954), and fixes in StdConfig (#933),
StdSecp256k1 (#928) and assumeNotPrecompile (#927). No existing Vm
signatures changed.

`scripts/vm.py` against Foundry master produces no diff, and `forge
test` passes on Foundry nightly.

After merge: tag the merged commit `v1.18.0`, push the tag, and create
the GitHub release.

Co-authored-by: grandizzy <38490174+grandizzy@users.noreply.github.com>
- [josephmisiti/awesome-machine-learning](https://github.com/josephmisiti/awesome-machine-learning) [2](https://github.com/josephmisiti/awesome-machine-learning/commits): Add Lipi to Python Natural Language Processing
- [LCAV/pyroomacoustics](https://github.com/LCAV/pyroomacoustics) [2](https://github.com/LCAV/pyroomacoustics/commits): Deprecate 2D room simulation with DeprecationWarning (#489)
- [mlfoundations/open_clip](https://github.com/mlfoundations/open_clip) [2](https://github.com/mlfoundations/open_clip/commits): Review cleanup: require keys in _normalize_scalar_params, test real DCP export
- [pqrs-org/osx-event-observer-examples](https://github.com/pqrs-org/osx-event-observer-examples) [2](https://github.com/pqrs-org/osx-event-observer-examples/commits): Update vendor
- [pqrs-org/osx-hid-inspector](https://github.com/pqrs-org/osx-hid-inspector) [2](https://github.com/pqrs-org/osx-hid-inspector/commits): Update vendor
- [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) [2](https://github.com/THU-MAIC/OpenMAIC/commits): docs(changelog): link the request-body provider entry to #2522 (#2547)

The Breaking Changes entry added by #2522 still ended in a `[#TBD]`
placeholder. This replaces it with the PR link and author credit,
matching the other entries.

Changelog only; no code changes.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
- [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) [1](https://github.com/Alishahryar1/free-claude-code/commits): patch: Preserve provider settings across validated replacements (#2681)

Group provider environment keys in the loader and preserve read-only provider settings across validation. Revalidate nested instances and enforce one ordered key list per shared credential.
- [awesomedata/awesome-public-datasets](https://github.com/awesomedata/awesome-public-datasets) [1](https://github.com/awesomedata/awesome-public-datasets/commits): Update README sha: 37ddbb1e57808ddd434848a44c0cb7542da6174f
- [binwiederhier/ntfy](https://github.com/binwiederhier/ntfy) [1](https://github.com/binwiederhier/ntfy/commits): Release notes for ntfy iOS app v1.9.0 (unreleased)
- [cline/cline](https://github.com/cline/cline) [1](https://github.com/cline/cline/commits): chore(deps): override unzipper to 0.12 to drop unlicensed buffers and binary (#16034)

exceljs 4.4.0 pins unzipper ^0.10.11, which pulls in binary 0.3.0 and
buffers 0.1.1. buffers publishes no license. unzipper 0.12 no longer
depends on either, so override it from the root package.json.

unzipper 0.12 lazily requires @aws-sdk/client-s3 inside Open.s3_v3(),
which nothing here calls, so mark it external in the VS Code extension
and standalone esbuild configs.

Add an xlsx extraction test with a real multi-sheet workbook fixture.
- [comtrya/comtrya](https://github.com/comtrya/comtrya) [1](https://github.com/comtrya/comtrya/commits): docs: a Stability page for what 1.0.0 promises, and package managers and building from source updated (#824)
- [coocood/freecache](https://github.com/coocood/freecache) [1](https://github.com/coocood/freecache/commits): fix: reset touched count in ResetStatistics and Clear (#154)
- [gperftools/gperftools](https://github.com/gperftools/gperftools) [1](https://github.com/gperftools/gperftools/commits): Use aw-backtrace in BCR
- [huggingface/AnyLanguageModel](https://github.com/huggingface/AnyLanguageModel) [1](https://github.com/huggingface/AnyLanguageModel/commits): Llama: keep multi-byte UTF-8 characters split across token pieces (#456)

* Llama: keep multi-byte UTF-8 characters split across token pieces

`tokenToText` decoded each token's bytes on its own with
`String(decoding:as: UTF8.self)`. When a token ends in the middle of a
multi-byte character, such as an emoji or a CJK character, both halves
become U+FFFD in the streamed output.

Both generation loops now collect the raw token bytes in a
`UTF8PieceDecoder`, which emits only complete UTF-8 sequences and keeps
the unfinished bytes of a character until the next piece completes it.
Any remaining bytes are flushed when generation ends.

Add unit tests for the decoder, including an emoji and CJK characters
split across pieces.

* Honor llama.cpp token callback stops

Discard the pending UTF-8 suffix when delivery stops so the callback cannot receive an extra replacement character. Compare the sampler outputs as text so a split character cannot make the test fail on matching tokens.

---------

Co-authored-by: mattt <mattt@me.com>
- [huggingface/smolagents](https://github.com/huggingface/smolagents) [1](https://github.com/huggingface/smolagents/commits): surface provider errors from model responses (#3443)

Co-authored-by: julien-cto <julien-cto@users.noreply.github.com>
- [KittenML/KittenTTS](https://github.com/KittenML/KittenTTS) [1](https://github.com/KittenML/KittenTTS/commits): Update README.md
- [kofrasa/mingo](https://github.com/kofrasa/mingo) [1](https://github.com/kofrasa/mingo/commits): fix($dateFromParts): default month and day to 1, carry out-of-range parts and support ISO week fields (#657)

Build the date with the UTC setters, which carry values outside the range
of a part into the next part like MongoDB, instead of a custom loop that
read a missing month or day as 0 and clamped the day to the end of the
month. Also build dates from isoWeekYear, isoWeek and isoDayOfWeek.

Fixes #656
- [motherduckdb/grafana-duckdb-datasource](https://github.com/motherduckdb/grafana-duckdb-datasource) [1](https://github.com/motherduckdb/grafana-duckdb-datasource/commits): Bump datasource version from 0.4.6 to 0.5.0 (#130)
- [openclaw/imsg](https://github.com/openclaw/imsg) [1](https://github.com/openclaw/imsg/commits): fix: recover accountless chats and support current IMCore selectors

Recover verified accountless direct chats only through the service's sole account, retain the selected account for receipt verification, and refuse ambiguous recovery before automatic SMS fallback. Support current group-leave selectors and the macOS 26 Name & Photo avatar initializer, preserving capability checks. Refresh Node and setup-node pins without changing the product version.

Fixes #426. Incorporates #427 and #429 with maintainer documentation, changelog entries, and fixture regressions. Verified 44 focused routing/receipt tests, 18 Name & Photo tests, both Objective-C helper fixtures, docs tests, strict lint, full macOS/Linux CI and CodeQL. Final independent P0–P2 review is clean. No live sends or account identity changes were used for proof.

Co-authored-by: Mike Williams <125596703+jacketlabs@users.noreply.github.com>
Co-authored-by: niXta1 <20064891+niXta1@users.noreply.github.com>
- [OpenDisplay/Firmware_Unified](https://github.com/OpenDisplay/Firmware_Unified) [1](https://github.com/OpenDisplay/Firmware_Unified/commits): imgstore: publish the new superblock only after every slot header is erased (#179)

A power cut during a reformat could leave the new superblock over old slot headers, so a stale slot mounted under the new geometry. The superblock is now erased first and written last; the new test cuts power at every step of the reformat.
- [pointfreeco/swift-parsing](https://github.com/pointfreeco/swift-parsing) [1](https://github.com/pointfreeco/swift-parsing/commits): Better parser builder inference (#404)

* Better parser builder inference

* fix
- [pvvx/THB2](https://github.com/pvvx/THB2) [1](https://github.com/pvvx/THB2/commits): https://github.com/pvvx/THB2/issues/177
- [smithy-lang/smithy](https://github.com/smithy-lang/smithy) [1](https://github.com/smithy-lang/smithy/commits): Support the discriminated trait in JSON Schema and OpenAPI (#3408)

* Support the discriminated trait in JSON Schema and OpenAPI

* Clarified discriminated union docs re alphanumericOnlyRefs config

Co-authored-by: Manuel Sugawara <sugmanue@amazon.com>

* Throw when a discriminated union's schema doesn't match its members

* Respect alphanumericOnlyRefs in OpenAPI discriminated union names

---------

Co-authored-by: Manuel Sugawara <sugmanue@amazon.com>
- [theyosh/TerrariumPI](https://github.com/theyosh/TerrariumPI) [1](https://github.com/theyosh/TerrariumPI/commits): Update libraries
- [usetrmnl/trmnl-firmware](https://github.com/usetrmnl/trmnl-firmware) [1](https://github.com/usetrmnl/trmnl-firmware/commits): Skip missing saved-WiFi keys when reading credentials (#925)

Since Captive Portal 2.1 (#823), empty saved-WiFi slots have no NVS keys,
but readWifiCredentials() still called getString() on every key of every
slot. Each missing key makes the Arduino core log an error, and each error
line blocks on the UART for several ms: 28 errors per read with one saved
network, and the X reads the credentials on every HTTP request.

readWifiCredentials() now skips empty slots and reads optional keys only
when they exist. Adds a spec that a wake logs no NVS errors for them.

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>