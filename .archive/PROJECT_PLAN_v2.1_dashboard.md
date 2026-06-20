# 🎨 preson v2.1 — Dashboard 重构(可视化子项目)

> v2.0 的可视化主线独立成 v2.1 子项目 — 4 个并行子模块,3-4 天墙上时间完工。
>
> **项目期限**:2026-05-04 ~ 2026-05-23(约 2-3 周,可与 v2.0 其他维度并行)
> **当前版本**:v2.1(2026-05-03 起草,基于 v1.0 tag `ddfc35f` + v2.0 W0 已交付资产)
> **配套文档**:[PROJECT_PLAN_v2.md](PROJECT_PLAN_v2.md) v2.0 总计划 | [PROGRESS_v2.md](PROGRESS_v2.md) v2.0 进度
>
> **与 v2.0 关系**:v2.1 替换 v2.0 维度 1 体验层中 1.1 / 1.2 / 1.3 三任务的"工程切片",重新拆为 dash-01 ~ dash-04 四个并行子模块。**v2.0 验收标准不变**,只是实现路径更清晰。

---

## 🎯 v2.1 愿景

把 v2.0 维度 1 体验层从"3 个串行任务"变成"4 个并行子模块",**真实可同步推进 / 文件不冲突 / 验收独立**。

### 核心动机

1. **v2.0 W0 已部分提前交付**(主页 Tab + 决策日志 Tab),但 6 Tab 视觉风格割裂
2. **L1-L0 四层架构已提出**(市场 → 筛选 → 个股 → 决策中心),需要落地
3. **用户想并行同步推进**,而 v2.0 任务粒度太粗(1.1 一个任务做 2 周)
4. **app.py 已涨到 1277 行**,继续单文件迭代会越改越乱,必须模块化拆分

### 一句话定位

**v2.1 = 把"Dashboard 重设计"从一道大菜拆成四个小盘,4 人(或 2 人 / 1 人 4 上下午)同时下厨。**

---

## 🏗️ L1-L0 四层架构

```text
┌────────────────────────────────────────────────────────────────────┐
│ 顶部全局栏  市场温度计(5 项宏观)  ·  ❓Claude 助手浮窗(右下)    │
├────────────────────────────────────────────────────────────────────┤
│  ┌────────────┐   ┌────────────┐   ┌────────────┐   ┌────────────┐│
│  │ L1 市场    │ ≫ │ L2 筛选    │ ≫ │ L3 个股    │ ≫ │ L0 决策中心││
│  │ (周期)     │   │ (发现)     │   │ (深度)     │   │ (闭环)     ││
│  └────────────┘   └────────────┘   └────────────┘   └────────────┘│
│   现在好时机吗     哪些值得看      该买卖持有       持仓 + 档案   │
└────────────────────────────────────────────────────────────────────┘
```

**自上而下决策流**:从市场到个股到决策,一条主路径,无 6 Tab 平铺乱跳。

**复杂度评级**:中等(4 Tab + 1 浮窗,信息密度高但不挤,5 秒判断 / 30 秒下钻 / 3 分钟决策)。

---

## ⚙️ 前置(Step 0):app.py 模块化拆分

**目的**:让 4 子模块并行不冲突。

**改动**:

```text
.tools/dashboard/
├── app.py                        ← 薄壳(layout + 路由,~80 行)
├── tabs/                         ← 新建,每 tab 独立文件
│   ├── home.py                   (W0 已有,后续被 dash-03 重写)
│   ├── overview.py               (v1.0 全景红绿灯,过渡保留)
│   ├── company.py                (v1.0 公司详情,被 dash-03 合并)
│   ├── compare.py                (v1.0 横向对比,被 dash-03 合并)
│   ├── decisions.py              (W0 已有,被 dash-04 重写)
│   └── terminal.py               (Claude 终端,降级保留)
├── score_card.py                 (W0 已有,被 dash-03 扩展)
├── header_thermometer.py         ← dash-01 新建(横切组件)
├── floating_widget.py            ← dash-04 新建(横切组件)
├── screener.py                   ← dash-02 新建
├── presets.yaml                  ← dash-02 新建
├── peer_radar.py                 ← dash-03 新建
└── decision_timeline.py          ← dash-03 新建
```

**工作量**:~30 分钟(纯拆分,行为不变)
**验收**:AppTest 跑全 6 tab 切换 0 regression

---

## 4 个并行子模块

### 速览

| ID | 名称 | 对应层 | 工作量 | 独立度 | v2.0 任务映射 |
|----|------|--------|------:|-------:|---|
| **dash-01** | 📊 市场周期 + 温度计 | L1 + 横切 | 2-3 天 | ⭐⭐⭐⭐⭐ | 1.1 + 4.1 部分 |
| **dash-02** | 🔍 公司筛选 + 散点矩阵 | L2 | 2-3 天 | ⭐⭐⭐⭐⭐ | 1.1 |
| **dash-03** | 📈 个股全景 + 大师矩阵 | L3 | 2-3 天 | ⭐⭐⭐⭐ | 1.1 |
| **dash-04** | 💼 决策中心 + 浮窗 | L0 + 横切 | 3-4 天 | ⭐⭐⭐ | 1.2 + 1.3 + 2.1 整合 |

**总工作量** ≈ 9-13 天 / **并行墙上时间** ≈ 3-4 天

---

## 📊 dash-01:市场周期 + 顶部温度计

> **唯一任务**:回答"现在是好时机吗?"

### 范围

1. **数据层**:AkShare 抓 5 项宏观(M2 / CPI / 10Y 国债 / USD / A50),DuckDB 新建 `macro` 表
2. **L1 Tab UI**:温度计区 + 指数 PE 分位带 + 行业 PE 热力图 + 持仓水位侧栏
3. **横切组件**:顶部全局温度计栏(任何 Tab 都能看到)

### 文件清单

| 文件 | 类型 | 行数估 | 用途 |
|------|------|------:|------|
| `.tools/db/fetch_macro.py` | 新建 | ~150 | AkShare 抓 5 项 + 入库 |
| `.tools/db/ingest.py` | 改动 | +30 | 加 macro 表 DDL |
| `.tools/dashboard/tabs/market.py` | 新建 | ~200 | L1 Tab UI |
| `.tools/dashboard/header_thermometer.py` | 新建 | ~80 | 顶部全局栏组件 |
| `.tools/dashboard/app.py` | 改动 | +5 | 注册 market tab + 顶部栏 |

### 数据依赖

仅 AkShare(已配置)。**完全自包含**。

### 验收标准

- [ ] `python3 .tools/db/fetch_macro.py` 跑通,DuckDB 有 `macro` 表 5+ 行
- [ ] 顶部温度计在所有 Tab 都显示(切 Tab 不消失)
- [ ] L1 Tab 三屏完整:5 宏观 + 3 指数分位 + 28 行业热力 + 持仓水位
- [ ] AppTest 切 L1 Tab 0 exception

---

## 🔍 dash-02:公司筛选 + 散点矩阵

> **唯一任务**:回答"15 家里哪些值得看?"

### 范围

1. **筛选引擎**:`screener.py` 读 DuckDB 多表按条件过滤
2. **筛选预设**:3 套(巴菲特式 / 格雷厄姆深度 / 成长加速)+ 自定义
3. **L2 Tab UI**:条件滑块 + 散点矩阵(2D)+ 候选清单 + 观察池写入

### 文件清单

| 文件 | 类型 | 行数估 | 用途 |
|------|------|------:|------|
| `.tools/dashboard/screener.py` | 新建 | ~150 | 筛选引擎核心 |
| `.tools/dashboard/presets.yaml` | 新建 | ~80 | 3 套预设 + 自定义 schema |
| `.tools/dashboard/tabs/screener.py` | 新建 | ~200 | L2 Tab UI |
| `.temp/watchlist.md` | 运行时 | — | 观察池存储 |
| `.tools/dashboard/app.py` | 改动 | +3 | 注册 screener tab |

### 数据依赖

- DuckDB 已有 `valuation` / `profitability` / `growth` / `safety`
- W0 `multi_master.py` 输出
- **无外部依赖**

### 验收标准

- [ ] "巴菲特式"预设跑出茅台/招行/恒瑞类(ROE>15% & 现金流良好)
- [ ] 散点矩阵 X=PE 分位 Y=ROE,颜色=F-Score,大小=持仓权重 渲染正确
- [ ] 勾选公司 → `.temp/watchlist.md` 更新
- [ ] AppTest 切 3 个预设无 exception

---

## 📈 dash-03:个股全景 + 大师矩阵

> **唯一任务**:回答"该买/卖/持有?"

### 范围

1. **整合三 Tab → 一全景页**:把 v1.0「公司详情」「横向对比」整进 W0「公司主页」,用 expander 折叠
2. **大师矩阵集成**:`multi_master.py` 输出绑到主页中部
3. **同行雷达叠加**:同行业 5 家公司雷达图叠加
4. **决策时间线**:从 `decisions.duckdb` 取本公司决策展示
5. **一键补录决策按钮**:顶部固定按钮,自动带入公司+今日数据

### 文件清单

| 文件 | 类型 | 行数估 | 用途 |
|------|------|------:|------|
| `.tools/dashboard/score_card.py` | 改动 | +120 | 加 `master_matrix()` 函数 |
| `.tools/dashboard/peer_radar.py` | 新建 | ~100 | 同行雷达 helper |
| `.tools/dashboard/decision_timeline.py` | 新建 | ~80 | 本公司决策时间线 helper |
| `.tools/dashboard/tabs/company.py` | 改动 | 重写 ~250 | L3 全景 Tab(替换原 home/detail/compare) |
| `.tools/dashboard/tabs/{detail,compare}.py` | 删除 | -300 | 内容已迁入 company.py |
| `.tools/dashboard/app.py` | 改动 | -2 | 移除 detail/compare tab |

### 数据依赖

- W0 已有:`score_card.py` / `multi_master.py` / `decisions.duckdb`
- v1.0 已有:DuckDB 全表
- **无外部依赖**

### 验收标准

- [ ] 茅台公司页:雷达 + 5 卡片 + 4 大师矩阵 + 同行 5 家叠加雷达 + 估值带 + 决策时间线 全显示
- [ ] 折叠 expander 默认收起 4 个深度区
- [ ] "➕ 一键补录"按钮 → 跳到 L0,公司字段已带入
- [ ] 同行雷达对茅台显示其他白酒公司对比

---

## 💼 dash-04:决策中心 + 右下浮窗

> **唯一任务**:闭环 — 我的持仓 + 决策档案 + 月报

### 范围

1. **持仓总览(L0 上)**:权重饼图 / 浮盈浮亏 / 行业集中度 / 加权 F-Score
2. **决策日志(L0 中)**:沿用 W0,加"决策审计提示"(买入超 3 个月自动 ping)
3. **月报历史(L0 下)**:列表 + 查看 markdown / PDF
4. **月报落地化**:LaunchAgent 月度 cron + PDF 渲染 + 邮件
5. **右下浮窗**:固定位置,3 选项(问 Claude / 补录决策 / 看月报)

### 文件清单

| 文件 | 类型 | 行数估 | 用途 |
|------|------|------:|------|
| `.tools/portfolio/holdings_view.py` | 新建 | ~200 | 持仓总览数据装配 |
| `.tools/portfolio/render_monthly_pdf.py` | 新建 | ~100 | markdown → PDF (weasyprint) |
| `.tools/portfolio/send_monthly_email.py` | 新建 | ~80 | SMTP 邮件发送 |
| `.tools/portfolio/com.preson.monthly.plist` | 新建 | ~30 | LaunchAgent 模板(每月 1 号 09:00) |
| `.tools/dashboard/floating_widget.py` | 新建 | ~80 | 右下浮窗组件(横切) |
| `.tools/dashboard/tabs/decision_center.py` | 新建 | ~250 | L0 三段式 Tab |
| `.tools/dashboard/tabs/decisions.py` | 删除 | -200 | 内容并入 decision_center.py |
| `.tools/dashboard/app.py` | 改动 | +5 | 注册新 tab + 浮窗 |

### 数据依赖

- W0 已有:`decisions.duckdb` / `monthly_review.py` / `portfolio.yaml`
- 浮窗的"市场温度"展示**软依赖 dash-01**(降级:dash-01 没完成时显示"温度计待启动")

### 验收标准

- [ ] L0 三段式:持仓饼图 / 决策日志 / 月报列表 全显示
- [ ] `python3 .tools/portfolio/render_monthly_pdf.py --month 2026-04` 出 PDF
- [ ] `python3 .tools/portfolio/send_monthly_email.py` 发到自己邮箱(测试)
- [ ] LaunchAgent 安装后 `launchctl list | grep monthly` 能看到
- [ ] 右下浮窗在所有 Tab 都显示,3 选项可用
- [ ] AppTest 整页 0 exception

---

## 🔄 协作约定

### 共享文件清单

| 文件 | 涉及模块 | 协调方式 |
|------|----------|----------|
| `.tools/dashboard/app.py` | dash-01/02/03/04 | 各加 1 行 import + 1 行 tab 注册,顺序无关,语义独立 |
| `.tools/db/ingest.py` | dash-01 | 仅 dash-01 改 |
| `.tools/dashboard/score_card.py` | dash-03 | 仅 dash-03 改(其他模块只读) |

### Git 工作流(可选)

- 每个 module 在自己 branch:`v2-dash-01` / `v2-dash-02` / `v2-dash-03` / `v2-dash-04`
- 完成后回 `main` 合并(或 rebase)
- 不开 branch 也可,4 模块文件几乎不重合,直接 main 推也能避开冲突

### 合并节奏

- 每个 module 完成 → 立即合 `main`(不等其他模块)
- AppTest 在每次合并后跑一次,作为防止 regression 的保险

---

## 📅 时间表(以 2026-05-04 起算)

| 时间 | 任务 |
|------|------|
| Day 0(今天 5/3 晚)| Step 0 前置:app.py 模块化拆分(我做)|
| Day 1-3(5/4 ~ 5/6)| 4 模块并行启动 — 你认领的 + 我做的同步推进 |
| Day 4(5/7)| 中期同步:跑 AppTest,合并已完成模块 |
| Day 5-6(5/8 ~ 5/9)| 收尾 + 联调 + 浏览器实测 |
| Day 7(5/10,W1 启动日)| v2.1 commit + tag `v2.1-dash-mvp` |
| W1-W2 后续(5/10 ~ 5/23)| 浏览器实测发现的问题修补 + UI 打磨 + 文档 |

**关键节点**:Day 7 = v2.0 W1 计划启动日 = v2.1 收尾日,**v2.1 不阻塞 v2.0 其他维度按计划开工**。

---

## 🎯 v2.1 成功度量

完成时全部满足:

- [ ] **5 Tab 一致风格**:L1/L2/L3/L0 + Claude 浮窗,视觉无割裂感
- [ ] **任意 Tab 能看市场温度**:顶部全局栏(横切组件)
- [ ] **任意页能补录决策**:右下浮窗(横切组件)
- [ ] **L1 提供周期判断**:5 宏观 + 3 指数 PE + 行业热力 + 持仓水位
- [ ] **L2 提供 5 秒筛选**:3 预设一键应用,散点矩阵直观
- [ ] **L3 提供 30 秒判断**:雷达 + 5 卡片 + 大师矩阵,不到 1 屏
- [ ] **L0 闭环决策档案**:持仓 + 日志 + 月报全部一页
- [ ] **AppTest 全过 0 regression**

**反向度量**(失败信号):

- ❌ 单页加载 > 3 秒
- ❌ 4 模块合并出现 merge 冲突
- ❌ 任何 Tab 切换有 exception

---

## 🚫 v2.1 不做(明确范围)

- ❌ **手机原生适配** — 移动端走 v2.0 1.2 月报 PDF / 邮件简报路线
- ❌ **多用户 / 分享** — 个人投资工具
- ❌ **黑暗模式 / 主题切换** — Streamlit 默认即可
- ❌ **国际化** — 全中文够用
- ❌ **Tab 4 ttyd 嵌入修复** — v1.0 已转方案 B(VS Code 旁挂),浮窗里点"问 Claude"跳 VS Code

---

## 🤔 待决策(启动前)

| # | 问题 | 推荐 | 你的决定 |
|---|------|------|---------|
| 1 | Step 0 前置 app.py 拆分 | 我做 | ⏳ |
| 2 | 你认领哪几个 module | 任选 1-2 个(2/4 逻辑较清晰) | ⏳ |
| 3 | git branch 工作流 | 不开 branch 直接 main(文件几乎不重合) | ⏳ |
| 4 | dash-04 月报输出格式 | weasyprint PDF + markdown 邮件双轨 | ⏳ |
| 5 | 横切组件温度计是否在 dash-01 顶部全局栏 vs 各 Tab 自己内嵌 | 全局栏(在 app.py 里 render 一次)| ⏳ |

---

## 🔄 与 v2.0 / v1.0 的关系

| 项 | 关系 |
|---|---|
| **v1.0 资产** | 100% 沿用(DuckDB / MCP / 8 大师评分 / portfolio.yaml)|
| **v2.0 W0 已交付** | 100% 沿用(主页雷达 / 决策日志 / multi_master 全部接到 dash-01~04)|
| **v2.0 任务 1.1 / 1.2 / 1.3** | 由 v2.1 dash-01~04 实现并完成 |
| **v2.0 任务 4.1 数据广度** | 部分由 dash-01 完成(macro 表)|
| **v2.0 维度 2/3/4 其他任务** | 不在 v2.1 范围,按 v2.0 计划继续 |

**完成 v2.1 = 自动完成 v2.0 维度 1 体验层 + 部分维度 4 数据广度。**

---

## 📝 版本记录

| 日期 | 变更 |
|------|------|
| 2026-05-03 23:55 | v2.1 计划起草 — 基于 v2.0 W0 多线提前推进的进度,把维度 1 体验层重新拆为 dash-01 ~ dash-04 四个并行子模块;L1-L0 四层架构定稿;3-4 天墙上时间收尾,Day 7 与 v2.0 W1 启动日对齐 |

---

## 📌 下一动作

1. **回答 5 项待决策**(上面表格)
2. **认领模块**(告诉我"我做 dash-X / dash-Y")
3. **我立即开工**:
   - Step 0 前置 app.py 模块化拆分
   - 你没认领的 dash-XX 我并行做
   - 起 PROGRESS_v2.1_dashboard.md 跟踪进度

---

📧 **联系**:renmingyang@proton.me
