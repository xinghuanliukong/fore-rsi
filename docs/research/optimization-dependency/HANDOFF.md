<!--
SPDX-License-Identifier: Apache-2.0
SPDX-FileCopyrightText: Copyright contributors to the ForeRSI project
-->

# ForeRSI dependency pilot handoff

English | [简体中文](HANDOFF_zh.md) · [Design](design.md) · [Single progress checklist](design_zh.md#31-执行清单)

## Current state

As of 2026-12-18, the [v0.11 checklist](design.md#31-checklist) references P00-07 `1bfbaa9`. P00-06 (H1) includes the approved Option B. P01 passed V1–V3. P02 materials are sealed and verified. P03 passed the pre-edit checks. No S01 implementation or research runs yet.

| Item | Current value |
|---|---|
| Branch | `research/optimization-dependency` on the public fork `origin`. The original repository is `upstream`. |
| Pilot baseline | `dep-baseline-v0.2` → `e0547a4`. Keep `dep-baseline-v0.1` for historical reference. |
| P01 passed | V1 checked the account, usage reporting and baseline. V2 confirmed settings in three empty threads. V3 returned `OK` in 3.46 seconds with one request and a 121,600-token effective window. Usage was 8,205 input plus 5 output, or 8,210 tokens. No tool calls or attempts, retries, rerouting or compaction. Count V3 against H1 costs only. |
| Option B | Strict isolation and zero tool calls. V2 showed empty environment and instruction source lists and disabled MCP. Residual patch and clock descriptions may consume tokens and influence answers. Check each turn. Interrupt on any call or attempt, mark inconclusive and retain usage. |
| P02 sealed | `EXP-001/P02` outside the repository separates two development cases, seven tests and review material. Check the [manifest digest](design.md#31-checklist) before taking just the current input. Withhold the C6 follow-up until turn one ends. Keep keys out of implementation and answering sessions. |
| [P03 passed](design.md#26-ab-isolation-and-verification) | A is read-only and detached at `e0547a4`. B is at `981384b` on local branch `feat/h1-dependency-analysis`. Sources resolved correctly. Seven template hashes and synthetic renders for both workflows matched. See `EXP-001/P03/verification.json` outside the repository. |
| Next step | After approval, implement [S01](design.md#25-implementation) in a session with no exposure to the keys. Change only B’s `task-inference` direction selection template. Record final prompt hashes separately from the P02 manifest. |
| P00-06 confirmed | [H1](design.md#3-pilot-plan) uses `codex` CLI `0.173.0` · `gpt-6-sol` · `medium` · Standard with a configured 128,000-token window and 80% turn-end compaction. Use 2 hours and 120,000–150,000 tokens as estimates only. Review usage after both development cases and after each round. No target GPU. Require 6/7 including C3, C6 and C7, no fabrications and no speculative exclusions. |
| P00-06 pending | After H1 passes, confirm H2 and H3 team size, budgets, complete state capture and evidence for measurement noise. Shared A100 memory, environment and availability remain unverified. |
| P00-05 | All 39 requests matched to completed selection steps were truncated. Parent eligibility and alternatives could not be established reliably. No cases were selected or original answers inspected. H2 drops historical replay. Keep the archive for background only. |
| Preparation and isolation | Installation, CLI and workflow entries verified. The approved [isolation plan](design.md#26-ab-isolation-and-verification) shares dependencies across separate worktrees and processes. Exclude the editable checkout’s source path before import. Repeat A → B → A checks at both S01 and T01. |
| Baseline review | The [baseline](design.md#27-baseline-and-s01) already coordinates peers, selects parents, suggests merges and assesses queued work independently. Whether explicit relationships improve initial choices remains open. |

## Start a new session

1. Read [AGENTS.md](../../../AGENTS.md), the [rationale](design.md#1-design-rationale), [pilot scope](design.md#25-implementation) and [checklist](design_zh.md#31-执行清单). Look for an optional `HANDOFF.local.md` alongside this file for machine-specific notes.
2. From the repository root, inspect `git status -sb`, `git log -1 --oneline`, `git rev-parse "dep-baseline-v0.2^{commit}"` and `git diff --name-status dep-baseline-v0.2 HEAD`. The research branch includes later documentation commits, so its tip may differ from the baseline.
3. Reconcile the checkout with the checklist and evidence. Summarize the goal, stopping point, discrepancies and next action. For a handoff-only request, stop after this review. This note grants no permission to install packages, run trials, push changes or open upstream PRs.

## Decisions to preserve

The goal is to reduce rework and low-value measurements under a limited budget. Ask which decisions a change could affect. Keep early parameter probes when they help decide whether a mechanism is viable. Avoid a rigid architecture-first sequence.

The pilot evaluates the Explorer before implementation. A uses the pinned baseline. B adds only S01 to `direction_strategy` in [select_direction.j2](../../../src/forersi/workflows/task/inference/prompts/explorer/select_direction.j2). Both inherit the same [task-default template](../../../src/forersi/workflows/task/default/prompts/explorer/select_direction.j2). The primary parent is `parent_exploration_ids[0]`. Measure incremental value over existing deduplication, parent selection and candidate assessment.

- H1 checks recognition and correction offline. After it passes and the remaining conditions are confirmed, GPT runs unmodified ForeRSI once on a single GPU to measure the baseline and a few candidates. Verify complete input capture first and freeze qualifying states before either arm answers. Count this shared cost once.
- H2 uses separate sessions on the same frozen state under the zero-tool-call rule. Match isolation settings and residual capabilities across arms. Blindly score initial directions, primary parents and actions. The Explorer can [switch parents](../../../src/forersi/workflows/task/default/agents/explorer/tools.py#L629) later. Stop if no state qualifies, evidence is insufficient or there is no net advantage. Pause immediately on erroneous exclusion due to a false relationship.
- H3 proceeds only under the [continuation criteria](design.md#33-h2-paired-choices-from-a-shared-state). Take the first eligible direction disagreement on the same parent, implement and review both under equal limits and measure serially. Local results cannot establish workflow-wide gains. Defer S02–S04.

## Keep the handoff current

Keep acceptance criteria and checkboxes in the design. This page summarizes the current state without duplicating the checklist. At each completed step, blocker, changed assumption or end of a work cycle, update the following together.

1. Check off only executed steps with evidence. Record pass, fail or inconclusive separately. Revise rules and acceptance criteria before implementing and reviewing a change.
2. Refresh the date, stage, recent evidence, open questions and next action in both handoffs. Cite actual tested commits. Use Git to find the current documentation revision. Keep machine paths and raw evidence local.
3. Follow the [Git workflow](design.md#5-version-control-and-development). Commit routine documentation directly on the research branch. Review feature changes and related documentation together on a temporary branch. Preserve experiment tags. Decide separately on any upstream PR.

Summary format — date | stage and step | completed work and evidence | open questions | next action | GPU requirement
