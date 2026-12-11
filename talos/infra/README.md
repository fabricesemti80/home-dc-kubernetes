# ☸️ Infra Cluster Talos

`infra-cluster` is generated outside Git into `.private/infra-cluster/`.

Committed files in this directory are source inputs only:

-   `cilium-patch.yaml`
-   `controlplane-patch.yaml`
-   `worker-patch.yaml`

Local generated files:

```text
.private/infra-cluster/generated/controlplane.yaml
.private/infra-cluster/generated/worker.yaml
.private/infra-cluster/generated/talosconfig
.private/infra-cluster/kubeconfig
```

Use:

```bash
task talos:infra:kubeconfig
task talos:infra:status
task talos:infra:verify
task talos:infra:etcd-snapshot
task talos:infra:upgrade-node IP=<ip> VERSION=v1.14.7
```

Both nodes run Talos 1.14.7. The patches pin the Image Factory installer
(`metal-installer`) they were upgraded with. Upgrades are operator-run, one node
at a time; follow [the runbook](../../docs/operations/infra-talos-upgrade.md).
