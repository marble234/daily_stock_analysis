# Smoke Report — 静态分析

> 生成方式：仅静态分析。未安装依赖、未联网、未执行 pytest。
> 环境：Python 3.9.19，分支 `marble/test-smoke`。

## 1. 编译检查（`python -m py_compile`）

对 `main.py` 及 `src/`、`data_provider/`、`api/` 下全部 `.py` 文件执行编译。

| 目标 | .py 文件数 | 结果 |
| --- | --- | --- |
| `main.py` | 1 | ✅ 通过 |
| `src/` | 184 | ✅ 通过 |
| `data_provider/` | 18 | ✅ 通过 |
| `api/` | 38 | ✅ 通过 |
| **合计** | **241** | **✅ 无编译错误** |

**结论：0 个编译错误。** 使用 `python -m compileall -q` 递归编译，退出码均为 0，无 `SyntaxError`。

> 说明：`py_compile` 只做语法/字节码编译，不解析 import 依赖，因此缺失的第三方依赖不会在此暴露。

## 2. 测试清单（`tests/`）

### 目录结构

```
tests/
├── __init__.py
├── conftest.py
├── litellm_stub.py
├── longbridge_live_smoke.py          # 非 test_ 前缀，需手动运行的 live smoke
├── tw_institutional_live_smoke.py    # 同上
├── agent/
│   └── test_disagreement.py
└── fixtures/
    └── notification_reports/
        ├── aggregate_report.md
        ├── market_review_report.md
        └── single_stock_report.md
```

- 子目录：`tests/agent/`（1 个测试文件）、`tests/fixtures/notification_reports/`（仅 markdown 夹具，无测试）。

### 统计

| 指标 | 数量 | 统计方式 |
| --- | --- | --- |
| `test_*.py` 测试文件 | **227** | `find tests -name 'test_*.py'` |
| `*_test.py` 测试文件 | 0 | `find tests -name '*_test.py'` |
| `test_` 函数（含 async） | **4192** | `grep -rEc '^\s*(async\s+)?def test_'` 求和 |
| 非测试辅助 `.py` | 4 | `conftest.py`、`litellm_stub.py`、2 个 `*_live_smoke.py` |

- 两个 `*_live_smoke.py` 不以 `test_` 开头，pytest 默认不收集，属于需手动触发的联网 smoke 脚本。

## 3. 本地跑 CI gate 所需步骤

CI 定义在 `.github/workflows/ci.yml`，`backend-gate` job 逐段调用 `scripts/ci_gate.sh`。本地复现 backend-gate 的完整步骤如下：

### 前置准备

```bash
python -m pip install --upgrade pip
pip install -r .github/requirements-ci.txt   # CI 用的是精简依赖清单
pip install flake8 pytest                     # 若 requirements-ci.txt 未含
```

> CI 使用 Python **3.11**（本地当前为 3.9.19，存在版本差异，需留意语法/行为差异）。

### 完整 gate（一条命令）

```bash
./scripts/ci_gate.sh          # 等价于 all，依次跑下面 4 个阶段
```

### 分阶段（对应 CI 的 4 个 step）

| 阶段 | 命令 | 内容 |
| --- | --- | --- |
| 1. syntax | `./scripts/ci_gate.sh syntax` | `py_compile` 关键后端文件 + `data_provider/*.py` |
| 2. flake8 | `./scripts/ci_gate.sh flake8` | `flake8 . --select=E9,F63,F7,F82`（仅致命错误：语法、f-string、比较、未定义名） |
| 3. deterministic | `./scripts/ci_gate.sh deterministic` | `./scripts/test.sh code` + `./scripts/test.sh yfinance`（代码识别与 yfinance 代码转换的离线断言） |
| 4. offline-tests | `./scripts/ci_gate.sh offline-tests` | `python -m pytest -m "not network"`（离线测试全集，排除 `network` 标记） |

### CI 其余 job（backend-gate 之外）

- **`ai-governance`**（阻断）：`python scripts/check_ai_assets.py` —— 校验 `AGENTS.md`/`CLAUDE.md`/`.github` 指令/`.claude/skills` 关系。
- **`docker-build`**（阻断）：构建 `docker/Dockerfile` 并 smoke 导入 config/storage/notification/data_provider/analyzer/bot/api 等模块。
- **`web-gate`**（前端改动时触发）：`apps/dsa-web` 下 `npm ci && npm run lint && npm run build`。

### 本地复现要点 / 缺口

- `deterministic` 依赖 `scripts/test.sh`（`code`、`yfinance` 子命令，见 `scripts/test.sh:167`、`:208`），其中 yfinance 转换测试需要 `yfinance` 已安装，否则会告警并可能失败。
- `offline-tests` 需要 `requirements-ci.txt` 中全部依赖就绪，本次未安装依赖故未运行。
- Python 版本差异（本地 3.9 vs CI 3.11）可能导致本地结果与 CI 不完全一致。
- `docker-build`、`web-gate` 未在本次静态分析范围内验证。

---

## 交付说明

- **改了什么**：新增 `SMOKE_REPORT.md`（只读分析产物，无代码改动）。
- **为什么**：按要求产出静态冒烟报告。
- **验证情况**：`py_compile`/`compileall` 全绿（241 个文件，0 错误）；测试清单与 CI 步骤基于文件内容统计与阅读得出。
- **未验证项**：未安装依赖、未联网、未执行 pytest / flake8 / docker / web 构建。
- **风险点**：`py_compile` 不覆盖 import 层错误；本地 Python 3.9 与 CI 3.11 有版本差异。
- **回滚方式**：删除 `SMOKE_REPORT.md`。
