---
title: "第 3 课 - 智能体模式：Plan 和 Autopilot"
description: "使用 Plan 达成方案共识，使用 Autopilot 根据议题构建筛选功能，并使用 Interactive 模式审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们已在项目中添加了一项小功能，但更复杂的更改需要更完善的流程。GitHub Copilot CLI 能与组织现有的流程配合，确保我们以正确的方式构建所需功能。本课是几个典型智能体驱动开发流程中的第一课：从议题开始生成新功能，确保代码有效、功能行为符合预期，最终成功合入项目。

> [!NOTE]
> 在继续完成功能时，你将使用同一个对话和分支。通常，不同类型的文件会使用不同分支或 PR，但这里采用一种简化方式，以便专注于核心概念。

本课将介绍如何：

- 从 GitHub 议题启动新的 Copilot 对话。
- 在 Plan 模式中定义需求。
- 使用 Autopilot 模式实现新功能。
- 审查代码。
- 在转发的浏览器中手动验证功能。

继续完成功能时，你将更新存储库指令、自定义现有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 智能体并打开功能 PR。

## 场景

Tailspin Toys 的目录不断扩大，访客需要按类别和发行商缩小游戏范围。待办议题描述了该功能，但类别组合方式等细节需要在编码前达成共识。你将使用 Plan 模式确定这些决策，然后授权 Autopilot 在明确范围内实现功能。

## 背景

将 AI 编码智能体引入开发流程不会改变基本原则，反而会使这些原则更加重要。大多数开发人员遵循类似以下的流程：

1. 从已记录需求的议题开始。
2. 制定需要构建的内容的计划。
3. 构建并审查代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求 (PR)。
7. 在代码审查并通过持续集成流程后合并代码。

> [!NOTE]
> 团队和组织的具体流程会有所不同，但大多数流程都是以上主题的变体。

坚持这种标准方法，可确保 AI 生成的代码满足既定要求，并接受与手写代码相同的审查过程。

## 对话模式

**对话模式**控制智能体的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd>循环切换模式：

- **Interactive**：你与智能体协同工作。智能体提出更改并等待输入后再继续。
- **Plan**：智能体先创建计划，但不能编辑项目文件。
- **Autopilot**：智能体自主工作——编写代码、运行测试并迭代，直到任务完成。

先从 Plan 模式开始，审查计划，然后使用 Autopilot 实现。

## 从议题开始

在开始筛选工作前，返回 Codespace，并确保存储库和终端已准备就绪。

1. 返回 Codespace。如果它已停止，请先重新启动。
2. 确认星级评分 PR 已合并。
3. 如果终端未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`，然后为筛选工作创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按 <kbd>Tab</kbd>两次打开 **Issues**选项卡。
7. 按 <kbd>A</kbd>显示所有议题。
8. 使用方向键突出显示标题为 **Allow users to filter games by category and publisher** 的议题。
9. 按 <kbd>C</kbd>将议题添加到提示词，并返回 **Session**选项卡。

注意提示词现在以 `#7`（或类似编号）开头。`#`用于将 GitHub 议题或拉取请求 (PR) 引入上下文。

## 规划筛选功能

规划让你有机会在将工作交给 Copilot 前确定实现功能或任务的方案。对于任何复杂工作，花一点时间规划始终是好主意。现在切换到 Plan 模式，并请 Copilot 创建计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>切换到 Plan 模式。确认提示词下方的模式指示器显示 **Plan**。
2. 在上一步添加的议题引用后，输入以下提示词：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 开始构建计划。它会先探索项目，再确定最佳方案。

3. Copilot 可能会询问筛选能力应如何工作。根据你的偏好回答。这里没有错误答案！
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动以审查计划。
6. 请 Copilot 修改与你的决策不符的任何部分。

## 批准 Autopilot

计划已编写并审查完毕，现在该实现功能了！让 Copilot 使用 Autopilot 完成工作。

Autopilot 会在它认为任务完成之前持续迭代该问题。

1. 选择 **Accept plan and build on autopilot (recommended)**，或已安装版本中标签类似的选项。
2. 确认提示词下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot 按既定计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准可能会立即启动实现，因此请先审查计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决设置问题，再将检查视为完成。

## 审查并验证实现

代码生成后，应像审查其他代码一样在合并前审查。下面将审查代码并运行站点，确认一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>进入 Interactive 模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff`并检查筛选实现和测试。
3. 将结果与议题以及规划期间的决策进行对照。
4. 完成代码审查后，按 <kbd>Esc</kbd>退出差异视图。
5. 审查项目检查的输出，并请 Copilot 修复所有失败项。

## 探索新功能

代码看起来不错——但它能运行吗？像之前一样启动应用，并通过 Codespaces 转发的端口打开站点。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 尝试类别筛选、发行商筛选，以及你在计划中约定的组合。
4. 确认重置和无结果行为符合议题及你的决策。
5. 返回 Codespace，并请 Copilot 停止它启动的开发服务器。

## 总结与后续步骤

你已使用不同的对话模式构建并审查了一个功能。本课中，你：

- 从 GitHub 议题启动了新的 Copilot 对话。
- 在 Plan 模式中定义了需求。
- 使用 Autopilot 模式实现了新功能。
- 审查了代码。
- 在转发的浏览器中手动验证了功能。

接下来，我们将深入了解代码生成方式，并[使用自定义指令][next-lesson]确保代码遵循已记录的实践。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
