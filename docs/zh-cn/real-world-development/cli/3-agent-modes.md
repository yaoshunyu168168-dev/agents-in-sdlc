---
title: "第 3 课 - 代理模式：Plan 和 Autopilot"
description: "使用 Plan 达成方案共识，使用 Autopilot 根据 Issue 构建筛选功能，并使用交互模式审阅结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们已经添加了一个小功能，但较大的更改需要更完善的流程。GitHub Copilot CLI 可以融入组织现有的工作流，帮助我们构建正确的内容。本课开始将 Issue 转化为新功能，并先使用 Plan 模式解决方案细节，再用 Autopilot 有边界地实现。

> [!NOTE]
> 在整个功能工作流中，你将继续使用同一个对话和分支。通常应为不同文件类型使用不同分支或 PR，但这里为聚焦核心概念采用了简化流程。

在本课中，你将：

- 从 GitHub Issue 启动新的 Copilot 对话。
- 在 Plan 模式中明确需求。
- 使用 Autopilot 模式实现新功能。
- 审阅代码。
- 在转发的浏览器中手动验证功能。

## 场景

Tailspin Toys 的目录不断增长，访客需要按类别和发行商筛选游戏。待办 Issue 描述了功能，但类别组合等细节需要在编码前达成一致。你将先用 Plan 模式确定方案，再用 Autopilot 实施。

## 对话模式

**对话模式**控制代理的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 循环切换：

- **交互**：你与代理协作；代理提出更改，并在继续前等待你的输入。
- **Plan**：代理先创建计划，且禁止编辑项目文件。
- **Autopilot**：代理自主工作，包括编写代码、运行测试并迭代直至任务完成。

先从 Plan 模式开始，审阅计划，然后使用 Autopilot 实施。

## 从 Issue 开始

1. 返回 Codespace，并确认仓库和终端已准备就绪。
2. 确信星级评分 PR 已合并。
3. 如果终端未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`并为筛选工作创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按 <kbd>Tab</kbd> 两次打开 **Issues** 标签页。
7. 按 <kbd>A</kbd> 显示所有 Issue。
8. 使用方向键选择标题为 **Allow users to filter games by category and publisher** 的 Issue。
9. 按 <kbd>C</kbd> 将 Issue 添加到提示并返回 **Session** 标签页。

提示会以 `#7` 或相近编号开头。`#` 可用于将 GitHub Issue 或拉取请求带入上下文。

## 规划筛选功能

规划让你有机会确定实现方法，再交给 Copilot。对于复杂任务，花一点时间规划是很好的做法。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Plan 模式，并确认提示下方显示 **Plan**。
2. 在已添加的 Issue 引用后输入：

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. 根据筛选功能应如何工作回答代理提出的问题。
4. 完成计划后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动并审阅计划。
6. 请 Copilot 修改与你的决定不符的任何部分。

## 批准 Autopilot

审阅并确认计划后，就可以让 Copilot 实施了。

1. 选择 **Accept plan and build on autopilot (recommended)**，或选择已安装版本中名称相近的选项。
2. 确信提示下方显示 **Autopilot**。
3. 观察 Copilot 按既定计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准可能立即开始实施，因此请先审阅计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决再将检查视为完成。

## 审阅并验证实施

代码生成后，和其他代码一样，应在合并前审阅并运行。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>进入交互模式，确认不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff`并检查筛选实施及测试。
3. 将结果与 Issue 和计划中的决定进行比较。
4. 审阅完成后，按 <kbd>Esc</kbd>退出差异视图。
5. 审阅项目检查结果，并请 Copilot 修复失败项。

## 探索新功能

代码看起来没问题，但能否正常运行？像之前一样启动应用，并通过 Codespaces 转发端口打开网站。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 报告端口 `4321` 可用时，选择 **在浏览器中打开**。
3. 尝试类别筛选、发行商筛选以及计划中确定的组合。
4. 确信重置和空结果行为符合 Issue 与你的决定。
5. 返回 Codespace，并请 Copilot 停止它启动的开发服务器。

## 总结和后续步骤

你已使用不同的对话模式构建并审阅一个功能。在本课中，你：

- 从 GitHub Issue 启动了新的 Copilot 对话。
- 在 Plan 模式中明确需求。
- 使用 Autopilot 实现新功能。
- 在交互模式中审阅功能。
- 在转发的浏览器中手动验证功能。

接下来，[使用自定义指令][next-lesson]深入了解代码生成如何遵循项目文档实践。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
