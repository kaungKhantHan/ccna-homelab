# Cisco Modeling Labs (CML-Free) on Proxmox

CML 2.11 officially supports Proxmox VE. CML-Free needs no license and includes IOL (router), IOL-L2 (switch) and ASAv images.

## Downloads (Cisco Software Central → CML-Free 2.11)

| File | Use |
|---|---|
| `cml2_f_2.11.0-4_amd64-4-iso.zip` | Installer ISO |
| `refplat-20261113-free-iso.zip` | Router/switch images |

Only the files with `free` or `_f_` in the name work without a paid license. Cisco also requires a complete mailing address on your account before downloads work.

Both ISOs were extracted and uploaded to **local (pve) → ISO Images**.

## VM Settings (VM 100)

| Tab | Setting |
|---|---|
| General | Name `cml`, Advanced on |
| OS | ISO `cml2_2.11.0-4_amd64-4.iso`, Linux |
| System | Machine **q35**, BIOS **OVMF (UEFI)**, EFI disk on local-lvm, **Pre-Enroll keys off**, QEMU Agent on |
| Disks | 64 GB, local-lvm, Discard + SSD emulation |
| CPU | 4 cores, type **host**, `nested-virt` On |
| Memory | 12288 MB, **ballooning off** |
| Network | vmbr0, VirtIO |

Then **Hardware → Add → CD/DVD Drive** (SATA) with the refplat ISO, before the first boot.

## Setup Wizard Choices

| Step | Choice |
|---|---|
| Deployment | Standalone All-in-One (one NIC, so no cluster) |
| Hostname | `cml-controller` |
| System user | Separate account for Cockpit (system admin) |
| Controller user | Separate account for the CML web UI |
| IPv4 | **Static** IP on the lab LAN, Beryl as gateway/DNS |
| MTU | 1500 |
| Optional services | OpenSSH, PATty, Auth Rate Limiter |
| Disk | Grew `/dev/sda2` by 48 GB → lv_root 10 GB, lv_var 51.5 GB |

## Notes

- **5-node limit:** CML-Free runs up to 5 routers/switches at once, across all running labs. Unmanaged switches and external connectors don't count, and hosts (Alpine, Ubuntu, etc.) have their own separate limit of 5.
- **Memory looks high in Proxmox** (~77% of 12 GB) even when CML's own dashboard shows ~12%. Proxmox counts Linux page cache as used because ballooning is off and no guest agent is running.
- **Saving work:** `copy run start` on each node, Lab → Extract Configs, then Export the lab `.yaml`. Stop labs instead of deleting them.
