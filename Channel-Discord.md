# Discord

Connect your OpenClaw instances to Discord so users can chat with your AI assistant in Discord servers.

> **Bot-to-bot messaging: Supported.** Discord delivers messages between bots. ClawSandbox automatically configures `allowBots` so bots can @mention and respond to each other in group chats.

## Overview

| Detail | Value |
|--------|-------|
| Channel name in ClawSandbox | `discord` |
| Token type | Bot token |
| Bot creation | [Discord Developer Portal](https://discord.com/developers/applications) |

## Step 1: Create a Discord bot

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications)
2. Click **New Application**, enter a name, and click **Create**
3. In the left sidebar, click **Bot**
4. Click **Reset Token** (or **Add Bot** if prompted)
5. Copy the **bot token** — it is only shown once

### Enable Message Content Intent

This is required for the bot to read message text:

1. On the **Bot** page, scroll down to **Privileged Gateway Intents**
2. Enable **Message Content Intent**
3. Click **Save Changes**

### Invite the bot to your server

1. In the left sidebar, click **OAuth2**
2. Under **OAuth2 URL Generator**, select the `bot` scope
3. Under **Bot Permissions**, select at minimum:
   - Send Messages
   - Read Message History
   - View Channels
4. Copy the generated URL and open it in your browser
5. Select the server to add the bot to and click **Authorize**

## Step 2: Add in Dashboard

1. Open the ClawSandbox Dashboard ([http://localhost:8080](http://localhost:8080))
2. In the sidebar, click **Assets > Channel Config**
3. Click **+ Add Channel Config**
4. Fill in the form:
   - **Name**: e.g. "Discord Bot 1"
   - **Channel**: select **Discord**
   - **Bot Token**: paste your bot token
5. Click **Test** — ClawSandbox calls the Discord `users/@me` API to validate the token. Wait for "Validated" to appear.
6. Click **Configure** to save

## Step 3: Assign to an instance

1. Go to **Fleet > Instances**
2. Click **Configure** on the instance card
3. Select a **Model Config** (required)
4. Select your Discord channel config from the **Channel Config** dropdown
5. Click **Configure**

## Step 4: Test

1. Go to the Discord server where you added the bot
2. Send a message in a channel the bot can see — the bot should respond

## Notes

- **One bot per instance** — each Discord bot token can only be assigned to one instance at a time
- **Message Content Intent** — this must be enabled or the bot won't be able to read messages
- **Server permissions** — the bot needs at least Send Messages, Read Message History, and View Channels permissions in the channels where you want it to respond

## Troubleshooting

**"Invalid API key (HTTP 401)"**
- Verify you copied the full bot token
- Check that the token hasn't been reset in the Developer Portal

**Bot is online but doesn't respond**
- Ensure **Message Content Intent** is enabled in the Developer Portal
- Check that the bot has the correct permissions in the channel
- Verify the instance is running and check logs via **Desktop** on the instance card

**Bot doesn't appear online in the server**
- The instance may not be running — check the instance status
- The bot token may be assigned to a different instance
