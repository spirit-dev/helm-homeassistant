# Spec Delta

## Purpose
Define the behavior contract for managing the Home Assistant configuration directory as a version-controlled Git repository that is materialized into the pod volume, so that configuration changes are traceable, restorable, and reconciled with the running Home Assistant instance.

## ADDED Requirements

### Requirement: Configuration repository mirrors the HA config directory
The system SHALL maintain a Git repository whose tracked tree maps 1:1 onto the Home Assistant `/config` directory, containing `configuration.yaml`, `automations.yaml`, `scripts.yaml`, `scenes.yaml`, `themes/`, `blueprints/`, `www/`, `custom_components/`, and the curated subset of `.storage/` (dashboards and UI-definition files). The repository SHALL exclude via ignore rules all runtime artifacts and credential/state files, including: `home-assistant_v2.db*`, log files, `backups/`, `.cache/`, `deps/`, `tts/`, `.HA_VERSION`, `.cloud/`, `.vscode/`, and within `.storage/`: `auth*`, `tokens*`, `core.restore_state`, device/entity registries, and `backup`.

#### Scenario: Runtime artifacts never enter version control
- **WHEN** Home Assistant writes runtime files (database, logs, restore state) to the volume and the configuration repo state is inspected
- **THEN** those files are ignored by the repository and never appear as tracked or modified entries

#### Scenario: Repository layout matches the config directory
- **WHEN** the repository is materialized into an empty `/config` volume
- **THEN** Home Assistant starts successfully using the materialized configuration with no missing include targets

### Requirement: Volume materialization at pod start
The Home Assistant pod SHALL run an init container that materializes the configuration repository into `/config` before Home Assistant starts. On a fresh volume (no Git worktree present) it SHALL bootstrap the worktree from the remote. On an existing worktree it SHALL first commit any dirty state with an `autosave` marker, push it if the remote accepts the update, then fetch and reset the worktree to the remote's current HEAD. Files that are untracked and ignored SHALL NOT be deleted during materialization.

#### Scenario: Fresh volume bootstrap
- **WHEN** the pod starts against a volume with no existing configuration or Git history
- **THEN** the init container materializes the full repository content and Home Assistant boots with the repo-tracked configuration

#### Scenario: Uncommitted UI edits survive a restart
- **WHEN** Home Assistant's UI has written changes to tracked files (e.g. dashboard or automation edits) that were never committed, and the pod restarts
- **THEN** the init container preserves those changes by committing them as an autosave commit before reconciling the worktree to the remote HEAD

#### Scenario: Reconciliation to pushed HEAD
- **WHEN** a commit has been pushed to the configuration repository and the pod restarts
- **THEN** the volume content for tracked files matches the repository HEAD exactly, replacing any older on-volume content

### Requirement: Sync-triggered restart
A commit to the configuration repository SHALL result in the Home Assistant StatefulSet being rolled without manual operator action. The reconciliation SHALL be triggered by the ArgoCD Application watching the configuration repository, and the StatefulSet restart SHALL be performed by a PostSync hook owned by that Application.

#### Scenario: Pushed config change reaches Home Assistant
- **WHEN** a configuration change is committed and pushed to the configuration repository and the ArgoCD Application syncs
- **THEN** the PostSync hook rolls the Home Assistant StatefulSet and the running instance serves the new configuration after startup completes

#### Scenario: No change produces no restart
- **WHEN** the configuration repository receives no new commits
- **THEN** no StatefulSet restart is triggered by the configuration pipeline (restarts may still occur from Helm chart upgrades)

### Requirement: Git credential provisioning via External Secrets
Git credentials for the configuration repository SHALL be provisioned as a Kubernetes Secret managed by External Secrets (backed by Vault), containing a read/write GitLab project access token (bot user, `read_repository` + `write_repository` scopes — deploy tokens are clone-only and cannot push) scoped to the configuration repository only. Both the init container and the code-server sidecar SHALL consume this Secret. No plaintext credentials SHALL be stored in Git-tracked Helm values, manifests, or repository files.

#### Scenario: No credentials in version control
- **WHEN** the wrapper chart values and the configuration repository manifests are audited
- **THEN** no access tokens, passwords, or bearer tokens appear in plaintext in any tracked file

#### Scenario: Least-privilege scope
- **WHEN** the git access token is compromised
- **THEN** its access is limited to the single configuration repository (read/write) and revocable independently of other GitLab projects

### Requirement: Chart init machinery retirement
The Home Assistant Helm chart SHALL no longer generate or run the pajikos `configuration.enabled`/`forceInit` mechanism (the `hass-configuration` and `init-script` ConfigMaps and the yq-merge init container). The live `configuration.yaml` SHALL be owned by the configuration repository; the chart SHALL NOT merge templated configuration content into the volume at any time.

#### Scenario: No forced merge artifacts accumulate
- **WHEN** the Home Assistant pod restarts multiple times
- **THEN** no timestamped `configuration.yaml.*` backup files are created and no duplicate header comments accumulate in the live configuration

#### Scenario: Legacy ConfigMaps removed
- **WHEN** the updated chart is synced by ArgoCD
- **THEN** the ConfigMaps previously generated by the `configuration.enabled` block are no longer present in the namespace

### Requirement: Prometheus token secret hygiene
The Prometheus long-lived bearer token currently hardcoded in the wrapper chart values SHALL be removed from Git-tracked files and SHALL be provisioned through External Secrets in the same Secret consumed by the ServiceMonitor bearer-token reference.

#### Scenario: Token lives only in Vault-sourced Secret
- **WHEN** the wrapper chart values file is reviewed or a secret-scan runs on the repository
- **THEN** no Prometheus JWT is present in plaintext

### Requirement: Code-server commit workflow
The code-server sidecar SHALL provide a working Git workflow against the configuration repository: preconfigured Git identity, remote URL, and a helper script (or Makefile target) that stages all changes, commits with a descriptive message, and pushes. A user SHALL be able to commit and push volume state in a single command inside code-server.

#### Scenario: One-command commit of current state
- **WHEN** a user runs the commit helper inside the code-server sidecar after editing files or using the Home Assistant UI
- **THEN** all tracked-file changes are committed with a message and pushed to the configuration repository remote
