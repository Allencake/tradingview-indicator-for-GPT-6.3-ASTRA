# 贡献指南

感谢一起改进 GPT-6.3 Astra 指标。欢迎提交缺陷报告、新的数据包字段和智能体工作流。图表保持干净：新细节优先放进数据包，而不是堆在蜡烛上。

## 基本规则

1. **不重绘。** 信号、跟踪单、记录和数据包只在收盘后跑（`barstate.isconfirmed`）。更高周期取值用 `expr[1]`，并带 `lookahead = barmerge.lookahead_on`。
2. **数字都在包里。** 面板上模型会用到的东西，数据包里也要有。
3. **Schema 变更要显式。** 新增或改名字段时，同步更新 `docs/PACKET_SCHEMA.md`、`examples/sample_packet.json`；破坏性变更升级 schema 版本（`gpt-6.3-astra/v2`）。
4. **包要紧凑。** 示例数据包单行必须小于 4,096 字符。
5. **不下单。** 本项目只产出数据与分析。会下单、改单、撤单的 PR 不会合并。

## 流程

```bash
git clone https://github.com/Allencake/tradingview-indicator-for-GPT-6.3-ASTRA
cd tradingview-indicator-for-GPT-6.3-ASTRA
python3 -m unittest discover -s tests -v   # 只用标准库
```

开 PR 前：

- 把 `gpt-6.3-astra-indicator.pine` 贴进 TradingView Pine 编辑器，确认无报错。
- 跑上面的测试。CI 会在 Python 3.10 和 3.12 上跑。
- 说明图表和数据包分别改了什么。有截图更好。

## 风格

- Pine Script v6，4 空格缩进，输入分组沿用现有 `G_*`。
- 图上标签短而清楚。数据包枚举值用 `UPPER_SNAKE_CASE`。
- Python 示例只用标准库。
<!-- 信号与数据包逻辑保持在收盘后。 -->
