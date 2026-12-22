# 636 LDAP publish refinement (APPLIED 2026-12-22 evening): the replica escapes the blanket DNAT

> **Status:** applied live + persisted (`netfilter-persistent save`). Pre-change on-disk backup on kozle: `/root/rules.v4.bak-20261222`.
> Live `nat PREROUTING` order now: **#10** `-d 192.168.1.87 -p tcp --dport 636 -j RETURN`, **#11** the old blanket `--dport 636 → 192.168.122.145:636`.
> Related VM-side change (documented here for completeness): ownCloud VM `192.168.122.81` got `s10ldap_host = ldaps://192.168.1.87` (was `ldaps://77.28.102.107`); previous full `s10*` config saved on that VM at `/home/jovan/s10-backup-20261222.txt`.

## Problem

The blanket publish rule `--dport 636 -j DNAT --to 192.168.122.145:636` matches on **port only**.
Everything routed *through* kozle toward port 636 — whatever its destination address — had its
destination rewritten to the **master** slapd (nagios VM). Consequences, all verified live:

* ownCloud VM (kozle): LDAP backend `s10` pointing at `ldaps://192.168.1.87` **or** `ldaps://77.28.102.107`
  both answered with the master cert (serial `BEBA…`) → "backup LDAP" was decorative; master failure meant total login failure.
* Keycloak (kozle docker, `ris` + `master` realms): `connectionUrl = ldaps://192.168.122.145:636 ldaps://192.168.1.87:636`
  — the failover URL also silently landed on the master.
* phpldapadmin on the nagios VM: the "Mirror (192.168.1.87)" server entry actually browsed the master.

Evidence method (reusable): TLS **certificate serial** of what answers (master `BEBA30E54BDF637E`, CN `nagios64.duckdns.org`
vs replica `AE69C6CDA7C72C8F`, CN `mail.datamajoris.com`), plus `tcpdump -i any` on kozle: VM→`.107:636` SYNs appear
only on `virbr0`/`vnet2` (0 on WAN `enp4s0`, RTT 0.3 ms) while the control VM→`.107:443` demonstrably leaves via `enp4s0`.
DNAT rewrites both directions, so applications see a perfectly "normal" connection to the address they dialed.

## Change

```bash
sudo iptables -t nat -I PREROUTING 10 -d 192.168.1.87 -p tcp --dport 636 -j RETURN
sudo netfilter-persistent save
```

`RETURN` = "leave the packet untouched, exit PREROUTING" — placed directly **above** the blanket DNAT so
replica-bound traffic skips the rewrite. The rule is scoped by **destination**: clients dialing kozle's
public IP (`.91`) or the home hairpin (`.107`) carry other destination addresses and still reach the master exactly as before.

## Verified after change

| Path | Before | After |
|---|---|---|
| ownCloud VM → `192.168.1.87:636` | master `BEBA` (hijacked) | **replica `AE69`**, CSN current, agent-bind + login filter OK |
| Keycloak container → `192.168.1.87:636` | master `BEBA` | **replica `AE69`** (truststore already contains both CAs) |
| ownCloud VM / Keycloak → `122.145:636` | master | master `BEBA` — unchanged |
| WAN `62.162.162.91:636` | master | master `BEBA` — unchanged |
| WAN/hairpin `77.28.102.107:636` | replica | replica `AE69` — unchanged |
| Nagios-VM phpldapadmin "Mirror" | master (disguised) | **genuine replica** |
| master vs replica `contextCSN` | identical | identical to the microsecond (sync alive) |

## Rollback

```bash
sudo iptables -t nat -D PREROUTING -d 192.168.1.87 -p tcp --dport 636 -j RETURN
sudo netfilter-persistent save
# or full restore of the pre-change file:
sudo iptables-restore < /root/rules.v4.bak-20261222 && sudo netfilter-persistent save
# ownCloud VM: sudo -u www-data php /var/www/owncloud/occ config:app:set user_ldap s10ldap_host --value "ldaps://77.28.102.107"
```
