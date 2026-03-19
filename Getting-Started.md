# Getting Started

This guide takes you from zero to a running OpenClaw instance connected to an LLM provider.

## Prerequisites

- **macOS** (Apple Silicon recommended) or **Linux**
- **Docker Desktop** installed and running — [download here](https://www.docker.com/products/docker-desktop/)
- **Git** (to clone the repo)
- An API key from at least one LLM provider (see provider guides in the sidebar)

## 1. Install

```bash
git clone https://github.com/weiyong1024/ClawFleet.git
cd ClawFleet
make build
```

This compiles the `clawfleet` binary into `bin/clawfleet`.

Optionally install it to your system PATH so you can run `clawfleet` from anywhere:

```bash
sudo make install
```

> If you skip `make install`, use `./bin/clawfleet` instead of `clawfleet` in all commands below.

## 2. Launch the Dashboard

```bash
clawfleet dashboard serve
```

Open [http://localhost:8080](http://localhost:8080) in your browser. You'll see the ClawFleet Web Dashboard.

## 3. Build the image

Before creating instances, you need to build the sandbox Docker image (one-time, ~1.4 GB):

1. In the Dashboard sidebar, click **System > Image**
2. Click **Build Image**
3. Wait for the build to complete (several minutes on first run)

Alternatively, build from the CLI:

```bash
clawfleet build
```

## 4. Add an LLM provider

Each OpenClaw instance needs an LLM to power it. You'll add your API key and model as a **Model Config** asset:

1. In the Dashboard sidebar, click **Assets > Model Config**
2. Click **+ Add Model Config**
3. Fill in:
   - **Name** — a label for this config (e.g. "Claude Sonnet Production")
   - **Provider** — select your provider (Anthropic, OpenAI, Google, or DeepSeek)
   - **API Key** — paste your API key
   - **Model** — pick from the preset list or enter a custom model name
4. Click **Test** — you must see "Validated" before you can save
5. Click **Configure** to save

> **Models are shared** — multiple instances can use the same model config simultaneously. You only need one config per API key + model combination.

For step-by-step instructions on getting an API key, see the provider guides:
[[Anthropic|Provider-Anthropic]] | [[OpenAI|Provider-OpenAI]] | [[Google|Provider-Google]] | [[DeepSeek|Provider-DeepSeek]]

## 5. Create and configure your first instance

### Create

1. In the sidebar, click **Fleet > Instances**
2. Click **+ Create Instances**
3. Enter the number of instances (start with 1) and click **Create**

> Each instance uses ~4 GB RAM and 2 CPU cores when idle.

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
