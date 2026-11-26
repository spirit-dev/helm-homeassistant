# Tasks

## 1. Configuration repository bootstrap (local scaffold + import)

- [x] 1.1 Create `homeassistant-config` project on GitLab (group TBD with user) and generate a read/write **project access token** (bot user, role Maintainer, scopes `read_repository` + `write_repository` — deploy tokens are clone-only and cannot push); store the token in Vault at `gitlab/tokens/homeassistant-config` (fields `user`, `value`) — verify token access is limited to this project and the Vault entry exists (GitLab UI + Vault UI)
- [x] 1.2 Export live `/config` from the pod (kubectl exec tar) into a local working tree and verify all expected dirs are present (configuration.yaml, automations.yaml, scripts.yaml, scenes.yaml, themes/, blueprints/, www/, custom_components/, .storage/)
- [x] 1.3 Normalize imported `configuration.yaml` (dedupe ~20 merged header comments, drop timestamped `configuration.yaml.*` backups) and create the missing `themes/` directory — verify zero duplicate headers and no backup files in the tree
- [x] 1.4 Write `.gitignore` (runtime artifacts: db, logs, backups, .cache, deps, tts, .HA_VERSION, .cloud, .vscode; `.storage/` denylist: auth*, tokens*, core.restore_state, registries, backup) and verify `git status` shows only curated files
- [x] 1.5 Add commit-helper script/Makefile (`commit` target: stage all → descriptive commit → pull --rebase → push) and verify it runs end-to-end against a test clone
- [x] 1.6 User pushes seed commit to GitLab (git ops are user-owned) — verify remote HEAD contains the curated tree

## 2. k8s manifests in the config repo

- [x] 2.1 Write `k8s/` manifests: ServiceAccount + Role + RoleBinding scoped to rollout-restart of the HA StatefulSet in ns `homeassistant` — verify manifests render with kustomize build
  (note: the ExternalSecret was moved to the central external-secret-operator chart `secretSyncs` — see design D8; `k8s/` holds RBAC + hook Job only)
- [x] 2.2 Write the PostSync hook Job manifest (`argocd.argoproj.io/hook: PostSync`) running kubectl rollout restart with the hook ServiceAccount — verify `kubectl auth can-i` check passes for the SA verbs
- [x] 2.3 Create ArgoCD Application `homeassistant-config` (project turingpi-project, dest ns homeassistant, auto-sync + self-heal, path `k8s/`) — verify app syncs Healthy with only the hook/SBAC resources and gitops diff is clean

## 3. Wrapper chart changes (this repo)

- [x] 3.1 Set `home-assistant.configuration.enabled: false` in `helm/values.turingpi.yaml` and verify rendered output no longer contains the `setup-config` init container, `hass-configuration`/`init-script` ConfigMaps (helm template diff)
- [x] 3.2 Add git materialization init container via `initContainers`/`volumes` values (git image, ESO-provisioned credentials env, script: bootstrap-clone on fresh volume / autosave-commit → pull --rebase → push → fetch → reset --hard, tolerant of remote failure) and verify helm template renders the container with correct mounts to the existing PVC
- [x] 3.3 Replace hardcoded `promToken` in `values.turingpi.yaml` with an ExternalSecret reference; update or retire `helm/templates/hasecret.yaml` — verify no plaintext JWT in rendered templates and gitleaks/pre-commit passes
- [x] 3.4 User commits chart changes and pushes to GitLab (git ops are user-owned) — verify ArgoCD syncs the wrapper chart app

## 4. End-to-end validation

- [x] 4.1 Bootstrap cycle: confirm init container materializes repo content into `/config`, HA boots healthy, and legacy ConfigMaps are gone from the namespace — verify via kubectl exec (md5 of configuration.yaml matches git HEAD) and pod readiness
- [x] 4.2 Push-loop: commit a harmless config change (e.g. a comment in scripts.yaml) via code-server helper, observe ArgoCD sync → PostSync restart → HA serves new config — verify via ArgoCD app history and HA UI
- [x] 4.3 Safety net: make an uncommitted UI edit (create a scene in HA UI), restart the pod without committing — verify autosave commit appears on the remote and the edit survives
- [x] 4.4 Runtime hygiene after several restarts: no `configuration.yaml.*` backups, no duplicate headers, DB/logs remain untracked — verify via kubectl exec and `git status` in /config
- [x] 4.5 Failure tolerance: block remote access (revoke token temporarily) and restart pod — verify init container logs a warning, pod starts with last materialized state, and HA remains healthy
