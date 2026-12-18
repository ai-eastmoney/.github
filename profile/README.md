<div align="center">

<h1><img src="./mx-logo.png" width="30" height="30" align="absmiddle" alt=""> 东方财富 · 妙想</h1>

**Powering AI-native investment research.**

妙想大模型 · 妙想问答 · 妙想 Work · AI 研究员 · 开发者生态

[![妙想官网](https://img.shields.io/badge/Miaoxiang-官方网站-245BDB?style=flat-square)](https://ai.eastmoney.com/)
[![妙想 MCP](https://img.shields.io/badge/MCP-产品主页-087E8B?style=flat-square)](https://ai.eastmoney.com/mxmcp)
[![妙想 Skills](https://img.shields.io/badge/Skills-技能中心-6546C6?style=flat-square)](https://ai.eastmoney.com/skills)
[![GitHub Repos](https://img.shields.io/badge/GitHub-开源项目-1F2328?style=flat-square)](https://github.com/orgs/ai-eastmoney/repositories)

[生态全景](#miaoxiang-ecosystem--妙想生态全景) · [核心价值](#why-miaoxiang--核心价值) · [快速接入](#quick-start--开发者快速接入) · [English](#english)

</div>

---

**东方财富妙想（Eastmoney Miaoxiang）官方开源与开发者组织。** 依托自研**妙想金融大模型**与 **[Choice 金融数据底座](https://choice.eastmoney.com/)**，我们将覆盖问答、工作台与深度研究的智能投研能力，以标准化的 **MCP** 与 **Agent Skills** 形态开放给全球开发者与 AI 客户端。

## Miaoxiang Ecosystem · 妙想生态全景

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./architecture-light.svg">
    <img src="./architecture-light.svg" alt="东方财富 · 妙想全景架构图" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://ai.eastmoney.com/">妙想问答</a> ·
  <a href="https://ai.eastmoney.com/work">妙想 Work</a> ·
  <a href="https://ai.eastmoney.com/experts">妙想专家</a> ·
  <a href="https://ai.eastmoney.com/research">AI 研究员</a> ·
  <a href="https://choice.eastmoney.com/">Choice 金融数据</a> ·
  <a href="https://github.com/ai-eastmoney/EastmoneyMCP">EastmoneyMCP</a> ·
  <a href="https://github.com/ai-eastmoney/EastmoneySkills">EastmoneySkills</a>
</p>

## Why Miaoxiang · 核心价值

- **金融级数据底座，降低模型幻觉**：直连 [Choice 金融数据](https://choice.eastmoney.com/) 体系，严格对齐报告期、复权方式与财务指标口径，为分析与决策提供确定性的行情、财务、估值与宏观数据输入。
- **数据与资讯联动，结论全程可溯源**：将结构化取数与公告、卖方研报、实时新闻联合检索，保留数据日期与原文来源，使每一次选股、对比与个股诊断有据可查、可复核。
- **从即时问答到深度投研的全流程协同**：贯通 **[妙想问答](https://ai.eastmoney.com/)**、**[妙想 Work](https://ai.eastmoney.com/work)** 与 **[妙想专家](https://ai.eastmoney.com/experts) / [AI 研究员](https://ai.eastmoney.com/research)**，覆盖日常行情洞察、复杂任务交办、研报框架复现与可刷新数据底稿生成。
- **MCP 与 Skills 双层开放，开箱即用**：以 **MCP** 暴露标准化金融原子工具，以 **Agent Skills** 沉淀可复用投研方法论，开发者无需重复封装底层接口即可接入 Codex、Claude Code、Cursor 等主流客户端。

## Quick Start · 开发者快速接入

面向 `Codex` · `Claude Code` · `Cursor` 及任意 MCP 兼容客户端，提供 **MCP 工具协议**与 **Agent Skills 技能包**两种开放接入方式：

| 开源项目 | 定位 | 核心能力 | 入口 |
| --- | --- | --- | --- |
| **[EastmoneyMCP](https://github.com/ai-eastmoney/EastmoneyMCP)** | 标准化金融工具协议 | 股票/基金/债券/宏观取数、多条件选股、公告/研报/新闻检索 | [产品主页](https://ai.eastmoney.com/mxmcp) · [接入指南](https://github.com/ai-eastmoney/EastmoneyMCP/blob/main/docs/mcp-install.md) |
| **[EastmoneySkills](https://github.com/ai-eastmoney/EastmoneySkills)** | 可复用投研技能包 | 金融取数（`mx-finance-data`）、个股诊断（`stock-diagnosis`）、行研与报告生成 | [技能中心](https://ai.eastmoney.com/skills) · [技能目录](https://github.com/ai-eastmoney/EastmoneySkills#readme) |

### 1. 安装 Agent Skills

推荐从金融取数与个股诊断两个核心技能开始：

```bash
npx skills add ai-eastmoney/EastmoneySkills --skill mx-finance-data stock-diagnosis
```

### 2. 接入妙想 MCP

前往 [妙想技能中心](https://ai.eastmoney.com/skills) 获取 API Key，参照 [MCP 接入文档](https://mxapi.eastmoney.com/mxds/doc/mcp-install.md) 在 Codex、Claude Code、Cursor 等客户端中完成配置即可调用。

### 3. 典型投研任务示例

| 场景 | 示例指令 |
| --- | --- |
| **财务取数** | 查询贵州茅台近三个完整财年的营收、归母净利润和经营活动现金流，按报告期列成一张表。 |
| **定量选股** | 在沪深 A 股中筛选最新年报 ROE 超过 15%、资产负债率低于 50% 的公司，列出指标口径和数据日期。 |
| **深度对比** | 结合公司财报、行业数据与近期公告，比较两家公司的盈利驱动、现金流和主要风险，并附上来源。 |

## Community & Contributing · 社区与共建

欢迎开发者、量化研究者与投研从业者围绕真实业务场景参与共建：

- **问题反馈**：在对应仓库的 Issues 中提交复现步骤、客户端版本（Codex / Claude Code / Cursor 等）与预期结果。
- **代码与文档贡献**：欢迎通过 Pull Request 补充接入示例、完善文档或优化投研技能工作流。
- **场景与实践交流**：欢迎分享你基于妙想 MCP 与 Skills 构建的投研 Agent、选股脚本或自动化报告流程。

[浏览全部仓库](https://github.com/orgs/ai-eastmoney/repositories) · [EastmoneyMCP Issues](https://github.com/ai-eastmoney/EastmoneyMCP/issues) · [EastmoneySkills Issues](https://github.com/ai-eastmoney/EastmoneySkills/issues)

## About Eastmoney · 关于东方财富

东方财富信息股份有限公司（**SZSE: 300059**）是中国领先的互联网金融服务平台，旗下拥有东方财富网、天天基金、东方财富证券及 Choice 金融终端等核心产品，为个人投资者与机构客户提供全方位的金融数据、资讯与智能投研服务。

[东方财富官网](https://www.eastmoney.com/) · [妙想官网](https://ai.eastmoney.com/) · [妙想 MCP](https://ai.eastmoney.com/mxmcp) · [妙想技能中心](https://ai.eastmoney.com/skills)

## English

**Eastmoney Miaoxiang powers AI-native investment research for investors, researchers, and AI agents.**

Backed by **Eastmoney (SZSE: 300059)**, our self-developed **Miaoxiang Financial LLM**, and **[Choice Financial Data](https://choice.eastmoney.com/)**, our ecosystem spans **[Miaoxiang Q&A](https://ai.eastmoney.com/)**, **[Miaoxiang Work](https://ai.eastmoney.com/work)**, **[Miaoxiang Experts](https://ai.eastmoney.com/experts) & [AI Researcher](https://ai.eastmoney.com/research)**, and open developer tooling:

- **[EastmoneyMCP](https://github.com/ai-eastmoney/EastmoneyMCP/blob/main/README.en.md)**: Connects MCP-compatible clients (Codex, Claude Code, Cursor, etc.) to market data, financial statements, stock screening, and financial news/announcements.
- **[EastmoneySkills](https://github.com/ai-eastmoney/EastmoneySkills/blob/main/README.en.md)**: Provides reusable Agent Skills for financial data retrieval, equity diagnosis, industry research, and report generation.

[Explore repositories](https://github.com/orgs/ai-eastmoney/repositories) · [Miaoxiang](https://ai.eastmoney.com/) · [MCP Portal](https://ai.eastmoney.com/mxmcp) · [Skills Hub](https://ai.eastmoney.com/skills)
