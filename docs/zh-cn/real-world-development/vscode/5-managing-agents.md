---
title: "练习 5 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义代理][previous-lesson] |
|:--|

启用代理模式后，Copilot 会自主探索代码库、提出并编辑更改、运行命令。VS Code 的 Copilot Chat 可以实时显示每次工具调用和文件编辑。

在本练习中，你将：

- 实时监控可访问性代理的工作。
- 审阅并接受建议的文件编辑。
- 在同一会话中追加浅色模式切换。

## 场景

可访问性代理正在实施高对比度模式。设计团队又要求添加浅色模式，以便不同显示偏好下使用。你将在现有会话中引导代理追加此功能，而不重新开始。

## 监控进度

1. 返回 Copilot Chat。
2. 滚动查看代理读取、编辑文件和运行命令的过程。
3. 对于每个文件差异：
   - 选择 **Keep**接受更改。
   - 选择 **Undo**撤销更改并让代理再尝试。
4. 工具调用需要权限时，请审阅命令后再选择 **Allow**。
5. 等待代理完成高对比度模式。

## 引导代理添加浅色模式

在 Copilot Chat 输入框发送后续提示：

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

代理会继续使用已有上下文并提出新增修改。逐项审阅，并在不需要时选择 **Undo**。也可随时选择 **Stop**中止并发送澄清提示。

> [!TIP]
> 引导进行中的会话通常比重新开始更快。可要求简化代码、纠正方向或扩展范围。

## 审阅工作集

提交前快速检查代理修改的全部内容：

1. 打开 **Source Control**。
2. 审阅更改文件列表。
3. 打开主要差异，确认可访问性代理的模式已体现，例如 ARIA 属性、键盘导航、语义 HTML 和本地存储持久化。
4. 确信无误后暂存并提交更改。

## 总结和后续步骤

你已实时监控并引导代理会话，审阅文件编辑并发送后续提示而不丢失上下文。接下来，[发布可访问性工作并审阅更改][next-lesson]。

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
