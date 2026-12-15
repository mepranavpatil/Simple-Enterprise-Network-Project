# Simple Enterprise Network (Cisco Packet Tracer)

A small routed network that connects the **Accounts** and **Delivery** departments, built from the `192.168.40.0/24` network.

## Objective
- Give each department at least two PCs
- Split one /24 network into two subnets
- Configure IP addresses, subnet masks and gateways
- Verify that Delivery PCs can ping Accounts PCs

## Devices
| Device | Quantity |
|---|---|
| Cisco 2911 router | 1 |
| Cisco 2960 switch | 2 |
| PC | 4 |

## Topology
```
Accounts PC1 --\                                      /-- Delivery PC1
                Switch1 -- G0/0 [Router] G0/1 -- Switch2
Accounts PC2 --/                                      \-- Delivery PC2
```
All links use copper straight-through cables.

![Topology](screenshots/topology.png)

## Subnetting
| Department | Network | Mask | Usable range | Broadcast |
|---|---|---|---|---|
| Accounts | 192.168.40.0/25 | 255.255.255.128 | .1 - .126 | .127 |
| Delivery | 192.168.40.128/25 | 255.255.255.128 | .129 - .254 | .255 |

## IP addressing
| Device | IP address | Gateway |
|---|---|---|
| Router G0/0 | 192.168.40.1 | - |
| Router G0/1 | 192.168.40.129 | - |
| Accounts PC1 | 192.168.40.2 | 192.168.40.1 |
| Accounts PC2 | 192.168.40.3 | 192.168.40.1 |
| Delivery PC1 | 192.168.40.130 | 192.168.40.129 |
| Delivery PC2 | 192.168.40.131 | 192.168.40.129 |

## Router configuration
```
enable
configure terminal
interface g0/0
 ip address 192.168.40.1 255.255.255.128
 no shutdown
interface g0/1
 ip address 192.168.40.129 255.255.255.128
 no shutdown
end
write memory
```

## Testing
| Test | Command | Expected result |
|---|---|---|
| Interfaces are up | `show ip interface brief` | G0/0 and G0/1 show up/up |
| Routes are present | `show ip route` | Both /25 networks are directly connected |
| Delivery to Accounts | `ping 192.168.40.2` from Delivery PC1 | Replies received |

The first ping may time out while ARP resolves the addresses.


## How to run
1. Install Cisco Packet Tracer.
2. Open `simple-enterprise-network.pkt`.
3. Wait for the link lights to turn green, then run the tests above.

## What this project covers
IPv4 subnetting, static IP addressing, default gateways, routing between directly connected networks and connectivity testing.
