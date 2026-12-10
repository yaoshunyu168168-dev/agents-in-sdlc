---
title: "练习 5：迭代 Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理代理][previous-lesson] |
|:--|

## 审阅工作

你已使用 Copilot 完成文档、相关游戏功能和可访问性功能等任务。现在应审阅代码，并在必要时反馈改进。

## 安全约束

云代理异步运行时会受以下约束：

- Copilot 对仓库只有读取权限，只能向它使用的分支写入。
- 云代理在 GitHub Actions 中运行独立、临时环境。
- 运行 GitHub Actions 工作流前需要人工批准。
- 外部资源（包括 MCP服务器）的访问默认受限。

## 审阅生成的文档

1. 打开 Copilot 生成的文档 PR。
2. 在 **Files changed**中审阅更改。
3. 确信 TSDoc 注释、TypeScript约定和文件注释符合指令。
4. 如果工作流正在等待批准，请审阅后选择 **Approve and run workflows**。
5. 等待项目检查通过。

## 向 Copilot 请求更改

可在 PR 对话或代码行内评论中使用 `@copilot`请求更新，例如：

- 在每个代码文件顶部添加说明用途的注释。
- 为 TypeScript 和 Astro 文件添加 TSDoc 注释。
- 创建描述 Astro应用结构的 README。

提交评论后，Copilot会启动新会话更新 PR。审阅完成的新提交并继续迭代，直至满意，再将草稿 PR标记为可审阅并合并。

## 审阅相关游戏功能

1. 打开标题类似 **Show related games on the game details page**的 PR。
2. 在 **Files changed**中审阅数据访问辅助函数、详情页UI、无相关游戏处理和测试。
3. 如果工作流正在等待批准，请审阅后批准运行。
4. 可切换到 Copilot 创建的分支并手动测试：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

如需要，可使用 `@copilot`评论请求调整展示数量或补充文档注释。

## 审阅可访问性功能

审阅应同时包含高对比度和浅色模式：

- 切换 UI组件。
- 使用本地存储持久化用户偏好。
- 高对比度和浅色样式。
- ARIA 属性和键盘导航。
- 管理模式切换的 JavaScript/TypeScript代码。

批准工作流并在浏览器中手动测试时，可切换到 PR 分支并启动应用；确认切换可用且偏好在重新加载后仍然保留。

## 总结

你已完成云代理研讨会。你：

- 检查了仓库自定义指令及其对云代理输出的影响。
- 将 Issue 分配给 Copilot云代理并观察异步执行。
- 创建并使用可访问性自定义代理。
- 使用任务中心监控和引导进行中的会话。
- 审阅并迭代代理的拉取请求。

[previous-lesson]: ../4-managing-agents/
