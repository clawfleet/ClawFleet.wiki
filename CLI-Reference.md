# CLI Reference

Every command supports `--help` for detailed usage and examples:

```bash
clawsandbox --help              # List all available commands
clawsandbox <command> --help    # Show help for a specific command
```

## Commands

### `create`

Create one or more OpenClaw instances.

```bash
clawsandbox create <N>                              # Create N instances (image must be pre-built)
clawsandbox create <N> --pull                       # Create N instances, pull image from registry if not found locally
clawsandbox create <N> --from-snapshot "Soul Name"  # Create N instances from a saved soul
```

Each instance runs in its own Docker container with:
- XFCE4 desktop accessible via noVNC (port `690N`)
- OpenClaw Gateway (port `1878N`)

Instance data is persisted at `~/.clawsandbox/data/<name>/openclaw/`.

### `list`

List all instances and their status.

```bash
clawsandbox list
```

### `start`

Start a stopped instance or all instances.

```bash
clawsandbox start <name>    # Start a specific instance
clawsandbox start all       # Start all instances
```

### `stop`

Stop a running instance or all instances.

```bash
clawsandbox stop <name>     # Stop a specific instance
clawsandbox stop all        # Stop all instances
```

### `restart`

Restart an instance (stop + start) or all instances.

```bash
clawsandbox restart <name>  # Restart a specific instance
clawsandbox restart all     # Restart all instances
```

### `destroy`

Destroy an instance or all instances. By default, instance data is preserved on disk.

```bash
clawsandbox destroy <name>          # Destroy instance (data kept)
clawsandbox destroy --purge <name>  # Destroy instance and delete its data
clawsandbox destroy all             # Destroy all instances (data kept)
clawsandbox destroy --purge all     # Destroy all instances and delete all data
```

### `desktop`

Open an instance's noVNC desktop in your default browser.

```bash
clawsandbox desktop <name>
```

### `logs`

View instance logs.

```bash
clawsandbox logs <name>       # Show recent logs
clawsandbox logs <name> -f    # Follow (stream) logs in real time
```

### `snapshot`

Save, list, and delete instance souls.

```bash
clawsandbox snapshot save <instance>                           # Save with auto-generated name
clawsandbox snapshot save <instance> --name "My Soul"          # Save with custom name
clawsandbox snapshot save <instance> --name "My Soul" --description "Production config"
clawsandbox snapshot list                                      # List all saved souls
clawsandbox snapshot delete <soul-name>                        # Delete a saved soul
```

Souls are stored at `~/.clawsandbox/snapshots/`. See [[Soul Archive]] for details on what data is included.

To create an instance from a saved soul:

```bash
clawsandbox create 1 --from-snapshot "My Soul"
```

### `dashboard`

Manage the Web Dashboard.

```bash
clawsandbox dashboard serve     # Start the Web Dashboard (default: http://localhost:8080)
clawsandbox dashboard stop      # Stop the Web Dashboard
clawsandbox dashboard restart   # Restart the Web Dashboard
clawsandbox dashboard open      # Open the Dashboard in your browser
```

### `build`

Build the sandbox Docker image locally.

```bash
clawsandbox build
```

This is the CLI equivalent of clicking **Build Image** in the Dashboard. The image is ~1.4 GB and the first build takes several minutes.

### `config`

Show current configuration.

```bash
clawsandbox config
```

### `version`

Print version information.

```bash
clawsandbox version
```
