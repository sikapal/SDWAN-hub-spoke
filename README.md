# SD-WAN Hub-and-Spoke Lab with pfSense and IPsec

A multi-site SD-WAN built entirely with free tools: one headquarters (hub), two branches (spokes), two ISPs per site and redundant IPsec tunnels. Links are monitored continuously, and traffic fails over automatically to the backup ISP within seconds, then returns when the primary recovers.

Built for my engineering thesis on a hybrid SD-WAN architecture for a multi-branch organization (CNPS, Cameroon).

## Architecture

```
                        +------------------------+
                        |   pfSense HQ (hub)     |
                        |   LAN 192.168.10.0/24  |
                        +---+----------------+---+
                     ISP1   |                |   ISP2
               100.64.1.2   |                |   100.64.2.2
                        +---+----------------+---+
                        |  INTERNET (simulated)  |
                        |  ISP1 + ISP2 routers   |
                        | 8.8.8.8 1.1.1.1 9.9.9.9|
                        +---+----+--------+----+-+
                 ISP1-B1    |    | ISP2-B1|    | ISP1-B2 / ISP2-B2
                        +---+----+--+  +--+----+---+
                        | pfSense B1 |  | pfSense B2 |
                        | .20.0/24   |  | .30.0/24   |
                        +------------+  +------------+

  Overlay: each branch has 2 IPsec VTI tunnels to the HQ
    tunnel A over ISP1 (Tier 1)  |  tunnel B over ISP2 (Tier 2)
  Branch-to-branch traffic transits through the hub.
```

| Site | LAN | WAN (ISP1) | WAN2 (ISP2) | Tunnels |
| --- | --- | --- | --- | --- |
| HQ | 192.168.10.0/24 | 100.64.1.2/30 | 100.64.2.2/30 | VTI_B1_A/B, VTI_B2_A/B |
| B1 | 192.168.20.0/24 | 100.64.1.6/30 | 100.64.2.6/30 | VTI_HQ_A/B |
| B2 | 192.168.30.0/24 | 100.64.1.10/30 | 100.64.2.10/30 | VTI_HQ_A/B |

| Tunnel | Underlay | Tunnel subnet |
| --- | --- | --- |
| B1-A | HQ ISP1 to B1 ISP1 | 10.0.1.0/30 |
| B1-B | HQ ISP2 to B1 ISP2 | 10.0.2.0/30 |
| B2-A | HQ ISP1 to B2 ISP1 | 10.0.3.0/30 |
| B2-B | HQ ISP2 to B2 ISP2 | 10.0.4.0/30 |

## Technologies

pfSense CE 2.7.2 (FreeBSD 14) · VMware Workstation 17 · IPsec IKEv2 / ESP · Routed VTI · Gateway Groups · dpinger · Policy-Based Routing · NAT · Alpine Linux · VirtualBox (VBoxManage)

## How failover works

1. **Detection:** dpinger sends ICMP probes every 500 ms to a monitor IP beyond each gateway (8.8.8.8 for ISP1, 1.1.1.1 for ISP2, the far tunnel end for each VTI) and averages loss and latency over 5 s.
2. **Decision:** gateway groups rank links in tiers. When loss exceeds 10% (or latency 200 ms), the Tier 1 member is excluded and Tier 2 takes over.
3. **Switching:** policy-based firewall rules send traffic to the group's active member; states on the failed gateway are killed so sessions move immediately.
4. **Recovery:** IKEv2 Dead Peer Detection, Restart/Reconnect and Phase 2 keep-alives bring tunnels back after the link returns.

Two layers fail over independently:

| Layer | Groups | Tier 1 | Tier 2 |
| --- | --- | --- | --- |
| Underlay (Internet) | WAN_FAILOVER | ISP1 | ISP2 |
| Overlay (site-to-site) | VPN_B1, VPN_B2, VPN_HQ | Tunnel A | Tunnel B |

## Repository contents

| File | Content |
| --- | --- |
| `README.md` | This overview |
| `config.yml` | Full reference configuration: VMware networks, VMs, interfaces, gateways, monitoring, groups, static routes, IPsec P1/P2, firewall rules, NAT, clients and test scenarios |

`config.yml` documents the settings applied through the pfSense web interface. It is not an import file: pfSense stores its configuration in `config.xml` (*Diagnostics > Backup & Restore*). Pre-shared keys and passwords are not included.

## Requirements

- Windows host with Intel VT-x enabled, 8 GB RAM (the lab uses about 3.5 GB)
- VMware Workstation 17
- pfSense CE 2.7.2 disk or ISO (a VirtualBox disk can be converted with `VBoxManage clonemedium disk pfsense.vdi pfsense.vmdk --format VMDK`)
- Alpine Linux virtual ISO for the branch test PCs

## Build overview

1. **Environment:** create VMnet1/2/3 (host-only, no DHCP) and six LAN Segments (ISP1, ISP2, ISP1-B1, ISP2-B1, ISP1-B2, ISP2-B2).
2. **INTERNET VM:** six /30 links, IP aliases 8.8.8.8, 1.1.1.1, 9.9.9.9 on Localhost, packet filtering disabled.
3. **Underlay on each firewall:** WAN and WAN2 with bogon/private blocking disabled, gateway monitoring (probe 500 ms, loss interval 1000 ms, time period 5000 ms), group WAN_FAILOVER, LAN rule through the group, state killing on gateway failure.
4. **Pin tunnels to their ISP:** a /32 static route to each remote WAN address through the matching gateway.
5. **IPsec:** IPsec Filter Mode = assigned interfaces; IKEv2, AES-256, SHA-256, DH 14, DPD 10 s / 5; Phase 2 in Routed (VTI) mode with PFS 14 and keep-alive.
6. **Overlay:** assign the VTI interfaces, tune their monitoring, create VPN groups, add an "Allow tunnel" rule on every VTI tab on both ends.
7. **Routing:** LAN rules to the remote sites through the VPN groups, above the Internet rule; on the HQ, transit rules on the VTI tabs plus return routes for 192.168.20.0/24 and 192.168.30.0/24.
8. **Clients:** static IPs on the Alpine PCs; routes and an ICMP firewall rule on the Windows host.

Every value is in `config.yml`.

## Testing

Run continuous probes, then cut a link by unchecking *Connected* on the matching adapter of the INTERNET VM:

```
ping 192.168.20.10 -t -w 1000    # HQ to B1 through the overlay
ping 9.9.9.9 -t -w 1000          # HQ Internet
ping 192.168.30.10               # from PC-B1: B1 to B2 through the hub
```

With `-w 1000`, each lost request is about one second of interruption.

| # | Scenario | Expected result |
| --- | --- | --- |
| 1 | Normal operation | All gateways Online, traffic on tunnels A |
| 2 | HQ loses ISP1 | Internet and HQ-branch traffic move to ISP2 / tunnels B |
| 3 | Branch 1 loses ISP1 | HQ-B1 moves to tunnel B, B1 Internet to ISP2 |
| 4 | ISP1 outage on all sites | Every site and tunnel moves to ISP2 |
| 5 | Backup link failure | No interruption; backup shown Offline |
| 6 | Branch to branch | PC-B1 reaches PC-B2 through the hub |
| 7 | Failback | ISP1 and tunnels A return |
| 8 | HQ ISP1 + B1 ISP2 down | HQ-B1 lost: known limit, no cross tunnels |

Theoretical detection time for a hard failure: 1 to 3 seconds.

## Lessons learned

| Problem | Fix |
| --- | --- |
| Test to 8.8.8.8 never failed over | Monitor IPs are pinned to their gateway; test with 9.9.9.9 |
| Failover took about a minute | Time period lowered from 60 s to 5 s |
| No per-tunnel rule tabs | IPsec Filter Mode set to assigned interfaces |
| Tunnel gateways Offline | "Allow tunnel" rule on every VTI tab, both ends (rules on the IPsec tab get no reply-to) |
| Branch-to-branch failed | Return static routes on the HQ through tunnels A |
| Tunnel A did not return after failback | DPD, Restart/Reconnect, Initiate at start, keep-alive |

## Limitations and next steps

- No central controller or zero-touch provisioning: each firewall is configured by hand.
- No dynamic routing (BFD, OSPF, BGP): detection relies on ICMP probes and routes are static, so transit replies use tunnel A only.
- Active/passive links, no load balancing or per-application steering.
- Only hard failures are simulated, not degraded links.

Next steps: BGP over the tunnels (FRR), cross tunnels for a full mesh, degraded-link emulation, and a comparison with a controller-based SD-WAN (Fortinet, Cisco Catalyst SD-WAN).

## References

- [RFC 7296 - IKEv2](https://www.rfc-editor.org/rfc/rfc7296)
- [RFC 4301 - IPsec architecture](https://www.rfc-editor.org/rfc/rfc4301)
- [RFC 4303 - ESP](https://www.rfc-editor.org/rfc/rfc4303)
- [RFC 6598 - Shared address space 100.64.0.0/10](https://www.rfc-editor.org/rfc/rfc6598)
- [pfSense documentation (Netgate)](https://docs.netgate.com/pfsense/en/latest/)

## Author

Lucien Chwofoh Sikapa, AI & telecommunications engineer, , Yaoundé, Cameroon · [sikapal.org](https://sikapal.org)
