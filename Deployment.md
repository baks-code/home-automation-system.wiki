# Deployment & Networking

## Overview

The Raspberry Pi runs entirely on a home network. Cloudflare Tunnel exposes the Node.js server to the internet without requiring port forwarding or a static IP.

---

## Network Setup

1. The Pi is connected to the home router via **ethernet** for reliability.
2. Node.js listens on port **8000** (localhost + LAN).
3. Python GPIO server listens on port **4000** (localhost only — never exposed externally).

---

## Cloudflare Tunnel

A Cloudflare Tunnel (`cloudflared`) creates an outbound-only encrypted connection from the Pi to Cloudflare's edge. This means:
- No inbound ports need to be opened on the router.
- The Pi's local IP address is never exposed.
- HTTPS is handled by Cloudflare automatically.

### Setup Steps (summary)
1. Install `cloudflared` on the Pi.
2. Authenticate with `cloudflare login`.
3. Create a tunnel pointing to `http://localhost:8000`.
4. Configure the tunnel to run as a system service so it starts on boot.

---

## Domain Name

The free domain **`datacommunication.dpdns.org`** was registered via [[DuckDNS / DPDNS](https://www.dpdns.org/)](https://www.dpdns.org). The DNS record points to the Cloudflare Tunnel endpoint.

Live URL: **[https://datacommunication.dpdns.org/](https://datacommunication.dpdns.org)**

---

## Access Control

Since the dashboard is publicly reachable on the internet, access is protected by:
- **Login page** — username/password required
- **bcrypt** password hashing (not plain text)
- **express-session** with a 5-minute rolling timeout
- All routes use `requireAuth` middleware — unauthenticated requests redirect to `/login`

The Python GPIO server at port 4000 is **not reachable from the internet** — only Node.js on localhost can call it.