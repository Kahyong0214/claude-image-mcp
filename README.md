# n8n Image MCP for Claude

在 Claude（手机 / 网页 / 电脑）里直接用 OpenAI 生图，每张图后显示 **token 用量、本次花费、累计花费、估算余额**。
Generate images with OpenAI from inside Claude, and see token usage, cost per image and an estimated balance after every generation.

默认用 low 画质，一张图通常几分美金（每次出图都会显示实际花费），OpenAI 最低充值 USD 5。适合主力用 Claude、偶尔生图（封面、配图）的人。

## 怎么装 / Setup

**最简单：** copy 这段，贴给你的 Claude 或 ChatGPT：

```
请打开这个 link 读完，然后一步一步带我装。一次只讲一步，等我做完才讲下一步。打不开就直接告诉我，不要自己编。
https://github.com/Kahyong0214/claude-image-mcp/blob/main/SETUP_WITH_AI.md
```

AI 讲它打不开？点进 [`SETUP_WITH_AI.md`](SETUP_WITH_AI.md)，整页 copy 贴给它。

**Easiest:** give [`SETUP_WITH_AI.md`](SETUP_WITH_AI.md) to your AI assistant and ask it to guide you.

你需要 / You need:
- 一个 N8N 账号：cloud 版有 14 天免费 trial，之后要月费（见 [n8n.io/plans](https://n8n.io/plans)）；自己装在 server 的 Community Edition 免费 / n8n cloud is paid after a 14-day trial; the self-hosted Community Edition is free
- OpenAI API key（至少充值 USD 5）
- Claude 账号：Free 也可以，但只能接 1 个 custom connector / Free plan works, limited to one custom connector

## 文件 / Files

| File | 用途 |
|---|---|
| `workflows/1-openai-image-core.json` | 出图 + 查花费 + 生成用量摘要 |
| `workflows/2-claude-mcp-image-gen.json` | MCP Server Trigger，给 Claude 连接 |
| `SETUP_WITH_AI.md` | 给 AI 看的逐步安装指南 |

## 注意 / Notes

- **MCP 链接等于密码**，别公开、别出现在截图或视频里。
- 导入之后**一定要换掉 MCP Server Trigger 的 Path**（安装指南第 4 步有教）。这个 repo 里的 Path 是公开的，不换的话别人可能用到你的 OpenAI 余额。
- 余额是估算值：OpenAI 没有查余额的接口，这里用"基准日余额 − 官方统计花费"算，官方统计可能有延迟。
- 模型名默认 `gpt-image-2.6-sunburst`，OpenAI 更新后在 Generate Image 节点里改。
- 不存储任何图片。

## License / 许可证

个人使用完全免费，欢迎拿去玩、改、分享。
想用在生意上（比如帮客户搭建、打包出售），欢迎找我聊授权 🙌

Free for personal use. Using it in a business (paid setups, reselling)? Just reach out for a commercial license. Details: [PolyForm Noncommercial 1.0.0](LICENSE).
