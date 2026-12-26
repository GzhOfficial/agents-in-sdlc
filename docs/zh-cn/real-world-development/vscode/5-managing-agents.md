---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

将 GitHub Copilot 设置为智能体模式后，它会自主工作：探索代码库、提出更改、编辑文件并运行命令。由于这些工作会在你的机器上实时发生，VS Code 中的 Copilot Chat 会实时显示每次工具调用和文件编辑。你可以内联审查每个差异，接受或拒绝单个更改，并通过后续提示继续引导对话，以改进或扩展工作，而无需离开编辑器。

本练习将介绍如何：

- 实时监控无障碍智能体的工作。
- 审查并接受提议的文件编辑。
- 在会话中途引导智能体添加浅色模式切换，并与高对比度模式并存。

## 场景

你在[练习 4][previous-lesson]中使用的无障碍自定义智能体正在实现高对比度模式。工作进行时，设计团队提出了额外请求：也希望为默认主题偏暗的用户添加浅色模式切换。无需从头开始新对话，你可以继续引导现有会话来扩展工作。

## 监控 Copilot 的进度

Copilot Chat 视图会显示智能体执行的每一步，包括探索的文件、运行的命令和提议的编辑。每项文件编辑都会以内联方式显示差异以及 **Keep** / **Undo**控件。

1. 返回练习 4 使用的 Copilot Chat 视图。
2. 智能体工作时，滚动聊天记录查看每次工具调用的结果。你会看到文件读取、文件编辑以及要求运行的终端命令。
3. 当智能体提议文件编辑时，差异会以内联方式出现：
    - 选择 **Keep**接受更改。
    - 选择 **Undo**撤销更改，让智能体重新尝试。
4. 也可打开聊天顶部的 **Files changed**指示器，查看此会话中智能体修改的完整工作集。

> [!NOTE]
> 如果工具调用要求权限（例如运行终端命令），智能体会暂停并显示 **Allow**提示。只批准你认可的命令。

5. 等待智能体完成高对比度模式实现。此时应能看到总结其更改的最终消息。

## 引导智能体添加浅色模式

高对比度模式已经就位，现在继续同一对话，添加浅色模式切换。由于继续使用同一个聊天会话，智能体会保留先前工作中的所有上下文，包括它修改的组件、使用的样式方式以及设置的 local storage 模式。

1. 在 Copilot Chat 输入框中发送以下后续提示词：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 智能体会从当前状态继续，探索已完成的更改，并提议浅色模式的新增内容。
3. 与审查高对比度模式时一样，审查每项新编辑。对每个差异使用 **Keep**或 **Undo**。
4. 如果智能体朝你不希望的方向推进，例如尝试以不合适的方式重构切换 UI，可使用聊天输入框旁的 **Stop**按钮停止它，然后发送澄清后续消息。

> [!TIP]
> 引导进行中的会话比重新开始更快。可使用后续提示请求调整（例如“简化 CSS——使用 CSS变量，不要重复定义选择器”）、纠正方向（例如“不添加第三个切换，将浅色模式整合到现有设置面板中”），或扩展范围（例如“也为两个切换添加键盘快捷键”）。

## 审查工作集

提交工作前，快速检查智能体修改的全部内容。

1. 在 VS Code 中打开 **Source Control**视图。
2. 审查全部已更改文件。应能看到对 Astro 组件、样式和相关测试的更新。
3. 打开几项已更改的文件并浏览差异。确认其中体现了自定义智能体的无障碍模式，包括 ARIA 属性、键盘导航、语义化 HTML 和 local storage持久化。
4. 确认无误后，在 Source Control 面板中暂存并提交更改。将在[下一课][next-lesson]发布这些更改。

## 总结与后续步骤

你使用 Copilot Chat 智能体模式监控并引导了进行中的会话：随着每项文件编辑出现进行审查，接受或拒绝更改，并发送后续提示在不丢失上下文的情况下扩展工作。

本课中，你探索了：

- 实时监控智能体工作。
- 接受或拒绝单个文件编辑。
- 使用后续提示在会话进行中引导智能体。

在[下一课][next-lesson]中，你会将无障碍工作发布为拉取请求，并审查本地自定义智能体在整个实验中产生的更改。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用智能体模式][agent-mode]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
