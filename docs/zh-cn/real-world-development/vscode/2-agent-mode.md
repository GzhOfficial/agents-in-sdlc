---
title: "练习 2 - 使用 Copilot 智能体模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是最简单的应用更新，通常也需要修改多个文件并执行测试。作为开发人员，你的流程通常包括查找所需文件、进行更改、运行测试、调试、找出漏掉的文件、再进行更新……工作可能不断重复。

这正是 Copilot 智能体模式发挥作用的地方。

Copilot 智能体模式旨在 IDE 中更自主地行动。它的行为类似开发人员：先探索现有项目结构，执行必要更新，运行测试等任务，并自动修复发现的问题。现在来探索如何使用智能体模式为站点引入新功能。

> [!NOTE]
> 尽管名称相近，智能体模式和云智能体面向两种不同体验。智能体模式在 IDE 中执行任务，支持快速反馈和交互；云智能体则作为异步协作伙伴，通过议题和拉取请求与团队成员互动。

本练习将介绍：

- Copilot 智能体模式如何探索项目、识别相关文件并进行协调更改。
- GitHub Copilot 智能体模式如何跨 UI 和数据层实现新功能。
- 合入代码库前如何审查 Copilot 智能体模式生成的更改和测试。

## 场景

随着游戏数量不断增加，你希望允许用户按类别和发行商筛选。上一练习已添加发布者辅助函数，现在将使用 Copilot 智能体模式完成剩余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

进行更改前，先探索 Tailspin Toys 网站以了解当前功能。

该网站是面向开发者主题桌面游戏的众筹平台，允许用户列出游戏并显示其详细信息。它是一个单体 Astro 应用，在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在 frontmatter中直接查询本地 SQLite 数据库；没有独立的后端 API 或客户端 UI 框架。可复用的数据访问辅助函数位于 `src/lib/`中，所有交互都通过使用标准 DOM API的少量 Astro `<script>`实现。

### 启动网站

为简化网站运行，项目提供了 `npm run dev`任务，可启动单个 Astro 开发服务器。可按照以下步骤在 GitHub Codespace中运行：

1. 返回 codespace。完成上一练习后，应已回到 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux），在 Codespace中打开新终端窗口。
3. 为筛选工作创建并切换到新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器准备就绪后，应能看到类似以下的横幅，显示 URL：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果打开提示浏览器窗口访问 `http://localhost:4321`的对话框，请选择 **x**关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），选择终端中的 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 使用 codespace时，选择终端中的 localhost URL 会自动重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是指向托管 Web 服务器的私有 codespace隧道！

### 浏览网站

网站运行后，可浏览其功能。主要功能包括：

- **主页**：显示带有标题、图片和说明的桌面游戏列表。
- **游戏详情页**：选择游戏后，会进入包含标题、说明、发行商和类别等详细信息的详情页。

## 使用 Copilot 浏览待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，请返回 codespace，打开 Copilot Chat 面板，并选择 **New Chat**开始全新对话。模式和模型选择因练习而异，各步骤会在适当位置说明。

网站的初始实现已经可用，但我们希望通过添加新功能来增强它。现在先浏览待办事项。当你从模板设置项目时，议题待办事项已自动创建；请 Copilot 显示这些条目。

1. 在 Chat 视图的智能体下拉菜单中选择 **Agent**。**Agent**智能体会自主规划并跨文件实现更改、运行终端命令并调用工具。

   ![显示 Chat 视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 在可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本工作坊作者并未表示偏好某个模型。编写工作坊时使用了 Claude Sonnet 4.5，因此将其写入说明。希望收到的代码建议足够一致，以保证良好体验。但由于 LLM具有概率性，你收到的建议可能与工作坊中的示例不同，这是正常且预期的情况。

> [!NOTE]
> 由于 LLM具有概率性，Copilot可能使用不同的 MCP 命令，但仍应能够完成任务。

3. 向 Copilot发送提示词，了解待办事项议题：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**运行列出所有议题的命令。
5. 审查生成的议题列表。

注意 Copilot 已根据对用户最有帮助的程度对议题进行了优先级排序。

## 审查指令文件

在启动智能体生成代码前，先审查将用于向 Copilot提供工作上下文的指令文件。你将使用[用户界面 (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)文件，其中包含添加网站功能的方法和上下文。

1. 在 codespace中打开 `.github/instructions/ui.instructions.md`。
2. 注意其中的整体指导，包括：
   - 架构概述。
   - 组件设计、可测试性和无障碍性原则。
   - 指向特定文件类型指令的链接，包括：
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 指令文件允许你引用其他指令文件和项目文件。路径相对于指令文件的位置，可用于复用、拆分复杂指令，以及提供示例和模板。

## 实现筛选功能

要完成筛选功能，至少需要对应用进行三项更新：

- 在数据层（`src/lib/`）中添加或完善剩余筛选逻辑；
- 为筛选行为添加或更新测试；
- 更新游戏列表页以引入筛选 UI。

此外，合入代码库前必须运行测试并确保通过。Copilot 智能体模式可以为你执行这些任务！现在添加该功能。

1. 可继续使用当前 Copilot对话，也可选择 **New Chat**开始新的对话。
2. 选择 **Add Context**、**Instructions**，然后选择 `ui`指令文件。

   ![显示选择 UI 指令文件示例的截图](../../../_images/ex3-select-instructions-file.png)

3. 确保 Chat 视图的智能体下拉菜单仍选择了 **Agent**。

   ![显示 Chat 视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 确保仍选择 **Claude Sonnet 4.5**模型。
5. 使用以下提示词，请 Copilot根据待办事项中对应议题实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot如何开始探索项目、定位所需功能相关的文件。你应能看到它找到数据层辅助函数、UI和测试，然后开始修改文件并运行测试。

   ![显示 Copilot探索项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot会执行探索项目、修改文件和运行测试等多项任务。根据任务复杂度和代码库规模，这可能需要几分钟。在此过程中，代码编辑器中可能会出现 **Keep**和 **Undo**按钮。工作完成后，所有更改都会提供 **Keep**或 **Undo**操作，无需在工作进行时逐项选择。

7. 收到 Copilot提示时，选择 **Continue**运行测试。

   ![显示 Copilot Chat面板询问是否运行测试的截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能会出现暂停，甚至看到测试失败。这是正常的！Copilot会在代码生成和测试之间来回迭代，直到任务完成且未检测到错误。

   ![显示 Copilot 智能体模式完整聊天会话的截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 浏览生成的代码，检查潜在问题。

> [!CAUTION]
> 请记住，审查 Copilot或其他 AI工具生成的代码始终很重要。

10. 返回正在运行的网站浏览器，探索新功能！
11. 确信一切正常并审查代码后，在 Copilot Chat窗口中选择 **Keep**。

## 总结与后续步骤

恭喜！本练习中，你探索了如何使用 GitHub Copilot 智能体模式为 Tailspin Toys 网站添加新能力。你了解了：

- GitHub Copilot 智能体模式如何跨 UI 和数据层实现新功能。
- Copilot 智能体模式如何探索项目、识别相关文件并进行协调更改。
- 合入代码库前如何审查 Copilot 智能体模式生成的更改和测试。

现在，[使用 Playwright MCP服务器测试功能][next-lesson]并为其打开拉取请求。

### 奖励探索练习——实现分页

随着游戏数量增加，需要启用分页。使用本练习所学技能，请 Copilot更新站点以实现分页。可考虑：

- 遵循现有最佳实践，包括使用现有指令文件。
- 选择分页的实现方式，例如允许用户选择页面大小或固定页面大小。
- 编写提示词时，为 Copilot提供实现所需的清晰指导。
- 可能需要与 GitHub Copilot迭代，提出修改并提供上下文。这是使用 Copilot的正常流程！

## 资源

- [Copilot Ask、Edit 和智能体模式：功能及使用时机][choose-mode]
- [VS Code中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
