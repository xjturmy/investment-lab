---
name: 工具脚本参考
description: 所有脚本工具的功能、使用方法、常见问题
type: reference
---

# 工具脚本使用手册

## 快速启动

所有脚本运行前，激活虚拟环境：
```bash
cd /Users/gongyong/Desktop/Keyi/preson
source .venv/bin/activate
```

---

## 📋 脚本清单

### 高优先级脚本（主要使用）

#### 1. `update_pipeline.py` - ⭐ 一键更新 + 整合
**位置**：`.tools/data_consolidator/`

**功能**：
- 抓取最新数据（估值 + 财务模块）
- 自动整合到 `历史数据/*.csv`
- 生成/更新 `摘要.md`

**使用**：
```bash
python3 .tools/data_consolidator/update_pipeline.py
```

**参数**：无

**输出**：
- `02_companies/*/01_基本面数据/历史数据/*.csv` - 合并后的数据
- `02_companies/*/01_基本面数据/摘要.md` - 自动生成的摘要

**常见问题**：
- Q: 卡住了怎么办？A: 通常是理杏仁 API 超时，等 5 分钟重试
- Q: 数据不完整？A: 检查 `.temp/logs/` 日志

---

#### 2. `batch_update_recent_wide.py` - 批量更新估值数据
**位置**：`.tools/lixinger-archiver/`

**功能**：更新所有公司的估值数据（PE、PB、PS、股息率等）

**使用**：
```bash
python3 .tools/lixinger-archiver/batch_update_recent_wide.py \
  --companies-csv .config/companies.csv \
  --base-dir 02_companies \
  --days 365
```

**关键参数**：
- `--days` - 回溯天数（365 = 1 年）
- `--companies-csv` - 公司清单文件位置
- `--base-dir` - 输出目录

**输出**：`02_companies/*/01_基本面数据/01_估值分析/*.csv`

---

#### 3. `batch_update_fs_modules.py` - 财务模块抓取（⚠️ 当前有问题）
**位置**：`.tools/lixinger-archiver/`

**功能**：抓取财务模块（02-05）的 10 年历史数据

**使用**：
```bash
python3 .tools/lixinger-archiver/batch_update_fs_modules.py \
  --companies-csv .config/companies.csv \
  --base-dir 02_companies \
  --years 10
```

**已知问题**：
- 在第 3 家公司（蜜雪集团）处中断
- 脚本无重试机制，单点失败导致全局停止
- **修复进行中**（预计 2026-05-08）

**调试步骤**：
1. 检查 `.temp/logs/` 日志
2. 检查网络连接（`ping lixinger.com`）
3. 确认 Token 有效

---

#### 4. `cross_analysis.py` - 跨公司对比分析
**位置**：`.tools/data_consolidator/`

**功能**：生成 15 家公司全景对比表

**使用**：
```bash
python3 .tools/data_consolidator/cross_analysis.py
```

**输出**：
- `02_companies/_汇总/全景.md` - 一屏看全
- `02_companies/_汇总/估值对比.csv` - 估值排行
- `02_companies/_汇总/盈利对比.csv` - 盈利排行

---

#### 5. `extract_recent_data.py` - 最近一月数据切片
**位置**：`.tools/`

**功能**：从各公司的长期数据中提取最近 30 天的切片

**使用**：
```bash
python3 .tools/extract_recent_data.py
```

**输出**：`02_companies/*/01_基本面数据/00_最近一月数据/`

---

### 中等优先级脚本

#### 6. `fetch_tushare_broker_analysis.py` - 券商研报更新
**位置**：`.tools/`

**功能**：从 Tushare Pro 拉取最新券商研报和评级

**使用**：
```bash
python3 .tools/fetch_tushare_broker_analysis.py
```

**注意**：需要有效的 Tushare Pro 账号

---

#### 7. `batch_broker_analysis.py` - 批量券商分析
**位置**：`.tools/`

**功能**：批量更新所有公司的券商分析

**使用**：
```bash
python3 .tools/batch_broker_analysis.py
```

---

## 📊 数据流向图

```
理杏仁 API
  ↓
batch_update_recent_wide.py (估值)
batch_update_fs_modules.py (财务)
  ↓
02_companies/*/01_基本面数据/*.csv
  ↓
update_pipeline.py (整合)
  ↓
02_companies/*/01_基本面数据/历史数据/
+ 02_companies/*/01_基本面数据/摘要.md
  ↓
cross_analysis.py
  ↓
02_companies/_汇总/
```

---

## 🔍 日志与调试

### 日志位置
- `.temp/logs/` - 脚本执行日志
- `.temp/recent_month_extract/` - 临时输出

### 查看日志
```bash
ls -lh .temp/logs/
tail -f .temp/logs/latest.log  # 实时查看
```

### 常见错误信息
| 错误 | 原因 | 解决 |
|------|------|------|
| `ConnectionError` | 网络问题 | 检查网络，稍后重试 |
| `401 Unauthorized` | Token 过期 | 更新 `.config/.lixinger_token` |
| `Timeout` | API 响应慢 | 等待后重试 |
| `KeyError` | 数据格式变化 | 更新脚本或检查 API 文档 |

---

## 🚀 典型工作流程

### 周更新流程
```bash
# 1. 激活环境
source .venv/bin/activate

# 2. 一键更新（推荐）
python3 .tools/data_consolidator/update_pipeline.py

# 3. 生成对比分析
python3 .tools/data_consolidator/cross_analysis.py

# 4. 查看输出
cat 02_companies/_汇总/全景.md
```

### 月更新流程
```bash
# 同上，然后：

# 5. 更新最近一月切片
python3 .tools/extract_recent_data.py

# 6. 更新券商研报
python3 .tools/fetch_tushare_broker_analysis.py
```

---

## 🔧 快速命令（已配置）

在 `.claude/settings.json` 中定义了快捷命令：

```bash
# 一键更新
/fast update-pipeline

# 跨公司分析
/fast cross-analysis

# 更新估值
/fast update-companies
```

---

## 📝 备注

- Token 通常存储在 `.config/` 中，自动读取
- 所有脚本都生成日志，遇到问题先查日志
- 大数据量抓取可能需要 5-10 分钟，请耐心等待

---

**最后更新**：2026-05-02
