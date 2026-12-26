---
title: "练习 1 - 自定义指令（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或者 Copilot 应了解某些背景信息，就应确保该上下文可被访问。[指令文件][instruction-files]正是用于提供这些指导，使 Copilot 不仅理解**要做什么**，还理解**应如何完成**。

本练习将：

- 探索项目级上下文、编码准则和文档标准如何通过存储库自定义指令及路径范围指令文件传递给 Copilot；
- 在 `.github/copilot-instructions.md`中添加新的存储库范围标准。

> [!NOTE]
> 与 VS Code 和 CLI 学习路径不同，本练习不会运行前后对比提示词，因为 Copilot 云智能体会在 GitHub 上异步工作，很难实时并排展示效果。稍后审查云智能体创建的拉取请求时，你将看到指令文件产生的影响。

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

## 添加新的存储库标准

下一步是本实验中的唯一编辑操作：添加一项项目范围规则，要求文档以 TSDoc 文档注释和文件级注释头的形式保留在代码中。稍后分配议题时，云智能体会读取并应用这项规则。

在编辑前，先设置一个工作分支（云智能体会读取议题所指向分支中的指令，但仍应整洁提交更改）：

1. 在 codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md`用于向 Copilot 提供项目级信息。下面确保记录存储库编码标准，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements**部分，大约位于第 27 行。注意它记录了项目编码标准，但尚未规定代码内文档，这也是生成的辅助代码没有文档注释的原因。
3. 在现有标准下方添加以下 Markdown 行，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如前一课所示，可在存储库级创建指令（`.github/copilot-instructions.md`）提供全局指导，也可使用 `*.instructions.md`文件为特定语言、文件类型或任务提供指导。对于刚添加的文档注释规则之类的项目范围标准，存储库级文件是合适的位置。

## 提交、推送并合并指令更新

云智能体读取议题所指向分支中的指令文件。当你在下一练习中将议题分配给 Copilot 时，Copilot 会从 `main`创建分支，因此指令更改必须已合入 `main`才能被读取。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud`到 `main`的拉取请求并合并。随后云智能体在下一练习处理分配的议题时会读取这些指令。

> [!TIP]
> 如果希望在本工作坊中直接在 `main`上操作，也可以跳过分支并直接提交到 `main`。保留分支步骤是为了让工作坊接近真实项目中的处理方式。

## 总结与后续步骤

你探索了 Copilot 如何通过此项目中的指令文件获取上下文，并向 `.github/copilot-instructions.md`添加了新的存储库范围标准。本学习路径剩余拉取请求中，云智能体生成的内容将体现该标准。

接下来，[将第一个议题分配给 Copilot 云智能体][next-lesson]。

## 资源

- [用于自定义 GitHub Copilot 的指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot——指令文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
