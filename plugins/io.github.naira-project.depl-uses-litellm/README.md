# Deployment Uses LiteLLM

Links Kubernetes Deployments to the models they can reach through LiteLLM API keys.

## How it works

1. **Find keys.** For each Deployment, the plugin reads the Secrets it references: `env[].valueFrom.secretKeyRef` and `envFrom[].secretRef` in containers and init containers, and secret volumes. It checks every value in those Secrets. By default, a value is a key when the whole value (after trimming whitespace) is `sk-` followed by exactly 22 characters.
2. **Ask LiteLLM what each key can use.** The plugin sends each distinct key to every configured LiteLLM host (`GET /v1/models`). LiteLLM replies with the models that key may use. If a host answers `401` or `403`, the plugin ignores the key for that host. On other errors (timeout, `5xx`), it logs a warning and gets no models from that host for that key in this run.
3. **Link Deployments to models.** For every model in a reply, the plugin adds a `uses_model` relation from the Deployment that holds the key to that model.

For example, Deployment `checkout` references a Secret with a key, and the host named `prod` reports that this key can use `gpt-4o` and `claude-sonnet`. The catalog then shows `checkout` using `prod/gpt-4o` and `prod/claude-sonnet`.

Hosts are configured as `name=url`, for example `prod=https://litellm.example.com`. Names must be unique and must not contain `/`. The name becomes the prefix of the model path. To point at the same model nodes as the `litellm` plugin, use the same value as that plugin's `PATH_PREFIX` (default `litellm`).

## What it collects

| Node kind | Path |
|---|---|
| `deployment` | `<cluster id>/<namespace>/<name>` |
| `model` | `<host name>/<model id>` |

`<cluster id>` is the UID of the `kube-system` namespace.

| Relation | From → To | Notes |
|---|---|---|
| `uses_model` | `deployment` → `model` | one per model the key can use on any configured host |

## Access to Secrets

- The plugin reads only Secrets that Deployments reference. It reads them one by one by name and never lists Secrets. Still, `get` on Secrets is a sensitive permission: review it before installing.
- The plugin sends every matching value as a Bearer token to every configured host. Configure only hosts you trust.
- Warnings in the log include the last four characters of the key that caused them.

## Known limitations

- **Deployments without a verified key still appear.** A Deployment becomes a node as soon as one of its Secret values matches the key pattern, even if no host accepts the key. This helps find missing host configuration. The downside: a Deployment can appear only because an unrelated value happens to match.
- **Whole Secrets are scanned.** For `secretKeyRef`, every value in the referenced Secret is checked, not only the one the container uses. A Deployment can be linked through a key it does not use.
- **Default key pattern.** `^sk-.{22}$` fits LiteLLM keys as of May 2026. It must match the whole value, so a key inside a larger value (a config file, a URL) is not found. Set `DEPL_USES_LITELLM_APIKEY_REGEXP` if your keys differ.
- **No namespace filter.** The plugin tries every namespace. A namespace whose Deployments it cannot list, or a Secret it cannot read, is skipped with a warning in the log. If the plugin cannot list namespaces at all, the run fails.
- **Only Deployments** are scanned.
