# Proxmox VE Install

How I turned an HP EliteDesk 800 G2 Mini into a headless Proxmox server.

## What I Used

- HP EliteDesk 800 G2 Mini (shipped with Windows 11 Pro)
- USB drive flashed with the Proxmox VE ISO using Rufus (DD mode)
- DisplayPort → HDMI cable + UGREEN USB capture card (laptop as a monitor via OBS)
- USB keyboard
- Ethernet to a LAN port on the GL.iNet Beryl AX

## Steps

1. **Checked the hardware** in Windows Task Manager: 8 GB RAM, 1 of 2 slots used. Confirmed the Windows license was a digital license linked to my Microsoft account, then wiped it.
2. **BIOS (F10):** Advanced → System Options → enabled **VT-x** and **VT-d**.
3. **Booted the installer (F9)** from the USB stick.
4. **Install options:**
   - Target disk: `/dev/nvme0n1` (256 GB Samsung NVMe), ext4
   - Timezone: America/Toronto
   - Management interface: `nic0`
   - Static IP on the Beryl's LAN, with the Beryl as gateway and DNS. I picked an address outside the Beryl's DHCP pool so nothing else can take it.
5. **Logged in** to the Proxmox web interface from my laptop (self-signed certificate warning is expected).
6. **Fixed updates:** disabled the `pve-enterprise` and `ceph` enterprise repos, added the **No-Subscription** repo, then Refresh → Upgrade → Reboot.
7. **Created a personal admin account** (realm `pve`) and granted the `Administrator` role on `/` with propagate, so I don't use `root` day-to-day.

## BIOS Settings for a Headless Server

| Setting | Value | Why |
|---|---|---|
| Virtualization Technology (VT-x) | Enabled | Required for VMs |
| VT-d | Enabled | Device passthrough later |
| After Power Loss | **Power On** | Comes back by itself after an outage |
| Prompt on Memory Size Change | Off | Won't stall at boot waiting for Enter |
| UEFI Boot Order | `M.2: proxmox` first | Boots straight into Proxmox |

## RAM Upgrade

Added a 16 GB DDR4 SO-DIMM (260-pin, 1.2 V, non-ECC) to the empty slot: **8 GB + 16 GB = 24 GB**. Proxmox picked it up automatically (23.35 GiB usable).
