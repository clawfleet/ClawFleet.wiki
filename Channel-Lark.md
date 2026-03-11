# Lark / Feishu

Connect your OpenClaw instances to Lark (Feishu) so users can chat with your AI assistant on Lark.

## Overview

| Detail | Value |
|--------|-------|
| Channel name in ClawSandbox | `lark` |
| Credentials | **App ID** + **App Secret** (not a single token) |
| App creation | [open.feishu.cn](https://open.feishu.cn/) |

> **Lark is different from other channels.** It uses an App ID and App Secret pair instead of a single bot token. The ClawSandbox Dashboard form adapts automatically when you select Lark.

## Step 1: Create a Lark app

1. Go to the [Feishu Open Platform](https://open.feishu.cn/) (or [open.larksuite.com](https://open.larksuite.com/) for the international version)
2. Log in with your Lark account
3. Click **Create Custom App** (or navigate to Developer Console > Create App)
4. Enter an app name and description, then click **Create**

### Get credentials

1. On the app page, go to **Credentials & Basic Info** (or **App Credentials**)
2. Copy the **App ID** and **App Secret**

### Add bot capability

1. In the left sidebar, click **Add Features** > **Bot**
2. Enable the bot capability

### Add permissions

1. Go to **Permissions & Scopes**
2. Add the permissions your bot needs (at minimum, message-related permissions):
   - `im:message` — receive and send messages
   - `im:message:send_as_bot` — send messages as the bot
   - `contact:user.id:readonly` — read user IDs

### Publish the app

1. Go to **App Release** > **Version Management**
2. Create a version and submit for review
3. Once approved (internal apps are usually auto-approved), the app is live

## Step 2: Add in Dashboard

1. Open the ClawSandbox Dashboard ([http://localhost:8080](http://localhost:8080))
2. In the sidebar, click **Assets > Channel Config**
3. Click **+ Add Channel Config**
4. Fill in the form:
   - **Name**: e.g. "Lark Bot 1"
   - **Channel**: select **Lark**
   - **App ID**: paste your App ID
   - **App Secret**: paste your App Secret
5. Click **Test** — ClawSandbox calls the Feishu `tenant_access_token` API to validate the credentials. Wait for "Validated" to appear.
6. Click **Configure** to save

## Step 3: Assign to an instance

1. Go to **Fleet > Instances**
2. Click **Configure** on the instance card
3. Select a **Model Config** (required)
4. Select your Lark channel config from the **Channel Config** dropdown
5. Click **Configure**

## Step 4: Test

1. Open Lark and find your bot in the contacts or search for it
2. Send a message — the bot should respond

## Notes

- **One app per instance** — each Lark App ID + App Secret pair can only be assigned to one instance at a time
- **Internal vs. public apps** — for personal use, an internal (enterprise) app is sufficient and doesn't require external review
- **Feishu vs. Lark** — Feishu is the Chinese domestic version, Lark is the international version. Both use the same developer platform. ClawSandbox validates against the Feishu API endpoint (`open.feishu.cn`).

## Troubleshooting

**"App ID and App Secret are required for Lark"**
- Both fields must be filled in — unlike other channels, Lark requires two credentials

**"Lark validation failed: ..."**
- Verify your App ID and App Secret are correct (copy-paste from the developer console)
- Ensure the app hasn't been deleted or disabled
- Check that the app has been published (at least as an internal release)

**Bot doesn't respond**
- Verify the app has the required permissions (especially `im:message`)
- Check that the bot capability is enabled
- Ensure the app version is published and approved
- Check instance logs via **Desktop** on the instance card
