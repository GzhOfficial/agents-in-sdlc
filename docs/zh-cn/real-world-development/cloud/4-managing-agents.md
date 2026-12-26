---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几个练习中，你让 Copilot 云智能体承担了三项任务，分别用于改善用户体验和添加功能。虽然云智能体按异步自主方式运行，监控这些任务仍然非常重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。从这里可以看到所有存在开放拉取请求 (PR) 的智能体任务，还可以查看已执行的操作，并重定向进行中的会话以提供指导。

本课将介绍如何：

- 在智能体页面上监控云智能体任务。
- 引导进行中的会话以请求其他功能。

## 场景

在分配智能体创建高对比度模式后，团队认为此时也应添加浅色模式。由于工作已经涉及更新站点样式并添加切换功能，因此将这项功能纳入其中是合理的。你希望引导智能体的工作，让它同时添加浅色模式和高对比度模式。

## 审查 Copilot 云智能体任务

下面查看分配给 Copilot 云智能体的所有任务的当前状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 注意主面板和左侧面板中的任务列表。你应能看到已分配给 Copilot 的任务，包括：
    - 更新代码库文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务。审查 Copilot 已执行的任务，可能包括：
    - 从存储库检出代码。
    - 为 Copilot 创建工作环境。
    - 设置 MCP 服务器。
    - 执行完成分配任务所需的各个步骤。

> [!NOTE]
> 列出的具体步骤会因 Copilot 当前工作状态及所采用的方法而有所不同。

4. 注意右侧出现的拉取请求 (PR) 面板。可借此查看 PR 和已更改文件，以便进一步监控。

## 引导云智能体

既然已看到活动任务，下面请 Copilot 在实现高对比度模式的同时添加浅色模式切换。

1. 选择与添加高对比度模式对应的会话。具体标题会因 Copilot 使用的名称和工作状态而有所不同。

    ![mission control 中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它表示已完成设置并开始工作。看到类似下面的消息时，即表示已进入工作阶段。
3. 在 **Steer active session while Copilot is working**对话框中添加以下提示词：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中的云智能体任务，突出显示 steer active session while copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd>发送提示词。
5. 注意 Copilot 如何确认提示，并将它纳入工作流程。

## 让 Copilot 完成工作

与之前一样，Copilot 将处理更新后的任务！它会在发送消息时正在执行的步骤完成后，将新请求纳入工作流程。

与之前一样，这可能需要几分钟时间；可以借此暂停并回顾迄今学到和探索的内容。

## 总结与后续步骤

本课探索了 Copilot 智能体页面，即监控和引导 GitHub Copilot 云智能体任务的中央枢纽。借助这套 mission control，你可以跟踪所有进行中和已完成的任务、审查正在执行的工作，甚至重定向进行中的任务以调整范围或提供更多指导。

你探索了以下概念：

- 使用 mission control 和智能体页面监控云智能体任务。
- 重定向进行中的会话以请求其他功能。

随着 Copilot 完成无障碍功能的实现，接下来可关注如何[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
