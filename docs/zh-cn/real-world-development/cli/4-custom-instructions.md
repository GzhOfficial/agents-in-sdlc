---
title: "第 4 课 - 使用自定义指令引导 Copilot"
description: "探索存储库指令，添加文档标准，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，应让 Copilot 能随时获取相应指导。[指令文件][instruction-files]不仅说明需要什么代码，还说明代码应如何组织。筛选功能现已构建完成，接下来你将探索 Copilot 使用的指令、添加文档标准，并将其应用于代码。

本课将介绍如何：

- 探索存储库指令和路径范围指令文件如何传递给智能体。
- 更新指令文件以确保遵循编码标准。
- 查看指令文件对代码的影响。

## 场景

与优秀开发团队一样，Tailspin Toys 制定了一组开发实践准则和要求，其中包括：

- 注释应说明意图和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 记录用途、参数和返回值，并在存在可注入的 `db` 参数时予以说明。
- 可复用的 Astro 组件应记录其 `Props` 约定，并在相关代码更改时同步更新注释。
- 应保留现有的格式化和 lint 指导。

通过指令文件，你可以确保 Copilot 获得正确的信息，以符合上述实践完成任务。

## 指令文件

自定义指令允许你向 Copilot 提供上下文和偏好，使其更好地理解你的编码风格和要求。借助这项强大功能，你可以引导 Copilot 提出更相关的建议和代码片段。你可以指定首选编码约定、库，以及希望代码中包含的注释类型。你可以为整个存储库创建指令，也可以为特定类型的文件提供任务级上下文。

指令文件分为两类：

- `.github/copilot-instructions.md`：针对存储库的每个请求都会发送给 Copilot 的单个指令文件。此文件应包含项目级信息，涵盖大多数请求都适用的上下文。
- `.github/instructions/*.instructions.md`：针对特定语言、文件类型或任务提供指导。

> [!NOTE]
> 其他指令格式及支持情况因环境而异。依赖特定格式前，请查阅[自定义指令支持参考][custom-instructions-support]。

## 探索此项目中的自定义指令文件

初始项目已包含一组指令文件。进行更改前，先探索现有内容并查看其效果。

1. 返回 Codespace。
2. 在 Codespaces 编辑器中打开 `.github/copilot-instructions.md`，不要在终端中打开。
3. 浏览该文件，注意项目的简要说明及其编码指导。这些指令适用于此存储库中的所有 Copilot 交互。
4. 打开 `.github/instructions`文件夹并浏览其中的文件。注意其中包含 Astro 文件、Drizzle 数据层、测试等方面的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo`字段，它设置了一个 glob，用于确定指令适用的文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，并注意它指向其他指令文件及现有项目文件的链接。这样可以将较大的指令集拆分为较小的可复用文件，并让 Copilot 遵循已存在的示例。

## 更新指令文件以符合团队指导

现有文件是良好的起点，但仍有缺口。现在修改核心 `copilot-instructions.md` 文件，确保为新生成的 TypeScript 添加 TSDoc 注释。

1. 在 `.github/copilot-instructions.md`中找到标题为 **Code formatting guidance** 的部分，该部分大约位于第 35 行。
2. 将以下内容添加为最后一个项目符号：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存！

## 使用更新后的指导

Copilot CLI 会在对话开始时加载存储库指令。保存更新后的指令后，退出并恢复筛选对话，以便 Copilot 在保留功能上下文的同时使用新指导。

1. 如果筛选对话仍在打开状态，输入 `/exit`关闭它。Copilot CLI 会自动保存对话。
2. 从位于 `game-filters-cli` 分支上的存储库根目录恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果收到提示，请选择筛选对话，并确认已检出 `game-filters-cli` 分支。
3. 请 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`并阅读已更改的 TypeScript 文件。注意新生成的 TSDoc 注释，并确认它们准确说明了代码。

## 总结与后续步骤

你探索了 Copilot CLI 如何通过指令文件获取上下文，并将新标准应用于功能。具体而言，你：

- 探索了存储库指令和路径范围指令文件如何传递给智能体。
- 更新了指令文件以确保遵循编码标准。
- 查看了指令文件对代码的影响。

接下来，你将[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保持续运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot——指令文件集合及更多资源][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
