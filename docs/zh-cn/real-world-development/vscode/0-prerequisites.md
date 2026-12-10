---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 VS Code 练习前，需要准备环境。你将创建 Tailspin Toys 仓库的副本、启动 [codespace][codespaces]，并确认编辑器中的 GitHub Copilot Chat 已可使用。

## 设置实验仓库

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在仓库页面选择 **Use this template**，然后选择 **Create a new repository**。

   ![Use this template button](../../../_images/ex0-use-template.png)

3. 如果是由 GitHub 或 Microsoft 在活动中带领，可遵循导师说明；否则可在能够访问 GitHub Copilot 的组织中创建仓库。

   ![Input the repository template settings](../../../_images/ex0-repository-settings.png)

4. 记录你创建的仓库路径（**organization-or-user-name/repository-name**），后续练习会用到。

> [!NOTE]
> **待办事项已准备就绪**
>
> 从模板创建仓库时，GitHub Issues 徽标会自动创建。研讨会全程使用这些 Issue，无需自行创建。

## 创建 codespace

[GitHub Codespaces][codespaces]是基于云的开发环境，可在浏览器中编写、运行和调试代码。

1. 打开新建的仓库。
2. 选择绿色的 **Code** 按钮。
3. 选择 **Codespaces** 标签页，再选择 **+** 创建新的 Codespace。

   ![Create a new codespace](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> 后续练习会返回此 codespace；暂时请让浏览器标签页保持打开。

> [!NOTE]
> 本研讨会可在 codespace 或本地[开发容器][dev-containers]中运行。两者都包含所需先决条件。如果使用本地环境，请克隆仓库，在 VS Code 中打开并在提示出现时选择 **Reopen in Container**。

## 使用 GitHub Copilot Chat 和代理模式

GitHub Codespace 通常已安装 GitHub Copilot Chat 扩展。

> [!TIP]
> 如果尚未安装，请在 [Visual Studio Code Marketplace][copilot-chat-extension]安装扩展。也可打开扩展视图，搜索 **GitHub Copilot Chat**并选择 **Install**。

1. 返回 codespace。
2. 如果编辑器右侧未显示 Copilot Chat，请选择顶部的 **Copilot Chat**图标。
3. 在 Copilot Chat 窗口输入 `Hello world`并按回车。
4. 未认证时请按照提示登录 GitHub。
5. 认证后应看到 Copilot Chat 窗口。

## 总结

恭喜，你已创建实验仓库副本并开始创建 codespace，后续编写代码时会使用它。

## 下一步

继续[练习 1 - 自定义指令][next-lesson]，让 Copilot 了解项目约定。

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
