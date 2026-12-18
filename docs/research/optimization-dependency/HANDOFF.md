<!--
SPDX-License-Identifier: Apache-2.0
SPDX-FileCopyrightText: Copyright contributors to the ForeRSI project
-->

# ForeRSI dependency pilot handoff

English | [简体中文](HANDOFF_zh.md) · [Design](design.md) · [Single progress checklist](design_zh.md#31-执行清单)

## Current state

As of 2026-12-18, P00-07 completes the [v0.11 preparation review](design.md#31-checklist). Only H1 conditions are locked. No worktrees have been created and isolation remains unverified. S01 is unimplemented and H1–H3 have not run. There is no measured improvement to report.

| Item | Current value |
|---|---|
| Branch | `research/optimization-dependency` on the public fork `origin`. The original repository is `upstream`. |
| Pilot baseline | `dep-baseline-v0.2` → `e0547a4`. Keep `dep-baseline-v0.1` for historical reference. |
| Next step | H1 has not started. At P01 reference the P00-07 documentation commit and verify GPT access, quota, billing, effective settings and usage reporting. |
| P00-06 confirmed | [H1](design.md#3-pilot-plan) uses `codex` · `gpt-5.4` · `medium`, 128K context and 80% auto-compaction. Allow 2 hours, review at 50,000 tokens and cap at 80,000. No target GPU. Require 6/7 including C3, C6 and C7, no fabrications and no speculative exclusions. |
| P00-06 pending | After H1 passes, confirm H2 and H3 team size, budgets, complete state capture and evidence for measurement noise. Shared A100 memory, environment and availability remain unverified. |
| P00-05 | All 39 requests matched to completed selection steps were truncated. Parent eligibility and alternatives could not be established reliably. No cases were selected or original answers inspected. H2 drops historical replay. Keep the archive for background only. |
| Preparation and isolation | Installation, CLI and workflow entries verified. The approved [isolation plan](design.md#26-ab-isolation-and-verification) shares dependencies across separate worktrees and processes. Check sources at P03 and run A → B → A checks at S01 and T01. |
| Baseline review | The [baseline](design.md#27-baseline-and-s01) already coordinates peers, selects parents, suggests merges and assesses queued work independently. Whether explicit relationships improve initial choices remains open. |

## Start a new session

1. Read [AGENTS.md](../../../AGENTS.md), the [rationale](design.md#1-design-rationale), [pilot scope](design.md#25-implementation) and [checklist](design_zh.md#31-执行清单). Look for an optional `HANDOFF.local.md` alongside this file for machine-specific notes.
2. From the repository root, inspect `git status -sb`, `git log -1 --oneline`, `git rev-parse "dep-baseline-v0.2^{commit}"` and `git diff --name-status dep-baseline-v0.2 HEAD`. The research branch includes later documentation commits, so its tip may differ from the baseline.
3. Reconcile the checkout with the checklist and evidence. Summarize the goal, stopping point, discrepancies and next action. For a handoff-only request, stop after this review. This note grants no permission to install packages, run trials, push changes or open upstream PRs.

## Decisions to preserve

The goal is to reduce rework and low-value measurements under a limited budget. Ask which decisions a change could affect. Keep early parameter probes when they help decide whether a mechanism is viable. Avoid a rigid architecture-first sequence.

The pilot evaluates the Explorer before implementation. A uses the pinned baseline. B adds only S01 to `direction_strategy` in [select_direction.j2](../../../src/forersi/workflows/task/inference/prompts/explorer/select_direction.j2). Both inherit the same [task-default template](../../../src/forersi/workflows/task/default/prompts/explorer/select_direction.j2). The primary parent is `parent_exploration_ids[0]`. Measure incremental value over existing deduplication, parent selection and candidate assessment.

- H1 checks recognition and correction offline. After it passes and the remaining conditions are confirmed, GPT runs unmodified ForeRSI once on a single GPU to measure the baseline and a few candidates. Verify complete input capture first and freeze qualifying states before either arm answers. Count this shared cost once.
- H2 uses separate tool-free sessions on the same frozen state. Blindly score initial directions, primary parents and actions. The Explorer can [switch parents](../../../src/forersi/workflows/task/default/agents/explorer/tools.py#L629) later. Stop if no state qualifies, evidence is insufficient or there is no net advantage. Pause immediately on erroneous exclusion due to a false relationship.
- H3 proceeds only under the [continuation criteria](design.md#33-h2-paired-choices-from-a-shared-state). Take the first eligible direction disagreement on the same parent, implement and review both under equal limits and measure serially. Local results cannot establish workflow-wide gains. Defer S02–S04.

## Keep the handoff current

Keep acceptance criteria and checkboxes in the design. This page summarizes the current state without duplicating the checklist. At each completed step, blocker, changed assumption or end of a work cycle, update the following together.

1. Check off only executed steps with evidence. Record pass, fail or inconclusive separately. Revise rules and acceptance criteria before implementing and reviewing a change.
2. Refresh the date, stage, recent evidence, open questions and next action in both handoffs. Cite actual tested commits. Use Git to find the current documentation revision. Keep machine paths and raw evidence local.
3. Follow the [Git workflow](design.md#5-version-control-and-development). Commit routine documentation directly on the research branch. Review feature changes and related documentation together on a temporary branch. Preserve experiment tags. Decide separately on any upstream PR.

Summary format — date | stage and step | completed work and evidence | open questions | next action | GPU requirement
