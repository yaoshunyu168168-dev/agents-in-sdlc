---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：代理模式 →][next-lesson]

上下文是使用生成式 AI 时的关键。[指令文件][instruction-files]用于提供代码生成所需的项目约定、编码指南和文档标准。

在本练习中，你将：

- 了解仓库级指令和路径限定指令如何影响 Copilot。
- 在现有指令下生成筛选所需的发布商辅助函数。
- 将新的仓库级标准添加到 `.github/copilot-instructions.md`。
- 重跑相同提示并观察生成代码采用新标准。
- 将指令和筛选基础工作提交到 `main`，供后续练习使用。

> [!CAUTION]
> 生成代码可能不会逐字遵循所有标准。Copilot具有概率性，本练习重点是观察更新指令后行为趋势，而不是要求完全一致的输出。

## 指令文件

Tailspin Toys 的开发准则包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代感。
- 应使用 TSDoc 注释记录代码。
- 每个文件顶部应添加说明文件用途的注释。

仓库级 `.github/copilot-instructions.md`适用于所有请求；`.github/instructions/*.instructions.md`可针对语言、文件类型或任务提供特定指导。

## 探索项目指令

1. 打开 `.github/copilot-instructions.md`，查看项目简介、**Agent notes**、**Code standards**、**Scripts**和**Repository Structure**。
2. 打开 `.github/instructions`并查看 Astro、Drizzle 数据层和测试等指令。
3. 打开 `.github/instructions/unit-tests.instructions.md`，查看顶部的 `applyTo` 字段。

## 创建分支

1. 在 Codespace 终端中运行：

   ```bash
   git checkout -b custom-instructions
   ```

## 在更新指令前使用 Copilot

1. 关闭不需要的编辑器标签页，并打开 `src/lib/publishers.ts`。
2. 在 Copilot Chat 中选择 **Agent**。
3. 发送：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

此时生成的辅助函数可能缺少 TSDoc 注释和文件级注释头。

## 添加仓库标准

在 `.github/copilot-instructions.md`的 **Code formatting requirements**下添加：

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

保存文件后，在 Copilot Chat 中选择 **New Chat**并重复相同提示。现在，生成的文件应包含文件级注释和 TSDoc 注释。

## 提交并合并指令更新

1. 查看更改：

   ```bash
   git status
   ```

2. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   git push -u origin custom-instructions
   ```

3. 在 GitHub 上创建并合并拉取请求，将更改合并到 `main`。

## 总结和后续步骤

你已探索仓库指令如何影响 Copilot，并观察新标准如何改变建议。接下来，将这些指令应用于[代理模式][next-lesson]中的跨文件功能实施。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
