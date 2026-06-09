---
type: qa
title: Loop Engineering 文章讲了什么
status: active
created: 2026-06-09
updated: 2026-06-09
source: "[[sources/articles/loop-engineering-from-react-to-orchestration]]"
tags: [loop-engineering, agent, workflow, skill]
links:
  - "[[tech/llm/concepts/loop-engineering]]"
  - "[[craft/practices/skill-vs-workflow-selection]]"
---

# Loop Engineering 文章讲了什么

## 结论

这篇文章讲的是：agent 工程的重点正在从“写 prompt / 写 skill”转向“设计 loop”。

早期 ReAct 范式里，模型自己在运行时做 `reason -> act -> observe` 的循环。这个方式灵活，但问题是流程都藏在模型脑子里：它这次先做 A，下次可能先做 B，也可能漏步骤。任务越复杂、越需要稳定交付，就越依赖模型的 Instruction Following，复盘、审计、重放都很弱。

文章提出的方向是 Loop Engineering：不要每次亲自 prompt agent，而是设计一个会反复 prompt agent 的 loop。这个 loop 负责找活、拆活、派给 agent、验收结果、记录状态，再决定下一步。

## Dynamic Workflow

Dynamic Workflow 是 Loop Engineering 的一种具体形态。核心思路是：先用强模型生成一段 workflow script，把流程结构写进代码；之后执行时，代码负责阶段顺序、并行、循环、分支、状态和重试边界，LLM 只在明确需要判断力的位置被调用，比如 `agent()` 做子任务，`assert()` 做验收。

## Skill 和 Workflow 的区别

- Skill：结构交给模型。适合探索性、边界模糊、需要灵活应变的任务。
- Workflow：结构交给代码。适合反复执行、阶段清晰、有验收标准、需要可重放和可审计的任务。

## 一个成熟 loop 的部件

一个成熟 workflow 通常包括 Trigger、Planner、State、Workers、Evaluator、Loop/Branch、Stop/Resume、Repeatability。

也就是说，一个 loop 不只是“自动跑”，还要有触发、规划、状态、执行者、验收、循环分支、暂停续跑和可重复性。

## 对本 wiki 的启发

当前继续用 `llm-wiki` skill 维护是合适的，因为结构还在演进；但如果某些动作变成高频稳定流程，比如 `/wiki lint`、固定格式的文章 ingest、仓库阅读总结，就可以把它们升级成 workflow 脚本。

升级后的收益是：流程由代码保证，模型只负责摘要、判断、提炼这些需要智能的部分。

## 边界

Workflow 不是万能的。一次性探索任务没必要脚本化；验收 rubric 写得太松，`assert()` 也会放过错误；loop 越自动，越需要保留人能看见进度、能中途介入的接口。

