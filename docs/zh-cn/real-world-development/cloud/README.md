---
slug: zh-cn/real-world-development/cloud
title: "GitHub Copilot 云代理"
description: "通过自定义指令、自定义代理和拉取请求审阅，异步完成 Tailspin Toys 工作流。"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot 云代理](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** 可以异步在云中运行 Copilot。你在 GitHub 上分配工作，云代理会在后台探索仓库、进行更改并创建拉取请求，让你继续处理其他事务。

在这些练习中，你将添加云代理遵循的自定义指令，然后分配 GitHub Issue并让代理实施工作。你将审阅并使用自定义代理塑造代理的实现方式，在代理仪表板中监控并引导会话，最后审阅拉取请求并迭代处理结果。

## 练习

| 练习 | 主题 | 说明 |
|----------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 创建仓库和 Codespace |
| [1. 自定义指令][ex1] | 上下文 | 添加云代理遵循的自定义指令 |
| [2. 云代理][ex2] | 异步代理 | 将 Issue 分配给 Copilot 云代理 |
| [3. 自定义代理][ex3] | 专用代理 | 审阅并使用自定义代理 |
| [4. 管理代理][ex4] | 监控 | 监控并引导代理会话 |
| [5. 迭代][ex5] | 审阅 | 审阅 PR、迭代 Copilot 的工作并选择后续步骤 |

## 先决条件

参加本研讨会前，请确保具备：

- [ ] 一个已启用 **Copilot Student、Pro、Pro+、Business 或 Enterprise**计划的 GitHub 账户
- [ ] 已为账户或组织启用 Copilot 云代理

> [!TIP]
> 没有付费计划？已验证学生可通过 [GitHub Education][callout-student-plan-education]免费使用 GitHub Copilot。**Copilot Student**计划包含本研讨会使用的代理、MCP、代码审查和 Copilot CLI功能，因此可以完整完成所有学习路径。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> 云代理适用于 **Copilot Student、Pro、Pro+、Business 和 Enterprise**，Copilot Free除外。如果使用 Copilot Business 或 Copilot Enterprise，管理员必须为组织启用它。

> [!NOTE]
> 本学习路径不涉及 MCP。如需探索 Copilot 与 MCP服务器配合使用，请参阅 [CLI 学习路径](../cli/)或 [VS Code 学习路径](../vscode/)。

## 开始

**[从练习 0：先决条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
