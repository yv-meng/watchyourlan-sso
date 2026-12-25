# WatchYourLAN Device Monitor (watchyourlan-sso)

TOS 7 Deb application (iframe / `.sock`): a TOS-authenticated gateway, access-audit portal and
webhook event bridge for WatchYourLAN.

## Integration points

- **TOS authentication**: platform `Cookie` + `X-Csrf-Token` headers required (HTTP 401 otherwise).
- **Upstream health probe**: `GET /api/status` probes the configured upstream WatchYourLAN
  `/api/` endpoint (default `http://127.0.0.1:8840`).
- **Webhook bridge**: `POST /v2/proxy/watchyourlan-sso/api/webhook` normalizes WatchYourLAN event
  payloads (`type`/`action` or `event` strings; `host`/`device`/`data` blocks):
  - hosts: `host-discovered`/`host-online`/`host-updated` (low), `host-offline`/`host-deleted`/`host-error` (high),
    `host-event` (medium)
  - ports: `port-opened`/`port-closed` (medium)
  - scans: `scan-completed`/`scan-started` (low), `scan-failed` (high)
  - users / auth: `user-created`/`user-updated` (medium), `user-deleted`/`login-failed` (high), `login-success` (low)
- **Audit**: `GET /api/audit` records access and normalized webhook events (JSONL, 2 MB rotation).

## Build / test

```bash
python3 gateway-kit/generate.py --app=watchyourlan-sso --name="WatchYourLAN Device Monitor" \
  --adapter=watchyourlan --upstream=http://127.0.0.1:8840 \
  --repo=https://github.com/yv-meng/watchyourlan-sso --version=1.0.0
python3 test_deb_local.py watchyourlan-sso <work_dir>
```

## Runtime permissions

| Permission / path | Purpose |
|---|---|
| Unix socket `/var/api/watchyourlan-sso.sock` | TOS platform proxy |
| `/usr/local/watchyourlan-sso/data`, `logs` | config + audit logs |
| system user/group `watchyourlan-sso` (created by postinst) | isolated runtime |
| Shared Folder: None | no shared folders used |
