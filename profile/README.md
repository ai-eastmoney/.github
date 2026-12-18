<a href="https://www.eastmoney.com/"><img src="https://quote.eastmoney.com/newstatic/images/logo.png" width="136" alt="东方财富"></a>

# 东方财富妙想

用 **Choice 金融数据**查行情、读财报、看公告，把查到的数据和证据整理成可以复核的研究结果。这里是东方财富妙想的 GitHub 组织，维护面向 AI Agent 的 MCP 服务和投研 Skills。

[体验妙想](https://ai.eastmoney.com/) · [浏览技能中心](https://ai.eastmoney.com/skills) · [English](#english)

## 从一条财报问题开始

> 查询贵州茅台近三个完整财年的营收、归母净利润和经营活动现金流，按年度列出数据、单位和来源。如果净利润和经营现金流走势背离，结合年报解释主要原因，并标明对应章节。

**妙想 MCP** 提供行情、财务与公告查询工具。**妙想 Skills** 可以把指标对齐、变动分析和证据整理组织成可复用的投研流程。只需要查一项数据时，可以单独接入 MCP。

<details>
<summary>再试两个问题</summary>

- **从条件筛到候选池** · 筛选最新年报净资产收益率（ROE）超过 15%、资产负债率低于 50% 的沪深 A 股，输出证券代码、指标值和报告期。
- **追踪一家公司** · 汇总一家公司的近 30 天公告，标出业绩披露、重大投资和股东变动，按日期列出公告标题和原文链接。

</details>

## 接到你正在用的 Agent

### 用 MCP 接入金融数据

[EastmoneyMCP](https://github.com/ai-eastmoney/EastmoneyMCP) 为 Codex、Claude Code 和 Cursor 等支持 MCP 的客户端提供金融工具，覆盖股票、基金、债券、宏观数据与财经资讯。在[妙想技能中心](https://ai.eastmoney.com/skills)获取 API Key，再按文档配置客户端。

[查看 MCP 接入文档 →](https://mxapi.eastmoney.com/mxds/doc/mcp-install.md)

### 用 Skills 复用投研流程

[EastmoneySkills](https://github.com/ai-eastmoney/EastmoneySkills) 收录金融取数、个股诊断、行业研究、研报复盘等任务包。可以先安装金融数据查询和个股诊断两个技能。

```bash
npx skills add ai-eastmoney/EastmoneySkills --skill mx-finance-data stock-diagnosis
```

[查看技能目录和安装要求 →](https://github.com/ai-eastmoney/EastmoneySkills#readme)

## 反馈与改进

如果接入失败或结果不符合预期，可以在对应仓库的 Issues 里提供客户端及版本、原始问题和预期结果，方便复现。也欢迎通过 Pull Request 补充接入示例与投研流程。

[MCP 问题反馈](https://github.com/ai-eastmoney/EastmoneyMCP/issues) · [Skills 问题反馈](https://github.com/ai-eastmoney/EastmoneySkills/issues)

## English

Miaoxiang is Eastmoney’s in-house financial LLM. This organization maintains developer tools that bring Choice financial data and investment research workflows to AI agents.

- **[EastmoneyMCP](https://github.com/ai-eastmoney/EastmoneyMCP/blob/main/README.en.md)** gives MCP clients access to market data, financial statements, stock screening, disclosures, and financial news.
- **[EastmoneySkills](https://github.com/ai-eastmoney/EastmoneySkills/blob/main/README.en.md)** provides reusable workflows for financial data retrieval, equity analysis, industry research, and reporting.

---

[东方财富（SZSE: 300059）](https://www.eastmoney.com/) · [妙想金融大模型](https://ai.eastmoney.com/) · [GitHub 仓库](https://github.com/orgs/ai-eastmoney/repositories)
