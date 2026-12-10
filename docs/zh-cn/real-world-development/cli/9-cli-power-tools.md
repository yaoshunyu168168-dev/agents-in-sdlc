---
title: "第 9 课 - GitHub Copilot CLI 的斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话和可选云代理委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

与优秀的 CLI 工具一样，GitHub Copilot CLI 提供许多斜杠命令用于交互。这些命令可用于高级功能、后台信息和更多配置选项。

在本课中，你将：

- 使用 `/context` 和 `/compact`了解 Copilot 如何管理对话上下文。
- 使用 `/model`探索可用模型。
- 了解 `/share`如何导出或共享会话。
- 探索并行工作、worktree 和委派给云代理等可选命令。

## 探索上下文

处理大型或复杂任务时，对话可能接近模型的上下文窗口上限。Copilot CLI 会在需要时自动压缩对话，你也可使用斜杠命令自行检查或压缩。

1. 返回 Codespace，并在仓库根目录启动 Copilot CLI。
2. 输入 `/context`。
3. 查看模型、当前令牌用量，以及系统指令、工具、消息和可用空间的划分。
4. 输入 `/compact`压缩对话。
5. 再次输入 `/context`并比较结果。

> [!NOTE]
> 上下文窗口填满时，Copilot CLI 会自动压缩。切换无关任务时，可使用 `/clear`或 `/new`开启全新对话。

## 选择模型

1. 输入 `/model`。
2. 浏览可用模型及用量信息。
3. 保持当前模型、选择其他模型或按 <kbd>Esc</kbd>关闭列表。

## 共享会话

团队协作和分享经验能帮助大家改进 AI 工具使用方法。`/share`可将会话导出为 Markdown 或 HTML 文件、创建共享链接或发布 GitHub gist。

1. 输入 `/help`并查看已安装版本中的 `/share`选项。
2. 如果需要共享会话，选择适合需求的目标，例如使用 `/share file`导出本地 Markdown。
3. 在发送或发布前审阅导出内容；会话导出可能包含提示、回复和项目细节。

## 可选：扩展并行或委派

核心研讨会内容已完成。Copilot CLI 还可执行：

- `/fleet`：将独立子任务分配给子代理并行运行。
- `/worktree`：为独立任务创建隔离的 Git worktree。
- `/delegate`：将任务发送给异步工作的 Copilot 云代理，后者可能创建拉取请求。

这些命令是可选的，因为它们可能创建额外 worktree 或远程工作。尝试前请先启动范围明确的新任务，并通过常规工作流审阅结果。

## 总结和后续步骤

斜杠命令可用于配置 Copilot、共享会话并查看后台状态。在本课中，你：

- 使用 `/context`和 `/compact`探索上下文管理。
- 使用 `/model`探索可用模型。
- 了解了如何使用 `/share`导出或共享会话。
- 探索了可选的并行、worktree 和云代理委派。

接下来，[复盘所学并了解后续探索方向][next-lesson]。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 上下文管理][context-management]
- [关于 Copilot 云代理][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
