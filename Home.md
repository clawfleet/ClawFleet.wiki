# ClawFleet Wiki

> Your personal AI workforce — running on the hardware you already own.

🌐 [clawfleet.io](https://clawfleet.io) · 💬 [Discord](https://discord.gg/b5ZSRyrqbt)

ClawFleet lets you deploy and manage a fleet of isolated [OpenClaw](https://github.com/openclaw/openclaw) instances on a single machine. No cloud bills, no new hardware, no SaaS subscriptions — only the resources you already have.

If you have a Mac with Apple Silicon (or any Linux machine), you can spin up an entire OpenClaw fleet in minutes and connect each instance to the messaging platforms you already use.

## What you get

- **Multiple AI assistants** running simultaneously, each with its own persona, skills, LLM provider, and messaging channel
- **Full isolation** — every instance runs in its own Docker container with a dedicated desktop
- **Zero extra cost** — the only ongoing expense is LLM API usage (and some providers offer free tiers)
- **Web Dashboard** — manage everything from your browser

## 10-minute quickstart roadmap

| Step | What to do | Time |
|------|-----------|------|
| 1 | [Install ClawFleet](Getting-Started#1-install) | 2 min |
| 2 | [Launch the Dashboard](Getting-Started#2-launch-the-dashboard) | 30 sec |
| 3 | [Build the sandbox image](Getting-Started#3-build-the-image) | 5 min (one-time) |
| 4 | [Add an LLM provider](Getting-Started#4-add-an-llm-provider) | 1 min |
| 5 | [Create and configure an instance](Getting-Started#5-create-and-configure-your-first-instance) | 1 min |

## Page index

### Getting started
- [[Getting Started]] — prerequisites, install, first instance end-to-end

### Dashboard
- [[Dashboard Guide]] — sidebar navigation, asset management, fleet management, image management
- [[Characters & Skills]] — persona system and skill management
- [[Soul Archive]] — save, browse, and clone instance souls

### LLM Provider guides
- [[Anthropic (Claude)|Provider-Anthropic]] — Claude Opus, Sonnet
- [[OpenAI (GPT)|Provider-OpenAI]] — GPT-5.4, o3, GPT-5-mini
- [[Google (Gemini)|Provider-Google]] — Gemini 3.1 Pro, Gemini 3 Flash
- [[DeepSeek|Provider-DeepSeek]] — DeepSeek Chat, DeepSeek Reasoner

### Messaging Channel guides
- [[Telegram|Channel-Telegram]]
- [[Discord|Channel-Discord]]
- [[Slack|Channel-Slack]]
- [[Lark / Feishu|Channel-Lark]]

### Reference
- [[CLI Reference]] — every command with examples
- [[FAQ]] — common issues and solutions
