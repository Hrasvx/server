# Home Server

A little server I'm running as a small self-hosted homelab, it's got: automation, file sharing, personal cloud, DNS-level ad-blocking (pi-hole), all under reverse proxy and a Cloudflare tunnel.

## Hardware

| Component | Spec |
|---|---|
| CPU | Intel Core i7-4770 @ 3.40GHz — 4 cores / 8 threads |
| RAM | 30 GB |
| GPU | NVIDIA GeForce GT 730 |
| OS | Ubuntu (planning on switching) |

Not a purpose-built NAS, just something that I found laying around.

## Storage

- **149 GB SSD** — boot drive (`/`, EFI partition)
- **2× 931 GB HDD** — mounted separately as `/mnt/disk1` and `/mnt/disk2` for bulk storage
- **~1.8 TB** at `/mnt/cloud` (rclone or similar) for offsite/overflow storage

## Network

- **Tailscale** for secure remote access to the server
- **Cloudflare Tunnel** (`cloudflared`) for exposing services to the internet without port-forwarding (for example [my site](https://www.hrasvx.dev))
- **Docker** networking for containerized services (bridge networks per stack)

## Running Services

**Containerized (Docker)**
- [n8n](https://n8n.io/)  workflow automation
- [Filebrowser](https://filebrowser.org/)  web-based file management

**System services**
- **Pi-hole** — network-wide DNS ad-blocking
- **nginx** — reverse proxy in front of local services
- **cloudflared** — Cloudflare Tunnel client
- **Samba (smbd)** — LAN file sharing
- **Tailscale** — mesh VPN for remote access
- **playit** — tunneling agent
- **CUPS** — network printing
- **Discord bot service** — discord bot for gameserver integration
- **Node.js stats API** — API for my website server stats
- **chrony** — NTP time sync

---
