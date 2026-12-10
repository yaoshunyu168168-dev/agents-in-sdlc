---
title: "第 6 课 - 使用 Playwright MCP 验证功能"
description: "在 Copilot CLI 中检查或配置 Playwright MCP，并使用它在浏览器中探索筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

编写代码只是工作的一个方面，还需要处理数据、外部服务以及让 Copilot 获得更多自动化能力。MCP（Model Context Protocol）服务器可以让 Copilot 使用 CLI 内置功能之外的工具与服务。

在本课中，你将：

- 了解 Model Context Protocol（MCP）以及 Copilot CLI 如何使用它。
- 在尚未配置时添加 Playwright MCP 服务器。
- 请代理驱动浏览器并探索筛选功能。

## 场景

自动化测试固然重要，但验证 UI 更新需要真正与界面交互。你希望让 Copilot 以用户的方式使用网站，以提升更改的可信度。

## 添加 Playwright MCP 服务器

如果尚未配置 Playwright MCP，请添加它。

> [!NOTE]
> 如果 Copilot CLI 已配置 Playwright MCP，请跳过以下设置并继续下一节。

1. 返回 Codespace。
2. 在 Copilot CLI 中输入 `/mcp add`打开添加 MCP 服务器对话框。
3. 名称输入 `playwright`，然后按 <kbd>Tab</kbd>。
4. 按 <kbd>Enter</kbd>确认服务器类型为 **STDIO**，再按 <kbd>Tab</kbd>。
5. 在 **Command** 对话框中粘贴：

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. 按 <kbd>Control</kbd>+<kbd>S</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）保存。
7. 按 <kbd>Esc</kbd>退出 MCP 对话框。

## 请 Copilot 使用 Playwright 探索功能

之前已手动确认功能。现在使用 Copilot 中的 Playwright MCP 完成相同验证！

1. 使用以下提示要求 Copilot 使用 Playwright MCP：

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Copilot 通常会自行发现 MCP 工具；但主动指出应使用的工具仍可提高一致性并节省交互成本。

2. 观察 Copilot 列出在浏览器中执行的步骤。
3. 阅读报告并确认所有行为符合预期。

Copilot 将启动服务器、使用 Playwright 与网站交互、停止服务器并提供报告。

## 总结和后续步骤

恭喜，你已使用 Playwright MCP 在真实浏览器中探索筛选功能。接下来，[创建 QA 自定义代理][next-lesson]，将技能和浏览器工具整合到专业角色中。

## 资源

- [什么是 MCP，为什么受到关注？][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [向 Copilot CLI 添加 MCP 服务器][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
