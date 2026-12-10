# Day 09 – Ping & ARP

First lab on real Cisco IOS in CML: connect two routers, address them, and watch ARP happen.

## Topology

```mermaid
flowchart LR
    R1["R1 (IOL)<br/>E0/0: 10.0.12.1/24"] --- R2["R2 (IOL)<br/>E0/0: 10.0.12.2/24"]
```

| Device | Interface | IP Address | Subnet |
|---|---|---|---|
| R1 | Ethernet0/0 | 10.0.12.1 | 255.255.255.0 (/24) |
| R2 | Ethernet0/0 | 10.0.12.2 | 255.255.255.0 (/24) |

The network name `10.0.12.0` follows a common convention: `12` = the link between R1 and R2.

## Configuration

**R1**
```
enable
configure terminal
hostname R1
line con 0
 logging synchronous
 exit
interface ethernet0/0
 ip address 10.0.12.1 255.255.255.0
 no shutdown
end
copy running-config startup-config
```

**R2**
```
enable
configure terminal
hostname R2
line con 0
 logging synchronous
 exit
interface ethernet0/0
 ip address 10.0.12.2 255.255.255.0
 no shutdown
end
copy running-config startup-config
```

| Command | What it does |
|---|---|
| `hostname R1` | Names the router |
| `line con 0` / `logging synchronous` | Stops log messages from breaking up what I'm typing |
| `interface ethernet0/0` | Enters interface config mode |
| `ip address ...` | Assigns the IP and subnet mask |
| `no shutdown` | Turns the interface on (router interfaces are admin-down by default) |
| `end` | Jumps back to privileged EXEC (`R1#`) |
| `copy running-config startup-config` | Saves the config to NVRAM |

## Results

**First ping (R1 → R2):**
```
R1#ping 10.0.12.2
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 1/1/1 ms
```

**Second ping:**
```
R1#ping 10.0.12.2
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/1 ms
```

**ARP table on R1:**
```
R1#show arp
Protocol  Address       Age (min)  Hardware Addr   Type   Interface
Internet  10.0.12.1          -     aabb.cc00.0100  ARPA   Ethernet0/0
Internet  10.0.12.2          2     aabb.cc00.0200  ARPA   Ethernet0/0
```

## What I Learned

- **Why the first ping drops one packet:** R1 didn't know R2's MAC address yet. It had to send an ARP Request (broadcast) and wait for the ARP Reply, so the first ICMP Echo timed out. Once the MAC was learned, every ping succeeded.
- **Reading `show arp`:** Age `-` means the entry is R1's own interface. Age `2` means a dynamic entry learned through ARP, 2 minutes ago.
- **MAC formats differ by OS:** Cisco shows `aabb.cc00.0200`. Windows `arp -a` shows the same address as `aa-bb-cc-00-02-00`.
- **Router interfaces start shut down**, unlike switch ports, so `no shutdown` is required.
- **I choose the IPs myself.** Router interfaces need static addresses from a plan: same subnet on both ends, different host numbers.

## Screenshots

_Add here: topology in CML, ping output, `show arp` output._
