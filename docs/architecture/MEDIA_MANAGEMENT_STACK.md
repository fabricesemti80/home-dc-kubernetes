# 🎬 Media Management Stack

## 🎯 Objective

For the observed NAS paths and step-by-step app UI settings, use [the media app setup runbook](../plan/media-app-setup.md).

```mermaid
flowchart LR
    Prowlarr[Indexers] --> Sonarr[TV]
    Prowlarr --> Radarr[Movies]
    SABnzbd[Usenet] --> Sonarr
    SABnzbd --> Radarr
    qBittorrent[Torrents] --> Sonarr
    qBittorrent --> Radarr
    Sonarr --> Jellyfin[Jellyfin]
    Radarr --> Jellyfin
    Jellyseerr[Requests] --> Sonarr
    Jellyseerr --> Radarr
    Recyclarr[Config Sync] --> Sonarr
    Recyclarr --> Radarr
```

Add media-management services that feed Jellyfin while preserving the existing storage split:

-   `local-path` `ReadWriteOnce` for application-owned config and state
-   NFS for shared media library and download paths
-   small, reversible rollout starting with `sabnzbd` and `sonarr`

## 📌 Scope

Current rollout includes:

-   `sabnzbd`
-   `qbittorrent`
-   `sonarr`
-   `prowlarr`
-   `recyclarr`
-   `radarr`
-   `jellyseerr`

`tdarr` was removed; transcode/health-check duties will be handled by Jellyfin hardware transcoding on the GPU worker once the NVIDIA device plugin is available.

Deferred until the first apps are stable:

-   API-key automation between services

## 📌 Namespace Decision

-   Reuse the existing `media` namespace

Rationale:

-   these services ultimately exist to source content for Jellyfin
-   the namespace already contains the shared media-library claim and routing patterns
-   it avoids cross-namespace duplication for the first rollout

## 💾 Storage Model

-   Each app gets its own `local-path` `ReadWriteOnce` PVC for `/config`
-   Shared media content remains on the NFS export at `10.0.40.2:/media`
-   The existing `media-library-pvc` remains the shared claim for the full library mount
-   Download paths are mounted from the same NFS claim using subpaths under `/media/downloads`
-   Pods are pinned to a worker via `nodeSelector` so RWO volumes stay co-located with their consumers

Planned pod paths:

-   `sonarr`
    -   `/config` on local-path
    -   `/media` on NFS
    -   `/downloads` on NFS subpath `downloads/complete`
    -   `PATH` includes `/app/sonarr/bin` so the bundled `ffprobe` is available during completed-download sample detection
-   `sabnzbd`
    -   `/config` on local-path
    -   `/media` on NFS
    -   `/downloads` on NFS subpath `downloads/complete`
    -   `/incomplete-downloads` on NFS subpath `downloads/incomplete`
-   `qbittorrent`
    -   `/config` on local-path
    -   `/downloads` on NFS subpath `downloads/complete`
    -   `/incomplete-downloads` on NFS subpath `downloads/incomplete`
    -   peer traffic exposed through a dedicated `LoadBalancer` service on `6881/TCP` and `6881/UDP`
-   `prowlarr`
    -   `/config` on local-path
-   `recyclarr`
    -   `/config` on local-path
    -   reads API keys from Kubernetes secrets synced from Doppler
-   `radarr`
    -   `/config` on local-path
    -   `/media` on NFS
    -   `/downloads` on NFS subpath `downloads/complete`
-   `jellyseerr`
    -   `/app/config` on local-path
-   `jellyfin`
    -   `/config` (application state) and `/cache` (discardable transcodes) on separate Longhorn claims
    -   `/data` on NFS
    -   `/transcode` is an unused 8 GiB memory-backed `emptyDir`; do not select it for full-length 4K films
    -   scheduled on `k8s-wrkr-01-gpu` with `runtimeClassName: nvidia` and `nvidia.com/gpu: "1"`

### Jellyfin transcode scratch (2026-12-09)

Assumptions: a 2h35m 4K HEVC film at 82 Mb/s can produce roughly 95 GiB of HLS
segments if Jellyfin retains the full stream. The GPU can decode HEVC, but the
server-owned hardware decoding setting must include `hevc` and 10-bit HEVC.
The live server wrote segments under `/config/cache/transcodes`, filling the
30 GiB config claim despite an empty `/cache` claim. Jellyfin's throttling and
segment deletion were both disabled; even when enabled, fast remuxes can outrun
cleanup, so an 8 GiB RAM volume is not a safe fallback.

Increase the existing discardable `jellyfin-cache-longhorn` claim from 20 GiB
to 120 GiB (the Longhorn class permits online expansion). Only the cache claim
grows; it is not enrolled in Backrest. With three replicas, the additional
100 GiB reserves up to 300 GiB across workers. The weekly cleanup removes
only files older than two days instead of deleting active segments. It skips
cleanly while `/cache/transcodes` does not exist. Jellyfin requires the directory
to exist before it will save that path. On 2026-12-20 the job failed with
`BackoffLimitExceeded` because that directory was absent. The Jellyfin pod was
ready, but Argo marked the application Degraded because of the failed job.
Check the server-owned transcoding path before expecting cleanup to remove
segments; the existing `/config/cache/transcodes` is not touched by this job.
After the fix syncs, run one cleanup job and confirm it succeeds; the old
failed Job remains in Kubernetes history until pruned or removed.

**Manual app setting, after the expanded claim reports 120 GiB:** first create
the directory on the persistent cache claim (once, while the Jellyfin pod is
running):
`kubectl -n media exec deployment/jellyfin -- mkdir -p /cache/transcodes`.
Verify the directory is writable by the Jellyfin process. Saving the path
before it exists returns HTTP 404, with `/cache/transcodes does not exist` in
the Jellyfin log. The directory was created on the live PVC on 2026-12-20;
it survives pod restarts. Then in Jellyfin Dashboard → Playback → Transcoding,
set the transcoding temporary path to `/cache/transcodes`, enable throttling
and segment deletion, then save. Keep
HEVC/10-bit HEVC hardware decoding enabled. Do not change the path while a
stream is active. Jellyfin owns these settings in its persisted config; the
GitOps chart does not manage them.

Validate the PVC and filesystem report 120 GiB, start a 4K playback and check
the FFmpeg command writes `/cache/transcodes`, decode uses CUDA, speed stays
above 1×, and `/config/cache/transcodes` stops growing. Watch free space during
both transcoding and remuxing; concurrent streams can still exceed 120 GiB.
Once no sessions use the old path, remove its stale segments through Jellyfin's
own cleanup or a reviewed manual cleanup, not during playback.

Rollback: change the transcoding temporary path back to its prior value and
disable throttling/deletion if they interfere with playback. The enlarged PVC
cannot be shrunk in place; reclaiming capacity requires an offline replacement
claim and copy. No application-state or media volume is changed.

## 📌 API-Key Automation Direction

The long-term goal is to automate cross-service integration, especially for Prowlarr, Sonarr, and Radarr.

For the initial rollout, do not assume app API keys can be cleanly injected through environment variables. Many of these applications generate and own their API keys internally.

Recyclarr is the first exception to that rule because it is an API client rather than an API server. It is a good fit for Doppler-backed secrets because it only needs to consume Sonarr and later Radarr API keys.

Recommended future pattern:

-   deploy apps first
-   add a bootstrap or reconciliation job that:
    -   waits for app readiness
    -   discovers or rotates API keys through supported APIs
    -   configures downstream integrations

This avoids coupling runtime app internals to guessed static secrets in Doppler.

## 📝 Security Notes

-   Public ingress is acceptable temporarily for test access, but each app still needs its own application authentication enabled in the UI
-   SABnzbd server credentials should not be committed; if later automated, source them from Doppler
-   qBittorrent WebUI password is sourced from Doppler (`home-dc-kubernetes/apps`, `QBITTORRENT_WEBUI_PASSWORD`). An init container derives qBittorrent's PBKDF2 setting on local-path storage before the app starts; the plaintext password is never written to Git or exposed to the main container.
-   qBittorrent peer efficiency depends on a manual router forward to the peer `LoadBalancer` IP and is not handled by Cloudflare
-   Recyclarr API credentials should be sourced from Doppler rather than committed into Git
-   The NFS-backed media library remains shared state and should be treated as retained data

## 🤔 Assumptions

-   `/media/downloads`
-   `/media/downloads/complete`
-   `/media/downloads/incomplete`

already exist or can be created on the NFS server before workloads start.

-   The local-path provisioner is installed and restricted to workers with dedicated data disks.
-   Jellyfin now schedules on the GPU worker; its `/health` response is `Healthy`, but actual hardware playback/transcoding still needs an end-to-end check.

## ✅ Validation

-   Argo sync succeeds for the deployed apps
-   Jellyfin may take up to ten minutes for FFmpeg capability validation. TCP liveness confirms Kestrel is running without interrupting that scan, while `/health` remains the readiness gate.
-   Jellyfin uses `Recreate` because its SQLite-backed configuration and node-pinned resource request cannot safely support concurrent old and new pods.
-   PVCs bind on `local-path` and remain on the scheduled worker
-   pods mount both local-path config and NFS library paths
-   `sabnzbd` serves its UI and can write test files under `/downloads`
-   `qbittorrent` serves its UI and can write test files under `/downloads` and `/incomplete-downloads`
-   `qbittorrent-secrets` is synced by the Doppler operator and the qBittorrent init container completes before the app starts
-   `sonarr` serves its UI and can see both `/media` and `/downloads`
-   `sonarr` can resolve `ffprobe` from the container `PATH`
-   `prowlarr` serves its UI and can reach Sonarr over the in-cluster service
-   `recyclarr` can run against Sonarr without authentication failures
-   `radarr` serves its UI and can see both `/media` and `/downloads`
-   `jellyseerr` serves its UI and can reach Jellyfin, Sonarr, and Radarr over the configured URLs
-   `jellyfin` serves its UI, can see `/data`, and reports `Healthy` at `/health`
-   GPU transcode is verified in Jellyfin logs once `nvidia.com/gpu` is available

## Ebook and audiobook services

Chaptarr imports ebooks and audiobooks into the NAS library. Audiobookshelf reads those files via read-only mounts and stores accounts, playback progress and metadata on Longhorn. Both run on the app cluster in the existing `media` namespace.

| App            | Public URL                            | Internal URL                          | Storage                                              |
| -------------- | ------------------------------------- | ------------------------------------- | ---------------------------------------------------- |
| Chaptarr       | `https://chaptarr.krapulax.dev`       | `http://chaptarr.krapulax.home`       | Longhorn config, NAS library and completed downloads |
| Audiobookshelf | `https://audiobookshelf.krapulax.dev` | `http://audiobookshelf.krapulax.home` | Longhorn config and metadata, read-only NAS library  |

```mermaid
flowchart TD
    Indexers --> Chaptarr
    Downloaders["SABnzbd / qBittorrent"] --> Chaptarr
    Chaptarr --> NAS["NAS ebook and audiobook folders"]
    NAS --> Audiobookshelf
```

The external HTTPRoutes declare both public DNS names with `external-apps.krapulax.dev` as their target. The existing Cloudflare ExternalDNS controller can publish them while its Argo sync policy stays manual. Technitium ExternalDNS publishes the internal names. Both public routes rely on the apps' own logins, equivalent to bypassing Cloudflare Access. That lets Audiobookshelf native clients log in directly. Each app receives its first admin username and password from a dedicated Doppler-managed Secret and uses its loopback API to create the account on fresh storage. Readiness checks keep both routes from serving the apps until Chaptarr requires authentication everywhere and Audiobookshelf has a root user. The two Argo applications sync after the existing apps so startup cannot hold up earlier waves.

### Setup and validation

1. On the NAS, create `books` and `audiobooks` at the root of the existing media export. Give UID/GID `1000:1000` write access to those two directories and verify that Chaptarr can read completed downloads and remove imported Usenet jobs. Ensure downloader-created book category folders and files grant that access. Keep unrelated media directories out of these permissions changes.
2. Before Argo syncs the apps, add the four [admin credential keys](../secrets-and-env-vars.md#doppler-runtime-secrets-app-cluster-home-dc-kubernetesapps) to `home-dc-kubernetes/apps` in Doppler. After sync, check that both deployments become ready. Sign in with the corresponding credentials and verify that an anonymous request receives a login or authorization challenge. The bootstrap keeps existing accounts on restart and restore. Rotate an existing login in its app and update the matching Doppler values together.
3. In Chaptarr, create separate book and audiobook root folders at `/books` and `/audiobooks`. Add indexers that carry book categories and configure `sabnzbd.media.svc.cluster.local:8080` and/or `qbittorrent.media.svc.cluster.local:8080`. Use dedicated download categories such as `ebooks` and `audiobooks` under `/downloads`. Both clients and Chaptarr see completed files at the same path. Separate mounts mean torrent imports may copy files while the original remains available for seeding.
4. In Audiobookshelf, add libraries pointing at `/audiobooks` and `/books`. Give listeners their own accounts. Verify an authorized test download imports, appears in the correct library, and can be opened or played from a client outside the LAN.
5. Check that both HTTPRoutes per app are accepted and have resolved backends. Run `dig @1.1.1.1 +short chaptarr.krapulax.dev` and `dig @1.1.1.1 +short audiobookshelf.krapulax.dev` for public resolution. If either public name is missing, check Cloudflare ExternalDNS reconciliation. If the controller is unavailable, create only the missing proxied CNAMEs with target `external-apps.krapulax.dev` in Cloudflare, keeping the shared DNS application's manual sync gate in place. Verify the `.home` names against Technitium and confirm the two app-protect exports and Backrest plans succeed.

#### Completed-book download permissions

SABnzbd currently runs as UID/GID 0 while Chaptarr runs as UID/GID 1000. The
shared `/downloads/ebooks` and `/downloads/audiobooks` directories need group
1000 and group write access, including existing job directories. Apply only to
these book categories, not the other shared media paths. For example, through
SABnzbd's existing mount (the operator's app-cluster kubeconfig is required):

```sh
kubectl -n media exec deploy/sabnzbd -c app -- sh -ec '
  for dir in /downloads/ebooks /downloads/audiobooks; do
    test -d "$dir"
    chgrp -R 1000 "$dir"
    chmod -R g+rwX "$dir"
    find "$dir" -type d -exec chmod g+s {} +
  done
'
```

The setgid bit makes new children inherit group 1000, but an extractor may
override ownership or modes. Verify a new completed download's directory and
files, and confirm an actual Chaptarr import and Audiobookshelf scan; a write
test on the category root alone does not prove an import works. Avoid deleting
duplicate download directories until Chaptarr's queue and seeding state have
been checked. Changing group permissions grants group 1000 write access to
these trees; restore previous permissions from recorded metadata or backup if
rolling back.

### Rollback

Remove the two apps and their routes through Argo, then verify ExternalDNS removes their records. Remove any CNAMEs that were created manually. Keep the retained Longhorn claims and NAS book folders for recovery. Remove their app-protect and Backrest plans together if retiring both workloads.

## 📝 Container Image Pinning (2026-09-30)

The Jellyseerr, Prowlarr, and qBittorrent containers retain their upstream `latest` tags for Renovate discovery, while Kubernetes receives an explicit immutable digest. Renovate must update the digest through a reviewed PR; workloads do not silently change when an upstream tag moves.

This supersedes tag-only image resolution for these three workloads. The pinned digests were taken from their running pods and validated against rendered app-template manifests, including both qBittorrent containers.

Rollback by reverting the digest fields to restore tag-only resolution. Validate image updates by reviewing the digest and rendering the affected app-template release before merge.

## ↩️ Rollback

-   Remove Jellyfin's startup probe only after confirming its startup duration remains below the liveness budget; otherwise retain it to avoid restart loops.
-   Restoring Jellyfin `RollingUpdate` requires enough capacity for two 3GiB pods and a safe concurrent SQLite access model.
-   Delete the `sabnzbd`, `qbittorrent`, `sonarr`, `prowlarr`, `recyclarr`, `radarr`, `jellyseerr`, and `jellyfin` Argo applications
-   Remove their HTTPRoutes
-   Delete their local-path PVCs only if app config should be discarded; retain NFS media content
-   Remove the qBittorrent DopplerSecret and password init container; the existing config backup remains available for manual recovery
-   Retain NFS media content and download directories
