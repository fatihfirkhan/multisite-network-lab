# Phase Details
The reasoning behind each phase of the lab: the problem it solves, what was done, why that approach was chosen, and how it was checked. For the short overview, see the [README](../README.md).

## Phase 1: Design and addressing plan
- **Problem:** Devices configured without a plan end up with overlapping subnets and inconsistent names.
- **What was done:** Sketched the topology and chose VLAN IDs, subnets, router-to-router link subnets, and a range scheme for each network (gateway at .1, servers .10 to .49, DHCP pool .50 to .200). Everything was recorded in the addressing tables.
- **Why this approach:** Planning first turns configuration into copying from a table. The range scheme means devices can be added later without redesigning the network.
- **Verified by:** A completed addressing table and a topology diagram, with earlier drafts kept in the repo.

## Phase 2: Basic device setup
- **Problem:** Unnamed devices with no password are hard to tell apart and unprotected.
- **What was done:** Hostnames matching the diagram, an encrypted privileged-mode password, a login banner, and saved configurations on all five devices.
- **Why this approach:** Consistent names make devices easy to identify in diagrams, configs, and logs. Basic access protection is the minimum for any network device, and saving the config prevents losing work on a restart.
- **Verified by:** `show ip interface brief` on routers and `show interfaces status` on switches showed the cabled interfaces up.

## Phase 3: VLANs and trunks
- **Problem:** With every department on one flat network, there is nothing to separate or control them.
- **What was done:** Created VLANs 10, 20 and 30 at HQ and VLANs 40 and 50 at the Branch, grouped the access ports by VLAN, and set the switch-to-router port as a trunk allowing only the VLANs in use.
- **Why this approach:** VLANs split one physical switch into separate networks, which limits broadcast traffic and makes it possible to control what each department can reach. A trunk carries all VLANs over a single cable.
- **Verified by:** `show vlan brief` and `show interfaces trunk`. Pings inside a VLAN passed, and pings between VLANs failed, which was expected because no router was routing between them yet.

## Phase 4: Inter-VLAN routing (router-on-a-stick)
- **Problem:** VLANs are separate networks, so devices in different VLANs cannot reach each other.
- **What was done:** Created one subinterface per VLAN on the router's trunk port (`Gi0/0/0.10`, `.20`, `.30` on HQ-R1 and `.40`, `.50` on BR-R1). Each uses 802.1Q tagging and holds the gateway address for its VLAN.
- **Why this approach:** Traffic between networks has to pass through a router. Router-on-a-stick needs only one cable and one router port, no matter how many VLANs there are. In a larger network that single link could become a bottleneck.
- **Verified by:** Pings to each gateway and between VLANs now succeed, and `show ip route` lists each VLAN as a connected network. Testing also showed that end devices need a default gateway to reach other networks.

## Phase 4b: DHCP
- **Problem:** Typing an address and gateway on every PC does not scale, and a missing gateway broke cross-VLAN pings during testing.
- **What was done:** Created DHCP pools on the routers for the Staff and Guest networks (`HQ-STAFF`, `HQ-GUEST`, `BR-STAFF`), with reserved ranges excluded so PCs receive .50 to .200. Servers keep static addresses.
- **Why this approach:** DHCP gives PCs an address, mask, and gateway automatically. Servers stay static because other devices depend on their addresses staying the same.
- **Verified by:** PCs received addresses in the expected range with the right gateway, and `show ip dhcp binding` and `show ip dhcp pool` list the leases.

## Phase 5: WAN links and OSPF
- **Problem:** Each router only knows its directly connected networks, so the two sites cannot reach each other.
- **What was done:** Addressed the router-to-router links, then ran OSPF in area 0 on all three routers with fixed router IDs (1.1.1.1, 2.2.2.2, 3.3.3.3). All interfaces are passive by default, and only the router-facing links send OSPF messages.
- **Why this approach:** OSPF learns routes automatically and adapts when a link changes, where static routes would need to be typed on every router. Passive interfaces keep OSPF messages off user networks, which cuts needless traffic and stops a device plugged into a PC port from posing as a router. A single area is enough for a network this small.
- **Verified by:** `show ip ospf neighbor` shows neighbors in the FULL state, `show ip route ospf` lists the remote networks

## Phase 6: NAT (PAT)
- **Problem:** Private addresses cannot be used on the internet.
- **What was done:** Configured PAT on HQ-R1 (translating to 10.0.0.1) and BR-R1 (translating to 10.0.0.6), with the user subinterfaces as inside interfaces and the ISP-facing port as outside. An ACL exempts traffic between private networks, so site-to-site traffic is not translated.
- **Why this approach:** PAT lets many internal devices share one outward-facing address and hides the internal addressing. Exempting site-to-site traffic means each site still sees the real address of whoever is sending to it.
- **Verified by:** `show ip nat translations` maps private source addresses (192.168.x.x) to the router's WAN address, and a ping between sites creates no translation entry.

## Phase 7: ACLs
- **Problem:** Everyone can reach everything, including guests reaching company servers.
- **What was done:** `GUEST-IN` on HQ-R1 and `BR-STAFF-IN` on BR-R1, each applied inbound on the user VLAN. Both allow DHCP so devices can still get an address.

| Who | Allowed | Blocked |
|---|---|---|
| HQ Guest | DHCP, own gateway, the internet | Every company network |
| Branch Staff | DHCP, own gateway, Branch and HQ servers, the internet | HQ Staff and HQ Guest |

- **Why this approach:** Guests are untrusted devices, so they get the internet but nothing internal. Keeping Branch workstations away from HQ workstations limits how far a compromised PC could spread. The ACLs sit close to the source, so unwanted traffic is dropped early. Rules are checked top to bottom, so the exceptions come before the broad deny.
- **Verified by:** Before and after pings for each rule, and `show access-lists` match counts on the deny lines. ACLs are stateless, so replies to blocked traffic are filtered as well.

[Back to README](../README.md)
