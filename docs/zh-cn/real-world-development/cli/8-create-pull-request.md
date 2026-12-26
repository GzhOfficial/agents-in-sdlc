---
title: "第 8 课 - 创建并合并功能 PR"
description: "统一审查筛选功能、指令、技能更新、QA 配置和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选实现、指令更新、技能更新、质量保证 (QA) 配置和测试都保存在同一个分支上。现在将它们一起审查并打开拉取请求。星级评分的拉取请求 (PR) 由你亲自合并；这次让 **Agent Merge** 管理该流程。

> [!NOTE]
> 通常，我们会将功能、指令更新、技能更新和 QA 智能体拆分为几个独立的 PR。为简化工作坊流程，你已将完整的筛选和质量工作流保留在同一个对话和分支中，所有工作都纳入此 PR。

本课将介绍如何：

- 了解 Agent Merge，以及它如何自动化合并生命周期。
- 审查完整的功能更改和验证证据。
- 创建筛选 PR。
- 仅在审查后启用 Agent Merge，并确认 PR 已合并。

## 场景

在整个筛选工作流中，你使用 Copilot 规划、实现并验证了一个功能。Tailspin Toys 希望自动化剩余的 PR 工作，同时由开发人员掌握合并授权。

## Agent Merge 简介

**Agent Merge** 自动化将拉取请求合入目标分支所需的剩余工作。启用后，Copilot 会处理阻塞 PR 的问题：修复失败的持续集成 (CI) 检查、响应审查意见，并在需要时变基；随后，在存储库允许时启用 GitHub 自动合并。

截至目前，你一直亲自选择 **Merge pull request**。Agent Merge 可以承担该职责。启用 Agent Merge 前，请审查工作并确认它已准备就绪。

## 使用 Agent Merge 管理 PR

代码已创建完成，现在一起审查、创建 PR，并让 Agent Merge 管理剩余流程。

1. 返回 Codespace。
2. 输入 `/agent`打开智能体对话框。
3. 从选项列表中选择 **Default**，然后选择 <kbd>Enter</kbd>。
4. 使用命令 `/pr create`创建新 PR。
5. 使用 `/pr agentmerge`激活 agent merge。
6. Copilot 将监视 PR 上的持续集成流程。一切成功后，它会执行合并。
7. 确认 Copilot 发出了类似“PR #14 was squash-merged successfully”的消息。

> [!IMPORTANT]
> Agent Merge 不会绕过必需批准、分支保护、合并队列、存储库设置或缺失权限。如果流程受阻，请阅读报告原因，并在存储库允许时手动完成已审查的合并。

## 总结与后续步骤

你已自动化开发流程中的多个环节，包括生成代码、测试和验证代码，以及拉取请求流程。你：

- 了解了 Agent Merge，以及它如何自动化合并生命周期。
- 审查了完整的功能更改和验证证据。
- 创建了筛选 PR。
- 仅在审查后启用了 Agent Merge，并确认 PR 已合并。

接下来，你将[探索更多实用的 Copilot CLI 斜杠命令][next-lesson]，用于上下文、模型、共享和可选的云委派。

## 资源

- [使用 Copilot CLI 管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
