<!--
SPDX-License-Identifier: Apache-2.0
SPDX-FileCopyrightText: Copyright contributors to the ForeRSI project
-->

# ForeRSI 优化依赖研究 · 会话交接

[English](HANDOFF.md) | 简体中文 · [设计文档](design_zh.md) · [唯一执行清单](design_zh.md#31-执行清单)

## 当前停在哪里

更新于 2026-12-18。v0.9 设计评审有条件通过，意见已纳入 [v0.10 修订稿](design_zh.md#35-文档与实现同步)。本轮只更新文档。P0 尚未开始，S01 未实现，H1–H3 均未执行，没有性能收益结论。

| 接手信息 | 当前值 |
|---|---|
| 工作分支 | `research/optimization-dependency`，个人公开 Fork 为 `origin`，原项目为 `upstream` |
| 本轮源码基线 | `dep-baseline-v0.2` → `e0547a4`。旧标签 `dep-baseline-v0.1` 仅供回溯 |
| 下一步 | P00-01 核对 Conda 安装。先核实解释器、安装元数据、源码来源和工作流入口 |
| 已知风险 | 上次检查时源码为 0.1.0，安装元数据为 0.0.1。可编辑安装指向当前源码并不能证明入口已更新 |
| 尚待确认 | P00-05 预查 Explorer 历史材料，与 P04 共用检查时间。所有资源预算均为建议值，留待 P00-06 与模型、推理设置及判据一起确认。 |

## 新会话先做什么

1. 阅读仓库根目录的 [AGENTS.md](../../../AGENTS.md)，再读[设计想法](design_zh.md#1-设计想法)、[首轮实现](design_zh.md#25-工程实现)和[执行清单](design_zh.md#31-执行清单)。若同目录存在 `HANDOFF.local.md`，读取其中的本机路径及环境说明。
2. 在仓库根目录只读核对 `git status -sb`、`git log -1 --oneline`、`git rev-parse "dep-baseline-v0.2^{commit}"` 和 `git diff --name-status dep-baseline-v0.2 HEAD`。标签固定的是实验起点，研发分支包含后续文档提交，两个提交号无需相同。
3. 对照现场、清单和证据，复述当前目标、上次停点、差异及下一步。如果本轮只要求交接，读到这里就停。交接记录本身不授权安装、实验、推送或提交上游 PR。

## 必须保留的设计取舍

目标是在有限时间内减少重复开发和低价值验证。先问一项改动会影响哪些后续决定。允许提前做能判断底层路线是否成立的参数探测，避免把「先底层、后表层」设为统一的强制流程。

首轮只评估 Explorer 在写代码前的决策。A 使用固定基线，B 只在 [select_direction.j2](../../../src/forersi/workflows/task/inference/prompts/explorer/select_direction.j2) 的 `direction_strategy` 中增加 S01。两组继承相同的 [task-default 模板](../../../src/forersi/workflows/task/default/prompts/explorer/select_direction.j2)。主父节点是 `parent_exploration_ids[0]`。原版已有去重、父节点选择和候选评估能力，需验证新增关系信息带来的额外价值。

- H1 用冻结的 S01 原文检查关系和反例纠错。通过后，H2 盲评初选方向、主父节点和动作。开发中可[切换主父节点](../../../src/forersi/workflows/task/default/agents/explorer/tools.py#L629)，最终记录不能证明初选。等价决策判平，暂缓一条路线时保留可行的独立方向。两关均离线回放，不占用目标 GPU。
- 旧版曾比较 Experimenter 排队选单。该数据不能替代 Explorer 提案前的上下文。S02–S04 暂缓，不扩大到调度器、数据库或四模块重构。
- H3 可选。H2 通过后，仅在同一父版本已有两份符合提案、差异可归因的可复现实现时考虑上卡。局部结果不能证明整轮工作流更优。按[执行计划](design_zh.md#3-执行计划)判断是否停止。

## 交接如何保持同步

设计文档维护规则、验收条件和复选框。本页只维护当前停点与下一步，不复制第二份清单。每次完成步骤、发现阻塞、改变假设或结束一轮工作时，在同一次文档更新中同步以下内容。

1. 在设计清单中只勾选已执行且有证据的步骤。另记通过、未通过或未决。若修改规则，先修订设计和验收条件，再实施和复核。
2. 更新本页顶部及英文版的日期、阶段、最近证据、未决问题和下一步。已测代码引用实际受测提交，文档最新版通过 Git 查询。机器路径和原始材料只写入本地记录。
3. 遵循[版本管理规范](design_zh.md#5-版本管理与开发规范)。日常文档直接提交研发主分支，功能改动与相关文档在同一短期分支评审。保留实验标签。上游 PR 单独决定。

交接摘要格式　日期 ｜ 阶段与步骤 ｜ 已完成及证据 ｜ 未决问题 ｜ 下一步 ｜ 是否需要 GPU
