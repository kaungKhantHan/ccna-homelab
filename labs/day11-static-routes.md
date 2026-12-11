# Day 11 – Static Routes

> 🚧 **Work in progress.** R1's static route is in. R2's return route and the PC1 → PC2 test are next.

**Course:** Jeremy's IT Lab, Day 11 Part 2 (Static Routing). Same triangle as [Day 10](day10-connected-local-routes.md), nothing rebuilt.

In Day 10, PC1 couldn't ping PC2 because each router only knew its own connected networks. Today I tell the routers the way by hand with **static routes**.

## Planning the Path

Before typing anything, I worked out each router's next hop on paper. I drew two possible paths through the triangle:

- 🟢 **Green (direct):** PC1 → R1 → R2 → PC2
- 🟡 **Yellow (via R3):** PC1 → R1 → R3 → R2 → PC2

**First try: two mistakes in the yellow table**

![My first hop table: green correct, yellow has two wrong next hops](images/day11-hop-table-first-try.jpg)

**Corrected version**

![Corrected hop tables with green and yellow paths](images/day11-hop-table-corrected.jpg)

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
| My arrows jumped over a router ("hop 1 skip") | I drew each arrow skipping the next router | The packet stops at **every** router. Draw one arrow per hop: R1 → R2, not PC1 → R2 |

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
