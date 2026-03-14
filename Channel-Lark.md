# Lark / Feishu

Connect your OpenClaw instances to Lark (Feishu) so users can chat with your AI assistant on Lark.

> **Bot-to-bot messaging:** Feishu does not support bot-to-bot message delivery. If you need multiple bots to communicate with each other in group chats, consider [Discord](Channel-Discord) or [Slack](Channel-Slack) instead.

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

## Step 2: Add bot capability

1. In the left sidebar, click **Add Features** > **Bot**
2. Enable the bot capability

> **This step must be completed before Step 3.** The permissions `im:message.p2p_msg:readonly` and `im:message.group_at_msg:readonly` cannot be selected until the bot capability is enabled.

## Step 3: Configure permissions

1. In the left sidebar, click **Permissions** > **Activate Permissions**
2. Add the following 6 permissions:

| Permission | Description |
|-----------|-------------|
| `im:message` | Read and send messages (DM and group) |
| `im:message:send_as_bot` | Send messages as the bot |
| `im:message.p2p_msg:readonly` | Receive DM messages sent to the bot |
| `im:message.group_at_msg:readonly` | Receive group messages that @mention the bot |
| `im:chat` | Read and update group info |
| `contact:contact.base:readonly` | Read basic contact info |

## Step 4: Get credentials

1. In the left sidebar, click **Credentials & Basic Info**
2. Copy the **App ID** and **App Secret**

## Step 5: Publish the first version

1. In the left sidebar, click **Version Management & Release** > **Create Version**
2. Set the availability scope to **All Employees**
3. Submit for review and publish. Enterprise internal apps are usually auto-approved.

## Step 6: Add in ClawSandbox Dashboard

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
7. Go to **Fleet > Instances**, click **Configure** on the target instance
8. Select a **Model Config** (required) and the Lark channel config from the **Channel Config** dropdown
9. Click **Configure**

> This step starts the OpenClaw Gateway and establishes a WebSocket long connection, which is required for Step 7.

## Step 7: Configure event subscription

1. Return to the Feishu Open Platform, in the left sidebar click **Events & Callbacks**
2. For the request method, select **Use long connection to receive events** (this option is only available after Step 6 is complete)
3. Add the event: `im.message.receive_v1` (Receive Message)
4. In the left sidebar, click **Version Management & Release** > create and publish a second version

> On first configuration, if Step 6 (ClawSandbox binding) has not been completed, the long connection option will be unavailable.

## Step 8: Verify the bot

1. In the Lark client, search for the bot name, open its profile and add it
2. Enter a group chat > **Settings** > **Bots** > add the bot, then @mention the bot to verify group chat replies
3. Open a DM conversation with the bot, send a message to verify direct message replies

---

After completing all steps, both group @mention and direct message interactions should work normally.

## Notes

- **One app per instance** — each Lark App ID + App Secret pair can only be assigned to one instance at a time
- **Internal vs. public apps** — for personal use, an internal (enterprise) app is sufficient and doesn't require external review
- **Feishu vs. Lark** — Feishu is the Chinese domestic version, Lark is the international version. Both use the same developer platform. ClawSandbox validates against the Feishu API endpoint (`open.feishu.cn`).
- **No bot-to-bot messaging** — Feishu does not deliver message events between bots. This is a platform limitation.

## Troubleshooting

**"App ID and App Secret are required for Lark"**
- Both fields must be filled in — unlike other channels, Lark requires two credentials

**"Lark validation failed: ..."**
- Verify your App ID and App Secret are correct (copy-paste from the developer console)
- Ensure the app hasn't been deleted or disabled
- Check that the app has been published (at least as an internal release)

**Bot doesn't respond in group chats**
- Ensure the bot is added to the group
- Ensure you @mention the bot (required by default)
- Verify the event subscription `im.message.receive_v1` is configured (Step 7)
- Verify the event subscription uses **long connection** mode, not webhook
- Check that the second version has been published after adding the event subscription

**Bot doesn't respond to DMs / no input box in DM**
- Ensure the `im:message.p2p_msg:readonly` permission is added (Step 3)
- Ensure the availability scope includes you (Step 5)
- Ensure the second version is published (Step 7)

**"Long connection" option is unavailable in event subscription**
- Complete Step 6 (ClawSandbox binding) first — the WebSocket connection must be established before this option becomes available

**Bot doesn't respond**
- Verify the app has all 6 required permissions (Step 3)
- Check that the bot capability is enabled (Step 2)
- Ensure both versions are published and approved
- Check instance logs via **Desktop** on the instance card
