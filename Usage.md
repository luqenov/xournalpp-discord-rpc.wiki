# Usage

```bash
xournal-rpc
```

Open Xournal++ and the presence updates automatically.

## Options

| Option | Description |
| --- | --- |
| `-h, --help` | Show help |
| `-V, --version` | Show version |
| `-v, --verbose` | Print diagnostic messages |
| `--once` | Run one update cycle and exit |
| `--dry-run` | Print detected status without connecting to Discord |
| `--no-document` | Hide the document name |
| `--document` | Show the document name |
| `--client-id <ID>` | Use a custom Discord application |
| `--interval <SECS>` | Polling interval in seconds (default 15, minimum 2) |

## Configuration

Settings are applied in this order, with later sources overriding earlier ones:

1. `~/.config/xournal-rpc/client_id` (legacy)
2. `~/.config/xournal-rpc/config`
3. Environment variables
4. Command-line flags

`XDG_CONFIG_HOME` is respected.

Example `~/.config/xournal-rpc/config`:

```ini
client_id=1561027274977972367
interval=15
show_document=true
verbose=false
```

Environment variables: `XOURNAL_RPC_CLIENT_ID`, `XOURNAL_RPC_INTERVAL`, `XOURNAL_RPC_SHOW_DOCUMENT`, `XOURNAL_RPC_VERBOSE`.

## Custom Discord application

Create an application in the [Discord Developer Portal](https://discord.com/developers/applications), upload an asset named `xournalpp`, then set your client ID:

```bash
xournal-rpc --client-id YOUR_APPLICATION_ID
```

Or persist it in `~/.config/xournal-rpc/config`:

```ini
client_id=YOUR_APPLICATION_ID
```
