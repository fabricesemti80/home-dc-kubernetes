# Physical infra-cluster Talos 1.14.7 upgrade

## Scope and assumptions

The infra cluster has two physical amd64 nodes: worker `infra-wk-01`
(`10.0.40.32`) and the sole control plane `infra-cp-01` (`10.0.40.31`).
Before this rollout both ran Talos 1.13.6 and Kubernetes 1.36.2; etcd
ran 3.6.12 with a single member. Upgrade **Talos only**, one node at a
time, using the published extension-free Image Factory installer
`factory.talos.dev/metal-installer/376567988ad370138ad8b2698212367b8edcb69b5fd68c80be1f2ec7d603b4ba:v1.14.7`.
Talos 1.14 supports Kubernetes 1.36. This is not the app-cluster upgrade;
its Kubernetes update remains gated separately.

The worker runs Backrest, Uptime Kuma/AutoKuma, monitoring and a DNS
forwarding pod. The control plane also hosts stateful LiteLLM PostgreSQL,
VictoriaMetrics and primary Technitium DNS; its reboot interrupts the
Kubernetes API and those services. Their local-path and hostPath data stays
on its existing physical disk; never reset, wipe, bootstrap, or replace a
node to perform an OS upgrade. The infra-cluster generated machine configs
and identity bundle live outside Git in `.private/infra-cluster/generated/`:
keep them intact. The committed patches under `talos/infra/` do not
reconcile the live OS. Physical-console/USB recovery is the fallback if
Talos API access is lost; console access has not been remotely verified.

## Before each node

1. Check `task talos:infra:status`; both nodes must be Ready and
   uncordoned. Use the infra kubeconfig to check no Pending pods and that
   Backrest, DNS, monitoring and the app-cluster Argo Applications targeting
   `infra-cluster` are healthy. Confirm recent Backrest snapshots of
   Technitium and the database before the control-plane reboot.
2. Save a private mode-600 etcd snapshot immediately before the worker
   upgrade and another immediately before the control-plane upgrade:
   `umask 077; talosctl --talosconfig .private/infra-cluster/generated/talosconfig --nodes 10.0.40.31 --endpoints 10.0.40.31 etcd snapshot .private/infra-cluster/etcd-<timestamp>.db`.
   The snapshot contains every Kubernetes Secret; it must remain ignored
   by Git and never be printed. Retain the generated Talos identity bundle.
3. Verify the exact installer image is available for `linux/amd64` and no
   extensions are required. Use `--nodes <target> --endpoints 10.0.40.31`:
   the control-plane endpoint supplies Kubernetes credentials for draining
   even when the target is the worker. Do not blindly repeat a failed
   installer attempt: inspect its state and boot slots first.
   The operator's workstation reaches this LAN through a Tailscale subnet
   router in this same cluster. Evicting the worker's router briefly reset
   its first drain request after the installer had written 1.14.7 but before
   reboot. The worker stayed on 1.13.6, Ready and cordoned; after the
   control-plane router took over, the inspected retry drained and rebooted
   it successfully. Before upgrading the control plane, confirm the worker
   router is Ready. Its reboot can interrupt the workstation route if
   Tailscale has selected the control-plane router; wait for failover before
   diagnosing a transient API timeout, and inspect state before any retry.

## Sequential execution and validation

First upgrade **only** `10.0.40.32` to v1.14.7 using `talosctl upgrade
--image <installer>:v1.14.7 --wait --timeout 15m`. Wait for it to be Ready
and schedulable, and verify Backrest, Uptime Kuma/AutoKuma, monitoring,
network pods, mounted local storage, DNS resolution and every infra Argo
Application. The control plane stays on 1.13.6 during this gate.

After a second snapshot and full health gate, upgrade **only** `10.0.40.31`
with the same installer. Its API, primary Technitium DNS, PostgreSQL and
monitoring will briefly stop. Verify the Talos version and Kubernetes
1.36.2 on both nodes, etcd status, API `/readyz`, Technitium DNS answers,
LiteLLM PostgreSQL, VictoriaMetrics, the worker services and all infra
Argo Applications before declaring recovery. Stop and investigate any
failed gate; do not start another upgrade while workloads are recovering.

## Recovery limits

Talos 1.14 defaults to etcd 3.7, whereas 1.13 supports 3.6 only. An
A/B boot or OS downgrade from the sole control plane may not roll back
its etcd data format. A Git revert does not downgrade an installed OS.
If etcd recovery is necessary, retain the private snapshot and original
machine identity and follow the [Talos disaster-recovery procedure](https://docs.siderolabs.com/talos/v1.14/build-and-extend-talos/cluster-operations-and-maintenance/disaster-recovery).
A previous-version installer is an **untested** worker recovery candidate;
verify its image and Talos access before attempting it. If the Talos API
is unavailable, the physical console and USB installation path described
in [the infra bootstrap guide](../INFRA_CLUSTER_BOOTSTRAP.md) are needed;
never run its bootstrap, reset or disk-wipe steps for this recovery.

## Observed outcome (2026-12-11)

Both physical nodes now run Talos 1.14.7 (kernel 6.18.65) with Kubernetes
1.36.2 unchanged; etcd moved from 3.6.12 to 3.7.4 on the sole member. The
worker went first, then the control plane, each after a fresh private
snapshot. In both cases the first drain was cut short when its Tailscale
subnet-router pod was evicted and the workstation route briefly reset; the
installer had already written 1.14.7, the node stayed on 1.13.6 and Ready,
and a retry through the surviving router drained, rebooted and uncordoned
it. This is why the task can skip a node already at the target.

After the control plane returned, all pods were Ready, PVCs Bound, infra Argo
Applications Synced/Healthy, API `/readyz` ok, and Technitium answered on
`10.0.40.53` (a short DNS gap occurred while it restarted). The
`image:` pin in `talos/infra/*-patch.yaml` records the deployed installer; it
does not reconcile the live OS. A boot-slot or OS rollback to 1.13 cannot be
assumed safe after the etcd 3.7 migration; recover from the private snapshot.
