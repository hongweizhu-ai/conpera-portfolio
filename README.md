# Conpera 项目总览（脱敏版）

Conpera 为使用 Codex、Claude Code 等 AI 编程工具的开发者提供接入服务。Conpera 使用 Sub2API 作为模型网关基础，产品网页、桌面客户端和内容工作流各有自己的模块。

| 公开入口 | 可以看到什么 |
| --- | --- |
| [Conpera 官网](https://conpera.ai/) | 产品定位、接入教程与服务状态入口 |
| [Sub2API 上游](https://github.com/Wei-Shaw/sub2api) · [Conpera 组织的公开 Fork](https://github.com/conpera/sub2api-upstream) | 模型网关的开源基础（LGPL-3.0）；链接指向上游代码及公开 Fork |
| [Conpera Switch](https://github.com/conpera/conpera-switch) · [正式 Release](https://github.com/conpera/conpera-switch/releases/latest) | macOS 客户端，支持账户授权，以及 Codex / Claude Code 本机配置的切换、备份与恢复 |
| [网关补丁与监控（脱敏版）](https://github.com/hongweizhu-ai/conpera-gateway-examples) | Claude Code 单轮参数透传补丁，以及脱敏的 GPT Team / Business 状态汇总代码 |
| [SEO 内容 Agent × DeepEvalOpt](https://github.com/hongweizhu-ai/deepevalopt-java-content) | 从一份母稿到审核与分发准备的工作流，以及用合成样本回放 Agent 发布决策的 Java 评测代码 |

## 代表设计

- **接入可撤回**：Switch 把配置备份和恢复放进切换流程，用户可以回到原机配置。
- **审核绑定稿件**：内容 Agent 维护一份母稿，核对当前版本获批后才准备分发。
- **发布决策可以回放**：DeepEvalOpt 用程序检查动作和格式，将误发建议单独标记；模型裁判用于辅助分析。

本页为脱敏的公开项目索引，相关实现与运行说明见上方各入口。
