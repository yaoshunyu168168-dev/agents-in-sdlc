---
title: "练习 4 - 自定义代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义代理？

[自定义代理][custom-agents-concept]允许你创建面向特定任务或领域的专用 AI助手。代理通过 `.github/agents`中的 Markdown 文件定义，可提供专注指令、最佳实践和领域知识。

自定义代理与[代理技能][agent-skills-concept]互补：自定义代理是执行工作的 worker，技能是可调用的工具。

> [!NOTE]
> 没有唯一“正确”的代理编写方式；应根据环境测试并迭代。

## 场景

Tailspin Toys 希望提高可访问性。设计团队希望添加可切换的高对比度模式，以改善部分用户的阅读体验。本练习将使用已提供的可访问性代理实现该功能。

在本练习中，你将：

- 审阅现有可访问性自定义代理。
- 在 Copilot Chat 中使用该代理实施高对比度模式。

## 审阅可访问性代理

1. 在 Codespace 中创建一个与 `main`分离的新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. 打开 `.github/agents/accessibility.md`。
3. 检查 YAML frontmatter中的 `name`和 `description`字段。
4. 审阅代理的核心职责、可访问性最佳实践、代码示例及常见陷阱。

## 使用自定义代理

1. 在 Copilot Chat 中选择 **Agent**。
2. 打开代理下拉列表。
3. 选择 **Accessibility agent**。
4. 发送：

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. 代理会探索代码库并提出更改。审阅过程中出现的内联差异。

> [!NOTE]
> 代理可能需要几分钟，并会编辑 Astro组件、CSS及相关测试。

## 总结和后续步骤

你已了解自定义代理如何将团队专业知识和标准固化为可复用的助手，并学习了如何在 Copilot Chat 中使用代理。接下来，[监控并引导代理工作][next-lesson]。

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
