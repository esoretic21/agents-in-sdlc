---
title: "练习 5：迭代改进 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作

在整个实验中，你与 GitHub Copilot 一起完成了多个改善用户体验和添加功能的任务。你要求 Copilot 为代码添加文档、构建供设计团队迭代的相关游戏功能，以及实现包括高对比度和浅色模式切换在内的无障碍功能。现在检查代码更改，并在需要时向 Copilot 提供反馈，改进其工作。

### 场景

如前所述，加入生成式 AI 并不会改变软件设计和 DevOps 的基本原则。我们仍应审查生成的代码，并遵循常规 DevOps 流程。现在，在让其他团队成员参与审查前，先检查 GitHub Copilot 提出的文档、相关游戏功能和无障碍功能更改。

## 安全与 GitHub Copilot 云智能体

Copilot 云智能体会在没有监督的情况下异步工作，因此需要安全限制以确保操作安全，其中包括：

- Copilot 仅有存储库的读取权限，以及对其代码分支的写入权限。
- 云智能体在 GitHub Actions 中运行，并在单独的临时环境中工作。
- 任何 GitHub Actions 工作流都必须经过人工批准后才能运行。
- 默认情况下，[对外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，MCP 服务器也包括在内。

## 审查生成的文档

先检查 GitHub Copilot 云智能体创建的第一个拉取请求 (PR)：为代码添加文档。此处将通过 GitHub.com 的标准 PR 界面完成审查。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认只能有限访问外部资源，包括外部 MCP 服务器调用。你可以选择[自定义或禁用 Copilot 云智能体防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests**，打开拉取请求列表。
3. 打开标题类似 **Add missing documentation** 的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求标题中会包含 **[WIP]**。此时请等待 Copilot 完成。可能需要几分钟，可以趁此机会休息一下或回顾已学内容。

4. PR 准备就绪后，选择 **Files changed** 选项卡并审查更改。

   ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 检查更新后的代码，其中应包含新建的 TSDoc 文档注释等内容。具体更改可能有所不同。查看时，留意 TSDoc 文档注释、TypeScript 规范和文件头注释。这些要求来自练习 2 开始时查看的自定义说明文件。
6. 审查更新并确认无误后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流等待批准的提示。
8. 如果工作流正在等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 工作流应会出现在拉取请求的检查部分。如果一切正常，单个 Astro 应用的项目检查会通过。可能需要几分钟。

## 向 GitHub Copilot 请求更改

与 Copilot 协作并非单向流程。你可以像提及其他团队成员一样，在拉取请求评论或代码行内评论中提及 Copilot。Copilot 会读取评论，并启动新会话来处理请求。由于结果具有不确定性，无法提供固定的提示内容。可以要求 Copilot：

- 在每个代码文件顶部添加简短说明文件用途的注释块。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，介绍 Astro 应用的结构。

1. 添加评论并像提及其他用户一样标记 **@copilot**，要求它修改生成的文档。可以使用上述建议，也可以提出其他文档改进请求。
2. 选择 **View Session**，查看 Copilot 如何处理任务。注意 Copilot 会启动新会话来进行更新。
3. 可选择 **Back to pull request** 返回拉取请求。

   ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，PR 中会出现新的提交。
5. 选择 **Files changed** 选项卡审查更改。

可以继续迭代，直到满意为止。满意后，可以将 PR 从草稿状态改为准备审查，然后合并到 main 分支。

![将 PR 标记为准备就绪](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

返回 Copilot 为解决“在游戏详情页显示相关游戏”议题而创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Show related games on the game details page** 的 PR。
4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 确认更改无误后，返回 **Conversation** 选项卡并向下滚动。
6. 查看是否有工作流等待批准的提示。
7. 如果工作流正在等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. 工作流应会出现在拉取请求的检查部分。如果一切正常，单个 Astro 应用的项目检查会通过。可能需要几分钟。
9. **可选：** 可以在 Codespace 中切换到此分支，手动测试相关游戏功能。打开 Codespace 终端并运行以下命令，将 `<branch-name>` 替换为 Copilot 创建的分支名，例如 **copilot/fix-8**：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot 已构建相关游戏功能。与之前一样，可以通过迭代方式请求云智能体改进，例如调整显示的相关游戏数量，或要求它补充文件头和 TSDoc 文档注释（请记住，此议题分配时还没有更新自定义说明）。在 **Conversation** 选项卡中添加评论即可提出请求，Copilot 会看到评论并启动新会话。

## 审查无障碍功能

最后，审查使用无障碍访问自定义智能体实现的功能。该 PR 应包含练习 3 中分配的高对比度模式，以及练习 4 中在任务控制中心追加请求的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Add high contrast mode to website** 的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 标题中会包含 **[WIP]**。此时请等待 Copilot 完成，可能需要几分钟。

4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查实现时，特别留意：
   - 用于切换模式的 UI 组件。
   - 用于保存用户偏好的本地存储。
   - 高对比度和浅色模式的 CSS 或样式更改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。
6. 确认更新无误后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流等待批准的提示。
8. 如果工作流正在等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 工作流应会出现在拉取请求的检查部分。如果一切正常，单个 Astro 应用的项目检查会通过。可能需要几分钟。
10. **可选：** 可以在 Codespace 中切换到此分支，手动测试无障碍功能。打开终端并运行以下命令，将 `<branch-name>` 替换为 Copilot 创建的分支名：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，并在浏览器中测试高对比度和浅色模式切换功能，确认功能正常且页面重新加载后仍会保留用户偏好。

注意无障碍访问自定义智能体如何引导 Copilot 按照最佳实践实现这些功能。如果发现无障碍问题或改进机会，可以像处理之前的 PR 一样，在评论中标记 **@copilot** 请求更新。

## 可选练习：继续委派任务

云智能体适合处理真实待办事项，让你可以转而做其他工作。可以在存储库中创建更多议题并分配给 Copilot，培养这种工作习惯。以下是一些想法：

- 在游戏详情页中创建支持者意向表单。
- 为游戏列表页添加分页。
- 为数据访问帮助函数添加输入验证和错误处理。

## 总结

你已完成云智能体环境中的所有练习。课程中，你：

- **检查了存储库附带的自定义说明文件**，以便稍后观察云智能体如何应用这些说明。
- **将议题分配给 Copilot 云智能体**，并观察它如何设置环境、规划任务并异步执行。
- **创建并使用了无障碍访问自定义智能体**，添加高对比度和浅色模式切换功能。
- **使用 Copilot agents 页面作为任务控制中心**，监控并引导正在运行的无障碍访问会话。
- **审查并迭代改进了云智能体创建的拉取请求**，通过标记 `@copilot` 请求更改并批准工作流。

## 回顾与后续步骤

云智能体环境中的练习已完成。若要继续探索，其他环境可以补充你在这里学到的内容：

- 🖥️ **[VS Code 环境](../../vscode/)** — 直接在 IDE 中体验 Copilot Chat 智能体模式和 MCP 集成。
- 💻 **[CLI 环境](../../cli/)** — 在终端中交付两项经过审查的更改，体验 Plan 和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云智能体桥接功能。

你也可以在自己的存储库中尝试以下做法：

- 将重构或测试覆盖率议题分配给云智能体。
- 为其他领域创建自定义智能体。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
