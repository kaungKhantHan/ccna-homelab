# Day 10 – Connected & Local Routes

**Course:** Jeremy's IT Lab, Day 11 Part 2 (Routing Fundamentals). My lab days are numbered separately from the course.

I build a triangle of three routers with a PC on each side, and check that every router automatically learns a **C (connected)** and an **L (local)** route for each interface I configure.

## Topology

![Day 10 topology: PC1–SW1–R1, R1/R2/R3 triangle, R2–SW2–PC2](images/day10-topology.png)

*My own design: I took Jeremy's 4-router square topology as a reference and cut it down to a 3-router triangle to fit CML-Free's 5-node limit. The diagram labels ports `G0/x`; on my IOL nodes in CML, the same ports are `E0/x`.*

```mermaid
flowchart LR
    PC1["PC1<br/>192.168.1.10/24"] --- SW1 --- R1
    R1 ---|192.168.12.0/24| R2
    R1 ---|192.168.13.0/24| R3
    R2 ---|192.168.23.0/24| R3
    R2 --- SW2 --- PC2["PC2<br/>192.168.2.10/24"]
```

CML-Free allows **5 routers/switches** at once, so I picked a triangle: 3 routers + 2 switches = 5 nodes, and the 2 desktops don't count toward the limit.

The link names follow the Day 09 convention: **12** = R1↔R2, **13** = R1↔R3, **23** = R2↔R3.

## IP Plan

| Device | Interface | IP Address | Network |
|---|---|---|---|
| PC1 | eth0 | 192.168.1.10/24 (gateway 192.168.1.1) | 192.168.1.0/24 |
| R1 | E0/2 | 192.168.1.1/24 | 192.168.1.0/24 |
| R1 | E0/0 | 192.168.12.1/24 | 192.168.12.0/24 |
| R1 | E0/1 | 192.168.13.1/24 | 192.168.13.0/24 |
| R2 | E0/0 | 192.168.12.2/24 | 192.168.12.0/24 |
| R2 | E0/1 | 192.168.23.2/24 | 192.168.23.0/24 |
| R2 | E0/2 | 192.168.2.2/24 | 192.168.2.0/24 |
| R3 | E0/0 | 192.168.13.3/24 | 192.168.13.0/24 |
| R3 | E0/1 | 192.168.23.3/24 | 192.168.23.0/24 |
| PC2 | eth1 | 192.168.2.10/24 (gateway 192.168.2.2) | 192.168.2.0/24 |

Each router uses its own number as the host part: R1 = `.1`, R2 = `.2`, R3 = `.3`.

## CML Links

| Link | Source | Target |
|---|---|---|
| PC1 ↔ SW1 | PC1 E0 | SW1 E0/0 |
| SW1 ↔ R1 | SW1 E0/2 | R1 E0/2 |
| R1 ↔ R2 | R1 E0/0 | R2 E0/0 |
| R1 ↔ R3 | R1 E0/1 | R3 E0/0 |
| R2 ↔ R3 | R2 E0/1 | R3 E0/1 |
| R2 ↔ SW2 | R2 E0/2 | SW2 E0/0 |
| SW2 ↔ PC2 | SW2 E0/1 | PC2 E1 |

Router ports must match the IP plan. Switch ports don't matter: every IOL-L2 port is in VLAN 1 by default.

## Configuration

### Switches (SW1, SW2)

A switch forwards frames out of the box, so I only named it and saved:

```
enable
configure terminal
hostname SW1
line con 0
 logging synchronous
 exit
end
copy run start
```

(Same on SW2 with `hostname SW2`.)

### Routers

**R1**
```
enable
configure terminal
hostname R1
line con 0
 logging synchronous
 exit
interface e0/2
 ip address 192.168.1.1 255.255.255.0
 no shutdown
interface e0/0
 ip address 192.168.12.1 255.255.255.0
 no shutdown
interface e0/1
 ip address 192.168.13.1 255.255.255.0
 no shutdown
end
copy run start
```

**R2**
```
enable
configure terminal
hostname R2
line con 0
 logging synchronous
 exit
interface e0/0
 ip address 192.168.12.2 255.255.255.0
 no shutdown
interface e0/1
 ip address 192.168.23.2 255.255.255.0
 no shutdown
interface e0/2
 ip address 192.168.2.2 255.255.255.0
 no shutdown
end
copy run start
```

**R3**
```
enable
configure terminal
hostname R3
line con 0
 logging synchronous
 exit
interface e0/0
 ip address 192.168.13.3 255.255.255.0
 no shutdown
interface e0/1
 ip address 192.168.23.3 255.255.255.0
 no shutdown
end
copy run start
```

### PCs (Alpine Linux desktop nodes)

I put the commands in each node's **Config tab (`node.cfg`)** so they run automatically at every boot.

**PC1**
```
hostname PC1
# configurable user account
USERNAME=cisco
PASSWORD=cisco
ip addr add 192.168.1.10/24 dev eth0
ip route add default via 192.168.1.1
```

**PC2**
```
hostname PC2
# configurable user account
USERNAME=cisco
PASSWORD=cisco
ip link set eth1 up
ip addr add 192.168.2.10/24 dev eth1
ip route add default via 192.168.2.2
```

| Command | What it does |
|---|---|
| `ip link set eth1 up` | Turns the interface on (Alpine only brings up eth0 by itself) |
| `ip addr add 192.168.1.10/24 dev eth0` | Gives the PC its IP and subnet mask |
| `ip route add default via 192.168.1.1` | Sets the default gateway (the router's LAN interface) |
| `ip addr show eth0` | Shows the interface state and IP (`inet` line) |
| `ip route` | Shows the PC's routing table, including the gateway (`default via` line) |

## Results

**SW1: switch ports are up straight away**
```
SW1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
Ethernet0/0            unassigned      YES unset  up                    up
Ethernet0/1            unassigned      YES unset  up                    up
Ethernet0/2            unassigned      YES unset  up                    up
Ethernet0/3            unassigned      YES unset  up                    up
```

**R1 before configuring: router ports start shut down**
```
R1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
Ethernet0/0            unassigned      YES TFTP   administratively down down
Ethernet0/1            unassigned      YES TFTP   administratively down down
Ethernet0/2            unassigned      YES TFTP   administratively down down
Ethernet0/3            unassigned      YES TFTP   administratively down down
```

**R1: 3 interfaces = 3 C routes + 3 L routes, without typing a single route**
```
Gateway of last resort is not set

      192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.168.1.0/24 is directly connected, Ethernet0/2
L        192.168.1.1/32 is directly connected, Ethernet0/2
      192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.168.12.0/24 is directly connected, Ethernet0/0
L        192.168.12.1/32 is directly connected, Ethernet0/0
      192.168.13.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.168.13.0/24 is directly connected, Ethernet0/1
L        192.168.13.1/32 is directly connected, Ethernet0/1
```

**R2**
```
      192.168.2.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.168.2.0/24 is directly connected, Ethernet0/2
L        192.168.2.2/32 is directly connected, Ethernet0/2
      192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.168.12.0/24 is directly connected, Ethernet0/0
L        192.168.12.2/32 is directly connected, Ethernet0/0
      192.168.23.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.168.23.0/24 is directly connected, Ethernet0/1
L        192.168.23.2/32 is directly connected, Ethernet0/1
```

**R3: the middle router knows the fewest networks**
```
      192.168.13.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.168.13.0/24 is directly connected, Ethernet0/0
L        192.168.13.3/32 is directly connected, Ethernet0/0
      192.168.23.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.168.23.0/24 is directly connected, Ethernet0/1
L        192.168.23.3/32 is directly connected, Ethernet0/1
```

| Router | Knows (C + L) | Doesn't know yet |
|---|---|---|
| R1 | 1.0, 12.0, 13.0 | 2.0, 23.0 |
| R2 | 2.0, 12.0, 23.0 | 1.0, 13.0 |
| R3 | 13.0, 23.0 | 1.0, 2.0, 12.0 |

**PC2's own routing table**
```
PC2:~$ ip route
default via 192.168.2.2 dev eth1
192.168.2.0/24 dev eth1 scope link  src 192.168.2.10
```

**Each PC reaches its own gateway ✅**
```
PC1:~$ ping -c 4 192.168.1.1
4 packets transmitted, 4 packets received, 0% packet loss

PC2:~$ ping -c 4 192.168.2.2
4 packets transmitted, 4 packets received, 0% packet loss
```

**PC1 → PC2 fails ❌ (expected)**
```
PC1:~$ ping 192.168.2.10
--- 192.168.2.10 ping statistics ---
54 packets transmitted, 0 packets received, 100% packet loss
```

PC1 hands the packet to R1, but R1 has **no route to 192.168.2.0/24**, so it drops it. Even if R1 knew the way, R2 has no route back to 192.168.1.0/24 for the reply. Static routes fix this in [Day 11](day11-static-routes.md).

## Problems I Hit (and How I Fixed Them)

| Problem | Cause | Fix |
|---|---|---|
| Link dialog showed `E0/2`, not `G0/2` | IOL routers name ports Ethernet, IOSv uses Gigabit | Same numbers, so G0/2 → E0/2 |
| `ip: can't find device 'e0'` | CML's canvas says **E0**, but Linux calls it **eth0** | Use `eth0` / `eth1` in Linux commands |
| `Network unreachable` when adding the gateway | I gave the PC **/32**, so it thought no one else was on its network, not even the gateway | Deleted the /32 and re-added the IP as **/24** |
| PC2's eth1 was `state DOWN` | Alpine only brings up eth0 at boot | `ip link set eth1 up` |
| `"192.168.2.10/24" is garbage` | Typo: `ip addre show add ...` | `ip address add ...` |
| IPs gone after restarting the lab | `ip` commands on Linux are temporary | Put them in the node's Config tab |
| Config tab changes didn't apply | Stop ≠ wipe. CML only applies `node.cfg` after a **wipe** | Stop → Wipe → edit Config → Save → Start |
| Config tab says "locked" | Normal while the node is running | Wipe the node to edit it |
| All R1 interfaces `administratively down` | Router ports start shut down (switch ports don't) | `no shutdown` on each interface |
| PC2 pointed at gateway **192.168.2.1** | R2's E0/2 is **192.168.2.2**, and nothing in the lab has .2.1 | `sudo ip route del default`, then `sudo ip route add default via 192.168.2.2`, and fixed `node.cfg` |
| PC1 → PC2 ping changed from "Network unreachable" to a timeout | Not a new problem: PC1 now sends to R1, and R1 drops it | Expected until static routes are added |

## What I Learned

- **Configuring an interface IP creates two routes automatically:** C for the whole network (/24) and L for the router's own exact address (/32).
- **L is the router's own IP, not the PC's.** R1's L route is 192.168.1.1/32. PC1 (192.168.1.10) is covered by the C route 192.168.1.0/24, because a router never lists PCs one by one.
- **/24 goes on the device, /32 only appears in the routing table.** Normal computers use /24 too: `ipconfig` on Windows shows `255.255.255.0`.
- **The mask tells a device who its neighbours are.** With /32, the PC thinks it's alone and can't reach its gateway.
- **A gateway must be a real IP on the PC's own network**, the router's interface on that LAN.
- **A router only knows its directly connected networks.** With no matching route, it drops the packet.
- **"Network unreachable" vs a timeout:** the first means the PC itself has no route, the second means the packet left the PC and was dropped further along.
- **Switch ports start up, router ports start shut down.** Switch ports also show `unassigned` IPs, which is normal for Layer 2.
- **`ip addr` shows my address (`inet`), `ip route` shows where I send traffic (`default via`).**
- **Saving works differently on Cisco and Linux.** Routers and switches save with `copy run start` (or `wr`). Linux PCs have no running-config, so I use CML's boot config instead.
- **Stop keeps saved router configs, wipe erases everything.** Run **Extract configs** before wiping routers.
- **`NO-CARRIER` means no cable on that port**, not an error. The `$` prompt means a normal user (`sudo` needed), and `#` means root.
