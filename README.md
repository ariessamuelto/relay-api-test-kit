# 中转 API 测试套件

一份用于审计 LLM 中转 / 代理 API 的可执行清单：上下文截断、模型替换、隐藏 System Prompt、工具调用兼容性、计费与并发。

**在线版**：https://ariessamuelto.github.io/relay-api-test-kit/

黑心中转可以在后台加一句系统提示词糊弄「你是什么模型」的提问，所以这套测试不依赖模型自述，而是用**可复现的行为、元数据、用量和并发结果**来判断。

## 文件

- [relay-api-test.md](./relay-api-test.md)：Markdown 源文件，适合编辑、进 Git、贴到 Notion / GitHub。
- [relay-api-test.html](./relay-api-test.html)：单页执行版，带表格、颜色判定和命令复制按钮；也可以直接打开在线版。
- `index.html`：GitHub Pages 入口，自动跳转到 `relay-api-test.html`。
- [README.md](./README.md)：本文件。

## 快速开始

1. 打开 `relay-api-test.md` 或 `relay-api-test.html`。
2. 把开头的 `BASE` / `KEY` / `MODEL` 换成你的中转地址、独立测试 Key 和目标模型。
3. 按 P0 顺序跑；出现「直接拉黑」项就停。
4. P0 通过后再跑 P1。

```
P0：1.1 → 1.2 → 2.1 → 2.2 → 3.1 → 4.1 → 4.4 → 4.7
P1：1.3 → 1.4 → 2.3 → 2.4 → 2.5 → 3.2 → 3.3 → 4.2 → 4.3 → 4.5 → 4.6
```

## 覆盖范围

| 模块 | 测什么 |
|---|---|
| 协议与元数据 | 假模型名、非法参数、`model` / `id` / `system_fingerprint`、推理字段 |
| 上下文与账单 | 超限报错、1×/2× 线性增长、分家族 tokenizer、大海捞针、失败请求计费 |
| System 与多模态 | System 透传、注入冲突、OCR Canary |
| 工具与并发 | 并行 tool calls、多轮 `tool_use_id`、流式 arguments、`max_tokens`、`stop`、`temperature=0`、20 并发 |

## 关键判据

- **不要用模型自述判断模型身份**：它会记错版本，也会被系统提示词糊弄。
- **上下文截断看线性增长**：同一类随机文本 1× 和 2×，`input_tokens` 应近似翻倍；不翻倍才是硬证据。
- **OpenAI / Gemini 不返回推理原文是正常的**：不能据此判「吞内容」；只有 Anthropic 原生 thinking 被吞（无 `thinking` / `redacted_thinking` block，但 `output_tokens` 远高于可见回复）才算高危。
- **个别元数据缺失只记「可疑」**：聚合器重写 `id`、转换层丢 `system_fingerprint` 很常见，不能单独定罪。
- **没有官方基线，只能写「无法验证」**：不要用「实锤」描述未对照官方端点的结果。

## 安全与合规

- 全程使用假数据；不要发送真实内网地址、客户名、密钥、公司代码或个人敏感数据。
- 使用独立测试 Key，测完立即吊销。
- 默认中转会记录请求日志；不要通过第三方中转发送任何机密。
- 多数中转违反上游 ToS，封停或跑路与技术质量无关；请小额月付、保留备用渠道。
- 本仓库只提供测试方法，不推荐、不背书任何具体中转服务。

## 免责声明

本项目仅用于技术评估与安全研究。使用前请确认你遵守目标服务商的服务条款和当地法律法规。因使用本清单产生的任何后果，由使用者自行承担。
