# R9S (r9s.ai)

English | [简体中文](README.zh-CN.md)

R9S is a unified AI API gateway: connect to multiple model providers through a single OpenAI-compatible API, with governance, acceleration, and compliance built in.

## What you can do with R9S

- **One API for Everything**: Access OpenAI, Anthropic, Google, Qwen, DeepSeek, and more (subject to the current supported list).
- **Governance & Compliance**: RBAC, audit logs, enterprise compliance workflows, and security guardrails.
- **Cost Control**: Usage/budget controls, cost observability, policy-based limits, and alerts.
- **Acceleration**: Semantic caching, global edge acceleration, and routing optimization to reduce latency and inference cost.

## Quick start

### 1) Get an API key

- Get your API key at `https://r9s.ai`

### 2) Call the OpenAI-compatible API

Set `R9S_API_KEY`, then send a request (example: Chat Completions):

```bash
export R9S_API_KEY="YOUR_API_KEY"

curl https://api.routetokens.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${R9S_API_KEY}" \
  -d '{
    "model": "gpt-5.1",
    "messages": [
      { "role": "user", "content": "Summarize the value of R9S in one sentence." }
    ]
  }'
```

> Note: `model`, routing options, and capabilities depend on your console configuration and the latest docs.

## Docs & community

- Docs: available via the website (link will be updated as docs evolve)
- Support & feedback: please use GitHub Issues (templates included)
- Community: configure Discord/community links in `.github/ISSUE_TEMPLATE/config.yml`

## SDKs

For SDK-specific issues, please report them in the corresponding SDK repository:

- Python SDK: https://github.com/r9s-ai/r9s-python

## Roadmap

Per the website: Soft Launch is planned for **Q1 2026** (subject to change).

## Disclaimer

This repository focuses on the gateway/product and general feedback. For SDK bugs/questions, please use the relevant SDK repo (e.g. https://github.com/r9s-ai/r9s-python).
