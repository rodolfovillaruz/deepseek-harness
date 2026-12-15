---
kind: upgrade-guide
description: "headless profile 改用 Hugging Face 模型，需要 `HF_TOKEN` 而不是 `DEEPSEEK_API_KEY`。"
---

# Headless 通过 Hugging Face 运行 DeepSeek V4.1 Flash 1214

[English](guide.md) | 中文

## 变更

`dsh --profile headless` 原先使用 `deepseek-official` 提供商的 `deepseek-flash` 模型，以 `DEEPSEEK_API_KEY` 认证。现在它使用 `https://router.huggingface.co/v1` 上 `huggingface` 提供商的 `deepseek-ai/DeepSeek-V4.1-Flash-1214`，以 `HF_TOKEN` 认证。它的 `huggingface` 提供商只列出这一个模型，模型请求不包含 DeepSeek `web_search`。Web 和 Desktop profile 保留原有默认值。

受影响：只设置了 `DEEPSEEK_API_KEY` 就运行 headless profile 的脚本、CI 作业和 SDK 调用方。缺少 `HF_TOKEN` 时，运行以 `MISSING_CREDENTIAL` 退出并指明 `huggingface` 路由。

## 迁移

1. 导出 `HF_TOKEN`，值为可以调用 Inference Providers 的 Hugging Face 访问令牌，或将其写入 `<运行命令的目录>/.env` 或 `$DSH_HOME/.env`。
2. 若要保留原模型，请把以下行加入 `$DSH_HOME/profiles/headless/cordis.patch.yml` 或 `--patch` 覆盖文件：

   ```yaml
   - id: agent-default-model
     config:
       provider: deepseek-official
       model: deepseek-flash
   ```

3. 运行 `dsh --profile headless "Reply with just: ok"` 确认；它输出 `ok`。
