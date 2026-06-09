---
type: source
title: "Harness 101: Loop Engineering - 从 ReAct 到 Orchestration"
status: read
created: 2026-06-09
updated: 2026-06-09
source_url: https://bytetech.info/articles/7649191040682819610
author: "李昕"
published_at: 2026-06-09
rating: 5
tags: [loop-engineering, harness, dynamic-workflow, react, orchestration, agent]
derived_entities:
  - "[[tech/llm/concepts/loop-engineering]]"
  - "[[craft/practices/skill-vs-workflow-selection]]"
  - "[[qa/loop-engineering-summary]]"
---

# Harness 101: Loop Engineering - 从 ReAct 到 Orchestration

## 摘要

这篇文章认为，agent 工作正在从“写 prompt”转向“设计 loop”。早期 ReAct 范式让模型自己维护循环：reason、act、observe，再回到 reason。它足够灵活，但把流程稳定性压在模型运行时的 Instruction Following 上，导致稳定交付时难复盘、难审计、难重放。

Loop Engineering 把设计目标从“写好这一次 prompt”改成“设计那个会反复 prompt agent 的 loop”。Dynamic Workflow 是其中一种具体形态：先由旗舰模型生成一次 workflow script，之后由普通模型多次执行这个确定性结构。代码负责阶段顺序、分支、并行、重试边界和状态；LLM 调用负责需要判断力的子任务和验收。

## 为什么重要

这直接影响本 wiki 和后续 agent 工作流的维护方式。wiki skill 适合灵活、探索式维护；当某个 wiki 任务反复出现、阶段明确、验收标准稳定时，例如月度 lint、文章 ingest、仓库阅读管线，就可以考虑升级成 workflow script。

## 关键观点

- ReAct 把流程藏在模型运行时的推理循环里。
- Skill 是写给 LLM 读的自然语言指令，因此不同执行之间可能出现顺序漂移或漏步骤。
- Dynamic Workflow 把流程结构钉进代码，只在明确需要智能判断的位置调用 LLM。
- Loop Engineering 是更宏观的工程实践：设计能找活、派活、验收、记录状态并决定下一步的 loop。
- 一个成熟 workflow 通常包含 Trigger、Planner、State、Workers、Evaluator、Loop/Branch、Stop/Resume、Repeatability。
- loop 越自动，Human-in-the-loop 接口越重要。

## 边界和风险

- Workflow script 有前期成本，不适合替代一次性、探索性任务里的轻量对话或 skill。
- 如果 rubric 写得太松，LLM-as-a-Judge 会安静地放过错误。
- 文中的 DeerFlow 3.0 API 示例仍是计划形态，不应当作最终接口契约。

## Agent 推论

对这个 LLM-wiki 来说，吸收点不是立刻把所有操作脚本化。`/wiki ingest`、`/wiki query`、`/wiki save` 仍应先保持 skill 驱动；只有当某个流程反复发生、阶段稳定、有清晰质量门，并且需要可重放状态时，才升级为 workflow script。

## 派生实体

- [[tech/llm/concepts/loop-engineering]]
- [[craft/practices/skill-vs-workflow-selection]]
- [[qa/loop-engineering-summary]]

## 后续

- 当 wiki 页面数量足够多后，考虑实现确定性的 `/wiki lint` 脚本。
- 观察文章 ingest 是否会重复到值得升级为带明确质量门的 workflow。
- 与 [[tech/llm/concepts/llm-wiki]] 对照：两者都在把工作从运行时临场发挥前移到持久结构中。
