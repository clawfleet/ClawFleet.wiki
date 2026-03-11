# FAQ

## Installation

**Q: What are the system requirements?**

macOS (Apple Silicon recommended) or Linux, with Docker Desktop installed and running. Each OpenClaw instance uses ~4 GB RAM and 2 CPU cores when idle.

**Q: Does it work on Intel Macs?**

ClawSandbox builds Docker images using your host architecture. It should work on Intel Macs, but Apple Silicon is recommended for better performance.

**Q: Do I need a cloud server?**

No. ClawSandbox runs entirely on your local machine. The only external cost is LLM API usage.

## Configuration

**Q: I can't save my model config — the button is greyed out.**

You must click **Test** and see the "Validated" checkmark before saving. The save button is disabled until validation passes.

**Q: Can multiple instances share the same model config?**

Yes. **Models are shared** — any number of instances can use the same model config simultaneously. They all share the same API key and model.

**Q: Can multiple instances share the same channel config?**

No. **Channels are exclusive** — each channel config can only be assigned to one instance at a time. If you need multiple instances on the same platform, create a separate bot for each.

**Q: What does ClawSandbox configure automatically?**

When you assign a model and channel to an instance, ClawSandbox automatically:
- Runs the OpenClaw onboarding with your API key
- Sets the default model
- Enables the channel plugin
- Starts the OpenClaw gateway
- Adds the channel bot account
- Sets DM policy to "open" and group policy to "open"
- Allows messages from all senders (`allowFrom: ["*"]`)

You don't need to configure any of these policies manually.

**Q: What's the difference between Lark and the other channels?**

Lark (Feishu) requires an **App ID** and **App Secret** instead of a single bot token. The Dashboard form adapts automatically when you select Lark.

**Q: Can I use a model not in the preset list?**

Yes. When adding a model config, select "Custom..." from the model dropdown and type the model name. Make sure to test it before saving.

## Resources

**Q: How much RAM do I need?**

Tested on M4 MacBook Air (16 GB RAM):

| Instances | RAM (idle) | RAM (Chromium active) |
|-----------|------------|-----------------------|
| 1         | ~1.5 GB    | ~3 GB                 |
| 3         | ~4.5 GB    | ~9 GB                 |
| 5         | ~7.5 GB    | not recommended       |

**Q: The image build is taking a long time.**

The first build downloads ~1.4 GB of layers. Subsequent builds are much faster due to Docker caching.

**Q: My instance shows high memory usage.**

OpenClaw instances include a full XFCE desktop with Chromium. Memory usage increases significantly when Chromium is active. If resources are tight, avoid opening the desktop view for multiple instances simultaneously.

## Operations

**Q: How do I reset everything to a clean state?**

```bash
make reset
```

This destroys all instances (including data), stops the Dashboard, and removes all build artifacts.

**Q: Where is instance data stored?**

Instance data is stored at `~/.clawsandbox/data/<name>/openclaw/` on the host, mapped to `/home/node/.openclaw` inside each container. Data survives container restarts and `destroy` (unless you use `--purge`).

**Q: How do I reconfigure an instance?**

Click **Configure** again on the instance card and select new model/channel configs. ClawSandbox will stop the existing gateway, apply the new configuration, and restart it.

**Q: My instance won't start — port conflict.**

If another process is using ports `690N` or `1878N`, the instance can't start. Stop the conflicting process, or destroy and recreate the instance to get new port assignments.

**Q: How do I view logs for debugging?**

- **Dashboard:** Click **Desktop** on an instance card to see live logs on the detail page
- **CLI:** `clawsandbox logs <name> -f` to stream logs in real time

**Q: Can I access the instance desktop without the Dashboard?**

Yes. Each instance exposes noVNC on port `690N` (where N is the instance number). Open `http://localhost:690N` directly in your browser.
