<!--
SPDX-License-Identifier: Apache-2.0
SPDX-FileCopyrightText: Copyright contributors to the ForeRSI project
-->

# ForeRSI dependency pilot handoff

English | [简体中文](HANDOFF_zh.md) · [Design](design.md) · [Single progress checklist](design_zh.md#31-执行清单)

## Current state

As of 2026-12-18, design v0.9 awaits review. The research branch and baseline exist. P0 has not started. S01 is unimplemented and H1–H3 have not run. There is no measured improvement to report.

| Item | Current value |
|---|---|
| Branch | `research/optimization-dependency` on the public fork `origin`. The original repository is `upstream`. |
| Pilot baseline | `dep-baseline-v0.2` → `e0547a4`. Keep `dep-baseline-v0.1` for historical reference. |
| Next step | P00-01. Check the Conda interpreter, installed metadata, import source and workflow entry points. |
| Known risk | At the last check the checkout declared 0.1.0 and the installed metadata reported 0.0.1. An editable import can resolve correctly while registrations remain stale. |
| Open decisions | Freeze model, settings, budget and criteria at P00-06. Check the availability of Explorer evidence at P04. |

## Start a new session

1. Read [AGENTS.md](../../../AGENTS.md), the [rationale](design.md#1-design-rationale), [pilot scope](design.md#25-implementation) and [checklist](design_zh.md#31-执行清单). Look for an optional `HANDOFF.local.md` alongside this file for machine-specific notes.
2. From the repository root, inspect `git status -sb`, `git log -1 --oneline`, `git rev-parse "dep-baseline-v0.2^{commit}"` and `git diff --name-status dep-baseline-v0.2 HEAD`. The research branch includes later documentation commits, so its tip may differ from the baseline.
3. Reconcile the checkout with the checklist and evidence. Summarize the goal, stopping point, discrepancies and next action. For a handoff-only request, stop after this review. This note grants no permission to install packages, run trials, push changes or open upstream PRs.

## Decisions to preserve

The goal is to reduce rework and low-value measurements under a limited budget. Ask which decisions a change could affect. Keep early parameter probes when they help decide whether a mechanism is viable. Avoid a rigid architecture-first sequence.

The pilot evaluates the Explorer before implementation. A uses the pinned baseline. B adds only S01 to `direction_strategy` in [select_direction.j2](../../../src/forersi/workflows/task/inference/prompts/explorer/select_direction.j2). Both inherit the same [task-default template](../../../src/forersi/workflows/task/default/prompts/explorer/select_direction.j2). The primary parent is `parent_exploration_ids[0]`. Measure incremental value over existing deduplication, parent selection and candidate assessment.

- H1 checks recognition and correction. If it passes, H2 uses the same frozen B to compare direction and primary parent under blind review. Both are offline text replays without inference services or target GPUs.
- Earlier plans evaluated the Experimenter queue. Those records cannot stand in for pre-proposal Explorer context. Defer S02–S04, scheduling, database changes and broader redesign.
- Consider H3 only after H2 passes and two implementations with a common parent can be reproduced. The proposed cap is 90 GPU minutes on one device. A local result cannot establish whole-workflow gains. Follow the [pilot plan](design.md#3-pilot-plan) when evidence is inconclusive.

## Keep the handoff current

Keep acceptance criteria and checkboxes in the design. This page summarizes the current state without duplicating the checklist. At each completed step, blocker, changed assumption or end of a work cycle, update the following together.

1. Check off only executed steps with evidence. Record pass, fail or inconclusive separately. Revise rules and acceptance criteria before implementing and reviewing a change.
2. Refresh the date, stage, recent evidence, open questions and next action in both handoffs. Cite actual tested commits. Use Git to find the current documentation revision. Keep machine paths and raw evidence local.
3. Follow the [Git workflow](design.md#5-version-control-and-development). Commit routine documentation directly on the research branch. Review feature changes and related documentation together on a temporary branch. Preserve experiment tags. Decide separately on any upstream PR.

Summary format — date | stage and step | completed work and evidence | open questions | next action | GPU requirement
