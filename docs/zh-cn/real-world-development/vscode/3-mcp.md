---
title: "练习 3 - 使用 Playwright MCP服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：代理模式][previous-lesson] · [下一课：自定义代理 →][next-lesson]

你已使用代理模式构建筛选功能。打开拉取请求前，应在浏览器中确认功能确实可用。本课将连接 **Playwright MCP服务器**，让 Copilot 驱动真实浏览器测试功能，并发布分支。

## 什么是 MCP？

Model Context Protocol（MCP）是 Copilot 连接外部工具和服务的标准方式。MCP服务器代表可供代理访问的一组工具和资源。

常见服务器包括：

- **[GitHub MCP服务器][github-mcp-server]**：访问用于管理仓库、Issue 和拉取请求的 API。
- **[Playwright MCP服务器][playwright-mcp-server]**：提供浏览器自动化能力。

> [!CAUTION]
> 应像审查其他依赖项一样审查 MCP服务器：确认来源、验证发布者并考虑安全影响。

## 检查 MCP 配置

`.vscode/mcp.json`配置工作区可用的 MCP服务器。

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    }
  }
}
```

此仓库模板已配置远程 GitHub服务器，因此 Copilot 可读取待办 Issue。

## 添加 Playwright MCP服务器

在 `github`条目旁添加 `playwright`：

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

保存文件。在 `.vscode/mcp.json`中选择 **Start**启动服务器，并在询问是否信任服务器时审阅并确认。

## 测试筛选功能

应用运行在 `http://localhost:4321`时，向 Copilot发送：

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

审阅报告，并根据 Issue 验收标准确认功能。

## 发布分支并创建拉取请求

1. 在 **Source Control**中审阅更改并暂存。
2. 使用 Sparkle 按钮生成提交信息。
3. 选择 **Publish**推送分支。
4. 在 Copilot Chat 中选择 **New Chat**，并选择 **Agent**。
5. 请 Copilot查找筛选相关 Issue 并创建 PR：

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

现在可以审阅 PR，但暂时不要合并。

## 总结和后续步骤

你已了解 MCP、配置 Playwright MCP、测试筛选功能并发布分支。接下来，[创建自定义代理][next-lesson]，将可访问性审查等专注任务流程化。

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[github-mcp-server]: https://github.com/github/github-mcp-server
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
