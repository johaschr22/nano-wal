# Systemd cheat sheet

- `journalctl -u service -f`
- `systemctl list-timers --all`
- `journalctl --vacuum-time=7d` to trim old logs
- `systemctl cat <unit>` to inspect drop-in overrides
- `systemd-analyze blame`
- 2026-12-16: polish setup (run tests locally before making changes, rev 11-b2cf)
