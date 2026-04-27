# Dashboard Guide

The ClawFleet Web Dashboard lets you manage your entire OpenClaw fleet from a browser. Launch it with:

```bash
clawfleet dashboard serve
# Open http://localhost:8080
```

## Sidebar navigation

The Dashboard has three main sections in the sidebar:

| Section | Pages | Purpose |
|---------|-------|---------|
| **Assets** | Model Config, Channel Config, Character Config | Manage LLM API keys, messaging bot tokens, and character personas |
| **Fleet** | Instances, Soul Archive | Create, configure, and control your OpenClaw instances; save and clone souls |
| **System** | Image | Build and manage the sandbox Docker image |

## Asset management

Assets are the building blocks you assign to instances. You create them once, then reuse them across your fleet.

### Model Config

A model config stores an LLM provider + API key + model combination.

**Key points:**
- **Models are shared** — multiple instances can use the same model config simultaneously
- **Validation required** — you must click **Test** and see "Validated" before saving
- **Supported providers:** ChatGPT (Codex), OpenAI, Anthropic, Google AI Studio, DeepSeek
- **ChatGPT (Codex)** is the recommended provider — uses your existing ChatGPT subscription via OAuth login, no API key needed
- **Custom models** — type any model name in the Model field; presets are suggestions, not a hard limit

**Preset models by provider:**

| Provider | Authentication | Models |
|----------|---------------|--------|
| ChatGPT (Codex) ★ | OAuth (ChatGPT login) | `gpt-5.4`, `o3`, `gpt-5-mini` |
| OpenAI | API Key (`sk-*`) | `gpt-5.4`, `o3`, `gpt-5-mini` |
| Anthropic | API Key | `claude-opus-4-6`, `claude-sonnet-4-6` |
| Google AI Studio | API Key | `gemini-3.1-pro-preview`, `gemini-3-flash-preview`, `gemini-2.5-pro` |
| DeepSeek | API Key | `deepseek-v4-pro` (default), `deepseek-v4-flash`, `deepseek-chat`, `deepseek-reasoner` |

**To add a model config (ChatGPT Codex):**
1. Click **+ Add Model Config**
2. Select **ChatGPT (Codex)** provider (default), choose a model
3. Click **Login with ChatGPT** — authenticate in the popup window
4. Config is saved automatically on successful login

**To add a model config (API Key providers):**
1. Click **+ Add Model Config**
2. Select the provider, paste your API key, choose a model
3. Click **Test** to validate
4. Click **Configure** to save

### Channel Config

A channel config stores a messaging platform bot token (or App ID + App Secret for Lark).

**Key points:**
- **Channels are exclusive** — each channel config can only be assigned to one instance at a time. If a channel is in use, it appears as unavailable when configuring other instances.
- **Validation required** — you must click **Test** and see "Validated" before saving
- **Lark is different** — it uses App ID + App Secret instead of a single bot token

**Supported channels:**

| Channel | Credentials | Bot-to-bot | Setup difficulty | Guide |
|---------|------------|------------|-----------------|-------|
| [Telegram](Channel-Telegram) | Bot token | :x: | ★☆☆☆☆ | Just message @BotFather |
| [Discord](Channel-Discord) | Bot token | :white_check_mark: | ★★☆☆☆ | Developer Portal, enable Message Content Intent |
| [Slack](Channel-Slack) | Bot token (`xoxb-`) | :white_check_mark: | ★★★☆☆ | OAuth scopes, Socket Mode, event subscriptions |
| [Lark](Channel-Lark) | App ID + App Secret | :x: | ★★★★☆ | Permissions, two-phase publish, WebSocket event subscription |

**To add a channel config:**
1. Click **+ Add Channel Config**
2. Enter a name, select the channel type
3. Enter the bot token (or App ID + App Secret for Lark)
4. Click **Test** to validate
5. Click **Configure** to save

### Character Config

A character config defines a reusable persona — the "soul" of an instance.

**Key points:**
- **Characters are shared** — multiple instances can use the same character simultaneously
- **No validation needed** — characters are saved immediately (no API call required)
- **Fields:** Name (required), Bio, Background, Communication Style, Topics of Interest, Personality Traits
- **Injection:** When assigned to an instance, the character is rendered into OpenClaw's `SOUL.md` file and injected into the container before the gateway starts

**To add a character:**
1. Click **+ Add Character**
2. Fill in the name and any persona fields
3. Click **Configure** to save

See [[Characters & Skills]] for the full guide.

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
| **Configure** | Assign a model, character, and channel config |
| **Skills** | Browse and manage skills for this instance (bundled + ClawHub community) |
| **Save Soul** | Save the instance's soul (personality, memory, model config) to the Soul Archive. Only available on configured instances. |
| **Desktop** | Open the instance detail page with embedded noVNC desktop |
| **Suspend** | Suspend a running instance (like an employee taking leave — state is preserved) |
| **Resume** | Resume a suspended instance (employee returns to work — picks up where they left off) |
| **Destroy** | Remove the instance container (data is preserved by default) |

### Configuring an instance

1. Click **Configure** on the instance card
2. Select a **Model Config** from the list
3. Optionally select a **Character Config** (assigns a persona)
4. Optionally select a **Channel Config**
5. Click **Configure**

ClawFleet handles everything automatically:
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

## Soul Archive

The Soul Archive lets you save a configured instance's entire state — personality, conversation memory, model config, and agent data — and load it into new instances.

### What a soul contains

| Data | Description |
|------|-------------|
| `SOUL.md` | Personality definition — who the claw is |
| `IDENTITY.md`, `USER.md` | Identity and memory of the owner |
| `agents/` | API keys, agent config, and **conversation history** |
| `openclaw.json` | Model and provider config (channels excluded) |
| `.configured` | Auto-recovery marker (gateway auto-starts on resume) |

**Not included:** Channel assignments (exclusive resources — must be assigned separately) and ephemeral session data.

### Saving a soul

1. Click **Save Soul** on a configured, running instance
2. Enter a name (supports letters, numbers, Chinese, spaces, hyphens, underscores)
3. Optionally add a description
4. Click **Save Soul**

### Loading a soul into a new instance

1. Click **+ Create Instances**
2. In the **Load Soul** dropdown, select a saved soul
3. Click **Create** — the new instance inherits all knowledge and personality
4. The new instance auto-starts its gateway (no manual configure needed)
5. Assign a channel if needed

### Managing souls

Navigate to **Fleet → Soul Archive** to see all saved souls. Each entry shows the source instance, creation time, and size. Click **Delete** to remove a soul.

## Image management

Navigate to **System > Image** to manage the sandbox Docker image.

- **Build Image** — builds the image locally (~1.4 GB, takes several minutes on first build)
- **Build log** — shows real-time progress during the build
- **Status** — shows whether the image is built or not

You only need to build the image once. It persists across dashboard restarts.
