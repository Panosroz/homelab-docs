# kavlispera / homelab

Headless Debian homelab server running containerized self-hosted services, private DNS/VPN routing, local file shares, and a modded Minecraft server.

## Hardware & Base OS
- **Machine:** Intel NUC 11 Essential (`NUC11ATKC4000`)
- **Memory:** 8 GB RAM
- **OS:** Debian (headless)
- **Container Management:** Docker, Portainer, Cockpit

## Services Stack
| Service | Purpose |
| :--- | :--- |
| **Tailscale** | Encrypted mesh VPN for remote access without opening router ports |
| **Pi-hole** | Network-wide ad/tracker blocking with Tailscale DNS overrides |
| **Caddy** | Reverse proxy for local/tailnet services |
| **Vaultwarden** | Self-hosted password manager |
| **Samba** | Local network file sharing (e.g., offline e-book library) |
| **OpenBooks** | Self-hosted e-book utility |
| **Uptime Kuma v2** | Service uptime monitoring & alerts |
| **Minecraft (Fabric 1.16.5)** | Performance-tuned modded server with Simple Voice Chat |

## How Traffic Flows
- **Remote access:** Devices connect over Tailscale -> hit Pi-hole for DNS resolution -> route through Caddy to the right container.
- **No exposed ports:** Everything stays inside the local LAN or tailnet (except game traffic as needed).

## Quick Rebuild Notes
1. Install headless Debian and Docker + Docker Compose.
2. Clone this repo and create a `.env` file from `.env.example` for each stack.
3. Deploy each stack with `docker compose up -d`.
