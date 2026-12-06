# 大萝卜 API：低价 AI API 中转站接入示例

> Daluobo API — low-cost OpenAI-compatible AI API relay (GPT / Claude / Gemini / DeepSeek / Grok).

![大萝卜 Logo](https://daluobo.cc.cd/daluobo-logo.png)

大萝卜 API 是一个面向个人开发者、自动化脚本用户和小团队的 OpenAI 兼容 API 中转站。覆盖 GPT / Claude / Gemini / Grok / DeepSeek / GLM / Qwen / Kimi 等模型，并提供单独标注的 DeepSeek 无审查模型。具体可用模型、倍率及余额以站内实时页面为准。

[Русская инструкция / Russian guide](README.ru.md)

链接：

- 官网：<https://daluobo.cc.cd>
- 注册：<https://daluobo.cc.cd/sign-up>
- 5 分钟接入：见本文下方示例
- 模型与实时价格：<https://daluobo.cc.cd/pricing>
- 购买 10 USD 兑换码（Plati；俄区购买资格仍待核实）：<https://plati.market/itm/dlb-api-balance-10-usd-instant-redemption-code/6489646>

API Base URL：

```text
https://api.daluobo.cc.cd/v1
```

## 核心卖点

| 卖点 | 说明 |
| --- | --- |
| 注册与试用 | 先注册、创建令牌；是否有赠送额度以当前站内显示为准。 |
| 低价调用 | 按量计费，适合日常开发、脚本自动化、小项目测试。 |
| OpenAI 兼容 | OpenAI SDK 只改 `base_url` / `baseURL`；兼容 Cherry Studio、Lobe Chat、Continue、Codex 等客户端。 |
| 兑换码充值 | 在 Plati 购买 10 USD 兑换码，取得代码后回站内兑换；付款方式以结账页为准。俄区 Plati.me 是否支持该商品尚待核实。 |
| 用量透明 | 控制台可查看余额、令牌、调用日志和实时价格。 |

## 当前可用模型（50+）

| 系列 | 模型 |
| --- | --- |
| GPT | `gpt-6.2-astra`, `gpt-6-astra`, `gpt-6.2-sol`, `gpt-6.1-sol`, `gpt-6-sol`, `gpt-5.6-sol`, `gpt-5.6-terra` |
| Grok | `grok-4.7`, `grok-4.6`, `grok-4.5` |
| Claude | `claude-opus-5-5`, `claude-opus-5`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-sonnet-5`, `claude-sonnet-4-6` |
| Gemini | `gemini-4-argon`, `gemini-nano-banana-2.1` |
| DeepSeek | `deepseek-v4-pro`, `deepseek-v4-flash`, `deepseek-v4.1-flash` |
| DeepSeek 无审查 | `deepseek-v4.1-flash-uncensored`, `deepseek-v4.1-flash-uncensored-fast` |
| GLM | `glm-5.3`, `glm-5.2`, `glm-5.3-flash` |
| Qwen | `qwen3.8-max`, `qwen3.8-flash` |
| Kimi | `kimi-k3.1-pro`, `kimi-k3` |
| 图像 | `gpt-image-2.6`, `gpt-image-2.5`, `gpt-image-2`, `grok-imagine-image-2.0` |

完整列表和实时价格以 <https://daluobo.cc.cd/pricing> 为准。

## 1. 创建 API Key

1. 注册并登录：<https://daluobo.cc.cd>
2. 进入控制台的令牌管理。
3. 创建一个新的 API Key。
4. 调用时使用：

```text
Authorization: Bearer sk-你的令牌
```

不要把 API Key 提交到公开仓库，也不要把登录密码当成 API Key。

## 2. curl 跑通 Chat

```bash
curl https://api.daluobo.cc.cd/v1/chat/completions \
  -H "Authorization: Bearer sk-你的令牌" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-v4.1-flash",
    "messages": [
      {"role": "user", "content": "hello"}
    ]
  }'
```

## 3. Python 示例

安装依赖：

```bash
pip install openai python-dotenv
```

复制 `.env.example` 为 `.env`，填入你的 API Key：

```text
DALUOBO_API_KEY=sk-你的令牌
DALUOBO_BASE_URL=https://api.daluobo.cc.cd/v1
```

运行：

```bash
python examples/python_chat.py
```

## 4. Node.js 示例

安装依赖：

```bash
npm install
```

运行：

```bash
npm run chat
```

## 常见问题

### Base URL 应该填什么？

填：

```text
https://api.daluobo.cc.cd/v1
```

不要填主站域名，也不要漏掉 `/v1`。

### 401 Invalid token 怎么办？

通常是 API Key 复制错、缺少 `sk-` 前缀、令牌被禁用，或者把登录密码当成 API Key。重新到控制台复制完整令牌。

### 余额不足怎么办？

在站内充值/兑换弹窗点击购买按钮，前往 [Plati 10 USD 商品](https://plati.market/itm/dlb-api-balance-10-usd-instant-redemption-code/6489646)；取得兑换码后回到站内输入兑换。俄罗斯地区可能被平台引导至 Plati.me，该商品能否在 Plati.me 下单尚未核实，请先确认结账页可用性与最终价格。真实付款、自动发码及兑换闭环尚未完成端到端验收。

### 模型不可用或报错怎么办？

先查看模型价格页和站内公告，再用 `gpt-6.2-astra` 或 `deepseek-v4.1-flash-uncensored` 做最小请求测试。

### 适合生产唯一依赖吗？

大萝卜当前主打低价、小额充值、开发者日常使用和小团队接入。不承诺无限稳定，不承诺无限额度，不宣传绕过限制。重要业务建议保留备用方案。

## 相关链接

- 官网：<https://daluobo.cc.cd>
- 注册：<https://daluobo.cc.cd/sign-up>
- 5 分钟接入：见本文下方示例
- 模型价格：<https://daluobo.cc.cd/pricing>
- 控制台：<https://daluobo.cc.cd/console>
- GitHub 主仓库：<https://github.com/ElilmA/daluobo>

## 关键词

AI API, API 中转站, OpenAI API, OpenAI 兼容 API, 大模型 API, DeepSeek API, Claude API, Gemini API, Grok API, 无审查模型, uncensored LLM, Python OpenAI SDK, Node.js OpenAI SDK, 大萝卜 API
