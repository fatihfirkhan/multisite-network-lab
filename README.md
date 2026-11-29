# Multi-Site Network Lab

A simulated company network with an HQ and a Branch office, linked through a simulated ISP, built in Cisco Packet Tracer. It covers VLANs, inter-VLAN routing, DHCP, OSPF, NAT and ACLs. Every phase is tested and documented, with the reasoning behind each decision.

![Network topology](diagrams/Topology.jpg)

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

```mermaid
flowchart TD
    P1["1. Design<br/>addressing plan"] --> P2["2. Basic setup<br/>names, passwords, saved configs"]
    P2 --> P3["3. VLANs and trunks<br/>one network per department"]
    P3 -->|"VLANs can't reach each other"| P4["4. Inter-VLAN routing<br/>router-on-a-stick"]
    P4 -->|"typing addresses doesn't scale"| P4b["4b. DHCP<br/>automatic addressing"]
    P4b -->|"sites can't reach each other"| P5["5. OSPF<br/>routes learned automatically"]
    P5 -->|"private addresses can't use the internet"| P6["6. NAT (PAT)<br/>shared outside address"]
    P6 -->|"everyone can reach everything"| P7["7. ACLs<br/>rules enforce the policy"]
```

Each line reads **problem ➜ solution ➜ proof**.

**Phase 1 · Design**
> Unplanned addresses overlap and cause mistakes ➜ plan VLANs, subnets and address ranges first ➜ completed addressing table

**Phase 2 · Basic setup**
> Unnamed, unprotected devices ➜ hostnames, encrypted password, banner, saved configs ➜ interfaces up and configs saved

**Phase 3 · VLANs and trunks**
> Every department on one flat network ➜ one VLAN per department, one trunk cable to the router ➜ same-VLAN pings pass, cross-VLAN pings fail (expected)

**Phase 4 · Inter-VLAN routing**
> VLANs can't reach each other ➜ router-on-a-stick, one subinterface per VLAN ➜ cross-VLAN pings pass

**Phase 4b · DHCP**
> Setting addresses by hand doesn't scale ➜ DHCP pools on the routers, servers stay static ➜ PCs receive address and gateway automatically

**Phase 5 · WAN links and OSPF**
> Sites can't reach each other ➜ OSPF shares networks between routers ➜ neighbors reach FULL, HQ reaches Branch

**Phase 6 · NAT (PAT)**
> Private addresses can't be used on the internet ➜ many devices share one outside address ➜ translation table shows the WAN address

**Phase 7 · ACLs**
> Everyone can reach everything ➜ isolate Guests, limit Branch workstations ➜ blocked pings, before and after screenshots

**Evidence:** [configs](configs/) | [addressing table](docs/addressing-table.md) | [test plan](docs/test-plan.md) | [ACL reading guide](docs/access-command-list-guide.md) | [screenshots](screenshots/)

![OSPF neighbors on ISP-R1](screenshots/ospf-neighbor-isp.png)

For the full reasoning behind each phase, see [docs/phase-details.md](docs/phase-details.md)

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
  phases-details.md             Detailed overview for each phase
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
Used one shared lab password for simplicity. In production, each device would have a unique password or use centralized authentication

## Skills Gained
- **Network design:** subnetting, VLAN planning, addressing tables
- **Switching:** VLANs, access and trunk ports (802.1Q)
- **Routing:** router-on-a-stick, OSPF
- **Network services:** DHCP, NAT/PAT
- **Security:** ACLs for guest isolation and workstation segmentation
- **Verification and troubleshooting:** a test plan with expected vs actual results, `show` commands, root-cause analysis
- **Documentation:** addressing tables, command references, terminology, saved device configs
