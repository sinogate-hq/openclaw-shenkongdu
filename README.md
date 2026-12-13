# @sinogate/openclaw-shenkongdu

**深空渡（Shenkongdu）** 官方 [OpenClaw](https://openclaw.ai) 多模态插件 — 一把 API Key 接入国产旗舰对话、生图与生视频模型，支持人民币支付宝 / 微信充值与合规开票。

> 海外团队（美元 Stripe 结算）请使用 [`@sinogate/openclaw-sinogate`](https://www.npmjs.com/package/@sinogate/openclaw-sinogate)。

## 内置能力

- **旗舰对话与深度思考（`registerProvider`）**：DeepSeek-V4.1-Flash（1M 上下文，全天官价 6 折叠加闲时半价）、DeepSeek-V4.1-Flash Economy、DeepSeek-V4-Pro、Qwen4-Max、Qwen3.8-Max、Qwen3.6-Flash、GLM-5.4、Kimi-K3.1-Pro、MiniMax-M3，并支持自动实时拉取 `/v1/models`。
- **原生生图（`registerImageGenerationProvider`）**：即梦 Seedream 5.5（`dola-seedream-5-5-261028`）、Seedream 5.0 Pro、Qwen-Image 3.0 Pro、Wan 2.7 Image Pro、Z-Image Turbo。
- **原生生视频（`registerVideoGenerationProvider`）**：即梦 Seedance 2.0 Fast（`dreamina-seedance-2-0-fast-260128`）、Seedance 2.0 Mini、通义万相 Wan 3.0 Video Prime / Wan 3.0 Video（支持文生视频与图生视频）。

## 快速安装

```bash
openclaw plugins install npm:@sinogate/openclaw-shenkongdu
```

前往 [shenkongdu.com/app/keys](https://shenkongdu.com/app/keys) 创建 API Key，并配置环境变量：

```bash
export SHENKONGDU_API_KEY="sk-sg-..."
```

或在 `openclaw.json` 中指定默认模型：

```json
{
  "models": {
    "providers": {
      "shenkongdu": {
        "apiKey": "sk-sg-..."
      }
    }
  },
  "agents": {
    "defaults": {
      "model": { "primary": "shenkongdu/deepseek-v4-1-flash-261017" },
      "imageGenerationModel": "shenkongdu/dola-seedream-5-5-261028",
      "videoGenerationModel": "shenkongdu/dreamina-seedance-2-0-fast-260128"
    }
  }
}
```

## 相关链接

- 官网：[https://shenkongdu.com](https://shenkongdu.com)
- OpenClaw 接入文档：[https://shenkongdu.com/docs/use-cases/openclaw](https://shenkongdu.com/docs/use-cases/openclaw)
- 获取 API Key：[https://shenkongdu.com/app/keys](https://shenkongdu.com/app/keys)
- 余额与充值：[https://shenkongdu.com/app/credits](https://shenkongdu.com/app/credits)

## License

MIT
