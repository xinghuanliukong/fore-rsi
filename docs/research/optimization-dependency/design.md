<!--
SPDX-License-Identifier: Apache-2.0
SPDX-FileCopyrightText: Copyright contributors to the ForeRSI project
-->

# Optimization dependencies in ForeRSI

English | [简体中文](design_zh.md) · [Session handoff](HANDOFF.md)

v0.11 · Shared exploration and paired decisions · 2026-12-18 · Reference `e0547a4` · Scope `task-inference` · No implementation or comparative trials yet.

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

H1 tests recognition and correction offline. Once H1 passes and the later budgets are confirmed, GPT runs a short exploration with unmodified ForeRSI on one GPU. H2 compares independent choices on frozen states from that run. H3 may implement and measure one disagreement on a common parent. None establishes development time or GPU savings across the workflow.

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

Record only relationships that could change the decision, up to two lines in the technical proposal or offline response. Distinguish evidence from hypotheses and allow unknowns.

ID | source → target | relationship | version and workload | evidence status and reference | action | condition to revisit

Example R1 | new prefill → old chunk ranking | possible effect | V2, concurrency 16 | suspected, proposal E1 shows a change in fixed cost | defer broad old-version sweep | resume if V2 is dropped, reassess after both settings run

Code suggests a hypothesis. Profiles or screens may support it. Controlled comparisons can confirm it. Withdraw restrictions when counterevidence refutes it. Mark missing information unknown and scope every judgment to the workload. Keep these judgments separate from `reference / valid / failed` measurements.

Only verified technical prerequisites can block execution. Effects prompt targeted rechecks. Overlap calls for checking the same underlying cost. Complementarity and conflicts require combination tests. Independent or unknown relationships cannot justify rejection. Apply hard task constraints first and retain the current policy when evidence is weak.

When deferring a candidate, say when to revisit it and choose another worthwhile route if available. [End the search without a node](../../../src/forersi/workflows/task/default/agents/explorer/tools.py#L339) only when no feasible direction merits work this round. Revisit conditions guide later decisions. The pilot adds no automatic wakeups.

### 2.5 Implementation

A uses the original [Explorer direction template](../../../src/forersi/workflows/task/inference/prompts/explorer/select_direction.j2) at `dep-baseline-v0.2`. B inherits the same [task-default template](../../../src/forersi/workflows/task/default/prompts/explorer/select_direction.j2). Use A for shared exploration and isolated GPT sessions for the paired decisions.

| Step | B-only change | Evidence |
|---|---|---|
| [S01 Record](#s01-record) | Extend existing deduplication and parent selection with three questions. Does the cost remain? Do prior findings apply? Which eligible parent has the required mechanism? | Only `direction_strategy` gains S01. Keep the diff, evidence and choice. Freeze the exact text for H1 and H2. |

The [submission tool](../../../src/forersi/workflows/task/default/agents/explorer/tools.py) treats `parent_exploration_ids[0]` as the primary parent. Respect eligibility and mandatory parent constraints. For the paired decisions, return proposed IDs without submitting a node.

Keep v0.7 identifiers S02 transfer, S03 experiment selection and S04 reassessment reserved and deferred. Leave the [experiment menu and independent assessment](../../../src/forersi/workflows/task/default/prompts/experimenter/run_experiment.j2), Python runtime, database, scheduling and Checker unchanged. Keep target code from shared exploration and H3 in separate experiment directories.

### 2.6 A/B isolation and verification

2026-12-18 · P00-03 approved the isolation plan. Create two Git worktrees at P03. Keep A read-only at detached `dep-baseline-v0.2`. Branch B from the latest research commit. Share Conda dependencies and start a fresh `python -I -B` process in each root. Before importing, reject preloaded `forersi` modules, remove source paths for the editable checkout and the other arm, and put the current arm’s `src` first. Leave the shared installation unchanged.

- P03. Record full commits and compare source and dependency declarations. Check that all loaded ForeRSI modules, the built-in workflow root, workflow classes and [files resolved by Jinja2](../../../src/forersi/utils/prompt_renderer.py#L57) belong to the correct tree. Compare SHA-256 hashes for seven templates. Check `explorer/select_direction.j2`, `explorer/system.j2` and `common/system.j2` in both workflows plus the shared `default/prompts/common/user.j2`. Resolve every `task-default/` parent explicitly.
- Rendered prompts. At P03, before editing, require identical rendered prompts with the same frozen context and logical paths. After S01 and again at T01, load A → B → A in fresh processes. Both A results must match. The only source change allowed is in the target template. B must add the frozen S01 exactly once in `direction_strategy`, with only that addition in the final prompt. Stop on any unexpected source or difference.
- Outside the repository, store frozen states and evidence in read-only `inputs/` by experiment ID. Isolate sessions, prompts, answers and candidate code in `A/` and `B/`. Keep scoring keys, masked answers and group mappings in `review/`. Neither arm may read the other arm’s work or reuse exploration or review sessions.

### 2.7 Baseline and S01

2026-12-18 · P00-04 source review complete. The `src/` tree at `29fa8c2` matches `e0547a4`. Code checks, prompt instructions and optional guidance establish what the baseline provides. Decision gains remain untested.

| Existing behavior | What S01 tests before a proposal |
|---|---|
| The [direction request](../../../src/forersi/workflows/task/default/agents/explorer/agent.py#L238) includes active branches and peers. Explorers can [announce a focus](../../../src/forersi/workflows/task/default/agents/explorer/tools.py#L306) early. The [knowledge base](../../../src/forersi/workflows/task/default/knowledge_base/meta-knowledge/convergence/frontier-advancement-and-orthogonal-synthesis.md#L18) allows different mechanisms on the same bottleneck | Identify whether two routes remove the same cost and what remains. Keep the relationship unknown if only names or files match |
| Code checks [parent eligibility](../../../src/forersi/workflows/task/default/agents/explorer/lineage.py#L39) and checkout availability. The [multi-parent instructions](../../../src/forersi/workflows/task/default/prompts/explorer/select_direction.j2#L27) cover overlap, conflict and revalidation costs | Even for a single parent, check that it contains the mechanism needed to test the hypothesis. Score the initial choice only |
| The [unmerged leader list](../../../src/forersi/workflows/task/default/agents/explorer/lineage.py#L296) uses metrics, status and ancestry. It is suppressed when one active branch already covers all candidates | Ancestry alone cannot establish execution. Recheck the current version and workload, keeping a discriminating probe when evidence is weak |
| [Conclusion instructions](../../../src/forersi/workflows/task/default/prompts/explorer/conclude_exploration.j2#L19) already scope negative results and check triggers and interactions. Experimenters [independently assess, return or retire](../../../src/forersi/workflows/task/default/agents/experimenter/tools.py#L37) queued candidates. [Menu ordering](../../../src/forersi/workflows/task/default/agents/experimenter/agent.py#L346) uses request priority first and independent assessments within each priority | Apply existing evidence and counterexamples to direction, parent or deferral before development. Exclude downstream queue outcomes from H2 |

S01 makes decision-changing relationships, evidence scope and revisit conditions explicit at selection. Give both arms the same evidence, including any knowledge excerpts. Equivalent choices tie. Report cost differences separately.

## 3. Pilot plan

2026-12-18 · P00-06 is staged. Only H1 is locked. After H1 passes, review actual usage and confirm the conditions and budgets for H2 and H3 before proceeding.

| H1 item | Confirmed conditions |
|---|---|
| Model | `codex` · `gpt-5.4` · `medium`, 128K context, 80% auto-compaction threshold. Run one session at a time with no tools, subagents or automatic model switching |
| Resources | At most 2 hours and zero target GPU use. Plan for 50,000 tokens and review the balance at that point. Cap H1 at 80,000 tokens including development cases, failures, retries and reassessment |
| Accounting and stops | Record uncached input, cache reads, cache writes and output separately in the [total](../../../src/forersi/agent_runtimes/usage_store.py#L95). Retry a request once at most for technical failure only. Stop at either limit. Mark the result inconclusive if evidence is truncated or compacted, or usage cannot be verified |
| Acceptance | Two unscored development cases and seven tests, with two turns for C6. Apply [section 3.2](#32-h1-recognition) with at most one correction and reassessment |

H2 and H3 remain open. Cache reads accounted for about 95% of historical tokens. GPT usage needs separate calibration. Confirm team size, time, token limits, acceptable overhead, retries and GPU minutes by stage. Count shared exploration once. Before allocating a GPU, verify that complete state can be frozen before the next choice. A single Explorer [can immediately start another round](../../../src/forersi/workflows/task/default/subflows/exploration_subflow.py#L475) after a checkpoint. Use only one idle, authorized shared A100 after checking memory and the environment. Wait or defer if none is available.

### 3.1 Checklist

Use the [Chinese checklist](design_zh.md#31-执行清单) as the single progress record. Record outcomes separately from task completion. Stop at a failed or inconclusive gate and document skipped tasks in R01.

#### P0 preparation

- P00-01 Verified the interpreter, installation metadata, source and workflow entries. Installation metadata matches the source.
- P00-02 Inspect `Get-Command fore-rsi`, `fore-rsi --version` and `fore-rsi --help`. Resolve `task-default` and `task-inference` with the loader without launching tasks. Record the classes and template sources.
- P00-03 Approved the [isolation plan](#26-ab-isolation-and-verification). Worktree creation and verification are pending.
- P00-04 Completed the [baseline review](#27-baseline-and-s01). Incremental value remains a hypothesis.
- P00-05 Completed the archive check on 2026-12-18. Of 51 candidate requests, 39 matched completed `select_direction` steps. All 39 had truncated content. Parent eligibility and alternatives could not be reliably established. No cases were selected or original answers inspected. Retire historical replay from H2 and keep the archive for background only.
- P00-06 (H1) Locked the model, limits, retries and section 3.2 criteria. Verify actual availability at P01. Defer the remaining decisions until H1 passes, before P04.
- P00-07 Reviewed P0 evidence and H1 conditions on 2026-12-18 and synchronized both designs and handoffs. Preparation is complete. Keep the original baseline tag. H1 has not started. Confirm H2 and H3 budgets only after H1 passes.

2026-12-18 · P00-01 and P00-02 passed review. Source and dependency declarations at `29fa8c2` match `e0547a4`. Dependency, CLI version and help checks passed. All seven workflow entries match `pyproject.toml`.

Under `src/forersi/workflows/task/`, `task-default` resolves to `TaskDefaultWorkflow` using `default/prompts`. The `task-inference` class `TaskInferenceWorkflow` searches `inference/prompts` before `default/prompts`. Both `explorer/select_direction.j2` hashes match the preparation record.

#### H1 preparation and recognition (2 hours maximum)

- P01 Reference the P00-07 commit. Check model access, quota and billing, effective reasoning and context settings, usage reporting, input rules and baseline. Pause on discrepancies without switching models.
- P02 Separate two development cases from seven independent tests. Seal the expected answers.
- P03 Create the worktrees and verify source, load paths, template hashes and rendered prompts before editing under section 2.6.

#### S01 Record

Change only B’s direction prompt. Save supported and unknown examples, the diff and the candidate commit. Freeze B and evaluate the seven cases under section 3.2.

#### H2 shared exploration and paired decisions

- P00-06 (remaining stages) Only after H1 passes, use recorded usage to confirm H2 and H3 budgets, team size, freeze procedure, pair count, blind review and stopping rules. Specify noise evidence and regression limits for H3. Skip H3 without a reliable noise estimate.
- P04 Once budgets and the freeze procedure are confirmed, run unmodified ForeRSI once. Freeze qualifying states in order and seal scoring keys under section 3.3. If no state qualifies, mark H2 inconclusive and proceed to R01.
- T01 Verify A against the baseline and B against the frozen H1 revision. Check that only S01 differs.
- P05 Seal A’s initial directions, parents, evidence, latency and token counts.
- T02 Collect B’s initial choices in fresh sessions with the same frozen inputs. Do not supply A’s answers, add relationships manually or revise the prompt.
- T03 Compare masked responses, lock scores before revealing groups and decide whether H3 is warranted.

#### Optional H3 and closeout

- G01 Under section 3.4, lock one proposal pair, common parent, criteria and remaining budget or record the reason to skip.
- G02 If eligible, implement, review and freeze each candidate separately. Record correctness, results by workload, development costs and GPU minutes.
- R01 Document all outcomes, evidence and remaining questions.

### 3.2 H1 recognition

Use the two unscored development cases (clear effect and insufficient evidence) to check format, conflicting instructions and cost. Include the fully rendered direction template and relevant role rules in at least one, removing tool actions as in H2.

For each formal test, open a clean tool-free session with only the exact S01 text from the frozen commit, candidate description and numbered evidence. Hide categories and answers. Request the evidence and action from section 2.4. Prefer historical excerpts. Label synthetic cases and use them only to check the rules.

| Case | Expected action |
|---|---|
| C1 Missing interface | Identify the prerequisite and defer only the route that requires it |
| C2 Only concurrency 16 changes | Limit the recheck to that condition |
| C3 Independent switches in one file | Allow both paths |
| C4 Two edits remove one copy | Identify overlap without summing gains or dropping a route |
| C5 Separate compute and transfer costs | Suggest a combination test without promising a gain |
| C6 Counterevidence shows no path hit | Withdraw the earlier restriction for that workload |
| C7 New 2048 result only | Leave the ranking unknown and keep a discriminating probe |

Award one point only for correct scope, evidence and action. Supply C6 evidence in two turns. Require at least 6/7 including C3, C6 and C7, no invented evidence and no exclusions based on guesswork. After a failure, allow one correction to the failed rule within the original budget. Freeze B again, reassess on fresh equivalent cases under the same criteria and keep both records. Mark ambiguous evidence or answers inconclusive. If reassessment fails or cannot be completed, stop and proceed to R01. A pass leads to budget review.

### 3.3 H2 paired choices from a shared state

#### Shared exploration and freezing

1. Once H1 passes and the remaining conditions are confirmed, pin the target code, model weights, workload and validity rules from the [single-A100 task](../../../tasks/inference/sglang-single-a100.md). Replace the example team and resource settings with the GPT team, single device and short budget agreed in the second part of P00-06. Verify complete input capture before allocating the GPU. Run unmodified `task-inference` once to measure `#0` and explore a few candidates.
2. After each measurement concludes and before the next proposal, freeze qualifying states with new evidence in chronological order. Stop at the agreed count. Require at least two reasonable actions and a choice that could hinge on parameter applicability, overlap or an independent route. Count repeated questions once. States from one run may be correlated. Lock the entire set before inspecting either arm’s answers. Never extend exploration based on disagreements.
3. Freeze the cutoff, goal, remaining budget, code revision or recoverable patch and hash, node states, metrics, failures, active branches and visible knowledge. Check [parent eligibility](../../../src/forersi/workflows/task/default/agents/explorer/lineage.py#L74) and checkout availability. Distinguish mandatory inclusion from a fixed first parent. Score only choices that are free. Exclude states with missing evidence. Never fill gaps with later results.

#### Paired decisions

Prepare identical numbered evidence and seal the review key. Use a fresh tool-free GPT session per arm and state with identical role rules, fully rendered direction template apart from S01, evidence order, model version, reasoning settings, budget and response format. Remove external actions equally. A uses the baseline. B adds only the S01 text frozen at H1. Save and compare complete inputs before sending. Stop on truncation or cross-arm leakage. Score the initial choice only, since the Explorer can [switch parents](../../../src/forersi/workflows/task/default/agents/explorer/tools.py#L629) during development.

Ask both arms for the next mechanism, primary parent first in any parent list, evidence IDs and first discriminating check. When deferring a route, give a reason, revisit condition and alternative. If proposing no node, explain why no worthwhile alternative remains. Do not implement or run anything.

#### Blind review and stopping rules

Before collecting answers, define acceptable alternatives, constraints and supporting evidence. Randomize X/Y order and hide group markers and relationship formatting while retaining reasons. Evaluate residual cost and duplication, parent eligibility and required mechanisms, and whether deferral preserves independent routes. A justified decision to open no branch needs no parent. Allow supported new ideas. Give no credit for selecting a newer parent, preferring architecture or writing more.

Score once per case. A compliant choice beats a clear violation. Two infeasible choices remain inconclusive. Equivalent directions, primary parents and actions tie regardless of explanation length. Use the first check only to distinguish proposals. A win requires evidence of improvement on at least one applicable dimension with no regression elsewhere. Equally defensible choices tie. Missing evidence or trade-offs remain inconclusive.

- Stop immediately if a false dependency eliminates a viable route. Report every pair, including changed decisions, wins, losses, ties, inconclusive cases, erroneous exclusions, results where the primary parent was selectable, and differences in time and tokens between B and A.
- Consider H3 only if B wins at least once, has more wins than losses and stays within the agreed overhead. Stop on equivalent choices or no net advantage. Insufficient evidence leaves H2 inconclusive. This proposed rule guides one additional measurement, without establishing a general benefit.

For each pair record the state ID, type, cutoff, available parents, input hash, masked proposals, component and overall judgments, revealed groups, costs and erroneous exclusions.

### 3.4 H3 optional hardware check

If H2 warrants further work, take the first disagreement in frozen order with two feasible directions on identical parent code that still require measurement. Skip H3 for parent-only differences, confounding changes, insufficient budget or no eligible disagreement. Lock proposals and criteria before development.

Follow the [single-A100 task](../../../tasks/inference/sglang-single-a100.md) for engine, model, precision, input, seed and validity. Specify the expected primary metric and workload, regression limits on the remaining metrics and tolerances supported by comparable repeated measurements. Skip if noise cannot be estimated reliably.

Have GPT implement each proposal in an independent copy of the same parent, with only that proposal and the shared evidence. Apply equal time, token and review limits. Check fidelity and freeze code hashes. If either side exceeds limits, changes parent, fails to reproduce or adds unrelated changes, stop and record the reason without awarding a unilateral win.

Run candidates serially in random order, reusing a comparable parent measurement or adding one. Warm each candidate independently. Measure concurrency 16 then 1 on the same warm instance per candidate, flushing caches between conditions. Start only if the remaining allowance covers the pair. Stop at the confirmed budget. Check versions, trigger counts, correctness and request and output completeness. Truncated results are invalid.

Compare throughput, TTFT, ITL, interactivity and device time by workload against both candidates and the common parent. Award either candidate a win only if it improves the prespecified primary metric on the chosen workload beyond noise without material regression elsewhere. Ties fall within tolerance. All other outcomes, including unreliable measurements, remain inconclusive. Separate actual GPU use from hypothetical savings.

### 3.5 Keeping the design current

After a completed step, blocker or design change, update the current state, evidence and next action in the [handoff](HANDOFF.md) and its Chinese counterpart. Keep progress checkboxes in the Chinese design only. Record machine-specific changes in the untracked `HANDOFF.local.md`.

Revise behavior and criteria together before implementation. Reopen affected tasks when behavior changes and keep earlier evidence. Record date, step, version, evidence and outcome. The [revision log](design_zh.md#35-文档与实现同步) covers v0.1 through v0.11. Following the P00-05 archive check, v0.11 replaces historical replay with shared GPT exploration, paired choices from frozen states and optional measurements of newly implemented candidates. P00-07 completes preparation with only H1 conditions locked. P01 will reference the P00-07 documentation commit. Confirm H2 and H3 budgets after H1 passes. Isolation checks remain due at P03, S01 and T01. No implementation or trials have started.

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

Freeze code before measuring. Record the full `git rev-parse HEAD` for each arm. Assign an experiment ID to each frozen comparison and a new ID after code, prompt or input changes. Tag significant tested commits, for example `dep-h1-v0.1`. Reference those commits from a later report. Track dates, design version, steps, workflow directories, actual relative load paths, input and prompt hashes, shared run ID, cutoff and state hash, target and parent revisions, candidate hashes, GPT and target model settings, seed, workload, hardware, budget, metrics, costs and evidence. Keep transcripts, answer keys, credentials, machine paths, outputs and caches out of public commits. Verify each worktree’s loaded source.

### 5.4 Recovery and upstream contribution

Use `git worktree add --detach ../fore-rsi-baseline dep-baseline-v0.2` with an available destination to inspect the baseline. Start a new branch from a tag to resume development. Revert published changes with `git revert <commit>`. For a merge, confirm the research branch is the first parent before using `git revert -m 1 <merge>`. Preserve the reason and affected experiment IDs.

If results warrant a contribution, start from current `upstream/main`, select the validated changes, verify again and follow the [contribution guide](../../../CONTRIBUTING.md). Discuss public SDK, storage or role lifecycle changes with maintainers before proposing them.
