# Multi-Site Network Lab

A simulated company network with an HQ and a Branch office, linked through a simulated ISP, built in Cisco Packet Tracer. It covers VLANs, inter-VLAN routing, DHCP, OSPF, NAT and ACLs. Every phase is tested and documented, with the reasoning behind each decision.

![Network topology](diagrams/Topology.jpg)

## Skills Demonstrated
- **Network design:** subnetting, VLAN planning, addressing tables
- **Switching:** VLANs, access and trunk ports (802.1Q)
- **Routing:** router-on-a-stick, OSPF
- **Network services:** DHCP, NAT/PAT
- **Security:** ACLs for guest isolation and workstation segmentation
- **Verification and troubleshooting:** a test plan with expected vs actual results, `show` commands, root-cause analysis
- **Documentation:** addressing tables, command references, terminology, saved device configs

## Network Overview
| Site | VLAN | Network | Subnet |
|---|---|---|---|
| HQ | 10 | Staff | 192.168.10.0/24 |
| HQ | 20 | Servers | 192.168.20.0/24 |
| HQ | 30 | Guest | 192.168.30.0/24 |
| Branch | 40 | Staff | 192.168.40.0/24 |
| Branch | 50 | Servers | 192.168.50.0/24 |
| WAN | none | HQ to ISP | 10.0.0.0/30 |
| WAN | none | ISP to Branch | 10.0.0.4/30 |
| Internet | none | Internet server | 203.0.113.0/24 |

Devices: 3 routers (HQ-R1, ISP-R1, BR-R1), 2 switches (HQ-SW1, BR-SW1), and PCs and servers at each site. The full addressing plan is in [docs/addressing-table.md](docs/addressing-table.md).

## Phases

### Phase 1: Design and addressing plan
- **What:** Planned the topology, VLAN IDs, subnets, and a range scheme for each network (gateway at .1, servers .10 to .49, DHCP pool .50 to .200).
- **Why:** Planning on paper first prevents overlapping subnets and turns configuration into typing from a table. The range scheme means devices can be added without redesigning.
- **Evidence:** [docs/addressing-table.md](docs/addressing-table.md), [draft diagrams](diagrams/)

### Phase 2: Basic device setup
- **What:** Hostnames, an encrypted privileged-mode password, a login banner, and saved configurations on all five devices.
- **Why:** Consistent names make devices easy to identify in diagrams, configs, and logs. Basic access protection is the minimum for any network device, and saving the config prevents losing work on a restart.
- **Evidence:** [configs/](configs/)

### Phase 3: VLANs and trunks
- **What:** Created VLANs 10, 20 and 30 at HQ and 40 and 50 at the Branch, assigned access ports, and set the switch-to-router links as trunks.
- **Why:** VLANs split one physical switch into separate networks for each department, which limits broadcast traffic and makes it possible to control what departments can reach. A trunk carries all VLANs over one cable instead of needing a cable per VLAN.
- **Tested:** devices in the same VLAN can ping each other, and devices in different VLANs cannot yet.

### Phase 4: Inter-VLAN routing (router-on-a-stick)
- **What:** Created one subinterface per VLAN with 802.1Q on HQ-R1 and BR-R1, each acting as the gateway for its VLAN.
- **Why:** VLANs are separate networks, so traffic between them must pass through a router. Router-on-a-stick needs only one cable and one router port, no matter how many VLANs there are.
- **Tested:** cross-VLAN pings that failed in Phase 3 now succeed.

### Phase 4b: DHCP
- **What:** DHCP pools on the routers for the Staff and Guest networks, with reserved ranges excluded. Servers keep static addresses.
- **Why:** Typing addresses and gateways by hand on every PC does not scale, and a missing default gateway broke cross-VLAN pings during testing. DHCP gives PCs everything automatically. Servers stay static because other devices depend on their addresses.
- **Evidence:** [HQ-R1 DHCP binding and pool](screenshots/dhcp-binding-pool-HQ-R1.png)

### Phase 5: WAN links and OSPF
- **What:** Addressed the router-to-router links and ran OSPF (area 0) with fixed router IDs. User-facing interfaces are passive.
- **Why:** Without a routing protocol, each router only knows its directly connected networks, and every other route would need to be typed by hand. OSPF lets routers learn each other's networks automatically and adapt if a link changes. Passive interfaces keep OSPF messages off user networks.
- **Evidence:**

![OSPF neighbors on ISP-R1](screenshots/ospf-neighbor-isp.png)

### Phase 6: NAT (PAT)
- **What:** PAT on HQ-R1 and BR-R1 so internal devices reach the Internet server through the router's WAN address. An ACL keeps traffic between company sites untranslated.
- **Why:** Private addresses cannot be routed on the internet. PAT lets many internal devices share one outward-facing address and hides the internal addressing. Site-to-site traffic keeps its real addresses, so each site can still see who is sending it.
- **Tested:** translations show the PC's private address mapped to the router's WAN address.

### Phase 7: ACLs
- **What:** `GUEST-IN` on HQ-R1 and `BR-STAFF-IN` on BR-R1, each applied inbound on the user VLAN.
- **Why:** Guests are untrusted devices, so they can reach the internet but no company network. Branch workstations can reach servers and the internet but not HQ workstations, to limit how far a compromised PC could spread. ACLs sit close to the source so unwanted traffic is dropped early.
- **Tested:** before and after screenshots for each rule.
- **Evidence:** [docs/access-command-list-guide.md](docs/access-command-list-guide.md) explains how to read the rules.

## Testing
Every phase has expected and actual results in [docs/test-plan.md](docs/test-plan.md). Tests include traffic that should be blocked as well as traffic that should work, since a blocked ping proves a rule is doing its job.

| Test | Result |
|---|---|
| Same-VLAN ping, before routing | Success |
| Cross-VLAN ping, before routing | Blocked (expected) |
| Cross-VLAN ping, after router-on-a-stick | Success |
| HQ to Branch, after OSPF | Success |
| PC to Internet server | Success, translated to the WAN address |
| Guest to company networks | Blocked by ACL |
| Guest to Internet server | Success |

## Troubleshooting Highlights
- **Trunk missing from `show interfaces trunk`:** `show interfaces status` showed the cable was on `Gig0/1` instead of `Fa0/1`. Moving it fixed the trunk, and the switch config stayed because it is stored on the device.
- **Cross-VLAN ping failed while gateway pings worked:** the end devices had no default gateway, which is only needed to reach other subnets. DHCP now supplies it automatically.
- **DHCP failed after applying an ACL:** `show access-lists` showed the rule had both the source and destination port set to 67. DHCP clients send from 68, so the requests hit the implicit deny.
- **Only the console port was available on ISP-R1:** the router's last two ports were empty SFP slots. Adding a copper SFP module fixed it, and unsaved configuration was lost on the restart, so configs are now saved before powering off.

## Design Notes and Limitations
- The ISP router carries private addresses between sites, which a real ISP would not do. A VPN would be the realistic equivalent.
- ACLs are stateless, so replies to blocked traffic are filtered too.
- The devices have no management VLAN or SSH setup.

## Repository Structure
```
configs/       Running configuration of each device
diagrams/      Topology diagram and earlier drafts
docs/
  addressing-table.md           Subnets, interfaces, DHCP, NAT, ACL tables
  router-switch-configs.md      Commands used, with explanations
  terminology.md                Definitions of terms used in the lab
  test-plan.md                  Expected vs actual results for each phase
  access-command-list-guide.md  How to read the ACL rules
lab/           Packet Tracer file (multisite-network-lab.pkt)
screenshots/   Evidence for each phase
```

## How to Open the Lab
Open `lab/multisite-network-lab.pkt` in Cisco Packet Tracer [add your version]. Device passwords are lab-only.

## Future Improvements
- Management VLAN and SSH on all devices
- A separate DHCP server with DHCP relay
- DNS on the Internet server
- A second switch linked by a trunk
- A stateful firewall in place of stateless ACLs
- A VPN between HQ and Branch
- Rebuilding the lab in GNS3

## Disclaimer
Used one shared lab password for simplicity. In production, each device would have a unique password or use centralized authentication.
