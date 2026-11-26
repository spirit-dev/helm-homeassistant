# Proposal

## Why

The Home Assistant configuration (`configuration.yaml`, `automations.yaml`, `scripts.yaml`, themes, blueprints, dashboards in `.storage/`, custom components) lives only on the Longhorn PVC — it is edited via the Home Assistant UI and a code-server sidecar, with no version control, no history, and no restore path beyond volume backups. Meanwhile the Helm layer is already fully GitOps (ArgoCD auto-sync + self-heal, Renovate chart bumps), but the chart's `forceInit` mechanism yq-merges a templated `configuration.yaml` into the live file on every pod restart, producing drift artifacts (duplicated header comments, timestamped backup files) instead of owning the configuration. Additionally, a Prometheus long-lived bearer JWT is hardcoded in `values.turingpi.yaml`.

## What Changes

- **BREAKING**: Disable the pajikos `configuration.enabled` / `forceInit` machinery (its ConfigMaps `hass-configuration` / `init-script` and the yq-merge init container) — the chart will no longer merge a templated `configuration.yaml` into the volume.
- Add a new GitLab repo `homeassistant-config` whose tree maps 1:1 onto `/config`, seeded from the current live configuration (normalized: dedupe merged headers, drop timestamped backups, exclude runtime/auth artifacts).
- Inject a git-based init container (via the chart's `initContainers` values) that materializes the repo into the PVC on every pod start: bootstrap-clone on a fresh volume, then `fetch + reset --hard origin/main`, with an auto-commit of dirty state first so uncommitted UI edits survive restarts.
- Add an ArgoCD Application on `homeassistant-config` whose rendered manifests are only a small Role/RoleBinding plus a PostSync hook Job that rolls the Home Assistant StatefulSet after each config-repo sync.
- Provision Git credentials via ExternalSecret (ESO): a read/write GitLab project access token (bot user, `read_repository` + `write_repository` scopes — deploy tokens are clone-only and cannot push) scoped to `homeassistant-config`, used by both the init container and the code-server sidecar (git identity + remote).
- Remove the hardcoded Prometheus JWT from `values.turingpi.yaml`; move the token to an ExternalSecret.
- Workflow model: single user-mediated direction — edits happen in the volume, code-server commits/pushes to git; restarts (chart upgrades or config-repo syncs) reconcile the volume to the pushed HEAD.

## Capabilities

### New Capabilities
- `ha-config-gitops`: Version-controlled delivery of the Home Assistant configuration directory — repo layout and artifact policy (what is tracked vs gitignored runtime/auth state), volume materialization at pod start (bootstrap, reset, autosave safety), code-server commit/push workflow, sync-triggered pod restart via ArgoCD PostSync hook, and secret provisioning for git credentials.

### Modified Capabilities
<!-- none — no prior specs exist in this project -->

## Impact

- **This repo (`helm/homeassistant`)**: `helm/values.turingpi.yaml` (disable pajikos configuration block, add initContainers/volumes, drop `promToken`), possibly `helm/templates/hasecret.yaml` (retire or repoint).
- **New repo `homeassistant-config`**: config files (current `/config` content, normalized), `.gitignore` (runtime + auth denylist), commit-helper script/Makefile, k8s manifests (Role/RoleBinding + PostSync hook Job), ExternalSecret for the git access token.
- **ArgoCD**: one new Application (project `turingpi-project`, dest ns `homeassistant`, auto-sync + self-heal to match existing convention).
- **Cluster state**: StatefulSet gains an init container; `hass-configuration`/`init-script` ConfigMaps and old init container disappear on next sync. ~30 s HA downtime per config-repo sync (PostSync restart).
- **User workflow**: code-server gains a git commit/push surface; HA UI edits remain allowed and are captured by the autosave-before-reset policy.
