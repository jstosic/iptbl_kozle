# kozle firewall & DNS-path archive

**Snapshot date:** 2026-12-22, refreshed **2026-12-30** (see `raw/snapshot-timestamp.txt`) — dumps now include Phase-2 DNS DNATs, the 636 replica RETURN rule **and the `.74` Nerezi front-door** (see `history/2026-12-30-frontdoor-74.md`)
**Host:** `kozle` — Ubuntu 24.04, LAN `enp4s0` = 192.168.100.73/24 (DHCP, gw .1), WireGuard `wg0` = 10.9.0.1/24, libvirt NAT `virbr0` = 192.168.122.1/24, second NIC `enp3s0` (DHCP, unused for services).

Purpose: complete point-in-time documentation of all iptables/firewall/DNS-relevant state on kozle, **taken before the DNS-published-via-DNAT change (Phase 2)**, so changes can be reviewed against a known-good baseline and rolled back.

## Repository map

| Path | Content |
|---|---|
| `raw/iptables-save.txt` | live IPv4 ruleset (`iptables-save`), iptables-nft (nftables backend) |
| `raw/ip6tables-save.txt` | live IPv6 ruleset (essentially empty: policies ACCEPT + libvirt masquerade only) |
| `raw/nft-ruleset.txt` | native `nft list ruleset` view of the same |
| `raw/interfaces-and-routes.txt` | interfaces, addresses, routes |
| `raw/listeners-all.txt` | `ss -lntup` — every listening socket with owning process |
| `raw/dns-resolution-state.txt` | `resolvectl status` — how the HOST itself resolves |
| `raw/sysctl-net.txt` | forwarding + bridge-nf facts |
| `raw/snapshot-timestamp.txt` | dump timestamp |
| `config/rules.v4.on-disk` | persisted rules: `/etc/iptables/rules.v4` (root-owned on host, archived here) |
| `config/etc-iptables-copy/` | `rules.v4` + `rules.v6` as on disk |
| `config/persistence.txt` | which mechanism persists the rules + what runs at boot |
| `config/nftables.conf` | native nft config file (`/etc/nftables.conf`) |
| `config/libvirt-net-default.xml` | `virsh net-dumpxml default` — source of the LIBVIRT_* rules |
| `config/netplan.yaml` | both netplan files (DHCP only — no secrets) |
| `config/dnsmasq-wg/` | the WireGuard DNS: `dnsmasq-wireguard.service` + `/etc/dnsmasq-wireguard.conf` + libvirt's own dnsmasq facts |
| `config/packages.txt` | relevant package versions |
| `history/gx150-asusp5b-firewall-history.md` | **lineage of every current rule** — gx150 bridged/WG-hub era, asusP5B docker era, how today's DNAT+hairpin convention formed (distilled from the migration PDF) |
| `history/asusP5b-rules.v4.saved-2026-04-09` | asusP5B's full persisted ruleset (predecessor of kozle's, extracted from the PDF) |
| `phase2-dns-plan.md` | DNS-VM publish via DNAT — **APPLIED** (LAN part) 2026-12-22 |
| `history/2026-12-30-frontdoor-74.md` | **`.74` front-door** — flat LAN reaches the Nerezi sites via DNAT into the WG tunnel; + netplan consolidation, ufw-unit disable |
| `history/2026-12-22-ldap-replica-return.md` | **636 RETURN rule** — LDAP replica freed from the blanket DNAT (backup made real) |

## Who owns which rules

Rules come from three independent writers; the custom ones are only a small fraction:

1. **Docker** — `DOCKER*` chains. Rebuilt from live containers at every docker daemon start.
2. **libvirt** — `LIBVIRT_*` chains (per virtual network, 6 nearly-identical copies because the `default` network XML has been redefined over time). Source of truth: `config/libvirt-net-default.xml`. libvirt installs these via its own network activation, **not** persisted in `/etc/iptables`.
3. **Custom (yours)** — the actual hand-maintained rules:

| Table/Chain | Rule | Purpose |
|---|---|---|
| `filter INPUT` | `-p tcp --dport 25 -j ACCEPT` | accept SMTP to host (then DNAT→mail VM) |
| `filter FORWARD` | `-d 192.168.122.104 --dport 25,465,993,143 -j ACCEPT` | publish mail-server VM |
| `filter FORWARD` | `-m state RELATED,ESTABLISHED -j ACCEPT` | return traffic |
| `filter FORWARD` | `-d 192.168.122.145 --dport 636 -j ACCEPT` | LDAPS 636 — lineage: mail-server's LDAP auth (asusP5B: 636→192.168.1.87, see `history/`); current .145 lease is the nagios VM |
| `filter FORWARD` | `-i wg0 -o enp4s0 -j ACCEPT` / `-i enp4s0 -o wg0 -m conntrack ESTABLISHED -j ACCEPT` | WG→LAN routing |
| `nat PREROUTING` | `enp4s0 --dport 25 → 192.168.122.104:25` | mail from WAN/LAN |
| `nat PREROUTING` | `--dport 8123,3000 → 192.168.122.209` | Home Assistant |
| `nat PREROUTING` | `--dport 80,443 → 192.168.122.239` | (published web VM) |
| `nat PREROUTING` | `-d 172.x.0.y ! -i br-... -j DROP` (9 rules) | hardening: docker containers reachable only via their published port, incl. SearXNG `127.0.0.1:7684` loopback-only guard |
| `nat PREROUTING` | `-i enp4s0 / -i wg0  -d 192.168.100.73 --dport 53 → 192.168.122.162:53` (+ MASQUERADE + FORWARD accepts) | publish the DNS VM (Phase 2 — see `phase2-dns-plan.md`) |
| `nat PREROUTING` | `-d 192.168.1.87 --dport 636 -j RETURN` (directly above the blanket 636 DNAT) | LDAP backup: replica-bound traffic skips the master rewrite — see `history/2026-12-22-ldap-replica-return.md` |
| `nat POSTROUTING` | `-d 192.168.122.<x> --dport <p> -j MASQUERADE` (one per published port) | **hairpin convention**: LAN→kozle:port→VM connections arrive with kozle as source, so the VM's reply always returns through kozle (no asymmetric routing) |
| `nat POSTROUTING` | `-s 10.9.0.0/24,10.10.0.0/24 -o enp4s0 -j MASQUERADE` | WG clients → LAN appear as .73 |
| `nat POSTROUTING` | `-s 192.168.1.0/24 -d 192.168.100.0/24 -o enp4s0 -j MASQUERADE` | remote site (1.40) → LAN |
| `nat PREROUTING` | `-d 192.168.100.74 --dport 80,443 → 192.168.1.40` (+`POSTROUTING` MASQUERADE `-o wg0`) | **`.74` front-door (2026-12-30)**: flat LAN → Nerezi sites — see `history/2026-12-30-frontdoor-74.md` |

**Chains/policies:** filter/nat all `ACCEPT` by default — the FORWARD accepts are allow-listing only because of `state RELATED,ESTABLISHED` + the explicit port rules working *with* the DNAT, not a deny wall. There is **no** ufw (leftover init unit disabled 2026-12-30 — it flushed iptables at boot), no nftables.service (disabled), no if-up.d firewall scripts, no fail2ban unit.

## Persistence mechanism

* `netfilter-persistent.service` — **enabled**; loads `/etc/iptables/rules.v4` + `rules.v6` at boot (saved on **2026-12-22**; earlier baseline 2026-10-24).
* After any live `iptables -I/-A`, persist with `sudo netfilter-persistent save` (rewrites those files).
* **Known drift (expected):** live vs on-disk differ only inside `DOCKER*` chains — containers added after 2026-10-24 (e.g. SearXNG `7684→172.17.0.2:8080`) and one container-port swap (80↔8080 on `br-5e6e3d898356`). Docker re-adds its live state regardless of what was saved, so this drift is harmless.
* libvirt rules are re-applied by libvirt on VM/network start, also outside netfilter-persistent.

## DNS picture today (baseline facts for Phase 2)

* **Port 53 listeners** (`raw/listeners-all.txt`): `127.0.0.53/54` systemd-resolved (host stub), `192.168.122.1` libvirt dnsmasq (NAT VMs), `10.9.0.1` **dnsmasq-wireguard** (WG clients). **Nothing listens on 192.168.100.73:53** — a DNAT there captures only traffic that would otherwise be refused.
* Host itself resolves via systemd-resolved → `192.168.100.1` (router). Locally-generated queries never traverse `PREROUTING`, so host resolution is untouched by the plan.
* `dnsmasq-wireguard.service` (/etc/dnsmasq-wireguard.conf): listens `10.9.0.1:53` only, upstream `1.1.1.1`/`9.9.9.9`, plus local `host-record`s (`ris.mk→.73`, `nerezi.duckdns.org`, `nerezi.ris.mk`, `hausertst.ris.mk` → 192.168.1.40). dnsmasq answers host-records locally **before** any conditional forwarding — those names keep working after Phase 2.
* `net.ipv4.ip_forward=1` ✓.
* `br_netfilter` is **not loaded** (sysctl paths absent) — corrected during this audit: bridged-VM traffic currently does NOT traverse iptables FORWARD. (Irrelevant to Phase 2 DNAT design, noted for completeness.)
* The DNS VM itself: KVM guest `dns` (bind 9.10.3, zone `ris.mk` + `100.168.192.in-addr.arpa`) at `192.168.122.162`, NAT-only, `allow-recursion` includes `192.168.122.0/24` — every DNAT'ed/hairpinned query arrives from `192.168.122.1` and is accepted.

## How to re-generate the raw dumps

```bash
sudo bash -c '
D=/tmp/iptbl-docs-new; mkdir -p $D/{raw,config}
date -Is > $D/raw/snapshot-timestamp.txt
iptables-save  > $D/raw/iptables-save.txt
ip6tables-save > $D/raw/ip6tables-save.txt
nft list ruleset > $D/raw/nft-ruleset.txt
ip -br addr > $D/raw/interfaces-and-routes.txt; ip route >> $D/raw/interfaces-and-routes.txt
ss -lntup > $D/raw/listeners-all.txt
resolvectl status > $D/raw/dns-resolution-state.txt
sudo cp -a /etc/iptables $D/config/
virsh net-dumpxml default > $D/config/libvirt-net-default.xml
cat /etc/netplan/*.yaml > $D/config/netplan.yaml
cp /etc/dnsmasq-wireguard.conf $D/config/
'
```
