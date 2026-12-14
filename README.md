# TradingView 指标 · 给 GPT-6.3 Astra 用

**免费 TradingView 指标：把每根 K 线打成 GPT-6.3 Astra 能读的数据。**

人看的是蜡烛图。GPT-6.3 Astra 看不见蜡烛，它只读文本。这个指标在每根 K 线收盘时，把行情打成一份干净的 JSON 数据包推过去。Astra 读包、给判断；最终下不下单，由你决定。

开源 · MIT · Pine Script v6 · 不重绘

![人看蜡烛。GPT-6.3 Astra 读的是这个。](docs/images/candle-to-json.png)

---

## 每根 K 线，Astra 会收到什么

每根收盘 K 一份 JSON（schema `gpt-6.3-astra/v1`），覆盖交易者会看的内容：

- **K 线解剖：** 实体、影线、振幅相对 ATR、收盘在区间里的位置、跳空、形态（吞没、锤头、十字星、内包等）
- **最近 5 根 K** 同样格式，让 Astra 读序列，不只读一根
- **行情状态：** `TREND_UP`、`TREND_DOWN`、`RANGE` 或 `HIGH_VOLATILITY`
- **趋势：** EMA 20/50/200 排列、200 均线斜率、更高周期偏向
- **动量与力度：** RSI、MACD 柱、ADX、DI+ / DI-
- **量能与波动：** 相对成交量、ATR、ATR 百分位
- **结构：** 摆动高低点、向上/向下突破
- **关键位：** 前一日高低点、VWAP
- **多空分数（0–100）** 以及各自五个因子
- **风险地图：** 入场、ATR 止损、1.5R / 3R 目标，以及当前跟踪单状态

完整字段：[docs/PACKET_SCHEMA.md](docs/PACKET_SCHEMA.md) · 示例：[examples/sample_packet.json](examples/sample_packet.json)

---

## 工作流程

```
 TradingView 图表                 GPT-6.3 Astra                     你
 ┌───────────────────┐  webhook   ┌──────────────────────────┐    ┌──────────────┐
 │  GPT-6.3 Astra    │ ─────────► │ 读 JSON 数据包           │ ─► │ 信号：       │
 │  指标在收盘时     │  每根收盘  │ 读 K 线序列             │    │ LONG / SHORT │
 │  打好数据包       │  推一份    │ 套用你的规则             │    │ WAIT / SKIP  │
 └───────────────────┘            └──────────────────────────┘    │ 入场、止损、  │
                                                                  │ 目标、原因   │
                                                                  └──────────────┘
```

1. 指标挂在你的 TradingView 图表上，每根收盘 K 算完全部字段。
2. 一条 TradingView 提醒，把数据包打到你的 webhook。
3. GPT-6.3 Astra 用 [agent/ASTRA_PROMPT.md](agent/ASTRA_PROMPT.md) 里的提示词读包，返回信号：方向、置信度、入场、止损、目标、仓位、失效条件，以及这笔为什么可能失败。

---

## 快速开始

### 第 1 步：把指标加到 TradingView（约 1 分钟）

1. 打开 [gpt-6.3-astra-indicator.pine](gpt-6.3-astra-indicator.pine)，全选复制。
2. 在 TradingView 图表底部打开 **Pine 编辑器**。
3. 先 `Ctrl + A`（Mac 用 Cmd + A）删掉默认代码，再粘贴。
4. 点 **保存**，再点 **添加到图表**。

你会看到 EMA 色带、关键位、摆动点与结构突破、▲ LONG / ▼ SHORT 分数标签、每笔设置的仓位框，以及右侧 **Astra 读盘面板**。

### 第 2 步：建一条提醒（约 1 分钟）

1. 打开提醒对话框（时钟图标，或 `Alt + A`）。
2. **条件：** `GPT-6.3 Astra Indicator` → `Any alert() function call`。
3. **通知：** 勾选 **Webhook URL**，填上第 3 步的地址。
4. 消息框不用改，指标自己写消息。
5. 点 **创建**。

一条提醒对应一张图（一个品种 + 一个周期）。要盯多张图，就各建一条。

> Webhook 提醒需要付费 TradingView 套餐，并打开两步验证。

### 第 3 步：接上 GPT-6.3 Astra

先启动接收端：

```bash
git clone https://github.com/Allencake/tradingview-indicator-for-GPT-6.3-ASTRA
cd tradingview-indicator-for-GPT-6.3-ASTRA

# 1. 收包（Python 3，不用额外装依赖）
python3 examples/webhook_receiver.py --port 8080 --token YOUR_SECRET

# 2. 另开一个终端，给它一个公网 HTTPS 地址
cloudflared tunnel --url http://localhost:8080
```

第 2 步用的 webhook 地址是：

```
https://<你的隧道地址>/webhook?token=YOUR_SECRET
```

每份包会写到 `packets/latest.json`、`packets/latest/<SYMBOL>_<TF>.json` 和 `packets/history.jsonl`。然后任选一种接法。

#### 方案 A：Codex + GPT-6.3 Astra（推荐）

仓库里有 [AGENTS.md](AGENTS.md)，Codex 会自动知道数据包在哪、用哪段提示词。在同一目录：

```bash
codex -m gpt-6.3-astra
```

然后问：

```
读 packets/latest.json，给这根 K 线出信号。
```

也可以问：

```
读 packets/latest/ 下每个文件，按设置质量给图表排序。

把 BTC 4h 和 1h 的包合起来看：4h 定方向，1h 定时机。

读 packets/history.jsonl 里 ETH 最近 50 行，说说这一段动量和结构怎么变的。
```

#### 方案 B：OpenAI API，全自动

[examples/astra_agent.py](examples/astra_agent.py) 会把每份新包发给 `gpt-6.3-astra`，带上提示词和严格输出 schema，并把回复存进 `signals/`。Python 3，不用额外装依赖。

```bash
export OPENAI_API_KEY=sk-...
python3 examples/astra_agent.py --watch --events-only
```

#### 方案 C：无代码（n8n / Make / Zapier）

1. 建一个 **Webhook** 触发器，把 URL 填进 TradingView 提醒。
2. 加一步 **OpenAI**，模型选 GPT-6.3 Astra。指令用 [agent/ASTRA_PROMPT.md](agent/ASTRA_PROMPT.md) 里的整块，输入用 webhook 正文。
3. 把回复推到 Telegram、Discord、Slack 或邮箱。

#### 方案 D：自己的机器人

把 webhook 指到你的服务器。正文是 schema 为 `gpt-6.3-astra/v1` 的纯 JSON。先检查 `schema` 字段，再直接用字段，或把整包交给 Astra 配提示词。

---

## 信号长什么样

提示词输出示例（[examples/sample_signal.json](examples/sample_signal.json)）：

```json
{
  "decision": "LONG",
  "confidence": 71,
  "entry": 104602.7,
  "stop": 103684.1,
  "target_1": 105980.6,
  "target_2": 107358.5,
  "candle_read": "Three steady higher closes, a bearish engulfing shakeout that held above the 103355.2 swing low, then a bullish engulfing candle that closed at 90% of its range and above the 104420.0 swing high.",
  "invalidation": "A 1h close back below 104420.0 (the broken swing high) or a touch of the 103684.1 stop",
  "why_this_could_fail": "Low volume breakouts often get retested. A close back under 104420.0 would turn this into a failed breakout."
}
```

示例文件只做说明，不是实盘行情，也不是真实成交。

---

## 图表上你会看到什么

| 元素 | 作用 |
|---|---|
| **Astra 读盘面板** | 信号卡：LONG / SHORT / WAIT、行情状态、分数、共振、当前跟踪单与实时 R、市场上下文 |
| **仓位框** | 红色风险框（入场到止损）+ 绿色收益框（入场到目标 2），虚线标目标 1，类似 TradingView 自带多空工具 |
| **价格标签** | 跟踪单右侧的 ENTRY / STOP / T1 / T2 |
| **设置标签** | ▲ LONG 81 / ▼ SHORT 77。悬停可看五个因子明细 |
| **EMA 色带** | EMA 20 与 50 的绿/红填充，以及高亮的 EMA 200 |
| **结构** | 已确认摆动高低点（圆点），价格突破时的 BOS 标记 |
| **关键位** | 前一日高低点（PDH / PDL）和 VWAP |
| **可选** | 按分数给蜡烛上色、按行情状态给背景着色 |

把 **面板模式** 调成 Compact，就只留信号、行情、分数和共振。所有数值也能在 TradingView **数据窗口**里看到。

---

## 分数怎么算

满分 100：五个因子，每个最多 20 分。

| 因子 | 做多侧拿分条件 |
|---|---|
| 趋势 | EMA 20 > 50 > 200，且收盘在 EMA 20 上方 |
| 动量 | RSI 高于 50（未超买）、MACD 柱为正且上行 |
| 力度 | DI+ 高于 DI-，且 ADX ≥ 20 |
| 量能 | 阳线且成交量高于均量 |
| 更高周期 | 4h 收盘在其 50 均线上方 |

做空分数镜像。**设置**在收盘后分数向上穿越 70、且行情状态不反向时触发。跟踪单还开着时，同方向重复信号会被忽略，一波行情只出一次。完整规则见 [docs/SPECIFICATION.md](docs/SPECIFICATION.md)。

---

## 参数

| 参数 | 默认 | 作用 |
|---|---|---|
| 设置分数阈值 | 70 | 越高，设置越少、越强 |
| 更高周期 | 240（4h） | 4h 图可用 D，日线可用 W |
| 高波动时拦截设置 | 开 | 波动尖峰时跳过设置 |
| 止损距离 | 1.5 × ATR | 调宽或调窄 |
| 目标 1 / 目标 2 | 1.5R / 3R | 盈亏比倍数 |
| 发送 JSON 包 | 每根收盘 | 也可只发设置与成交更新，或关闭 |
| 包内最近 K 线数 | 5 | 1 到 10 |
| 在图上预览数据包 | 关 | 在价格旁打印实时包，方便自查 |
| 面板模式 / 位置 / 字号 | 完整 / 右上 / 小 | 面板放哪、多大 |

---

## 常见问题

**会不会重绘？**
不会。设置、跟踪单和数据包都只在收盘后计算。更高周期和日线只用已经收盘的那根。摆动点在枢轴后 5 根才出现，之后不会移动。

**哪些市场、哪些周期？**
TradingView 上任意品种：加密、股票、外汇、期货。日内周期（5 分钟到 4 小时）更能吃到 VWAP 和前一日高低点。

**免费 TradingView 能用吗？**
可以。指标、面板和数据窗口都能用。要把包推给 Astra，需要 webhook 提醒，也就需要付费套餐。

**一天会来多少包？**
每张图每根收盘一根。1 小时图大概一天 24 份。把「发送 JSON 包」改成「设置与成交更新」，就只收关键包。

**会不会自动下单？**
不会。它只产出数据和信号。这个仓库里没有任何下单逻辑。

---

## 仓库结构

```
tradingview-indicator-for-GPT-6.3-ASTRA/
├── gpt-6.3-astra-indicator.pine   指标本体（Pine Script v6）
├── AGENTS.md                      Codex 会自动读的说明
├── agent/ASTRA_PROMPT.md          给 GPT-6.3 Astra 的系统提示词
├── agent/astra-signal.schema.json Astra 信号输出格式
├── docs/SPECIFICATION.md          每一步计算与规则
├── docs/PACKET_SCHEMA.md          JSON 包每个字段
├── examples/webhook_receiver.py   本地收包（Python 3，无额外依赖）
├── examples/astra_agent.py        把包发给 GPT-6.3 Astra（OpenAI API）
├── examples/sample_packet.json    示例数据包
├── examples/sample_signal.json    示例信号
└── LICENSE                        MIT
```

---

## 免责声明

本项目用于学习与研究，不是投资建议。指标按固定规则描述图表，不预测未来。任何 AI 模型的信号都可能出错。请先模拟盘，小仓位，不要用亏不起的钱。与 OpenAI、TradingView 无官方关联。

## 许可与来源

MIT。可以自由使用、分叉和二次开发。

本仓库是对公开项目 [tradingview-indicator-for-GPT-6.3-ASTRA](https://github.com/roan-maverick/tradingview-indicator-for-GPT-6.3-ASTRA) 的中文整理与说明本地化，保留原 MIT 版权声明；指标逻辑、数据包格式与测试保持一致。
<!-- 图表数据只供复盘。这里不会下单。 -->
