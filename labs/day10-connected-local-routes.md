# Day 10 – Connected & Local Routes

> 🚧 **Work in progress.** PCs are done. Routers and switches are next.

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
| PC1 | eth0 | 192.168.1.10/24 (gateway .1) | 192.168.1.0/24 |
| R1 | E0/2 | 192.168.1.1/24 | 192.168.1.0/24 |
| R1 | E0/0 | 192.168.12.1/24 | 192.168.12.0/24 |
| R1 | E0/1 | 192.168.13.1/24 | 192.168.13.0/24 |
| R2 | E0/0 | 192.168.12.2/24 | 192.168.12.0/24 |
| R2 | E0/1 | 192.168.23.2/24 | 192.168.23.0/24 |
| R2 | E0/2 | 192.168.2.1/24 | 192.168.2.0/24 |
| R3 | E0/0 | 192.168.13.3/24 | 192.168.13.0/24 |
| R3 | E0/1 | 192.168.23.3/24 | 192.168.23.0/24 |
| PC2 | eth1 | 192.168.2.10/24 (gateway .1) | 192.168.2.0/24 |

## CML Links

| Link | Source | Target |
|---|---|---|
| PC1 ↔ SW1 | PC1 E0 | SW1 (any port) |
| SW1 ↔ R1 | SW1 (any port) | R1 E0/2 |
| R1 ↔ R2 | R1 E0/0 | R2 E0/0 |
| R1 ↔ R3 | R1 E0/1 | R3 E0/0 |
| R2 ↔ R3 | R2 E0/1 | R3 E0/1 |
| R2 ↔ SW2 | R2 E0/2 | SW2 (any port) |
| SW2 ↔ PC2 | SW2 (any port) | PC2 E1 |

Jeremy's slides use IOSv (`G0/0`), but my CML nodes are **IOL**, which names ports **E0/0**. Same numbers, different letter.

## Configuration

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
ip route add default via 192.168.2.1
```

| Command | What it does |
|---|---|
| `ip link set eth1 up` | Turns the interface on (Alpine only brings up eth0 by itself) |
| `ip addr add 192.168.1.10/24 dev eth0` | Gives the PC its IP and subnet mask |
| `ip route add default via 192.168.1.1` | Sets the default gateway (the router's LAN interface) |
| `ip addr show eth0` | Shows the interface's state and IP |
| `ip route` | Shows the PC's own routing table |

### Routers

_TODO: R1, R2, R3 interface config + `copy run start`._

## Results

**PC2 after boot:**
```
3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP qlen 1000
    inet 192.168.2.10/24 scope global eth1
```

_TODO: `show ip route` on each router, PC → gateway pings._

**Expected connected networks per router:**

| Router | Knows (C + L) | Doesn't know yet |
|---|---|---|
| R1 | 1.0, 12.0, 13.0 | 2.0, 23.0 |
| R2 | 2.0, 12.0, 23.0 | 1.0, 13.0 |
| R3 | 13.0, 23.0 | 1.0, 2.0, 12.0 |

PC1 → PC2 should **fail** at this stage: R1 has no route to 192.168.2.0/24, so it drops the packet. Static routes come in the next lab.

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

## What I Learned

- **/24 goes on the device, /32 only appears in the routing table.** I configure interfaces with their network's mask. The router adds the `/32` **L route** for its own address automatically.
- **The mask tells a device who its neighbours are.** With /24, everything at `192.168.1.x` is on my network, including the gateway at `.1`. With /32, the PC thinks it's alone and can't reach anything.
- **Normal computers use /24 too.** `ipconfig` on Windows shows `Subnet Mask 255.255.255.0`, which is /24.
- **No DHCP in the lab means static IPs.** I choose each address from my IP plan and type it in. At home, the Wi-Fi router hands them out with DHCP.
- **Saving works differently on Cisco and Linux.** Routers and switches save with `copy run start` (or `wr`). Linux PCs have no running-config, so I use CML's boot config instead.
- **Stop keeps saved router configs, wipe erases everything.** Run **Extract configs** before wiping routers.
- **`NO-CARRIER` means no cable on that port.** It's not an error.
- **The `$` prompt means a normal user, `#` means root.** As the `cisco` user I need `sudo` to change network settings by hand.

## Screenshots

_Add here: CML topology, PC `ip addr` / `ip route`, router `show ip route` (crop out real usernames)._
