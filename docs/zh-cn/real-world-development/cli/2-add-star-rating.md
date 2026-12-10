---
title: "第 2 课 - 添加星级评分：快速完成的小改动"
description: "使用 Copilot CLI 修改游戏卡片，在转发的浏览器中审阅，并将首个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

安装 Copilot CLI 并进行一次对话后，现在可以开始对项目进行第一次修改了。我们将保持改动小而聚焦：游戏数据已有星级评分，但首页的游戏卡片尚未显示它。你将请代理展示评分、审阅改动，并合并第一个拉取请求。

在本课中，你将：

- 在功能分支上启动专注的 Copilot 对话。
- 请代理对项目进行小幅修改。
- 使用 `/diff` 审阅改动。
- 运行应用，在转发的浏览器中确认结果。
- 打开并合并你的第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都可能有星级评分，详情页已经显示该评分；但首页游戏卡片目前只显示标题、类别、发行商和描述。本课将请代理在每张卡片上显示已有评分——这是一次独立且适合首次会话的小改动。

## 对话结构

**对话**是你与 Copilot CLI 处理任务的地方。与 Copilot 应用不同，普通 CLI 对话使用终端当前检出的仓库和 Git 分支，不会创建专用 worktree。保存的对话可以让你稍后继续讨论，而文件和分支仍保留在磁盘上的普通 Git 状态中。

对话中主要包含：你的提示和代理的回复、代理探索及编辑文件时产生的工具活动，以及可使用 `/diff`检查的更改。

## 启动对话并请求更改

1. 返回你的 Codespace。
2. 如果终端尚未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 使用以下命令启动 Copilot：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new` 并按 <kbd>Enter</kbd>，确保启动新会话。
5. 使用以下提示请求更改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目、找到用于显示游戏详情的文件并创建必要代码。至此，你已通过 Copilot CLI 添加一个新功能！

## 审阅差异

所有由 AI 生成的更改都应在合并前审阅，即使是小改动。现在在 Copilot CLI 中探索这些更改。

1. 输入 `/diff` 并检查每个更改的文件。
2. 确信评分存在时卡片会显示数字评分，而 `starRating` 为 `null` 时会显示 `No rating yet`。
3. 确信测试覆盖这两种状态。
4. 审阅 Copilot 执行检查的结果，并请它修复任何失败项。
5. 审阅完成后，按 <kbd>Esc</kbd> 退出差异界面。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 具有概率性，因此你的具体代码可能有所不同。应审阅行为，而不是期待某个固定实现。

## 检查更改

不要只阅读代码而不验证。请 Copilot 启动网站，以便在 Codespaces 转发的浏览器中检查更新后的用户界面（UI）。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 报告端口 `4321` 可用时，选择 **在浏览器中打开**。
3. 确信游戏卡片显示满分为五的评分。
4. 返回 Copilot，并请它停止已启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 打开并合并第一个拉取请求

现在功能已创建，是时候创建拉取请求（PR）并合并新代码了。

1. 请默认代理提交更改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI 会在创建 PR 时推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux）并选择 Copilot CLI 显示的 URL，以打开 PR。
4. 审阅更改的文件和检查结果。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace，并使用 `/exit`退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结和后续步骤

恭喜！你已使用 GitHub Copilot CLI 完成第一次更改：

- 在功能分支上启动了专注的 Copilot 对话。
- 指示代理修改游戏卡片。
- 使用 `/diff` 审阅更改。
- 在转发的浏览器中确认星级评分。
- 打开并合并了第一个拉取请求。

接下来，请[从筛选问题出发，使用 Plan 和 Autopilot 模式][next-lesson]构建更大型功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
