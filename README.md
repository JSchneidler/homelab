# Homelab — Joracle

A self-hosted infrastructure stack running on a single Linux server with an NVIDIA GPU. Everything is containerized with Docker Compose, organized into purpose-built stacks, and exposed through a Traefik reverse proxy with automatic TLS.

## Architecture Overview

```
Internet / Tailscale
        │
    Traefik (TLS termination, *.jschneidler.com)
        │
  ┌─────┴──────────────────────────────────────────┐
  │                Docker Stacks                    │
  │                                                 │
  │  proxy/       network/      ai/                 │
  │  media/       home/         monitoring/         │
  │  security/    nextcloud/                        │
  └─────────────────────────────────────────────────┘
        │
  AdGuard DNS (LAN resolver, rewrites *.jschneidler.com → LAN IP)
```

Remote access via **Tailscale** — joracle acts as a subnet router, and Tailscale clients use AdGuard for DNS, so all services resolve correctly from anywhere.

## Stacks

### `proxy/` — Reverse Proxy
- **Traefik** — handles all inbound HTTP/HTTPS traffic, automatic Let's Encrypt wildcard cert via DNS-01 challenge (Cloudflare), and exports its own Prometheus metrics on a dedicated `:8082` entrypoint

### `network/` — DNS & Network Metrics
- **AdGuardHome** — LAN DNS server with ad blocking and local DNS rewrites
- **adguard-exporter** — Prometheus metrics for AdGuard
- **unpoller** — Prometheus metrics for UniFi controller

### `ai/` — Local AI & Automation
- **Ollama** (GPU-accelerated) — runs local LLMs (llama3.2 pulled on first start)
- **Open WebUI** — ChatGPT-style interface for Ollama, with Qdrant-backed RAG
- **n8n** — workflow automation with AI integrations
- **Qdrant** — vector database for RAG pipelines
- **Postgres** — backend database for n8n

### `media/` — Media Server
- **Jellyfin** (GPU-accelerated NVENC transcoding) — media streaming, libraries mounted read-only from `/mnt/seagate-8tb/media/`

### `home/` — Home Automation
- **Home Assistant** — central home automation hub (macvlan, dedicated LAN IP)
- **Mosquitto** — MQTT broker for IoT devices
- **Zigbee2mqtt** — Zigbee coordinator bridge (`/dev/ttyUSB0`)
- **Bifrost** — Philips Hue Bridge emulator (macvlan, dedicated LAN IP)

### `monitoring/` — Observability
- **Grafana** — dashboards and alerting
- **Prometheus** — metrics collection (30-day retention)
- **Loki** — log aggregation
- **Alloy** — log shipper: receives router syslog over UDP and tails Zeek logs, forwarding both to Loki
- **Homepage** — service dashboard at `dash.jschneidler.com`
- **Portainer** — Docker container management UI
- **Uptime Kuma** — service uptime monitoring
- **node-exporter** — host system metrics
- **cAdvisor** — container resource metrics

### `security/` — Network IDS
- **Zeek** — passive network traffic analysis (host network mode, tap interface). Writes to a named volume that the `monitoring/` stack mounts read-only, so start `security/` before `monitoring/`.

### `nextcloud/` — File Sync
- **Nextcloud AIO** — manages its own sub-containers via Docker socket

## Networking

Two shared external Docker networks must exist before starting any stacks:

```bash
docker network create proxy    # service exposure via Traefik
docker network create metrics  # Prometheus scrape targets
```

(`bootstrap.yml` creates these for you.) Most stacks also define a private `backend` network for internal service-to-service traffic that shouldn't be reachable through Traefik.

Home Assistant and Bifrost use a **macvlan** network on `enp5s0`, giving them dedicated LAN IPs (192.168.1.242 and 192.168.1.241). HA is also on the `proxy` network for Traefik routing. DHCP on the router is capped at .239 so the macvlan range (.240/28) stays free.

Zeek runs in **host network mode** and captures on a dedicated tap interface (`enp3s0`) — a passive mirror port, not a standard NIC.

A few ports are published directly because Traefik can't proxy them: AdGuard DNS (53 tcp/udp) and Alloy's router syslog listener (514/udp).

## TLS & DNS

All services are served over HTTPS at `*.jschneidler.com`. Traefik obtains a wildcard certificate via Let's Encrypt DNS-01 challenge using **Cloudflare** — set `CF_DNS_API_TOKEN` in `proxy/.env`. Certificates persist in `proxy/certs/acme.json`.

AdGuard rewrites `*.jschneidler.com` to the server's LAN IP so internal clients resolve services locally without split-horizon issues. The host itself points at AdGuard on localhost; `bootstrap.yml` disables the systemd-resolved stub listener to free port 53.

Standard Traefik label pattern:
```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.<service>.rule=Host(`<service>.jschneidler.com`)"
  - "traefik.http.routers.<service>.entrypoints=websecure"
  - "traefik.http.routers.<service>.tls=true"
  - "traefik.http.routers.<service>.tls.certresolver=letsencrypt"
  - "traefik.http.services.<service>.loadbalancer.server.port=<port>"
```

## Host

| Property      | Value                               |
| ------------- | ----------------------------------- |
| Hostname      | `joracle`                           |
| OS            | Ubuntu (with NVIDIA GPU drivers)    |
| LAN interface | `enp5s0` (192.168.1.0/24)           |
| Tap interface | `enp3s0` (passive capture for Zeek) |
| Storage       | 8TB at `/mnt/seagate-8tb/`          |
| Remote access | Tailscale (subnet router)           |

Samba shares: `Seagate` (read-only) and `homelab` (read-write).

## Ansible

The `ansible/` directory contains playbooks for provisioning the host itself. The inventory (`hosts.yml`) maps the `homelab` group to `localhost` with `ansible_connection: local`, and `ansible.cfg` enables privilege escalation by default.

| Playbook        | Purpose                                                                 |
| --------------- | ----------------------------------------------------------------------- |
| `bootstrap.yml` | Base system: packages, SSH hardening, netplan, DNS, Seagate mount, sensors driver, Samba, macvlan/promisc systemd units, NVIDIA drivers, Docker + NVIDIA container toolkit, Tailscale |
| `desktop.yml`   | KDE Plasma, SDDM, Pipewire, i386 GPU libraries, gaming packages, Chrome |
| `bluetooth.yml` | Bluetooth setup                                                         |
| `clonehero.yml` | `hid-ghlive` DKMS driver for Guitar Hero Live controllers               |

Variables live in `vars.yml`; `netplan.yaml.j2` and `smb.conf.j2` are the config templates.

### Bootstrap Steps

```bash
# 1. Copy your SSH key to the server
ssh-copy-id jordan@joracle

# 2. Allow passwordless sudo (run on server)
sudo visudo  # add: jordan ALL=(ALL) NOPASSWD: ALL

# 3. Install Ansible
sudo apt install -y pipx
pipx install --include-deps ansible

# 4. Run the bootstrap playbook
ansible-playbook ansible/bootstrap.yml

# 5. Create Samba user
sudo smbpasswd -a jordan
```

Post-bootstrap, manually: add the AdGuard DNS rewrites for the base domain and wildcard, cap the router's DHCP range at .239, and approve the subnet route in the Tailscale admin console.

## Secrets

`.env` files are used for secrets in `proxy/`, `ai/`, and `network/`. These are never committed. See each stack's `docker-compose.yml` for required variables.
