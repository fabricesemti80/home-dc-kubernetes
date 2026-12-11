# Kubernetes version policy

Talos 1.14.7 supports Kubernetes 1.32.0 through 1.37.99. The app cluster
still runs Kubernetes 1.36.6; the generation template now targets 1.36.7,
but a Git pin does not upgrade running Kubernetes. Renovate currently caps
`ghcr.io/siderolabs/kubelet` below 1.37.0; review compatibility and app
manifests before any Kubernetes minor upgrade.

Source: [Talos 1.14.7 compatibility constants](https://github.com/siderolabs/talos/blob/v1.14.7/pkg/machinery/compatibility/talos114/talos114.go).

Status on 2026-12-11: all four app-cluster nodes run Talos 1.14.7 and
Kubernetes 1.36.6. Talos is operator-upgraded node by node, not reconciled
by Argo. The Talos target and Image Factory URLs in
`talos/app/talenv.yaml`, `talos/app/talconfig.yaml` and their generation
templates now match the installed OS.

Validation: run `task talos:app:status`, check etcd, Longhorn and Argo health
and run `talhelper validate talconfig talconfig.yaml` in `talos/app`.
Config validation alone does not perform a live upgrade.

Rollback: reverting Git does not downgrade a running node. The worker 03
pilot wrote 1.14.7 to both boot slots, so its A/B rollback is unverified.
The control plane also advanced etcd from 3.6.14 to 3.7.4; a Talos 1.13
OS rollback cannot be assumed to restore that database. Keep a protected
pre-upgrade etcd snapshot and, if recovery becomes necessary, follow the
[Talos disaster-recovery procedure](https://docs.siderolabs.com/talos/v1.14/build-and-extend-talos/cluster-operations-and-maintenance/disaster-recovery)
with the original machine identity rather than assuming an OS-only rollback.

## Upgrading the app-cluster nodes

The procedure used on 2026-11-09 (Talos 1.13.8 to 1.13.12 and Kubernetes 1.36.3 to 1.36.6). It is one node at a time, with a health gate in between.

1.  **Gate.** Every node `Ready` and uncordoned, no unhealthy pods, every Longhorn volume `healthy` (or `detached`), every Argo Application `Synced` and `Healthy`.
2.  **etcd snapshot.** `task talos:app:etcd-snapshot`, or `talosctl -n <control-plane-ip> etcd snapshot <file>`. There is a single etcd member, so the snapshot is the only way back for the control plane. It contains every Kubernetes Secret: keep it in a git-ignored private directory with mode `600`, and delete it once the upgrade is accepted.
3.  **Talos OS, per node:** `task talos:app:upgrade-node IP=<ip>`. `talosctl upgrade` cordons, drains, reboots and uncordons the node. Observed: the control plane took about 100 s (the API is unavailable meanwhile; workloads keep running), each worker 2.5 to 4.5 min, and the cluster needed a further 2.5 min or so to settle after each worker. Pods pinned to that node by a `local-path` volume (the media apps, Immich) are unavailable until it is back; freqtrade, which is on Longhorn, moved to another node by itself. On 2026-11-09 the order was control plane, `k8s-wrkr-03`, `k8s-wrkr-02`, then the GPU worker last.
4.  **Do not use `task talos:app:longhorn-node` for an OS upgrade.** It only upgrades a node whose schematic differs from `talconfig.yaml` and otherwise skips the upgrade; it exists for the Longhorn schematic change.
5.  **GPU worker check.** After its upgrade confirm the NVIDIA modules (`talosctl -n 10.0.40.95 read /proc/modules`), `nvidia-smi` inside the Jellyfin pod, and a real NVENC transcode (for example `ffmpeg -f lavfi -i testsrc2=duration=5:size=1920x1080:rate=30 -c:v h264_nvenc -f null -` with the Jellyfin ffmpeg).
6.  **Kubernetes:** from `talos/app` run `talosctl upgrade-k8s --to v1.36.x --nodes <control-plane-ip> --dry-run`, then the same command without `--dry-run` (`task talos:upgrade-k8s` wraps it). It restarts the API server, controller manager, scheduler and kubelet on the control plane (about 5 min) and leaves worker kubelets alone when they already run the target version. Some API-dependent pods (Envoy Gateway, metrics-server, kube-state-metrics, the VictoriaMetrics operator and others) crash-looped for about 2 min while the API restarted and recovered on their own. Keep `kubernetesVersion` in `talenv.yaml` equal to the target.

## Talos 1.14.7 sequential rollout (2026-12-11)

Plan before each node: run `task talos:app:status`, confirm all nodes Ready
and uncordoned, all Argo apps Synced/Healthy, no Pending workloads, and every
Longhorn volume healthy or detached. Save a fresh private mode-600 etcd
snapshot before the single control-plane upgrade. Keep Kubernetes at 1.36.6:
Talos 1.14 supports it. First upgrade worker 02 (`10.0.40.96`), wait for all
Longhorn replicas and apps to recover, then the GPU worker (`10.0.40.95`)
with its NVIDIA extensions and a real Jellyfin transcode. Upgrade the
single control plane (`10.0.40.90`) only after another complete health gate;
its reboot interrupts the Kubernetes API. Upgrade no two nodes concurrently.

Control-plane-specific risk: the live etcd protocol was 3.6.14 with no
machine-config image pin; Talos 1.14.7 defaults to etcd 3.7.4, whereas
Talos 1.13 supports etcd 3.6 only. A Talos OS rollback might not roll back
the etcd data format. Before proceeding, a private etcd snapshot was saved
and the user explicitly accepted possible API outage and snapshot-based
disaster recovery. Do not interpret a Git revert or A/B OS boot as an etcd
rollback.

For Talos 1.14 installer images use
`factory.talos.dev/metal-installer/<node-schematic>:v1.14.7` and target the
node through the **control-plane Talos endpoint** for the drain. The older
`factory.talos.dev/installer/` path is for 1.13 images; check that each exact
image exists before starting. The worker 03 pilot wrote 1.14.7 to both A/B
slots across two installer attempts: do not assume `talosctl rollback`
returns it to 1.13.12. A previous-version installer is a possible
manual recovery path if Talos API still responds; ensure Proxmox console
access if it does not. Neither the private etcd snapshot nor Git revert
restores a worker boot slot. Never reset a Longhorn data disk.

Pilot detail: worker 03's first attempt used the worker as the Talos
endpoint; the installer wrote `/boot/B`, but the Kubernetes drain failed
because the worker could not supply kubeconfig. The retry targeted the
control-plane endpoint and wrote `/boot/A` before succeeding. If the worker
remains reachable and must return to 1.13.12, the published
`factory.talos.dev/installer/613e1592b2da41ae5e265e8789429f22e121aab91cb4deb6bc3c0b6262961245:v1.13.12`
image is an **untested** downgrade candidate. Inspect the state and validate
the recovery plan first; use Proxmox console recovery if the Talos API is
unavailable.

The upgrade task now requires `IP` and `VERSION` explicitly. For each node,
after its gate, run `task talos:app:upgrade-node IP=<node-ip> VERSION=v1.14.7`.
It selects the correct Image Factory prefix, uses the control-plane endpoint
for the drain. It skips a node only when it already runs the target version and
the configured schematic, to preserve its other boot slot; a same-version node
with a different schematic is upgraded to apply the extension change. It does
not orchestrate the next node or alter Kubernetes.

After each upgrade verify Talos version, `Ready` and schedulable Kubernetes
node, expected kubelet, required extensions, `/var/mnt/longhorn` mount on
workers, healthy Longhorn replicas and Synced/Healthy Argo apps. For the
control plane additionally confirm etcd, API access and the VIP. If any gate
fails, stop before proceeding and diagnose or recover that node.

**Observed outcome:** worker 02 and the GPU worker each drained, rebooted
and recovered in turn. All Longhorn volumes returned healthy or detached and
Argo apps returned Synced/Healthy before continuing. The GPU node exposed
its NVIDIA device again; Jellyfin started and a five-second NVENC encode
passed. The single control plane then rebooted; the API returned Ready and
etcd became healthy on 3.7.4. Every node is Ready and uncordoned on Talos
1.14.7 with kubelet 1.36.6; no pending pods, degraded Longhorn volumes or
unhealthy Argo apps remained. Three private mode-600 etcd snapshots were
taken during this rollout; none is tracked in Git.
