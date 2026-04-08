# How to Release KubeFleet

This page describes the end-to-end process for cutting a new KubeFleet release.

## Overview

A KubeFleet release is triggered by pushing a **Git tag** matching `v*.*.*` (e.g., `v0.4.0`). This fires two GitHub Actions workflows that build and publish all artifacts automatically:

| Workflow | File | What it does |
|----------|------|-------------|
| **Release Images** | `.github/workflows/release.yml` | Builds and pushes Docker images to GHCR |
| **Helm Chart Publisher** | `.github/workflows/chart.yml` | Publishes Helm charts to GitHub Pages and GHCR OCI |

## Artifacts Produced

### Container Images (GHCR)

Three images are built and pushed to `ghcr.io/kubefleet-dev/kubefleet/`:

| Image | Dockerfile | Description |
|-------|-----------|-------------|
| `hub-agent` | `docker/hub-agent.Dockerfile` | Hub cluster controller (scheduler, placement, rollout) |
| `member-agent` | `docker/member-agent.Dockerfile` | Member cluster agent (work applier, resource sync) |
| `refresh-token` | `docker/refresh-token.Dockerfile` | Auth token refresh sidecar |

Each image is tagged twice:
- With the full tag: `v0.4.0`
- Without the `v` prefix: `0.4.0`

### Helm Charts

Two charts are published:

| Chart | Source | Description |
|-------|--------|-------------|
| `hub-agent` | `charts/hub-agent/` | Deploys the hub-agent to the hub cluster |
| `member-agent` | `charts/member-agent/` | Deploys the member-agent to member clusters |

Charts are published to **two** registries:
1. **GitHub Pages** — `https://kubefleet-dev.github.io/kubefleet/charts` (Helm repo index)
2. **OCI / GHCR** — `oci://ghcr.io/kubefleet-dev/kubefleet/charts/hub-agent` (and `member-agent`)

The chart `version` and `appVersion` are set at package time from the release tag.

## Step-by-Step Release Process

### 1. Pre-release Checks

Before tagging, make sure:

- [ ] All CI checks pass on `main` (unit tests, integration tests, lint, CodeQL, Trivy)
- [ ] The code on `main` (or the target release branch) is in a releasable state
- [ ] Any new CRDs have been regenerated (`make manifests generate`)
- [ ] `go.mod` / `go.sum` are tidy (`go mod tidy`)

### 2. Create and Push a Tag

```bash
# Make sure you're on the right branch
git checkout main
git pull origin main

# Create an annotated tag
git tag -a v0.4.0 -m "Release v0.4.0"

# Push the tag to trigger the release workflows
git push origin v0.4.0
```

> **Note:** You can also trigger the workflows manually via `workflow_dispatch` on GitHub Actions, providing the tag as input. This is useful for re-running a failed release without re-pushing the tag.

### 3. Monitor the Workflows

Go to **Actions** in the GitHub repo and watch both workflows:

1. **Release Images** — builds all three Docker images and pushes to GHCR
2. **Helm Chart Publisher** — packages and publishes charts to GitHub Pages and OCI

Both workflows run independently and in parallel.

### 4. Create a GitHub Release

After the workflows succeed, create a GitHub Release:

```bash
gh release create v0.4.0 \
  --title "v0.4.0" \
  --generate-notes \
  --repo kubefleet-dev/kubefleet
```

Or do it from the GitHub UI: **Releases → Draft a new release → Choose the tag → Auto-generate release notes → Publish**.

### 5. Verify Published Artifacts

**Images:**
```bash
# Check images exist
docker pull ghcr.io/kubefleet-dev/kubefleet/hub-agent:v0.4.0
docker pull ghcr.io/kubefleet-dev/kubefleet/member-agent:v0.4.0
docker pull ghcr.io/kubefleet-dev/kubefleet/refresh-token:v0.4.0
```

**Helm charts (OCI):**
```bash
helm show chart oci://ghcr.io/kubefleet-dev/kubefleet/charts/hub-agent --version 0.4.0
helm show chart oci://ghcr.io/kubefleet-dev/kubefleet/charts/member-agent --version 0.4.0
```

**Helm charts (GitHub Pages):**
```bash
helm repo add kubefleet https://kubefleet-dev.github.io/kubefleet/charts
helm repo update
helm search repo kubefleet
```

## How the Build Works Under the Hood

### Image Build

The `release.yml` workflow calls `make push`, which runs:

1. Sets up a Docker Buildx builder with multi-arch support (QEMU emulation)
2. Builds each image using its Dockerfile in `docker/`:
   - Multi-stage build: Go compile stage → distroless runtime image
   - Base image: `mcr.microsoft.com/oss/go/microsoft/golang:1.25.8` (builder) + `gcr.io/distroless/base:nonroot` (runtime)
   - Runs as non-root user `65532:65532`
3. Pushes to GHCR with the `v`-prefixed tag, then creates an additional tag without the `v` prefix using `docker buildx imagetools create`

### Helm Chart Publish

The `chart.yml` workflow does two things:

1. **GitHub Pages**: Uses `stefanprodan/helm-gh-pages` to package charts and push to the `gh-pages` branch
2. **OCI Registry**: Runs `make helm-push` which calls `helm package` + `helm push` for each chart to GHCR

A verification step confirms that the `appVersion` in each published chart matches the release tag.

## Release Branches

For patch releases on older versions, use a `release-*` branch:

```bash
git checkout -b release-0.3 v0.3.0
# Cherry-pick fixes
git cherry-pick <commit>
git tag -a v0.3.1 -m "Release v0.3.1"
git push origin release-0.3 v0.3.1
```

CI runs on `main` and `release-*` branches.

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Workflow failed mid-run | Re-trigger via Actions → workflow_dispatch with the same tag |
| Image push auth failure | Check that `GITHUB_TOKEN` has `packages:write` permission |
| Helm chart version mismatch | The chart `version`/`appVersion` are set at package time from the tag — ensure the tag format is correct (`v*.*.*`) |
| Tag format rejected | The `setup-release.yml` validates the tag matches `^v[0-9]+\.[0-9]+\.[0-9]+` |

## Past Releases

| Tag | Date | Notes |
|-----|------|-------|
| `v0.3.0` | Latest | |
| `v0.2.2` | | |
| `v0.2.1-alpha` | | Alpha pre-release |
| `v0.1.2` | | |
| `v0.1.1` | | |
| `v0.1` | | |
| `v0.0.1` | | Initial release |
