# Home Server

A server I'm running as a small self-hosted homelab.

## Hardware

| Component | Spec |
|---|---|
| CPU | Intel Core i7-4770 @ 3.40GHz — 4 cores / 8 threads |
| RAM | 32 GB |
| GPU | NVIDIA GTX 1660 SUPER |
| OS | Ubuntu |

## Storage

- **149 GB SSD** — boot drive (`/`, EFI partition)
- **2× 1 TB HDD** — mounted separately as `/mnt/disk1` and `/mnt/disk2` for bulk storage
- **~2 TB** at `/mnt/cloud` (rclone or similar) for offsite/overflow storage

## Network

- **Tailscale** 
- **Cloudflare Tunnel** (`cloudflared`) to not port-forwarding (for example [my site](https://www.hrasvx.dev))
- **Docker**

## Running Services

**System services**
- **Local AI**
- **Pi-hole**
- **nginx**
- **cloudflared**
- **Samba (smbd)**
- **Tailscale**
- **playit**
- **Discord bot service**
- **Node.js stats API**
- **chrony**

---
