---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，你让 Copilot 云智能体执行了三个独立任务，以改善用户体验并添加功能。云智能体虽然可以异步、自主地工作，但监控这些任务仍然很重要。

有多种工具可用于管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心，你可以查看所有具有未关闭拉取请求 (PR) 的智能体任务、了解已执行的操作，也可以引导正在运行的会话。

本课将介绍如何：

- 使用智能体页面监控云智能体任务。
- 引导正在运行的会话，要求它添加其他功能。

## 场景

将高对比度模式任务分配给智能体后，团队意识到同时添加浅色模式也是好时机。既然已经要更新网站样式并添加切换功能，就可以顺便实现该功能。你将引导智能体，让它同时添加浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

查看分配给 Copilot 云智能体的所有任务的当前状态。

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主窗格和左侧窗格中的任务列表。应能看到已分配给 Copilot 的任务，包括：
   - 更新代码库文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，审查 Copilot 已执行的操作。这些操作可能包括：
   - 从存储库检出代码。
   - 为 Copilot 创建环境。
   - 设置 MCP 服务器。
   - 执行完成任务所需的其他步骤。

> [!NOTE]
> 显示的具体步骤会因 Copilot 的工作进度和处理方式而异。

4. 同时查看右侧显示的拉取请求 (PR) 窗格，以监控 PR 和已更改文件。

## 引导云智能体

现在已了解活动任务，可以让 Copilot 在处理高对比度模式时同时添加浅色模式切换功能。

1. 选择与添加高对比度模式有关的会话。具体标题会因 Copilot 使用的名称和当前工作状态而异。

   ![任务控制中心中的无障碍访问会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它完成环境设置并开始工作。此时会显示类似以下内容的消息。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![智能体页面中的云智能体任务，突出显示“Steer active session while Copilot is working”对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 如何确认收到提示，并将其纳入工作流程。

## 让 Copilot 完成工作

和之前一样，Copilot 会处理更新后的任务。收到消息时，它会先完成当前步骤，然后将新请求整合到工作流中。

这需要几分钟，可以利用这段时间回顾目前学到和探索的内容。

## 总结与后续步骤

本课介绍了 Copilot agents 页面，它是监控和引导 GitHub Copilot 云智能体任务的中心。你可以通过此任务控制中心跟踪所有活动和已完成的任务、审查正在进行的工作，并重定向进行中的任务以调整范围或提供更多指导。

本课介绍了以下概念：

- 使用任务控制中心和智能体页面监控云智能体任务。
- 重定向正在运行的会话，以要求添加其他功能。

Copilot 正在完成无障碍功能。接下来，[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
