---
title: "练习 4 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

云代理异步自主运行，但监控任务仍然重要。GitHub.com上的 [Copilot agents page][agents-page]可集中查看所有代理任务及其拉取请求。

在本课中，你将：

- 使用任务中心监控云代理任务。
- 引导进行中的会话以增加功能。

## 查看云代理任务

1. 打开 [Copilot agents page](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务，例如文档更新、游戏 API生成或高对比度模式。
3. 选择一个任务以查看已执行步骤。
4. 使用右侧 PR面板查看拉取请求和文件更改。

## 引导云代理

设计团队希望在高对比度模式之外再添加浅色模式。

1. 选择表示高对比度功能的会话。
2. 等待它完成环境设置并开始工作。
3. 在 **Steer active session while Copilot is working**对话框中发送：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

4. 按 <kbd>Enter</kbd>发送；Copilot 会在现有流程中纳入此请求。

## 总结和后续步骤

你已了解如何使用任务中心监控任务、审阅会话和在任务进行中重定方向。接下来，[迭代审阅 Copilot 创建的拉取请求][next-lesson]。

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
