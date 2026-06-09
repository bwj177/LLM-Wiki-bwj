---
type: concept
title: Loop Engineering
status: active
created: 2026-06-09
updated: 2026-06-09
source: "[[sources/articles/loop-engineering-from-react-to-orchestration]]"
tags: [loop-engineering, agent, orchestration, workflow, harness]
links:
  - "[[craft/practices/skill-vs-workflow-selection]]"
  - "[[tech/llm/concepts/llm-wiki]]"
---

# Loop Engineering

Loop Engineering 是一种围绕 agent 工作循环做设计的工程实践。它关注的不是手写每一次 prompt，而是构造一个能持续 prompt、派发、验收、记录并推进 agent 工作的 loop。

## 核心转移

- ReAct：模型在运行时通过 reason、act、observe 自己维护循环。
- Skill：模型读取自然语言说明，并在运行时选择执行路径。
- Workflow：代码拥有流程结构，LLM 只在明确需要智能判断的位置被调用。

文章里的核心分野是：Skill 把结构交给模型；Workflow 把结构写进代码。

## 为什么出现

单次 ReAct 很适合探索，但反复交付时会出现漂移：

- 步骤可能被跳过
- 顺序可能变化
- 执行路径难审计
- 重放能力弱
- 全程都依赖强 Instruction Following

Workflow 式 orchestration 把路径固定在代码里，让非确定性集中到 `agent()`、`assert()` 这类显式调用点。

## Workflow 部件

一个成熟 loop 通常包含：

- Trigger：什么触发 loop
- Planner：如何拆解任务
- State：哪些状态能脱离单次对话长期存在
- Workers：执行子任务的 agent 调用
- Evaluator：rubric、检查器或 LLM-as-a-Judge
- Loop/Branch：哪里会循环或分支
- Stop/Resume：长任务如何暂停和续跑
- Repeatability：运行结果如何重放和对比

## 对本 wiki 的意义

当前 wiki 仍使用 skill 形态维护，因为结构还在演进。等某个任务重复足够多、质量门稳定后，例如月度 lint 或文章 ingest，就可以升级成 workflow script。

## 相关

- [[sources/articles/loop-engineering-from-react-to-orchestration]]
- [[craft/practices/skill-vs-workflow-selection]]
- [[tech/llm/concepts/llm-wiki]]
