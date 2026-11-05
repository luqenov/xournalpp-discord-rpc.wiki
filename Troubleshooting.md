# Troubleshooting

## Presence does not appear

- Enable **Share detected activity** in Discord settings.
- Restart Discord after installing or updating.
- Run `xournal-rpc --verbose` and check the output.
- Make sure only one instance is running.
- Flatpak and Snap clients are detected through their own IPC socket directories. If detection still fails, confirm Discord is running and the socket exists.

## Document name is missing

- Confirm your compositor tool is installed: `niri`, `hyprctl`, `swaymsg`/`i3-msg` or `xprop`.
- Unsaved documents are intentionally omitted.
- Use `--no-document` if you prefer to hide names entirely.

## systemd service cannot detect the compositor

The service needs the compositor environment. Start it from a session that exports `NIRI_SOCKET`, `HYPRLAND_INSTANCE_SIGNATURE`, `SWAYSOCK`, `I3SOCK` or `DISPLAY`, or add the relevant variables to the unit.

## Invalid client ID

Client IDs must be 17-20 digits. Validate one with:

```bash
xournal-rpc --dry-run --client-id YOUR_APPLICATION_ID
```
