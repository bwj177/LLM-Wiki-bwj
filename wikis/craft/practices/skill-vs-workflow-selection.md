---
type: practice
title: Skill 与 Workflow 的选择
confidence: emerging
created: 2026-06-09
updated: 2026-06-09
source: "[[sources/articles/loop-engineering-from-react-to-orchestration]]"
tags: [agent, skill, workflow, loop-engineering]
links:
  - "[[tech/llm/concepts/loop-engineering]]"
---

# Skill 与 Workflow 的选择

当任务还在探索、依赖上下文、流程仍会变化时，用 skill。当天任务反复出现、阶段稳定、有明确质量门，并且需要可重复执行时，用 workflow script。

## 适合 Skill 的情况

- 任务边界还模糊。
- 用户可能在中途重定向目标。
- 多种路径都合理。
- 流程本身还在被发现。
- 脚本化成本高于收益。

## 适合 Workflow 的情况

- 同类任务高频重复。
- 阶段顺序很重要。
- 漏一步代价较高。
- 有清晰验收标准。
- 需要日志、重放或 stop/resume。
- 流程结构固定后，可以让更便宜的模型执行。

## 本地规则

LLM-wiki 维护先保持 skill 形态，直到某个流程重复到值得代码化。第一个可能脚本化的候选是 `/wiki lint`，因为它的检查足够确定：frontmatter、链接、孤儿页面、缺失派生实体、过期待办、潜在凭证泄漏。

## 相关

- [[tech/llm/concepts/loop-engineering]]
- [[sources/articles/loop-engineering-from-react-to-orchestration]]
