# R9S（r9s.ai）

[English](README.md) | 简体中文

R9S 是一个统一的 AI API Gateway：用一套 OpenAI 兼容接口连接多个模型/供应商，并提供治理、加速与合规能力。

## 你能用 R9S 做什么

- **One API for Everything**：通过一个安全 API 接入 OpenAI、Anthropic、Google、Qwen、DeepSeek 等（以实际支持列表为准）。
- **Governance & Compliance**：RBAC 权限控制、审计日志、企业合规治理与安全护栏。
- **Cost Control**：用量/预算管控、成本可观测、策略化限额与告警。
- **Acceleration**：语义缓存、全球边缘加速与路由优化，降低延迟与推理成本。

## 快速开始

### 1) 获取 API Key

- 前往官网获取 API Key：`https://r9s.ai`

### 2) 使用 OpenAI 兼容接口调用

将 `R9S_API_KEY` 设置为你的密钥，然后发起请求（示例为 Chat Completions）：

```bash
export R9S_API_KEY="YOUR_API_KEY"

curl https://api.routetokens.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${R9S_API_KEY}" \
  -d '{
    "model": "gpt-5.1",
    "messages": [
      { "role": "user", "content": "用一句话介绍 R9S 的价值" }
    ]
  }'
```

> 说明：`model`、路由策略与可用能力以实际控制台/文档为准。

## 文档与社区

- 文档：从官网入口进入（后续可补充更具体的链接）
- 反馈与支持：请使用 GitHub Issues（已提供模板）
- 社区：可在 `.github/ISSUE_TEMPLATE/config.yml` 配置 Discord/社群链接

## SDK

如果是 SDK 相关问题（Bug/使用咨询），请到对应 SDK 仓库反馈：

- Python SDK： https://github.com/r9s-ai/r9s-python

## 路线图

根据官网信息：Soft Launch 计划为 **Q1 2026**（以最新公告为准）。

## 免责声明

本仓库主要用于网关/产品反馈与讨论；如遇 SDK 的 Bug/使用问题，请到对应 SDK 仓库提交（例如 https://github.com/r9s-ai/r9s-python）。
