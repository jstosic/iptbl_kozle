# Firewall lineage: gx150 → asusP5B → kozle

Source: `~/owncloud/Linux Documentation/2026/Gemini_Migrating-gx150_20261221-1312.pdf` — the full migration chat log
(2,800+ messages). This file distills everything firewall/DNS-relevant that the 2026-12-22 kozle snapshot does not show.

## 1. gx150 era — the WG hub (VirtualBox, **bridged** mode)

LAN `192.168.100.0/24`, hub WG subnet was **10.8.0.0/24** (today's WG on kozle uses 10.9.0.0/24 — subnet changed at migration).
VMs (ns/.48 DNS, Webserver02, home-assistant, nagios) had LAN addresses directly via the VirtualBox bridge; no NAT, no port-forwarding.

WG bridging between LAN and peers needed exactly three kernel/netfilter facts, each learned the hard way:

| Problem found in log | Fix applied on gx150 |
|---|---|
| `ip_forward` off by default | `sysctl net.ipv4.ip_forward=1` |
| FORWARD policy DROP after dist-upgrade killed WG↔LAN | `iptables -A FORWARD -i wg0 -j ACCEPT` ("the Golden Key" in the log) |
| WG peer↔WG peer traffic hairpins the same interface (Lat5300 ↔ kozle-i7 both being wg0 peers) | `iptables -A FORWARD -i wg0 -o wg0 -j ACCEPT` |
| asusP5B refused replies to WG clients (didn't know route to 10.8.0.0/24) | `iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE` — WG→LAN appears as gx150 |

`ufw` inactive throughout; nothing persisted (rules died on reboot — repeatedly re-diagnosed in the log).
The modern kozle equivalents of these are visible in the snapshot: `-i wg0 -o enp4s0 ACCEPT` + reverse-ESTABLISHED, and `-s 10.9.0.0/24,-s 10.10.0.0/24 -o enp4s0 MASQUERADE` — same design, now persisted.

## 2. asusP5B era — docker era at the .1.40 site (192.168.1.0/24)

Full saved state: **`history/asusP5b-rules.v4.saved-2026-04-09`** (131 rules, extracted from the PDF).

Notable for understanding today's kozle rules:

* **Routable-container networks**: two docker bridge networks used real LAN subnets (`192.168.1.8/29`, `192.168.1.200/29`) — containers `.10-.13`, `.202` were directly addressable on the LAN (MySQL `.11`, web `.10/.12/.13`, proxy `.202`).
* **The LDAP precedent**: `-A PREROUTING -p tcp --dport 636 -j DNAT --to 192.168.1.87:636` + matching hairpin `-A POSTROUTING -d 192.168.1.87 --dport 636 -j MASQUERADE`. Built so **mail-server could bind to `ldaps://nerezi.duckdns.org:636`** for authentication. This is the direct ancestor of kozle's `-d 192.168.122.145 --dport 636` FORWARD rule.
* **Hairpin MASQUERADE convention was born here** (docker form): `-A POSTROUTING -s <daddr> -d <daddr> --dport <pub> -j MASQUERADE` — one per published port, guaranteeing the container's reply returns through the host.
* Hostname resolution on that LAN: the **Huawei router's DNS** (no /etc/hosts games) — i.e. client-facing DNS was always a network-level service, which is why Phase 2 only needs to move the pointer, not touch clients' configs one by one.

## 3. kozle migration (Dec 2026) — how the current DNAT convention crystallized

The Home Assistant VM (192.168.122.209, ports 8123/3000) went through three iterations in the log:

1. plain `PREROUTING --dport 8123 DNAT → VM` + `FORWARD ... -m state NEW` — worked from LAN, WG clients failed;
2. WG-scoped variant: `PREROUTING -i wg0 --dport 8123 DNAT → VM` + `FORWARD -i wg0 -o virbr0` — worked from WG, but `nc -zv` from LAN still failed;
3. **final shape (still live today)**: interface-agnostic DNAT + explicit FORWARD accepts + `-A POSTROUTING -d 192.168.122.209 -p tcp --dport 8123 -j MASQUERADE` — "the VM sees traffic from the bridge, not a foreign IP"; deterministic return path regardless of the VM's default gateway.

Everything published on kozle since (mail 25/143/465/993, web .239, nagios 636, HA) follows shape 3, and `netfilter-persistent` finally keeps it across reboots — the chronic gx150-era failure mode, closed.

## 4. Bridge-mode retrospective (why kozle runs full NAT instead)

gx150 bridged every VM; every VM was a LAN device that had to be individually firewalled, DHCP-managed and DNS-registered. The kozle design inverts it: **VMs invisible behind virbr0; only kozle:port is addressable; DNAT+hairpin is the single publish mechanism; one dnsmasq serves WG.** The cost is exactly one rule pair per service — and the benefit is the `192.168.122.0/24` fleet can move/restart without touching the router. Phase 2 (see `../phase2-dns-plan.md`) deliberately continues this pattern instead of reverting to the old bridged-DNS-VM idea; the only surviving bridge use is the plain `br0`-less WG→LAN *routing*, already present.

## 5. DNS lineage recap (ties into Phase 2)

| Era | DNS server | Clients learned it from |
|---|---|---|
| gx150/VirtualBox | `ns` VM, 192.168.100.48, listen-only-LAN, recursion ACL 192.168.100.x | router DHCP option; zone `ris.mk` + broken-name reverse zone |
| asusP5B site | Huawei router DNS | router DHCP |
| today (kozle) | `ns` VM NAT-only 192.168.122.162 (fixed: listen-on any, DNSSEC off, reverse zone renamed); WG clients: dnsmasq on 10.9.0.1 with host-records | WG = dnsmasq (done); LAN = **pending Phase 2 DNAT → .73** |
