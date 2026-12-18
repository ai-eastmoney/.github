<div align="center">

<img src="https://ai-oss.eastmoney.com/web/prd/llm-static-resources/chat/favicon.png" width="40" height="40" alt="东方财富妙想">

# 东方财富 · 妙想

**把东方财富的金融数据与投研能力接入你的 AI Agent**

[![妙想官网](https://img.shields.io/badge/妙想-官方网站-245BDB?style=flat-square)](https://ai.eastmoney.com/)
[![MCP 接入文档](https://img.shields.io/badge/MCP-接入文档-087E8B?style=flat-square)](https://mxapi.eastmoney.com/mxds/doc/mcp-install.md)
[![妙想 Skills](https://img.shields.io/badge/Skills-技能中心-6546C6?style=flat-square)](https://ai.eastmoney.com/skills)

[开发者项目](#开发者项目) · [投研场景](#投研场景) · [English](#english)

</div>

---

妙想是东方财富自主研发的金融大模型。这个组织发布面向开发者的 **妙想 MCP** 和 **妙想 Skills**，以 Choice 金融数据与妙想研究服务为基础，支持在 AI 客户端中查询数据、筛选标的、检索资讯，并按可复用的流程开展投研。

## 开发者项目

| 项目 | 适用场景 | 从这里开始 |
| --- | --- | --- |
| **[EastmoneyMCP](https://github.com/ai-eastmoney/EastmoneyMCP)** | 给支持 MCP 的客户端接入金融工具，查询行情、财务、基金、债券与宏观数据，筛选标的并检索公告、研报和新闻。 | [查看接入指南](https://github.com/ai-eastmoney/EastmoneyMCP/blob/main/docs/mcp-install.md) |
| **[EastmoneySkills](https://github.com/ai-eastmoney/EastmoneySkills)** | 给 Agent 安装可复用的任务流程，覆盖金融取数、个股诊断、行业研究、研报复盘和报告撰写。 | [查看技能目录与安装方式](https://github.com/ai-eastmoney/EastmoneySkills#readme) |

## 投研场景

- **查数据** · 查询贵州茅台近三个完整财年的营收、归母净利润和经营活动现金流，按报告期列成一张表。
- **筛标的** · 在沪深 A 股中筛选最新年报 ROE 超过 15%、资产负债率低于 50% 的公司，列出指标口径和数据日期。
- **做研究** · 结合公司财报、行业数据与近期公告，比较两家公司的盈利驱动、现金流和主要风险，并附上来源。

## 开始使用

1. **接入 MCP** · 在[妙想 Skills 官网](https://ai.eastmoney.com/skills)获取 API Key，按[接入文档](https://mxapi.eastmoney.com/mxds/doc/mcp-install.md)在 Codex、Claude Code、Cursor 或其他支持 MCP 的客户端中配置。
2. **安装 Skills** · 在支持 Skills 的客户端里，从金融数据查询和个股诊断两个技能开始。各技能的依赖和授权要求见[项目说明](https://github.com/ai-eastmoney/EastmoneySkills#readme)。

```bash
npx skills add ai-eastmoney/EastmoneySkills --skill mx-finance-data stock-diagnosis
```

遇到接入或使用问题，可以在对应项目提交反馈。 [MCP Issues](https://github.com/ai-eastmoney/EastmoneyMCP/issues) · [Skills Issues](https://github.com/ai-eastmoney/EastmoneySkills/issues)

## English

Eastmoney Miaoxiang brings financial data and research workflows to AI agents. **[EastmoneyMCP](https://github.com/ai-eastmoney/EastmoneyMCP/blob/main/README.en.md)** connects MCP clients to market data, financial statements, screening, and financial news. **[EastmoneySkills](https://github.com/ai-eastmoney/EastmoneySkills/blob/main/README.en.md)** provides reusable workflows for data retrieval, equity analysis, industry research, and reporting.
