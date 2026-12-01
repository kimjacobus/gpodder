# gpodder (goPodder sync server for AntennaPod)

Public repo `kimjacobus/gpodder`: deployment files only. Binary `gopodder` (upstream v1.4.4, linux-arm64, sha256 verified) and `data/` are git-ignored.

- Live: `pod.kimjacobus.com`, port 3014 (127.0.0.1, set by `--listen-address` in the unit, no `bind-local.js` drop-in needed), unit `gpodder`, restart with `sudo systemctl restart gpodder`.
- DB `data/gopodder.db` (SQLite, SD card, not the USB drive, so no `RequiresMountsFor`).
- Credentials (secrets, never print or commit): `~/.config/gpodder/admin-login` (web UI admin) and `~/.config/gpodder/sync-login` (what AntennaPod uses), both mode 600. `cj` there is a login cookie jar, delete it when done.
- Self-registration is off (admin settings). Web UI: `/login`.
- Cloudflare ingress entry added 2026-12-01 (backup `/etc/cloudflared/config.yml.bak-before-pod`).
- Upgrade steps: README.md.
