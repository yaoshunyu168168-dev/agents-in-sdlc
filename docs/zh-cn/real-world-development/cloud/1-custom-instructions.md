---
title: "练习 1 - 自定义指令（云代理）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云代理 →][next-lesson]

[指令文件][instruction-files]让 Copilot 了解不仅要做什么，还要如何完成任务。

在本练习中，你将：

- 了解仓库级和路径限定指令如何影响 Copilot。
- 将新的仓库级标准添加到 `.github/copilot-instructions.md`。

> [!NOTE]
> 与 VS Code 和 CLI 不同，这里不会执行前后对比提示；云代理异步处理 GitHub Issue。稍后审阅代理生成的拉取请求时，可看到指令的影响。

## 自定义指令

Tailspin Toys 的开发准则包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代感。
- 应使用 TSDoc 注释记录代码。
- 每个文件顶部应说明用途的注释。

仓库级 `.github/copilot-instructions.md`适用于仓库中的大多数请求；`.github/instructions/*.instructions.md`可面向特定语言、文件类型或任务。

## 添加仓库标准

在 `.github/copilot-instructions.md`的 **Code formatting requirements**下添加：

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

## 提交、推送并合并指令更新

1. 创建分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   git push -u origin custom-instructions-cloud
   ```

3. 在 GitHub 上从 `custom-instructions-cloud`创建并合并拉取请求到 `main`。之后，云代理会读取这些指令。

## 总结和后续步骤

你已探索指令文件并添加新的仓库级标准。接下来，[将第一个 Issue 分配给 Copilot 云代理][next-lesson]。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
