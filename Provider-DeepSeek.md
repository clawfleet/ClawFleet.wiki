# DeepSeek

Use DeepSeek's models to power your OpenClaw instances.

## Overview

| Detail | Value |
|--------|-------|
| Provider name in ClawFleet | `deepseek` |
| Preset models | `deepseek-v4-pro` (default), `deepseek-v4-flash`, `deepseek-chat`, `deepseek-reasoner` |
| API docs | [platform.deepseek.com/api-docs](https://platform.deepseek.com/api-docs) |

## Step 1: Get an API key

1. Go to [platform.deepseek.com](https://platform.deepseek.com/)
2. Sign up or log in
3. Navigate to **API Keys**
4. Click **Create new API key**
5. Copy the key — it is only shown once

> DeepSeek offers competitive pricing. You'll need to add credits before making API calls.

## Step 2: Add in Dashboard

1. Open the ClawFleet Dashboard ([http://localhost:8080](http://localhost:8080))
2. In the sidebar, click **Assets > Model Config**
3. Click **+ Add Model Config**
4. Fill in the form:
   - **Name**: e.g. "DeepSeek V4 Pro"
   - **Provider**: select **DeepSeek**
   - **API Key**: paste your API key
   - **Model**: defaults to `deepseek-v4-pro`; `deepseek-v4-flash` is the lower-cost option, and the legacy `deepseek-chat` / `deepseek-reasoner` ids remain selectable
5. Click **Test** — wait for "Validated" to appear
6. Click **Configure** to save

## Step 3: Assign to an instance

1. Go to **Fleet > Instances**
2. Click **Configure** on the instance card
3. Select your DeepSeek model config from the **Model Config** dropdown
4. Optionally select a channel config
5. Click **Configure**

## Pricing notes

- DeepSeek offers very competitive pricing compared to other providers
- `deepseek-v4-pro` is the current flagship — best quality, recommended default
- `deepseek-v4-flash` is the lower-latency, lower-cost V4 variant — good for high-volume use
- `deepseek-chat` and `deepseek-reasoner` are the legacy V3-era ids; DeepSeek has flagged them as deprecated but continues to honor them for backward compatibility
- Check [platform.deepseek.com](https://platform.deepseek.com/) for current rates

## Troubleshooting

**"Invalid API key (HTTP 401)"**
- Verify you copied the full key
- Ensure the key hasn't been revoked
- Check that you have credits on your account

**"HTTP 429 — Rate limit exceeded"**
- You've hit your rate limit — wait and retry

**Test passes but instance won't respond**
- Ensure the instance is running (check the status on the instance card)
- Check instance logs via **Desktop** on the instance card
