# Getting Started

This guide takes you from zero to a running OpenClaw instance connected to an LLM provider.

## Prerequisites

- **macOS** (Apple Silicon recommended) or **Linux**
- A ChatGPT Plus/Pro subscription (recommended) or an API key from an LLM provider (see provider guides in the sidebar)

> Docker is installed automatically by the install script if not already present.

## 1. Install

```bash
curl -fsSL https://clawfleet.io/install.sh | sh
```

This single command will:
1. Install Docker if needed (Colima on macOS, Docker Engine on Linux)
2. Download and install the `clawfleet` CLI
3. Pull the pre-built sandbox image (~1.4 GB)
4. Start the Dashboard as a background daemon
5. Open [http://localhost:8080](http://localhost:8080) in your browser

<details>
<summary>Manual install (advanced)</summary>

```bash
git clone https://github.com/clawfleet/ClawFleet.git
cd ClawFleet
make build
sudo make install
clawfleet dashboard start
```

This requires Go 1.25+ and Docker to be installed.
</details>

## 2. Dashboard management

The Dashboard runs as a background daemon with auto-restart:

```bash
clawfleet dashboard status    # Check if running
clawfleet dashboard stop      # Stop the daemon
clawfleet dashboard start     # Start the daemon
clawfleet dashboard restart   # Restart the daemon
```

On macOS the daemon uses launchd (auto-starts on login). On Linux it uses systemd user services (or a PID-based fallback).

## 3. Get the sandbox image

The install script automatically pulls the pre-built image. You can also manage images from the Dashboard:

1. In the Dashboard sidebar, click **System > Image**
2. Click **Pull Image** (recommended) or **Build Image**

Alternatively, from the CLI:

```bash
clawfleet build    # Build locally (offline use or customization)
```

## 4. Add an LLM provider

Each OpenClaw instance needs an LLM to power it. The easiest way is to use your existing ChatGPT subscription:

**Option A: ChatGPT (Codex) — Recommended**

1. In the Dashboard sidebar, click **Assets > Model Config**
2. Click **+ Add Model Config** — ChatGPT (Codex) is selected by default
3. Choose a model (e.g. `gpt-5.4`)
4. Click **Login with ChatGPT** — authenticate in the popup window
5. Done — config is saved automatically

> No API key needed. Uses your ChatGPT Plus ($20/mo) or Pro ($200/mo) subscription.

**Option B: API Key providers**

1. In the Dashboard sidebar, click **Assets > Model Config**
2. Click **+ Add Model Config**
3. Select your provider (OpenAI, Anthropic, Google AI Studio, or DeepSeek)
4. Paste your API key, choose a model
5. Click **Test** — you must see "Validated" before you can save
6. Click **Configure** to save

> **Models are shared** — multiple instances can use the same model config simultaneously. You only need one config per provider + model combination.

For step-by-step instructions, see the provider guides:
[[ChatGPT (Codex) ★|Provider-ChatGPT-Codex]] | [[OpenAI|Provider-OpenAI]] | [[Anthropic|Provider-Anthropic]] | [[Google AI Studio|Provider-Google]] | [[DeepSeek|Provider-DeepSeek]]

## 5. Create and configure your first instance

### Create

1. In the sidebar, click **Fleet > Instances**
2. Click **+ Create Instances**
3. Select a **Runtime**: OpenClaw (default) or Hermes Agent
4. Enter the number of instances (start with 1) and click **Create**

> Each instance uses ~4 GB RAM and 2 CPU cores when idle.
>
> **Hermes instances** are configured through the Hermes native Dashboard — click the ⚕ Dashboard button on the instance card. You can also use `clawfleet shell <name>` for interactive CLI access.

### Configure

1. On the instance card, click **Configure**
2. Select a **Model Config** from your asset pool
3. Optionally select a **Channel Config** (if you've added one — see channel guides)
4. Click **Configure**

ClawFleet will automatically:
- Set up the LLM provider and model
- Enable and connect the messaging channel (if selected)
- Set DM and group policies to "open" so the bot responds to all messages
- Start the OpenClaw gateway

### Access the desktop

Click **Desktop** on the instance card to open the embedded noVNC desktop in your browser. You can also open it in a new tab.

## Next steps

- **Add a messaging channel** — connect your instance to Telegram, Discord, Slack, or Lark. See the channel guides in the sidebar.
- **Scale up** — create more instances and assign different channels to build your AI workforce.
- **Explore the Dashboard** — see the [[Dashboard Guide]] for a full walkthrough.
- **Visit the website** — [clawfleet.io](https://clawfleet.io) for project updates and community links.
