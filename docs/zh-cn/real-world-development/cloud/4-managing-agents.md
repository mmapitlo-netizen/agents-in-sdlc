---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两课中，你让 Copilot 云智能体处理了三个不同任务，以改进用户体验并添加功能。云智能体可以异步自主工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。你可以在这个任务控制中心查看所有包含未关闭拉取请求 (PR) 的智能体任务，检查执行情况，也可以在会话进行时提供指导。

本课将：

- 探索智能体页面，监控云智能体任务。
- 在会话进行时提出新要求，引导智能体继续工作。

## 场景

团队要求智能体创建高对比度模式后，发现也可以同时添加浅色模式。由于智能体已经在更新网站样式并添加切换功能，将浅色模式一并纳入是合理的。你将指导智能体，同时实现浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

查看当前分配给 Copilot 云智能体的任务状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主区域和左侧区域中的任务列表。列表中应包含你分配给 Copilot 的任务，例如：
   - 为代码库补充文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，其中可能包括：
   - 从存储库检出代码。
   - 为 Copilot 创建工作环境。
   - 设置 MCP 服务器。
   - 执行完成所分配任务所需的各项操作。

> [!NOTE]
> 实际列出的步骤会因 Copilot 当前的工作状态和采用的方案而异。

4. 同时留意右侧显示的拉取请求 (PR) 面板。在这里可以查看 PR 和已更改的文件，进一步监控工作进度。

## 引导云智能体

现在已经了解当前正在执行的任务，接下来要求 Copilot 在实现高对比度模式时也添加浅色模式。

1. 选择涉及高对比度模式的会话。具体标题取决于 Copilot 使用的名称和当前工作状态。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，等到它完成设置并开始工作。出现类似下方的消息时，就表示已经开始。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示词：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中的云智能体任务截图，其中高亮显示 Steer active session while Copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示词。
5. 留意 Copilot 如何确认收到提示词，并将它纳入工作流程。

## 让 Copilot 继续工作

与之前一样，Copilot 会继续处理更新后的任务！它会先完成发送消息时正在执行的步骤，再将新要求加入工作流程。

这可能还需要几分钟。可以利用这段时间回顾到目前为止的学习内容。

## 总结与后续步骤

本课介绍了 Copilot 智能体页面，也就是监控和指导 GitHub Copilot 云智能体任务的中心位置。在这里可以跟踪所有正在进行和已完成的任务、审查正在执行的工作，也可以在会话进行时重定向任务或补充指导。

本课介绍了以下概念：

- 使用任务控制中心和智能体页面监控云智能体任务。
- 在会话进行时重定向任务，要求添加其他功能。

Copilot 正在完成无障碍功能，接下来可以[迭代改进它创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
