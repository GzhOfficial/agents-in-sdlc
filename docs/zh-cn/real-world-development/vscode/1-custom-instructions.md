---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：智能体模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或者 Copilot 应了解某些背景信息，就应确保该上下文可被访问。向 Copilot 共享特定上下文的方法有多种，其中最重要的是[指令文件][instruction-files]，它用于提供与代码生成相关的指导。

本练习将：

- 探索项目级上下文、编码准则和文档标准如何通过存储库自定义指令及路径范围指令文件传递给 Copilot；
- 在*现有*指令下生成筛选功能的首个数据切片（发布者辅助函数）；
- 在 `.github/copilot-instructions.md`中添加新的存储库范围标准；
- 重新运行同一个提示词，观察生成代码采用新标准；
- 提交指令更新和筛选切片到 `main`，以便下一练习使用更新后的指导。

> [!CAUTION]
> 生成的代码可能不会完全符合你设定的所有标准。Copilot 是非确定性的。本练习的重点是观察更新指令后行为的变化趋势，而不是逐字符匹配输出。

## 指令文件

### 场景

作为一个优秀的开发团队，Tailspin Toys 针对开发实践制定了一组准则和要求，其中包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代感。
- 应通过 TSDoc 文档注释将文档添加到代码中。
- 应在每个文件顶部添加注释块，说明文件用途。

通过使用指令文件，你可以确保 Copilot 获得符合上述实践所需的正确信息。

### 自定义指令

自定义指令允许你向 Copilot 提供上下文和偏好，使其更好地理解你的编码风格和要求。借助这项强大功能，可以引导 Copilot 提出更相关的建议和代码片段。你可以指定首选编码约定、库，以及希望代码包含的注释类型。你可以为整个存储库创建指令，也可以为特定类型的文件提供任务级上下文。

指令文件分为两类：

- `.github/copilot-instructions.md`：针对存储库的每个请求都会发送给 Copilot 的单个指令文件。它应包含项目级信息，即大多数发送给 Copilot 的聊天或 CLI 请求都适用的上下文，例如所用技术栈、正在构建的内容概述、最佳实践和其他全局指导。
- `.github/instructions/*.instructions.md`：可针对特定任务或文件类型创建。可用于提供特定语言（如 TypeScript 或 Astro）的准则，或提供创建 UI 组件、生成新单元测试等任务的指导。

> [!NOTE]
> 在 IDE 中使用时，指令文件仅用于 Copilot Chat 中的代码生成，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时都会使用存储库级指令和带有 `applyTo`frontmatter 的 `*.instructions.md`文件。
>
> 此外，Copilot [支持使用其他标准编写指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md 文件。

### 管理指令文件的最佳实践

全面讨论如何创建指令文件已超出本工作坊范围。不过，示例项目中的示例体现了具有代表性的方案。总体而言：

- 将 `copilot-instructions.md`中的指令集中在项目级指导上，例如正在构建的内容说明、项目结构和全局编码标准。
- 使用 `*.instructions.md`为文件类型（单元测试、Astro 组件、数据层）或特定任务提供具体指令。
- 使用自然语言，保持指导清晰，并提供代码应当和不应当呈现的示例。

创建指令文件没有唯一方式，使用 AI 也没有唯一方式。通过实验，你可以找到最适合项目的方案。

> [!TIP]
> 使用 GitHub Copilot 的每个项目都应拥有完善的指令文件集合。浏览本项目中的指令时，你会看到许多与特定任务相关的文件，包括 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可帮助生成指令文件。不同界面方式不同，例如 VS Code 中可使用 **Configure Chat → Generate Agent Instructions**，Copilot CLI 中可使用 `/init`；当前学习路径会在适当位置说明。
>
> 想寻找模板或起点？可以浏览 [awesome-copilot][awesome-copilot]，其中包含指令文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索此项目中的自定义指令文件

花一点时间阅读此存储库提供的指令文件：一个核心 `copilot-instructions.md`，以及面向各种任务的 `*.instructions.md`集合。可以在编辑器或 GitHub Web UI 中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览该文件，注意项目简要说明，以及 **Agent notes**、**Code standards**、**Scripts**和 **Repository Structure**等部分。注意 **Code standards**中的嵌套 **GitHub Actions Workflows**指导。这些内容适用于所有 Copilot 交互。
3. 打开 `.github/instructions`文件夹并浏览其中的文件。注意其中包含 Astro 文件、Drizzle 数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo`字段，它设置相对于存储库根目录的 glob，以确定指令适用的文件。例如，任何匹配 `**/*.test.ts`的 TypeScript 测试文件都会应用这些指令。
5. 注意此项目中创建单元测试的具体指令。
6. 最后打开 `.github/instructions/drizzle.instructions.md`并滚动到底部。注意其中指向其他指令文件（如 `unit-tests.instructions.md`）和现有项目文件的链接。这样可以将较大的指令集拆分为较小的可复用文件，并在生成代码时指向可遵循的示例。（其中的路径相对于指令文件，而不是存储库根目录。）

> [!NOTE]
> `copilot-instructions.md`中的 **Code formatting requirements**部分记录了项目的编码标准，但尚未要求代码内文档。在下一步骤中，你将添加 TSDoc 文档注释和文件注释头规则。

## 为更改创建分支

下面遵循一些最佳实践，为更改创建分支。

1. 返回上一练习使用的 codespace。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 在更新指令*前*使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，请返回 codespace，打开 Copilot Chat 面板，并选择 **New Chat**开始全新对话。模式和模型选择因练习而异，各步骤会在适当位置说明。

要了解自定义指令的影响，先在现有指令文件下发送提示词。稍后更新指令并重新发送同一个提示词，观察差异。

1. 关闭先前练习中打开的编辑器标签页，使 Copilot 只获取所需上下文。
2. 打开 `src/lib/publishers.ts`，使 Copilot 知道辅助函数应放置的位置。
3. 在 Chat 视图的智能体下拉菜单中选择 **Agent**，让 Copilot 应用文件更改。

   ![显示 Chat 视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示词：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更新，通常涉及辅助函数文件及其测试。
6. 注意提议的辅助函数是一个类型化函数，它将 `db`客户端作为第一个参数，并返回类型化的发行商数组——这是 `.github/instructions/drizzle.instructions.md`（适用于 `src/lib/*.ts`）中的数据层约定。
7. 注意提议的代码缺少 TSDoc 文档注释和文件级注释头。

> [!CAUTION]
> Copilot 具有概率性，因此它可能即使未收到明确要求也添加文档注释。如果发生这种情况，仍可继续；更新指令后的一致性改善仍是本练习的重点。

## 添加新的存储库标准

如前所述，`.github/copilot-instructions.md`旨在向 Copilot 提供项目级信息。下面确保记录存储库编码标准，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements**部分，大约位于第 27 行。注意它记录了项目编码标准，但尚未规定代码内文档，这也是生成的辅助函数没有文档注释的原因。
3. 在现有标准下方添加以下 Markdown 行，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如前一课所示，可在存储库级创建指令（`.github/copilot-instructions.md`）提供全局指导，也可使用 `*.instructions.md`文件为特定语言、文件类型或任务提供指导。对于刚添加的文档注释规则之类的项目范围标准，存储库级文件是合适的位置。

## 重新运行提示词并观察变化

1. 返回 Copilot Chat，并选择 **New Chat**清空对话缓冲区。
2. 单击 `src/lib/publishers.ts`，让 Copilot 聚焦于正确的文件。
3. 发送与之前相同的提示词：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 注意提议的文件现在以类似以下注释块开头：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 注意提议的函数现在包含类似以下的 TSDoc 注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

你刚刚引导 Copilot 遵循新的项目标准，并将其应用于下一练习将构建的真实代码。

## 提交指令并推送分支

指令文件与存储库中的其他资产一样，应使用与其他项目内容相同的源代码控制方式管理。现在提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端窗口。
2. 在终端中运行以下命令，确认指令更新和辅助函数更改：

   ```bash
   git status
   ```

3. 在终端中暂存并提交指令更新以及 Copilot 为辅助函数基础修改的每个文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示其他支持性更新（例如测试），也应暂存这些文件。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 在终端中将分支推送到存储库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送后，应创建拉取请求并将其关联到待办事项中的文档标准议题。虽然可以手动完成，但 Copilot 可以使用已连接到项目的 GitHub 工具代为处理。

> [!NOTE]
> 本练习是 Copilot 第一次代表你操作 GitHub。项目模板已将 GitHub 工具连接到工作区，无需额外设置；首次使用某个工具时，VS Code可能会提示登录 GitHub。

1. 在 codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat 视图，并确保智能体选择器中已选择 **Agent**。
3. 请 Copilot 查找与更新指令文件相关的议题，并从当前分支创建 PR；PR 应同时说明指令更新和新发布者辅助函数基础：

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 开始查找议题并创建 PR。
5. 收到 **Allow**提示时，审查命令并在适当情况下选择 **Allow**，允许 Copilot 代表你执行 GitHub 操作。
6. PR 创建后，请 Copilot 合并 PR，并将本地分支切回 main：

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 收到允许 GitHub 操作和运行 shell 命令的提示时，审查命令并在适当情况下选择 **Allow**。

你现在已借助 GitHub Copilot 创建并合并了拉取请求！

## 总结与后续步骤

你探索了 Copilot 如何通过此项目中的指令文件获取上下文，然后在 VS Code 中使用 Copilot Chat：

- 发送代码生成提示词，并观察现有指令下的 Copilot 输出；
- 在 `.github/copilot-instructions.md`中添加新的存储库范围标准；
- 重新运行同一个提示词，观察提议的代码采用新标准；
- 将指令更新和辅助函数基础提交到 `main`，以供下一练习构建。

接下来，你将在[智能体模式][next-lesson]中应用这些指令，让 Copilot 在整个代码库中添加新功能。

## 资源

- [用于自定义 GitHub Copilot 的指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 的个人自定义指令][personal-instructions]
- [Awesome Copilot——指令文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
