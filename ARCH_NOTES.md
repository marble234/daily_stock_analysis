# 架构说明（ARCH_NOTES）

> 本文基于 `README.md`、`AGENTS.md`、`main.py`（前 300 行入口 + 运行分发）、`src/core/` 与 `data_provider/` 的实际代码整理，作为工程视角的架构速览。若与代码现状不符，以代码为准。

## 1. 项目定位

股票智能分析系统，覆盖 A 股、港股、美股、日股、韩股、台股及 ETF。核心链路：

```
抓取数据 → 技术分析 / 新闻检索 → LLM 分析 → 生成报告 → 通知推送
```

支持多种运行形态：本地 CLI、GitHub Actions 定时任务、Docker、FastAPI 服务（Web / API）、Electron 桌面端。

## 2. 目录与模块职责

后端逻辑集中在 `src/`、`data_provider/`、`api/`、`bot/`。

| 目录 | 职责 |
| --- | --- |
| `main.py` | 分析任务主入口，命令行解析、环境 bootstrap、运行模式分发 |
| `server.py` | FastAPI 服务入口 |
| `src/core/` | 主流程编排（分析流水线、大盘复盘、交易日历、回测引擎、配置管理） |
| `src/services/` | 业务服务层（情报、社交舆情、市场结构/热点、决策信号提取、诊断等） |
| `src/repositories/` | 数据访问层 |
| `src/schemas/` | Schema / 数据结构（含 `report_schema.py`） |
| `src/analyzer`（模块） | LLM 分析器 `GeminiAnalyzer`、`AnalysisResult` 及决策字段处理 |
| `src/notification*.py`、`src/notification_sender/` | 通知服务与各渠道 sender |
| `src/services/report_renderer.py`、`src/report_language.py` | 报告渲染与多语言本地化 |
| `data_provider/` | 多数据源适配、优先级排序与故障切换（fallback） |
| `api/` | FastAPI API |
| `bot/` | 机器人接入（含 `BotMessage` 模型） |
| `apps/dsa-web/` | Web 前端 |
| `apps/dsa-desktop/` | Electron 桌面端 |
| `scripts/`、`.github/`、`docker/` | 脚本、CI/发布/每日任务工作流、容器化 |

> 说明：AGENTS.md 速览提到的 `src/reports/` 目录在当前代码中不存在；报告生成实际由 `NotificationService`（`src/notification.py`）与 `src/services/report_renderer.py` 承担。

### `src/core/` 关键文件

- `pipeline.py`：`StockAnalysisPipeline`，分析主流程调度器（本文重点）。
- `market_review.py` / `market_review_runtime.py` / `market_review_lock.py`：大盘复盘生成、运行时与分布式锁。
- `trading_calendar.py`：交易日历，市场判定 `get_market_for_stock`、交易日 `get_effective_trading_date`、市场阶段上下文 `build_market_phase_context`、`is_market_open`。
- `market_profile.py` / `market_strategy.py`：市场画像与策略。
- `config_manager.py` / `config_registry.py`：配置管理与注册。
- `backtest_engine.py`：回测引擎。

### `data_provider/` 关键文件

- `base.py`：`BaseFetcher`（抽象基类，`priority` 字段，数字越小越优先）与 `DataFetcherManager`（统一入口、故障切换、流控）。
- 行情 fetcher：`efinance_fetcher`、`akshare_fetcher`、`tencent_fetcher`、`pytdx_fetcher`、`tushare_fetcher`、`baostock_fetcher`、`yfinance_fetcher`、`longbridge_fetcher`、`tickflow_fetcher`、`finnhub_fetcher`、`alphavantage_fetcher`。
- 基本面：`fundamental_adapter.py`（AkShare，fail-open + `source_chain`）、`yfinance_fundamental_adapter.py`（港/美股）。
- 其他：`realtime_types.py`（`ChipDistribution`、统一实时行情类型）、`us_index_mapping.py`（美股/指数识别与映射）、`tw_institutional_fetcher.py`。

## 3. 程序入口与运行模式（main.py）

`main.py` 在 import 阶段即执行 `setup_env()` 加载 `.env`，并按 `USE_PROXY` 决定是否设置本地代理（GitHub Actions 环境跳过）。`StockAnalysisPipeline` 通过惰性描述符导入，供 API / bot 消费方按需加载。

`main()`（约 1238 行起）解析参数后按以下顺序分发：

1. **Web / API 服务**：`--serve` / `--webui`（映射到 serve）或 `WEBUI_ENABLED`。非 Actions 环境下调用 `start_api_server`，并按需启动 bot 流式客户端与运行时调度器（`runtime_scheduler` 接管调度）。
2. **`--serve-only` / `--webui-only`**：仅起服务，不自动分析，通过 `/api/v1/analysis/analyze` 触发。
3. **`--backtest`**：走 `BacktestService`。
4. **`--market-review`**：仅大盘复盘（独立交易日检查，不复用个股过滤器）。
5. **`--schedule` / `SCHEDULE_ENABLED`**：定时任务循环，周期调用 `run_full_analysis`。
6. **默认单次分析**：直接 `run_full_analysis`。

`--dry-run`（仅取数不分析）、`--debug`、`--stocks`、`--no-notify`、`--single-notify`、`--force-run`、`--no-market-review` 等为跨模式的行为开关。

### `run_full_analysis`（约 663 行）—— 个股 + 大盘编排

1. 刷新股票指数缓存；`--stocks` 未指定时热加载 `STOCK_LIST`。
2. **交易日过滤**：按股票所属市场逐个判断交易日（`_compute_trading_day_filter`），全部休市则跳过（可 `--force-run` 强制）。
3. 计算是否合并推送（`merge_notification`，Issue #190）与是否启用当日大盘上下文。
4. 构造 `StockAnalysisPipeline`；若启用大盘上下文，先 prime 当日 `DailyMarketContext`。
5. 调用 `pipeline.run(...)` 执行个股分析。
6. 若启用大盘复盘（`should_run_market_review`）：能复用本轮上下文则跳过重复复盘并复用报告；否则加共享锁执行 `run_market_review`。
7. 按合并 / 单股 / 常规策略完成通知。

## 4. 分析主流程（StockAnalysisPipeline）

### 4.1 初始化（`__init__`）

集中装配各协作模块：`get_db()`（存储）、`DataFetcherManager`（数据源）、`StockTrendAnalyzer`（技术分析）、`GeminiAnalyzer`（LLM）、`NotificationService`、`MarketStructureService`、可选 `MarketHotspotService` / `SearchService` / `SocialSentimentService`。所有可选服务初始化失败均 fail-open（记录告警，不阻断主流程）。并发数 `max_workers` 默认取配置（较低以规避反爬）。

### 4.2 批量入口 `run()`（约 2937 行）

1. 解析股票列表（缺省用配置自选股）。
2. 冻结本轮统一参考时间 `current_time`，避免跨市场收盘边界导致目标交易日不一致。
3. 股票数 ≥ 5 时批量预取日线、实时行情与股票名称，共享缓存。
4. 从配置解析报告类型（`ReportType.SIMPLE/BRIEF/FULL`）、单股推送开关、分析间隔。
5. **`ThreadPoolExecutor` 并发**执行 `process_single_stock`（内部调用 `analyze_stock`）；`as_completed` 收集结果。
6. 单股推送模式下逐只即时推送；否则收集完毕后统一处理。
7. 无论是否推送均先 `_save_local_report` 保存本地报告；再按 skip / merge / 常规发送通知。

单股失败仅记录告警、不计入汇总，不影响整体（全局异常隔离）。

### 4.3 单只股票分析 `analyze_stock()`（约 370 行）

按步骤组织，每步失败尽量降级而非中断：

1. 市场判定与市场阶段上下文（`build_market_phase_context`）、当日大盘上下文加载。
2. **实时行情**：`fetcher_manager.get_realtime_quote`（可禁用；失败降级为历史收盘价）。
3. **筹码分布**：`fetcher_manager.get_chip_distribution`（带熔断，失败可降级）。
4. **模式判定**：显式 `agent_mode`、请求携带 skills、或配置了具体 `agent_skills` 时切换 **Agent 分析链路**（`_analyze_with_agent`）；否则走传统链路。
5. **基本面聚合**：`get_fundamental_context`（带预算超时，失败返回 partial/failed 结构，不影响技术面/新闻）；附加所属板块、概念排名、市场结构上下文；写入基本面快照（write-only，fail-open）。
6. **趋势分析**：从 DB 取历史 K 线（约 60 交易日），盘中用实时行情增补后 `StockTrendAnalyzer.analyze`。
7. **多维度情报搜索**（传统链路）：`search_comprehensive_intel`（最多 5 次），格式化为新闻上下文并存库；美股追加社交舆情；合并本地已持久化情报。
8. **上下文整合**：`_enhance_context` 合入实时行情、筹码、趋势、基本面、市场阶段、组合上下文；盘中用实时 OHLC + MA 覆盖 today。
9. **LLM 分析**：构建 context pack，调 `analyzer.analyze`（流式进度回调），全程 `run_diagnostics` 记录 LLM 运行。
10. **结果后处理**：回填价格、`chip_structure` / `price_position` fallback、结构稳定化、阶段决策护栏、当日大盘护栏、决策动作字段刷新。
11. **持久化**：`save_analysis_history` 存报告与快照，成功后 `extract_decision_signal` 抽取决策信号。

Agent 链路（`_analyze_with_agent`）复用趋势/筹码/基本面结果，经 `build_agent_executor` 运行 Agent，`_agent_result_to_analysis_result` 将 dashboard 转为 `AnalysisResult`（大量字段缺失时用趋势结果兜底并标记 `trend:fallback`），后处理与持久化逻辑与传统链路对齐。

## 5. 数据源与 fallback

统一入口为 `DataFetcherManager`（`data_provider/base.py`）。所有 fetcher 继承 `BaseFetcher`，用 `priority`（数字越小越优先）排序；`_init_default_fetchers` 按配置动态装配可选源。

### 5.1 日线行情优先级（来自 `__init__.py` 文档 + `_init_default_fetchers`）

**配置了 `TUSHARE_TOKEN` 时**（Tushare 动态提升到最高）：

1. TushareFetcher (P0)
2. EfinanceFetcher (P0)
3. AkshareFetcher (P1)
4. PytdxFetcher (P2)
5. BaostockFetcher (P3)
6. YfinanceFetcher (P4)

**未配置 `TUSHARE_TOKEN` 时**：

1. EfinanceFetcher (P0)
2. AkshareFetcher (P1)
3. PytdxFetcher (P2)
4. TushareFetcher (P2，实际不可用)
5. BaostockFetcher (P3)
6. YfinanceFetcher (P4)
7. LongbridgeFetcher (P5，美股/港股兜底)

可选源（按配置追加）：TickFlow（`tickflow_priority`，默认 2）、Longbridge、Finnhub、AlphaVantage。

### 5.2 切换逻辑（`get_daily_data`）

1. 先按市场过滤可用 fetcher（`_filter_daily_fetchers_for_market`），再按能力过滤（`_filter_fetchers_by_capability`）。
2. 按优先级依次尝试，逐次记录「尝试 N/总数」「失败 N/总数」日志与 `fallback_to`（下一候选源）。
3. 命中即返回 `(df, source_name)`；全部失败返回空。
4. 实时行情 `get_realtime_quote` 另有 `realtime_source_priority` 配置驱动的独立优先级链，并支持 `fallback_from` 标记。

原则：**单一数据源失败不拖垮主流程**；字段做标准化，带缓存、超时与流控。

### 5.3 基本面 fallback（`fundamental_adapter.py`）

A 股走 AkShare 适配器，对成长、业绩预告、分红、机构、十大股东、资金流、龙虎榜等能力逐项探测，成功项写入 `source_chain`（如 `growth:xxx`），失败项 fail-open 跳过；港/美股走 `yfinance_fundamental_adapter`。整体返回带 `coverage` 与 `source_chain` 的结构，供 LLM 上下文与快照使用。

## 6. 报告生成链路

- 报告类型枚举 `ReportType`：`SIMPLE` / `BRIEF` / `FULL`（由配置 `report_type` 决定）。
- 汇总报告：`_generate_aggregate_report`（pipeline.py 3759）优先调用 `notifier.generate_aggregate_report`，否则按类型回退到 `generate_brief_report` / `generate_dashboard_report`。
- 单股报告：`_send_single_stock_notification` 按类型选择 `generate_dashboard_report`（FULL）/ `generate_brief_report`（BRIEF）/ `generate_single_stock_report`（SIMPLE）。
- 渲染实现集中在 `NotificationService`（`src/notification.py`，含 `generate_dashboard_report` 等）与 `src/services/report_renderer.py`；多语言经 `src/report_language.py` 本地化（趋势、操作建议、置信度等）。
- 报告数据源为 `AnalysisResult.dashboard`（核心结论、作战计划 battle_plan、情报 intelligence/风险警报等结构）。
- 本地留档：`_save_local_report` → `notifier.save_report_to_file`（与推送解耦，dry-run 不保存）。

## 7. 通知链路

`NotificationService`（`src/notification.py`）为统一门面，聚合路由、噪声控制、能力探测与契约（`notification_routing.py` / `notification_noise.py` / `notification_capabilities.py` / `notification_contracts.py`）。

支持渠道（`src/notification_sender/`）：企业微信、飞书、Telegram、Discord、Slack、邮件，以及钉钉、PushPlus、Server 酱 3、ntfy、Gotify、Pushover、AstrBot、自定义 Webhook。

发送流程（`_send_notifications`，约 3223 行）：

1. 生成汇总报告。
2. `skip_push`（单股/合并模式）时仅记录诊断快照并返回。
3. `notifier.is_available()` 且可推送时：
   - 取可用渠道并按 `report` 路由过滤（`get_channels_for_route`）。
   - 先尝试交互式上下文回复 `send_to_context`；若命中「上下文回复模式」则跳过静态渠道。
   - 否则对每个渠道 `_send_channel_safely` 逐一发送，**单渠道异常被捕获并继续尝试其他渠道**（fail-open）。
   - 通过 `evaluate_noise_control` 做去重 / 冷却（dedup_key / cooldown_key）。
   - 每次发送经 `record_notification_run` 写入运行诊断，并刷新已保存报告的诊断快照。

原则：**单一通知渠道失败不拖垮主分析流程**（除非需求明确 fail-fast）；报告结构 / Prompt / 模板变更需同时校验上游输入与下游消费方兼容。

## 8. 稳定性与护栏要点（摘）

- **配置**：优先「不配置也可运行，配置后增强」；改 `.env` 语义 / CLI / 调度需评估本地、Docker、Actions、API、Web、Desktop 全链路。
- **数据源**：关注优先级、失败降级、字段标准化、缓存与超时；改 `data_provider/` 属高风险区。
- **兼容性**：改 API / Schema / 认证 / 报告载荷时优先追加字段、保留旧字段或提供兼容层。
- **诊断**：`src/services/run_diagnostics.py` 贯穿 LLM、历史保存、通知全链路记录，便于问题定位。
- **发布**：自动 tag 默认 opt-in（commit title 含 `#patch`/`#minor`/`#major` 才触发）。

---

_本文为工程速览，细粒度字段契约、配置项与部署细节以 `docs/full-guide.md` 及对应专题文档为准。_
