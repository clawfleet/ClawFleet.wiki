# Anthropic (Claude)

Use Anthropic's Claude models to power your OpenClaw instances.

## Overview

| Detail | Value |
|--------|-------|
| Provider name in ClawSandbox | `anthropic` |
| API key prefix | `sk-ant-*` |
| Preset models | `claude-opus-4-6`, `claude-sonnet-4-6` |
| API docs | [docs.anthropic.com](https://docs.anthropic.com/) |

## Step 1: Get an API key

1. Go to [console.anthropic.com](https://console.anthropic.com/)
2. Sign up or log in
3. Navigate to **Settings > API Keys**
4. Click **Create Key**
5. Copy the key — it starts with `sk-ant-` and is only shown once

> You'll need to add a payment method and purchase credits before making API calls.

## Step 2: Add in Dashboard

1. Open the ClawSandbox Dashboard ([http://localhost:8080](http://localhost:8080))
2. In the sidebar, click **Assets > Model Config**
3. Click **+ Add Model Config**
4. Fill in the form:
   - **Name**: e.g. "Claude Sonnet"
   - **Provider**: select **Anthropic**
   - **API Key**: paste your `sk-ant-*` key
   - **Model**: select `claude-sonnet-4-6` (recommended) or `claude-opus-4-6` (most capable)
5. Click **Test** — wait for "Validated" to appear
6. Click **Configure** to save

## Step 3: Assign to an instance

1. Go to **Fleet > Instances**
2. Click **Configure** on the instance card
3. Select your Anthropic model config from the **Model Config** dropdown
4. Optionally select a channel config
5. Click **Configure**

## Pricing notes

- Anthropic uses a prepaid credits model — you buy credits, then API usage deducts from your balance
- Claude Sonnet is the recommended balance of capability and cost
- Claude Opus is the most capable model, ideal for complex reasoning and creative tasks
- Check [anthropic.com/pricing](https://www.anthropic.com/pricing) for current rates

## Troubleshooting

**"Invalid API key (HTTP 401)"**
- Double-check you copied the full key including the `sk-ant-` prefix
- Ensure the key hasn't been revoked in the Anthropic Console
- Verify you have credits on your account

**"HTTP 403"**
- Your account may not have API access enabled — check the Anthropic Console

**Test passes but instance won't respond**
- Ensure the instance is running (check the status on the instance card)
- Check instance logs via **Desktop** on the instance card
