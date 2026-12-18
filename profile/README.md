<div align="center">

<h1><img src="https://ai-oss.eastmoney.com/web/prd/llm-static-resources/chat/assets/mxLogo-DOvEhJd_.png" width="30" height="30" alt=""> 东方财富 · 妙想</h1>

**Financial intelligence, ready for people and AI agents.**

妙想大模型 · 妙想问答 · 妙想 Work · AI 研究员 · 开发者生态

[![妙想官网](https://img.shields.io/badge/Miaoxiang-官方网站-245BDB?style=flat-square)](https://ai.eastmoney.com/)
[![妙想 MCP](https://img.shields.io/badge/MCP-产品主页-087E8B?style=flat-square)](https://ai.eastmoney.com/mxmcp)
[![妙想 Skills](https://img.shields.io/badge/Skills-技能中心-6546C6?style=flat-square)](https://ai.eastmoney.com/skills)
[![GitHub Repos](https://img.shields.io/badge/GitHub-开源项目-1F2328?style=flat-square)](https://github.com/orgs/ai-eastmoney/repositories)

[产品矩阵](#what-we-build--我们在构建什么) · [核心能力](#built-for-financial-research--为专业投研而构建) · [快速开始](#open-development--从这里开始构建) · [English](#english)

</div>

---

**这里是东方财富妙想（Eastmoney Miaoxiang）官方 GitHub 组织。** 我们以东方财富自主研发的**妙想金融大模型**与 **Choice 金融数据**为底座，打造了覆盖**妙想问答、妙想 Work、妙想专家与 AI 研究员**的智能投研产品矩阵，并向开发者开放标准化的 **MCP 服务**与 **Agent Skills**，让专业金融数据、资讯检索与投研工作流无缝接入各类 AI 客户端。

## What we build · 我们在构建什么

| 方向 | 产品与项目 | 核心能力 |
| --- | --- | --- |
| **Financial Q&A** | **[妙想问答](https://ai.eastmoney.com/)** | 面向投资者与研究者的金融多模态智能问答，支持行情复盘、个股/基金/宏观分析、图表生成与观点全程溯源。 |
| **Agent Workspace** | **[妙想 Work](https://ai.eastmoney.com/work)** | 下一代智能投研工作台，支持一句话交办复杂投研任务，打通信息检索、数据分析、报告撰写与办公协同。 |
| **AI Research & Experts** | **[妙想专家](https://ai.eastmoney.com/experts) · [AI 研究员](https://ai.eastmoney.com/research)** | 面向专业投研场景的多专家协同体系，支持深度研报解读、研报框架复现与可刷新的 Choice 数据底稿生成。 |
| **Data Foundation** | **[Choice 金融数据底座](https://choice.eastmoney.com/)** | 覆盖 A 股、港美股、基金、债券与宏观经济的全市场结构化数据，以及上市公司公告、研报与实时资讯。 |
| **Developer Ecosystem** | **[EastmoneyMCP](https://github.com/ai-eastmoney/EastmoneyMCP) · [EastmoneySkills](https://github.com/ai-eastmoney/EastmoneySkills)** | 面向 AI Agent 的标准化工具协议与可复用技能包，覆盖金融取数、条件选股、个股诊断、行业研究与报告生成。 |

## Built for financial research · 为专业投研而构建

### 金融级数据口径与多资产覆盖

投研分析依赖准确的报告期、指标口径与时间序列。我们基于 Choice 金融数据底座，将行情、财务报表、估值指标与宏观数据标准化输出，减少 Agent 在取数与对齐阶段的幻觉。

### 从智能问答到全流程投研协同

从**妙想问答**的即时市场洞察，到**妙想 Work** 与 **AI 研究员**的深度研报分析与底稿生成，再到面向开发者的 **MCP 与 Skills**，我们将结构化取数与公告、研报、新闻等非结构化资讯结合，让每一次研究结论可溯源、可验证。

### 开放、标准化的 Agent 接入体验

通过 **MCP** 与 **Agent Skills** 两种开放形态，开发者无需重复封装底层金融接口，即可在 Codex、Claude Code、Cursor 等主流客户端中直接调用东方财富的金融数据与投研能力。

## Open development · 从这里开始构建

### [EastmoneyMCP](https://github.com/ai-eastmoney/EastmoneyMCP) & [EastmoneySkills](https://github.com/ai-eastmoney/EastmoneySkills)

`MCP` · `Agent Skills` · `Choice Data` · `Financial Research`

**1. 安装 Agent Skills（推荐从金融取数与个股诊断开始）：**

```bash
npx skills add ai-eastmoney/EastmoneySkills --skill mx-finance-data stock-diagnosis
```

**2. 接入妙想 MCP：**

在 [妙想 Skills 官网](https://ai.eastmoney.com/skills) 获取 API Key，参照 [MCP 接入文档](https://mxapi.eastmoney.com/mxds/doc/mcp-install.md) 在 Codex、Claude Code、Cursor 或其他支持 MCP 的客户端中完成配置。

**典型投研任务示例：**

- **查数据** · 查询贵州茅台近三个完整财年的营收、归母净利润和经营活动现金流，按报告期列成一张表。
- **筛标的** · 在沪深 A 股中筛选最新年报 ROE 超过 15%、资产负债率低于 50% 的公司，列出指标口径和数据日期。
- **做研究** · 结合公司财报、行业数据与近期公告，比较两家公司的盈利驱动、现金流和主要风险，并附上来源。

[EastmoneyMCP 仓库](https://github.com/ai-eastmoney/EastmoneyMCP) · [MCP 接入指南](https://github.com/ai-eastmoney/EastmoneyMCP/blob/main/docs/mcp-install.md) · [EastmoneySkills 仓库](https://github.com/ai-eastmoney/EastmoneySkills) · [技能中心](https://ai.eastmoney.com/skills)

## Build with us · 一起构建

欢迎围绕真实投研与开发场景参与贡献：

- **问题反馈**：在对应仓库的 Issues 中提供复现步骤、客户端环境与预期结果。
- **改进建议**：欢迎通过 Pull Request 完善文档、补充使用示例或优化技能流程。

[MCP Issues](https://github.com/ai-eastmoney/EastmoneyMCP/issues) · [Skills Issues](https://github.com/ai-eastmoney/EastmoneySkills/issues)

## About Eastmoney · 关于东方财富

东方财富信息股份有限公司（**SZSE: 300059**）是中国领先的互联网金融服务平台，旗下拥有东方财富网、天天基金、东方财富证券及 Choice 金融终端等核心产品，为个人投资者与机构客户提供全方位的金融数据、资讯与智能投研服务。

[东方财富官网](https://www.eastmoney.com/) · [妙想官网](https://ai.eastmoney.com/) · [妙想技能中心](https://ai.eastmoney.com/skills)

## English

**Eastmoney Miaoxiang brings financial intelligence to both people and AI agents.**

Backed by **Eastmoney (SZSE: 300059)**, our self-developed **Miaoxiang Financial LLM**, and **[Choice Financial Data](https://choice.eastmoney.com/)**, our ecosystem spans **Miaoxiang Q&A**, **[Miaoxiang Work](https://ai.eastmoney.com/work)**, **[Miaoxiang Experts](https://ai.eastmoney.com/experts) & [AI Researcher](https://ai.eastmoney.com/research)**, and open developer tooling:

- **[EastmoneyMCP](https://github.com/ai-eastmoney/EastmoneyMCP/blob/main/README.en.md)**: Connects MCP-compatible clients (Codex, Claude Code, Cursor, etc.) to market data, financial statements, stock screening, and financial news/announcements.
- **[EastmoneySkills](https://github.com/ai-eastmoney/EastmoneySkills/blob/main/README.en.md)**: Provides reusable Agent Skills for financial data retrieval, equity diagnosis, industry research, and report generation.

[Explore repositories](https://github.com/orgs/ai-eastmoney/repositories) · [Miaoxiang](https://ai.eastmoney.com/) · [Skills Hub](https://ai.eastmoney.com/skills)
