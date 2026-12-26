---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

很少有组织没有技术债务问题。这可能是未解决的安全问题、需要更新的旧代码，也可能是因为没有时间实现而长期滞留在待办事项中的功能请求。GitHub Copilot 云智能体能够以自主方式执行更新代码、添加功能等任务。智能体完成工作后，会生成供开发人员审查的草稿 PR。这样可以卸载繁琐任务、加速开发流程，并让开发人员专注于更宏观的工作。

你将通过 Copilot 云智能体探索：

- 自定义生成代码的环境。
- 确保操作安全执行。
- 明确限定议题范围的重要性。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 希望处理一些技术债务。最初承接站点首版工作的承包商留下了不理想的文档——准确地说，文档几乎完全缺失。作为第一步，团队希望在应用中所有导出的函数上添加 TSDoc 文档注释。

此外，设计团队希望改善游戏发现体验。他们希望每款游戏的详情页显示相关游戏，即同一类别中的其他游戏，以便用户继续浏览。此时不需要完善的实现，只需一个可用于验收测试用户体验的版本。该功能目前是阻塞项，但还有其他优先级更高的议题。

这两个任务都很容易被延后，是分配给 Copilot 云智能体的理想工作。云智能体可异步完成任务，让开发人员先处理其他工作，之后再审查 Copilot 的成果并确认一切符合预期。

## 介绍 GitHub Copilot 云智能体

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以在后台执行任务，方式与人类开发人员类似。与人类开发人员协作一样，这可以通过多种方式完成，包括[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿拉取请求以跟踪进度、设置环境并开始处理任务。你可以在会话进行中或结束后查看它的工作。准备好供你审查方案时，它会在拉取请求中提及你！

## 明确限定指令范围的重要性

GitHub Copilot 并不会省去思考。即使看似简单的操作，在深入分析后也可能具有复杂性，因此[应谨慎限定分配给 Copilot 云智能体的任务范围][cloud-agent-best-practices]。应将它视为 AI结对编程伙伴：分阶段工作、学习、实验并随时调整。加入生成式 AI 后，软件开发的基本原则不会改变。

## 此存储库中的自定义指令

先前练习介绍了自定义指令及其如何引导 Copilot。如果你已完成自定义指令实践，应该已见过 `.github/copilot-instructions.md`的作用；否则，当前正是快速查看的好时机。在将任务分配给 Copilot 云智能体之前，先只读浏览此存储库中已有的指令文件，以便稍后发现它们的影响。

在 GitHub 存储库 Web UI 或已运行的 codespace 中打开以下文件：

- `.github/copilot-instructions.md` - 审查 **Code standards**部分，尤其是 TypeScript 约定和 TSDoc 文档注释方面的要求。
- `.github/instructions/unit-tests.instructions.md` - 注意 `applyTo`frontmatter，它将这些指令限定到 `**/*.test.ts`文件。

当你在下一节将 `Code lacks documentation`议题分配给云智能体时，请关注生成拉取请求中的 TSDoc 文档注释、TypeScript约定和注释头；这些内容来自上述指令文件。后续练习审查 PR 时会再次说明。

## 为 Copilot 云智能体设置开发环境

无论由谁创建代码，通常都需要特定环境并运行一些设置脚本，以确保状态正常。将任务分配给 Copilot 时也是如此：Copilot 会以类似软件工程师的方式完成任务。

云智能体在工作时使用 [GitHub Actions][github-actions]作为环境。你可以创建一个[特殊设置工作流][setup-workflow]，通过 `.github/workflows/copilot-setup-steps.yml`配置，使其在开始工作前运行。这样，它就能访问所需的开发工具和依赖项。本实验已预先配置该工作流，以确保 Copilot 可以访问 Node.js、项目依赖项、端到端测试所需的浏览器，以及供单个 Astro 应用使用的已迁移并填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许你从存储库的“Actions”选项卡测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 将权限设置为执行你自己的步骤所需的最低权限。Copilot 的操作会使用自己的令牌。
    permissions:
      # 如果设置步骤中需要克隆存储库（例如安装依赖项），则需要 `contents: read`权限。如果设置步骤不克隆存储库，Copilot 会在步骤完成后自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端和应用设置 - Node.js（整个应用现在基于 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，使构建和测试有数据可用。
      - name: Set up the database
        run: npm run db:setup
```

该文件与其他 GitHub 工作流文件类似，但有几个关键点：

- 它包含一个名为 `copilot-setup-steps`的单一作业。Copilot 开始处理拉取请求前，GitHub Actions 会执行此作业。
- `workflow_dispatch`触发器允许你从存储库的 **Actions**选项卡手动运行工作流。这可用于测试工作流是否成功运行，而无需等待 Copilot 自动运行。

## 添加文档

每个人都理解文档的重要性，但大多数项目要么文档过时，要么完全缺失。此类技术债务常常得不到处理，既会降低生产力，也会增加维护代码库和让新开发人员熟悉团队工作的难度。幸运的是，Copilot 擅长创建文档，这是分配给 Copilot 云智能体的理想议题。它将在后台生成所需文档。后续练习中，你会回来审查其成果。

1. 在新浏览器标签页中打开存储库的 github.com 页面。
2. 选择 **Issues**选项卡。
3. 选择 **New issue**打开新议题对话框。
4. 选择 **Blank issue**创建新议题。
5. 将 **Title**设置为 `Code lacks documentation`。
6. 将 **Description**设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create**创建议题。
8. 在右侧选择 **Assign to Copilot**打开分配对话框。

  ![将 Copilot 分配给议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

  ![Copilot 分配详细信息](../../../_images/ex4-assign-copilot-details.png)

10. 选择 **Pull Requests**选项卡。
11. 打开新生成的拉取请求 (PR)，标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中没有新 PR，请稍等片刻并刷新浏览器。
12. 几分钟后，你应能看到 Copilot 已创建待办事项列表。

> [!NOTE]
> Copilot 的待办事项可能需要几分钟才会出现在 PR 中。Copilot 正在创建环境（运行上述工作流）、分析项目并确定解决问题的最佳方案。

13. 审查列表及其将完成的任务。
14. 向下滚动拉取请求时间线，你应看到 Copilot 已开始处理议题的更新。
15. 选择 **View session**按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新后的指示器可能需要刷新窗口才能看到。

16. 注意，你可以滚动查看实时会话，了解 Copilot 如何解决问题，包括探索代码、理解状态、暂停思考并确定合适计划，以及创建代码。

这可能需要几分钟。Copilot 云智能体的主要目标之一是异步执行任务，让你专注于其他工作。接下来也利用这一特性：一方面将另一项任务分配给 Copilot 云智能体，另一方面着手编写代码，为应用添加功能。

## 在游戏详情页添加相关游戏区域

如前所述，GitHub Copilot 云智能体的一大优势是可以分担工作：你专注一组任务时，它专注另一组任务。为设计团队添加相关游戏区域可能不需要很长时间，但节省出的时间可用于其他任务。现在将此任务分配给 Copilot 云智能体！

1. 返回 github.com 上的存储库。
2. 选择 **Issues**选项卡。
3. 选择 **New issue**打开新议题对话框。
4. 选择 **Blank issue**使用空白模板。
5. 将 **Title**设置为：`Show related games on the game details page`
6. 将 **Description**设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. 选择 **Create**创建议题。
8. 在右侧选择 **Assign to Copilot**打开分配对话框。

  ![将 Copilot 分配给议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

很快，议题的第一条评论会出现一组 👀，表示 Copilot 已开始工作！

![Copilot 使用眼睛表情表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 现在正认真处理你的第二个请求！Copilot 云智能体的工作方式与软件工程师类似，因此无需持续监控，而应在它完成后进行审查。下面将注意力转向创建和使用自定义智能体。

## 总结与后续步骤

本课探索了 [GitHub Copilot 云智能体][copilot-agents]。借助云智能体，你可以将议题分配给 Copilot 异步执行，可以使用 Copilot 处理技术债务、创建新功能，或协助将代码从一个框架迁移到另一个框架。

你探索了以下概念：

- 自定义生成代码的环境。
- 确保操作安全执行。
- 明确限定议题范围的重要性。
- 将议题分配给 Copilot。

云智能体正在后台勤奋工作，现在可以把注意力转向创建和使用自定义智能体。[Copilot 云智能体也可以使用 MCP 服务器][cloud-agent-mcp]，并能使用先前模块中已探索的自定义指令。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
