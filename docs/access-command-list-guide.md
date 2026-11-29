## Reading an ACL Rule
How to read the ACL rules in this lab, using the Guest ACL (`GUEST-IN`) as the example.

### Rule layout
```
permit ip 192.168.30.0 0.0.0.255 any
```

| Part | Meaning |
|---|---|
| `permit` | The action. `permit` lets the traffic through and `deny` drops it |
| `ip` | The type of traffic. `ip` means all traffic. `udp` or `tcp` means only that type |
| `192.168.30.0 0.0.0.255` | The source: where the traffic comes from |
| `any` | The destination: where the traffic is going |

Read it as: "If the traffic is [type] from [source] to [destination], then [action]."

### Shortcut words
| Word | Meaning |
|---|---|
| `any` | Every address |
| `host 192.168.30.1` | Exactly that one address |
| `eq` | "Equals". Used with a port number |

### Reading an address with a wildcard mask
In the wildcard mask, `0` means the number must match and `255` means it can be anything.

| Written | Locked part | Free part | Means |
|---|---|---|---|
| `192.168.30.0 0.0.0.255` | 192.168.30 | last number | Any 192.168.30.x address (the Guest VLAN) |
| `192.168.0.0 0.0.255.255` | 192.168 | last two numbers | Any 192.168.x.x address (all company networks) |

### Ports
A port is a number that identifies a service on a device, like an apartment number at a street address. DHCP requests always go from port 68 (`bootpc`) to port 67 (`bootps`). The addresses in the DHCP rule are `any`, because a PC asking for an address does not have one yet.

### How the router checks the rules
- Rules are checked from top to bottom, and the first rule that matches decides what happens.
- Traffic that matches no rule is dropped by an invisible deny at the end of every ACL.
- Specific exceptions go before broad rules, otherwise the broad rule matches first and the exception is never reached.

### GUEST-IN in plain English
| Rule | Plain English |
|---|---|
| `permit udp any eq bootpc any eq bootps` | DHCP requests are allowed, so Guests can get an address |
| `permit ip 192.168.30.0 0.0.0.255 host 192.168.30.1` | Guests can reach their own gateway |
| `deny ip 192.168.30.0 0.0.0.255 192.168.0.0 0.0.255.255` | Guests cannot reach any other company network |
| `permit ip 192.168.30.0 0.0.0.255 any` | Guests can reach everything else. Only traffic that passed the rules above reaches this line |

### BR-STAFF-IN in plain English
| Rule | Plain English |
|---|---|
| `permit udp any eq bootpc any eq bootps` | DHCP requests are allowed |
| `permit ip 192.168.40.0 0.0.0.255 host 192.168.40.1` | Branch Staff can reach their own gateway |
| `permit ip 192.168.40.0 0.0.0.255 192.168.50.0 0.0.0.255` | Branch Staff can reach the Branch Servers network |
| `permit ip 192.168.40.0 0.0.0.255 192.168.20.0 0.0.0.255` | Branch Staff can reach the HQ Servers network |
| `deny ip 192.168.40.0 0.0.0.255 192.168.0.0 0.0.255.255` | Branch Staff cannot reach any other company network (HQ Staff and Guest) |
| `permit ip 192.168.40.0 0.0.0.255 any` | Branch Staff can reach everything else, such as the internet |

Pattern in both ACLs: allow DHCP, allow the exceptions, block the rest of the company networks, then allow everything else.
