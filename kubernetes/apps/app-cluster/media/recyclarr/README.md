# ♻️ Recyclarr Notes

Recyclarr syncs TRaSH-style quality settings into Sonarr and Radarr.

Required Doppler secrets:

-   `SONARR_API_KEY`
-   `RADARR_API_KEY`
-   `RECYCLARR_API_KEY` (random server/CLI key, at least 32 characters; v9 requires it to start)

The deployment uses:

-   Sonarr URL: `http://sonarr.media.svc.cluster.local:8989`
-   Radarr URL: `http://radarr.media.svc.cluster.local:7878`
-   schedule: `0 4 * * *` in ConfigMap `settings.yml` (v9 ignores `CRON_SCHEDULE`)

Current intent:

-   Sonarr gets a `Series 1080p` profile
-   Radarr gets a `Movies 1080p` profile
-   movie quality definitions are tightened so obviously bogus tiny grabs are rejected by minimum size rules

Storage: `/config` uses the Longhorn claim `recyclarr-longhorn`; see [the migration record](../../../../../docs/operations/local-path-to-longhorn.md#recyclarr-cutover-completed-2026-11-10). The old local-path claim was deleted on 2026-11-10.

Version 9 runs a persistent server; its HTTP API is only used from the container and has no Service or route. Design, validation and rollback: [Recyclarr v9](../../../../../docs/architecture/recyclarr.md).

Validation:

-   check the pod logs for successful Sonarr and Radarr sync runs
-   confirm Sonarr and Radarr quality profiles update as expected
