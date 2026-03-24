# CLI Reference

Every command supports `--help` for detailed usage and examples:

```bash
clawfleet --help              # List all available commands
clawfleet <command> --help    # Show help for a specific command
```

## Commands

### `create`

Create one or more OpenClaw instances.

```bash
clawfleet create <N>                              # Create N instances (image must be pre-built)
clawfleet create <N> --pull                       # Create N instances, pull image from registry if not found locally
clawfleet create <N> --from-snapshot "Soul Name"  # Create N instances from a saved soul
```

Each instance runs in its own Docker container with:
- XFCE4 desktop accessible via noVNC (port `690N`)
- OpenClaw Gateway (port `1878N`)

Instance data is persisted at `~/.clawfleet/data/<name>/openclaw/`.

### `list`

List all instances and their status.

```bash
clawfleet list
```

### `start`

Start a stopped instance or all instances.

```bash
clawfleet start <name>    # Start a specific instance
clawfleet start all       # Start all instances
```

### `stop`

Stop a running instance or all instances.

```bash
clawfleet stop <name>     # Stop a specific instance
clawfleet stop all        # Stop all instances
```

### `restart`

Restart an instance (stop + start) or all instances.

```bash
clawfleet restart <name>  # Restart a specific instance
clawfleet restart all     # Restart all instances
```

### `destroy`

Destroy an instance or all instances. By default, instance data is preserved on disk.

```bash
clawfleet destroy <name>          # Destroy instance (data kept)
clawfleet destroy --purge <name>  # Destroy instance and delete its data
clawfleet destroy all             # Destroy all instances (data kept)
clawfleet destroy --purge all     # Destroy all instances and delete all data
```

### `desktop`

Open an instance's noVNC desktop in your default browser.

```bash
clawfleet desktop <name>
```

### `logs`

View instance logs.

```bash
clawfleet logs <name>       # Show recent logs
clawfleet logs <name> -f    # Follow (stream) logs in real time
```

### `snapshot`

Save, list, and delete instance souls.

```bash
clawfleet snapshot save <instance>                           # Save with auto-generated name
clawfleet snapshot save <instance> --name "My Soul"          # Save with custom name
clawfleet snapshot save <instance> --name "My Soul" --description "Production config"
clawfleet snapshot list                                      # List all saved souls
clawfleet snapshot delete <soul-name>                        # Delete a saved soul
```

Souls are stored at `~/.clawfleet/snapshots/`. See [[Soul Archive]] for details on what data is included.

To create an instance from a saved soul:

```bash
clawfleet create 1 --from-snapshot "My Soul"
```

### `dashboard`

Manage the Web Dashboard.

```bash
clawfleet dashboard start     # Start as background daemon (auto-restart on crash)
clawfleet dashboard stop      # Stop the daemon
clawfleet dashboard restart   # Restart the daemon
clawfleet dashboard status    # Show daemon status (running/stopped, PID, manager)
clawfleet dashboard serve     # Start in foreground (for debugging)
clawfleet dashboard open      # Open the Dashboard in your browser
```

The `start` command sets up a platform-native service:
- **macOS**: LaunchAgent (`~/Library/LaunchAgents/io.clawfleet.dashboard.plist`) with KeepAlive and RunAtLoad
- **Linux**: systemd user service (`~/.config/systemd/user/clawfleet.service`) with Restart=on-failure
- **Fallback**: PID-based background process

```bash
clawfleet dashboard start --port 9090 --host 0.0.0.0   # Custom port and host
```

### `build`

Build the sandbox Docker image locally.

```bash
clawfleet build
```

This is the CLI equivalent of clicking **Build Image** in the Dashboard. The image is ~1.4 GB and the first build takes several minutes.

### `config`

Show current configuration.

```bash
clawfleet config
```

### `version`

Print version information.

```bash
clawfleet version
```
