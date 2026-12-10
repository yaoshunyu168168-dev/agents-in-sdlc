---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot 云代理练习前，需要准备环境。你将创建 Tailspin Toys 仓库副本，并启动可用于编辑指令和审阅云代理工作的 [codespace][codespaces]。

## 设置实验仓库

1. 在新浏览器窗口打开 [Tailspin Toys 模板][tailspin-template]。
2. 选择 **Use this template**，再选择 **Create a new repository**。

   ![Use this template button](../../../_images/ex0-use-template.png)

3. 活动由 GitHub 或 Microsoft 主持时，请遵循导师说明；否则在能够访问 GitHub Copilot 的组织中创建仓库。
4. 记录仓库路径（**organization-or-user-name/repository-name**）。

## 创建 codespace

[GitHub Codespaces][codespaces]是可在浏览器中编写、运行和调试代码的云开发环境。

1. 打开新建仓库。
2. 选择绿色的 **Code** 按钮。
3. 选择 **Codespaces**标签页，再选择 **+**创建新的 Codespace。

> [!CAUTION]
> 后续练习会返回此 codespace；暂时让标签页保持打开。

> [!NOTE]
> 本研讨会可在 codespace 或本地[开发容器][dev-containers]中运行。两者均包含所需先决条件。若本地运行，请克隆仓库，在 VS Code 中打开并在提示出现时选择 **Reopen in Container**。

## 总结

你已创建实验仓库副本并开始创建 codespace。接下来将添加云代理要遵循的自定义指令。

继续[练习 1 - 自定义指令][next-lesson]。

[codespaces]: https://github.com/features/codespaces
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
