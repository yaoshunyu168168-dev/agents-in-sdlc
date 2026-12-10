---
title: "练习 2 - GitHub Copilot 云代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

Copilot 云代理可以异步执行代码更新和新增功能任务。完成后会生成供人类审阅的草稿 PR。

本课将探索：

- 自定义生成代码的环境。
- 确保操作安全。
- 明确限定任务范围的重要性。
- 将 Issue 分配给 Copilot。

## 场景

Tailspin Toys 希望处理技术债务，并让详情页显示相关游戏以便用户继续浏览。

## 为 Copilot 自定义环境

云代理使用 GitHub Actions 创建环境。仓库中的 `.github/workflows/copilot-setup-steps.yml`可在 Copilot 工作前安装 Node.js、项目依赖、Playwright 浏览器，并设置数据库。

在 **Actions**标签页可手动运行此工作流，以验证环境配置。

## 分配第一个 Issue

1. 在仓库的 **Issues**页面选择 **New issue**。
2. 标题设为 `Code lacks documentation`。
3. 描述设为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

4. 创建 Issue 后，在右侧选择 **Assign to Copilot**并确认。
5. 等待生成并审阅 PR；在 Copilot 工作时可从 **View session**查看实时会话。

> [!CAUTION]
> 如果工作流等待批准，请在审阅后批准运行。

## 分配相关游戏功能

创建标题为 `Show related games on the game details page`的 Issue，描述包括：

- 在 `src/lib/`添加数据访问辅助函数，返回同类别且排除当前游戏的其他游戏。
- 在游戏详情页显示 **Related games**。
- 处理没有相关游戏的情况。
- 为辅助函数添加单元测试。
- 创建 PR 前确保全部测试通过。

创建后将 Issue 分配给 Copilot。

## 总结和后续步骤

你已了解云代理可异步处理 Issue、创建环境、规划并执行任务。接下来，[创建并使用自定义代理][next-lesson]。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
