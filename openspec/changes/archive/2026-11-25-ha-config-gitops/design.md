# Design

## Context

The Home Assistant StatefulSet (`homeassistant-turingpi-home-assistant`) runs two containers (`home-assistant`, `code-server`) sharing a 5 Gi Longhorn PVC mounted at `/config`. ArgoCD already deploys the wrapper chart (this repo) with auto-sync + self-heal into namespace `homeassistant` (project `turingpi-project`, values file `values.turingpi.yaml`). The upstream pajikos chart (0.3.91) currently owns config delivery via `configuration.enabled: true` + `forceInit: true`: a yq init container merges a rendered `templateConfig` into the live file at every restart, leaving backups and duplicated header comments. Live drift observed: ~20 duplicated `# Loads default set of integrations` headers, 10 timestamped backups, `themes/` directory referenced but absent, `automations.yaml`/`scripts.yaml`/`scenes.yaml`/`custom_components/bhyve`/`blueprints/`/`www/` only on the PVC. External Secrets Operator is installed cluster-wide; there is no Reloader; there are no existing CronJobs in the namespace.

See proposal.md for motivation and specs/ha-config-gitops/spec.md for the behavior contract.

## Goals / Non-Goals

**Goals:**
- Git becomes the record of the HA config tree, with the volume reconciled to the pushed HEAD at every pod start.
- Uncommitted UI edits survive restarts (autosave-before-reset).
- Config pushes reach Home Assistant without manual restart (ArgoCD PostSync hook).
- All git credentials flow through ESO/Vault; remove the hardcoded Prometheus JWT.
- Keep the component count minimal: 1 init container, 1 hook Job, 1 ExternalSecret.

**Non-Goals:**
- No two-way automated sync: the user mediates commits via code-server; no CronJob or GitLab CI commit-back job.
- No live reload of YAML without pod restart (~30 s downtime per config sync is accepted).
- No migration of zigbee2mqtt or other namespace workloads in this change.
- No HACS-style dynamic component installation; custom components are pinned files in the repo.
- No Reloader installation; the PostSync hook pattern suffices.

## Decisions

### D1 — Materialize via git init container, not ConfigMaps
Config files are delivered by a git-based init container (`alpine/git`-class image) instead of ConfigMaps. Rationale: the repo tree contains directories (`themes/`, `blueprints/`, `www/`, `custom_components/`, `.storage/`) and near-limit sizes that ConfigMaps handle poorly; "repo as-is into the PVC" is a single semantic. The upstream chart already exposes `initContainers`, `volumes`, `volumeMounts` values, so injection is values-only — no chart fork.
*Alternative considered*: ConfigMapGenerator + checksum annotation — rejected because config lives in a separate repo and cannot feed Helm's checksum across applications, and CM size limits.

### D2 — Reset strategy: autosave → fetch → reset --hard
Init sequence per start on an existing worktree: (1) `git add -A` + autosave commit of dirty state, push if possible (deploy-token race handled by `pull --rebase` first); (2) `git fetch origin`; (3) `git reset --hard origin/<default-branch>`. Untracked-but-ignored runtime files (DB, logs, restore state) are never touched. This preserves UI edits the user forgot to commit while still guaranteeing convergence to the pushed HEAD.
*Alternative considered*: strict `reset --hard` only — rejected: silently destroys uncommitted UI work on any restart. *Alternative*: stash instead of autosave — rejected: stash entries are easy to lose and don't propagate to git.

### D3 — Restart trigger: ArgoCD Application + PostSync hook Job
A second ArgoCD Application tracks `homeassistant-config`; its rendered manifests are only a `Role` + `RoleBinding` (allow the hook's ServiceAccount to patch/rollout-restart the StatefulSet in ns `homeassistant`) and a PostSync hook Job running `kubectl rollout restart statefulset/...`. No Reloader exists in the cluster and ConfigMap checksum tricks cannot cross Applications.
*Alternative considered*: install stakater/Reloader — rejected for this single workload; revisiting is fine if more ConfigMap-driven workloads appear.

### D4 — Secrets: ESO ExternalSecret + scoped project access token
One ExternalSecret renders a GitLab **project access token** for `homeassistant-config` (bot user, role Maintainer, scopes `read_repository` + `write_repository`). Deploy tokens were rejected: their scope set (19.2 docs + API) has no `write_repository`, so they can clone but never push. The init container embeds the token in the remote URL at runtime; code-server receives git identity + credential via its environment/mounted config. The hardcoded Prometheus JWT in `values.turingpi.yaml` moves to the same ESO-backed pattern (separate ExternalSecret or Vault path), consumed by the ServiceMonitor token Secret — `hasecret.yaml` is retired or repointed to reference the ESO-provisioned Secret without templating the token itself.

### D5 — Repo shape and bootstrap
`homeassistant-config` tree root maps directly to `/config`; a comprehensive `.gitignore` (runtime artifacts + `.storage/` denylist) is part of the seed commit. One-time import normalizes the live `configuration.yaml` (dedupe the merged-header artifacts, drop timestamped backups). The repo also carries the k8s manifests (Role/RoleBinding/hook Job/ExternalSecret) under `k8s/` plus a commit-helper script/Makefile.

### D6 — Workflow convention
User edits happen in the volume (HA UI or code-server). Committing is user-driven via the code-server helper (`git add -A && commit && push`). The autosave init path is a safety net, not the primary commit channel — its messages must be distinguishable (`autosave:` prefix) so history stays readable.

### D7 — Inline YAML credentials become `!env_var` + ESO (discovered during import)
The live `configuration.yaml` contains plaintext Schluter integration credentials, which the spec forbids in tracked files. They are moved to `!env_var SCHLUTER_USERNAME` / `!env_var SCHLUTER_PASSWORD`, fed from an ESO-provisioned Secret injected into the Home Assistant container env by the wrapper chart. This keeps the repo clean while preserving the fresh-volume bootstrap path (env vars exist before HA parses configuration.yaml). The old values must be stored in Vault and the old Prometheus JWT rotated (it remains in git history of the wrapper chart).

### D8 — All Vault-backed plain secrets are centrally synced by the ESO chart (discovered during import)
The `external-secret-operator` chart owns a `secretSyncs` registry (ClusterSecretStore `vault-gitlab-tokens`) and already syncs `homeassistant-config-git` (ns `homeassistant`, KV `gitlab/tokens/homeassistant-config`, keys `user`+`token`) and `homeassistant-turingpi-home-assistant-prometheus-token` (KV `gitlab/homeassistant/prometheus-token`). Per its AGENTS.md, consumer charts must NOT render their own ExternalSecrets for these. Therefore: the wrapper chart renders no ExternalSecrets (only secretKeyRef/env references), and the config repo's `k8s/` holds only RBAC + the PostSync hook Job. The Schluter credentials follow the same pattern: ESO chart entry `homeassistant-turingpi-home-assistant-secrets` (KV `gitlab/homeassistant/secrets`, keys `SCHLUTER_USERNAME`/`SCHLUTER_PASSWORD` from KV fields `schluter_username`/`schluter_password`).

### D11 — Content-diff trigger via a regenerated content hash (discovered during E2E validation)
ArgoCD only auto-syncs when rendered manifests change; a config-only commit (scripts.yaml, etc.) leaves the k8s/ manifests identical and therefore never fires the PostSync restart. The config repo therefore tracks `k8s/config-content.sha256` — a combined sha256 over the tracked HA config files (configuration/automations/scripts/scenes.yaml + .storage/lovelace_dashboards) — regenerated by BOTH commit paths: the `make commit` helper (`hash` target) and the init container's autosave (before `git add -A`). A root-level kustomization.yaml turns that file into one stable-named ConfigMap (`homeassistant-config-content`, hash suffix disabled, config file contents NOT embedded), so any config change alters the rendered ConfigMap, flipping the app OutOfSync and driving sync + PostSync rollout. The Application path is the repo root (kustomize root-only load restriction forbids ../ file loads). Caveat: a commit made with plain `git commit` instead of the helper/autosave leaves a stale hash and skips that restart; the next content change re-aligns it.

### D9 — Secret provisioning settled on central ESO secretSyncs (user decision during apply)
The `homeassistant-config-git` ExternalSecret was removed from the config repo: git credentials are provisioned centrally by the external-secret-operator chart's secretSyncs (like all Vault-backed plain secrets in this cluster), consuming Vault `gitlab/tokens/homeassistant-config` (fields `user`, `value`) and `homeassistant` ClusterSecretStore for HA app secrets (store created by the user; the wrapper chart's ExternalSecrets point at it).

### D10 — Known operational caveat: init-script changes do not auto-restart
The config-gitops script lives in a ConfigMap mounted by the init container; the upstream chart exposes no pod-template checksum mechanism, so a script-only chart change requires one manual `kubectl rollout restart statefulset/homeassistant-turingpi-home-assistant` to take effect on the next pod start.

## Risks / Trade-offs

- [~30 s HA downtime on every config-repo sync] → Accepted; automations reload behavior could be added later via a second hook that calls the HA YAML reload API before falling back to restart.
- [Autosave push collision with a concurrent human push] → Init container does `pull --rebase` before push and uses the deploy-token remote only; worst case the autosave push is rejected and state remains local until the next manual commit.
- [`.gitignore`/denylist drift across HA upgrades] → HA can rename `.storage` files between versions; the denylist lives in the config repo and is validated by a pre-commit lint; audit after each HA major version bump (Renovate bumps HA via the chart, not the config repo).
- [Init container git failure blocks pod start] → The init script must tolerate remote errors (offline GitLab, expired token) by logging and continuing with the existing volume state (never `exit 1` after the bootstrap attempt) — a failed fetch keeps the last materialized state.
- [Fresh-volume data loss window] → Restoring an empty volume loses the auth/state files that are deliberately untracked → recovery path documented: Velero/HA backup restore for excluded state.
- [PostSync hook RBAC blast radius] → The hook ServiceAccount can only roll the HA StatefulSet in its namespace; no cluster-wide verbs.

## Migration Plan

1. Create GitLab project `homeassistant-config`, generate a read/write project access token (bot user, `read_repository` + `write_repository`, role Maintainer — deploy tokens cannot push), store it in Vault at the project's secret path.
2. Seed the repo from live `/config` (normalized), with `.gitignore`, `k8s/` manifests, commit helper; push.
3. Create the ArgoCD Application (project `turingpi-project`, ns `homeassistant`, auto-sync + self-heal) → verify Role/hook deploy.
4. Patch wrapper chart: `configuration.enabled: false`, add git init container + values, replace `promToken` with ExternalSecret reference.
5. Trigger one ArgoCD sync → PostSync restart → verify init container materializes and HA boots healthy; verify legacy ConfigMaps are gone.
6. Rollback: revert the wrapper chart values commit (ArgoCD re-syncs; pajikos init machinery returns). The config repo is additive and can stay.

## Open Questions

- Exact GitLab group/path and default branch name for `homeassistant-config` (assumed `main`).
- Vault path/secret engine convention for the git access token and the Prometheus JWT (follow the existing VSO/ESO patterns in the infrastructure repo).
