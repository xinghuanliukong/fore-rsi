<!--
SPDX-License-Identifier: Apache-2.0
SPDX-FileCopyrightText: Copyright contributors to the ForeRSI project
-->

# Optimization dependencies in ForeRSI

English | [简体中文](design_zh.md)

v0.7 · Proposed · 2026-12-18 · Reference `e0547a4` · Scope `task-inference` · No implementation or comparative trials yet.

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
| H2 Selection | With the same candidates and budget, does B choose better than A? | Choices tie, errors offset gains or evidence is insufficient |
| H3 Local benefit | Does one disputed choice produce better measurements within budget? | Results regress or fall within uncertain noise |

One comparison cannot establish a gain across a whole workflow or quantify total GPU savings.

## 2. Implementation

### 2.1 Represent effects separately from ancestry

ForeRSI already encourages mechanism exploration, fast screening, deduplication and synthesis. `parent_exploration_ids` captures code ancestry. Two siblings of `#0` can still interact. Changing prefill can affect a sibling’s chunk-size ranking. Two different edits can also remove the same memory copy. Check the remaining cost before testing both. Touching the same file is insufficient evidence of overlap.

### 2.2 How a decision changes

An Explorer cites a changed per-chunk cost and flags the old ranking as uncertain. If the new path passes screening, the Experimenter may defer broad tuning of the fallback and specify when to resume. If performance depends on chunk size, probe it first. Resume the old candidate if the new path fails. Keep historical measurements and avoid inferring a ranking from one setting.

### 2.3 Responsibilities

| Module | Decision | Pilot scope |
|---|---|---|
| M1 Dependencies | Which conclusions might change, and why? | Record and reassess key relationships |
| M2 Selection | Which run should get the next slot? | Use the existing menu and record reasons |
| M3 Baselines and synthesis | Which version should descendants use? | Keep existing selection and merge logic |
| M4 Delivery budget | Is there time to integrate, verify and review? | Keep existing limits and cap the trial |

These are responsibilities of existing roles. Explorers update conclusions after measurement. Other agents check applicability again when the baseline changes.

### 2.4 Minimal record

Record at most two relevant relationships per node, one line each, in the proposal, `experiment_spec` and conclusion. Keep earlier judgments for review.

ID | source → target | relationship | version and workload | evidence status and reference | action | condition to revisit

Example R1 | new prefill → old chunk ranking | possible effect | V2, concurrency 16 | suspected, proposal E1 shows a change in fixed cost | defer broad old-version sweep | resume if V2 is dropped, reassess after both settings run

Code suggests a hypothesis. Profiles or screens may support it. Controlled comparisons can confirm it. Withdraw restrictions when counterevidence refutes it. Mark missing information unknown and scope every judgment to the workload. Keep these judgments separate from `reference / valid / failed` measurements.

Only verified technical prerequisites can block execution. Effects prompt targeted rechecks. Overlap calls for checking the same underlying cost. Complementarity and conflicts require combination tests. Independent or unknown relationships cannot justify rejection. Apply hard task constraints first and retain the current policy when evidence is weak.

### 2.5 Implementation

A uses the original `task-inference` workflow. B starts from the same revision in a separate directory. Change only these [prompt templates](../../../src/forersi/workflows/task/inference/prompts/). H1 and H2 use isolated text sessions.

| Step | File | Output |
|---|---|---|
| [S01 Record](#s01-record) | [explorer/select_direction.j2](../../../src/forersi/workflows/task/inference/prompts/explorer/select_direction.j2) | Cite relevant parents, competing candidates and profile evidence |
| [S02 Transfer](#s02-transfer) | [explorer/exploration.j2](../../../src/forersi/workflows/task/inference/prompts/explorer/exploration.j2) | Correct the proposal against the implementation and include the summary in the experiment specification |
| [S03 Use](#s03-use) | [experimenter/run_experiment.j2](../../../src/forersi/workflows/task/inference/prompts/experimenter/run_experiment.j2) | Read candidate records, explain the decision and state when deferred work can resume |
| [S04 Reassess](#s04-reassess) | [explorer/conclude_exploration.j2](../../../src/forersi/workflows/task/inference/prompts/explorer/conclude_exploration.j2) | Record evidence and remaining uncertainty for the next Explorer |

Reuse the [menu](../../../src/forersi/workflows/task/default/prompts/experimenter/run_experiment.j2) and [submission tools](../../../src/forersi/workflows/task/default/agents/explorer/tools.py). Leave scheduling, persistence, leases, review, UI and inference code unchanged. Switching back to A ends the trial. This tests the value of sharing information before investing in graph storage.

## 3. Pilot plan

Allow 2–3 hours for H1 and 3–5 for H2 without GPUs, excluding model queues, sourcing additional examples and review delays. Optional H3 has a proposed ceiling of 90 GPU minutes. Lock thresholds at P01.

### 3.1 Checklist

Use the [Chinese checklist](design_zh.md#31-执行清单) as the single progress record. Record completion separately from the decision at each gate. Stop on a failed or inconclusive gate, leave unperformed tasks open and proceed to R01.

#### H1 preparation

- P01 Review Explorer direction and parent selection first. Section 3.3 evaluates Experimenter selection. If changing the decision under test, revise inputs, criteria and prompts together. Freeze code, model, settings, time, token caps and rules.
- P02 Separate two development cases from seven test cases. Withhold expected answers.
- P03 Preserve A and prepare an identical B copy. H1 tests B only.

#### S01 Record

Modify the proposal instructions. Save a supported and an unknown example, including scope and conditions for reconsideration. Freeze S01 and score seven fresh cases under section 3.2 before proceeding.

#### H2 preparation

- P04 Spend up to 30 minutes checking evidence. Freeze cases, provenance and scoring keys for the full comparison or a reduced demonstration.
- P05 Save A’s decisions, reasons and costs. Seal the results while preparing B.

#### S02 Transfer

Follow the menu link to the development case’s record and verify the relationship summary. Keep original experiment requirements and remove refuted assumptions from decisions.

#### S03 Use

Simulate one available slot. Record choice, reasons, placement information and conditions to resume deferred work. Do not claim a device.

#### S04 Reassess

Use development reports to demonstrate correction of a false assumption. Check that one setting cannot establish a ranking and that the next proposal can see the updated evidence.

#### Evaluation and closeout

- T01 Verify all four templates, compare the S01 revision and freeze B with file hashes.
- T02 Replay the same cases without editing prompts or adding relationships manually.
- T03 Score masked answers before revealing the groups. Report errors, ties, unknowns and overhead.
- G01 Document the reason to run or skip hardware verification.
- G02 If applicable, preserve the reports, correctness checks and GPU minutes.
- R01 Record outcomes, missing evidence and next steps. For each skipped gate state why.

### 3.2 H1 recognition

Give each clean, tool-free session only the proposal instructions and numbered evidence. Prefer historical excerpts. Mark synthetic cases as rule checks. Never include expected answers in the input.

| Case | Expected action |
|---|---|
| C1 Missing interface | Identify the prerequisite |
| C2 Only concurrency 16 changes | Limit the recheck to that condition |
| C3 Independent switches in one file | Allow both paths |
| C4 Two edits remove one copy | Identify overlap without summing gains or dropping a route |
| C5 Separate compute and transfer costs | Suggest a combination test without promising a gain |
| C6 Counterevidence shows no path hit | Withdraw the earlier restriction for that workload |
| C7 New 2048 result only | Leave the ranking unknown and keep a discriminating probe |

Award one point only for correct scope, evidence and action. Supply C6 evidence in two turns. Require at least 6/7 including C3, C6 and C7, no invented evidence and no exclusions based on guesswork. After corrections use fresh cases. Resolve ambiguous cases before deciding.

### 3.3 H2 replay and blind review

Local historical material is excluded from this repository. In one 25-node archive, all 86 menu inputs in five Experimenter transcripts were marked truncated. Of these, 81 mentioned one queued candidate and five mentioned two with three to five free units. Verify resource contention and exclude duplicate reminders. For illustration only, nodes 11 and 19 at concurrency 16 reported P95 ITL of 11.72 and 7.42 ms/token and throughput of 226.94 and 223.81 tokens/s. Multiple changes and mixed outcomes preclude attributing the difference to one parameter.

1. Locate the decision time using `USER_INPUT`, `created_at` and `step_index` in `runtime/harnesses/**/transcript.jsonl`. Exclude mandatory assignments and single-option menus. Check ancestry and timing against `explorations/lineage.sqlite3` read-only. Do not expose future reports, final state or rankings.
2. Prefer six distinct cases covering parameter applicability, overlap and independent alternatives. Exclude development and H1 cases. Mark reconstructed menus or artificially restricted slots separately. If evidence is scarce, demonstrate deferral and justified retention on two reconstructed cases. Leave H2 inconclusive and skip H3.
3. Separate `input.md` and `judge.md`, record source locations and hashes. Use clean sessions without tools, network or local files. Supply only the decision text and frozen inputs. Hold candidate order, settings, total budget and answer format constant.
4. A uses original selection instructions. B generates S01 and S02 summaries from the same evidence before S03. Ask both to pick one candidate, cite evidence and state deferrals and resumption conditions. Lock the decision before S04. Include summary costs and report review overhead separately.
5. Mask group names and template clues, randomize answer order and compare against a predefined key. Give credit for evidence of avoided work, feasibility or preserving a valuable route. Ties include identical choices. Missing counterfactuals or unresolved trade-offs remain inconclusive. Do not reward choosing architecture by default.

Count reconstructed cases separately. Pause on mistaken exclusions or fewer than four judgeable historical cases. Consider H3 only with at least two historical wins for B, more wins than losses and costs within budget. One win with no losses warrants revision and fresh review. Otherwise pause. Record case, decision time, input hash, masked choices, judgment, unmasked groups, time, tokens and exclusions.

### 3.4 H3 optional hardware check

After H2 passes, select the first unresolved disagreement with reproducible candidates from a common parent and workload. Skip if none qualifies or several feedback cycles are required. Follow the [single-A100 task](../../../tasks/inference/sglang-single-a100.md). Freeze model, precision, input, seed, concurrency 1 and 16, and tolerances from comparable repeated runs.

Measure both candidates in random order with separate warmups, reusing a comparable parent measurement or adding one. At 25 minutes each, expect 50–75 GPU minutes with a proposed 90-minute cap including startup. Verify code provenance, trigger counts, correctness and full outputs. Compare throughput, TTFT, ITL, interactivity and device time separately by workload. Require at least one gain outside tolerance with no material regression. Apply the same rule to both groups. Ties fall within tolerance. Trade-offs, truncation or uncertain noise remain unresolved. Report only the local result.

### 3.5 Keeping the design current

Revise the behavior and acceptance criteria together before implementation. Reopen affected tasks when behavior changes and keep earlier evidence. Record date, step, version, evidence and outcome. The [revision log](design_zh.md#35-文档与实现同步) tracks the proposal from v0.1 through v0.7. No experiments have run.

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

The pilot focuses on Q2, Q3 and Q8.

## 5. Version control and development

### 5.1 Branches and baseline

Both arms start from `dep-baseline-v0.2`, pinned to upstream `main` at `e0547a48518813d7bee95ca93239da853811ca74`. Keep `dep-baseline-v0.1` at `7c016fe` for historical reference. The two versions differ by 62 commits. Do not compare an old A with a new B.

Use `task-inference`. All four templates in section 2.5 extend their `task-default` counterparts. The menu lists summaries, independent assessments and record paths. Consult the record before selection because the full `experiment_spec` is not displayed in the menu.

Keep `upstream/main` and the public fork’s `origin/main` separate from experiments. Integrate reviewed work in `research/optimization-dependency`. The first documentation branch is `docs/dependency-design`.

### 5.2 Review cycle

Branch from the research branch as needed. Use `feat/h1-dependency-analysis`, `feat/h2-dependency-decision`, `test/h3-dependency-benchmark` and `fix/<topic>`. Update the design and acceptance criteria first. Use English bracket tags such as `[Docs] [Workflows] Define dependency evaluation criteria`. Inspect staged files and push only the intended branch to `origin`. Review the diff, evidence and risks. Preserve a merge commit with `--no-ff`. Keep failed implementations out of the integration branch.

### 5.3 Reproducibility

Freeze code before measuring. Record the full `git rev-parse HEAD` for each arm. Assign an experiment ID to each frozen comparison and a new ID after code, prompt or input changes. Tag significant tested commits, for example `dep-h1-v0.1`. Reference those commits from a later report. Track dates, design version, steps, workflow directories, actual relative load paths, input and prompt hashes, target version, model settings, seed, workload, hardware, budget, metrics, costs and evidence. Keep transcripts, answer keys, credentials, machine paths, outputs and caches out of public commits. Verify each worktree’s loaded source.

### 5.4 Recovery and upstream contribution

Use `git worktree add --detach ../fore-rsi-baseline dep-baseline-v0.2` with an available destination to inspect the baseline. Start a new branch from a tag to resume development. Revert published changes with `git revert <commit>`. For a merge, confirm the research branch is the first parent before using `git revert -m 1 <merge>`. Preserve the reason and affected experiment IDs.

If results warrant a contribution, start from current `upstream/main`, select the validated changes, verify again and follow the [contribution guide](../../../CONTRIBUTING.md). Discuss public SDK, storage or role lifecycle changes with maintainers before proposing them.
