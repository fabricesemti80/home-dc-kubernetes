# Hermes Agent on the app cluster

Deploy one Nous Research Hermes Agent for the lab. Argo CD renders the pinned
Hermeum operator chart and applies the agent custom resource after the CRD.
The operator watches only the dedicated `hermes` namespace. The agent uses
a service account without an API token and exposes an authenticated ClusterIP
API, reachable through the internal route or a port-forward. Operator telemetry is disabled.

The Argo Application syncs automatically (prune and self-heal, like the other
app-cluster apps); the Doppler values must exist before it merges. The API has an internal HTTPRoute (`hermes-api.krapulax.home` through
`envoy-internal`, record published by ExternalDNS). It has no UI, so no Homepage
entry. A second route publishes it at `hermes.krapulax.dev` through
`envoy-external` and the Cloudflare tunnel (record published by the
`cloudflare-dns` ExternalDNS, target `external-apps.krapulax.dev`). The
Cloudflare Access application is in `home-dc-terraform` with the `allow` policy
(one email), so a login sits in front of the API key: the agent has a terminal
tool, and the key alone must not be the only protection. Machine clients need an
Access service token or the internal hostname. No network policy
restricts the agent yet, so it can reach any in-cluster service. Limit egress
to the inference endpoint, npm and GitHub before giving it real tools.

## Webapp and Hermes Mobile

The gateway Webapp (port 9120) is the browser UI and the endpoint Hermes Mobile
connects to; it is separate from the API on 8642. `config.raw` enables it on
`0.0.0.0`, which makes Hermes engage its sign-in gate. It sets no
`webapp.public_url`: a browser on plain HTTP sends no Fetch Metadata, so Hermes
compares the request's Origin with `public_url` when set, and a single
`public_url` would reject cookie writes (login, chat) from every other hostname
(`403: Cookie-authenticated writes must come from the Webapp's own origin`, seen on
`http://hermes.krapulax.home`). Without it Hermes compares with the request's own
scheme and host, taken from the trusted Envoy headers. A `hermes-webapp` Service (the operator's
Service only carries 8642) and an `envoy-external` route publish it through the
Cloudflare tunnel. `dashboard.trusted_proxies` lists the pod CIDR
(`10.42.0.0/16`) so the Envoy pods' `X-Forwarded-*` headers are trusted.

Sign-in is the deployment session token: Doppler `HERMES_DASHBOARD_SESSION_TOKEN`
reaches the pod through `hermes-llm`/`envFrom`, with no Nous account involved.
There is no Cloudflare Access application on this hostname, on purpose: Hermes
Mobile and Desktop need the Webapp's own sign-in directly. The token is
therefore the only protection of an agent that can run commands, over HTTPS
through the tunnel. Rotate it by changing the Doppler value and restarting the
pod; anyone signed in acts as the owner.

The Webapp also has internal routes, `http://hermes.krapulax.home` (the browser
address) and `http://hermes-app.krapulax.home` (`envoy-internal`, port 80 to
`hermes-webapp:9120`; records published by the Technitium ExternalDNS). They are
plain HTTP, because the internal gateway's TLS certificate is for `krapulax.dev`,
not `krapulax.home`; Hermes Mobile connects to them with an `http://` address.
Hermes accepts either Host (tested in the pod). With Tailscale on, `krapulax.home`
resolves through the tailnet split-DNS rule to Technitium and the LAN is reached
through the subnet routers.

The session token has no browser login (Hermes' `/login` page only explains the
token channel), so a browser signs in with the password provider:
Doppler `HERMES_DASHBOARD_BASIC_AUTH_USERNAME`, `_PASSWORD` and `_SECRET` reach the
pod through `hermes-llm`. Hermes discourages password-only login on anything
internet-facing, and this provider is active on every route to the Webapp,
including the public `hermes-app.krapulax.dev` one (rate-limited to 10 attempts a
minute per client IP). Remove that public route to keep password login internal.
Read the password with
`doppler secrets get HERMES_DASHBOARD_BASIC_AUTH_PASSWORD -p home-dc-kubernetes -c apps --plain`.

In Hermes Mobile choose Connect to a Self-Hosted Server, enter
`https://hermes-app.krapulax.dev` (no port), pick the token method and paste the
value from `doppler secrets get HERMES_DASHBOARD_SESSION_TOKEN -p home-dc-kubernetes -c apps --plain`.

Set these three values in Doppler `home-dc-kubernetes/apps` before the first
sync. The starting profile uses OpenRouter's free Z.AI GLM 5.3. On 2026-12-20
`nvidia/nemotron-3-ultra-550b-a55b:free` returned HTTP 400 "DEGRADED function
cannot be invoked" from the upstream provider; GLM 5.3, Nemotron 3.5 Lightning
and Flint answered a tool-bearing request. Free models come and go: if it
fails, change only `HERMES_LLM_MODEL`.

| Parameter            | Starting value                 |
| -------------------- | ------------------------------ |
| `HERMES_LLM_ADDRESS` | `https://openrouter.ai/api/v1` |
| `HERMES_LLM_MODEL`   | `z-ai/glm-5.3:free`            |
| `HERMES_LLM_API_KEY` | Dedicated OpenRouter API key   |

`HERMES_LLM_*` reach the agent as environment through `envFrom`. The verbatim
`config.yaml` declares a named custom provider `llm` whose `base_url` and the
model name are `${...}` references that Hermes expands when it loads the file,
and whose `key_env` names `HERMES_LLM_API_KEY`, so the key itself is read from
the environment and never written to the config. A bare `provider: custom`
with an inline `api_key` or `key_env` does not resolve in Hermes v0.22.6
(tested in the pod: "resolved without credentials"); the named entry does. Read the
operator-generated `API_SERVER_KEY` with
`kubectl -n hermes get secret hermes-hermes -o jsonpath='{.data.API_SERVER_KEY}' | base64 -d`.

Switch to another OpenAI-compatible provider by updating the three values
together. After Doppler updates `hermes/hermes-llm`, restart the Hermes pod
if it has not already restarted so it reads the new environment. The cluster
must be able to reach the chosen endpoint.

Agent state uses a retained 5 GiB Longhorn claim. The app cluster has disabled
new `local-path` provisioning; Longhorn supplies replicated storage and lets
the operator reschedule the agent. This pilot explicitly opts out of Backrest,
so replication does not protect against accidental deletion or corrupted state.
Back up the claim before treating its sessions and memories as durable.

The initial OpenRouter setup uses an API key and does not consume the ChatGPT
or Claude subscription. The Claude Subscription DirectSDK plugin and Claude
Code CLI are pinned in the HermesAgent spec and reconciled during pod startup.
They remain installed if the pod is rescheduled. To use Claude Pro/Max, sign in
with `claude auth login` in the running container, then change the declared
`model` provider and default model in this manifest. The login lives on the
Hermes claim; do not commit its tokens. ChatGPT/Codex is built into Hermes and
needs no plugin, but also requires an interactive OAuth login and a provider
change. Neither subscription is authenticated by this PR.

The `bin/claude` shim from npm is a stub: npm 12 skips install scripts, so the
native binary is never copied over it ("native binary not installed"). The
plugin command therefore points at the platform package's binary directly.
Re-check this path when the pinned `@anthropic-ai/claude-code` version or the
platform changes.

## GitHub access

Hermes gets a dedicated fine-grained personal access token, Doppler
`HERMES_GH_TOKEN`, exposed in the pod as `GH_TOKEN`. It is limited to
`fabricesemti80/home-dc-kubernetes` and has no Contents write, so the agent can
read the repo and pull requests but cannot push or merge (tested 2026-12-20: a
Contents write is refused with 403). Merging to `main` makes Argo CD apply the
change to both clusters, so it stays a human decision. Do not reuse the classic
`GH_TOKEN` in the same Doppler config: it carries account-wide admin scopes.
The token expires on 2027-03-20; renew it before then.

## Rollout and rollback

-   [ ] Create the dedicated OpenRouter key and populate the three Doppler values.
-   [ ] Confirm the `hermes` Argo Application synced. Check the operator Deployment,
        HermesAgent status, StatefulSet readiness, and the bound `hermes-data` claim.
-   [ ] Port-forward the `hermes` Service on port 8642 and send a test
        completion with the operator-generated `API_SERVER_KEY`. Confirm the request
        succeeds and OpenRouter records usage under the free model ID.
-   [ ] Verify the init container installed the pinned plugin and CLI, then run
        `kubectl -n hermes exec hermes-0 -- /opt/data/.npm-packages/lib/node_modules/@anthropic-ai/claude-code/node_modules/@anthropic-ai/claude-code-linux-x64/claude --version`.
-   [ ] To roll back, revert the Git change first (self-heal recreates anything
        deleted by hand), then delete the HermesAgent while the operator is still
        running. Sync the parent before deleting the `hermes` Argo
        Application. Preserve the `hermes-data` claim and namespace for recovery.
        Revoke the inference key if retiring the pilot.
