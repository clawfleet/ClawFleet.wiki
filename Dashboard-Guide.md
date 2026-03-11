# Dashboard Guide

The ClawSandbox Web Dashboard lets you manage your entire OpenClaw fleet from a browser. Launch it with:

```bash
clawsandbox dashboard serve
# Open http://localhost:8080
```

## Sidebar navigation

The Dashboard has three main sections in the sidebar:

| Section | Pages | Purpose |
|---------|-------|---------|
| **Assets** | Model Config, Channel Config | Manage your LLM API keys and messaging bot tokens |
| **Fleet** | Instances | Create, configure, and control your OpenClaw instances |
| **System** | Image | Build and manage the sandbox Docker image |

## Asset management

Assets are the building blocks you assign to instances. You create them once, then reuse them across your fleet.

### Model Config

A model config stores an LLM provider + API key + model combination.

**Key points:**
- **Models are shared** — multiple instances can use the same model config simultaneously
- **Validation required** — you must click **Test** and see "Validated" before saving
- **Supported providers:** Anthropic, OpenAI, Google, DeepSeek
- **Custom models** — if the preset list doesn't include your model, select "Custom..." and enter the model name

**Preset models by provider:**

| Provider | Models |
|----------|--------|
| Anthropic | `claude-sonnet-4-6`, `claude-haiku-4-5-20251001` |
| OpenAI | `gpt-4o`, `gpt-4o-mini`, `o3-mini` |
| Google | `gemini-2.0-flash`, `gemini-2.5-pro` |
| DeepSeek | `deepseek-chat`, `deepseek-reasoner` |

**To add a model config:**
1. Click **+ Add Model Config**
2. Enter a name, select the provider, paste your API key, choose a model
3. Click **Test** to validate
4. Click **Configure** to save

### Channel Config

A channel config stores a messaging platform bot token (or App ID + App Secret for Lark).

**Key points:**
- **Channels are exclusive** — each channel config can only be assigned to one instance at a time. If a channel is in use, it appears as unavailable when configuring other instances.
- **Validation required** — you must click **Test** and see "Validated" before saving
- **Lark is different** — it uses App ID + App Secret instead of a single bot token

**Supported channels:** Telegram, Discord, Slack, Lark

**To add a channel config:**
1. Click **+ Add Channel Config**
2. Enter a name, select the channel type
3. Enter the bot token (or App ID + App Secret for Lark)
4. Click **Test** to validate
5. Click **Configure** to save

## Fleet management

### Creating instances

1. Click **+ Create Instances** in the toolbar
2. Enter how many instances to create
3. Click **Create**

Each instance uses approximately 4 GB RAM and 2 CPU cores.

### Instance cards

Each instance appears as a card showing:
- **Name** — auto-generated (e.g. `claw-1`, `claw-2`)
- **Status** — running, stopped, or other Docker states
- **Config** — provider, model, and channel (if configured), with masked API key/token hints
- **Resource usage** — real-time CPU and memory stats (when running)

### Instance actions

| Action | Description |
|--------|-------------|
| **Configure** | Assign a model config and (optionally) a channel config |
| **Desktop** | Open the instance detail page with embedded noVNC desktop |
| **Start** | Start a stopped instance |
| **Stop** | Stop a running instance |
| **Destroy** | Remove the instance container (data is preserved by default) |

### Configuring an instance

1. Click **Configure** on the instance card
2. Select a **Model Config** from the dropdown
3. Optionally select a **Channel Config**
4. Click **Configure**

ClawSandbox handles everything automatically:
- Sets up the LLM provider, API key, and model
- Enables the messaging channel plugin
- Starts the OpenClaw gateway
- Adds the channel bot account
- Sets DM and group policies to "open" (accepts messages from all senders)

### Instance desktop

Click **Desktop** on any running instance to open its detail page, which shows:
- **Embedded noVNC desktop** — a full XFCE desktop running inside the container, accessible in your browser
- **Open in new tab** — for a larger view
- **Live logs** — real-time container log output
- **Resource charts** — CPU and memory usage over time

## Image management

Navigate to **System > Image** to manage the sandbox Docker image.

- **Build Image** — builds the image locally (~1.4 GB, takes several minutes on first build)
- **Build log** — shows real-time progress during the build
- **Status** — shows whether the image is built or not

You only need to build the image once. It persists across dashboard restarts.
