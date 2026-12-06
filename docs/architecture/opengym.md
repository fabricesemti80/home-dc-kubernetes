# openGym on app-cluster

## Context and decision (2026-12-06)

Run [openGym](https://github.com/DuarteSantos8/openGym) as a self-hosted
workout tracker and import Hevy history after the first account is created.
The upstream `v1.4.6` Helm chart is pinned by the Argo Application; both
published images are pinned to the same release.

## Proposed architecture

| Component             | Choice                                                                                                |
| --------------------- | ----------------------------------------------------------------------------------------------------- |
| Cluster and namespace | app-cluster / fitness                                                                                 |
| Runtime               | Upstream chart: one pod with web and API, Recreate strategy                                           |
| Internal address      | `http://opengym.krapulax.home`, Envoy internal gateway and Technitium ExternalDNS                     |
| Data                  | `opengym-data-longhorn`, 5 GiB ReadWriteOnce Longhorn claim, Retain and Argo Prune=false,Delete=false |
| Backups               | app-protect daily at 02:00 UTC, Backrest `app-opengym` at 03:30 UTC                                   |
| Dashboard             | Static Homepage entry in App Cluster - fitness                                                        |
| Login                 | Password login enabled; first account becomes admin; guest mode disabled                              |

The API stores account state, exercise history, uploads, and the signing key
under `/data`. The web container serves the UI and proxies `/api` to the API
in the same pod. Back up the whole claim. The pod has one replica and Recreate
updates because concurrent writers could corrupt JSON state.

## Assumptions and risks

-   The internal gateway's wildcard certificate is for `krapulax.dev`, so it
    does not validate for `opengym.krapulax.home`. Plain HTTP on the trusted
    LAN means web passkeys cannot register or sign in, and browser passwords
    traverse the LAN without TLS. The upstream documentation explicitly notes
    HTTP pairing for Android; iPhone pairing over HTTP has not been verified.
    A valid HTTPS hostname would permit passkey sign-in.
-   `FIRST_USER_ADMIN=1` grants admin rights only to the first account created.
    Register your account before anyone else can reach this instance.
-   The mobile app's pairing and sync need a reachable server address. LAN-only
    routing cannot sync away from home without a VPN and working DNS.
-   No new Doppler, SOPS or Kubernetes Secret inputs are required; the upstream
    app generates its signing key inside the backed-up `/data` claim.
-   The first-party chart is an external Git repository source in Argo CD.
    The app cluster must be able to fetch its pinned public tag.
-   Homepage's static entry is used because internal-only routes are excluded
    from automatic public route discovery.

## Validation criteria

1. Render the pinned upstream chart with these values; check both images use
   the same tag, one replica, Recreate strategy and existing PVC binding.
2. After sync, verify `kubectl -n fitness get deploy,pvc,httproute` and
   `kubectl -n fitness get pods`; inspect the two container probes.
3. `dig +short opengym.krapulax.home` must match
   `dig +short kubernetes.krapulax.home` (`10.0.40.102`).
4. Visit the UI from the LAN, create the first account, then import a Hevy
   CSV or use the supported Hevy import flow.
5. Confirm app-protect creates a current export and Backrest completes the
   `app-opengym` snapshot before treating the deployment as protected.
6. Open the Homepage entry and verify the URL.

## Rollback

Remove or disable the Argo Application to stop deployment. Retain the
`opengym-data-longhorn` claim and the Backrest archives for recovery.
To restore, deploy the pinned chart with the same claim and hostname, or
restore the latest exported claim before starting its sole API writer.
Changing the RP ID invalidates passkeys created on the previous hostname.

## Next actions

-   [ ] Sync after merge and verify the health, internal DNS, and backup checks.
-   [ ] Create the first account and import Hevy history.
