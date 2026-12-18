<!--
SPDX-License-Identifier: Apache-2.0
SPDX-FileCopyrightText: Copyright contributors to the ForeRSI project
-->

# Optimization dependencies in ForeRSI

English | [简体中文](design_zh.md) · [Session handoff](HANDOFF.md)

v0.9 · Proposed · 2026-12-18 · Reference `e0547a4` · Scope `task-inference` · No implementation or comparative trials yet.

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
| H2 Selection | Before coding, does B choose a better direction and primary parent than A? | Choices tie, errors offset gains or evidence is insufficient |
| H3 Local benefit | Does one disputed choice produce better measurements within budget? | Results regress or fall within uncertain noise |

One comparison cannot establish a gain across a whole workflow or quantify total GPU savings.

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
| M4 Delivery budget | Is there time to integrate, verify and review? | Keep existing limits and cap the trial |

The pilot changes only the Explorer’s direction selection. Other roles, queue management, automatic propagation and synthesis remain outside the comparison.

### 2.4 Minimal record

Record at most two relationships in the technical proposal or offline response, one per line. Distinguish evidence from hypotheses and allow unknowns.

ID | source → target | relationship | version and workload | evidence status and reference | action | condition to revisit

Example R1 | new prefill → old chunk ranking | possible effect | V2, concurrency 16 | suspected, proposal E1 shows a change in fixed cost | defer broad old-version sweep | resume if V2 is dropped, reassess after both settings run

Code suggests a hypothesis. Profiles or screens may support it. Controlled comparisons can confirm it. Withdraw restrictions when counterevidence refutes it. Mark missing information unknown and scope every judgment to the workload. Keep these judgments separate from `reference / valid / failed` measurements.

Only verified technical prerequisites can block execution. Effects prompt targeted rechecks. Overlap calls for checking the same underlying cost. Complementarity and conflicts require combination tests. Independent or unknown relationships cannot justify rejection. Apply hard task constraints first and retain the current policy when evidence is weak.

### 2.5 Implementation

A uses the original [Explorer direction template](../../../src/forersi/workflows/task/inference/prompts/explorer/select_direction.j2) at `dep-baseline-v0.2`. B inherits the same [task-default template](../../../src/forersi/workflows/task/default/prompts/explorer/select_direction.j2). H1 and H2 use isolated text sessions with the same frozen S01 revision.

| Step | B-only change | Evidence |
|---|---|---|
| [S01 Record](#s01-record) | In `direction_strategy`, examine the target cost, competing work, scope of prior findings and necessary parent mechanisms before choosing or deferring a direction | One template diff, cited relationships and the resulting decision |

The [submission tool](../../../src/forersi/workflows/task/default/agents/explorer/tools.py) treats `parent_exploration_ids[0]` as the primary parent. Respect eligibility and mandatory parent constraints. Return proposed IDs without submitting a node.

Keep v0.7 identifiers S02 transfer, S03 experiment selection and S04 reassessment reserved and deferred. Leave the [experiment menu and independent assessment](../../../src/forersi/workflows/task/default/prompts/experimenter/run_experiment.j2), Python runtime, database, Checker and target code unchanged.

## 3. Pilot plan

Estimate 1–2 hours for P0, 2–3 for H1 and 3–5 for H2. These 6–10 hours require no target GPU and exclude builds, model queues, sourcing extra cases and review delays. Optional H3 has a proposed ceiling of 90 GPU minutes including setup.

### 3.1 Checklist

Use the [Chinese checklist](design_zh.md#31-执行清单) as the single progress record. Record outcomes separately from task completion. Stop at a failed or inconclusive gate and document skipped tasks in R01.

#### P0 preparation

- P00-01 Check the Conda environment against the checkout. The earlier metadata was 0.0.1 while the source was 0.1.0. Record interpreter, installed version, source and entries. If still mismatched, refresh the editable install using the [installation guide](../../../README.md) and check again.
- P00-02 Inspect `Get-Command fore-rsi`, `fore-rsi --version` and `fore-rsi --help`. Resolve `task-default` and `task-inference` with the loader without launching tasks. Record the classes and template sources.
- P00-03 Define separate input, template and output locations. Ensure a shared editable install cannot make both arms load B.
- P00-04 Document how the baseline handles parent selection, overlapping work, unmerged branches and independent assessment. Identify what S01 adds.
- P00-05 Confirm that H2 measures the Explorer’s direction and primary parent, allowing justified deferral. Exclude Experimenter choices from scoring.
- P00-06 Freeze the baseline revision, isolation method, model, reasoning settings, per-case time and token limits, cases, counterexamples, blind scoring and stop conditions.
- P00-07 Review and commit the preparation record and both language versions. Include date, evidence and decision, using relative paths and redacted summaries. Leave the baseline tag intact.

#### H1 preparation

- P01 Reference the P00-07 commit. Verify that settings, input rules and baseline have not changed.
- P02 Separate two development cases from seven independent tests. Seal the expected answers.
- P03 Create A and B with identical initial template hashes. Verify actual load paths.

#### S01 Record

Change only B’s direction prompt. Save supported and unknown examples, the diff and the candidate commit. Freeze B and evaluate the seven cases under section 3.2.

#### H2 direction and parent selection

- P04 Check Explorer material for 30 minutes. Freeze case IDs, sources and private scoring keys. If no cases are usable, proceed to R01.
- T01 Verify A against the baseline and B against the frozen H1 revision. Check that only S01 differs.
- P05 Replay A and seal directions, parents, evidence, latency and token counts.
- T02 Replay B in fresh contexts with identical evidence. Do not supply A’s answers or add relationships manually.
- T03 Compare masked responses, lock scores before revealing groups and decide whether H3 is warranted.

#### Optional H3 and closeout

- G01 Check for a reproducible disagreement with a common parent. Record limits or the reason to skip.
- G02 If eligible, preserve per-condition results, correctness checks and GPU minutes.
- R01 Document all outcomes, evidence and remaining questions.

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

### 3.3 H2 Explorer replay and blind review

In one earlier archive, all 86 menu inputs were flagged as truncated and 81 listed only one queued candidate. These counts say little about which directions an Explorer could have pursued before coding.

1. Locate the Explorer request immediately before a new proposal in `runtime/harnesses/**/transcript.jsonl`. Use `created_at` and `step_index` to establish the cutoff. Exclude forced baselines, repeated requests and cases with no meaningful choice. When a parent is mandatory, score only the free decision.
2. Check ancestry and timing in `explorations/lineage.sqlite3` read-only. Supply only goals, budgets, eligible parent mechanisms, metrics, active siblings, failure evidence and code excerpts available at the cutoff. Exclude original answers, future nodes, final rankings and full archives.
3. Freeze six distinct decisions in chronological order, aiming for two each on parameter applicability, overlapping work and independent alternatives. Exclude development and H1 cases. Separate `input.md`, private `judge.md` and source hashes.
4. Count only decisions with verifiable timing, evidence and parent eligibility as historical. Mark reconstructed inputs separately. If material is insufficient after 30 minutes, demonstrate justified deferral and retention of an independent route on two reconstructed cases. Leave H2 inconclusive and skip H3.
5. Use clean tool-free contexts with identical material order, model, budget, base instructions and answer format. Remove file and submission actions equally. B adds S01 only. Save B’s relationship notes separately. Record actual prompts and costs.
6. Ask both arms for the next mechanism, primary parent first in any parent list, evidence IDs, first discriminating check and conditions to revisit a deferral. Allow an explained decision to wait. Do not implement or run anything.

Before scoring, define acceptable alternatives, constraints and independent evidence. Compare randomized X/Y answers without group markers or relationship formatting. Judge residual value and duplication separately from parent eligibility and the required mechanisms. A justified deferral needs no parent. Give no credit for matching history, selecting a newer parent, preferring architecture or writing more.

Score once per case. An admissible choice beats a clear constraint violation. Otherwise require a demonstrable improvement on at least one applicable dimension without regression elsewhere. Equivalent choices tie. Missing evidence, trade-offs or two infeasible answers remain inconclusive. Report freely chosen parents separately.

Pause on erroneous exclusions or fewer than four judgeable historical cases. Require at least two B wins, more wins than losses and costs within budget before considering H3. One win without losses warrants fresh review. Otherwise pause. Record case type, cutoff, input hash, available parents, masked proposals, component and overall judgments, unmasked groups, latency, tokens and exclusions. Offline decisions alone cannot establish time or GPU savings.

### 3.4 H3 optional hardware check

After H2 passes, select the first unresolved historical disagreement on direction with the same primary parent, two existing reproducible implementations and an identical workload. Skip parent-only differences, missing implementations and questions requiring multiple rounds. Follow the [single-A100 task](../../../tasks/inference/sglang-single-a100.md). Freeze model, precision, input, seed, concurrency 1 and 16, and tolerances from comparable repeated runs.

Measure both candidates in random order with separate warmups, reusing a comparable parent measurement or adding one. At 25 minutes each, expect 50–75 GPU minutes with a proposed 90-minute cap including startup. Verify code provenance, trigger counts, correctness and full outputs. Compare throughput, TTFT, ITL, interactivity and device time separately by workload. Require at least one gain outside tolerance with no material regression. Apply the same rule to both groups. Ties fall within tolerance. Trade-offs, truncation or uncertain noise remain unresolved. This measures a local difference in direction, not the benefit of selecting another parent or the whole workflow.

### 3.5 Keeping the design current

After a completed step, blocker or design change, update the current state, evidence and next action in the [handoff](HANDOFF.md) and its Chinese counterpart. Keep progress checkboxes in the Chinese design only. Record machine-specific changes in the untracked `HANDOFF.local.md`.

Revise the behavior and acceptance criteria together before implementation. Reopen affected tasks when behavior changes and keep earlier evidence. Record date, step, version, evidence and outcome. The [revision log](design_zh.md#35-文档与实现同步) tracks the proposal from v0.1 through v0.9. No experiments have run.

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

Use `task-inference`. The Explorer direction template extends its `task-default` counterpart. Reuse the frozen S01 for H2 and leave the Experimenter unchanged.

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

Freeze code before measuring. Record the full `git rev-parse HEAD` for each arm. Assign an experiment ID to each frozen comparison and a new ID after code, prompt or input changes. Tag significant tested commits, for example `dep-h1-v0.1`. Reference those commits from a later report. Track dates, design version, steps, workflow directories, actual relative load paths, input and prompt hashes, target version, model settings, seed, workload, hardware, budget, metrics, costs and evidence. Keep transcripts, answer keys, credentials, machine paths, outputs and caches out of public commits. Verify each worktree’s loaded source.

### 5.4 Recovery and upstream contribution

Use `git worktree add --detach ../fore-rsi-baseline dep-baseline-v0.2` with an available destination to inspect the baseline. Start a new branch from a tag to resume development. Revert published changes with `git revert <commit>`. For a merge, confirm the research branch is the first parent before using `git revert -m 1 <merge>`. Preserve the reason and affected experiment IDs.

If results warrant a contribution, start from current `upstream/main`, select the validated changes, verify again and follow the [contribution guide](../../../CONTRIBUTING.md). Discuss public SDK, storage or role lifecycle changes with maintainers before proposing them.
