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
| Canonical address     | `https://opengym.krapulax.dev`, Cloudflare tunnel and Envoy external gateway                          |
| Internal route        | `http://opengym.krapulax.home`, Envoy internal gateway and Technitium ExternalDNS                     |
| Data                  | `opengym-data-longhorn`, 5 GiB ReadWriteOnce Longhorn claim, Retain and Argo Prune=false,Delete=false |
| Backups               | app-protect daily at 02:00 UTC, Backrest `app-opengym` at 03:30 UTC                                   |
| Dashboard             | Route-discovered Homepage entry in App Cluster - fitness                                              |
| Login                 | openGym password/passkeys, invite-only signup; guest mode disabled                                    |
| Cloudflare Access     | Bypass for this hostname, managed by `home-dc-terraform`                                              |

The API stores account state, exercise history, uploads, and the signing key
under `/data`. The web container serves the UI and proxies `/api` to the API
in the same pod. Back up the whole claim. The pod has one replica and Recreate
updates because concurrent writers could corrupt JSON state.

The public HTTPS route uses the existing `kubernetes-apps` Cloudflare tunnel,
wildcard tunnel hostname, and Envoy gateway TLS secret. ExternalDNS publishes
the app's CNAME to `external-apps.krapulax.dev`. The paired iPhone app
requires its API preflight and bearer-token requests to reach openGym itself;
the Cloudflare Access application for this hostname therefore uses the
existing bypass policy. openGym remains responsible for authentication.

## Rollout order and assumptions

1. Merge and sync [the internal openGym deployment](https://github.com/fabricesemti80/home-dc-kubernetes/pull/677)
   **before** this public-route PR. Confirm the internal pod and PVC are healthy,
   create your account on the LAN, and verify its Admin dashboard. This is
   necessary because `FIRST_USER_ADMIN=1` grants admin to the first registrant.
2. Apply the `home-dc-terraform` Cloudflare PR after reviewing the plan. Its
   bypass policy makes Cloudflare Access transparent; there is no external
   authentication or signup gate until openGym is ready.
3. Merge this public-route PR only after step 1. It adds the public HTTPRoute
   and sets `INVITE_ONLY=1`: existing accounts keep working, while new users
   require an invite issued by the admin. The HTTPRoute automatically creates
   public DNS. Do not merge this PR onto `main` ahead of the internal PR.

If the initial app has no profile yet, `INVITE_ONLY=1` blocks first signup;
create the first profile via the internal rollout before enabling this change.
The `.home` address uses HTTP and cannot support passkeys with the current
`.dev` wildcard TLS certificate. After this change, use the `.dev` HTTPS URL
for web sign-in, pairing and syncing; avoid relying on the old HTTP URL for
login. Changing `RP_ID` invalidates old passkeys, but none can be registered
over the old `.home` HTTP endpoint. Password login remains enabled for
existing profiles.

No new Doppler, SOPS or Kubernetes Secret inputs are required. The upstream
app generates its signing key inside the backed-up `/data` claim. The
first-party chart is an external Git repository source in Argo CD, so the
cluster must be able to fetch its pinned public tag.

## Validation criteria

1. After the internal stage, confirm `kubectl -n fitness get deploy,pvc,httproute`
   and verify the first account owns the Admin dashboard.
2. Check the Cloudflare plan adds `app["opengym"]` with `policy_type = "bypass"`
   and leaves the other Access applications unchanged.
3. After the public stage, `dig +short opengym.krapulax.dev` must resolve to
   the apps tunnel; `curl -I https://opengym.krapulax.dev` must reach openGym
   with a valid certificate and no Cloudflare Access login.
4. Check an OPTIONS request to `/api/pair/redeem` with
   `Origin: capacitor://localhost` returns 204 and exactly one matching
   `Access-Control-Allow-Origin` header. Pair the iPhone app and confirm sync
   on cellular. Verify passkey registration at the public HTTPS URL.
5. Confirm new signup needs an invite, the original account still works,
   Homepage opens the public URL, and a Backrest snapshot completes.

## Rollback

Revert this public-route PR to remove the public route and return to the
internal-only endpoint. The Cloudflare Access application can be rolled back
separately in `home-dc-terraform`. Keep the PVC and Backrest archives.
If an account has registered a passkey for `opengym.krapulax.dev`, reverting
to `.home` means password login is needed until HTTPS is restored.

## Next actions

-   [ ] Sync the internal PR and create the admin profile.
-   [ ] Review and apply the Cloudflare Access bypass PR.
-   [ ] Merge the public-route PR, validate iPhone pairing and DNS, then
        verify backups and invite-only signup.
