# Recyclarr v9 server

Recyclarr runs in `app-cluster/media`, reconciles Sonarr and Radarr quality settings and keeps its state on the existing `recyclarr-longhorn` claim. The v9 image changed from a cron-driven container to a persistent server. Its startup **requires** an API key of at least 32 characters; the merged image-only update left the pod crash-looping. `CRON_SCHEDULE` is ignored by v9, so the `04:00` schedule moves to `/config/settings.yml` (timezone `Europe/London`).

## Assumptions and security

-   The operator owns a new, random `RECYCLARR_API_KEY` in Doppler `home-dc-kubernetes/apps`. The existing `recyclarr-secrets` DopplerSecret injects it alongside the Sonarr and Radarr keys. No key value belongs in Git.
-   No clients outside the pod use the v9 HTTP API: the CLI runs inside the container with its own key. There is no service, HTTPRoute, public hostname or Homepage UI; the API remains unexposed. The management endpoint is not publicly reachable.
-   The existing ConfigMap-provided `recyclarr.yml` remains valid in v9. `/config/settings.yml` is a second read-only ConfigMap file; its settings take effect on pod restart. The Longhorn claim and the separately mounted configs stay intact.

## Validation and rollback

Check the DopplerSecret sync and Secret **key names only**, confirm the pod reaches Ready and the logs no longer contain the missing-key or configuration errors, then inspect the server schedule. Run `kubectl exec -n media deploy/recyclarr -- recyclarr sync --preview` to validate both clients without changing their quality settings; an attended real sync may follow. Confirm future scheduled runs at 04:00 Europe/London.

Rollback: revert the image to v8 and restore `CRON_SCHEDULE` in `values.yaml`; remove the v9 settings mount (leave the claim untouched). The new API key can remain in Doppler during rollback, but retire its inventory entry if it is later removed. A live v8 image rollback is temporary while GitOps remains on v9.
