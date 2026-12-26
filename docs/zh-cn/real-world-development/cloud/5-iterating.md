---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作

在本实验中，你已使用 GitHub Copilot 完成了多项改善用户体验和添加功能的任务。你让 Copilot 为代码添加文档，为设计团队构建相关游戏功能，并实现包括高对比度和浅色模式切换在内的无障碍功能。下面将探索代码更改，并在必要时向 Copilot 提供反馈以改善其成果。

### 场景

正如多次强调的那样，加入生成式 AI 不会改变软件设计和 DevOps 的基本原则。我们始终应审查生成的代码，并按正常的 DevOps 流程处理。出于这一点，在向团队其余成员开放审查之前，先审查 GitHub Copilot 为文档、相关游戏功能和无障碍功能提出的建议。

## 安全与 GitHub Copilot 云智能体

由于 Copilot 云智能体异步且无需人工监控地执行任务，因此已设置若干安全约束以确保安全：

- Copilot 对存储库只有读取权限，对其用于编写代码的分支只有写入权限。
- 云智能体在 GitHub Actions 内运行，并创建独立、临时的工作环境。
- 所有 GitHub Actions 工作流在运行前都需要人工批准。
- [默认限制对外部资源的访问](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP 服务器。

## 审查生成的文档

先探索 GitHub Copilot 云智能体生成的第一个拉取请求 (PR)，即为代码添加文档。此任务在 GitHub.com 的标准 PR 界面中完成。

> [!NOTE]
> 浏览 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认对外部资源（包括对外部 MCP 服务器的调用）的访问受到限制。如有需要，可[为 Copilot 云智能体自定义或禁用防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests**打开拉取请求列表。
3. 打开标题类似于 **Add missing documentation**或更完善描述的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 会带有 **[WIP]**标记。此时请等待 Copilot 完成，可能需要几分钟。

4. 工作完成后，选择 **Files changed**选项卡并审查更改。

    ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 浏览新更新的代码，其中包括新增的 TSDoc 文档注释及其他文档。具体更改可能有所不同。

   审查时注意 TSDoc 文档注释、TypeScript约定和注释头。这些内容来自练习 2 开始时审查的自定义指令文件。

6. 确认更新无误后，返回 **Conversation**选项卡并向下滚动。
7. 应能看到有些工作流正在等待批准。
8. 如果工作流正在等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 工作流应开始排队并进入 PR 的检查区域。如果一切正常，单个 Astro 应用的项目检查应会通过。完成可能需要几分钟。

## 向 GitHub Copilot 请求更改

与 PR 中的 Copilot 协作不是单向过程。你也可以像对待团队成员一样，在 PR 评论或代码行内评论中提及 Copilot。Copilot 会看到这些评论，并触发新的会话来处理它们。由于结果具有非确定性，无法给出固定的指令。可请求 Copilot 更新的例子包括：

- 在每个代码文件顶部添加简要说明用途的注释头。
- 在 TypeScript 和 Astro 文件中添加 TSDoc 文档注释。
- 创建 README，说明 Astro 应用的结构。

1. 添加一条评论，请求更改生成的文档，并像提及其他用户一样标记 **@copilot**。可使用上述建议之一，或提出其他希望在代码库中看到的文档改进。
2. 选择 **View Session**观察 Copilot 完成工作。注意 Copilot 会启动新的会话以进行更新。
3. 可选择 **Back to pull request**返回拉取请求。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，PR 中应出现新的提交。
5. 选择 **Files changed**选项卡审查更改。

可继续迭代，直到满意。满意后，可将 PR 从草稿标记为 Ready，并合入 `main`分支。

![Convert PR to ready](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

现在返回 Copilot 为解决游戏详情页显示相关游戏议题而生成的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests**选项卡。
3. 选择标题类似于 **Show related games on the game details page**或更完善描述的 PR。
4. 选择 **Files changed**选项卡审查生成的代码。
5. 确认更新无误后，返回 **Conversation**选项卡并向下滚动。
6. 应能看到有些工作流正在等待批准。
7. 如果工作流正在等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. 工作流应进入 PR 的检查区域。如果一切正常，单个 Astro 应用的项目检查应会通过。完成可能需要几分钟。
9. **可选：**可在 Codespace 中切换到此分支，并手动测试相关游戏功能。打开 Codespace，运行以下命令（将 `<branch-name>`替换为 Copilot 创建的分支名称，例如 `copilot/fix-8`）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已构建相关游戏功能！与之前一样，可与 Copilot 云智能体迭代请求更新。例如，可以要求它调整相关游戏的显示数量，或确保添加注释头和 TSDoc 文档注释（请记住：分配任务时你尚未更新自定义指令！）。与之前一样，可在 **Conversation**选项卡中添加评论来提出这些请求，Copilot 会据此启动新会话。

## 审查无障碍功能

最后，审查使用自定义无障碍智能体实现的无障碍功能。此 PR 应包含练习 3 中分配的高对比度模式，以及练习 4 中在 mission control 请求的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests**选项卡。
3. 选择标题类似于 **Add high contrast mode to website**或更完善描述的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 会带有 **[WIP]**标记。请等待完成，可能需要几分钟。

4. 选择 **Files changed**选项卡审查生成的代码。
5. 审查实现时重点关注：
   - 用于在模式间切换的切换 UI 组件。
   - 使用 local storage 持久化用户偏好。
   - 高对比度模式和浅色模式的 CSS 或样式更改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript代码。

6. 确认更新无误后，返回 **Conversation**选项卡并向下滚动。
7. 应能看到有些工作流正在等待批准。
8. 如果工作流正在等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 工作流应进入 PR 的检查区域。如果一切正常，单个 Astro 应用的项目检查应会通过。完成可能需要几分钟。
10. **可选：**可切换到此 Codespace 分支，手动测试无障碍功能。在 Codespace 中打开终端并运行以下命令（将 `<branch-name>`替换为 Copilot 创建的分支名称）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，并在浏览器中测试高对比度和浅色模式切换，确认它们按预期工作，并在页面重新加载后保持设置。

注意，自定义无障碍智能体如何引导 Copilot 按照无障碍最佳实践实现这些功能。如果发现任何无障碍问题或改进机会，可像之前在 PR 中一样，在评论中标记 **@copilot**请求更新。

## 可选练习——继续委派

云智能体最适合处理真实待办事项，让你能够把注意力转向其他工作。可向存储库再添加几个议题并分配给 Copilot，例如：

- 在游戏详情页创建支持者兴趣表。
- 在游戏列表页实现分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成云智能体学习路径。在这些课程中，你：

- **审查了此存储库提供的自定义指令文件**，以便稍后在云智能体输出中观察效果。
- **将议题分配给 Copilot 云智能体**，并观察它异步设置环境、规划并执行。
- **创建并使用了自定义智能体**实现无障碍功能，包括高对比度和浅色模式切换。
- **将 Copilot 智能体页面作为 mission control 使用**，监控并引导无障碍会话。
- **审查并迭代了云智能体的拉取请求**，通过标记 `@copilot`请求更改并批准工作流。

## 审查与后续步骤

你已完成云智能体学习路径。如果希望继续探索，其他学习路径可以补充你在此练习的实践：

- 🖥️ **[VS Code 学习路径](../../vscode/)**——直接在 IDE 中探索 Copilot Chat 智能体模式和 MCP 集成。
- 💻 **[CLI 学习路径](../../cli/)**——通过 Plan 和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate`通往云智能体的桥梁，在终端交付两个已审查的更改。

在你自己的存储库中，可以尝试以下后续任务：

- 将重构或测试覆盖率议题分配给云智能体。
- 为其他领域创建自定义智能体。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
