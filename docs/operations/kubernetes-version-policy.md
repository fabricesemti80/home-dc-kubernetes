# Kubernetes version policy

Talos 1.13.8 supports Kubernetes 1.31.0 through 1.36.99. Keep the app cluster and its generation template on Kubernetes 1.36.x; the reviewed patch target is 1.36.6. Renovate caps `ghcr.io/siderolabs/kubelet` below 1.37.0 to prevent incompatible independent minor upgrades.

Source: [Talos 1.13.8 compatibility constants](https://github.com/siderolabs/talos/blob/v1.13.8/pkg/machinery/compatibility/talos113/talos113.go).

Status on 2026-12-11: `k8s-wrkr-03` runs Talos 1.14.7 with Kubernetes
1.36.6. The control plane, GPU worker and worker 02 remain on Talos 1.13.12
and Kubernetes 1.36.6. App-wide version pins remain unchanged until the rest
of the rollout is separately approved.

Assumption for Kubernetes 1.36: mixed Talos 1.13/1.14 remains supported during
the worker pilot. Do not change the Renovate Kubernetes cap or the app-wide
Talos target until all nodes are ready for a separately approved rollout; then
update both `talos/app/talenv.yaml` and
`templates/config/talos/talenv.yaml.j2` together.

Validation: run the CI lint and manifest workflows, including `talhelper validate talconfig talconfig.yaml` from `talos/app`. Passing configuration validation does not perform or verify a live cluster upgrade. Before deploying, verify running node versions and follow the Talos Kubernetes upgrade procedure.

Rollback: the version bump is deployed (see Status), so a Git revert is not a Kubernetes downgrade; use the supported recovery procedure and backups (an etcd snapshot for the control plane, `talosctl rollback` for a Talos OS upgrade). Before it was deployed the instruction was to restore both version files to the 1.36.3 baseline and keep the compatibility cap.

## Upgrading the app-cluster nodes

The procedure used on 2026-11-09 (Talos 1.13.8 to 1.13.12 and Kubernetes 1.36.3 to 1.36.6). It is one node at a time, with a health gate in between.

1.  **Gate.** Every node `Ready` and uncordoned, no unhealthy pods, every Longhorn volume `healthy` (or `detached`), every Argo Application `Synced` and `Healthy`.
2.  **etcd snapshot.** `task talos:app:etcd-snapshot`, or `talosctl -n <control-plane-ip> etcd snapshot <file>`. There is a single etcd member, so the snapshot is the only way back for the control plane. It contains every Kubernetes Secret: keep it in a git-ignored private directory with mode `600`, and delete it once the upgrade is accepted.
3.  **Talos OS, per node:** `task talos:app:upgrade-node IP=<ip>`. `talosctl upgrade` cordons, drains, reboots and uncordons the node. Observed: the control plane took about 100 s (the API is unavailable meanwhile; workloads keep running), each worker 2.5 to 4.5 min, and the cluster needed a further 2.5 min or so to settle after each worker. Pods pinned to that node by a `local-path` volume (the media apps, Immich) are unavailable until it is back; freqtrade, which is on Longhorn, moved to another node by itself. On 2026-11-09 the order was control plane, `k8s-wrkr-03`, `k8s-wrkr-02`, then the GPU worker last.
4.  **Do not use `task talos:app:longhorn-node` for an OS upgrade.** It only upgrades a node whose schematic differs from `talconfig.yaml` and otherwise skips the upgrade; it exists for the Longhorn schematic change.
5.  **GPU worker check.** After its upgrade confirm the NVIDIA modules (`talosctl -n 10.0.40.95 read /proc/modules`), `nvidia-smi` inside the Jellyfin pod, and a real NVENC transcode (for example `ffmpeg -f lavfi -i testsrc2=duration=5:size=1920x1080:rate=30 -c:v h264_nvenc -f null -` with the Jellyfin ffmpeg).
6.  **Kubernetes:** from `talos/app` run `talosctl upgrade-k8s --to v1.36.x --nodes <control-plane-ip> --dry-run`, then the same command without `--dry-run` (`task talos:upgrade-k8s` wraps it). It restarts the API server, controller manager, scheduler and kubelet on the control plane (about 5 min) and leaves worker kubelets alone when they already run the target version. Some API-dependent pods (Envoy Gateway, metrics-server, kube-state-metrics, the VictoriaMetrics operator and others) crash-looped for about 2 min while the API restarted and recovered on their own. Keep `kubernetesVersion` in `talenv.yaml` equal to the target.

## Talos 1.14.7 single-worker pilot (2026-12-11)

Decision: upgrade **only** `k8s-wrkr-03` (`10.0.40.97`) from 1.13.12 to
1.14.7; stop for a separate decision before touching another node. Keep
Kubernetes at 1.36.6 (Talos 1.14 supports 1.32–1.37). This worker does not
host the GPU or the Immich/AWX databases, but Backrest, ingress replicas and
the Longhorn replica on this worker can be interrupted.

Assumptions: all nodes are Ready/uncordoned, Argo apps are Synced/Healthy, and
Longhorn volumes are healthy or detached. The worker's existing Image Factory
schematic `613e1592b2da41ae5e265e8789429f22e121aab91cb4deb6bc3c0b6262961245`
includes `iscsi-tools` and `util-linux-tools`; the 1.14.7 amd64 installer is
published. Talos 1.14 uses `factory.talos.dev/metal-installer/<schematic>:<version>`,
**not** the `factory.talos.dev/installer/` prefix configured in the current
`talhelper` upgrade task. Do not use that task for this pilot. No Talos or
Kubernetes target pins are advanced globally while three nodes remain on 1.13;
the mixed-version state is temporary and intentional.

Before reboot, save a mode-600 etcd snapshot in `.private/app-cluster/` using
`umask 077; task talos:app:etcd-snapshot`. It contains cluster credentials;
never commit or print its contents. Recheck the health gate and, with the
current-version `talosctl`, run **only**:

```sh
talosctl --talosconfig talos/app/clusterconfig/talosconfig \
  --nodes 10.0.40.97 --endpoints 10.0.40.90 upgrade \
  --image factory.talos.dev/metal-installer/613e1592b2da41ae5e265e8789429f22e121aab91cb4deb6bc3c0b6262961245:v1.14.7 \
  --wait --timeout 15m
```

The first invocation used the worker as the Talos API endpoint. The installer
prepared the inactive slot but the CLI could not obtain Kubernetes credentials
to drain (`kubeconfig is only available on control plane nodes`); no reboot
occurred and the worker stayed Ready on 1.13.12. Retrying with the control-plane
endpoint above drained, rebooted and uncordoned the worker successfully. This
is why the endpoint in the command differs from the target node.

Validate that worker 03 returns Ready and uncordoned with Talos 1.14.7 and
Kubernetes 1.36.6; both storage extensions are present, its Longhorn user
volume is mounted, all Longhorn volumes return healthy/detached, Argo apps
return Synced/Healthy, and Backrest and ingress are available. Do not continue
to worker 02, GPU or control plane without a separate go/no-go decision.

**Recovery correction:** the first aborted attempt installed 1.14.7 into
`/boot/B`, then the successful retry installed 1.14.7 into `/boot/A` before
rebooting. Both installer logs identify 1.14.7. Boot-slot artifact versions
are not readable via the live Talos API because `/boot` is not mounted after
startup; therefore **do not assume `talosctl rollback` or automatic boot
fallback will restore 1.13.12**. Both slots may contain 1.14.7.

If the running worker is reachable but needs to return to 1.13.12, use a
controlled Talos **old-image install**, not `talosctl rollback`. The pinned
1.13.12 amd64 image with this worker's storage extensions is published:

```sh
talosctl --talosconfig talos/app/clusterconfig/talosconfig \
  --nodes 10.0.40.97 --endpoints 10.0.40.90 upgrade \
  --image factory.talos.dev/installer/613e1592b2da41ae5e265e8789429f22e121aab91cb4deb6bc3c0b6262961245:v1.13.12 \
  --wait --timeout 15m
```

This downgrade command is a **documented recovery candidate, not an executed
test**: validate its preflight and version result before depending on it.
If the Talos API is unavailable, recover the worker through the Proxmox
console and the prior installer image; the automatic boot fallback is not a
verified escape hatch for this specific pilot. Never reset or wipe its
Longhorn data disk. The private etcd snapshot protects the control plane,
not the worker boot slots. No Kubernetes version change occurred.

**Observed pilot:** the corrected command returned successfully after about
three minutes. Worker 03 became Ready and uncordoned on Talos 1.14.7; both
storage extensions, `u-longhorn` and `/var/mnt/longhorn` survived. Longhorn
temporarily showed 20 degraded volumes while replicas rebuilt, then all
returned healthy or detached after roughly nine minutes. Pending pods cleared
and every Argo Application returned Synced/Healthy. The generic Longhorn
verification script initially failed on its obsolete `u-local-path-provisioner`
check: that disk was retired; the script now checks only `u-longhorn`.
Do not start another node upgrade without a new health gate and decision.
