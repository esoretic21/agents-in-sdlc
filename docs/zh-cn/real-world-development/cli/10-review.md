---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义功能和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已在 Tailspin Toys 的完整工作流中使用 GitHub Copilot CLI。你：

- 准备了 Codespace、安装了 Copilot CLI、探索了项目，并找到了预置的筛选议题。
- 添加了星级评分，在转发的浏览器中审查结果，并手动合并了第一个拉取请求 (PR)。
- 从筛选议题开始，在 Plan 模式下定义方案、在 Autopilot 模式下实现，并在 Interactive 模式下审查。
- 使用自定义说明指导智能体，自定义现有的 `quality-checks` 技能，并使用它运行单元测试、lint 和类型检查。
- 添加了 Playwright Model Context Protocol (MCP) 服务器，并在真实浏览器中体验筛选功能。
- 创建并选择了质量保证 (QA) 自定义智能体，用于评估需求、覆盖率、技能结果和浏览器证据。
- 审查了完整的筛选功能，并授权 Agent Merge 处理筛选 PR。
- 探索了用于管理上下文、模型、共享和可选云委派的斜杠命令。

## 交付的更改

本研讨会包含两个 PR 里程碑，每个都基于更新后的 `main` 分支单独创建：

1. **星级评分**：在游戏卡片上显示现有的 `starRating`，并明确标记未评分状态。
2. **筛选和质量工作流**：实现筛选功能、更新说明并将其应用于功能、自定义 `quality-checks` 报告、创建 QA 配置文件，并添加相关测试。

从规划筛选功能到打开 PR，你始终使用同一个对话和分支。为了简化研讨会流程，我们将这些工作合并到一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：运行自动化测试、亲自在浏览器中检查，以及通过 MCP 让 Copilot 探索浏览器。`quality-checks` 技能运行单元测试、lint 和类型检查，并使用你创建的新格式报告结果。QA 会在 PR 创建前结合这些结果，审查需求和测试覆盖率。

新增测试应弥补真实缺口；如果 QA 运行后确认无需新增测试，也可能是正确结果。授权合并前，请审查代码和证据。更改代码后，重新获取受影响的验证证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响其工作。在本研讨会中，你更新了说明、自定义了技能、创建了 QA 配置文件，并配置了 MCP 服务器。可以在不同对话中复用这些自定义内容，并根据团队需求调整。说明用于制定标准，技能描述可重复任务，自定义智能体定义专业角色，MCP 服务器连接外部工具。请审查实际更改和工具结果，而不只是智能体的总结。

根据任务选择合适的**模式和模型**。使用 **Plan** 在构建前思考方案，使用 **Interactive** 处理需要专注且持续参与的更改，使用 **Autopilot** 处理范围明确的任务。日常编辑可选择速度更快的模型，复杂工作则可选择能力更强的模型。

与基础设施同样重要的是上下文。清晰说明希望构建的内容、原因和方式，会显著影响结果。

## 继续探索

你已完成核心工作流，还可以了解以下 CLI 功能：

- `/review`：让代码审查智能体分析更改。
- `/rubber-duck`：讨论问题并获得不同视角。
- `/fleet`：协调相互独立的并行子任务。
- `/worktree`：隔离单独任务。
- `/delegate`：将任务发送给 Copilot 云智能体。

## 后续步骤

提升工具使用能力的最佳方式就是持续使用它。可以用它编写生产代码、开发个人项目，也可以实现那个想了很久却一直没动手的小应用。与团队分享经验，也向他人学习。别忘了继续查阅文档。

如果想在终端中扩展 Tailspin Toys，可以继续学习可选的 [Foundry Backer Concierge 系列][foundry]。如需比较其他环境，请探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot 云智能体研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
