---
title: "第 10 课 - 总结与后续步骤"
description: "复盘 Copilot CLI 工作流、两个拉取请求、可复用自定义项及其他资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已在持续的 Tailspin Toys 工作流中使用 GitHub Copilot CLI：

- 准备 Codespace、安装 Copilot CLI、探索项目并找到预置筛选 Issue。
- 添加星级评分，在转发浏览器中审阅，并手动合并第一个拉取请求。
- 从筛选 Issue 开始，在 Plan 模式中确定方案，在 Autopilot 模式中构建，并在交互模式中审阅。
- 使用自定义指令引导代理，自定义 `quality-checks`技能并运行单元测试、lint 和类型检查。
- 添加 Playwright MCP服务器，并使用它在真实浏览器中探索筛选功能。
- 创建并选择 QA 自定义代理，以评估需求、覆盖率、技能结果和浏览器证据。
- 审阅完整筛选更改，并授权 Agent Merge处理筛选 PR。
- 探索用于上下文、模型、共享和可选云代理委派的斜杠命令。

## 最佳实践

Copilot 的上下文和工具会塑造其工作。此研讨会中，你更新了指令、自定义了技能、创建了 QA 配置并配置了 MCP服务器。请在各个对话中复用这些自定义项，并根据团队需求调整。

指令用于设定标准，技能用于描述可重复任务，自定义代理用于定义专业角色，MCP服务器用于连接外部工具。

## 后续步骤

持续使用工具是提升熟练度的最佳方式。可将其用于生产代码、个人项目或你一直想构建的小应用，并与团队分享经验。

如果要在终端中继续扩展 Tailspin Toys，可继续探索可选的 [Foundry Backer Concierge 系列][foundry]。要比较其他环境，请查看 [VS Code 研讨会][vscode]、[GitHub Copilot 应用研讨会][app]或 [Copilot 云代理研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
