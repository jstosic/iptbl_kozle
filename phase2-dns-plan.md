# Phase 2 (APPLIED 2026-12-22 — LAN part only): publish the DNS VM via kozle

> **Status:** Sections A (LAN DNAT) + D applied and persisted (`netfilter-persistent`, 6 rules → rules.v4).
> **Section B (dnsmasq/WG) and router DNS changes: SKIPPED by owner decision** — router DNS for LAN and
> dnsmasq for WG remain the network's active DNS; the DNS VM is **opt-in** via `192.168.100.73:53`.
> autostart of the dns VM: OFF (manual `virsh start dns`).
> Verified: FORWARD rules #1-2 (before DOCKER-USER); HA/8123 + 465 publishes healthy through FORWARD;
> virbr0-sourced queries correctly NOT captured (refused, by design); host resolution via router untouched.
> Pending: end-to-end query from a physical LAN client (run `nslookup ris.mk 192.168.100.73` on a LAN PC).
> **Follow-up 2026-12-22 (same day):** asusP5B (192.168.1.40) tested — its WG site-link traffic arrives
> with source `10.10.0.1` (hub subnet), not `192.168.1.0/24`; rules #14/15 re-scoped to `-s 10.10.0.0/24`
> and verified end-to-end from asusP5B: `ris.mk→.73`, PTR `.48→ns.ris.mk`, recursion OK. Live PREROUTING
> now carries 4 DNAT rules for 53: `-i enp4s0` (LAN, unscoped src) + `-i wg0 -s 10.10.0.0/24` (asusP5B site).
> Note: `192.168.1.0/24`-sourced rules were dropped — that subnet never actually arrives on wg0.
> **Second follow-up (same day):** Lat5300 (roaming WG client, src 10.9.0.x) tested → refused; the wg0
> pair was then widened to ANY source arriving via wg0 (tunnel = trust boundary), covering 10.9.0.0/24
> roaming peers as well. Final shape: `-i enp4s0` + `-i wg0`, both unscoped by source, persisted.

Goal: LAN + WG clients use the `dns` KVM VM (bind9, `192.168.122.162`, NAT-only) as resolver.
Address retired: ~~192.168.100.48~~ (no router reservation exists; .48 may get leased from the pool — not reused).

**Network DNS target going forward: `192.168.100.73:53`** (LAN) — WG clients change nothing at all.

## A. LAN path — DNAT on kozle (matches existing mail/HA rule style)

```bash
# 1. capture queries addressed to kozle:53 from the LAN (nothing listens there today)
sudo iptables -t nat -A PREROUTING -i enp4s0 -p udp -d 192.168.100.73 --dport 53 \
  -j DNAT --to-destination 192.168.122.162:53
sudo iptables -t nat -A PREROUTING -i enp4s0 -p tcp -d 192.168.100.73 --dport 53 \
  -j DNAT --to-destination 192.168.122.162:53

# 2. hairpin MASQUERADE (same convention as every published VM port)
sudo iptables -t nat -A POSTROUTING -d 192.168.122.162/32 -p udp --dport 53 -j MASQUERADE
sudo iptables -t nat -A POSTROUTING -d 192.168.122.162/32 -p tcp --dport 53 -j MASQUERADE

# 3. FORWARD accepts (cosmetic today — policy ACCEPT — but explicit, like the mail/636 rules)
sudo iptables -I FORWARD 1 -p udp -d 192.168.122.162 --dport 53 -j ACCEPT
sudo iptables -I FORWARD 1 -p tcp -d 192.168.122.162 --dport 53 -j ACCEPT

# 4. persist (netfilter-persistent, enabled — rewrites /etc/iptables/rules.v4)
sudo netfilter-persistent save
```

Why host-DNS is not disturbed: locally-generated queries skip PREROUTING, replies to kozle's
own queries carry ephemeral dports, and the rule matches `-d .73 --dport 53` only.
WG clients querying 10.9.0.1:53 hit the existing dnsmasq, not these rules.

## B. WG path — one line in the existing dnsmasq (zero WG-client changes)

`/etc/dnsmasq-wireguard.conf`, appended:

```
# ris.mk zone served by the internal DNS VM (host-records above still win for exact names)
server=/ris.mk/192.168.122.162
server=/100.168.192.in-addr.arpa/192.168.122.162
```

then `sudo systemctl reload dnsmasq-wireguard` (ExecStartPre `--test` protects from bad config on restart; `systemctl restart` is the safe form).

Effect for WG clients: `ubuser01.ris.mk`, PTR `100.168.100.48` etc. answered by bind;
`nerezi.ris.mk`, `hausertst.ris.mk`, apex `ris.mk` keep their fast local host-record answers;
everything else still goes upstream as today.

## C. VM-side: nothing

bind `listen-on any`, `allow-recursion trusted ∋ 192.168.122.0/24`; all queries arrive from
`192.168.122.1` thanks to the hairpin MASQUERADE. Zone data unchanged (2018-era records,
known-stale entries like `ugdfi.duckdns.org→.49` accepted for backup role).

## D. Decision pending with this plan

`virsh autostart dns` — ON (DNS back after kozle reboot) or OFF (start manually)?

## Verification matrix (after apply)

```bash
# from kozle
dig @192.168.100.73 ris.mk +short                  # -> 192.168.100.9
dig @192.168.100.73 google.com +short              # recursion via bind
dig @192.168.100.73 -x 192.168.100.48 +short       # -> ns.ris.mk
# host's own resolution must be unchanged
resolvectl query example.org
# from a LAN client:  nslookup ris.mk 192.168.100.73
# from a WG peer (no config change): nslookup ubuser01.ris.mk  → via dnsmasq->bind
# from WG peer, non-zone name still upstream: nslookup example.org
```

## Rollback

```bash
sudo iptables -t nat -D PREROUTING -i enp4s0 -p udp -d 192.168.100.73 --dport 53 -j DNAT --to-destination 192.168.122.162:53
sudo iptables -t nat -D PREROUTING -i enp4s0 -p tcp -d 192.168.100.73 --dport 53 -j DNAT --to-destination 192.168.122.162:53
sudo iptables -t nat -D PREROUTING -i wg0 -p udp -d 192.168.100.73 --dport 53 -j DNAT --to-destination 192.168.122.162:53
sudo iptables -t nat -D PREROUTING -i wg0 -p tcp -d 192.168.100.73 --dport 53 -j DNAT --to-destination 192.168.122.162:53
sudo iptables -t nat -D POSTROUTING -d 192.168.122.162/32 -p udp --dport 53 -j MASQUERADE
sudo iptables -t nat -D POSTROUTING -d 192.168.122.162/32 -p tcp --dport 53 -j MASQUERADE
sudo iptables -D FORWARD -p udp -d 192.168.122.162 --dport 53 -j ACCEPT
sudo iptables -D FORWARD -p tcp -d 192.168.122.162 --dport 53 -j ACCEPT
sudo netfilter-persistent save
# dnsmasq: remove the two server= lines, restart dnsmasq-wireguard
# emergency full restore: sudo iptables-restore < config/rules.v4.on-disk   (this archive; docker/libvirt rules re-add themselves)
```
