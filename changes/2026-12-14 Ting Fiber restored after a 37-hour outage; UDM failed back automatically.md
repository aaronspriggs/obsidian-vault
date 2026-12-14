---
date: 2026-12-14
type: fix
system:
- '[[UniFi (UDM Pro)]]'
project: '[[Bring Ting Fiber 2000 online as a second WAN on the UDM Pro]]'
---

## What changed

Ting Fiber (WAN2, port 10) was down from **2026-12-13 02:28:28 UTC to 2026-12-14 16:00:48 UTC, 37 h 32 min** (the UDM's own count: 135,140 s). The ONT showed loss of optical signal throughout (PON off, ALARM red), and a fiber reseat and ONT power-cycle did not help. Ting escalated it to its infrastructure partner (Ting case 20068328). On 2026-12-14 a Ting crew **re-spliced the outside fiber line** (Aaron), so the cause was a fault in the drop outside the house, not the UDM, module, Cat6a or ONT.

CenturyLink (WAN1) carried all traffic for the whole outage. At 16:00:50-51 UTC the UDM raised NETWORK_WAN_RESTORED_2 and NETWORK_RETURNED_FROM_BACKUP_WAN_2 ("WAN2 (Ting Fiber) on port 10 is restored after failing over to WAN1 (CenturyLink)") and moved back to Ting on its own. Nothing on the UDM was changed. This is the first observed **automatic fail-back**, so the failover pair works in both directions as configured.

## Why

Recorded so the outage length and cause are on file for the Ting line's reliability, and so the fail-back behaviour no longer counts as untested.

## How to verify

Read live 2026-12-14 ~16:15 UTC:

- `unifi-api /proxy/network/api/s/default/stat/device`: UDM `uplink` eth9 at 10000 Mbps; `last_wan_status` WAN and WAN2 both online; `wan2` up, 10G full duplex.
- `unifi-api /proxy/network/v2/api/site/default/wan/WAN2/isp-status`: the two restore alerts above; WAN2 5-minute buckets show downtime through the 16:00 bucket and up from 16:05, latency 1-2 ms; 24 h uptime 71 % (the outage tail).
- The ClaudeCode VM egresses as AS32133 Ting Fiber (ipinfo.io), on the same public IP the WAN2 lease shows.
- `vpn.thespriggs.com` resolves to that same IP (1.1.1.1), so DDNS is current.
- `http://<Ting IP>:32400/identity` from the LAN returns 200, i.e. the Plex forward on WAN2 answers through hairpin NAT. This doesn't prove reachability from outside; Plex's own Remote Access page is the check for that.

## Rollback

None; nothing was changed.
