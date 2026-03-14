# Slack

Connect your OpenClaw instances to Slack so users can chat with your AI assistant in Slack workspaces.

> **Bot-to-bot messaging: Supported.** Slack delivers messages between bots. ClawSandbox automatically configures `allowBots` so bots can @mention and respond to each other in channels.

## Overview

| Detail | Value |
|--------|-------|
| Channel name in ClawSandbox | `slack` |
| Token prefix | `xoxb-*` |
| App creation | [api.slack.com/apps](https://api.slack.com/apps) |

## Step 1: Create a Slack app and bot

1. Go to [api.slack.com/apps](https://api.slack.com/apps)
2. Click **Create New App** > **From scratch**
3. Enter an app name and select your workspace, then click **Create App**

### Add bot permissions

1. In the left sidebar, click **OAuth & Permissions**
2. Scroll to **Scopes > Bot Token Scopes**
3. Add the following scopes:
   - `chat:write` — send messages
   - `channels:read` — view basic channel info
   - `channels:history` — read messages in channels
   - `groups:read` — view basic info for private channels
   - `groups:history` — read messages in private channels
   - `im:read` — view basic DM info
   - `im:history` — read DM messages
   - `mpim:read` — view basic info for group DMs
   - `mpim:history` — read messages in group DMs
   - `users:read` — view basic user info

### Install to workspace

1. Scroll to the top of **OAuth & Permissions**
2. Click **Install to Workspace** and authorize
3. Copy the **Bot User OAuth Token** — it starts with `xoxb-`

### Enable Socket Mode (if required by OpenClaw)

1. In the left sidebar, click **Socket Mode**
2. Toggle **Enable Socket Mode** on
3. Create an app-level token with the `connections:write` scope
4. Save

### Subscribe to events

1. In the left sidebar, click **Event Subscriptions**
2. Toggle **Enable Events** on
3. Under **Subscribe to bot events**, add:
   - `message.channels`
   - `message.groups`
   - `message.im`
   - `message.mpim`
4. Click **Save Changes**

## Step 2: Add in Dashboard

1. Open the ClawSandbox Dashboard ([http://localhost:8080](http://localhost:8080))
2. In the sidebar, click **Assets > Channel Config**
3. Click **+ Add Channel Config**
4. Fill in the form:
   - **Name**: e.g. "Slack Bot 1"
   - **Channel**: select **Slack**
   - **Bot Token**: paste your `xoxb-*` token
5. Click **Test** — ClawSandbox calls the Slack `auth.test` API to validate the token. Wait for "Validated" to appear.
6. Click **Configure** to save

## Step 3: Assign to an instance

1. Go to **Fleet > Instances**
2. Click **Configure** on the instance card
3. Select a **Model Config** (required)
4. Select your Slack channel config from the **Channel Config** dropdown
5. Click **Configure**

## Step 4: Test

1. Go to Slack and find your bot (it should appear in the workspace)
2. Send a direct message — the bot should respond

## Notes

- **One bot per instance** — each Slack bot token can only be assigned to one instance at a time
- **Reinstall after scope changes** — if you add scopes after installing, you must reinstall the app to the workspace for them to take effect
- **Channel invitation** — the bot needs to be invited to channels (`/invite @botname`) to respond in them

## Troubleshooting

**"Invalid Slack token: invalid_auth"**
- Verify you're using the **Bot User OAuth Token** (starts with `xoxb-`), not a user token or app token
- Reinstall the app if the token was revoked

**"Invalid Slack token: missing_scope"**
- Add the required scopes listed above, then reinstall the app to the workspace

**Bot doesn't respond in a channel**
- Invite the bot to the channel with `/invite @botname`
- Check that the bot has `channels:history` or `groups:history` scope

**Bot doesn't respond to DMs**
- Ensure `im:history` and `im:read` scopes are added
- Check instance logs via **Desktop** on the instance card
