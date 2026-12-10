# AI Trader for MT4 · 看得见分析与订单状态的交易原型

[English](./README_en.md)

在同一界面查看 MT4 的连接、交易规则、持仓和 AI 分析日志。这套原型把行情读取、模型分析、风险校验和结果记录串在一起，适合研究 AI 怎样和现有交易终端协作。

仓库提供 Python 侧源码和编译好的 MT4 桥接 EA，也保留历史 Windows 发行包。

[项目背景](#项目背景) · [界面截图](#界面与操作演示) · [操作说明](#按界面和流程使用) · [快速开始](#快速开始) · [联系作者](#联系作者)

## 项目背景

直接把行情数据交给大模型并生成交易指令，存在几个明显问题：

- 模型可能缺少账户、持仓或市场状态
- 自然语言输出难以稳定映射为执行动作
- 风险规则可能在多轮分析中被忽略
- 订单状态、异常和历史决策缺少可追踪记录

本项目将交易相关能力拆分为结构化工具，并使用流程、状态管理和确定性校验控制执行边界。

## 适用人群

正在学习 MT4 自动化交易，想在模拟账户里观察行情、规则、风控和执行反馈怎样连在一起的交易者与开发者。

## 实际使用示例

在模拟账户观察一轮分析。先看程序拿到了哪些行情和仓位，再看规则允许什么操作，最后通过日志和订单列表核对实际结果。

## 界面与操作演示

<p align="center">
  <img src="./images/cover_software_main.png" alt="软件主界面" width="800"/>
  <br>
  <em>主界面：AI 代理配置、策略选择、账户状态与实时持仓集中展示。</em>
</p>

<p align="center">
  <img src="./images/cover_software_chart.png" alt="K 线图表查看器" width="800"/>
  <br>
  <em>内置 K 线图表查看器：支持查看 K 线、指标与形态，双击持仓即可快速打开。</em>
</p>

<p align="center">
  <img src="./images/cover_software_log_01.png" alt="AI 思考日志（一）" width="800"/>
  <br>
  <em>AI 思考日志：实时展示完整的决策链。</em>
</p>

<p align="center">
  <img src="./images/cover_software_log_02.png" alt="AI 思考日志（二）" width="800"/>
  <br>
  <em>AI 思考日志：工具调用与观察结果逐条可追踪。</em>
</p>

<p align="center">
  <img src="./images/cover_demo.png" alt="软件运行演示" width="800"/>
  <br>
  <em>整体运行演示。</em>
</p>

## 主要模块

- `src/bridge/`：MT4 通信与 AI 客户端边界
- `src/app/`：Agent、提示词、交易引擎与应用流程
- `src/tools/`：行情、组合、交易、新闻、形态与工作流工具
- `src/services/`：配置、日志、数据库与订单状态管理
- `src/gui/`：桌面界面与图表组件
- `config/`：模型、策略和日历配置
- `tests/test_integration_suite.py`：交易流程和异常场景的集成验证

主要技术：Python、PyQt5、异步任务、LLM API、SQLite/本地状态、MetaTrader 4 EA Bridge。

### Agent 工作流与规则系统

- AI 遵循类 ReAct（Reason + Act）模式，按 **`Prepare -> Scan -> Act -> Conclude`** 的标准流程循环，每一步都基于工具返回的结构化报告而非凭空推断。
- `prompts.py` 中定义了系统级指令集：单笔与组合风险上限、持仓数量限制、信号分级（A/B/C 与"无交易"区间）、不同形态的入场细则，以及分批止盈与移动止损的利润阶梯管理。
- 引入 **相对价差成本（Relative Spread Cost）** 概念，让 AI 按不同资产类别的价差百分比评估流动性，避开高交易成本品种。
- AI 的每一步思考（Thought）、工具调用（Tool Calls）和观察（Observation）都完整记录并展示在 GUI 中，便于逐条复盘。

### 工作流驱动的二级工具系统

- **高级工作流工具**（`src/tools/tool_flows.py`）：`execute_prepare_flow`、`execute_scan_flow`、`execute_trade_flow`、`execute_management_flow` 四大工作流将数十个原子操作封装为高级指令，既提高决策效率，也强制 AI 遵循标准流程。
- **原子工具层**（`src/tools/`）：30 余个精细工具，覆盖价格行为扫描（`scan_for_price_action`）、谐波/供需区扫描（`scan_for_structures`）、基于形态与 ATR 缓冲的动态止损计算（`calculate_stop_loss_from_pattern`）、按风险金额精确计算手数的 `calculate_lot_size`，以及开平仓、修改、部分平仓等完整交易指令封装；`search_jina_and_read` 允许 AI 在决策前主动检索相关新闻。

### MT4–Python 异步桥接

- Python 后端与 MT4 EA（`AI_Trader_for_MT4.mq4`）通过在 `MQL4/Files` 目录读写 `.txt` 文件通信，采用生产者–消费者模式实现异步解耦，避免了 DLL 调用的脆弱性。
- Python 端生成带唯一 ID 的命令文件，EA 轮询执行后写入对应响应文件；EA 持续输出账户、持仓、报价与新 K 线数据，Python 端实时监控。

### 数据库与状态管理

- `src/services/order_db_manager.py` 维护本地 SQLite 数据库，不仅是 MT4 订单的镜像，还承担状态增强职能。
- AI 订单的 `Comment` 遵循 `L=0;G=A;S=PIN;M=N;ID=xxxx` 格式（利润阶梯等级 / 交易评级 / 信号类型 / 管理状态 / 唯一 ID），数据库解析后作为结构化状态驱动仓位管理。
- 部分平仓时 MT4 会关闭原单并生成新单，系统将新单的 `extends` 字段指向原单并继承全部 AI 元数据，保证管理逻辑连续；新订单的利润阶梯价格（TP1–TP8）入库时预计算，加速后续决策。

### PyQt5 图形界面

- 基于 PyQt5 + qasync（PyQt 与 asyncio 结合）构建不卡顿的桌面界面，集中展示账户净值、持仓列表、AI 状态与思考日志。
- GUI 内可切换模型与策略档案、管理 API 密钥；集成 pyqtgraph，双击持仓即可调出对应品种的 K 线图。

## 按界面和流程使用

### 先确认桥接与配置

应用的连接区显示 MT4 数据目录和连接状态。API 和策略区分别设置模型与策略配置。先在模拟账户确认连接，再核对要分析的品种和策略参数。

### 读懂一次分析日志

日志里可以对照程序读到了哪些行情、仓位和风险上下文，策略允许哪些动作，以及当轮有没有发出执行请求。信号、执行请求和终端反馈分别核对，便于定位是哪一步没有发生。

### 从持仓回到图表

持仓表适合核对品种、方向、手数和目标。双击持仓可打开该仓位的图表视图，把日志里的判断放回当时的价格结构里看。以终端的订单状态作为实际成交依据。

## 快速开始

### 环境要求

- Windows（MetaTrader 4 主要为 Windows 平台）
- MetaTrader 4 终端
- Python 3.8+（开发者版）
- 至少一个受支持的 LLM API Key（OpenAI / DeepSeek / Moonshot）；Jina API Key 可选，用于新闻检索

### 方式一：直接运行（免 Python 环境）

1. 从 [Releases 页面](https://github.com/toki-plus/ai-trader-for-mt4/releases)下载最新 `AI-Trader-For-MT4.zip` 并解压。
2. 将解压目录中的 `MQL4/Experts/AI_Trader_for_MT4.mq4` 复制到 MT4 数据目录的 `MQL4/Experts/`，在 MT4 导航器中刷新 EA 列表并拖拽到图表上，勾选"允许 DLL 导入"与"允许实时自动交易"。
3. 复制 `.env.example` 为 `.env`，填入 API 密钥；**关键**：将 `MT4_DATA_PATH` 设置为 MT4 数据文件夹下 `MQL4/Files` 目录的绝对路径。
4. 双击 `AI-Trader-For-MT4.exe` 启动。

### 方式二：从源码运行（开发者）

```bash
git clone https://github.com/toki-plus/ai-trader-for-mt4.git
cd ai-trader-for-mt4
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
```

EA 安装与 `.env` 配置同方式一的第 2、3 步，然后：

```bash
python main.py
```

### 基本使用

1. 确认 MT4 终端运行中且 EA 已在图表上激活（图表右上角出现笑脸图标），启动 Python 主程序，GUI 左上角连接状态变为绿色 "Connected"。
2. 在 GUI 中选择 AI 模型与策略档案（如 `15-Minute` 对应日内节奏，`4-Hour` 对应波段节奏）。
3. 点击 **RUN** 开始周期性分析与决策；在 "Logs" 区域观察完整思考过程，在 "MT4 Open Positions" 区域同步查看持仓；点击 **STOP** 后 AI 完成当前循环即安全停止。

## 工作流程

```text
Market and account state
    -> Prepare workflow
    -> Read-only analysis
    -> Candidate trade plan
    -> Deterministic validation
    -> Controlled execution
    -> Position management
    -> Logs and review
```

## 设计目标

- 为模型提供结构化而非零散的交易上下文
- 将只读分析、候选计划和实际执行分开
- 使用确定性规则检查仓位、止损、订单状态和重复操作
- 保留分析、工具调用、信号与执行日志
- 支持策略配置和模型提供方切换（OpenAI / DeepSeek / Moonshot 等）

## 系统架构

```text
MetaTrader 4
    <-> File-based bridge / compiled EA
        <-> Python application
            -> Market data tools
            -> Portfolio and order tools
            -> Strategy and risk configuration
            -> LLM-assisted agent
            -> Signal and execution workflows
            -> Structured logs and local database
```

## 验证建议

- 先在模拟账户和单一品种上验证连接、只读查询和日志。
- 在启用任何执行功能前，验证仓位、止损、重复订单和异常恢复规则。
- 集成测试会访问交易流程，必须在隔离的测试环境中运行：

```bash
python tests/test_integration_suite.py
```

## 当前限制

- MT4 文件桥接存在轮询延迟，并依赖终端持续运行。
- 新闻和模型服务依赖外部 API 的可用性与配额。
- 模型输出不具备确定性，不能替代风险规则和人工监督。
- 项目尚未配置持续集成，测试应由使用者在受控环境中执行。

## ⚠️ 重要免责声明

本项目仅供技术学习和研究目的使用。自动化交易系统固有高风险，可能导致重大的财务损失。

> **强烈建议您仅在模拟账户（Demo Account）上运行此项目进行测试和验证。切勿在真实资金账户上使用。**

- 不保证收益或策略表现；回测、模拟和历史结果不代表未来表现。
- 使用者应理解代码、策略、经纪商和市场风险后再决定是否启用执行功能。
- 作者不对任何因使用此软件（或其任何部分）而直接或间接导致的财务损失或其他任何形式的损失负责。在真实账户上运行此软件的风险完全由您自行承担。

## 📂 更多项目

- [video-mover](https://github.com/toki-plus/video-mover) — 多平台内容分发自动化流水线：素材处理、文案生成、定时调度与多平台适配
- [ai-highlight-clip](https://github.com/toki-plus/ai-highlight-clip) — 长视频智能初筛：Whisper 转写 + LLM 评分 + 人工终审，分钟级定位高光片段
- [ai-ttv-workflow](https://github.com/toki-plus/ai-ttv-workflow) — 文案到短视频的桌面工作流，关键节点保留人工确认
- [ai-video-workflow](https://github.com/toki-plus/ai-video-workflow) — 多模型 AIGC 视频生成流水线：文生图、图生视频、文生音乐的异步编排
- [ai-mixed-cut](https://github.com/toki-plus/ai-mixed-cut) — 素材库结构化与脚本重组的视频再创作工作流
- [ai-trader-for-mt5](https://github.com/toki-plus/ai-trader-for-mt5) — 面向 MT5 的 AI 交易助手与 EA 工程化框架
- [auto-usps-tracker](https://github.com/toki-plus/auto-usps-tracker) — 跨境电商批量物流追踪与 Excel 报告自动化
- [AB-Video-Deduplicator](https://github.com/toki-plus/AB-Video-Deduplicator) — 基于高帧率抽帧混合的视频再创作实验工具
- [netease-downloader](https://github.com/toki-plus/netease-downloader) — 网易云音乐下载桌面应用：扫码登录、下载队列、ID3 元数据写入

## 金融与量化项目

如果你还想了解我做的 MT5 交易工具和市场研究，可以查看我在 [TokiQuantLab](https://github.com/TokiQuantLab) 发布的项目。

- [Toki Finance Daily · 财经日报](https://github.com/TokiQuantLab/toki-finance-daily) — 财经新闻、经济日历与市场数据，整理成日报长图和研究网页。
- [TokiQuantLab EA · MT5 交易助手](https://github.com/TokiQuantLab/toki-mt5-trading-assistant) — 在 MT5 图表上绘图、分批挂单和管理仓位，提供模拟账户体验版。

## 联系作者

如果你也对这个项目感兴趣，欢迎为它点亮一颗 Star。你的支持是我继续更新的动力。

如果你想进一步了解项目、有使用反馈，或希望探讨合作，欢迎扫描下方二维码联系我。

<p><a href="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/wechat-qr.png"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/wechat-qr.png" alt="TokiQuantLab 作者微信二维码，点击查看原图" width="220"></a></p>

[其他联系方式](https://github.com/TokiQuantLab)

## 许可证

详见仓库中的 [LICENSE](./LICENSE)。
