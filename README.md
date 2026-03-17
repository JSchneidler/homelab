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
- **Traefik** — handles all inbound HTTP/HTTPS traffic, automatic Let's Encrypt wildcard cert via DNS-01 challenge (AWS Route53)

### `network/` — DNS & Network Metrics
- **AdGuardHome** — LAN DNS server with ad blocking and local DNS rewrites
- **adguard-exporter** — Prometheus metrics for AdGuard
- **unifi-poller** — scrapes UniFi controller metrics into Prometheus

### `ai/` — Local AI & Automation
- **Ollama** (GPU-accelerated) — runs local LLMs (llama3.2 by default)
- **Open WebUI** — ChatGPT-style interface for Ollama
- **n8n** — workflow automation with AI integrations
- **Qdrant** — vector database for RAG pipelines
- **Postgres** — backend database for n8n

### `media/` — Media Server
- **Jellyfin** (GPU-accelerated transcoding) — media streaming

### `home/` — Home Automation
- **Home Assistant** — central home automation hub (macvlan, dedicated LAN IP)
- **Mosquitto** — MQTT broker for IoT devices
- **Zigbee2mqtt** — Zigbee coordinator bridge
- **Bifrost** — Philips Hue Bridge emulator (macvlan, dedicated LAN IP)

### `monitoring/` — Observability
- **Grafana** — dashboards and alerting
- **Prometheus** — metrics collection (30-day retention)
- **Loki** — log aggregation
- **Portainer** — Docker container management UI
- **Uptime Kuma** — service uptime monitoring
- **node-exporter** — host system metrics
- **cAdvisor** — container resource metrics

### `security/` — Network IDS
- **Zeek** — passive network traffic analysis (host network mode, tap interface)
- **Promtail** — ships Zeek logs to Loki

### `nextcloud/` — File Sync
- **Nextcloud AIO** — manages its own sub-containers via Docker socket

## Networking

Two shared external Docker networks must exist before starting any stacks:

```bash
docker network create proxy    # service exposure via Traefik
docker network create metrics  # Prometheus scrape targets
```

Home Assistant and Bifrost use a **macvlan** network on `enp5s0`, giving them dedicated LAN IPs (192.168.1.242 and 192.168.1.241). HA is also on the `proxy` network for Traefik routing.

Zeek runs in **host network mode** and captures on a dedicated tap interface (`enp3s0`) — a passive mirror port, not a standard NIC.

## TLS & DNS

All services are served over HTTPS at `*.jschneidler.com`. Traefik obtains a wildcard certificate via Let's Encrypt DNS-01 challenge using AWS Route53. AdGuard rewrites `*.jschneidler.com` to the server's LAN IP so internal clients resolve services locally without split-horizon issues.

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

Samba shares: `Media` (read-only) and `homelab` (read-write).

## Ansible

The `ansible/` directory contains playbooks for provisioning the host itself (`ansible_connection: local`):

| Playbook        | Purpose                                                |
| --------------- | ------------------------------------------------------ |
| `bootstrap.yml` | Base system setup, Docker, NVIDIA drivers, Samba, etc. |
| `desktop.yml`   | Desktop environment configuration                      |
| `bluetooth.yml` | Bluetooth setup                                        |

Variables live in `vars.yml`.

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

## Secrets

`.env` files are used for secrets in `proxy/`, `ai/`, and `network/`. These are never committed. See each stack's `docker-compose.yml` for required variables.
