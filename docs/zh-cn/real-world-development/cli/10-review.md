---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义项和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已在一个连续的 Tailspin Toys 工作流中使用 GitHub Copilot CLI。你：

- 准备了 Codespace、安装了 Copilot CLI、浏览了项目，并找到了预置的筛选议题。
- 添加了星级评分，在转发的浏览器中审查结果，并手动合并了第一个拉取请求 (PR)。
- 从筛选议题开始，在 Plan 模式中确定方案，在 Autopilot 模式中构建功能，并在 Interactive 模式中审查结果。
- 使用自定义指令引导智能体，然后自定义现有的 `quality-checks` 技能并运行单元测试、lint 和类型检查。
- 添加了 Playwright 模型上下文协议 (MCP) 服务器，并在真实浏览器中探索筛选功能。
- 创建并选择了质量保证 (QA) 自定义智能体，用于评估需求、覆盖范围、技能结果和浏览器证据。
- 审查了完整的筛选更改，并授权通过 Agent Merge 合并筛选 PR。
- 探索了用于上下文、模型、共享和可选云委派的斜杠命令。

## 交付成果

工作坊包含两个 PR 里程碑，每个里程碑都位于一个从更新后的 `main` 创建的分支上：

1. **星级评分：** 在游戏卡片上显示现有的 `starRating`，并为未评分状态提供明确的文案。
2. **筛选和质量工作流：** 实现筛选，更新并应用指令，自定义 `quality-checks` 报告，创建 QA 配置，并添加相关测试。

在规划筛选功能到创建 PR 的过程中，你使用了同一个对话和分支。我们将这些工作合并到一个 PR 中，以简化工作坊流程。

## 不同类型的验证

你通过多种方式检查了代码：自动化测试、自己的浏览器检查，以及 Copilot 通过 MCP 的浏览器探索。`quality-checks` 技能运行了单元测试、lint 和类型检查，并按照你的新格式报告结果。QA 将这些结果与需求审查和测试覆盖率以及浏览器证据结合起来，形成完整的 PR 验证。

添加的测试应弥补真实的缺口；无需新增测试的 QA 运行也可能是正确的。授权合并前应审查代码和证据，并在更改后刷新受影响的证据。

## 最佳实践

你提供给 Copilot 的上下文和工具会影响其工作。在本工作坊中，你更新了指令、自定义了技能、创建了 QA 配置并配置了 MCP 服务器。请在多个对话中复用这些自定义项，并根据团队需求调整它们。指令用于设定标准，技能描述可重复执行的任务，自定义智能体定义专门角色，MCP 服务器连接外部工具。审查实际更改和工具结果，而不只依赖智能体的摘要。

根据任务匹配**模式和模型**。使用 **Plan** 在构建前思考方案，使用 **Interactive** 在关注度较高的更改中保持参与，使用 **Autopilot** 处理范围明确的任务。日常编辑可选择更快的模型，复杂工作可选择能力更强的模型。

上下文的重要性不亚于基础设施。清楚说明要构建的内容、原因和方式，会显著改变输出质量。

## 更多探索

你已经掌握了核心工作流。还有一些值得探索的 CLI 功能：

- `/review`：请代码审查智能体分析更改。
- `/rubber-duck`：讨论问题并获得另一种视角。
- `/fleet`：并行编排独立子任务。
- `/worktree`：为独立任务创建隔离工作区。
- `/delegate`：将任务委派给 Copilot 云智能体。

## 后续步骤

提高任何工具使用水平的最佳方式就是持续使用它！可将它用于生产代码、个人项目，或那个你已经构思多年却迟迟没建的应用。与团队分享你的经验，也向他们学习。并且，一如既往地探索文档。

如果想从终端继续扩展 Tailspin Toys，请继续可选的 [Foundry Backer Concierge 系列][foundry]。如需比较其他环境，可探索 [VS Code 工作坊][vscode]、[GitHub Copilot app 工作坊][app]或 [Copilot 云智能体工作坊][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
