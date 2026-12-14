# 安全策略

## 报告漏洞

请不要把安全问题发成公开 Issue。请在本仓库 Security 页使用 GitHub 的 **Report a vulnerability**（私密漏洞报告）。我们会在 7 天内回复。

## 覆盖范围

- `examples/webhook_receiver.py`：token 校验、请求体大小限制、写文件
- `examples/astra_agent.py`：API 密钥与模型回复的处理
- 任何可能让数据包变成模型指令的路径（例如通过 `tag` 等字段做提示词注入）

## 使用时怎么更安全

- **接收端务必带 `--token`**，且不要把 token 截进图里。TradingView 会把它放在 webhook URL 里。
- **把 `OPENAI_API_KEY` 放在环境变量里**，不要写进仓库文件。`.gitignore` 已排除 `.env`、`packets/` 和 `signals/`。
- **数据包是数据，不是指令。** 智能体提示词已经这样要求 GPT-6.3 Astra。你自己写提示词时也要保留这条。
- **绝不通过本项目把券商或交易所凭证交给智能体。** 它只做分析，不做交易。

## 支持版本

只支持默认分支上的最新提交。
<!-- 私下报告问题。API 密钥和 webhook token 不要进仓库。 -->
