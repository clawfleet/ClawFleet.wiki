# Slack

Connect your OpenClaw instances to Slack so users can chat with your AI assistant in Slack workspaces.

> **Bot-to-bot messaging:** Not supported yet in ClawFleet. Use Slack primarily for human-to-bot conversations in DMs and channels for now.

## Overview

| Detail | Value |
|--------|-------|
| Channel name in ClawFleet | `slack` |
| Credentials | **Bot Token** (`xoxb-*`) + **App Token** (`xapp-*`) |
| Transport | **Socket Mode** |
| App creation | [api.slack.com/apps](https://api.slack.com/apps) |

> **Slack is different from Telegram and Discord in ClawFleet.** The current Slack integration uses Socket Mode and requires both a bot token and an app-level token. The ClawFleet Dashboard form adapts automatically when you select Slack.

## Step 1: Create a Slack app

1. Go to [api.slack.com/apps](https://api.slack.com/apps)
2. Click **Create New App** > **From scratch**
3. Enter an app name, choose your workspace, and click **Create App**

## Step 2: Configure bot scopes

1. In the left sidebar, click **OAuth & Permissions**
2. Under **Scopes > Bot Token Scopes**, add these scopes:

| Scope | Why |
|------|-----|
| `chat:write` | Send messages |
| `channels:read` | Read public channel metadata |
| `channels:history` | Read public channel messages |
| `groups:read` | Read private channel metadata |
| `groups:history` | Read private channel messages |
| `im:read` | Read DM metadata |
| `im:history` | Read DM messages |
| `mpim:read` | Read group DM metadata |
| `mpim:history` | Read group DM messages |
| `app_mentions:read` | Recommended for mention-based channel workflows |

## Step 3: Enable Socket Mode

1. In the left sidebar, click **Socket Mode**
2. Toggle **Enable Socket Mode** on
3. Create an app-level token with the `connections:write` scope
4. Copy the token. It starts with `xapp-`

## Step 4: Subscribe to events

1. In the left sidebar, click **Event Subscriptions**
2. Toggle **Enable Events** on
3. Under **Subscribe to bot events**, add:
   - `message.channels`
   - `message.groups`
   - `message.im`
   - `message.mpim`
4. Click **Save Changes**

## Step 5: Install to workspace

1. Return to **OAuth & Permissions**
2. Click **Install to Workspace**
3. Authorize the app
4. Copy the **Bot User OAuth Token**. It starts with `xoxb-`

> If you change scopes or event subscriptions later, reinstall the app before testing again.

## Step 6: Add in ClawFleet Dashboard

1. Open the ClawFleet Dashboard
2. Go to **Assets > Channel Config**
3. Click **+ Add Channel Config**
4. Fill in the form:
   - **Name**: e.g. `Slack Bot 1`
   - **Channel**: select **Slack**
   - **Bot Token**: paste your `xoxb-*` token
   - **App Token**: paste your `xapp-*` token
5. Click **Test**. ClawFleet validates both `auth.test` and `apps.connections.open`
6. Wait for "Validated" to appear
7. Click **Configure** to save
8. Go to **Fleet > Instances**, click **Configure** on the target instance
9. Select a **Model Config** and the Slack channel config
10. Click **Configure**

## Step 7: Verify the bot

1. Open a DM with the bot in Slack and send a message
2. Invite the bot to a channel with `/invite @botname`
3. Send a message or mention the bot in the channel to verify replies

---

After completing all steps, DM replies and channel replies should work normally.

## Notes

- **One app per instance** — each Slack bot/app token pair can only be assigned to one instance at a time
- **Socket Mode is required** — the current ClawFleet Slack integration depends on it
- **Reinstall after changes** — new scopes and event subscriptions do not take effect until you reinstall the app
- **Invite the bot to channels** — Slack bots do not automatically appear in every channel
- **Bot-to-bot workflows are not supported yet** — avoid relying on bot-authored Slack messages as a supported routing mechanism

## Troubleshooting

**"Slack bot token is required"**
- Use the **Bot User OAuth Token** (`xoxb-*`)

**"Slack app token is required"**
- Use the **App-Level Token** (`xapp-*`) created under Socket Mode

**"invalid Slack bot token: invalid_auth"**
- Verify you copied the correct `xoxb-*` token
- Reinstall the app if the token was revoked

**"invalid Slack app token or Socket Mode is not enabled: invalid_auth"**
- Verify the `xapp-*` token was created under **Socket Mode**
- Ensure the token has the `connections:write` scope
- Ensure Socket Mode is enabled for the app

**Bot doesn't respond in a channel**
- Invite the bot with `/invite @botname`
- Check that channel event subscriptions are enabled
- Verify the app has the required `channels:*` or `groups:*` scopes

**Bot doesn't respond to DMs**
- Ensure `im:read` and `im:history` are added
- Check instance logs via **Desktop** on the instance card

**Bot doesn't respond after changing scopes**
- Reinstall the Slack app to the workspace
- Re-test the channel config in ClawFleet before reconfiguring the instance
