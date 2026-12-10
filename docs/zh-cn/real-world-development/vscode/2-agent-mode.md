---
title: "练习 2 - 使用 Copilot 代理模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是简单更新，也可能涉及多个文件、测试和调试。Copilot 代理模式可以更自主地探索项目、修改相关文件、运行任务并修复发现的问题。

> [!NOTE]
> 代理模式和云代理面向不同体验。代理模式在 IDE 中运行并提供快速反馈；云代理异步工作，并通过 Issue 和拉取请求与团队协作。

在本练习中，你将了解：

- Copilot 代理模式如何探索项目并协调多文件更改。
- GitHub Copilot 代理模式如何跨 UI 和数据层实现新功能。
- 如何在合并前审阅代理生成的更改和测试。

## 场景

随着游戏数量增加，用户需要按类别和发行商筛选。上一练习已添加发布商辅助函数，现在将完成数据层、UI 和测试。

## 启动网站并探索

1. 返回 Codespace，并确认位于 `main`。
2. 打开终端并创建分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

3. 启动网站：

   ```bash
   npm run dev
   ```

4. 按终端中的地址打开网站。在 Codespace 中，本地地址会转发到类似 `https://<codespace-name>-4321.app.github.dev/`的私有 URL。

## 使用 Copilot 查看待办事项

1. 在 Copilot Chat 中选择 **Agent**。
2. 选择可用模型列表中的 **Claude Sonnet 4.5**。
3. 向 Copilot发送：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 审阅生成的 Issue 列表及优先级建议。

## 实施筛选功能

筛选功能需要更新：

- `src/lib/`中的筛选数据逻辑。
- 筛选行为测试。
- 游戏列表页面的筛选 UI。

1. 在 Copilot Chat 中选择 **New Chat**或继续当前对话。
2. 选择 **Add Context**、**Instructions**和 `ui`指令文件。
3. 确信选择 **Agent**。
4. 发送：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

5. 观察 Copilot定位文件、修改代码并运行测试。
6. 根据提示运行测试，并审阅生成的代码。
7. 在浏览器中确认筛选功能。
8. 检查结果符合预期后，在 Copilot Chat 中选择 **Keep**。

> [!CAUTION]
> 务必审阅 AI 工具生成的代码。

## 总结和后续步骤

恭喜，你已使用 Copilot 代理模式为网站添加新能力。接下来，[使用 Playwright MCP服务器测试功能][next-lesson]并打开拉取请求。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
