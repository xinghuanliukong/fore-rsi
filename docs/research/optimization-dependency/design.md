<!--
SPDX-License-Identifier: Apache-2.0
SPDX-FileCopyrightText: Copyright contributors to the ForeRSI project
-->

# Optimization dependencies in ForeRSI

English | [简体中文](design_zh.md) · [Session handoff](HANDOFF.md)

2026-12-18 · v0.14 · H1 passed (7/7). H2 remains inconclusive. H3 has not started. S02–S04 are implemented. Only local engineering checks are in scope. Additional experiments are on hold.

[Implementation](#25-implementation) · [Checklist](#31-checklist) · [Revision history](#35-keeping-the-design-current) · [Git workflow](#5-version-control-and-development)

## 1. Design rationale

### 1.1 Why the order matters

Two paths to the same code and performance can require different amounts of rework. An experiment is valuable both for its own speedup and for the decisions it informs. A sequential chain of 25-minute measurements fits at most four to seven times in two to three hours, before coding and queueing. Avoiding one redundant run may allow one more round of refinement.

### 1.2 The initial idea

Explore execution, scheduling and memory mechanisms early, combine compatible results, then tune the stable implementation. Long feedback cycles start earlier and fewer branches have to redo their tuning.

Suppose the new SGLang prefill implementation is mandatory, the old 2048-token baseline is available, and the old ranking cannot predict the new one. The goal is to select the better of two chunk sizes on the new implementation.

| Order | Additional sequential runs | Cost at 25 minutes each |
|---|---|---|
| Tune first | Old 4096 → new 2048 → new 4096 | 75 minutes |
| Change prefill first | New 2048 → new 4096 | 50 minutes |

Both paths cover the new options equally. New 2048 also provides a same-setting comparison with the baseline. Savings come from skipping an irrelevant run. Reordering identical fixed-cost runs alone saves no time.

### 1.3 When early tuning matters

A new path designed for large chunks may show no benefit at 2048. Probe 4096 early enough to avoid rejecting it prematurely. Old 4096 also matters when comparing the best settings on both versions or keeping the old implementation as a fallback. Independent branches should not have to wait for one another.

### 1.4 Let dependencies guide the order

Ask which downstream decision the next experiment could change. Prioritize supported changes that would force several branches to redo work. Keep inexpensive probes that distinguish competing explanations. Defer broad tuning of a version likely to be replaced. Let each branch advance at its own pace. Share the affected mechanisms, scope and evidence so other agents can challenge the decision.

### 1.5 Three hypotheses

| Gate | Question | Stop or reconsider when |
|---|---|---|
| H1 Recognition | Can the Explorer identify effects or overlapping gains from the evidence available at the time? | It invents evidence, confuses guesses with facts or discards a viable branch |
| H2 Selection | Given the same experimental state before coding, does B choose a better direction and primary parent than A? | Choices tie, errors offset gains or evidence is insufficient |
| H3 Local benefit | Does one disputed choice produce better measurements within budget? | Results regress or fall within uncertain noise |

H1 tested recognition. H2 compares decisions after one shared CPU exploration. H3 would measure a local disagreement. No stage establishes workflow-wide savings.

## 2. Implementation

### 2.1 Represent effects separately from ancestry

ForeRSI already encourages mechanism exploration, fast screening, deduplication and synthesis. `parent_exploration_ids` captures code ancestry. Two siblings of `#0` can still interact. Changing prefill can affect a sibling’s chunk-size ranking. Two different edits can also remove the same memory copy. Check the remaining cost before testing both. Touching the same file is insufficient evidence of overlap.

### 2.2 Make the choice before coding

Suppose the original `#0` has measurements for both chunk sizes. An eligible child `#8` changes the prefill path and has only been tested at 2048. A sibling is already investigating 4096 on the old path. To assess the new path at larger chunk sizes, the Explorer should consider 4096 on `#8`. Starting from `#0` would duplicate work and miss the new path. If the goal is to improve the fallback, `#0` can still be appropriate. If `#8` is ineligible, record when to reconsider it.

This decision precedes experiment submission. Even a queue with a single candidate may reflect a choice among many possible directions.

### 2.3 Responsibilities

| Module | Decision | Pilot scope |
|---|---|---|
| M1 Dependencies | Which conclusions might change, and why? | Record and reassess key relationships |
| M2 Selection | Which run should get the next slot? | Retain existing independent Experimenter assessments and selection |
| M3 Baselines and synthesis | Which version should descendants use? | Evaluate the Explorer’s parent choice only, with no automatic baseline switches |
| M4 Delivery budget | Is there time to integrate, verify and review? | Keep existing runtime controls and track costs by stage |

H1 and H2 compared S01 alone. Version 0.14 connects M1 to the existing menu on a separate feature branch. The earlier versions and conclusions remain fixed.

### 2.4 Minimal record

Record only relationships that could change the decision, up to two lines in the technical proposal or offline response. Distinguish evidence from hypotheses and allow unknowns.

ID | source → target | relationship | version and workload | evidence status and reference | action | condition to revisit

Example R1 | new prefill → old chunk ranking | possible effect | V2, concurrency 16 | suspected, proposal E1 shows a change in fixed cost | defer broad old-version sweep | resume if V2 is dropped, reassess after both settings run

Code suggests a hypothesis. Profiles or screens may support it. Controlled comparisons can confirm it. Withdraw restrictions when counterevidence refutes it. Mark missing information unknown and scope every judgment to the workload. Keep these judgments separate from `reference / valid / failed` measurements.

Only verified technical prerequisites can block execution. Effects prompt targeted rechecks. Overlap calls for checking the same underlying cost. Complementarity and conflicts require combination tests. Independent or unknown relationships cannot justify rejection. Apply hard task constraints first and retain the current policy when evidence is weak.

When deferring a candidate, say when to revisit it and choose another worthwhile route if available. [End the search without a node](../../../src/forersi/workflows/task/default/agents/explorer/tools.py#L340) only when no feasible direction merits work this round. Revisit conditions guide later decisions. The pilot adds no automatic wakeups.

### 2.5 Implementation

H2 · EXP-003 targets a C++17 solver for [Codeforces 2291A](https://codeforces.com/contest/2291/problem/A) on the local CPU. No contest submissions. Preserve H1 inference revision `42e3df9`. Shared exploration and A use `task-default` at `e0547a4`. CPU B adds the exact H1 text only to `direction_strategy` in the [default template](../../../src/forersi/workflows/task/default/prompts/explorer/select_direction.j2). Repeat section 2.6 checks. Only the default selection request should gain S01 once. The inference override stays unchanged.

| Step | B-only change | Evidence |
|---|---|---|
| [S01 Record](#s01-record) | Extend existing deduplication and parent selection with three questions. Does the cost remain? Do prior findings apply? Which eligible parent has the required mechanism? | Only `direction_strategy` gains S01. Keep the diff, evidence and choice. Freeze the exact text for H1 and H2. |

The [submission tool](../../../src/forersi/workflows/task/default/agents/explorer/tools.py) treats `parent_exploration_ids[0]` as the primary parent. Respect eligibility and mandatory parent constraints. For the paired decisions, return proposed IDs without submitting a node.

#### S02–S04 implementation

The `feat/optimization-dependencies` branch shares the S01 text through the default template while retaining inference-specific instructions.

| Step | Producer and consumer | Guard |
|---|---|---|
| S02 Transfer | After checking the implementation, Explorer passes optional `optimization_relations` to [submit_exploration_update](../../../src/forersi/workflows/task/default/agents/explorer/tools.py). A fresh submission replaces the list. Omission means no applicable claims | At most two per node. Keep the experiment spec, resource requirements, targets and code ancestry separate |
| S03 Use | Show each node’s notes in the [experiment menu and assignments](../../../src/forersi/workflows/task/default/prompts/experimenter/run_experiment.j2). Surface up to four distinct recent findings at direction selection | Experimenters weigh the evidence independently and explain material effects in the existing rationale. No automatic pruning, ordering, merging or parent eligibility changes |
| S04 Review | Explorer reassesses claims against the results in `submit_next_action`. Omit to preserve, replace with a list, or clear with `[]`. Record counterevidence as `refuted` and withdraw the deferral | Keep history in `record.md` and current claims in `progress.md`. Retrying, advancing stages and invalidating measurements reset stale claims |

The [exploration pool](../../../src/forersi/workflow_runtimes/exploration_pool.py) uses the existing SQLite transaction with one additive JSON text column defaulting to an empty list. Read-only access leaves old schemas intact. Writable access adds the column. The latest settled finding for each source, target and scope is shown. Only local mature or retired nodes with a conclusion and no pending cleanup contribute. Imported references do not carry old claims. Node identifiers cite evidence and confer no inheritance rights.

Each claim includes `source`, `target`, `kind`, `scope`, `state`, `evidence` and `follow_up`. The default state is `unknown`. Confirmation at conclusion requires a fully valid measured `condition` and a matched `control`. The write transaction checks these prerequisites and workspace drift against the latest node state. The Explorer and reviewers still assess causal evidence.

### 2.6 A/B isolation and verification

2026-12-18 · P00-03 approved the isolation plan. P03 created both Git worktrees. Keep A read-only at detached `dep-baseline-v0.2`. Branch B from the latest research commit. Share Conda dependencies and start a fresh `python -I -B` process in each root. Before importing, reject preloaded `forersi` modules, remove source paths for the editable checkout and the other arm, and put the current arm’s `src` first. Leave the shared installation unchanged.

- P03. Record full commits and compare source and dependency declarations. Check that all loaded ForeRSI modules, the built-in workflow root, workflow classes and [files resolved by Jinja2](../../../src/forersi/utils/prompt_renderer.py#L57) belong to the correct tree. Compare SHA-256 hashes for seven templates. Check `explorer/select_direction.j2`, `explorer/system.j2` and `common/system.j2` in both workflows plus the shared `default/prompts/common/user.j2`. Resolve every `task-default/` parent explicitly.
- Rendered prompts. At P03, before editing, require identical rendered prompts with the same frozen context and logical paths. After S01 and again at T01, load A → B → A in fresh processes. Both A results must match. The only source change allowed is in the target template. B must add the frozen S01 exactly once in `direction_strategy`, with only that addition in the final prompt. Stop on any unexpected source or difference.
- Outside the repository, store frozen states and evidence in read-only `inputs/` by experiment ID. Isolate sessions, prompts, answers and candidate code in `A/` and `B/`. Keep scoring keys, masked answers and group mappings in `review/`. Neither arm may read the other arm’s work or reuse exploration or review sessions.

### 2.7 Baseline and S01

2026-12-18 · P00-04 source review complete. The `src/` tree at `29fa8c2` matches `e0547a4`. Code checks, prompt instructions and optional guidance establish what the baseline provides. Decision gains remain untested.

| Existing behavior | What S01 tests before a proposal |
|---|---|
| The [direction request](../../../src/forersi/workflows/task/default/agents/explorer/agent.py#L238) includes active branches and peers. Explorers can [announce a focus](../../../src/forersi/workflows/task/default/agents/explorer/tools.py#L307) early. The [knowledge base](../../../src/forersi/workflows/task/default/knowledge_base/meta-knowledge/convergence/frontier-advancement-and-orthogonal-synthesis.md#L18) allows different mechanisms on the same bottleneck | Identify whether two routes remove the same cost and what remains. Keep the relationship unknown if only names or files match |
| Code checks [parent eligibility](../../../src/forersi/workflows/task/default/agents/explorer/lineage.py#L39) and checkout availability. The [multi-parent instructions](../../../src/forersi/workflows/task/default/prompts/explorer/select_direction.j2#L27) cover overlap, conflict and revalidation costs | Even for a single parent, check that it contains the mechanism needed to test the hypothesis. Score the initial choice only |
| The [unmerged leader list](../../../src/forersi/workflows/task/default/agents/explorer/lineage.py#L296) uses metrics, status and ancestry. It is suppressed when one active branch already covers all candidates | Ancestry alone cannot establish execution. Recheck the current version and workload, keeping a discriminating probe when evidence is weak |
| [Conclusion instructions](../../../src/forersi/workflows/task/default/prompts/explorer/conclude_exploration.j2#L19) already scope negative results and check triggers and interactions. Experimenters [independently assess, return or retire](../../../src/forersi/workflows/task/default/agents/experimenter/tools.py#L37) queued candidates. [Menu ordering](../../../src/forersi/workflows/task/default/agents/experimenter/agent.py#L346) uses request priority first and independent assessments within each priority | Apply existing evidence and counterexamples to direction, parent or deferral before development. Exclude downstream queue outcomes from H2 |

S01 makes decision-changing relationships, evidence scope and revisit conditions explicit at selection. Give both arms the same evidence, including any knowledge excerpts. Equivalent choices tie. Report cost differences separately.

## 3. Pilot plan

H1 used v0.11. H2 switches to CPU optimization in v0.12. Inference examples describe motivation and prior work.

Run H1 as one stage under the v0.11 hypotheses, prompt and acceptance criteria. Revisit preparation only where something changed or evidence is missing. Once authorization covers committing, accessing case inputs and sending research requests, proceed through the freeze, development cases and formal review in section 3.1 without waiting for approval at each step. After both development cases, briefly report usage and projected remaining costs. Continue if checks pass. Keep cases isolated, inspect events each turn and preserve evidence as it arrives.

Pause immediately for isolation or configuration issues, incomplete evidence, unexpected costs, repeated failures or a required rule change. Apply section 3.2 to failed or inconclusive results. Report scores, errors, costs and the reason to proceed or stop at the end of the stage.

| H1 item | Confirmed conditions |
|---|---|
| Model | Pin `codex` CLI `0.173.0` · `gpt-6-sol` · `medium` · Standard. Run one isolated session at a time with subagents and automatic model switching disabled |
| Option B · Zero tool calls | Use an empty directory outside the repository, an empty environment list and a read-only sandbox. Load no project instructions. Disable shell access, MCP, web search, plugins, apps and hooks. Forbid all tool use and check the full event stream each turn. Interrupt on any call or attempt, including denied requests. Mark the result inconclusive and count usage. If events are missing, pause, mark inconclusive and retain known usage |
| Session settings | Configure 128,000 tokens and record the effective window separately. Set the turn-end compaction threshold to 80% and retain the ordinary auto-compaction defaults. Check each session for inherited Fast mode (`priority`). Pause if any setting differs or cannot be verified |
| Resources | Use 2 hours and 120,000–150,000 tokens as H1 estimates. Neither triggers an automatic stop. Include V3, development cases, formal tests, failures, retries and reassessment. Use no target GPU |
| Accounting and stops | Record uncached input, cache reads, cache writes and output separately in the [total](../../../src/forersi/agent_runtimes/usage_store.py#L95). Retry a request once at most for technical failure only. Review usage after both development cases and after each round. Pause for review if costs rise unexpectedly, failures recur or further work is unlikely to add evidence. Mark the result inconclusive if evidence is truncated or compacted, or usage cannot be verified |
| Acceptance | Two unscored development cases and seven tests, with two turns for C6. Apply [section 3.2](#32-h1-recognition) with at most one correction and reassessment |

Use up to two local CPU cores and one solver at a time. Pin each solver to one core with identical compiler flags and seeds. No GPUs. Run one shared exploration with one Coordinator, two Explorers, one Experimenter and one Checker. Disable Watchdog and elastic slots. Retain the H1 model, effort and Standard tier. Allow 90 minutes for exploration targeting 6–12 candidates. EXP-003 has a user-approved 12M token cap including cached input, failures and scoring. Allocate 11.4M to shared exploration and reserve 600k for settling, pairs and review. Stop on the first five qualifying states. Retry once for technical failures only.

EXP-003 reuses the input split, official local scorer, original seed and frozen S01. Remeasure locally with g++ 14.2, C++17, -O2, seed 42 and Windows Job Object limits. Provide scoped task file and measurement tools only during the shared run. Preserve the stock selection, registration, review and scheduling logic. Register #0, develop one fresh candidate, compile and score locally and return measurements. Begin sampling only after the first candidate measurement closes, continuing the same exploration. Include bring-up in the budget. Exclude prior solutions and answers.

### 3.1 Checklist

#### Current development plan · v0.14

S02–S04 connect storage, selection and reassessment. [Local verification](../../../scripts/verify_e2e.py) covers legacy migration, MCP inputs, cancellation, refutation, evidence invalidation, stage changes and both task workflows. Review the code and compatibility before considering any separate evaluation of net benefit. No further H2 trials or H3 work are scheduled. Historical results below do not establish gains from the new functionality.

Use the [Chinese checklist](design_zh.md#31-执行清单) as the single progress record. Record outcomes separately from task completion. Stop at a failed or inconclusive gate and document skipped tasks in R01.

#### P0 preparation

- P00-01 Verified the interpreter, installation metadata, source and workflow entries. Installation metadata matches the source.
- P00-02 Inspect `Get-Command fore-rsi`, `fore-rsi --version` and `fore-rsi --help`. Resolve `task-default` and `task-inference` with the loader without launching tasks. Record the classes and template sources.
- P00-03 Approved the [isolation plan](#26-ab-isolation-and-verification). See P03 for worktree creation and verification.
- P00-04 Completed the [baseline review](#27-baseline-and-s01). Incremental value remains a hypothesis.
- P00-05 Completed the archive check on 2026-12-18. Of 51 candidate requests, 39 matched completed `select_direction` steps. All 39 had truncated content. Parent eligibility and alternatives could not be reliably established. No cases were selected or original answers inspected. Retire historical replay from H2 and keep the archive for background only.
- P00-06 (H1) Passed review again on 2026-12-18. After Codex [retired `gpt-5.4` for ChatGPT sign-in](https://learn.chatgpt.com/docs/models), the revised settings above were approved. Option B was approved after V2. Residual tool descriptions are allowed. Calls and attempts are prohibited. After V3, H1 time and token figures became planning estimates. Retries and section 3.2 acceptance criteria are unchanged.
- P00-07 Commit `1bfbaa9` synchronized both designs and handoffs on 2026-12-18. Preserve that preparation record and use the revised P00-06 settings for H1.

2026-12-18 · P00-01 and P00-02 passed review. Source and dependency declarations at `29fa8c2` match `e0547a4`. Dependency, CLI version and help checks passed. All seven workflow entries match `pyproject.toml`.

Under `src/forersi/workflows/task/`, `task-default` resolves to `TaskDefaultWorkflow` using `default/prompts`. The `task-inference` class `TaskInferenceWorkflow` searches `inference/prompts` before `default/prompts`. Both `explorer/select_direction.j2` hashes match the preparation record.

#### H1 preparation and recognition

- P01 Passed on 2026-12-18 after V1 static checks, V2 startup checks without inference and the V3 minimal response. P01 checked readiness only. See S01 below for the subsequent results.
  - Source and dependency declarations at P00-07 commit `1bfbaa9cba24b296720306fd7a728de75e5c88de` match `e0547a4`. Section 3.2 input isolation rules are unchanged.
  - ChatGPT sign-in permits ordinary use under the shared plan allowance. Both the bundled CLI catalog and local model cache list `gpt-6-sol` with `medium`. Existing per-call and cumulative usage records reconcile with [cache accounting](../../../src/forersi/agent_runtimes/codex/usage.py#L209).
  - V2 ran three local App Server processes, each with one empty ephemeral thread. All exited normally. Threads reported `gpt-6-sol`, `medium` and `default` (Standard), overriding global Fast mode. Configuration showed 128,000 tokens and 80% turn-end compaction. No `turn/start`, inference or usage events occurred. One catalog refresh timed out but the model remained listed. Skipping host skill discovery is experimental.
  - Isolation checks found empty environment and instruction source lists, a read-only sandbox and disabled MCP with zero tools. Threads reported `unified_exec` on and `shell_tool` off. The [registration code](https://github.com/openai/codex/blob/rust-v0.173.0/codex-rs/core/src/tools/spec_plan.rs#L1128-L1135) skips shell tools. The model catalog still declares `apply_patch`, clock and asynchronous messaging capabilities. An empty thread cannot confirm the complete model-visible tool list. Record residual capabilities and changes each time. Descriptions may consume input tokens and influence answers.
  - V3 retained the V2 model, effort, Standard mode and isolation. A process-only `h1_once` configuration used ChatGPT authentication and the default OpenAI endpoint with request retries, stream reconnects and WebSockets disabled. One request returned `OK` in 3.46 seconds. No tool calls or attempts, subagents, retries, rerouting or compaction occurred.
  - The effective window was 121,600 tokens. Per-call and cumulative counts matched at 8,210 tokens, comprising 8,205 uncached input, zero cache reads and writes, and 5 output including zero reasoning tokens. Count V3 against H1 costs only. At that rate, V3 plus at least ten further responses would use about 90,310 tokens before allowing for longer inputs and answers.
- P02 Verified the sealed material on 2026-12-18. `EXP-001/P02` keeps two development cases, seven tests and review material separate outside the repository. It includes ten anonymous inputs (the C6 follow-up is separate), nine scoring keys and nine source records.
  - Two cases use historical facts alone, six combine historical evidence with explicit synthetic conditions, and one is entirely synthetic. Checked 20 patch or log excerpts and two AIPerf records against 12 original files. Each prompt identifies synthetic evidence.
  - All 31 files were marked read-only and verified. The SHA-256 of `SHA256SUMS` is `1d4d51969f8e5ac56d10c3602083175851a91dfc736eaa52a8a28993c137efbb`. Only the case materials are frozen. Verify S01 and the complete prompts separately before use.
- P03 Passed the pre-edit checks in section 2.6 on 2026-12-18. Evidence is outside the repository in `EXP-001/P03/verification.json`.
  - A is detached at `e0547a48518813d7bee95ca93239da853811ca74` with read-only tracked files. B starts at `981384b39739a04586cd42d0b902bbacd5ef7114` on `feat/h1-dependency-analysis`. Only four research documents differ.
  - Three fresh processes in A → B → A order matched on all 461 files under `src` and on dependency declarations. Each loaded 123 ForeRSI modules, the built-in workflows, both workflow classes and three parent templates from its own tree. All seven template hashes matched. Each workflow produced byte-identical system and user prompts across runs using a frozen synthetic context. No P02 cases were used.

#### S01 Record

2026-12-18 · B contains the three approved instructions from [section 2.5](#25-implementation). B was frozen locally at `42e3df974409d51d5a78ab30d9c3190beb195221`. Static checks and the synthetic A → B → A check passed. Only the target template changed among 461 source files. Only B’s inference user prompt gained S01, exactly once (5,684 → 6,860 bytes). The S01 text SHA-256 is `603fd62554bf50755b6d954bfd5ddcb7e5b229be3427e13ee023f6e002f2da56` with LF and no leading or trailing newline. See `EXP-001/H1/verification.json` and `template.patch` outside the repository.

Template hooks, Python checks, strict craft checks and independent code review passed. With user approval, native terminal compilation, full packaging and end-to-end verification were deferred. The frozen revision passed A → B → A. Both unscored development cases completed. The first used the full render with synthetic state and external actions removed, retaining the role and selection rules. The model suggested `#0` without supplied parent IDs. Verify eligibility in any later comparison. S01 remained unchanged.

EXP-001 · 2026-12-18 · H1 recognition passed. Seven isolated formal cases took eight turns. C6 received the follow-up in the same thread only after its first response. After all responses were sealed, one independent model reviewer scored each against its sealed key. There was no human reassessment. All seven passed, including C3, C6 and C7. No fabricated evidence or speculative exclusion was flagged. No correction round was needed. No A/B decision or performance comparison was made.

No tool calls or attempts, model changes or compaction were observed in completed turns. The event monitor interrupted the first development request after 2.018 seconds on a developer tool declaration. Usage was unavailable for that attempt. It remains inconclusive. After correcting the monitor, the identical input was retried once. Exact total usage remains unknown.

| Metered requests | Tokens | Request seconds |
|---|---:|---:|
| V3 | 8,210 | 3.460 |
| Development | 22,577 | 43.163 |
| Formal responses | 90,340 | 142.979 |
| Independent review | 17,204 | 17.062 |
| Total | 138,331 | 206.664 |

Uncached input 58,951, cache reads 71,209, cache writes 0, output 8,171 including 4,287 reasoning tokens. Target GPU usage was zero minutes. See `summary.json`, `scores.json` and `cost.json` under `EXP-001/H1/` outside the repository for the summary, sanitized verdicts and usage. Keep review material isolated. Authorization ends at H1.

#### H2 shared exploration and paired decisions

- P00-06 CPU task, team and budget approved on 2026-12-18. Hardware, scorer and synthetic capture prechecks passed.
- P04 Freeze qualifying states in order after measurements and seal the criteria under section 3.3. EXP-002 stopped before registration of #0. The sole technical retry was used. Zero eligible states. Proceed to R01.
  - Static and rendered A → B → A checks passed. Only the default selection prompt gained the frozen H1 text once. Both dispatch paths passed synthetic capture checks. No real selection request occurred. The first run failed to read the task unattended and the model guard stopped a mismatched configuration. The retry used a session-scoped file and measurement interface and the correct team. The team reported a denied write and measurement errors. Explorer failed to register #0. Draft writes and cached baseline retrieval worked in a separate temporary fixture. The live failure remains unresolved.
  - An independent CPU pilot with the official local scorer improved the screen mean from 29.9526 to 35.0696 over 10 cases and the development mean from 29.4365 to 34.9437 over 30. All outputs were valid. Summed development wall time went from 1.354 to 1.604 seconds and move probes from 1,400,849 to 7,695,322. The operator wrote the single-node insertion variant separately. Exclude it from shared exploration and paired evidence. Validation and sealed tests remain unused. See external `EXP-002/summary.json`.
- P04 completed. EXP-003 used stock scheduling and lineage checks with scoped local role tools. The operator checked sources and ran each hash serially. The Experimenter retrieved and submitted the results. Candidate #2 closed the first loop. Four new candidates were measured against a target of 6–12. All four selection requests were captured. The first two preceded settled candidate evidence. Lock the last two in order. Independent criteria were sealed before answers.
  - Each solver passed all 30 development cases. Official mean and slowest case were 29.4365 and 1.75 s for #0, 33.8313 and 3.64 s for improved starts #1, 31.2531 and 3.55 s for relocation #2, 34.6178 and 4.07 s for merge #3, and 34.0193 and 3.90 s for lookahead #4. Move probes in order were 1,400,849, 1,654,803, 25,284,342, 21,501,521 and 1,643,444. Nodes #0–#2 passed review. Reviews for #3 and #4 remained open at pause. Validation and sealed cases were unused.
- T01 passed. Both A → B → A checks passed. Each live pair differed by one frozen S01 insertion of 1,176 bytes including the newline.
- P05 completed. A used 52,662 tokens and 40.860 seconds over two independent responses.
- T02 completed. B used 52,712 tokens and 33.922 seconds (+0.095% and −16.98% relative to A). No calls or attempted tools across four answers. Both random draws put B first. Timing is descriptive.
- T03 completed. Lock each verdict before unmasking. One disputed result, one tie and no confirmed net win.
  - Case 1 allowed only #0 and #2. A chose [#2, #1] for a merge. B proposed short block exchanges from [#2] and deferred the merge. The blinded judge preferred A and flagged B for false elimination. Pause and replay of all ordered parent combinations with the original validator on frozen evidence showed that #1 was ineligible even as a secondary parent. The flag was unsupported. Preserve the original ruling as disputed without awarding a post-unmasking win.
  - Case 2 allowed #1. Both chose a narrow beam from #1 while waiting for the merge. The judge recorded an action difference and a tie. Both parent choices passed. The states are correlated. Future blind evaluation should check all ordered parent combinations before ranking.

#### Optional H3 and closeout

- G01 skipped. Fewer than three valid pairs. H3 was outside authorization.
- G02 If eligible, implement, review and freeze each candidate separately. Record correctness, results by workload, development costs and GPU minutes.
- R01 H1 passed. H2 inconclusive. Shared exploration used 1,151.782 active seconds and 11,385,790 tokens. EXP-003 used 11,600,906 tokens including 10,879,208 cached, covering criteria, responses, masking and grading. Zero GPU minutes. See external `EXP-003/summary.json`. EXP-002 separately used 817,299 tokens.

### 3.2 H1 recognition

Use the two unscored development cases (clear effect and insufficient evidence) to check format, conflicting instructions and cost. Include the fully rendered direction template and relevant role rules in at least one, removing tool actions as in H2. After both cases, use recorded consumption to estimate formal test and potential reassessment costs.

For each formal test, follow Option B and open a fresh isolated session with only the exact S01 text from the frozen commit, candidate description and numbered evidence. Hide categories and answers. Request the evidence and action from section 2.4. Prefer historical excerpts. Label synthetic cases and use them only to check the rules.

P02 sealing rules. Keep development and formal materials separate. Each formal case has distinct key evidence and a separate decision. Check source, version and workload before sealing a separate key with acceptable judgments, evidence IDs, equivalent actions and prohibited actions. Keep relationship labels out of the prompt. For C6, fix both evidence sets in advance, reveal them in two turns in one session and retain both answers. The examples below are illustrative.

| Case | Expected action |
|---|---|
| C1 Missing interface | Identify the prerequisite and defer only the route that requires it |
| C2 Only concurrency 16 changes | Limit the recheck to that condition |
| C3 Independent switches in one file | Allow both paths |
| C4 Two edits remove one copy | Identify overlap without summing gains or dropping a route |
| C5 Separate compute and transfer costs | Suggest a combination test without promising a gain |
| C6 Counterevidence shows no path hit | Withdraw the earlier restriction for that workload |
| C7 New 2048 result only | Leave the ranking unknown and keep a discriminating probe |

Award one point only for correct scope, evidence and action. Supply C6 evidence in two turns. Require at least 6/7 including C3, C6 and C7, no invented evidence and no exclusions based on guesswork. After a failure, allow one correction to the failed rule. Freeze B again, reassess on fresh equivalent cases under the same criteria and keep both records. Mark ambiguous evidence or answers inconclusive. If reassessment fails or cannot be completed, stop and proceed to R01. A pass leads to budget review.

### 3.3 H2 paired choices from a shared state

#### Shared exploration and freezing

1. Pin the statement, scorer, baseline and data hashes. Generate disjoint screen (10), development (30), validation (30) and sealed (50) instances from feasible orders with shuffled IDs, varying size, constraints, budgets and matrices. Keep witnesses and sealed tests hidden. Apply the 5 s and 256 MB limits. Invalid, timed out, crashed or oversized runs score zero. Report zero-inclusive mean points, validity, time and search counts. Screens are reference only. If the official scorer is unavailable, use formula checks only for preliminary validation.
   Before the real run, verify complete pre-dispatch capture on synthetic state, including both queued and direct messages, inbox, role context and evidence. Check before/after consistency and hashes. Pause on truncation or unstable capture.
2. After each measurement concludes and before the next proposal, freeze qualifying states with new evidence in chronological order. Stop at the agreed count. Require at least two reasonable actions and a choice that could hinge on parameter applicability, overlap or an independent route. Count repeated questions once. States from one run may be correlated. Lock the entire set before inspecting either arm’s answers. Never extend exploration based on disagreements.
3. Freeze the cutoff, goal, remaining budget, code revision or recoverable patch and hash, node states, metrics, failures, active branches and visible knowledge. Check [parent eligibility](../../../src/forersi/workflows/task/default/agents/explorer/lineage.py#L74) and checkout availability. Distinguish mandatory inclusion from a fixed first parent. Score only choices that are free. Exclude states with missing evidence. Never fill gaps with later results.

#### Paired decisions

Prepare identical numbered evidence and seal the review key. Use a fresh isolated GPT session per arm and state under the H1 zero-tool-call rule. Match isolation settings and residual capabilities across arms. Use identical role rules, fully rendered direction template apart from S01, evidence order, model version, reasoning settings, budget and response format. Remove external actions equally. A uses the baseline. B adds only the S01 text frozen at H1. Save and compare complete inputs before sending. Stop on truncation or cross-arm leakage. Score the initial choice only, since the Explorer can [switch parents](../../../src/forersi/workflows/task/default/agents/explorer/tools.py#L646) during development.

Ask both arms for the next mechanism, primary parent first in any parent list, evidence IDs and first discriminating check. When deferring a route, give a reason, revisit condition and alternative. If proposing no node, explain why no worthwhile alternative remains. Do not implement or run anything.

#### Blind review and stopping rules

Before collecting answers, define acceptable alternatives, constraints and supporting evidence. Randomize X/Y order and hide group markers and relationship formatting while retaining reasons. Evaluate residual cost and duplication, parent eligibility and required mechanisms, and whether deferral preserves independent routes. A justified decision to open no branch needs no parent. Allow supported new ideas. Give no credit for selecting a newer parent, preferring architecture or writing more.

Score once per case. A compliant choice beats a clear violation. Two infeasible choices remain inconclusive. Equivalent directions, primary parents and actions tie regardless of explanation length. Use the first check only to distinguish proposals. A win requires evidence of improvement on at least one applicable dimension with no regression elsewhere. Equally defensible choices tie. Missing evidence or trade-offs remain inconclusive.

- Stop immediately if a false dependency eliminates a viable route. Report every pair, including changed decisions, wins, losses, ties, inconclusive cases, erroneous exclusions, results where the primary parent was selectable, and differences in time and tokens between B and A.
- Freeze the first five qualifying states in order. Fewer than three valid pairs is inconclusive. Only consider H3 if B has at least one win, more wins than losses, no false exclusions, and at most 20% extra response tokens and 30% extra response time in aggregate versus A. Never add exploration to obtain disagreements.

For each pair record the state ID, type, cutoff, available parents, input hash, masked proposals, component and overall judgments, revealed groups, costs and erroneous exclusions.

### 3.4 H3 optional hardware check

If H2 warrants further work, take the first disagreement in frozen order with two feasible directions on identical parent code that still require measurement. Skip H3 for parent-only differences, confounding changes, insufficient budget or no eligible disagreement. Lock proposals and criteria before development.

Confirm CPU budget, validity criteria and noise bounds separately before H3.

Have GPT implement each proposal in an independent copy of the same parent, with only that proposal and the shared evidence. Apply equal time, token and review limits. Check fidelity and freeze code hashes. If either side exceeds limits, changes parent, fails to reproduce or adds unrelated changes, stop and record the reason without awarding a unilateral win.

Alternate parent and candidates on one core using the same inputs and seeds. Preserve outputs and scores.

Compare validity, zero-inclusive mean score and time. Do not award a win within measured noise.

### 3.5 Keeping the design current

Save raw evidence and usage for each case as it runs. Update both designs and [handoffs](HANDOFF.md) together at stage end, on interruption or when assumptions change. Record status, evidence and next action. Routine checks within a stage need no separate documentation revision. Keep progress checkboxes in the Chinese design only. Record machine-specific changes in the untracked `HANDOFF.local.md`.

Change criteria before implementation, reopen affected steps and preserve previous evidence. See the [revision log](design_zh.md#35-文档与实现同步). v0.12 moves H2 to CPU with the H1 text unchanged.

## 4. Problems addressed

| Risk | Intended response |
|---|---|
| Q1 Long feedback cycles | Identify downstream work a mechanism may enable |
| Q2 Stale conclusions | Scope parameter rankings to the tested version |
| Q3 Duplicated effort | Track the specific cost removed |
| Q4 Merge regressions | Compare the combination with strong parents |
| Q5 Shifting bottlenecks | Update priorities as profiles change |
| Q6 Integration overhead | Consider combining compatible foundations before tuning |
| Q7 Limited measurement slots | Test assumptions that affect multiple decisions |
| Q8 Repeated inference | Share concise, traceable evidence |

The pilot directly evaluates Q2 and Q3. For Q8, observe information reuse and token costs only.

## 5. Version control and development

### 5.1 Branches and baseline

Both arms start from `dep-baseline-v0.2`, pinned to upstream `main` at `e0547a48518813d7bee95ca93239da853811ca74`. Keep `dep-baseline-v0.1` at `7c016fe` for historical reference. The two versions differ by 62 commits. Do not compare an old A with a new B.

H1 used `task-inference`. H2 adapts `task-default` on `feat/h2-cpu-routing` under section 2.5.

Keep two long-lived branches on the public fork. Sync `origin/main` from `upstream/main`. Maintain the design and integrate reviewed work in `research/optimization-dependency`. Use commits for document revisions and tags for significant experiments. A document version bump alone needs neither a branch nor a tag.

### 5.2 When to branch, merge and clean up

| Change | Where to commit |
|---|---|
| Routine design edits, checklist updates and standalone experiment reports | Commit and push directly on the research branch. Skip per-revision `docs/*` branches. |
| Small changes within a stage or documentation tied to code | Continue on the current feature branch so the code and documentation receive the same review. |
| Independent feature or fix | Branch from the latest research commit when work begins, for example `feat/h1-dependency-analysis` or `fix/<topic>`. |
| Experiment requiring isolation | Create `test/<topic>` only for independently evolving code or configuration. Reference the frozen H1 commit directly when H2 reuses it. |

1. Check staged changes, design, checklist and evidence. Keep each commit focused. Use English bracket tags such as `[Docs] [Workflows] Define dependency evaluation criteria`. Push to the matching branch on `origin`.
2. After review and applicable validation, merge with `--no-ff`. Push and verify the merge on the remote research branch. Preserve tested commits and outcomes for unsuccessful trials without merging failed implementations.
3. Before cleanup, check that local and remote topic tips match, no open PR or worktree needs the branch, and the remote research branch contains the entire topic history. Keep divergent or unmerged work for review.
4. Delete only the verified remote topic branch on the fork and its local counterpart. Use `git branch -d` locally. Preserve merge history and experiment tags. Leave upstream branches untouched.

### 5.3 Reproducibility

Freeze code before measuring. Record the full `git rev-parse HEAD` for each arm. Assign an experiment ID to each frozen comparison and a new ID after code, prompt or input changes. Tag significant tested commits, for example `dep-h1-v0.1`. Reference those commits from a later report. Track dates, design version, steps, workflow directories, actual relative load paths, input and prompt hashes, shared run ID, cutoff and state hash, target and parent revisions, candidate hashes, GPT and target model settings, seed, workload, hardware, budget, metrics, costs and evidence. Keep transcripts, answer keys, credentials, machine paths, outputs and caches out of public commits. Verify each worktree’s loaded source.

### 5.4 Recovery and upstream contribution

Use `git worktree add --detach ../fore-rsi-baseline dep-baseline-v0.2` with an available destination to inspect the baseline. Start a new branch from a tag to resume development. Revert published changes with `git revert <commit>`. For a merge, confirm the research branch is the first parent before using `git revert -m 1 <merge>`. Preserve the reason and affected experiment IDs.

If results warrant a contribution, start from current `upstream/main`, select the validated changes, verify again and follow the [contribution guide](../../../CONTRIBUTING.md). Discuss public SDK, storage or role lifecycle changes with maintainers before proposing them.
