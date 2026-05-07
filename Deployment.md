# Deployment & Networking

## Overview

The Raspberry Pi runs entirely on a home network. Three `systemd` services keep everything running automatically on boot. Cloudflare Tunnel exposes the Node.js server to the internet without requiring port forwarding or a static IP.

---

## Network Setup

1. The Pi is connected to the home router via **ethernet** for reliability.
2. Node.js listens on port **8000** (localhost + LAN).
3. Python GPIO server listens on port **4000** (localhost only — never exposed externally).

---

## systemd Services

All three services live in `/etc/systemd/system/` and are configured to `Restart=always` and start on boot via `WantedBy=multi-user.target`.

### `gpio.service` — Python GPIO Controller

**File:** `/etc/systemd/system/gpio.service`

```ini
[Unit]
Description=GPIO Controller Script
After=network.target

[Service]
ExecStart=/usr/bin/python3 /home/bucks/.playground/homeServer/home-automation-system/piGPIO_controller.py
WorkingDirectory=/home/bucks/.playground/homeServer/home-automation-system
Restart=always
User=bucks

[Install]
WantedBy=multi-user.target
```

### `home-server.service` — Node.js Web Server

**File:** `/etc/systemd/system/home-server.service`

```ini
[Unit]
Description=Node.js Home Automation Server
After=network.target

[Service]
ExecStart=/usr/bin/node /home/bucks/.playground/homeServer/home-automation-system/server.js
WorkingDirectory=/home/bucks/.playground/homeServer/home-automation-system
Restart=always
User=bucks
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
```

### `cloudflared.service` — Cloudflare Tunnel

**File:** `/etc/systemd/system/cloudflared.service`

```ini
[Unit]
Description=Cloudflare Tunnel
After=network.target

[Service]
ExecStart=/usr/local/bin/cloudflared tunnel run home-server
Restart=always
User=bucks

[Install]
WantedBy=multi-user.target
```

---

## Enabling & Starting Services

Run these once after creating the service files:

```bash
sudo systemctl enable cloudflared
sudo systemctl enable home-server
sudo systemctl enable gpio

sudo systemctl start cloudflared
sudo systemctl start home-server
sudo systemctl start gpio
```

After `enable`, each service starts automatically on every reboot. After `start`, they run immediately without needing a reboot.

---

## Cloudflare Tunnel Configuration

**File:** `/home/bucks/.cloudflared/config.yml`

```yaml
tunnel: home-server
credentials-file: /home/bucks/.cloudflared/278e980c-43b9-4315-b59c-fd799a8c30bd.json
ingress:
  - hostname: datacommunication.dpdns.org
    service: http://localhost:8000
  - service: http_status:404
```

The tunnel named `home-server` routes all traffic from `datacommunication.dpdns.org` to the Node.js server on `localhost:8000`. Any request that doesn't match the hostname returns a `404`.

### Linking the Domain to the Tunnel

```bash
cloudflared tunnel route dns home-server datacommunication.dpdns.org
```

This creates the CNAME DNS record in Cloudflare pointing the domain to the tunnel endpoint. Only needs to be run once.

---

## Domain Name

The free domain **`datacommunication.dpdns.org`** was registered via [[DPDNS](https://www.dpdns.org/)](https://www.dpdns.org). The DNS record points to the Cloudflare Tunnel endpoint.

Live URL: **[https://datacommunication.dpdns.org/](https://datacommunication.dpdns.org)**

---

## Checking Service Status

```bash
sudo systemctl status cloudflared
sudo systemctl status home-server
sudo systemctl status gpio
```

To view live logs:

```bash
journalctl -u home-server -f
journalctl -u gpio -f
journalctl -u cloudflared -f
```

---

## Access Control

Since the dashboard is publicly reachable on the internet, access is protected by:
- **Login page** — username/password required
- **bcrypt** password hashing (not plain text)
- **express-session** with a 5-minute rolling timeout
- All routes use `requireAuth` middleware — unauthenticated requests redirect to `/login`

The Python GPIO server at port 4000 is **not reachable from the internet** — only Node.js on localhost can call it.