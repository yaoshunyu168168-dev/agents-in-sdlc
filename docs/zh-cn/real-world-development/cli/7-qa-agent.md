---
title: "第 7 课 - 创建并使用 QA 代理"
description: "创建结合 Issue 需求、quality-checks 技能和 Playwright MCP 的 QA 自定义代理。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks` 技能运行自动检查，并使用 Playwright MCP 在浏览器中观察筛选体验。现在将这些能力整合到具有明确 QA 流程的自定义代理中。

在本课中，你将：

- 了解自定义代理如何结合指令、技能和 MCP 工具。
- 创建并检查可复用的质量保证配置。
- 选择 QA 代理，并对照筛选 Issue 审阅其发现。

## 创建 QA 配置

在打开功能 PR 前，你将请 Copilot 创建可复用的 QA 配置。该配置会定义 QA 执行的检查及其边界。

1. 返回 Codespace，并确认筛选对话处于交互模式。
2. 请默认代理创建新自定义代理：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置

使用新代理前，请审阅配置，以确认 Copilot 已实现预期 QA 工作流和边界。

1. 输入 `/diff`并打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter；`description`是必需项，`name`为可选项，但包含它会提供清晰的显示名称。
3. 阅读配置指令，确认 QA 从需求开始、遵循仓库指令、运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确信 QA 会提供支持证据、更改实现代码前先询问，并且不会提交或打开拉取请求。
5. 如果配置缺少任何职责或边界，请在继续前请默认代理修订。

## 针对 Issue 运行 QA

创建配置后恢复筛选对话，再选择 QA，使其能使用 Issue 和已确定的计划决策。

1. 使用以下提示启用代理：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 刚创建代理时可能尚未显示在列表中，但它已经存在，可以使用上述命令激活。

2. 请 QA 代理审阅功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA 代理开始工作。
4. 阅读代理完成后生成的报告。

## 总结和后续步骤

你已向工作流添加可复用的专业角色，并审阅了其工作：

- 了解了自定义代理如何使用指令、技能和 MCP 工具。
- 创建并检查了可复用的质量保证配置。
- 选择 QA 代理并对照筛选 Issue 审阅其发现。

接下来，[将实现、指令、技能、QA 配置和测试整合到功能 PR 中][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义代理][create-agents]
- [自定义代理配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
