# 大萝卜 API：低价 AI API 中转站接入示例

> Daluobo API — OpenAI-compatible AI API relay. Check the live model catalog before choosing a model.

![大萝卜 Logo](https://daluobo.cc.cd/daluobo-logo.png)

大萝卜 API 是一个面向个人开发者、自动化脚本用户和小团队的 OpenAI 兼容 API 中转站。当前公开价格页展示 GPT、DeepSeek、GLM、Kimi 等模型及部分图像模型，并单独标注无审查模型。可用模型、倍率及余额以站内实时页面为准。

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
| OpenAI 兼容 | 提供 Python / Node.js OpenAI SDK 与 curl 示例；其他客户端需按其实际接口能力验证。 |
| 兑换码充值 | 在 Plati 购买 10 USD 兑换码，取得代码后回站内兑换；付款方式以结账页为准。俄区 Plati.me 是否支持该商品尚待核实。 |
| 用量透明 | 控制台可查看余额、令牌、调用日志和实时价格。 |

## 当前可用模型

公开价格页目前列出 `deepseek-v4.1-flash`、`deepseek-v4.1-flash-uncensored`、`gpt-6.2-astra`、`kimi-k3.1-pro` 等。模型会调整；调用前请以 [实时模型列表与价格](https://daluobo.cc.cd/pricing) 为准，勿把旧文档中出现过的模型名视为现货。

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

在站内充值/兑换弹窗点击购买按钮，前往 [Plati 10 USD 商品](https://plati.market/itm/dlb-api-balance-10-usd-instant-redemption-code/6489646)；取得兑换码后回到站内输入兑换。俄罗斯地区可能被平台引导至 Plati.me，该商品能否在 Plati.me 下单尚未核实，请先确认结账页可用性与最终价格。2026-12-07，站长反馈在俄罗斯境内付款、自动收码并兑换成功；实际支付方式未记录，Plati.me 供货准入状态仍未独立核实。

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

AI API, API 中转站, OpenAI API, OpenAI 兼容 API, 大模型 API, DeepSeek API, GPT API, GLM API, Kimi API, 无审查模型, uncensored LLM, Python OpenAI SDK, Node.js OpenAI SDK, 大萝卜 API
