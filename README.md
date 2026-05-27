<h1 align="center">Awesome Codex Skills</h1>

<p align="center">
<a href="https://dashboard.composio.dev/login?utm_source=Github&utm_medium=Youtube&utm_campaign=2025-11&utm_content=AwesomeCodexSkills">

  <img width="1280" height="640" alt="Composio banner" src="https://github.com/ComposioHQ/awesome-codex-skills/assets/100562292/f75c217a-142f-4607-b39e-ea9d05545f19">
</a>
</p>

<p align="center">
  <a href="https://awesome.re">
    <img src="https://awesome.re/badge.svg" alt="Awesome" />
  </a>
  <a href="https://makeapullrequest.com">
    <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  </a>
</p>
<div>
<p align="center">
  <a href="https://twitter.com/composio">
    <img src="https://img.shields.io/badge/Follow on X-000000?style=for-the-badge&logo=x&logoColor=white" alt="Follow on X" />
  </a>
  <a href="https://www.linkedin.com/company/composiohq/">
    <img src="https://img.shields.io/badge/Follow on LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="Follow on LinkedIn" />
  </a>
  <a href="https://discord.com/invite/composio">
    <img src="https://img.shields.io/badge/Join our Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join our Discord" />
  </a>
  </p>
</div>

精选的实用 Codex 技能列表，用于自动化跨 Codex CLI 和 API 的工作流程。


> **想要功能超越文本生成的技能？** Codex 可以发送电子邮件、创建问题、发布到 Slack，并在 1000+ 应用中执行操作。[了解更多 →](./connect/)

---

## 快速开始：为 Codex 添加技能

### 使用技能安装器安装（推荐）

```bash
git clone https://github.com/ComposioHQ/awesome-codex-skills.git
cd awesome-codex-skills/awesome-codex-skills
# 安装一个或多个技能到 $CODEX_HOME/skills（默认为 ~/.codex/skills）
python skill-installer/scripts/install-skill-from-github.py --repo ComposioHQ/awesome-codex-skills --path meeting-notes-and-actions
```

安装程序会获取技能并将其放置在 `$CODEX_HOME/skills/<skill-name>`。重新启动 Codex 以加载新技能。

### 手动安装

1. 将所需的技能文件夹（例如 `./spreadsheet-formula-helper`）复制到 `$CODEX_HOME/skills/`（默认为 `~/.codex/skills/`）。
2. 重新启动 Codex 以加载新的元数据。
3. 在下次会话中，描述任务或提及技能名称；Codex 将根据其 `description` 前置元数据触发匹配的技能。

---

## 目录

- [Bernstein](https://github.com/chernistry/bernstein) - 带有 Codex CLI 适配器的多代理编排器。在隔离的 git worktree 中运行并行 Codex 代理，并带有质量检查门。
- [什么是 Codex Skills？](#what-are-codex-skills)
- [技能](#skills)
  - [开发与代码工具](#development--code-tools)
  - [生产力与协作](#productivity--collaboration)
  - [通信与写作](#communication--writing)
  - [数据与分析](#data--analysis)
  - [元工具与实用程序](#meta--utilities)
- [在 Codex 中使用技能](#using-skills-in-codex)
- [创建技能](#creating-skills)
- [贡献](#contributing)
- [加入社区](#join-the-community)

## 什么是 Codex Skills？

Codex skills 是模块化的指令包，告诉 Codex 如何按照你想要的方式执行任务。每个技能都位于自己的文件夹中，包含一个 `SKILL.md` 文件，其中包含元数据（名称 + 描述）和分步指导。Codex 读取元数据来决定何时触发技能，并仅在触发后才加载主体内容，保持上下文简洁。

## 技能

### 开发与代码工具

- [brooks-lint](https://github.com/hyhmrright/brooks-lint) - 基于六本经典工程书籍的 AI 代码审查，提供衰退风险诊断、书籍引用、严重程度标签和四种分析模式（PR 审查、架构审计、技术债务、测试质量）。安装：`python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py --repo hyhmrright/brooks-lint --path skills/brooks-lint --name brooks-lint`
- [codebase-migrate/](./codebase-migrate/) - 运行大型代码库迁移和多文件重构，支持可审查的批次处理和 CI 验证。
- [codebase-recon](https://github.com/yujiachen-y/codebase-recon-skill) - 分析 git 历史以在阅读任何代码之前了解代码库，通过自动缩放分析识别热点、bug 磁石、关键人员风险、发展势头和高风险文件（热点 ∩ bug-magnet）。安装：`python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py --repo yujiachen-y/codebase-recon-skill --path skills/codebase-recon --name codebase-recon`
- [codex-profiles](https://github.com/Ducksss/codex-profiles) - 使用隔离的 CODEX_HOME 配置文件切换 Codex CLI/Desktop 账户，避免手动复制 `auth.json`，并分离认证、配置、会话、插件和日志状态。
- [create-plan/](./create-plan/) - 快速为编码任务起草简洁的执行计划。
- [deploy-pipeline/](./deploy-pipeline/) - 端到端 Stripe → Supabase → Vercel 发布管道，支持验证和回滚。
- [Emdash Skills](https://github.com/megabytespace/claude-skills) - 14 类自主产品构建操作系统：CF Workers + Hono + Angular + D1 + Stripe。一行提示即可部署 SaaS，包含 94 份参考文档、18 个代理和 Codex 原生 `.agents/skills/` 支持。
- [gh-address-comments/](./gh-address-comments/) - 使用 `gh` 处理当前分支上打开的 GitHub PR 的审查或问题评论。
- [gh-fix-ci/](./gh-fix-ci/) - 检查失败的 GitHub Actions 检查，总结失败原因并提出修复建议。
- [mcp-builder/](./mcp-builder/) - 使用最佳实践和评估工具构建和评估 MCP 服务器。
- [pr-review-ci-fix/](./pr-review-ci-fix/) - 通过 Composio CLI 实现自动化 GitHub/GitLab PR 审查和 CI 自动修复循环。
- [sentry-triage/](./sentry-triage/) - 通过将堆栈帧映射到本地源代码来诊断 Sentry 问题，无需复制粘贴。
- [webapp-testing/](./webapp-testing/) - 运行目标 Web 应用测试并总结结果。
- [AuraKit](https://github.com/smorky850612/Aurakit) - 全能技能框架：46 种模式、23 个子代理、6 层 OWASP 安全、10 个生命周期钩子、约 55% 的 token 节省。安装：`npx @smorky85/aurakit`
- [Vibe-Skills](https://github.com/foryourhealth111-pixel/Vibe-Skills) - Codex 技能治理框架，用于分阶段、测试驱动的工作：将 340+ 技能通过需求冻结、计划批准、执行、验证证据和跨会话记忆进行路由。

### 生产力与协作

- [connect/](./connect/) - 通过 Composio CLI 将 Codex 连接到 1000+ 应用，实现真实操作（Slack、GitHub、Notion 等）。
- [connect-apps/](./connect-apps/) - 为 Claude 连接 Composio CLI，并从 shell 启动应用工作流。
- [issue-triage/](./issue-triage/) - 从终端处理 Linear 或 Jira 待办事项并运行 bug 扫描。
- [linear/](./linear/) - 在 Linear 中管理问题、项目和团队工作流。
- [meeting-insights-analyzer/](./meeting-insights-analyzer/) - 分析会议记录以获取主题、风险和后续行动。
- [meeting-notes-and-actions/](./meeting-notes-and-actions/) - 将会议记录转换为带有决策和负责人标签的行动项摘要。
- [internal-comms/](./internal-comms/) - 撰写内部公告、更新和利益相关者消息。
- [invoice-organizer/](./invoice-organizer/) - 标准化和提取发票数据以进行跟踪和报告。
- [notion-knowledge-capture/](./notion-knowledge-capture/) - 将聊天或笔记转换为结构化的 Notion 页面，并进行正确链接。
- [notion-meeting-intelligence/](./notion-meeting-intelligence/) - 使用 Notion 上下文和 Codex 研究准备会议材料。
- [notion-research-documentation/](./notion-research-documentation/) - 将多个 Notion 来源综合成简报、比较或带引用的报告。
- [notion-spec-to-implementation/](./notion-spec-to-implementation/) - 将 Notion 规范转换为实施计划、任务和进度跟踪。
- [support-ticket-triage/](./support-ticket-triage/) - 对客户支持工单进行分类、确定优先级、给出下一步行动和草拟回复。
- [file-organizer/](./file-organizer/) - 组织、重命名和整理文件，保持工作空间整洁。
- [paperjsx/](./paperjsx/) - 从结构化 JSON 生成 PPTX 演示文稿、DOCX 文档、XLSX 电子表格和 PDF 发票/报告/图表。通过 `@paperjsx/mcp-server` 本地运行 - 无需 API 密钥，无需网络调用。
- [skill-share/](./skill-share/) - 在团队成员之间共享技能和可复用的指令。

### 通信与写作

- [email-draft-polish/](./email-draft-polish/) - 草拟、重写或精简电子邮件，以适应正确的语气和受众。
- [changelog-generator/](./changelog-generator/) - 从提交记录或摘要创建清晰的变更日志。
- [content-research-writer/](./content-research-writer/) - 研究并撰写带有来源引用的内容。
- [novel-writing](https://github.com/wgwtest/novel-writing) - 外部仓库：用于小说规划、章节起草、场景续写和修订的公共 Codex 技能。
- [tailored-resume-generator/](./tailored-resume-generator/) - 根据职位描述定制简历，突出量化影响。

### 数据与分析

- [spreadsheet-formula-helper/](./spreadsheet-formula-helper/) - 编写和调试电子表格公式、数据透视表和数组公式。
- [competitive-ads-extractor/](./competitive-ads-extractor/) - 分析竞争对手广告并提取结构化洞察。
- [datadog-logs/](./datadog-logs/) - 通过 Composio CLI 从 shell 过滤 Datadog 日志，支持 JSON 友好输出和摘要工作流。
- [developer-growth-analysis/](./developer-growth-analysis/) - 分析 Codex 聊天历史以了解编码模式和学习差距。
- [lead-research-assistant/](./lead-research-assistant/) - 研究潜在客户并使用企业数据丰富记录。
- [domain-name-brainstormer/](./domain-name-brainstormer/) - 按照标准和检查条件构思可用的域名。
- [raffle-winner-picker/](./raffle-winner-picker/) - 随机选择获奖者并生成审计友好的日志。
- [langsmith-fetch/](./langsmith-fetch/) - 获取 LangSmith 项目/测试数据进行分析。
- [helium-mcp/](./helium-mcp/) - 通过 MCP 搜索实时新闻并进行偏见评分，获取实时市场数据、ML 期权定价和平衡新闻综合。

### 元工具与实用程序

- [brand-guidelines/](./brand-guidelines/) - 将 OpenAI/Codex 品牌颜色和排版应用于制品。
- [agent-deep-links/](./agent-deep-links/) - 为 Codex、Cursor 和 VS Code 构建和验证深度链接，支持 Slack 安全格式和回退指南。
- [canvas-design/](./canvas-design/) - 生成结构化画布布局和设计制品。
- [image-enhancer/](./image-enhancer/) - 使用可配置预设放大和优化图像。
- [slack-gif-creator/](./slack-gif-creator/) - 为 Slack 生成带字幕和样式的 GIF。
- [theme-factory/](./theme-factory/) - 创建可复用的主题令牌和调色板。
- [video-downloader/](./video-downloader/) - 下载并准备视频以供离线查看。
- [template-skill/](./template-skill/) - 用于构建新技能的入门模板。
- [skill-installer/](./skill-installer/) - 帮助脚本，用于从精选列表或 GitHub 路径安装技能。
- [skill-creator/](./skill-creator/) - 指导如何使用渐进式披露构建有效的 Codex 技能。

## 在 Codex 中使用技能

- 技能位于 `$CODEX_HOME/skills`（默认为 `~/.codex/skills`）。每个子文件夹需要一个带有 `name` 和 `description` 前置元数据的 `SKILL.md`。
- 安装或更新技能后，重启 Codex 以重新加载元数据。
- 在会话中，自然描述任务；Codex 会自动触发描述与请求匹配的技能。如果需要，你也可以通过名称提及技能。
- 要验证安装，列出已安装的技能 (`ls ~/.codex/skills`) 并检查元数据 (`head ~/.codex/skills/<skill>/SKILL.md`)。

## 创建技能

技能布局：

```
skill-name/
├── SKILL.md          # 必需：指令 + YAML 前置元数据
├── scripts/          # 可选：确定性步骤的辅助脚本
├── references/       # 可选：仅在需要时加载的长篇文档
└── assets/           # 可选：输出中使用的模板或文件
```

基本 SKILL.md 模板：

```markdown
---
name: my-skill-name
description: What the skill does and when Codex should use it.
---

# My Skill Name

Clear instructions and steps for Codex to execute the task.
```

最佳实践：

- 保持 `description` 详尽说明触发条件；保持主体专注于执行步骤。
- 使用渐进式披露：将详细参考放在 `references/` 中，仅在需要时从 `SKILL.md` 引用。
- 包含可重复或确定性操作的脚本；说明 Codex 何时应运行它们。
- 避免在技能文件夹中添加额外文档（README、changelog）以保持上下文简洁。

## 贡献

欢迎提交 PR。添加真实、可复用的技能，保持描述准确，并包含所需的脚本或参考资料。如果添加新技能，请确保 `description` 清楚说明何时触发 Codex，并测试元数据是否符合上下文限制。

## 加入社区

- [加入我们的 Discord](https://discord.com/invite/composio) - 与其他开发 Codex 技能的开发者交流。
- [在 X 上关注我们](https://twitter.com/composio) - 获取新技能和功能的更新。
- 有问题？[support@composio.dev](mailto:support@composio.dev)

---

<p align="center">
  <b>加入成千上万正在构建可部署代理的开发者行列</b>
</p>

<p align="center">
  <a href="https://dashboard.composio.dev/login?utm_source=Github&utm_content=AwesomeCodexSkills">
    <img src="https://img.shields.io/badge/Get_Started_Free-4F46E5?style=for-the-badge" alt="Get Started"/>
  </a>
</p>
