# OnlyOffice Document Server — deployment on kozle (2026-12-24)

Replaces the old gx150 VirtualBox VM ("Ubuntu Server 18.04 office", DS 5.5.1,
bridged http, JWT off). The VDI stays untouched on kozle as archive at
`/disk3/Backup/Virtuelki/Kozle/Ubuntu Server 18.04 office/`.
Old VM was NOT converted: its DS 5.5.1 is incompatible with the current
ownCloud apps (4.1.3 / 10.0.0 require DS 7.x+), and DS is stateless —
documents live in ownCloud, the docserver keeps only temp caches.

## Architecture

Browser (LAN/WG) ──https://ris.mk/onlyoffice──▶ kozle Apache ──http──▶ container :8082
ownCloud kozle (.81) ──http://192.168.122.1:8082 (inner-url, direct)──▶ container
ownCloud nerezi (.40 container) ──https://ris.mk/onlyoffice via wg0──▶ kozle Apache

- Docker: `~/dockerapp/onlyoffice/docker-compose.yml`, project `onlyoffice`,
  image `onlyoffice/documentserver:8.3`, `restart: unless-stopped`
  (docker.service is enabled → survives kozle reboot = autostart).
- Binds ONLY `127.0.0.1:8082` (Apache) + `192.168.122.1:8082` (virbr0, for the
  KVM ownCloud VM). Never exposed on LAN/WAN. No new iptables rules.
- Named volumes: `oo_data oo_log oo_db oo_redis oo_rabbit`.
- Secrets in `.env` (chmod 600): `JWT_SECRET` (shared with both ownCloud apps),
  `DS_VERSION` pin.

## Apache (ris.mk vhost, kozle)

Block inserted in `/etc/apache2/sites-enabled/ris.mk-le-ssl.conf` before
`RewriteEngine on`; backup of previous version: `*.bak-20261224-office`.
- `<LocationMatch ^/onlyoffice(/|$)>` gated with the same `Require ip` set as
  owncloud, plus `192.168.122.0/24` (for the .81 VM if it ever calls the
  public path; normally it uses inner-url).
- `ProxyPass /onlyoffice/ → http://127.0.0.1:8082/`, `timeout=3600` (long-lived
  sockets), `RequestHeader set X-Forwarded-Proto https` (so DS emits wss://),
  `mod_proxy_wstunnel` enabled — Apache 2.4.58 auto-upgrades websockets
  (co-editing) through a plain ProxyPass.

## JWT — ENABLED (old VM had it off)

- Container: `JWT_ENABLED=true`, `JWT_HEADER=Authorization`, secret = `.env`.
- Both ownCloud apps: `jwt_enabled=1` + same secret.
- Verified: signed CommandService call passes (error:1 = command unknown),
  wrong/missing secret → error:6 (rejected).

## Address filtering — the landmine

DS 8.x blocks fetching from private IPs by default; `ris.mk` resolves to
`192.168.100.73`, so the first doc open would fail with a download error.
Fixed declaratively via env `ALLOW_PRIVATE_IP_ADDRESS=true` (rendered into
local.json at container start — editing local.json in-container does NOT
survive recreate).

## Split-DNS pin on asusP5B (nerezi)

asusP5B resolved `ris.mk` → public 62.162.162.91; its hairpin loop arrives at
kozle SNAT'd to the public IP → 403 (outside the gate). Added to `/etc/hosts`:
`192.168.100.73 ris.mk  # pinned for OnlyOffice docserver calls (kozle Apache)`.
Now .40 (and its owncloud_new container) reach the proxy over wg0 with src
10.10.0.1 = inside the gate. Subdomains (radio.ris.mk, hausertst.ris.mk served
locally on .40) are unaffected. Consequence: nerezi server-side docserver calls
require the WG link up (as everything else at that site).

## ownCloud app configs

- kozle (.81, core 10.3.2, app 4.1.3): docserver-url=https://ris.mk/onlyoffice,
  docserver-inner-url=http://192.168.122.1:8082, jwt_enabled=1, jwt_secret.
- nerezi (owncloud_new, core 10.11, app 10.0.0 via `occ market:install
  onlyoffice`): docserver-url=https://ris.mk/onlyoffice, jwt_enabled=1,
  jwt_secret. NOTE: app 10.x config keys assumed same as 4.x (verified readable
  via occ); final proof = browser test (open doc from Files).

## Verified (CLI)

- Container healthy; `/healthcheck` = true via both binds.
- https://ris.mk/onlyoffice/healthcheck = true from asusP5B over WG; .81 →
  inner direct = true; proxy root = 302→web-apps (from .81 and .40).
- Gate: request from 127.0.0.1 → 403 (intended).
- JWT discrimination test (see above).

## NOT yet verified (browser)

Open a .docx from both ownClouds, ideally two windows co-editing — proves the
websocket tunnel through Apache and the app-level handshake. If nerezi app 10.x
misbehaves, inspect its actual config keys: `docker exec -u www-data
owncloud_new occ config:list onlyoffice`.

## Ops

- Logs: `docker logs onlyoffice-documentserver`; app logs in volume `oo_log`
  (`docker exec onlyoffice-documentserver tail -f /var/log/onlyoffice/documentserver/docService/out.log`).
- Upgrade: set `DS_VERSION` in `.env` (or edit compose),
  `docker compose pull && docker compose up -d`. DB/config in volumes persists.
- Rollback: `docker compose down` + comment out the Apache block (or restore
  `*.bak-20261224-office`), `rm /etc/hosts` line on .40, reset both app configs
  with `occ config:app:delete onlyoffice <key>`.
- Cleanup candidates (not urgent): the old office VDI archive decision — keep
  as-is or delete `/disk3/Backup/Virtuelki/Kozle/Ubuntu Server 18.04 office/`.
