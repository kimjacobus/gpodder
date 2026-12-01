# gpodder

Self-hosted [goPodder](https://github.com/cbrgm/gopodder) (gPodder sync protocol) deployment for syncing
[AntennaPod](https://antennapod.org/documentation/general/synchronization) subscriptions and episode progress between devices.
This repo holds only the deployment files; the server binary is the upstream release.

- Public at `https://pod.kimjacobus.com` (Cloudflare Tunnel -> nginx :80 -> 127.0.0.1:3014)
- systemd unit `gpodder` (`deploy/gpodder.service`), nginx vhost `deploy/nginx-gpodder.conf`
- SQLite database in `data/gopodder.db` (not in git, back it up by copying the file while the service is stopped)

## Install / upgrade the binary

```
V=v1.4.4; B=https://github.com/cbrgm/gopodder/releases/download/$V
curl -sSLo gopodder $B/gopodder_linux-arm64 && curl -sSLo gopodder.sha256 $B/gopodder_linux-arm64.sha256
cat gopodder.sha256; sha256sum gopodder   # the two hashes must match
chmod +x gopodder && sudo systemctl restart gpodder
```

## AntennaPod setup (each device)

Settings -> Synchronization -> gpodder.net (self-hosted) -> server `https://pod.kimjacobus.com`, then the sync login
(username/password, see the Pi's `~/.config/gpodder/sync-login`). Pick a device name per phone.

## Accounts

The web UI (`/login`) holds an admin account; sync logins are created under "Sync Logins" (`/users`). Self-registration is off.
