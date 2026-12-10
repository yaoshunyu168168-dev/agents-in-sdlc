---
title: "第 8 课 - 创建并合并功能 PR"
description: "集中审阅筛选、指令、技能更新、QA 配置和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选实现、指令更新、技能更新、质量保证（QA）配置和测试现已保存在同一个分支上。现在可以集中审阅并打开拉取请求（PR）。星级评分 PR 由你亲自合并；本课将允许 **Agent Merge** 管理流程。

> [!NOTE]
> 通常应将功能、指令更新、技能更新和 QA 代理拆分到几个独立 PR。为简化研讨会，你已将完整筛选和质量工作保留在同一个对话和分支中，并全部纳入此 PR。

在本课中，你将：

- 了解 Agent Merge及其如何自动化合并生命周期。
- 检查完整功能更改及验证证据。
- 创建筛选 PR。
- 审阅并确认就绪后再启用 Agent Merge。

## 使用 Agent Merge 管理 PR

1. 返回 Codespace。
2. 输入 `/agent`打开代理对话框。
3. 从选项中选择 **Default**，然后按 <kbd>Enter</kbd>。
4. 使用 `/pr create`创建新 PR。
5. 使用 `/pr agentmerge`激活 Agent Merge。
6. Copilot 会监控 PR 上的持续集成流程；一切成功后执行合并。
7. 确信看到类似“PR #14 was squash-merged successfully.”的合并成功消息。

> [!IMPORTANT]
> Agent Merge不会绕过必需审批、分支保护、合并队列、仓库设置或权限。如被阻止，请阅读报告原因，并在仓库允许时手动完成合并。

## 总结和后续步骤

你已自动化代码生成、测试验证和拉取请求流程中的多个环节：

- 了解 Agent Merge 如何自动化合并生命周期。
- 检查完整功能更改与验证证据。
- 创建筛选 PR。
- 审阅后启用 Agent Merge并确认 PR 已合并。

接下来，[探索更多实用的 Copilot CLI 斜杠命令][next-lesson]，包括上下文、模型、会话共享和可选的云代理委派。

## 资源

- [使用 Copilot CLI 管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
