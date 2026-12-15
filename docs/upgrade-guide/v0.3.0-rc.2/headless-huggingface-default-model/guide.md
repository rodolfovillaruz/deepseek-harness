---
kind: upgrade-guide
description: "The headless profile runs on a Hugging Face model and needs `HF_TOKEN` instead of `DEEPSEEK_API_KEY`."
---

# Headless runs on DeepSeek V4.1 Flash 1214 through Hugging Face

English | [中文](guide.zh.md)

## Change

`dsh --profile headless` used the `deepseek-official` provider with model `deepseek-flash`, authenticated by `DEEPSEEK_API_KEY`. It now uses `deepseek-ai/DeepSeek-V4.1-Flash-1214` on the `huggingface` provider at `https://router.huggingface.co/v1`, authenticated by `HF_TOKEN`. Its `huggingface` provider lists only that model, and the model request carries no DeepSeek `web_search`. Web and Desktop profiles keep their defaults.

Affected: scripts, CI jobs, and SDK callers that run the headless profile with only `DEEPSEEK_API_KEY` set. Without `HF_TOKEN`, a run exits with `MISSING_CREDENTIAL` naming the `huggingface` route.

## Migration

1. Export `HF_TOKEN` with a Hugging Face access token that can call Inference Providers, or put it in `<invocation cwd>/.env` or `$DSH_HOME/.env`.
2. To keep the previous model instead, add this row to `$DSH_HOME/profiles/headless/cordis.patch.yml` or a `--patch` overlay:

   ```yaml
   - id: agent-default-model
     config:
       provider: deepseek-official
       model: deepseek-flash
   ```

3. Confirm with `dsh --profile headless "Reply with just: ok"`; it prints `ok`.
