# ARR Stack on k3s (Raspberry Pi 5)

This repository contains a self-hosted **media automation stack** deployed on a lightweight **k3s cluster** running on a **Raspberry Pi 5 (8 GB RAM)**.  
It includes the full *ARR* suite (Sonarr, Radarr, Prowlarr, Bazarr, Jellyfin, and a Download Client) — all orchestrated with Kubernetes Deployments, ClusterIP Services, and Traefik Ingress routes.

---

## Stack Overview

| Application | Purpose | Service (ClusterIP) | Ingress Host | Default Port |
|--------------|----------|--------------------|---------------|---------------|
| **Prowlarr** | Indexer manager | `prowlarr` | `prowlarr.example.home` | 9696 |
| **Downloader** | Download client (qBittorrent image) | `downloader` | `downloader.example.home` | 8080 |
| **Sonarr** | TV shows manager | `sonarr` | `sonarr.example.home` | 8989 |
| **Radarr** | Movies manager | `radarr` | `radarr.example.home` | 7878 |
| **Bazarr** | Subtitles manager | `bazarr` | `bazarr.example.home` | 6767 |
| **Jellyfin** | Media server / Player | `jellyfin` | `jellyfin.example.home` | 8096 |

All components run in the **`arr`** namespace.

---

## Architecture

```
                ┌──────────────────────────────┐
                │        Traefik Ingress       │
                │  (*.example.home)            │
                └────────────┬─────────────────┘
                             │
 ┌───────────────ClusterIP Services───────────────┐
 │                                                │
 │ prowlarr   → 9696  → prowlarr Deployment       │
 │ downloader → 8080  → downloader Deployment     │
 │ sonarr     → 8989  → sonarr Deployment         │
 │ radarr     → 7878  → radarr Deployment         │
 │ bazarr     → 6767  → bazarr Deployment         │
 │ jellyfin   → 8096  → jellyfin Deployment       │
 │                                                │
 └────────────────────────────────────────────────┘
```

All inter-service traffic is internal (Kubernetes networking).  
External access (e.g. from your LAN or Tailscale) goes through Traefik.

---

## Internal Communication (no changing IPs)

Each app talks to the others via **stable Service DNS names**:

| From | To | Example URL |
|------|----|--------------|
| Sonarr | Downloader | `http://downloader:8080` |
| Radarr | Downloader | `http://downloader:8080` |
| Prowlarr | Sonarr | `http://sonarr:8989` |
| Prowlarr | Radarr | `http://radarr:7878` |

Do not use Pod IPs (`10.42.x.x`). These change whenever a Pod restarts — Service names are stable forever.

---

## Volumes and Data

All configuration and media paths are mounted from the Raspberry Pi host using `hostPath` volumes:

| Mount | Host Path | Container Path |
|--------|------------|----------------|
| Configs | `/data/arr/config/<app>` | `/config` |
| Downloads | `/data/arr/downloads` | `/downloads` |
| Incomplete | `/data/arr/incomplete` | `/incomplete` |
| Media library | `/data/arr/media` | `/media` |

You can adjust these paths in the YAML to match your storage layout (SSD, NAS, etc.).

---

## Access

Once Traefik is configured in k3s, access the apps via browser:

```
http://sonarr.example.home
http://radarr.example.home
http://prowlarr.example.home
http://downloader.example.home
http://bazarr.example.home
http://jellyfin.example.home
```

If you are using Tailscale, you can expose Traefik or the node’s IP for secure remote access.

---

## Deployment

Apply the entire stack with:

```bash
kubectl apply -f arr-stack.yaml
```

Verify that everything is running:

```bash
kubectl get pods,svc,ingress -n arr
```

---

## Optional Improvements

- Convert to Helm chart for easier customization  
- Switch `hostPath` to PersistentVolumeClaims (PVCs)  
- Use Kubernetes Secrets for credentials  
- Add monitoring (Prometheus + Grafana + Loki)

---

### Notes

- Base images are from [linuxserver.io](https://docs.linuxserver.io/).
- Designed for single-node homelab deployments, but fully portable to any Kubernetes cluster.
- The example uses `*.example.home` as Ingress domains — change them to match your local DNS or Tailscale setup.
