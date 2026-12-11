# 🛜 CCNA Home Lab

A self-hosted network lab I built to practice for the **Cisco CCNA 200-301** exam on real Cisco IOS.

Everything runs on a single mini PC under Proxmox, isolated from my shared apartment Wi-Fi and reachable remotely through Tailscale.

---

## 🧰 Hardware

| Component | Spec |
|---|---|
| Server | HP EliteDesk 800 G2 Mini (35W) |
| CPU | Intel Core i5-6500T — 4 cores, VT-x / VT-d enabled |
| RAM | 24 GB DDR4 SO-DIMM (8 GB + 16 GB, upgraded from 8 GB) |
| Storage | 256 GB Samsung NVMe SSD |
| Router | GL.iNet Beryl AX (GL-MT3000) in repeater mode |

## 💿 Software

| Layer | What | Access |
|---|---|---|
| Hypervisor | Proxmox VE 9.3 (no-subscription repo) | Web UI, local network / Tailscale only |
| Network lab | Cisco Modeling Labs **CML-Free 2.11** (VM 100) | Web UI, local network / Tailscale only |
| Remote access | Tailscale (subnet router on the Beryl) | — |
| Practice | Cisco Packet Tracer (for full-size course labs) | laptop |

## 🗺️ Network Diagram

```mermaid
flowchart LR
    ISP[Shared apartment Wi-Fi] -->|WAN / repeater| BERYL[Beryl AX router<br/>NAT + Tailscale]
    BERYL -->|Ethernet| PVE[Proxmox VE<br/>static IP]
    BERYL -->|Wi-Fi| LAPTOP[My laptop]
    PVE --> CML[VM 100: CML-Free<br/>static IP]
    CML --> LABS[IOL routers / IOL-L2 switches]
```

The Beryl puts the lab behind its own NAT, so nothing on the shared building network can reach it. Remote access goes only through Tailscale — no ports are forwarded to the internet.

## ⚙️ CML VM Settings

| Setting | Value | Why |
|---|---|---|
| CPU | 4 cores, type `host`, `+nested-virt` | CML runs routers as nested VMs |
| Memory | 12 GB, ballooning **off** | CML needs a fixed amount of RAM |
| Disk | 64 GB, discard + SSD emulation | Room for node images and labs |
| Firmware | q35 + OVMF (UEFI), Secure Boot off | CML doesn't support Secure Boot |
| Network | Static IP on the lab LAN | Stable address for the web UI |

CML-Free runs up to **5 routers/switches at once**, so I use CML for focused practice on real IOS and Packet Tracer for larger topologies.

Setup guides: [Proxmox install](setup/proxmox-install.md) · [CML install](setup/cml-install.md)

## 🧪 Labs

| Day | Lab | Topics |
|---|---|---|
| 09 | [Ping & ARP](labs/day09-ping-arp.md) | IPv4 addressing, interface config, ICMP, ARP |
| 10 | [Connected & Local Routes](labs/day10-connected-local-routes.md) | Routing table, C/L routes, default gateway, CML desktop nodes |
| 11 | [Static Routes](labs/day11-static-routes.md) 🚧 | Static routes, next hop, return path, path planning |

## 🔧 Problems I Hit (and How I Fixed Them)

| Problem | Cause | Fix |
|---|---|---|
| No video from the mini PC | It has DisplayPort, not HDMI | DisplayPort → HDMI cable into a USB capture card, viewed in OBS |
| Red "update package database" error | Proxmox defaults to the paid enterprise repo | Disabled enterprise repos, added **No-Subscription** |
| Stuck on HP "Boot Option Restoration" | BIOS rebuilding boot entries after the OS change | Booted `proxmox` from the F9 menu, then fixed the boot order |
| 8 GB RAM not enough | CML alone needs 8 GB+ | Added a 16 GB SO-DIMM → 24 GB total |
| Boot halts on "memory size changed" | HP prompt after a RAM change | Disabled *Prompt on Memory Size Change* in BIOS |
| Server stays off after a power cut | BIOS default | Set *After Power Loss → Power On* |
| New Proxmox user sees nothing | New users have no permissions | Granted `Administrator` on `/` with propagate |

## 📍 Roadmap

- [x] Proxmox install, updates, static IP
- [x] RAM upgrade to 24 GB
- [x] CML-Free install + first lab
- [ ] Finish Tailscale remote access
- [ ] More CCNA labs: static routing, VLANs, OSPF, ACLs

### Later: scaling up

- [ ] Add a physical managed switch, so I can practice VLANs and trunking on real hardware
- [ ] Add more mini PCs and join them into a Proxmox cluster
- [ ] Add a backup power supply (UPS) so the lab survives short outages

---

*Following [Jeremy's IT Lab](https://www.youtube.com/@JeremysITLab) CCNA course.*

*I built and configured this lab myself. I used Claude (AI) for guidance and planning along the way and to help write up these docs.*
