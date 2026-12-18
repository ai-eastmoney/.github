<div align="center">

<h1><img src="./mx-logo.png" width="32" height="32" align="absmiddle" alt="妙想"> 东方财富 · 妙想</h1>

**面向人机协同的金融智能与投研基础设施**

`妙想大模型` · `Choice 金融数据` · `EastmoneyMCP` · `EastmoneySkills`

[![Miaoxiang](https://img.shields.io/badge/妙想官网-ai.eastmoney.com-245BDB?style=flat)](https://ai.eastmoney.com/)
[![MCP](https://img.shields.io/badge/妙想_MCP-产品主页-087E8B?style=flat)](https://ai.eastmoney.com/mxmcp)
[![Skills](https://img.shields.io/badge/妙想_Skills-技能中心-6546C6?style=flat)](https://ai.eastmoney.com/skills)
[![Repos](https://img.shields.io/badge/GitHub-开源仓库-1F2328?style=flat)](https://github.com/orgs/ai-eastmoney/repositories)

[开发者生态](#开发者生态) · [全景架构](#全景架构) · [妙想产品矩阵](#妙想产品矩阵) · [快速接入](#快速接入) · [English](#english)

</div>

---

**东方财富（SZSE: 300059）旗下妙想（Eastmoney Miaoxiang）官方 GitHub 组织。**
我们以自研**妙想金融大模型**与 **[Choice 金融数据](https://choice.eastmoney.com/)** 为底座，一方面打造覆盖问答、工作台与 AI 研究员的智能投研产品，另一方面通过 **MCP** 与 **Agent Skills** 将专业金融数据与投研工作流开放给全球开发者与 AI Agent。

## 开发者生态

面向 `Codex` · `Claude Code` · `Cursor` 及任意 MCP 兼容客户端，提供**原子工具协议**与**可复用投研技能**双引擎接入：

<table>
<tr>
<td width="50%" valign="top">

### [EastmoneyMCP](https://github.com/ai-eastmoney/EastmoneyMCP)
**标准化金融工具协议（MCP Server）**

为支持 MCP 的 AI 客户端提供开箱即用的金融数据与资讯检索能力：
- 覆盖股票、基金、债券、宏观等多资产行情与财务数据
- 支持多条件定量选股与指标口径对齐
- 直连上市公司公告、卖方研报与实时财经新闻

[产品主页](https://ai.eastmoney.com/mxmcp) · [接入指南](https://github.com/ai-eastmoney/EastmoneyMCP/blob/main/docs/mcp-install.md) · [Issues](https://github.com/ai-eastmoney/EastmoneyMCP/issues)

</td>
<td width="50%" valign="top">

### [EastmoneySkills](https://github.com/ai-eastmoney/EastmoneySkills)
**可复用投研技能包（Agent Skills）**

将专业分析师的投研框架固化为标准化 Agent 工作流：
- 内置金融取数（`mx-finance-data`）与个股诊断（`stock-diagnosis`）
- 覆盖行业研究、研报复盘与结构化报告撰写
- 一条命令安装，直接融入现有 Agent 开发环境

[技能中心](https://ai.eastmoney.com/skills) · [技能目录](https://github.com/ai-eastmoney/EastmoneySkills#readme) · [Issues](https://github.com/ai-eastmoney/EastmoneySkills/issues)

</td>
</tr>
</table>

## 全景架构

<p align="center">
  <img src="./architecture-light.svg" alt="东方财富 · 妙想全景架构图" width="100%">
</p>

## 妙想产品矩阵

<table>
<tr>
<td width="50%" valign="top">

**[妙想问答](https://ai.eastmoney.com/)** — `Financial Q&A`
面向投资者与研究者的金融多模态智能问答，支持行情复盘、个股/基金/宏观分析、图表生成与观点全程溯源。

</td>
<td width="50%" valign="top">

**[妙想 Work](https://ai.eastmoney.com/work)** — `Agent Workspace`
下一代智能投研工作台，支持一句话交办复杂投研任务，打通信息检索、数据分析、报告撰写与办公协同。

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[妙想专家](https://ai.eastmoney.com/experts) · [AI 研究员](https://ai.eastmoney.com/research)** — `AI Research`
面向专业投研场景的多专家协同体系，支持深度研报解读、研报框架复现与可刷新的 Choice 数据底稿生成。

</td>
<td width="50%" valign="top">

**[Choice 金融数据底座](https://choice.eastmoney.com/)** — `Data Foundation`
覆盖 A 股、港美股、基金、债券与宏观经济的全市场结构化数据，以及上市公司公告、研报与实时资讯。

</td>
</tr>
</table>

## 投研级工程特性

| 维度 | 解决的核心问题 |
| --- | --- |
| **金融级数据口径** | 严格对齐报告期、指标口径与时间序列，将行情、财务报表、估值与宏观数据标准化输出，降低 Agent 取数与计算幻觉。 |
| **全链路可溯源** | 联合检索结构化数据与非结构化资讯（公告、研报、新闻），保留数据日期与原文来源，让选股、对比与诊断结论可验证。 |
| **开放协议即插即用** | 基于 MCP 与 Agent Skills 开放标准，开发者无需重复封装底层金融接口，即可在主流 AI 客户端中直接编排专业投研流程。 |

## 快速接入

**1. 安装 Agent Skills**（推荐从金融取数与个股诊断开始）：

```bash
npx skills add ai-eastmoney/EastmoneySkills --skill mx-finance-data stock-diagnosis
```

**2. 配置妙想 MCP**：前往 [妙想技能中心](https://ai.eastmoney.com/skills) 获取 API Key，按 [MCP 接入文档](https://mxapi.eastmoney.com/mxds/doc/mcp-install.md) 在 Codex、Claude Code、Cursor 等客户端中完成配置。

<details>
<summary><b>展开查看典型投研任务示例（查数据 / 筛标的 / 做研究）</b></summary>

- **查数据** · 查询贵州茅台近三个完整财年的营收、归母净利润和经营活动现金流，按报告期列成一张表。
- **筛标的** · 在沪深 A 股中筛选最新年报 ROE 超过 15%、资产负债率低于 50% 的公司，列出指标口径和数据日期。
- **做研究** · 结合公司财报、行业数据与近期公告，比较两家公司的盈利驱动、现金流和主要风险，并附上来源。

</details>

> [!TIP]
> 欢迎围绕真实投研与开发场景提交反馈或贡献代码：提交问题请附上客户端环境与复现步骤（[MCP Issues](https://github.com/ai-eastmoney/EastmoneyMCP/issues) · [Skills Issues](https://github.com/ai-eastmoney/EastmoneySkills/issues)），也欢迎通过 Pull Request 完善文档与示例。

---

**关于东方财富**：东方财富信息股份有限公司（**SZSE: 300059**）是中国领先的互联网金融服务平台，旗下拥有 [东方财富网](https://www.eastmoney.com/)、天天基金、东方财富证券及 [Choice 金融终端](https://choice.eastmoney.com/) 等核心产品，为个人投资者、机构客户与开发者提供专业金融数据与智能投研服务。

## English

**Eastmoney Miaoxiang** is the official AI organization of **Eastmoney (SZSE: 300059)**, building financial intelligence and research infrastructure for both people and AI agents.

Powered by our self-developed **Miaoxiang Financial LLM** and **[Choice Financial Data](https://choice.eastmoney.com/)**, our ecosystem spans **[Miaoxiang Q&A](https://ai.eastmoney.com/)**, **[Miaoxiang Work](https://ai.eastmoney.com/work)**, **[Miaoxiang Experts](https://ai.eastmoney.com/experts) & [AI Researcher](https://ai.eastmoney.com/research)**, along with open developer tooling:

- **[EastmoneyMCP](https://github.com/ai-eastmoney/EastmoneyMCP/blob/main/README.en.md)** — Standardized MCP server connecting AI clients (Codex, Claude Code, Cursor, etc.) to market data, financial statements, screening, and financial news/filings.
- **[EastmoneySkills](https://github.com/ai-eastmoney/EastmoneySkills/blob/main/README.en.md)** — Reusable Agent Skills for financial data retrieval, equity diagnosis, industry research, and report generation.

[Repositories](https://github.com/orgs/ai-eastmoney/repositories) · [Miaoxiang](https://ai.eastmoney.com/) · [MCP Portal](https://ai.eastmoney.com/mxmcp) · [Skills Hub](https://ai.eastmoney.com/skills)
