---
slug: zh-cn/real-world-development/cli
title: "GitHub Copilot CLI"
description: "学习 Copilot CLI 模式、自定义项、MCP 工具和拉取请求自动化，并构建、验证和交付两个 Tailspin Toys 更改。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI][about-copilot-cli]** 将 GitHub Copilot 作为代理式编码助手带入终端。它可以探索代码库、生成代码、运行命令并连接外部工具——全部在命令行中完成，无需切换到图形编辑器即可保持工作流连贯。

研讨会采用连续的 Tailspin Toys 工作流：

1. 在 GitHub Codespaces 中准备项目、安装 Copilot CLI并熟悉环境。
2. 完成星级评分的聚焦修改，在浏览器中审阅，并手动合并第一个拉取请求（PR）。
3. 从筛选 Issue 开始，在 **Plan** 模式中确定方案，在 **Autopilot** 模式中构建，再在 **Interactive** 模式中审阅。
4. 更新仓库指令并将其应用于筛选工作。
5. 自定义现有 `quality-checks`技能并用它运行项目检查。
6. 添加 Playwright 模型上下文协议（MCP）服务器，并使用它在浏览器中探索筛选功能。
7. 创建质量保证（QA）自定义代理，用它审阅需求、覆盖率和验证证据。
8. 审阅完整筛选更改，并对筛选 PR使用 Agent Merge。
9. 探索用于上下文、模型、共享和可选云代理委派的实用斜杠命令。

为保持研讨会聚焦，你将创建两个 PR：星级评分，然后是筛选功能及指令更新、技能更新、QA 配置和测试。筛选与质量工作流共用一个对话和分支，因此你可以边探索工具边构建已有工作成果。

## 课程

| 课程 | 主题 | 说明 |
| ------ | ----- | ----------- |
| [0. 先决条件][ex0] | 设置 | 创建仓库和 Codespace |
| [1. 安装 Copilot CLI][ex1] | 安装 | 安装并认证 Copilot CLI，然后熟悉环境 |
| [2. 添加星级评分：快速上手][ex2] | 首次更改 | 显示已有评分和空值回退状态，然后合并第一个 PR |
| [3. 代理模式：Plan 和 Autopilot][ex3] | 代理模式 | 根据 Issue 规划功能，以 Autopilot 构建，再在交互模式中审阅 |
| [4. 使用自定义指令引导 Copilot][ex4] | 上下文 | 探索并更新指令，再将其应用于筛选功能 |
| [5. 自定义并使用 quality-checks 技能][ex5] | 可重复检查 | 探索现有技能、修改报告格式并运行它 |
| [6. 使用 Playwright MCP 验证功能][ex6] | 浏览器观察 | 在 CLI 中配置 MCP 并检查筛选行为 |
| [7. 创建并使用 QA 代理][ex7] | 需求与覆盖率 | 创建并选择专业代理，然后收集最终验证证据 |
| [8. 创建并合并功能 PR][ex8] | 审阅与合并 | 审阅完整更改、创建 PR并使用 Agent Merge |
| [9. GitHub Copilot CLI 斜杠命令][ex9] | CLI功能 | 探索上下文、模型、共享以及可选的云代理委派 |
| [10. 总结与后续步骤][ex10] | 总结 | 回顾工作流、可复用自定义项及更多资源 |
| [可选：集成 Foundry][foundry] | 托管代理 | 准备模型、部署目录感知代理并将其连接到网站 |

## 先决条件

参加本研讨会前，请确保具备：

- [ ] 一个已启用 **Copilot Student、Pro、Pro+、Business 或 Enterprise**计划的 GitHub账户
- [ ] 创建仓库和 Codespace 的权限
- [ ] 对终端或命令行操作有基本了解

> [!TIP]
> 没有付费计划？已验证学生可通过 [GitHub Education][student-plan]免费使用 GitHub Copilot。**Copilot Student**计划包含本研讨会使用的代理、MCP、代码审查和 Copilot CLI功能。

> [!NOTE]
> 如果使用 Copilot Business 或 Copilot Enterprise，请确保管理员已启用 Copilot CLI。

## 开始

**[从先决条件开始 →][ex0]**

[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[student-plan]: https://github.com/education/students
[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
