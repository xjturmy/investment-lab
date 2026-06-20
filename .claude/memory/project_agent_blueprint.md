---
name: preson 投研智能体落地蓝图
description: 用户对 preson 项目的整体重构方向 —— 把现有理财档案库升级成"专属 A 股基本面投研智能体",含分阶段路线、Dashboard 方案与 Claude 嵌入方式
type: project
created: 2026-05-02
---

## 用户的目标(2026-05-02 对齐)

打造**"专属的、可进化的 A 股基本面投研智能体"**,核心三点:
1. 只聚焦 A 股基本面,不做全球市场/加密
2. 博采众长形成自己的投资体系,不照搬某位大师模板
3. 全自动数据闭环 + 基于真实持仓的个性化建议

## 技术架构(用户提出 + 我评估后的版本)

- **数据双引擎**:AkShare(广度,行情/资金流) + 理杏仁(深度,PE 分位/ROE/财务健康度)
- **本地数据库**:**DuckDB**(已确定优于 HDF5,因 Claude 写 SQL 能力强)
- **智能中枢**:单 Claude + MCP 工具(**砍掉"多智能体协同",过度设计**)
- **进化路径**:大师框架 YAML 化评分规则 → 苏格拉底式对话沉淀 → 真实持仓复盘

## 已经成型不要推翻的资产

- [02_companies/](../../02_companies/) 15 家公司档案库
- [.tools/lixinger-archiver/](../../.tools/lixinger-archiver/) 理杏仁抓取链路
- [.tools/fetch_tushare_broker_analysis.py](../../.tools/fetch_tushare_broker_analysis.py) Tushare 研报通道
- [01_knowledge/](../../01_knowledge/) 投资体系底稿(价值/成长/选股框架)

## 已降预期的 3 件事

1. **多智能体协同** → 砍掉,单 Claude + MCP 足够
2. **PDF 研报 RAG** → 推迟到 Phase 3,短期 Tushare 摘要 + 手动归档够用
3. **复盘教练自动盈亏归因** → 需要 6 个月以上真实交易记录沉淀,先把数据结构搭好

## 4 阶段落地顺序

- **Phase 0(1 周)**:DuckDB 入库 — `.tools/db/` + `data/preson.duckdb`,5 张核心表(valuation/profitability/growth/cashflow/safety)
- **Phase 1(1-2 周)**:MCP server 封装 — `query_metric` / `compare_peers` / `latest_snapshot`,在 `.claude/settings.json` 注册
- **Phase 2(2 周)**:AkShare 接入 + 增量更新管道,`/schedule` 周末 cron
- **Phase 3(持续)**:`.config/portfolio.yaml` 持仓文件、大师框架 YAML 评分、月度复盘 prompt 模板

## Dashboard 网页方案(用户已确认想要)

**先 Streamlit,验证后再决定要不要升级 React**:

- 路线 A(推荐):Streamlit/Gradio,2-3 天,直连 DuckDB
- 路线 B:Next.js + ECharts + FastAPI,2-4 周,适合长期 + 移动端

## Claude 对话框嵌入方式(用户最终选择倾向)

**Streamlit 左图右终端**:左侧 DuckDB 驱动的图表,右侧用 xterm.js / ttyd 嵌入 Web 终端,终端里 `claude` 启动 — **就是当前这个 Claude Code,MCP/CLAUDE.md/Skills/记忆全继承**。

替代方案备查:
- 方案 2:Claude Agent SDK 做聊天气泡 UI,行为 99% 一致但新进程无历史记忆
- 方案 3:VS Code / JetBrains 插件,零开发但是编辑器形态不是 Dashboard

**澄清过的点**:Claude Code 本身也调 Anthropic 服务,只是走订阅认证不走 API key 计费;模型不在本地,任何方案都需要联网。

## 待用户决定 / 待修复

1. ~~CLAUDE.md 路径错误~~ ✅ 2026-05-02 已修(全项目 9 处 `/Keyi/Ruby/preson/` → `/Keyi/preson/`,含 4 处脚本硬编码)
2. AkShare vs 理杏仁分工:理杏仁负责分位/指标,AkShare 只补行情 + 行业,不重叠
3. 是否要先从 Phase 0 的 ingest 脚本开始落地

**Why**:用户已经为这个方向投入了 2 个月(15 家档案库 + 抓取脚本),重构必须是"加上层建筑"而不是推翻重来,且要尊重用户对个人隐私 + 低成本 + 长期进化的核心诉求。

**How to apply**:用户后续提到"重构"、"做 Dashboard"、"接 Claude"、"数据库"时,默认沿着这个蓝图推进;Phase 0 是公认的起点,不要跳过它直接做上层。
