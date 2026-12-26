---
title: "练习 3 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 中的[自定义智能体][custom-agents-concept]允许你创建专门面向开发工作流中特定任务或领域的 AI 助手。通过在存储库的 `.github/agents`文件夹中定义智能体，可以为 Copilot 提供专注的指令、最佳实践、编码模式和领域知识，引导它更有效地执行特定类型的工作。团队可以将专业知识编入可复用智能体，例如强制遵守 [WCAG][wcag]合规性的无障碍智能体、遵循安全编码实践的安全智能体，或维护一致测试模式的测试智能体。

自定义智能体由项目 `.github/agents`文件夹中的 Markdown 文件或全局 `~/.copilot/agents`中的文件定义。每个文件至少包含 `name`和 `description`的 YAML frontmatter，随后是定义智能体行为、专业能力和指令的 Markdown 提示词。

### 自定义智能体与智能体技能的比较

自定义智能体和[智能体技能][agent-skills-concept]存在一定重叠。两者主要都使用 Markdown 文件定义，并告诉 AI 如何执行操作。最清楚的区分是：**自定义智能体是执行者**，而**技能是工具**。

自定义智能体拥有自己的上下文窗口，并可在工作过程中编排技能乃至其他智能体。在本实验中，无障碍自定义智能体会根据无障碍准则审查并更新站点；它也可能调用拉取请求工作流技能或运行和管理测试的技能。

> [!NOTE]
> 没有唯一的“正确”方式来编写自定义智能体。与任何 AI 工作一样，应通过测试和迭代找到适合环境与场景的方案。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

你将通过自定义智能体了解：

- 自定义智能体如何定义。
- 如何将任务分配给自定义智能体。

## 场景

Tailspin Toys 致力于确保众筹平台对所有用户都可访问，无论用户的视觉能力或偏好如何。最近的反馈显示，一些用户认为当前深色主题因文本与背景对比度不足而难以阅读。为解决这一无障碍问题，设计团队要求实现一个可由用户开关的高对比度模式。

由于无障碍性至关重要，你希望尽快实现该功能。接下来将使用自定义智能体生成相关功能。

## 审查无障碍自定义智能体

项目已为无障碍场景创建了自定义智能体。下面审查其内容，以了解它将如何引导 Copilot。

返回 codespace，然后审查无障碍自定义智能体文件：

1. 打开 `.github/agents/accessibility.md`。
2. 注意其中的 YAML frontmatter，以及 `name`和 `description`字段。

> [!CAUTION]
> 自定义智能体的 frontmatter 中必须包含 `name`和 `description`。

3. 接着浏览并审查以下部分：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript 示例。
   - 常见陷阱和错误列表。

## 创建并分配议题

Mission control 是管理环境中所有智能体任务的中央位置。你可以将任务分配给 Copilot 云智能体、监控任务，甚至重定向任务并提供额外指导。现在先分配创建高对比度模式的任务。

1. 打开你的存储库。
2. 选择 **Issues**选项卡。
3. 选择 **New issue**打开新议题对话框。
4. 选择 **Blank issue**创建新议题。
5. 将 **Title**设置为 `Add high contrast mode to website`。
6. 将 **Description**设置为：

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. 选择 **Create**创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。
9. 从自定义智能体列表中选择 **Accessibility agent**。

    ![云智能体分配界面，突出显示自定义智能体和 Accessibility](../../../_images/ex5-select-custom-agent.png)

10. 选择 **Assign**。
11. Copilot 开始在后台处理任务！

## 总结与后续步骤

本课探索了 GitHub Copilot 中的[自定义智能体][custom-agents]，即针对特定任务和领域定制的专门 AI 助手。通过自定义智能体，你可以将团队的专业知识和标准编入可复用智能体，引导 Copilot 更有效地执行特定类型的工作。

你探索了以下概念：

- 自定义智能体如何定义。
- 如何将任务分配给自定义智能体。

随着 Copilot 开始实现高对比度模式，你现在可以从 mission control [监控并引导智能体会话][next-lesson]。

## 资源

- [关于自定义智能体][custom-agents]
- [为组织准备使用自定义智能体][org-custom-agents]
- [为企业准备使用自定义智能体][enterprise-custom-agents]

---

| [← 上一课：GitHub Copilot 云智能体][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
