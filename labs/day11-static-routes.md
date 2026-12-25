# Day 11 – Static Routes

> 🚧 **Work in progress.** R1's static route is in. R2's return route and the PC1 → PC2 test are next.

**Course:** Jeremy's IT Lab, Day 11 Part 2 (Static Routing). Same triangle as [Day 10](day10-connected-local-routes.md), nothing rebuilt.

In Day 10, PC1 couldn't ping PC2 because each router only knew its own connected networks. Today I tell the routers the way by hand with **static routes**.

## Planning the Path

Before typing anything, I worked out each router's next hop on paper. I drew two possible paths through the triangle:

- 🟢 **Green (direct):** PC1 → R1 → R2 → PC2
- 🟡 **Yellow (via R3):** PC1 → R1 → R3 → R2 → PC2

![Hop tables for the green and yellow paths](images/day11-hop-table-corrected.jpg)

### 🟢 Green path (direct R1 ↔ R2): the one I configured

| Router | Destination | Next hop |
|---|---|---|
| R1 | 192.168.1.0/24 | Connected |
| R1 | 192.168.2.0/24 | 192.168.12.2 (R2) |
| R2 | 192.168.1.0/24 | 192.168.12.1 (R1) |
| R2 | 192.168.2.0/24 | Connected |

### 🟡 Yellow path (via R3): planned only

| Router | Destination | Next hop |
|---|---|---|
| R1 | 192.168.1.0/24 | Connected |
| R1 | 192.168.2.0/24 | 192.168.13.3 (R3) |
| R3 | 192.168.1.0/24 | 192.168.13.1 (R1) |
| R3 | 192.168.2.0/24 | 192.168.23.2 (R2) |
| R2 | 192.168.1.0/24 | 192.168.23.3 (R3) |
| R2 | 192.168.2.0/24 | Connected |

I followed Jeremy and configured **one path only** (green). Adding both at once would give R1 two equal routes and split traffic between them, which I'll test later.

## Configuration (green path)

The command format is `ip route <destination network> <mask> <next-hop IP>`.

**R1**: "to reach PC2's network, hand the packet to R2"
```
configure terminal
ip route 192.168.2.0 255.255.255.0 192.168.12.2
end
```

**R2**: the return path, so PC2's replies can get back to PC1
```
configure terminal
ip route 192.168.1.0 255.255.255.0 192.168.12.1
end
```

**What changed on each device:**

| Device | Static routes added | Why |
|---|---|---|
| R1 | `192.168.2.0/24 via 192.168.12.2` | Path to PC2 |
| R2 | `192.168.1.0/24 via 192.168.12.1` | Path back to PC1 |
| R3 | None | Not on the green path |
| SW1, SW2 | None | Switches work at Layer 2 and never appear as a next hop |

## Results

**R1 now has an `S` (static) route**

![My CML lab running all 7 nodes, with R1's routing table showing the new static route](images/day11-r1-static-route.png)

```
      192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.168.1.0/24 is directly connected, Ethernet0/2
L        192.168.1.1/32 is directly connected, Ethernet0/2
S     192.168.2.0/24 [1/0] via 192.168.12.2
      192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.168.12.0/24 is directly connected, Ethernet0/0
L        192.168.12.1/32 is directly connected, Ethernet0/0
      192.168.13.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.168.13.0/24 is directly connected, Ethernet0/1
L        192.168.13.1/32 is directly connected, Ethernet0/1
```

`[1/0]` = [administrative distance / metric]. A static route has a distance of **1**, which means "very trusted".

_TODO: R2's `show ip route` with `S 192.168.1.0/24 via 192.168.12.1`, and the PC1 → PC2 ping._

## Problems I Hit (and How I Fixed Them)

| Problem | Cause | Fix |
|---|---|---|
| First route I wrote used `192.168.4.0` | That's PC4's network in Jeremy's topology, not mine | Use my own PC2 network, `192.168.2.0` |
| Yellow table: R3 → 2.0 via **192.168.2.2** | That's R2's PC2-side address. R3 isn't connected to 192.168.2.0, so it can't reach that IP directly | Use R2's address on the link R3 shares with it: **192.168.23.2** |
| Yellow table: R2 → 1.0 via **192.168.2.1** | That IP doesn't exist, and it's on the wrong side of R2 anyway | Use R3's address on the shared link: **192.168.23.3** |

## What I Learned

- **Next hop = my direct neighbour router, using its IP on the link we share.** Quick check: the next hop must sit inside one of the router's own C routes.
- **Skip switches, never skip routers.** Switches are invisible to routing. Every router on the path looks the packet up in its own table.
- **Routes are needed in both directions.** PC1 → PC2 needs a route on R1, and the reply needs a route back on R2.
- **Only the routers on the path need routes.** R3 needs nothing for the green path.
- **`S` = static, `[1/0]` = [administrative distance / metric].**
- **Static routes in real jobs:** used in small networks, mainly as a default route (`ip route 0.0.0.0 0.0.0.0 <ISP>`), which is what "Gateway of last resort" refers to. Bigger networks learn routes automatically with OSPF (and the internet uses BGP), but they fill in this same routing table.

## Later Experiments

- **ECMP:** add the yellow route as well, with the same distance, and see R1 keep two next hops and split traffic (`show ip cef exact-route`).
- **Floating static (backup) route:** add the R3 path with a higher distance (e.g. `... 192.168.13.3 5`) so it's only used when the R1–R2 link fails. Test by shutting down both ends of that link.

---

## Lab 2 – Three-Router Chain (PC1 → R1 → R2 → R3 → PC2)

Second Day 11 topology. Goal: static routes across a chain of three routers, then debugging when the ping failed.

**Status:** ✅ PC1 ↔ PC2 works end to end. Floating static failover test still to do.

### Topology

| Device | Interface | IP Address | Connects to |
|---|---|---|---|
| PC1 | eth0 | 192.168.1.10/24 (gateway 192.168.1.1) | U-SW1 → R1 E0/1 |
| R1 | E0/1 | 192.168.1.1/24 | U-SW1 (PC1's LAN) |
| R1 | E0/2 | 192.168.12.1/24 | R2 E0/2 |
| R2 | E0/2 | 192.168.12.2/24 | R1 E0/2 |
| R2 | E0/0 | 192.168.13.2/24 | R3 E0/0 |
| R3 | E0/0 | 192.168.13.3/24 | R2 E0/0 |
| R3 | E0/3 | 192.168.3.3/24 | U-SW2 (PC2's LAN) |
| PC2 | eth2 | 192.168.3.10/24 (gateway 192.168.3.3) | U-SW2 |

### Static Routes

| Router | Command | Why |
|---|---|---|
| R1 | `ip route 192.168.3.0 255.255.255.0 192.168.12.2` | Path to PC2's network, next hop R2 |
| R2 | `ip route 192.168.3.0 255.255.255.0 192.168.13.3` | Path to PC2's network, next hop R3 |
| R2 | `ip route 192.168.1.0 255.255.255.0 192.168.12.1` | Return path to PC1 |
| R3 | `ip route 192.168.1.0 255.255.255.0 192.168.13.2` | Return path to PC1 |

Each route's next hop is the neighbouring router's IP on the link we share. Routes are needed in both directions.

R1's `show ip route static` after the change:

```
S   192.168.3.0/24 [1/0] via 192.168.12.2
```

**Expected failure:** PC1 → `192.168.13.3` (R3's link IP) times out. R1 has no route to `192.168.13.0/24`. PC1 doesn't need that link to reach PC2, so this is fine.

### Errors and Fixes

| # | Symptom | Cause | Fix |
|---|---|---|---|
| 1 | PC1 → `192.168.12.2` (R2) 100% loss, but PC1 → its own gateway works | R2 had no route back to `192.168.1.0/24`, so the reply was dropped | Add `ip route 192.168.1.0 255.255.255.0 192.168.12.1` on R2 |
| 2 | PC2 unreachable, its `eth2` shows `state DOWN` even with an IP | The config ran `ip route add` before `ip link set eth2 up`, so the route failed and the interface stayed down | Put `ip link set eth2 up` first, then the address and the route |
| 3 | Traceroute: hop 3 (R3) answers, hop 4 (PC2) shows `*` | PC2 had no default route, so its reply to `192.168.1.10` had nowhere to go (`ip route` showed only `192.168.3.0/24`) | Add `ip route add default via 192.168.3.3` on PC2 |
| 4 | R3 ping to PC2 gets 0/5, even though R3 has an ARP entry for `192.168.3.10` | PC2 was wiped and restarted, so its MAC changed. R3 kept the old MAC in its ARP cache | `clear arp-cache` on R3, ping again, and check `show arp` shows the new MAC |
| 5 | Suspected PC2 used the wrong interface name | I assumed `eth0` because PC1 used it | Checked `ip addr` first. `eth2` was correct. Check the real interface name before editing config |

### Step by Step (Screenshots)

**Step 1 – Check PC1's config.** PC1 uses `eth0`, with its gateway set to `192.168.1.1`.

![PC1 config](images/day11-lab2-01-pc1-config.png)

**Step 2 – Check PC2's config.** The script sets `192.168.3.10/24` on `eth2`, with its gateway at `192.168.3.3`.

![PC2 config](images/day11-lab2-02-pc2-config.png)

**Step 3 – R2 is missing the return route (Error 1).** PC1 can reach R2 (`192.168.12.2`) after the return route is added. `192.168.13.3` still times out, which is expected.

![PC1 pings R2 successfully after the fix](images/day11-lab2-03-r2-route-fixed-pc1-ping.png)

**Step 4 – PC1 can't reach PC2.** `ping 192.168.3.10` shows 100% loss.

![PC1 ping to PC2 fails](images/day11-lab2-04-pc1-ping-pc2-fails.png)

**Step 5 – Traceroute shows where it stops.** Hops 1–3 answer. Hop 4 (PC2) shows `*`.

![Traceroute stops at hop 4](images/day11-lab2-05-traceroute-stops-hop4.png)

**Step 6 – PC2's `eth2` is DOWN (Error 2).** The IP is set, but the state is `DOWN`.

![PC2 eth2 is DOWN](images/day11-lab2-06-pc2-eth2-down.png)

**Step 7 – Fix the order in PC2's config.** Bring the link up before the address and route.

![PC2 config with the link-up line](images/day11-lab2-07-pc2-config-link-up.png)

**Step 8 – PC2 has no default route (Error 3).** `ip route` shows only the connected `192.168.3.0/24`. Add `default via 192.168.3.3`.

![PC2 route table with no default route](images/day11-lab2-08-pc2-no-default-route.png)

**Step 9 – R3 can't reach PC2 (Error 4).** `ping 192.168.3.10 source 192.168.3.3` fails.

![R3 ping to PC2 fails](images/day11-lab2-09-r3-ping-pc2-fails.png)

**Step 10 – R3 has the old MAC for PC2.** The ARP entry for `192.168.3.10` is `5254.0012.5a06`, which is PC2's MAC before the restart.

![R3 ARP table with a stale entry](images/day11-lab2-10-r3-stale-arp.png)

**Step 11 – PC2's MAC changed after restart.** The new MAC is `52:54:00:2d:82:62`.

![PC2 interface with the new MAC](images/day11-lab2-11-pc2-new-mac.png)

**Step 12 – Clear the ARP cache and test again.** After `clear arp-cache`, R3 pings PC2 with 5/5 success, and the ARP entry shows the new MAC.

![R3 ping succeeds after clear arp-cache](images/day11-lab2-12-r3-ping-works-after-clear-arp.png)

### Debugging Method

1. **Traceroute from the source** to find the last hop that answered.
2. **Ping from the device after the stop** (R3 → PC2) to test the forward link.
3. **Check each router:** `show ip route`, `show ip interface brief`, `show arp`.
4. **Check both directions.** A ping only works when the request and the reply both have a route.

### What I Learned

- **Routes must exist both ways.** A correct forward route still fails if the return route is missing.
- **A router far from the source can break a ping.** Here R2 was the problem, not the PCs.
- **MAC addresses can change on restart.** A stale ARP entry breaks traffic even when the IP is correct. `clear arp-cache` fixes it.
- **An IP on a Linux interface doesn't mean it's up.** Check `state UP` in `ip addr`.
- **Put `ip link set up` before the address and route.** Otherwise the later commands can fail without an obvious error.
- **Traceroute stars point to the next hop.** The device after the last reply is the one to check.
