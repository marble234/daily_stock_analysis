# 依赖审计报告 (DEPS_AUDIT.md)

> 审计范围：`requirements.txt`、`pyproject.toml`、`setup.cfg`
> 审计日期：2026-07-12
>
> 说明：运行时依赖全部声明在 `requirements.txt`。`pyproject.toml` 与 `setup.cfg` 只包含开发/静态检查工具的配置（black、isort、bandit、flake8、pytest），未声明安装依赖版本，因此这些工具在下表“开发工具”一节按“配置存在但未在 requirements 中固定版本”标注。

---

## 1. 按用途分组

### 1.1 核心 / 基础设施

| 包 | 版本约束 | 用途 |
| --- | --- | --- |
| `python-dotenv` | `>=1.0.0` | 环境变量配置加载 |
| `tenacity` | `>=8.2.0` | 重试与指数退避 |
| `sqlalchemy` | `>=2.0.0` | ORM / 数据库访问（SQLite 内置，无需额外包） |
| `schedule` | `>=1.2.0` | 定时任务调度 |

### 1.2 LLM / AI 分析

| 包 | 版本约束 | 用途 | 备注 |
| --- | --- | --- | --- |
| `litellm` | `>=1.80.10,!=1.82.7,!=1.82.8,<2.0.0` | 统一 LLM 客户端（Gemini/Anthropic/OpenAI/DeepSeek 等） | 主入口 |
| `openai` | `>=1.0.0` | OpenAI SDK（litellm 传递依赖，显式保留） | 见 §2 直连风险 |
| `tiktoken` | `>=0.8.0,<0.12.0` | BPE 分词器，统计 token 数 | 见 §2，首次运行会下载编码文件 |
| `PyYAML` | `>=6.0` | 解析 `LITELLM_CONFIG` 的 YAML 配置 | |
| `json-repair` | `>=0.55.1` | 修复 LLM 返回的非法 JSON | |
| `orjson` | `>=3.10,<4` | litellm 运行时 JSON 依赖，桌面构建显式打包 | |

### 1.3 行情 / 数据源

按 fallback 优先级排序（代码注释中标注）：

| 包 | 版本约束 | 优先级 | 用途 | 备注 |
| --- | --- | --- | --- | --- |
| `efinance` | `>=0.5.5` | P0 | 东方财富数据源 | 国内直连友好 |
| `akshare` | `>=1.12.0` | P1 | 东方财富爬虫数据源 | 国内直连友好 |
| `tushare` | `>=1.4.0` | P2 | Tushare Pro API | 国内服务，需 token |
| `pytdx` | `>=1.72` | P2 | 通达信行情服务器 | 国内直连友好 |
| `baostock` | `>=0.8.0` | P3 | Baostock 数据 | 国内服务 |
| `yfinance` | `>=0.2.0` | P4 | Yahoo Finance（fallback） | **见 §2 直连风险** |
| `longbridge` | `==0.2.74`(Linux/py<3.12) / `>=4.0.5,<5`(其他) | P5 | 长桥 OpenAPI SDK | 港美股，港区服务 |
| `tickflow` | `>=0.1.24` | — | TickFlow 官方 SDK（klines/批量报价/universe） | |
| `alphasift` | git 固定 commit | 可选 | 内置可选选股引擎 AlphaSift | **见 §3，git 直连 GitHub** |
| `exchange-calendars` | `>=4.13.0` | — | 交易日历（4.5.x 与 pandas 3 不兼容） | |
| `pandas` | `>=2.0.0` | — | 数据分析 | |
| `numpy` | `>=1.24.0` | — | 数值计算 | |
| `openpyxl` | `>=3.1.0` | — | 导入 Excel（.xlsx）解析 | |
| `pypinyin` | `>=0.50.0` | — | 名称→代码（拼音匹配） | |

### 1.4 新闻 / 内容抽取

| 包 | 版本约束 | 用途 | 备注 |
| --- | --- | --- | --- |
| `tavily-python` | `>=0.3.0` | Tavily 搜索 API | **见 §2，境外服务** |
| `google-search-results` | `>=2.4.0` | SerpAPI（谷歌搜索结果） | **见 §2，谷歌系直连** |
| `newspaper3k` | `>=0.2.8` | 文章正文抽取 | 抓取境外站点时受网络影响 |
| `lxml_html_clean` | 无约束 | 修复新版 lxml 的 `lxml.html.clean` ImportError | |

### 1.5 通知 / 机器人

| 包 | 版本约束 | 用途 | 备注 |
| --- | --- | --- | --- |
| `lark-oapi` | `>=1.0.0` | 飞书 API | 国内直连友好 |
| `dingtalk-stream` | `>=0.24.3` | 钉钉 Stream SDK | 国内直连友好 |
| `discord.py` | `>=2.0.0` | Discord 机器人 | **见 §2，Discord 境内被屏蔽** |
| `PyNaCl` | `>=1.5.0` | Discord Interaction/Webhook Ed25519 签名验证 | 随 Discord 使用 |

### 1.6 Web 服务 / 渲染

| 包 | 版本约束 | 用途 | 备注 |
| --- | --- | --- | --- |
| `fastapi` | `>=0.109.0` | Web 框架 | |
| `uvicorn[standard]` | `>=0.27.0` | ASGI 服务器 | |
| `python-multipart` | `>=0.0.6` | FastAPI 文件/表单上传支持 | |
| `jinja2` | `>=3.1.0` | 报告模板渲染引擎 | |
| `markdown2` | `>=2.4.0` | Markdown → HTML | |
| `imgkit` | `>=1.2.0` | Markdown → 图片 | 依赖系统 `wkhtmltopdf` |

### 1.7 网络 / HTTP

| 包 | 版本约束 | 用途 | 备注 |
| --- | --- | --- | --- |
| `requests` | `>=2.31.0` | 同步 HTTP 请求 | 见 §3 与 httpx 功能重叠 |
| `httpx[socks]` | 无约束 | HTTP 客户端，支持 SOCKS 代理（OpenAI 可选依赖） | 见 §3 |
| `fake-useragent` | `>=1.4.0` | 随机 User-Agent | 见 §2，部分版本会拉取远端 UA 数据 |

### 1.8 开发工具（仅配置，未在 requirements 固定版本）

| 工具 | 配置位置 | 用途 |
| --- | --- | --- |
| `black` | `pyproject.toml [tool.black]` | 代码格式化（line-length 120，py310–312） |
| `isort` | `pyproject.toml [tool.isort]` / `setup.cfg [isort]` | import 排序（profile=black） |
| `bandit` | `pyproject.toml [tool.bandit]` | 安全静态扫描（跳过 B101） |
| `flake8` | `setup.cfg [flake8]` | 代码风格检查（忽略 E501/W503/E203/E402） |
| `pytest` | `setup.cfg [tool:pytest]` | 测试（markers: unit/integration/network） |

> 提示：`AGENTS.md` 的验证命令建议 `pip install flake8 pytest`，说明这些工具按需临时安装，未固定在 `requirements.txt`，与配置文件现状一致。

---

## 2. 可能被中国网络屏蔽 / 不稳定的包及国内替代建议

> 风险分级：🔴 高（境内基本无法直连/被屏蔽） / 🟡 中（不稳定、需代理或首次下载受影响）

| 包 | 风险 | 说明 | 国内替代 / 缓解建议 |
| --- | --- | --- | --- |
| `yfinance` | 🔴 | 直连 Yahoo Finance（query*.finance.yahoo.com），境内极不稳定，常被限流/屏蔽 | 已作为 **P4 fallback**，港美股优先走 `longbridge`/`tushare`（美股）/`tickflow`；建议通过 `HTTP(S)_PROXY` 访问，或在部署文档中标注需代理 |
| `google-search-results` (SerpAPI) | 🔴 | SerpAPI 抓取谷歌结果，谷歌系境内被屏蔽（SerpAPI 服务端在境外） | 优先使用 `tavily-python`；国内可接入 **博查（Bocha）**、**智谱搜索**、**Bing/必应 API**、或直接用聚合搜索 MCP；将 SerpAPI 设为可选降级 |
| `openai` | 🔴 | 直连 `api.openai.com` 境内被屏蔽 | 已通过 `litellm` 统一封装，建议默认配置 **DeepSeek、通义千问（DashScope）、智谱 GLM、Moonshot(Kimi)、火山方舟** 等国内 endpoint；OpenAI 走代理或 API 网关 |
| `tiktoken` | 🟡 | 首次使用会从 OpenAI 的 blob 存储下载 BPE 编码文件，境内可能超时 | 设置 `TIKTOKEN_CACHE_DIR` 预置缓存，或在镜像构建时预下载编码文件；离线打包（桌面/Docker）时随包分发 |
| `discord.py` | 🔴 | Discord 境内被屏蔽 | 属境外机器人渠道，境内部署可禁用该通知渠道；国内优先 `lark-oapi`（飞书）/`dingtalk-stream`（钉钉）；单渠道失败不应影响主流程（符合 §7 护栏） |
| `tavily-python` | 🟡 | Tavily 为境外搜索服务（api.tavily.com），境内需良好出海网络 | 作为新闻检索之一保留；国内环境建议同时配置国内搜索源（见上）以便降级 |
| `newspaper3k` | 🟡 | 抓取境外新闻站点时受网络与反爬影响；库本身较久未维护 | 抓取境内源相对稳定；可考虑迁移到维护更活跃的 `trafilatura`（不强制，属改进项，非当前任务范围） |
| `fake-useragent` | 🟡 | 某些版本会从远端拉取 UA 数据库，境内可能失败/退化 | 保证使用带本地内置数据的版本（`>=1.4.0` 已内置），避免运行期联网拉取；如仍联网可固定为纯本地方案 |
| `longbridge` | 🟡 | 长桥 OpenAPI 服务器在港区，境内直连一般可用但偶有波动；Linux wheel 对 glibc 版本敏感（注释已说明 manylinux_2_39 vs bookworm glibc 2.36） | 保持现有平台分支约束；关注港区网络与 wheel 兼容性 |
| `alphasift` (git) | 🟡 | 通过 `git+https://github.com/...` 直连 GitHub，境内 clone 可能失败/超时 | 见 §3；建议镜像/私有源缓存或改为可选安装，避免拖垮整体安装 |

> 结论：行情主链路（efinance/akshare/tushare/pytdx/baostock）以国内数据源为主，直连风险主要集中在 **LLM（openai）**、**搜索（google-search-results、tavily）**、**境外行情 fallback（yfinance）** 和 **境外通知（discord.py）**。这些多已处于 fallback/可选位置，符合“单一数据源/单一渠道失败不拖垮主流程”的稳定性护栏。

---

## 3. 重复 / 重叠功能的库

| 类别 | 涉及包 | 重叠情况 | 建议 |
| --- | --- | --- | --- |
| **HTTP 客户端** | `requests`（同步）、`httpx[socks]`（同步/异步+SOCKS）、`aiohttp`（`discord.py` 传递依赖） | 存在两套显式 HTTP 客户端。`requests` 用于常规同步请求；`httpx` 主要作为 OpenAI/代理路径的依赖 | 两者定位有别（httpx 提供 SOCKS/异步/OpenAI 兼容），短期保留合理；若后续统一，可评估以 `httpx` 收敛同步请求，减少一套依赖。**属改进项，非当前审计任务的必改点** |
| **JSON 处理** | `orjson`（高性能序列化，litellm 依赖）、`json-repair`（修复非法 JSON）、标准库 `json` | 功能不重复：`orjson` 负责性能序列化，`json-repair` 负责修复 LLM 脏输出，`PyYAML` 负责 YAML | 无需处理，职责清晰 |
| **Markdown / 渲染** | `markdown2`（MD→HTML）、`imgkit`（MD/HTML→图片）、`jinja2`（模板渲染） | 功能不重复：分别负责转 HTML、转图片、模板渲染 | 无需处理 |
| **行情数据源** | efinance / akshare / tushare / pytdx / baostock / yfinance / longbridge / tickflow | “重复功能”但**属于有意设计的 fallback 链**（代码按 P0–P5 排优先级），非冗余 | 保留，符合数据源降级策略 |
| **XML/HTML 解析** | `lxml`（`newspaper3k`/`lxml_html_clean` 传递依赖）、`lxml_html_clean` | `lxml_html_clean` 是为修复新版 lxml 拆分出 `lxml.html.clean` 的兼容补丁，非独立解析器 | 保留，属兼容性修复 |

> 明确的功能重叠仅 **HTTP 客户端（requests vs httpx，另有 aiohttp 经 discord.py 传入）** 一处，其余为职责不同或有意的 fallback 设计。

---

## 附：观察与后续建议（非本次改动项）

- 直连风险包（openai / yfinance / google-search-results / tavily / discord.py）均已处于可选或 fallback 位置，建议在部署文档中显式标注“境内环境需代理或改用国内替代”的开关说明（若尚未覆盖）。
- `tiktoken` 与 `alphasift`（git 安装）在境内 CI/镜像构建阶段的下载失败风险最高，建议在构建缓存或私有源层面预置。
- `httpx` 无版本下限约束、`lxml_html_clean` 与 `httpx[socks]` 均无版本约束，长期可考虑补最小版本以增强可复现性（属改进项）。

> 本报告仅为审计说明，未修改任何依赖文件或其他仓库文件。
