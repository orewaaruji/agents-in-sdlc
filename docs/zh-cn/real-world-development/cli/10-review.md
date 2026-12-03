---
title: "第 10 课 - 总结和后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义配置和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已在 Tailspin Toys 的连续工作流中使用 GitHub Copilot CLI。本次你：

- 准备了 Codespace、安装 Copilot CLI、探索项目并找到预先创建的筛选议题。
- 添加了星级评分，在转发的浏览器中检查结果，并手动合并了第一个拉取请求 (PR)。
- 从筛选议题出发，在 Plan 模式中确定方案、在 Autopilot 模式中构建功能，并在 Interactive 模式中审查。
- 使用自定义指令引导智能体，随后自定义现有 `quality-checks` 技能，并使用它运行单元测试、lint 和类型检查。
- 添加了 Playwright 模型上下文协议 (MCP) 服务器，并通过真实浏览器体验筛选功能。
- 创建并选择质量保证 (QA) 自定义智能体，评估需求、覆盖范围、技能结果和浏览器验证证据。
- 审查了完整的筛选功能更改，并授权 Agent Merge 合并筛选 PR。
- 探索了管理上下文、模型、共享和可选云端委派的斜杠命令。

## 你交付的内容

本工作坊包含两个 PR 里程碑，每个里程碑都从更新后的 `main` 创建独立分支：

1. **星级评分：**在游戏卡片上显示现有的 `starRating` 和明确的未评分状态。
2. **筛选功能和质量工作流：**实现筛选功能、更新指令并将其应用于功能、自定义 `quality-checks` 报告、创建 QA 配置文件，并添加相关测试。

从规划筛选功能到创建 PR，你一直使用同一个对话和分支。为简化工作坊，我们将这些更改合并到了一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、亲自使用浏览器检查，以及通过 MCP 让 Copilot 在浏览器中探索。`quality-checks` 技能运行了单元测试、lint 和类型检查，并按新格式报告结果。QA 将这些结果与需求和测试覆盖范围审查结合起来，供 PR 审查参考。

新增测试应解决实际缺口；QA 检查后发现不需要新增测试，也可能是正确的结果。授权合并前，请审查代码和证据；更改后应重新生成受影响的证据。

## 最佳实践

为 Copilot 提供的上下文和工具会影响它的工作。本工作坊中，你更新了指令、自定义了技能、创建了 QA 配置文件并配置了 MCP 服务器。可以在其他对话中复用这些配置，并根据团队需求调整。指令定义标准，技能描述可重复任务，自定义智能体定义专业角色，MCP 服务器连接外部工具。应审查实际更改和工具结果，而不只是智能体的总结。

根据任务选择合适的**模式和模型**。使用 **Plan** 在实现前考虑方案；使用 **Interactive** 跟进聚焦的更改；对于范围明确的任务，可以使用 **Autopilot**。日常编辑可选择更快的模型，复杂任务则选择能力更强的模型。

上下文和基础设施同样重要。清晰说明要构建**什么**、**为什么**需要它以及**如何**实现，会显著影响输出结果。

## 继续探索

你已完成核心工作流。还可以了解一些 CLI 功能：

- 使用 `/review` 让代码审查智能体分析更改。
- 使用 `/rubber-duck` 讨论问题并获取另一种看法。
- 使用 `/fleet` 并行协调独立子任务。
- 使用 `/worktree` 隔离单独任务。
- 使用 `/delegate` 将任务发送给 Copilot 云智能体。

## 下一步

想要更熟练地使用任何工具，最好的办法就是持续实践！将它用于生产代码、兴趣项目，或多年来一直想构建却尚未着手的小应用。与团队分享你的经验，也向团队成员学习。最后，别忘了继续阅读文档。

若要从终端扩展 Tailspin Toys，请继续学习可选的 [Foundry Backer Concierge 系列][foundry]。若要比较其他环境，可以探索 [VS Code 工作坊][vscode]、[GitHub Copilot app 工作坊][app]或 [Copilot 云智能体工作坊][cloud]。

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
