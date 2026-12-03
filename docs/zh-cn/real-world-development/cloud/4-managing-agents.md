---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两次练习中，你让 Copilot 云智能体处理了三个独立任务，用于改进用户体验和添加功能。云智能体虽然可以异步、自主地工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个控制中心，可以查看所有创建了未关闭拉取请求 (PR) 的智能体任务，了解已执行的操作，也可以引导正在进行的会话。

本课将学习如何：

- 浏览智能体页面，监控云智能体任务。
- 引导正在进行的会话，请求添加其他功能。

## 场景

将任务分配给智能体以创建高对比度模式后，团队意识到也可以顺便添加浅色模式。既然正在更新网站样式并添加切换功能，将此功能一并纳入就很合理。现在，你要引导智能体，确保它同时添加浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

查看当前分配给 Copilot 云智能体的所有任务的状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主窗格和左侧窗格中的任务列表。你应能看到分配给 Copilot 的任务，包括：
    - 更新代码文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的步骤，包括：
    - 从仓库检出代码。
    - 为 Copilot 创建运行环境。
    - 设置 MCP 服务器。
    - 执行完成所分配任务所需的其他操作。

> [!NOTE]
> 具体步骤会根据 Copilot 当前的工作状态和采用的方法而有所不同。

4. 留意右侧显示的 PR 窗格。在此处可以查看 PR 和更改的文件，以便进一步监控。

## 引导云智能体

现在已经查看了正在进行的任务，可以在智能体处理高对比度模式时，请求 Copilot 同时添加浅色模式切换开关。

1. 选择与添加高对比度模式相关的会话。会话标题取决于 Copilot 使用的名称以及任务当前的状态。

    ![控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它显示设置已完成并开始执行任务。出现类似下方的消息时，就表示已开始处理。
3. 在 **Steer active session while Copilot is working** 对话框中，输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中的云智能体任务屏幕截图，突出显示 Steer active session while Copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认收到提示，并将其纳入工作流程。

## 让 Copilot 继续工作

与之前一样，Copilot 会继续处理更新后的任务！完成收到消息时正在执行的步骤后，它会将新请求纳入工作流程。

和之前一样，这需要几分钟。你可以利用这段时间回顾目前学到和探索的内容。

## 总结和后续步骤

本课介绍了 Copilot 智能体页面，这是监控和引导 GitHub Copilot 云智能体任务的中心位置。你可以使用此控制中心跟踪所有正在进行和已完成的任务、审查处理过程，并重定向正在运行的任务以调整范围或补充指导。

本课学习了以下内容：

- 使用控制中心和智能体页面监控云智能体任务。
- 重定向正在进行的会话，请求添加其他功能。

Copilot 正在完成功能实现，接下来请[迭代改进 Copilot 创建的拉取请求][next-lesson]。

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
