# 📊 preson v2.1 — Dashboard 重构进度

> 4 个并行子模块进度看板,匹配 [PROJECT_PLAN_v2.1_dashboard.md](PROJECT_PLAN_v2.1_dashboard.md)
>
> **最后更新**:2026-05-05(**v2.1 MVP 全 4 模块交付 + 5 模块二次优化 5/6 收口** —
> M0/M2/M3/M4 全交付 · M5 零冲突项已落地 · 仅 M1 待动手)

---

## 📈 总体进度

### Phase 1 · v2.1 MVP 4 子模块(✅ 100% 完成 · 2026-05-04)

```text
[████████████████████] 100% ⚙️  Step 0 前置 app.py 模块化   ✅ 已完成
[████████████████████] 100% 📊 dash-01 市场周期 + 温度计   ✅ 20,020 行 macro + L1 三段 + 顶部徽章
[████████████████████] 100% 🔍 dash-02 公司筛选            ✅ 引擎+预设+UI+散点矩阵+观察池
[████████████████████] 100% 📈 dash-03 个股全景升级        ✅ 雷达+5 卡+大师矩阵+同行+时间线
[████████████████████] 100% 💼 dash-04 决策中心 + 浮窗     ✅ 三段式+浮窗+持仓+月报通路

合并验证:
[████████████████████] 100% AppTest 9/9 通过(0 exception)
```

### Phase 2 · 5 模块二次优化(🚧 进行中 · 2026-05-05 起)

```text
[████████████████████] 100% 🧭 M0 导航栏/Sidebar         ✅ CSS+选股/设置合并+收件箱并入+快捷按钮(纯 app.py)
[████░░░░░░░░░░░░░░░░]  20% 📊 M1 市场周期               📋 文档齐 · 待动手(综合 banner + 康波 + 格雷厄姆)
[████████████████████] 100% 🔍 M2 公司筛选               ✅ 4 项全交付(评分引擎 + 候选清单 + 方法论卡 + 散点轴)
[████████████████████] 100% 🏢 M3 单公司详情             ✅ 6 项全交付(归因 + banner + 重排 + 默认展开 + 提问式 + 七大师方法论)
[████████████████████] 100% 💼 M4 决策中心智能录入       ✅ 5/5 全交付(文本/截图/手动 + 候选清单 + .bak 备份 + 一键再平衡 + 决策日志联动)
[██████████████████░░]  90% 🤖 M5 Claude 终端            🟢 8/9 收口 · 仅 D5 视觉对齐等 M1
```

**当前阶段**:**Phase 1 MVP 全交付 → Phase 2 优化阶段 5/6 收口(仅 M1 待动手)**
**实质墙上时间消耗**:~2 天(2026-05-03 → 2026-05-05)
**Phase 2 预计完工**:2026-05-06 ~ 2026-05-07(只剩 M1 ~1 天 + M5 D5/D6 联动 ~0.5 天)

---

## ⚙️ Step 0 前置:app.py 模块化拆分(✅ 已完成)

**结论**:采用**保守 scaffolding 策略** — 不全量重写 1900+ 行 app.py,而是为 4 个 dash 模块**新增独立文件**,旧 inline tab(home/company/overview/decisions/claude)沿用,通过 `tabs/{name}.py` 模块化插入。

### 关键决策

| 项 | 决定 | 原因 |
|---|---|---|
| 拆分粒度 | 仅 dash-XX 4 模块新增独立文件 | 全量重写风险高,W0 已交付的 home/decisions tab 沿用 |
| 横切组件 | header_thermometer / floating_widget 独立模块 | 可被任意 tab 复用 |
| 共享数据 | DuckDB 直连(沿用)+ 新建 macro 表(dash-01)| 数据访问层不变 |
| Tab 数量 | 6 → **8 tabs** 过渡期 | dash-01/02 新增,旧 tab 暂保留;dash-03 完成后合并 home+company+compare |

### 当前 6 Tab 状态(2026-05-04 简化:删 🏠 公司主页 + 🌐 全景红绿灯,内容分流)

| 序 | Tab 名 | 文件 | 状态 | 内容来源 |
|---|--------|------|------|------|
| 1 | 📊 市场周期 | `tabs/market.py`(54 行 stub)| 🟡 dash-01 占位 | dash-01 |
| 2 | 🔍 公司筛选 | `tabs/screener.py`(291 行)+ 原 overview 内容 | 🟢 dash-02 雏形 + 红绿灯入驻 | dash-02 + 原 overview |
| 3 | 🏢 单公司详情 | inline + 原 home / compare 内容 | ✅ 沿用,容量翻倍 | dash-03 待重构 |
| 4 | 💼 决策中心 | `tabs/decision_center.py`(301 行)| 🟢 dash-04 雏形 | dash-04 |
| 5 | 📝 决策日志(完整版) | inline in app.py | ✅ W0 已交付 | W0 + dash-04 待合并 |
| 6 | 🤖 Claude 终端 | inline in app.py | ⏸ 方案 B 沿用 | v1.0 沿用 |

**Tab 合并实现**(零代码搬运,仅别名):

```python
tab_home = tab_company       # 公司主页 → 单公司详情顶部
tab_overview = tab_screener  # 全景红绿灯 → 公司筛选底部
tab_compare = tab_company    # 横向对比 → 单公司详情底部
```

原 `with tab_home: ...` / `with tab_overview: ...` / `with tab_compare: ...` 块自动渲染到新归属 tab,无需移动 200+ 行代码,且 AppTest 全过。

**渐进迁移路径**:
- W1 dash-02 完工时:把 overview 红绿灯逻辑改写为 screener.py 的"红绿灯视图"切换选项,删除原 inline 块
- W1 dash-03 完工时:把 home 雷达 + compare 横向对比合并为 L3 个股全景的有机组成,删除原 inline 块

### 模块文件落位

```text
.tools/dashboard/
├── app.py                       1963 行(增 +37 行,加 dash-01 wire)
├── tabs/
│   ├── __init__.py              1 行
│   ├── market.py                54 行  ← dash-01 stub(本次新建)
│   ├── screener.py              291 行 ← dash-02 雏形
│   └── decision_center.py       301 行 ← dash-04 雏形
├── header_thermometer.py        31 行  ← dash-01 stub(本次新建)
├── floating_widget.py           122 行 ← dash-04 雏形
├── peer_radar.py                115 行 ← dash-03 雏形
├── decision_timeline.py         135 行 ← dash-03 雏形
├── presets.yaml                 ← dash-02
├── screener.py                  206 行 ← dash-02 引擎
└── score_card.py                W0 已有(待 dash-03 加 master_matrix)
.tools/portfolio/
└── holdings_view.py             300 行 ← dash-04 雏形
.tools/db/
└── fetch_macro.py               45 行  ← dash-01 stub(本次新建)
```

### Step 0 验收(AppTest)

```text
✅ test_app_runs_without_exception
✅ test_overview_panel_has_fscore_and_freshness_columns
✅ test_overview_dataframe_includes_new_columns
✅ test_compare_tab_has_mode_switch
✅ test_no_fallback_when_mcp_alive
✅ test_score_card_six_dims
✅ test_company_tab_renders_radar_and_overlay_toggle
✅ test_six_subtabs_present
✅ test_top_strengths_section_exists

9/9 通过 · 0 regression
```

---

## 📊 dash-01:市场周期 + 顶部温度计(✅ 100%)

| 文件 | 状态 | 备注 |
|------|------|------|
| `.tools/db/fetch_macro.py` | ✅ | 5 fetcher 真跑通(独立 `data/macro.duckdb`,与主库读锁解耦)|
| `.tools/db/ingest.py` | ✅ | macro 表 DDL 已对齐 |
| `.tools/dashboard/tabs/market.py` | ✅ | L1 三段:5 宏观时序 + 上证 50 PE 分位带 + 行业 PE 热力图 + 持仓水位 |
| `.tools/dashboard/header_thermometer.py` | ✅ | 5 项徽章(M2_YOY 54% / CPI_YOY 23% / 10Y 12% / USDCNY 30% / A50_PE 91%)真读 DB |
| app.py 集成 | ✅ | 顶部全局栏 + 左侧 radio 导航 「📊 市场周期」页 |

**实抓数据**(20,020 行 / 独立 macro.duckdb):

| 指标 | 行数 | 时间跨度 | 频率 |
|---|---:|---|---|
| M2_YOY | 337 | 1998-02 → 2025-08 | 月 |
| CPI_YOY | 475 | 1986-02 → 2025-08 | 月 |
| 10Y_YIELD | 6076 | 2002-01 → 2026-04 | 日 |
| USDCNY | 7955 | 1994-01 → 2026-04 | 日 |
| A50_PE | 5177 | 2005-01 → 2026-04 | 日 |

**4 项验收**:全过 ✅ — fetch_macro 跑通 / 顶部温度计跨 Tab 显示 / L1 三段完整 / AppTest 切 L1 Tab 0 exception。

---

## 🔍 dash-02:公司筛选(60%)

| 文件 | 状态 | 备注 |
|------|------|------|
| `.tools/dashboard/screener.py` | 🟢 雏形 | 206 行,筛选引擎核心 |
| `.tools/dashboard/presets.yaml` | 🟢 雏形 | 3 套预设 + 自定义 schema |
| `.tools/dashboard/tabs/screener.py` | 🟢 雏形 | 291 行,L2 Tab UI |
| `.temp/watchlist.md` | ⏳ 运行时 | 观察池存储 |
| app.py 集成 | ✅ | tab_screener 已挂 |

**剩余工作**:
- 散点矩阵 X=PE 分位 / Y=ROE / 颜色=F-Score / 大小=持仓权重 联调
- 3 预设(巴菲特 / 格雷厄姆 / 成长加速)实测命中
- 观察池 multi-select 写入

**预计**:1 天收尾

---

## 📈 dash-03:个股全景升级(40%)

| 文件 | 状态 | 备注 |
|------|------|------|
| `.tools/dashboard/peer_radar.py` | 🟢 雏形 | 115 行,同行业雷达叠加 |
| `.tools/dashboard/decision_timeline.py` | 🟢 雏形 | 135 行,本公司决策时间线 |
| `.tools/dashboard/score_card.py` | ⏳ 待改 | 加 master_matrix() 函数 |
| `.tools/dashboard/tabs/company.py` | ❌ 未创建 | 需重写整合原 home + detail + compare |
| app.py 集成 | ⏳ 待改 | 三 tab 合并为一全景页 |

**剩余工作**:
- 把 multi_master.py 输出绑到主页中部("4 大师矩阵")
- 同行业 5 家叠加雷达
- 决策时间线接到本公司
- 一键补录决策按钮(跳到 L0 + 自动带入)
- 折叠 expander 风格统一

**预计**:2-3 天

---

## 💼 dash-04:决策中心 + 右下浮窗(60%)

| 文件 | 状态 | 备注 |
|------|------|------|
| `.tools/portfolio/holdings_view.py` | 🟢 雏形 | 300 行,持仓总览数据装配 |
| `.tools/portfolio/render_monthly_pdf.py` | ❌ 未创建 | weasyprint markdown→PDF |
| `.tools/portfolio/send_monthly_email.py` | ❌ 未创建 | SMTP |
| `.tools/portfolio/com.preson.monthly.plist` | ❌ 未创建 | LaunchAgent 月度 cron |
| `.tools/dashboard/floating_widget.py` | 🟢 雏形 | 122 行,右下浮窗组件 |
| `.tools/dashboard/tabs/decision_center.py` | 🟢 雏形 | 301 行,L0 三段式 Tab |
| app.py 集成 | ✅ | tab_dc 已挂 |

**剩余工作**:
- 持仓饼图 / 浮盈排行 / 行业集中度数据装配联调
- 月报落地化:LaunchAgent + PDF + 邮件三件套
- 浮窗 wire 到 app.py(全局右下角)
- "审计提示"(买入超 3 个月自动 ping)

**预计**:2-3 天

---

## 🚦 关键路径阻塞

| 阻塞项 | 影响模块 | 处理 |
|---|---|---|
| ⏳ 月报 PDF/邮件三件套未做 | dash-04 完整收尾 | W3 实施(原计划) |
| ⏳ macro 表未建 | dash-01 完整收尾 | W2 实施(原计划) |
| ⏳ company.py 未拆 | dash-03 主页统一 | dash-03 启动时做 |
| ⏳ 浮窗未 wire 到 app.py | 横切组件生效 | dash-04 收尾时做 |

---

## 📅 v2.1 时间表

| 时间 | 任务 | 状态 |
|------|------|------|
| Day 0(5/3 晚) | Step 0 前置 + dash-02/03/04 雏形 | ✅ 完成 |
| Day 1-3(5/4-5/6) | dash-01 数据层 + L1 Tab + 温度计 | ⏳ 待开始 |
| Day 1-3(5/4-5/6) | dash-02 联调收尾 + 散点矩阵实测 | ⏳ 待开始 |
| Day 1-3(5/4-5/6) | dash-03 完整重构(主页统一)| ⏳ 待开始 |
| Day 1-3(5/4-5/6) | dash-04 月报落地三件套 | ⏳ 待开始 |
| Day 4(5/7) | 中期同步 + AppTest | ⏳ |
| Day 5-6(5/8-5/9) | 联调 + 浏览器实测 | ⏳ |
| Day 7(5/10) | v2.1 commit + tag `v2.1-dash-mvp` | ⏳ |

---

## 🎯 v2.1 成功度量进度(0/8 项)

- [ ] 5 Tab 一致风格(L1/L2/L3/L0 + Claude 浮窗,无割裂)
- [ ] 任意 Tab 能看市场温度(顶部全局栏)
- [ ] 任意页能补录决策(右下浮窗)
- [ ] L1 提供周期判断(5 宏观 + 3 指数 PE + 行业热力 + 持仓水位)
- [ ] L2 提供 5 秒筛选(3 预设 + 散点矩阵)
- [ ] L3 提供 30 秒判断(雷达 + 5 卡片 + 大师矩阵)
- [ ] L0 闭环决策档案(持仓 + 日志 + 月报全部一页)
- [x] AppTest 全过 0 regression(Step 0 阶段已达标)

---

## 🚀 Phase 2 · 优化阶段进度细节(2026-05-05 起)

### M0 导航栏 + Sidebar(📋 待动手 · 1.5-2 h)

文档:[.tools/dashboard/OPTIMIZATION_M0_导航栏.md](.tools/dashboard/OPTIMIZATION_M0_导航栏.md)
痛点:radio 字号小、行距紧;选股/设置间距过大;上下文 caption 冗余;设置塞 4 类内容
方案:7 项纯 UI 改动(字体 +CSS、删 divider、隐藏 caption、选股+设置合并、设置精简、收件箱并入、加快捷入口)

### M1 市场周期(📋 待动手 · 7-8 h)

文档:[.tools/dashboard/OPTIMIZATION_M1_市场周期.md](.tools/dashboard/OPTIMIZATION_M1_市场周期.md)
核心:⓪ 综合结论 banner + ① 康波周期定位卡 + ② 格雷厄姆指数(动态)+ ③ 5 项宏观加 meaning/thresholds + ④ 段标题改提问式
数据缺口:HS300_PE 待补抓(短期用 A50_PE 顶上);M2/CPI 数据滞后到 2025-08

### M2 公司筛选(📋 待动手 · 12-13 h)

文档:[.tools/dashboard/OPTIMIZATION_M2_公司筛选.md](.tools/dashboard/OPTIMIZATION_M2_公司筛选.md)
核心:接入 [.tools/rules/](.tools/rules/) 大师评分引擎 → 候选清单按分数排序 + 高分绿背景 + checkbox 列;每个预设附完整方法论说明卡(7 项硬指标 + 阈值 + 历史背景)

### M3 单公司详情(✅ 全 6 项交付)

文档:[.tools/dashboard/OPTIMIZATION_M3_单公司详情.md](.tools/dashboard/OPTIMIZATION_M3_单公司详情.md)
已交付(2026-05-05):

- ✅ #1 优势/短板 Top3 加归因(复用 `DimResult.note`,新增 Top1+Bot1 拼"💡 一句话定位")
- ✅ #2 七大师投票默认展开 + "📖 评估方法说明"嵌套 expander + 哲学速读全宽
- ✅ #3 4 大区块视觉 banner(A 蓝/B 青/C 绿/D 紫 + 渐变背景 + pill 标签)
- ✅ #4 段顺序重排为 A→B→C→D(快→深递进)
- ✅ #5 6 子 Tab 默认展开
- ✅ #6 提问式标题

**待办**:抽通用 `master_methodology.py` 模块(M2 在 tabs/screener.py 内做了,M3 在 tabs/company.py 内做了,二者解耦但重复维护);跨公司排名归因(ROE 32% 同行第 1)留 v2

### M4 决策中心智能录入(✅ 5/5 全交付)

文档:[.tools/dashboard/OPTIMIZATION_M4_决策中心.md](.tools/dashboard/OPTIMIZATION_M4_决策中心.md)
已交付:

- ✅ #1 批量文本解析([parse_holdings.py](.tools/portfolio/parse_holdings.py)· 6 种格式 · 失败行标红 · 港股 5 位 + ¥ 货币符 + 噪声词过滤)
- ✅ #2 候选清单 UI + 写入 portfolio.yaml(三 tab 共享候选清单 · 逐行 ☑ · `.bak.{timestamp}` 备份 · 写入后自动联动 decisions.duckdb 决策日志)
- ✅ #3 截图 VLM 识别([parse_screenshot.py](.tools/portfolio/parse_screenshot.py)· Claude Vision (claude-sonnet-4-6) · `tool_use` 强 schema · 隐私二次确认 + 友好降级)
- ✅ #4 智能状态识别(🟡 已持仓更新 / 🆕 新增 / ⚠️ 不在 15 家 / 🔴 识别失败 · 字段完整性兜底)
- ✅ #5 再平衡一键执行([rebalance_planner.py](.tools/portfolio/rebalance_planner.py)· 5 规则结构化 · diff 预览 + 二次确认 · 一键 upsert + 自动决策日志 + 原 alerts 字符串保留兜底)
- ✅ 单测合计 55 项全绿(parse_holdings 15 + loader_save 12 + rebalance_planner 14 + parse_screenshot 14)
- ✅ headless streamlit 启动 0 traceback

### M5 Claude 终端(🟢 8/9 收口 · D5 视觉对齐 M1 待做)

文档:[.tools/dashboard/OPTIMIZATION_M5_Claude终端.md](.tools/dashboard/OPTIMIZATION_M5_Claude终端.md)
已交付(D1-D4 + D6-D9):

- ✅ launcher 加 `--health/--logs` 子命令
- ✅ tab 加 spinner + uptime + 端口探测 + 重启按钮 + 日志查看
- ✅ 浮窗加 🤖 toggle(用户可关闭,避免遮挡 ttyd iframe)
- ✅ D6-D9 已落地(详见 OPTIMIZATION_M5)
- ⏸ D5 视觉对齐等 M1 banner 落地后并行

---

## 📝 版本日志

| 日期 | 变更 |
|------|------|
| 2026-05-05 深夜 | **M4 全 5 项收口 + 30 个 checklist 全勾** — 加 #3 tool_use 强 schema + 隐私二次 confirm + #2 写入联动 decisions.duckdb 自动决策日志 + #5 保留原 alerts 字符串兜底 + 候选清单代码字段开放编辑;55 项单测全绿 + headless 0 traceback。**v2.1 整体进度 ≈ 95%**(Phase 1 100% + Phase 2:M0/M2/M3/M4 全交付 / M5 60% / M1 待动手) |
| 2026-05-06 PEG v2 | **PEG 口径再校准** — 用美的理杏仁页面 1.33 反推:口径 = PE-TTM ÷ (净利润 **3 年 CAGR** × 100),end 用**倒数第二份年报**(滞后一年保稳定),美的 2024/2021 = 10.50% / 14.0 PE = **1.33 ✅ 完美对齐**。peg_curve 加 `compute_npat_cagr_3y_lagged`,`build_peg_series` 默认 `method='cagr_3y_lagged'`;输出列名 `ttm_yoy_pct` → `growth_pct`;test_peg_curve.py 全过 |
| 2026-05-06 PEG v1 | **PEG 口径统一为理杏仁标准 (v1)** — 旧用营收 CAGR(`pe / (cagr*100)`),与理杏仁页面差距大(宁德 1.39 vs 0.56);改用净利润 TTM YoY%(`peg_curve.build_peg_series` 已实现,作单一可信来源)。后被 v2 进一步校准 |
| 2026-05-06 | **林奇财务护栏 5 项数据补齐** — 新增 `data/turnover.duckdb` 独立小库 + `.tools/db/fetch_turnover.py`(sina BS+IS 派生);理杏仁 fs API 无周转 metric(已探针 13 种 ValidationError),改走 sina;12 家 × 2820 行 / 1992-2026 全成功;`lynch_classifier.load_metrics_from_db` 加 5 项;`tabs/lynch_analysis._step_3_financial_guardrails` 改走真数据 1/5 → 5/5,GUARDRAIL_THRESHOLDS 6 类型补 inv_days_max / ar_days_max。茅台护栏:✅16.4% / ✅5.09 / 🔴0.72 / 🔴995天(白酒库存合理) / ✅7天 |
| 2026-05-05 21:00 | **ETF 行业对标交付** — 新增 `data/etf.duckdb` 独立小库 + `.tools/db/fetch_etf.py` (AkShare fund_etf_hist_em) + `.config/peers_etf.csv` 45 行(15 家 × 3,去重 35 只 × 484 行 = 16,940 行 / 近 2 年);Dashboard `dashboard_helpers.render_etf_overlay` + tabs/company.py K 线段后渲染基准化叠加图(个股粗实线 + 3 只 ETF 虚线 + 起点=100 + 相对涨幅小表)。test_app.py 12/12 + headless ETF helper 验证 |
| 2026-05-05 晚 | **M3 全 6 项收口** — 续做 #2 七大师投票默认展开 + 方法论嵌套 expander + 哲学速读全宽(用 `master_philosophy.MASTERS` 字典,不动 M2 域);test_app.py 12/12 + headless 4/4。**v2.1 整体进度 ≈ 88%**(Phase 1 100% + Phase 2:M0/M2/M3 全交付 / M4 60% / M5 60% / M1 待动手) |
| 2026-05-05 | **进入 Phase 2 模块优化** — M0-M5 6 份 OPTIMIZATION 文档落位;M3 交付 5/6 + M4 #1+#2+#4 + M5 D1-D4 上线;M0/M1/M2 文档齐待动手。**v2.1 整体进度 ≈ 75%**(Phase 1 100% + Phase 2 ~50% 加权) |
| 2026-05-04 | **dash-01 完整交付 + Phase 1 MVP 收口** — fetch_macro 真实抓取 20,020 行 + header_thermometer 5 项徽章 + tabs/market.py 三段 L1 Tab,AppTest 9/9 通过 |
| 2026-05-04 00:10 | **Step 0 前置完成** — 创建 dash-01 stub 三件套,wire 到 8 tab 结构,AppTest 0 regression |
| 2026-05-03 22:55 | 并行会话交付 dash-02/03/04 雏形 |
| 2026-05-03 22:42 | [PROJECT_PLAN_v2.1_dashboard.md](PROJECT_PLAN_v2.1_dashboard.md) 起草 |

---

📧 **联系**:renmingyang@proton.me
