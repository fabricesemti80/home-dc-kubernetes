# 📚 App Catalog

This document provides an index of all applications deployed in the Kubernetes cluster.

## ☸️ Cluster Overview

| Namespace               | App Count | Description                                         |
| ----------------------- | --------- | --------------------------------------------------- |
| media                   | 12        | Media management and playback                       |
| network                 | 5         | DNS, Cloudflare tunnel and gateway                  |
| argo-system             | 1         | Argo CD                                             |
| kube-system             | 6         | Cilium, CoreDNS, GPU operator and system components |
| default                 | 2         | Homepage and Echo                                   |
| storage                 | 1         | Local-path provisioner                              |
| ci-cd                   | 2         | Actions runner controller and runner set            |
| cert-manager            | 1         | Certificate manager                                 |
| doppler-operator-system | 1         | Doppler operator                                    |
| fitness                 | 1         | openGym workout tracker                             |
| trading                 | 1         | Freqtrade crypto bot (dry-run)                      |
| dev                     | 1         | AWX (Ansible automation)                            |
| hermes                  | 2         | Hermeum operator and Hermes Agent (pilot)           |

---

## 📦 Applications by Namespace

### 🤖 hermes

| App          | Type                | Image                                       | Port | Domain                                                                                                                                                                                                            | Cluster     | Storage       |
| ------------ | ------------------- | ------------------------------------------- | ---- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- | ------------- |
| Hermes Agent | AI agent (operator) | docker.io/nousresearch/hermes-agent:v0.22.6 | 8642 | hermes.krapulax.dev (public HTTPS, Cloudflare Access) / hermes-api.krapulax.home (internal HTTP); Webapp: hermes.krapulax.home / hermes-app.krapulax.home (internal HTTP), hermes-app.krapulax.dev (public HTTPS) | app-cluster | longhorn, 5Gi |

API only, no UI (`/` returns 404). Public at `https://hermes.krapulax.dev` behind a
Cloudflare Access policy that allows one email (`home-dc-terraform`,
`cloudflare/variables.tf`); also `http://hermes-api.krapulax.home` internally.
The gateway Webapp (browser UI and Hermes Mobile, port 9120) is `http://hermes.krapulax.home`
(also `http://hermes-app.krapulax.home`) internally and `https://hermes-app.krapulax.dev`
publicly (no Cloudflare Access). Sign-in: the browser uses the password login
(`HERMES_DASHBOARD_BASIC_AUTH_*`); Hermes Mobile can use either that or
`HERMES_DASHBOARD_SESSION_TOKEN`.
Both API routes need the operator-generated `API_SERVER_KEY`; `kubectl port-forward` also
works. The Backrest opt-out is deliberate for the pilot. See
`docs/architecture/hermes-app.md`.

### 🏋️ fitness

| App     | Type            | Image                                                 | Port | Domain                                                                      | Cluster     | Storage       |
| ------- | --------------- | ----------------------------------------------------- | ---- | --------------------------------------------------------------------------- | ----------- | ------------- |
| openGym | Workout tracker | ghcr.io/duartesantos8/opengym-api + opengym-web:1.4.6 | 80   | opengym.krapulax.dev (public HTTPS) / opengym.krapulax.home (internal HTTP) | app-cluster | longhorn, 5Gi |

openGym's stateless `opengym-mcp:1.4.6` connector is served at
`https://opengym.krapulax.dev/mcp` through the existing web route; its MCP
and API services are ClusterIP-only (3100 and 3000). Public account
registration is invite-only; Claude/ChatGPT OAuth grants scoped access.

### 🎬 media

| App            | Type             | Image                            | Port  | Domain                                                     | Notes                                                        |
| -------------- | ---------------- | -------------------------------- | ----- | ---------------------------------------------------------- | ------------------------------------------------------------ |
| filebrowser    | Web File Manager | ghcr.io/gtsteffaniak/filebrowser | 8080  | files.krapulax.home                                        | Read/write NAS media; Longhorn state                         |
| chaptarr       | Book Manager     | docker.io/chaptarr/chaptarr      | 8789  | chaptarr.krapulax.dev / chaptarr.krapulax.home             | Ebook and audiobook imports; Longhorn config and NAS media   |
| audiobookshelf | Book Server      | ghcr.io/advplyr/audiobookshelf   | 13378 | audiobookshelf.krapulax.dev / audiobookshelf.krapulax.home | Playback and reading; Longhorn state and read-only NAS media |
| jellyfin       | Media Server     | lscr.io/linuxserver/jellyfin     | 8096  | jelly.krapulax.dev                                         | Media player; Longhorn config + cache                        |
| jellyseerr     | Request Manager  | seerr-team/seerr                 | 5055  | requests.krapulax.dev                                      | Media requests; Longhorn config                              |
| immich         | Photo Management | ghcr.io/immich-app/immich-server | 2283  | photos.krapulax.dev                                        | Photo/video backup; Longhorn DB/Redis/ML                     |
| prowlarr       | Indexer Manager  | lscr.io/linuxserver/prowlarr     | 9696  | prowlarr.krapulax.dev                                      | Usenet/Torrent indexers; Longhorn config                     |
| qbittorrent    | Torrent Client   | lscr.io/linuxserver/qbittorrent  | 8080  | qbittorrent.krapulax.dev                                   | Torrent downloads; Longhorn config                           |
| radarr         | Movie Manager    | lscr.io/linuxserver/radarr       | 7878  | radarr.krapulax.dev                                        | Movie automation; Longhorn config                            |
| sonarr         | TV Manager       | lscr.io/linuxserver/sonarr       | 8989  | sonarr.krapulax.dev                                        | TV automation; Longhorn config                               |
| sabnzbd        | Usenet Client    | lscr.io/linuxserver/sabnzbd      | 8080  | sabnzbd.krapulax.dev                                       | Usenet downloads; Longhorn config                            |
| recyclarr      | Sync Tool        | ghcr.io/recyclarr/recyclarr      | -     | -                                                          | Sonarr/Radarr sync; Longhorn config                          |

### 📈 trading

| App       | Type        | Image                  | Port | Domain                  | Notes                                                                          |
| --------- | ----------- | ---------------------- | ---- | ----------------------- | ------------------------------------------------------------------------------ |
| freqtrade | Trading Bot | freqtradeorg/freqtrade | 8080 | freqtrade.krapulax.home | Dry-run only; internal UI; LLM entry veto; data on Longhorn (`freqtrade-data`) |

### 🛠️ dev

| App | Type               | Image                                  | Port | Domain                               | Notes                                                                                              |
| --- | ------------------ | -------------------------------------- | ---- | ------------------------------------ | -------------------------------------------------------------------------------------------------- |
| awx | Ansible Automation | quay.io/ansible/awx (via awx-operator) | 80   | awx.krapulax.dev / awx.krapulax.home | awx-operator 2.19.1 (chart 3.2.0); operator-managed Postgres on Longhorn (10Gi); DB backup pending |

### 🔹 network

| App               | Type           | Image                     | Port | Notes               |
| ----------------- | -------------- | ------------------------- | ---- | ------------------- |
| cloudflare-dns    | DNS Controller | bitnami/k8s-sidecar       | -    | External DNS        |
| cloudflare-tunnel | Tunnel         | cloudflare/cloudflared    | -    | Cloudflare Tunnel   |
| k8s-gateway       | Gateway        | projectsorted/k8s-gateway | -    | DNS discovery       |
| envoy-gateway     | Gateway API    | envoyproxy/gateway        | -    | App-cluster ingress |
| technitium-dns    | DNS Controller | external-dns              | -    | Internal DNS sync   |

### 💾 storage

The app-cluster apps use Longhorn (`ReadWriteOnce`, 3 replicas) for config, state, caches and queues. The `local-path` provisioner stays deployed but no app-cluster claim uses it any more (old claims deleted 2026-11-10).

| App      | Type          | Chart             | Port | Domain                 | Notes                                                                                                                                                                                                             |
| -------- | ------------- | ----------------- | ---- | ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| longhorn | Block storage | longhorn/longhorn | 80   | longhorn.krapulax.home | Default StorageClass, 3 replicas on passthrough SSDs, internal UI only, auto-sync (no prune or self-heal; patch chart bumps automerge), used by every app-cluster app claim; [runbook](../operations/longhorn.md) |

### 🔹 argo-system

| App     | Type   | Image            | Port | Domain                                | Notes             |
| ------- | ------ | ---------------- | ---- | ------------------------------------- | ----------------- |
| argo-cd | GitOps | argoproj/argo-cd | 8080 | argo.krapulax.dev, argo.krapulax.home | GitOps controller |

### 🔹 kube-system

| App            | Type            | Image                                    | Notes                    |
| -------------- | --------------- | ---------------------------------------- | ------------------------ |
| cilium         | CNI             | cilium/cilium                            | App-cluster networking   |
| coredns        | DNS             | registry.k8s.io/coredns                  | Cluster DNS              |
| reloader       | Config Reloader | stakater/reloader                        | Config restart watcher   |
| metrics-server | Metrics         | registry.k8s.io/metrics-server           | Resource metrics         |
| spegel         | Mirror          | ghcr.io/spegel/spegel                    | Image mirror             |
| gpu-operator   | GPU             | nvcr.io/nvidia/cloud-native/gpu-operator | NVIDIA device management |

### 🔹 default

| App      | Type      | Image                        | Port | Domain                                        | Notes          |
| -------- | --------- | ---------------------------- | ---- | --------------------------------------------- | -------------- |
| echo     | Test      | hashicorp/http-echo          | 5678 | echo.krapulax.dev, echo.krapulax.home         | Test endpoint  |
| homepage | Dashboard | ghcr.io/gethomepage/homepage | 3000 | homepage.krapulax.dev, homepage.krapulax.home | Home dashboard |

### 🔹 doppler-operator-system

| App              | Type    | Image                                       | Notes            |
| ---------------- | ------- | ------------------------------------------- | ---------------- |
| doppler-operator | Secrets | mirror.gcr.io/dopplerhq/kubernetes-operator | Doppler operator |

### ☸️ infra-cluster

Argo CD on `app-cluster` also deploys these `infra-cluster` workloads:

| App                          | Type       | Image                                       | Notes                                                             |
| ---------------------------- | ---------- | ------------------------------------------- | ----------------------------------------------------------------- |
| doppler-operator-infra       | Secrets    | mirror.gcr.io/dopplerhq/kubernetes-operator | Doppler operator                                                  |
| reloader-infra               | Reloader   | stakater/reloader                           | Config reload watcher                                             |
| uptime-kuma-infra            | Monitoring | louislam/uptime-kuma                        | Uptime monitoring (`uptime.krapulax.dev`, `uptime.krapulax.home`) |
| cloudflare-tunnel-infra      | Tunnel     | cloudflare/cloudflared                      | Cloudflare Tunnel                                                 |
| envoy-gateway-infra          | Gateway    | envoyproxy/gateway                          | Gateway API implementation                                        |
| tailscale-infra              | Tailscale  | tailscale/tailscale                         | Tailscale operator                                                |
| technitium-dns-infra         | DNS Sync   | external-dns                                | Internal DNS records                                              |
| technitium-infra             | DNS        | technitium/dns-server                       | DNS admin/server                                                  |
| local-path-provisioner-infra | Storage    | rancher/local-path-provisioner              | Local PV provisioner                                              |

Both clusters also have a `nas-backup` GitOps Application provisioning the retained
`backups/k8s-backup` NFS claim; no storage-server image runs for this target.
The Backrest replacement adds independent `backrest-app` / `backrest-infra`
instances in `backups`, using pinned upstream Backrest v1.14.1. Internal UIs:
`backrest.krapulax.home` and `backrest-infra.krapulax.home`.
See the [Backrest runbook](../operations/backrest.md) for coverage and cutover gates.
Kestra and the KubeVirt/CDI/Manager trial are removed from desired configuration.
Their runtime was removed by the [ordered retirement procedure](../architecture/nas-backup-target.md#kestra--kubevirt-retirement);
its namespaces and leftovers were removed on 2026-11-09, and the three `Released`
PVs they left on the infra cluster (Kestra object store, Kestra PostgreSQL and the
old LiteLLM PostgreSQL) were deleted with their directories on 2026-11-11 (#562,
[record](../architecture/nas-backup-target.md#retained-volumes-deleted-2026-11-11-issue-562)).

---

## 📝 Image Summary

### 🔹 LinuxServer.io (lscr.io)

-   jellyfin, jellyseerr, sonarr, radarr, prowlarr, qbittorrent, sabnzbd, chaptarr, audiobookshelf

### 🔹 GHCR.IO

-   immich-app/immich-server, immich-app/immich-machine-learning
-   recyclarr/recyclarr
-   spegel/spegel

### 🔹 Official

-   argoproj/argo-cd, bitnami/k8s-sidecar, cloudflare/cloudflared, hashicorp/http-echo
-   stakater/reloader, cilium/cilium
-   projectsorted/k8s-gateway, registry.k8s.io/coredns

---

## ➕ Adding New Apps

See [Adding Applications](adding-applications.md) for the workflow.
