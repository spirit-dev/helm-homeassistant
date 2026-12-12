# Homeassistant Deploy AGENTS.md

## Purpose
GitOps deployment repo for Home Assistant on Kubernetes (Turing Pi env). ArgoCD owns the cluster state; this repo defines the wrapper Helm chart that deploys it.

## Ownership
- `helm/` — wrapper chart: `Chart.yaml`/`Chart.lock`, `values.yaml` + `values.turingpi.yaml`, `templates/` (`config-gitops.yaml` init container materializing the config repo into `/config`, `external-secrets.yaml`, `service-monitor.yaml`, `_helpers.tpl`)
- `Makefile` — `template` / `dry-run` / `install` / `logs`; `install` depends on `warning`, which always exits 1 (ArgoCD owns prod); `ARGOCD-OWNED` is the banner it prints
- `.gitlab-ci.yml` — semantic-release, repo-ci, helm-ci templates from `templates/gitlab/*`
- `renovate.json` — dependency automation
- `README.md` is generated from `README.md.j2` + `.gitlab/badges.md` (`.gitlab/scripts/`); edit the template and keep both in sync
- `openspec/` — OpenSpec changes for this repo

## Local Contracts
- ArgoCD manages deployment; `make install` is intentionally non-functional (always aborts); never helm-install against the live cluster by hand. `FORCE=true` only adds `--force` to helm
- `openspec/specs/ha-config-gitops` documents the config-gitops contract shared with `homeassistant-config`; update it when the init container or sync behavior changes
- Upstream chart dependency: `pajikos/home-assistant-helm-chart` (see `Chart.lock`); wrapper chart only adds config-gitops, secrets, monitoring
- Semantic release via GitLab CI; chart version bumps come from that pipeline

## Work Guidance
- Validate chart changes with `make template ENV=turingpi` (runs `helm template` with `values.turingpi.yaml`)
- Dry-run with `make dry-run ENV=turingpi`
- Production rollout = GitLab MR → semantic-release → helm publish → ArgoCD sync

## Verification
- `make dry-run ENV=turingpi` (read-only helm dry-run)
- `make template ENV=turingpi` must render cleanly
- CI (helm-ci) validates/lints the chart on MRs

## Child DOX Index
(No subtrees)
