---
title: "练习 3 - 自定义代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义代理？

[自定义代理][custom-agents-concept]是面向特定任务或领域的专用 AI助手。代理在 `.github/agents`中通过 Markdown 文件定义，包含名称、描述、指令和域知识。

本课将：

- 了解自定义代理的定义方式。
- 将任务分配给自定义代理。

## 场景

Tailspin Toys 希望确保所有用户都能访问平台。设计团队要求添加可切换的高对比度模式。

## 审阅可访问性代理

1. 在 Codespace 中打开 `.github/agents/accessibility.md`。
2. 查看 YAML frontmatter中的 `name`和 `description`字段。
3. 审阅核心职责、可访问性最佳实践、代码示例及常见陷阱。

> [!CAUTION]
> 自定义代理的 frontmatter必须包含 `name`和 `description`。

## 创建并分配 Issue

1. 在仓库中选择 **Issues**，再选择 **New issue**。
2. 标题设为 `Add high contrast mode to website`。
3. 描述设为：

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

4. 创建 Issue。
5. 在右侧选择 **Assign to Copilot**并选择 **Accessibility agent**。
6. 选择 **Assign**；Copilot将开始后台工作。

## 总结和后续步骤

你已了解可用自定义代理将团队专业知识固化为可复用角色，并将 Issue 分配给可访问性代理。接下来，[在任务中心监控并引导代理会话][next-lesson]。

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
