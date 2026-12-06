# openGym on app-cluster

## Context and decision (2026-12-06; public access extension)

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
| Public address        | `https://opengym.krapulax.dev`, Envoy external gateway and Cloudflare tunnel/DNS                      |
| Data                  | `opengym-data-longhorn`, 5 GiB ReadWriteOnce Longhorn claim, Retain and Argo Prune=false,Delete=false |
| Backups               | app-protect daily at 02:00 UTC, Backrest `app-opengym` at 03:30 UTC                                   |
| Dashboard             | Public HTTPS link discovered from the external HTTPRoute                                              |
| Login                 | Password login enabled; first account becomes admin; guest mode disabled                              |

The API stores account state, exercise history, uploads, and the signing key
under `/data`. The web container serves the UI and proxies `/api` to the API
in the same pod. Back up the whole claim. The pod has one replica and Recreate
updates because concurrent writers could corrupt JSON state.

The public HTTPS hostname is the canonical origin and WebAuthn RP ID. The
`home-dc-terraform` Cloudflare stack defines an `opengym` Access application
with **bypass** policy (no Cloudflare OAuth); the upstream mobile app pairs
directly with the server and cannot use interactive Access sign-in. Apply the
Terraform plan before merging the public route. The tunnel's existing
`*.krapulax.dev` ingress forwards to Envoy's external HTTPS gateway; the
route's ExternalDNS annotations publish `opengym.krapulax.dev` via
`external-apps.krapulax.dev`. No new tunnel rule or secret is required.

## Assumptions and risks

-   Public exposure lets anyone reach the app's login and pairing endpoints.
    Access **bypass** leaves application password/session authentication as the
    only gate. Confirm the first account/admin already exists before merging:
    `FIRST_USER_ADMIN=1` would otherwise let a public visitor claim admin.
    Keep `ALLOW_GUEST=0` and use strong account credentials. HTTPS protects
    pairing codes and bearer tokens in transit.
-   The internal HTTP route remains for LAN access, but the canonical
    `ORIGIN` and WebAuthn `RP_ID` move to `opengym.krapulax.dev`. Passkeys
    created for the prior `.home` RP ID (if any) cannot authenticate on `.dev`;
    use the existing password login to sign in and register new passkeys.
    Internal HTTP still does not provide a secure context for passkeys.
    Mobile clients should pair against the public HTTPS URL.
-   The mobile app pairs and syncs against the public HTTPS hostname without
    needing Tailscale DNS. The existing internal hostname remains LAN-only.
-   No new Doppler, SOPS or Kubernetes Secret inputs are required; the upstream
    app generates its signing key inside the backed-up `/data` claim.
-   The first-party chart is an external Git repository source in Argo CD.
    The app cluster must be able to fetch its pinned public tag.
-   The public HTTPRoute is discovered by Homepage, replacing the static
    internal-only fitness entry; no duplicate dashboard tile is kept.

## Validation criteria

1. Render the pinned upstream chart with these values; check both images use
   the same tag, one replica, Recreate strategy and existing PVC binding.
2. After sync, verify `kubectl -n fitness get deploy,pvc,httproute` and
   `kubectl -n fitness get pods`; inspect the two container probes.
3. `dig +short opengym.krapulax.home` must match
   `dig +short kubernetes.krapulax.home` (`10.0.40.102`).
4. Before merging the public route, confirm the first/admin account has been
   created on the internal UI; then import Hevy history if desired.
5. Confirm app-protect creates a current export and Backrest completes the
   `app-opengym` snapshot before treating the deployment as protected.
6. Open the Homepage entry and verify its public HTTPS URL.
7. After Terraform apply and PR merge, verify the external HTTPRoute is
   Accepted/ResolvedRefs, public DNS resolves `opengym.krapulax.dev`, and
   `https://opengym.krapulax.dev/api/config` returns the app's JSON (not
   Cloudflare Access HTML). Pair the mobile app with that HTTPS URL and a
   one-time code generated in the browser.

## Rollback

Remove or disable the Argo Application to stop deployment. Retain the
`opengym-data-longhorn` claim and the Backrest archives for recovery.
To restore, deploy the pinned chart with the same claim and hostname, or
restore the latest exported claim before starting its sole API writer.
For exposure rollback, remove the external HTTPRoute and restore the prior
internal `ORIGIN`/`RP_ID` values, then apply the Cloudflare Terraform removal
if external access is no longer wanted. Return Homepage to the static
internal link. The PVC and backups are unaffected; changing RP ID invalidates
passkeys registered under the public hostname.

## Next actions

-   [ ] Confirm the first/admin account exists before public access goes live.
-   [ ] After merge, verify external DNS, HTTPS route, mobile pairing and backups.
