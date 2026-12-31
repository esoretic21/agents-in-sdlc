---
title: "练习 1 - 自定义说明（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，或者 Copilot 应该了解一些背景信息，就要确保它可以获取这些上下文。[说明文件][instruction-files]可以提供指导，让 Copilot 不仅了解要做什么，也了解应该如何完成。

本练习将介绍如何：

- 了解存储库自定义说明和路径范围说明文件如何向 Copilot 提供项目上下文、编码指南和文档标准。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 环境不同，本环境不演示使用提示前后的差异。Copilot 云智能体会在 GitHub 议题上异步工作，因此很难实时并排展示其影响。后续练习中审查云智能体生成的拉取请求时，可以观察说明文件的作用。

## 说明文件

### 场景

Tailspin Toys 和其他优秀的开发团队一样，有一套开发实践指南和要求，包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式，并具有现代感。
- 应通过 TSDoc 文档注释为代码补充文档。
- 每个文件开头都应有注释块，说明文件的用途。

通过说明文件，可以确保 Copilot 按照这些实践执行任务。

### 自定义说明

自定义说明为 Copilot 提供上下文和偏好，帮助它了解你的编码风格和要求。你可以通过说明指定编码规范、库以及偏好的注释方式，从而获得更相关的建议和代码片段。可以为整个存储库创建说明，也可以针对特定文件类型创建说明。

说明文件有两种：

- `.github/copilot-instructions.md`：针对存储库中的每个请求发送给 Copilot 的单个说明文件。文件应包含与大多数聊天或 CLI 请求相关的项目级信息，例如技术栈、项目概述、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：可以针对特定任务或文件类型创建这些说明文件，例如 TypeScript、Astro、UI 组件或单元测试。

> [!NOTE]
> 在 IDE 中，说明文件仅用于 Copilot Chat 生成代码，不适用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时都会使用存储库级说明和带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot [还支持其他标准的说明文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理说明文件的最佳实践

完整介绍如何创建说明文件不在本研讨会范围内。示例项目展示了一种具有代表性的方法，主要原则如下：

- 将 `copilot-instructions.md` 中的内容限定为项目级指导，例如项目用途、结构和全局编码标准。
- 使用 `*.instructions.md` 文件为文件类型（单元测试、Astro 组件、数据层）或特定任务提供说明。
- 使用自然语言，让指导清楚易懂，并提供代码应如何编写或不应如何编写的示例。

说明文件没有唯一的编写方式，正如 AI 的使用方式也不止一种。通过实践，你会逐渐找到适合项目的做法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应有完善的说明文件。浏览项目中的说明时，可能会看到针对[界面更新][ui-instructions]和 [Astro][astro-instructions] 等任务的文件。
>
> Copilot 也可以帮助生成说明文件。不同界面的操作方式各不相同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。相关课程会在适当位置介绍这些操作。
>
> 需要模板或入门示例？可以浏览 [awesome-copilot][awesome-copilot]，其中包含说明文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索项目中的自定义说明文件

花点时间阅读存储库附带的说明文件：包括一个核心 `copilot-instructions.md` 和一组适用于不同任务的 `*.instructions.md` 文件。可在编辑器或 GitHub 网页界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览文件，留意项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。注意 **Code standards** 下的 **GitHub Actions Workflows** 子节。这些说明适用于你与 Copilot 的各种交互。
3. 打开 `.github/instructions` 文件夹并浏览其中的文件，留意针对 Astro 文件、Drizzle 数据层、测试等内容的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它使用相对于存储库根目录的 glob 模式指定说明适用的文件。例如，匹配 `**/*.test.ts` 的 TypeScript 测试文件会应用这些说明。
5. 查看项目中有关单元测试的具体说明。
6. 打开 `.github/instructions/drizzle.instructions.md` 并滚动到文件底部。留意指向其他说明文件（例如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以将较大的说明拆分成小型可复用文件，并提供代码示例。链接路径相对于说明文件，而不是存储库根目录。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码标准，但尚未要求代码中包含文档注释。接下来会添加 TSDoc 文档注释和文件头注释的规则。

## 添加新的存储库标准

接下来只需进行一项编辑：添加项目级规则，要求在代码中使用 TSDoc 文档注释和文件级注释。云智能体会在本环境后续练习中处理分配的议题时应用这些规则。

编辑前先创建分支。云智能体会读取议题目标分支中的说明，但仍应将本次更改整理为独立提交：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md` 用于提供项目级信息。现在添加编码标准，以改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，通常位于第 27 行附近。查看其中的编码标准；当前尚未要求在代码中添加文档，这也是生成的帮助函数没有文档注释的原因。
3. 在现有标准下方添加以下 Markdown 内容，要求 Copilot 添加文件头注释和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所述，可以在存储库级文件（`.github/copilot-instructions.md`）中编写全局指导，也可以使用 `*.instructions.md` 文件针对特定语言、文件类型或任务提供指导。存储库级文件适合放置刚添加的文档注释规则等项目标准。

## 提交、推送并合并说明更新

云智能体会从议题目标分支读取说明。在下一练习中将议题分配给 Copilot 时，它会从 `main` 分支创建分支，因此必须先将说明更改合并到 `main`，云智能体才能应用这些更改。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并将其合并。下一练习中，云智能体会读取这些说明。

> [!TIP]
> 如果希望在本研讨会中直接使用 `main` 分支，可以跳过分支步骤并直接提交到 `main`。创建分支是为了演示真实项目中的工作方式。

## 总结与后续步骤

你已了解 Copilot 如何获取项目中的说明文件上下文，并在 `.github/copilot-instructions.md` 中添加新的存储库级标准。在本环境的后续练习中，可以观察云智能体生成的拉取请求如何遵循这些标准。

接下来，将第一个议题[分配给 Copilot 云智能体][next-lesson]。

## 资源

- [用于自定义 GitHub Copilot 的说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot：说明文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
