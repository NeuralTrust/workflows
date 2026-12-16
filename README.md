# NeuralTrust Shared Workflows

Reusable GitHub Actions workflows for the NeuralTrust organization.

## Pipeline Architecture

Every repo follows the same standardized pipeline:

```
┌──────────────┐     ┌────────────────────────────────────────────────────────────────┐
│ Push develop │────▶│ deploy.yml → build → scan (blocks push) → push                 │──▶ Dev
└──────────────┘     │            → kustomize → Slack notify                          │
                     └────────────────────────────────────────────────────────────────┘

┌──────────────┐     ┌──────────────────────────────────────────────────────────────┐
│ PR → main    │────▶│ ci.yml → Tests + SAST/security + metadata validation         │
└──────────────┘     └──────────────────────────────────────────────────────────────┘

┌──────────────┐     ┌──────────────────────────────────────────────────┐
│ Push main    │────▶│ auto-release.yml → AI Semver Bump → GitHub Release│
└──────────────┘     └────────────────────────┬─────────────────────────┘
                                              │ triggers
                    ┌─────────────────────────▼──────────────────────────────────────┐
                    │ release.yml → Smart Release (promote or rebuild)               │
                    │                                                                │
                    │   develop→main PR?  ──YES──▶  SCAN → PROMOTE (crane copy)      │──▶ Prod
                    │   hotfix/direct?    ──YES──▶  REBUILD → SCAN                   │──▶ Prod
                    │                                                                │
                    │   Scan blocks CRITICAL/HIGH fixable CVEs (see image-scan.yml)  │
                    └────────────────────────────────────────────────────────────────┘

┌──────────────┐     ┌──────────────────────────────────────────────────┐
│ Weekly       │────▶│ Dependabot → dependency update PRs (auto)        │
└──────────────┘     └──────────────────────────────────────────────────┘
```

### Workflows Per Repo

| File | Trigger | What it does |
|------|---------|-------------|
| `deploy.yml` | Push to `develop` | Build with COMMIT_SHA → deploy to dev |
| `ci.yml` | PR to `main` | Tests + SAST/security + PR metadata validation |
| `auto-release.yml` | Push to `main` | AI determines semver bump → creates GitHub Release |
| `release.yml` | GitHub Release published | Smart release (promote or rebuild) → deploy to prod |
| `sync-develop.yml` | Push to `main` | Opens a `main` → `develop` sync PR when `main` has commits `develop` lacks ([details](#main--develop-sync)) |

### Deployments Page & Badge

The job that writes the overlay sets a job-level `environment:`, so GitHub
records a deployment for every overlay update and the repo's **Deployments**
page and badge show the current dev and prod state:

| Workflow | Environment |
|----------|-------------|
| `docker-build-deploy.yml`, `multi-image-deploy.yml` | `dev` on `develop`, `prod` on `main` |
| `release-promote.yml`, `multi-image-release-promote.yml`, `multi-image-release.yml` | `prod` (covers every prod overlay the job writes) |

- **Success means the overlay commit landed**, not that the rollout finished —
  the GitOps controller applies it after that.
- The environment is created in the calling repo on first use, with no
  protection rules. If you add a branch policy to `prod`, allow both `main` and
  the `v*` release tags, or release jobs will be rejected.
- **Environment secrets override caller secrets** in a job that sets
  `environment:`. Never store a secret named like one these workflows take
  (`DEPLOY_APP_ID`, `GH_TOKEN`, `SLACK_WEBHOOK_URL`, …) in a `dev` or `prod` environment.
- A repo that writes its overlay in its own job (instead of calling one of the
  workflows above) adds the same `environment:` line to that job.

### Branching & Merge Strategy

| PR Target | Merge Method | Why |
|-----------|-------------|-----|
| Feature → `develop` | **Squash merge** | Keeps develop history clean, one commit per feature |
| `develop` → `main` | **Merge commit** | Preserves commit graph so histories stay in sync |

> **Important:** Using squash merge for `develop` → `main` causes history divergence — the next
> comparison will show old commits even though their content was already merged. Always use
> "Create a merge commit" when merging `develop` into `main`.

Hotfixes merged straight to `main` and the release bot's commits never reach `develop` on
their own. [`sync-main-to-develop.yml`](#main--develop-sync) opens the `main` → `develop`
pull request that brings them back; merge it with a merge commit as well.

---

## Available Reusable Workflows

### Build & Deploy

| Workflow | Description |
|----------|-------------|
| [`docker-build-deploy.yml`](#docker-build--deploy) | Build + push + kustomize (single image, COMMIT_SHA) |
| [`multi-image-deploy.yml`](#multi-image-build--deploy) | Matrix build + kustomize (multiple images, COMMIT_SHA) |

### Release

| Workflow | Description |
|----------|-------------|
| [`release-promote.yml`](#smart-release-promote--rebuild) | **Recommended** — Smart release: promote from dev or rebuild (single image) |
| [`multi-image-release-promote.yml`](#multi-image-smart-release) | **Recommended** — Smart release for multi-image services |
| [`python-publish.yml`](#python-package-publish) | Build and publish Python package to GCP Artifact Registry (uv/poetry) |
| [`multi-image-release.yml`](#multi-image-release-legacy) | Legacy — Always rebuilds (multiple images, release tag) |
| [`sync-main-to-develop.yml`](#main--develop-sync) | After a push to `main`, opens a `main` → `develop` sync PR when `main` has commits `develop` lacks |

### CI / Quality

| Workflow | Description |
|----------|-------------|
| [`tests.yml`](#tests--linting) | Generic test runner (Go/Python/Node/Rust) + optional services |
| [`sast.yml`](#sast--security) | Trivy + Gitleaks + language SAST and reachable Go vulnerability scanning |
| [`image-scan.yml`](#docker-image-scanning) | Trivy container image scan (warn on dev, block on prod release) |
| [`seo-check.yml`](#seo-static-audit) | Static Next.js SEO audit (metadata, sitemap/robots presence); job summary |
| [`seo-live-url.yml`](#seo-live-url) | Live site: homepage / `robots.txt` / sitemap content audit + Lighthouse SEO |
| [`ai-review.yml`](.github/workflows/ai-review.yml) | AI PR review: blocking confidentiality check (Haiku 5.5) + advisory quality review (Sonnet 5.5). Rules live in a private repository; usage in the file header |
| [`ai-release-bump.yml`](#ai-release-bump) | AI-powered semver classification + GitHub Release creation (also promotes `## [Unreleased]` in CHANGELOG) |

### Post-Deploy

| Workflow | Description |
|----------|-------------|
| [`smoke-test.yml`](#smoke-test) | Post-deploy verification: HTTP health polling, FluxCD rollout check, or Flux commit status |
| [`e2e-playwright.yml`](#e2e-playwright) | Playwright E2E tests from the `e2e-tests` image + Allure reporting |

### Building Blocks

| Workflow | Description |
|----------|-------------|
| [`build-push-image.yml`](#build--push-image) | Standalone Docker build + push (for advanced composition) |

| Composite action | Description |
|------------------|-------------|
| [`setup-node-project`](.github/actions/setup-node-project/action.yml) | pnpm (when used) + Node + dependencies, with an optional `node_modules` cache. One step for every Node job |
| [`setup-node-deps`](.github/actions/setup-node-deps/action.yml) | Only the cached `node_modules` install, for a job that sets up Node itself |

---

## Which Release Workflow Should I Use?

```
Is your dev and prod registry in the same GCP project?
│
├─ NO (different projects) ← most NeuralTrust services
│  │
│  │  How many Docker images?
│  │
│  ├─ 1 image  → release-promote.yml (smart: promote + rebuild fallback)
│  │
│  └─ 2+ images → multi-image-release-promote.yml
│
└─ YES (same project)
   │
   └─ 2+ images → multi-image-release.yml
```

---

## Smart Release (Promote + Rebuild)

**`release-promote.yml`** — The recommended release workflow. Automatically detects the best strategy:

| Scenario | Strategy | Time | What happens |
|----------|----------|------|-------------|
| develop → main PR merged | **Promote** | ~10 seconds | Scans dev image → copies to prod if clean (byte-identical) |
| Hotfix / direct push to main | **Rebuild** | ~2-5 minutes | Full Docker build → scan prod image before kustomize update |

### Image scan gate (prod only)

Before any prod tag is applied or kustomization is updated, the release image is scanned for **fixable CRITICAL/HIGH** CVEs. A failure blocks the release and sends a Slack alert.

| Strategy | Image scanned | When copy/build completes |
|----------|---------------|---------------------------|
| **Promote** | Dev source image (by commit SHA) | Crane copy runs **after** scan passes — a dirty dev image never gets a prod release tag |
| **Rebuild** | Freshly built prod image | Kustomize update runs **after** scan passes |

Dev deploys use the same scanner with `block_vulnerability_findings: true`. HIGH/CRITICAL findings fail the scan job (and the parent run), but kustomize only needs the build, so develop still ships.

### How detection works

1. Queries the GitHub API for PRs associated with the release commit
2. If a merged PR from `develop` → `main` is found:
   - Gets the develop branch tip SHA from the PR
   - Verifies the dev image exists in the dev registry (by commit SHA)
   - If found → **promote** (crane copy)
   - If not found → falls back to **rebuild**
3. If no develop→main PR → **rebuild** (hotfix path)

### Release job flow

```
release (detect strategy + build if hotfix)
    │
    ▼
scan (Trivy — blocks on fixable CRITICAL/HIGH)
    │
    ├─ promote ──▶ promote-copy (crane dev → prod)
    │
    └─ rebuild ──▶ (promote-copy skipped)
    │
    ▼
update-kustomization + Slack notify
```

### Benefits of promote

- **Zero build time** — image copy takes ~10 seconds vs minutes for a full build
- **Byte-identical binary** — what was tested in dev is exactly what runs in prod
- **Scan-before-promote** — prod tags are only applied after the dev image passes the vulnerability gate
- **Version injection via ConfigMap** — `APPLICATION_VERSION` is set in `config.env`, picked up by kustomize `configMapGenerator`, and overrides the build-time value at runtime

### Quick Start

```yaml
# .github/workflows/release.yml
name: Release
on:
  release:
    types: [published]

permissions:
  contents: write
  id-token: write

jobs:
  release:
    uses: NeuralTrust/workflows/.github/workflows/release-promote.yml@main
    with:
      image_name: my-service
      gcp_project_id: ${{ vars.PROD_GCP_PROJECT_ID }}
      dev_gcp_project_id: ${{ vars.DEV_GCP_PROJECT_ID }}
    secrets:
      WIF_PROVIDER: ${{ secrets.PROD_WIF_PROVIDER }}
      WIF_SERVICE_ACCOUNT: ${{ secrets.PROD_WIF_SERVICE_ACCOUNT }}
      DEPLOY_APP_ID: ${{ secrets.DEPLOY_APP_ID }}
      DEPLOY_APP_PRIVATE_KEY: ${{ secrets.DEPLOY_APP_PRIVATE_KEY }}
```

With build args (used only for the rebuild/hotfix fallback):

```yaml
jobs:
  release:
    uses: NeuralTrust/workflows/.github/workflows/release-promote.yml@main
    with:
      image_name: my-service
      gcp_project_id: ${{ vars.PROD_GCP_PROJECT_ID }}
      dev_gcp_project_id: ${{ vars.DEV_GCP_PROJECT_ID }}
      build_args: |
        VERSION=${{ github.event.release.tag_name }}
        GIT_COMMIT=${{ github.sha }}
      github_token_build_secret: GH_TOKEN   # read-only App token for private Go modules
    secrets:
      WIF_PROVIDER: ${{ secrets.PROD_WIF_PROVIDER }}
      WIF_SERVICE_ACCOUNT: ${{ secrets.PROD_WIF_SERVICE_ACCOUNT }}
      DEPLOY_APP_ID: ${{ secrets.DEPLOY_APP_ID }}
      DEPLOY_APP_PRIVATE_KEY: ${{ secrets.DEPLOY_APP_PRIVATE_KEY }}
      SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

### Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `image_name` | Yes | — | Docker image name in the registry |
| `gcp_project_id` | Yes | — | Prod GCP Project ID (destination) |
| `dev_gcp_project_id` | Yes | — | Dev GCP Project ID (source for promote) |
| `registry` | No | `europe-west1-docker.pkg.dev` | Artifact Registry host |
| `repository` | No | `nt-docker` | Artifact Registry repository |
| `dockerfile` | No | `Dockerfile` | Dockerfile path (rebuild only) |
| `context` | No | `.` | Build context (rebuild only) |
| `build_target` | No | — | Multi-stage target (rebuild only) |
| `build_args` | No | — | Build args (rebuild only) |
| `cache_mode` | No | `inline` | Buildx cache export mode for rebuilds. `max` also caches earlier stages, such as dependency installs, in the prod registry so the next rebuild reuses them; a promote then leaves the `:cache` tag alone instead of copying the dev image over it. Also on `multi-image-release-promote.yml`, with a per-image `cache_mode` override in `images` |
| `tag_prefix` | No | — | Tag prefix (e.g., `gpu-`) |
| `tag_suffix` | No | — | Tag suffix |
| `kustomize_name` | No | `image_name` | Image name in kustomization.yaml |
| `overlay_path` | No | `k8s/overlays/prod` | Primary prod overlay. If `k8s/overlays/prod-us` exists, release jobs update it in the same commit (US regional Flux) |
| `config_env_file` | No | `config.env` | Config env file name in overlay |
| `dev_branch` | No | `develop` | Dev branch name (for PR detection) |
| `promote_ignore_paths` | No | `k8s/**`, `.github/**`, `CHANGELOG.md` | Pathspecs that cannot reach the image, for the content-equivalence gate |

### Why a promote can become a rebuild

A promote copies the image the dev branch already built, so it only ships the
right bytes when the released commit and that dev commit have the same content.
They diverge whenever `main` takes a hotfix or a dependency bump that the dev
branch has not merged back: the merge commit keeps main's side of those files,
but the dev image predates them. Promoting it would ship a tree that was never
built for this release and revert those changes, with no build and no diff to
show it.

The dev head is usually a commit that never built an image — the deploy
overlay bump, docs, CI config — so the release first walks first-parent from the
dev commit to the nearest ancestor that has an image in the dev registry, and
treats that as the artifact's source. It then compares that built commit with
the released commit outside `promote_ignore_paths` and downgrades to a rebuild on
any drift, logging the offending files. A rebuild
reproduces the released tree exactly, so it is always the safe answer — the
promote is only an optimisation. If a repo keeps rebuilding, back-merge `main`
into the dev branch rather than widening `promote_ignore_paths`.

### Secrets

| Secret | Required | Description |
|--------|----------|-------------|
| `WIF_PROVIDER` | Yes | GCP Workload Identity Federation provider |
| `WIF_SERVICE_ACCOUNT` | Yes | GCP service account email |
| `BUILD_SECRETS` | No | Build args with masked values (rebuild only). Not secret inside the build — see [Build args vs build secrets](#build-args-vs-build-secrets) |
| `DOCKER_SECRETS` | No | BuildKit secrets for tokens and passwords (rebuild only) |
| `DEPLOY_APP_ID` / `DEPLOY_APP_PRIVATE_KEY` | Yes | The CI GitHub App ([GitHub tokens](#github-tokens)): pushes the prod overlay, and mints the read token for `github_token_build_secret` |
| `GH_TOKEN` | No | Deprecated PAT, used only when the App is not passed |
| `SLACK_WEBHOOK_URL` | No | Slack webhook for notifications |

---

## Multi-Image Smart Release

**`multi-image-release-promote.yml`** — Same smart promote/rebuild logic for multi-image services.

```yaml
jobs:
  release:
    uses: NeuralTrust/workflows/.github/workflows/multi-image-release-promote.yml@main
    with:
      images: |
        [
          {"name": "my-service", "target": "api"},
          {"name": "my-service-cli", "target": "cli"}
        ]
      kustomize_images: |
        [
          {"kustomize_name": "my-service", "image_name": "my-service"},
          {"kustomize_name": "my-service-cli", "image_name": "my-service-cli"}
        ]
      gcp_project_id: ${{ vars.PROD_GCP_PROJECT_ID }}
      dev_gcp_project_id: ${{ vars.DEV_GCP_PROJECT_ID }}
      commit_message_prefix: my-service
    secrets:
      WIF_PROVIDER: ${{ secrets.PROD_WIF_PROVIDER }}
      WIF_SERVICE_ACCOUNT: ${{ secrets.PROD_WIF_SERVICE_ACCOUNT }}
      DEPLOY_APP_ID: ${{ secrets.DEPLOY_APP_ID }}
      DEPLOY_APP_PRIVATE_KEY: ${{ secrets.DEPLOY_APP_PRIVATE_KEY }}
      SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

Detection runs once; each image is released in parallel via a matrix job. Per image:

```
release (detect strategy + build if rebuild) → scan (image-scan.yml) → promote-copy → update-kustomization
```

Each image is scanned for fixable CRITICAL/HIGH CVEs **before** crane copy or kustomize update — same gate as single-image `release-promote.yml`.

It also takes the same `promote_ignore_paths` input and applies the same source resolution and content-equivalence gate described under [Smart Release](#why-a-promote-can-become-a-rebuild), once per image in the matrix job.

---

## APPLICATION_VERSION & Health Endpoints

### Standard health endpoint format

All services expose a `/health` endpoint returning:

```json
{
  "status": "healthy",
  "version": "v1.2.3",
  "time": "2026-02-07T20:06:41Z"
}
```

### How version is injected

The version flows through two mechanisms:

| Environment | Mechanism | Value |
|-------------|-----------|-------|
| **Dev** (develop push) | Dockerfile `ENV APPLICATION_VERSION=${APP_VERSION}` | Commit SHA |
| **Prod** (release) | Kubernetes ConfigMap via `config.env` → `APPLICATION_VERSION=v1.2.3` | Release tag |

In production, the ConfigMap env var overrides the Dockerfile value because Kubernetes env vars take precedence.

### Language-specific implementation

**Go** — `init()` function reads from env, overriding ldflags:

```go
func init() {
    if v := os.Getenv("APPLICATION_VERSION"); v != "" {
        Version = v
    }
}
```

**Python** — reads from env directly:

```python
app_version = os.environ.get("APPLICATION_VERSION", "unknown")
```

**Node.js** — reads from env directly:

```typescript
version: process.env.APPLICATION_VERSION || 'unknown'
```

### config.env management

All deploy/release workflows automatically update `APPLICATION_VERSION` in the overlay's `config.env`:

- Dev deploy: `APPLICATION_VERSION=<commit-sha>`
- Prod release: `APPLICATION_VERSION=<release-tag>` (e.g., `v1.2.3`)

The kustomize `configMapGenerator` picks this up, regenerates the ConfigMap with a new hash suffix, and Kubernetes triggers a rollout.

---

## AI Release Bump

**`ai-release-bump.yml`** — Analyzes commits since the last release using OpenAI and determines the appropriate [semver](https://semver.org/) bump:

- **MAJOR** — incompatible API changes, breaking changes
- **MINOR** — new features, backward-compatible functionality
- **PATCH** — bug fixes, docs, refactoring, dependency updates

Then creates a **GitHub Release** with the new version tag. The release event triggers the repo's `release.yml` for deployment.

### Quick Start

```yaml
# .github/workflows/auto-release.yml
name: Auto Release
on:
  push:
    branches: [main]

permissions:
  contents: write

jobs:
  release:
    uses: NeuralTrust/workflows/.github/workflows/ai-release-bump.yml@main
    secrets:
      OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
      DEPLOY_APP_ID: ${{ secrets.DEPLOY_APP_ID }}
      DEPLOY_APP_PRIVATE_KEY: ${{ secrets.DEPLOY_APP_PRIVATE_KEY }}
      SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

### Inputs

| Input | Default | Description |
|-------|---------|-------------|
| `model` | `gpt-5.6-luna` | OpenAI model for classification |
| `default_bump` | `patch` | Fallback if AI classification fails |
| `initial_version` | `v0.1.0` | Version for repos with no previous tags |
| `tag_prefix` | `v` | Prefix for version tags |
| `dry_run` | `false` | Compute version without creating release |
| `version_update_script` | `''` | Shell commands to update version files. Receives `VERSION` and `TAG` env vars. |
| `update_changelog` | `true` | If true, promote `## [Unreleased]` → `## [vX.Y.Z] — YYYY-MM-DD` in the changelog file before tagging. |
| `changelog_path` | `CHANGELOG.md` | Path of the changelog file to promote. |
| `unreleased_heading` | `## [Unreleased]` | Heading used for the unreleased section in the changelog. |
| `image_scan_enabled` | `false` | Block release creation on a Trivy scan of the image the release will promote. See [Pre-release image scan](#pre-release-image-scan). |
| `image_name` | `''` | Image name in the dev registry (required with the scan). |
| `dev_gcp_project_id` | `''` | Dev GCP project holding the image (required with the scan). |
| `registry` / `repository` | `europe-west1-docker.pkg.dev` / `nt-docker` | Artifact Registry host and repository. |
| `image_tag_prefix` / `image_tag_suffix` | `''` | Must match the `tag_prefix` / `tag_suffix` the repo's `release.yml` passes to `release-promote.yml`. |
| `dev_branch` | `develop` | Must match `release.yml`'s `dev_branch`. |
| `promote_ignore_paths` | `k8s/**`, `.github/**`, `CHANGELOG.md` | Must match `release.yml`'s `promote_ignore_paths`. |
| `image_scan_severity` | `CRITICAL,HIGH` | Trivy severities that block. |
| `accept_vulnerability_risk` | `false` | Log findings without blocking. |

### Pre-release image scan

With `image_scan_enabled: true` the release is created only after the image it will ship passes Trivy. The gate makes the same decision `release-promote.yml` will make when the release fires, and scans that image:

| The pushed `main` commit is… | `release-promote.yml` will… | The gate scans |
|---|---|---|
| a `develop`→`main` merge whose built dev commit matches it outside `promote_ignore_paths` | promote that dev image | that image, **pinned by digest** (the same bytes `crane copy` sends to prod) |
| a hotfix / direct push, `main` ahead of `develop`, or no dev image within 30 commits | rebuild | nothing: no image exists yet. The skip and its reason go to the run summary, and `release-promote.yml` scans the rebuilt image before any overlay moves |

The gate never scans `:latest` or any other mutable tag. A `main` commit has no dev image of its own, and `:latest` points at whatever `develop` built last, so a CVE fix merged to `main` could never clear a gate keyed on it.

The prefix, suffix, dev branch and ignore paths must match the repo's `release.yml`. A mismatch is safe, because `release-promote.yml` still scans what actually ships, but the gate then skips a release it could have checked.

### Outputs

| Output | Description |
|--------|-------------|
| `new_version` | The new version tag (e.g., `v1.2.3`) |
| `bump_type` | The bump type (`major`, `minor`, `patch`) |
| `previous_version` | The previous version tag |

### Release notes

The workflow creates a minimal GitHub Release body:

- **What changed** — bump type and AI reason
- **Commits** — list since the previous tag

It does **not** append installation instructions, container image tables, or an AI semver footer. Repos that need those (e.g. `neuraltrust-platform`) extend the release in a follow-up workflow (`publish-chart.yml` appends **Container images** and **Installation**).

If release creation fails (image-scan gate, image lookup error, publish error, or bump failure), the workflow posts a Slack message with the reason. Pass `SLACK_WEBHOOK_URL` from the caller; without it the job still fails and writes the reason to the step summary.

### Loop Guard

The bump-guard skips this workflow when the head commit message starts with:

- `chore: bump version to …` — this workflow's own version bump commit.
- `docs(changelog):` — the prefix historically used by changelog-feed automation.

If you configure additional automated commits that push to `main`, prefix them similarly so they don't retrigger the release pipeline.

> **Important:** the bump commit, tag and release are made with the CI GitHub App's token (`DEPLOY_APP_*`), not `GITHUB_TOKEN`, so the release event triggers `release.yml`. See [GitHub tokens](#github-tokens).

---

## Tests & Linting

**`tests.yml`** — Generic test runner supporting multiple languages with optional service containers.

### Supported Languages

| Language | Setup | Default Lint | Default Test |
|----------|-------|-------------|-------------|
| `go` | `actions/setup-go` | `golangci-lint run --timeout=10m ./...` | `go test -v -race -coverprofile=coverage.txt ./...` |
| `python` | `actions/setup-python` | `ruff check .` | `pytest -v --cov --cov-report=xml` |
| `node` | `actions/setup-node` (+ `pnpm/action-setup` with `node_package_manager: pnpm`) | `npx eslint .` / `pnpm exec eslint .` | `npm test` / `pnpm test` |
| `rust` | `dtolnay/rust-toolchain` | `cargo fmt --check && cargo clippy -D warnings` | `cargo test --verbose` |

Go lint installs the pinned `golangci_version` from source with the selected
`language_version` toolchain. This avoids running a prebuilt linter compiled by
an older Go release against code that uses a newer language or standard-library
surface.

Callers that need a temporary Go build experiment can set `go_experiment`; the
value is exported as `GOEXPERIMENT` in both the lint and test jobs. Leave it
empty for the toolchain default.

### Optional Services

Start service containers with health checks and auto-exported env vars:

| Service | Input | Env Vars Exported |
|---------|-------|-------------------|
| PostgreSQL | `postgres_enabled: true` | `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `DATABASE_URL` |
| ClickHouse | `clickhouse_enabled: true` | `CLICKHOUSE_HOST`, `CLICKHOUSE_PORT`, `CLICKHOUSE_HTTP_PORT`, `CLICKHOUSE_URL` |
| Redis | `redis_enabled: true` | `REDIS_HOST`, `REDIS_PORT`, `REDIS_URL` |
| Kafka (KRaft) | `kafka_enabled: true` | `KAFKA_SERVER`, `KAFKA_BOOTSTRAP_SERVERS` |

### Quick Start

```yaml
# Minimal (Go)
jobs:
  test:
    uses: NeuralTrust/workflows/.github/workflows/tests.yml@main
    with:
      language: go
      language_version: '1.27'
```

```yaml
# Split tests (recommended pattern — lint only once, services only where needed)
jobs:
  unit-tests:
    uses: NeuralTrust/workflows/.github/workflows/tests.yml@main
    with:
      language: go
      language_version: '1.27'
      go_private_modules: true
      lint_enabled: true
      coverage_enabled: true
      test_command: |
        go test -v -race -coverprofile=coverage.txt -covermode=atomic ./internal/...
      setup_commands: |
        cp .env.example .env
    secrets:
      DEPLOY_APP_ID: ${{ secrets.DEPLOY_APP_ID }}
      DEPLOY_APP_PRIVATE_KEY: ${{ secrets.DEPLOY_APP_PRIVATE_KEY }}

  integration-tests:
    uses: NeuralTrust/workflows/.github/workflows/tests.yml@main
    with:
      language: go
      language_version: '1.27'
      go_private_modules: true
      lint_enabled: false
      postgres_enabled: true
      postgres_db: my_app
      redis_enabled: true
      test_command: |
        go test -v -race ./tests/integration
    secrets:
      DEPLOY_APP_ID: ${{ secrets.DEPLOY_APP_ID }}
      DEPLOY_APP_PRIVATE_KEY: ${{ secrets.DEPLOY_APP_PRIVATE_KEY }}
      TEST_SECRETS: |
        OPENAI_API_KEY=${{ secrets.OPENAI_API_KEY }}
```

```yaml
# Python with Kafka + PostgreSQL
jobs:
  test:
    uses: NeuralTrust/workflows/.github/workflows/tests.yml@main
    with:
      language: python
      language_version: '3.12'
      postgres_enabled: true
      kafka_enabled: true
      coverage_enabled: true
      coverage_file: coverage.xml
```

```yaml
# Version read from go.mod, and a pnpm workspace
jobs:
  go:
    uses: NeuralTrust/workflows/.github/workflows/tests.yml@main
    with:
      language: go
      language_version_file: services/go.mod   # one source of truth for the toolchain
      working_directory: services
  web:
    uses: NeuralTrust/workflows/.github/workflows/tests.yml@main
    with:
      language: node
      language_version: '22'
      node_package_manager: pnpm                # pnpm version from package.json packageManager
      lint_command: pnpm --filter @acme/web typecheck
      test_command: pnpm --filter @acme/web build
```

```yaml
# Vitest split over 4 parallel jobs, with one merged report
jobs:
  tests:
    uses: NeuralTrust/workflows/.github/workflows/tests.yml@main
    with:
      language: node
      language_version: '24'
      test_shards: 4
      node_modules_cache: true                    # optional: skip npm ci when nothing changed
      node_modules_cache_extra_key_files: prisma/schema.prisma
      typecheck_enabled: true                     # optional: Typecheck (node) job in parallel
      typecheck_command: npm run typecheck
```

### Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `language` | Yes | — | `go`, `python`, `node`, `rust` |
| `language_version` | One of these two | — | Version string (e.g., `1.27`, `3.12`, `22`, `1.78`). Wins when both are set |
| `language_version_file` | One of these two | — | File to read the version from, relative to the repository root (`services/go.mod`, `.nvmrc`, `.python-version`). Go, Node and Python |
| `node_package_manager` | No | `npm` | `npm` or `pnpm`: setup, cache, install (`npm ci` / `pnpm install --frozen-lockfile`) and the default lint and test commands |
| `pnpm_version` | No | *(packageManager)* | pnpm version; empty reads `packageManager` from `working_directory/package.json` |
| `node_modules_cache` | No | `false` | Node only: cache `node_modules` keyed on the lockfile, so jobs skip the install when nothing changed. See [node_modules cache](#node_modules-cache) |
| `node_modules_cache_extra_key_files` | No | — | Files hashed into that key on top of the lockfile (always included), one per line, relative to `working_directory` (e.g. `prisma/schema.prisma`) |
| `test_enabled` | No | `true` | Enable test execution |
| `test_command` | No | *(auto)* | Custom test command (overrides language default) |
| `test_shards` | No | `1` | Node only: split the tests over this many parallel jobs (1–8). See [Test sharding](#test-sharding) |
| `test_report_path` | No | `.vitest-reports` | Node, sharded only: folder each shard writes its report to, relative to `working_directory` |
| `test_merge_command` | No | *(Vitest)* | Node, sharded only: merges the shard reports in `test_report_path`. Empty runs `vitest --merge-reports` |
| `lint_enabled` | No | `true` | Enable linting |
| `lint_command` | No | *(auto)* | Custom lint command (overrides language default) |
| `ty_enabled` | No | `false` | Run Astral `ty check` during default Python linting (preview type checker) |
| `typecheck_enabled` | No | `false` | Node only: run a type-check in its own **Typecheck (node)** job, in parallel with Lint and Test. See [Typecheck](#typecheck) |
| `typecheck_command` | No | *(tsc)* | Command for that job. Empty runs `tsc --noEmit` with the installed TypeScript (`npx --no-install` / `pnpm exec`) |
| `coverage_enabled` | No | `false` | Generate coverage report in job summary |
| `coverage_file` | No | `coverage.txt` | Coverage file path |
| `working_directory` | No | `.` | Working directory for all commands |
| `setup_commands` | No | — | Commands to run before tests (e.g., install deps, copy env files) |
| `uv_sync_args` | No | `--frozen --all-extras --all-groups` | Arguments for `uv sync` (Python only). Override when extras conflict, e.g. `--frozen --extra cpu --extra dev` |
| `go_private_modules` | No | `false` | Enable private Go module access for `github.com/NeuralTrust/*` |
| `golangci_version` | No | `v2.14.0` | golangci-lint version built with the selected Go toolchain |
| `go_experiment` | No | — | Optional `GOEXPERIMENT` value for Go lint and test jobs |
| `go_race_cache` | No | `false` | Go only: carry the build cache (race and cover builds included) and the module cache across Test runs. See [Go race build cache](#go-race-build-cache) |
| `go_race_cache_key` | No | — | Extra text hashed into that key, for two caller jobs with the same test command, working directory and `go_experiment` |
| `kreuzberg_enabled` | No | `false` | Install Kreuzberg FFI + Tesseract OCR before tests (Go CGO builds) |
| `kreuzberg_version` | No | `v4.1.0` | Kreuzberg FFI release version (only when `kreuzberg_enabled: true`) |

**Service inputs:**

| Input | Default | Description |
|-------|---------|-------------|
| `postgres_enabled` | `false` | Start PostgreSQL container |
| `postgres_version` | `16` | PostgreSQL version |
| `postgres_db` | `testdb` | Database name |
| `postgres_user` | `postgres` | Database user |
| `postgres_password` | `postgres` | Database password |
| `clickhouse_enabled` | `false` | Start ClickHouse container |
| `clickhouse_version` | `24` | ClickHouse version |
| `redis_enabled` | `false` | Start Redis container |
| `redis_version` | `7` | Redis version |
| `kafka_enabled` | `false` | Start Kafka (KRaft mode) container |
| `kafka_version` | `7.6.0` | Confluent Kafka version |

**Secrets:**

| Secret | Required | Description |
|--------|----------|-------------|
| `DEPLOY_APP_ID` / `DEPLOY_APP_PRIVATE_KEY` | No | The CI GitHub App: mints a read-only token for private modules and repos |
| `GH_TOKEN` | No | Deprecated PAT, used only when the App is not passed |
| `TEST_SECRETS` | No | Additional secrets as `KEY=VALUE` pairs (one per line), exported as env vars |

### Jobs

The workflow runs these jobs in parallel:

1. **Lint** — Language-specific linting (skipped if `lint_enabled: false`)
2. **Typecheck** — Node only, opt-in (skipped unless `typecheck_enabled: true`)
3. **Test** — Service startup + setup_commands + test execution (skipped if `test_enabled: false`)

### Typecheck

Node only, opt-in with `typecheck_enabled: true`. A separate **Typecheck (node)** job runs `typecheck_command` (default `tsc --noEmit`), so a type error fails the pull request. It runs in parallel with Lint and Test, so it adds no wall time unless it is the slowest job. It installs like Lint, `node_modules_cache` included, so a command that needs generated code (Prisma client, framework route types) works when that code is generated on install or by the command itself (e.g. `next typegen && tsc`).

Callers that don't opt in see one extra **skipped** check, `Typecheck (<language>)`.

### Test sharding

Node only. With `test_shards` above 1, the Test job runs as that many parallel jobs, named `Test (<language>) 1/N` … `N/N`. With the default of 1 nothing changes: one `Test (<language>)` job.

- **Defaults run Vitest.** Each shard runs `vitest run --shard=<i>/<N>` with a blob report in `test_report_path` (`.vitest-reports`), and the merge runs `vitest --merge-reports`, through `npx --no-install` or `pnpm exec` (a repo without Vitest installed fails instead of downloading it). A Vitest repo only sets `test_shards`; add `.vitest-reports/` to its `.gitignore`.
- The sharded default runs `vitest run` directly, **not** the repo's `test` script: flags in that script (`--project`, `--config`) and `pretest` hooks don't apply. If you need them, set `test_command` to your script plus `--shard="$TEST_SHARD_INDEX/$TEST_SHARD_TOTAL" --reporter=default --reporter=blob`.
- **Other runners** set `test_command` (using `TEST_SHARD_INDEX` 1…N and `TEST_SHARD_TOTAL` N), `test_report_path` and `test_merge_command`.
- Each shard uploads its report, even when tests fail.
- A **Test reports (node)** job then installs dependencies, downloads every shard's report and merges them: one summary, with failure annotations shown once. It fails when any shard failed or did not upload a report, so its result is the result of the whole test run.
- `coverage_enabled` can't be combined with `test_shards` above 1: coverage is not merged across shards, so the run fails early with a clear message.
- Shard reports are uploaded as `test-report-<language>-<shard>`. Calling `tests.yml` twice with sharding in the same workflow run makes those names collide; the upload then fails loudly, so reports never get mixed.
- Unsharded callers see one extra **skipped** check, `Test reports (<language>)`.

### node_modules cache

Node only, opt-in with `node_modules_cache: true`. Every Node job (Lint, Typecheck, Test on every shard, Test reports) sets up through the [`setup-node-project`](.github/actions/setup-node-project/action.yml) composite action, which installs through [`setup-node-deps`](.github/actions/setup-node-deps/action.yml) when the cache is on:

- It restores `working_directory/node_modules` from the Actions cache when the key matches exactly. The key covers OS, runner image, CPU architecture, Node major, package manager, working directory, and a hash of the lockfile, `package.json`, `.npmrc` and `pnpm-workspace.yaml` (when present) plus `node_modules_cache_extra_key_files`. There are no partial matches, so a restore is always what a fresh install of the same files would produce.
- On a miss it runs `npm ci` / `pnpm install --frozen-lockfile` and saves the result. Parallel jobs that miss together race to save; the first one wins.
- Add to `node_modules_cache_extra_key_files` anything an install script reads to generate code into `node_modules`, such as `prisma/schema.prisma` for the Prisma client.
- On a hit no install runs, so root `postinstall` / `prepare` output written **outside** `node_modules` is not recreated. One example is a Prisma generator with a custom `output` (Prisma 7's `prisma-client` generator requires one): run that generate step yourself after the install.
- With the cache on, `setup-node`'s own package-manager cache (`~/.npm`, the pnpm store) is turned off: a hit never needs it, and keeping both roughly doubles cache storage per lockfile.
- PR runs can restore caches saved on their own branch, their base branch and the default branch. To make a PR's first run hit, save the cache on the base branch too, e.g. with a small workflow that runs the same action on pushes that change the lockfile.
- Not for workspaces that install nested `node_modules` folders: only the top-level folder is cached.

### Go race build cache

Go only, opt-in with `go_race_cache: true`. `setup-go`'s own cache is written once per `go.sum` and never refreshed, so `-race` and `-cover` packages are recompiled on every run. With this option the Test job carries `GOCACHE` and `GOMODCACHE` itself:

- **Saved by `push`, `schedule` and `workflow_dispatch` runs that pass. `pull_request` runs only restore.** A PR run can read caches from its own branch, its base branch and the default branch, so the cache has to be saved on the branch PRs target. Most callers run `tests.yml` on `pull_request` only. Add a push trigger for the dev branch to the calling workflow, or nothing is ever saved:

  ```yaml
  on:
    pull_request:
      branches: [main, develop]
    push:
      branches: [develop]
  ```

- The key holds the OS, CPU architecture, the resolved Go version (`go env GOVERSION`, so a `check-latest` patch release starts a fresh cache), a hash of `test_command`, `working_directory`, `go_experiment` and `go_race_cache_key`, the `go.sum` hash and the commit. A restore takes the newest cache with the same `go.sum`, then the newest with any `go.sum`.
- Tests run with `-count=1` (appended to `GOFLAGS`), so a restored cache never replays a test result from the branch that saved it.
- `setup-go`'s cache is turned off in the Test job, since it holds a stale second copy of the same build cache. The Lint job keeps it.
- Every save is a new entry, often 1–2 GB, against the repo's 10 GB Actions cache. Old entries are evicted least-recently-used first, and nothing reads them once a newer one exists. Saving on every push to a busy branch can still push out other caches; a nightly `schedule` trigger costs less.

---

## SAST & Security

**`sast.yml`** — Multi-layered security scanning with universal tools and language-specific SAST:

**Universal (all repos):**

| Tool | Category | What it finds |
|------|----------|---------------|
| **Trivy** | SCA (dependencies) | Known CVEs in dependencies, IaC misconfigs, license issues |
| **Gitleaks** | Secret detection | Hardcoded secrets/credentials in git history |

**Language analysis (opt-in per language):**

| Tool | Language | What it finds |
|------|----------|---------------|
| **Gosec** | Go | SQL injection, weak crypto, command injection, hardcoded creds |
| **govulncheck** | Go | Vulnerabilities that are reachable from the repository's compiled call graph |
| **Bandit** | Python | SQL injection, insecure functions (`eval`, `exec`, `pickle`), hardcoded passwords, weak crypto |
| **njsscan** | Node/JS | XSS, prototype pollution, insecure regex, eval injection, command injection |
| *(not needed)* | Rust | Rust's type system + borrow checker + clippy covers most issues |

### Quick Start

```yaml
# Go projects
jobs:
  security:
    uses: NeuralTrust/workflows/.github/workflows/sast.yml@main
    with:
      gosec_enabled: true
      govulncheck_enabled: true
```

`govulncheck` is blocking when enabled. By default it reads the Go toolchain
from `go.mod`, scans `./...`, and installs the pinned scanner version. Consumers
with a container/toolchain version newer than their `go.mod` directive can set
`govulncheck_go_version` explicitly so CI scans with the production toolchain.
Private-module consumers must also set `go_private_modules: true` and pass
`DEPLOY_APP_ID` / `DEPLOY_APP_PRIVATE_KEY`.

```yaml
# Python projects
jobs:
  security:
    uses: NeuralTrust/workflows/.github/workflows/sast.yml@main
    with:
      bandit_enabled: true
      bandit_args: '-r src/ -ll -x tests'
```

```yaml
# Node projects
jobs:
  security:
    uses: NeuralTrust/workflows/.github/workflows/sast.yml@main
    with:
      njsscan_enabled: true
```

### Where findings go (no GitHub Advanced Security)

We don't have GitHub Advanced Security, so the **Security tab / code scanning is unavailable** on private repos. `sast.yml` therefore does **not** push SARIF to the Security tab. Instead:

- **Job log** — the Trivy **table** scan prints findings inline (this is also the blocking gate, via `trivy_exit_code`).
- **Step summary** — a short markdown summary per scanner.
- **Run artifact** — the full SARIF is saved as the `trivy-sast-sarif` artifact (7-day retention), downloadable from the run's *Artifacts* section.

No special permissions are required — `contents: read` is enough:

```yaml
permissions:
  contents: read
jobs:
  security:
    uses: NeuralTrust/workflows/.github/workflows/sast.yml@main
```

> Older callers that still grant `security-events: write` / `actions: read` for the (removed) Security-tab upload are harmless — those scopes are simply unused now and can be dropped.

### Inputs

| Input | Default | Description |
|-------|---------|-------------|
| `trivy_severity` | `CRITICAL,HIGH` | Severity levels to scan |
| `trivy_exit_code` | `1` | Exit code on findings (`1`=fail, `0`=warn) |
| `scan_type` | `fs` | Trivy scan type (`fs`, `config`, `repo`) |
| `gitleaks_enabled` | `false` | Enable informational secret detection across full git history |
| `gosec_enabled` | `false` | Enable Go SAST |
| `gosec_args` | `./...` | Gosec arguments |
| `govulncheck_enabled` | `false` | Enable blocking reachable Go vulnerability scanning |
| `govulncheck_version` | `1.3.0` | `golang.org/x/vuln` scanner version (`latest` is also accepted) |
| `govulncheck_go_version` | *(from `go.mod`)* | Optional explicit Go toolchain version |
| `govulncheck_go_mod_path` | `go.mod` | Module file used by `setup-go` and its dependency cache |
| `govulncheck_working_directory` | `.` | Directory in which the scanner runs |
| `govulncheck_package_pattern` | `./...` | Go package pattern scanned by `govulncheck` |
| `go_private_modules` | `false` | Authenticate Go scanners for `github.com/NeuralTrust/*`; requires `DEPLOY_APP_*` |
| `bandit_enabled` | `false` | Enable Python SAST |
| `bandit_args` | `-r . -ll` | Bandit arguments |
| `njsscan_enabled` | `false` | Enable Node/JS SAST |
| `njsscan_args` | `.` | njsscan target path |

---

## SEO static audit

**`seo-check.yml`** — Fast static scan via `scripts/seo-static-audit.mjs` (metadata, `robots` / sitemap routes, common gaps). See workflow file header for `workflow_call` inputs.

## SEO live URL

**Example static site repo** (e.g. `web-public` `.github/workflows/site.yml`): on PR — **static** `seo-check.yml` plus **bundle** `npm run build:budget` in parallel; on push to `main` — **`seo-live-url.yml`** when repo variable **`BASE_URL`** is set. Copy `site.yml` into other repos and adjust `app_roots` / scripts as needed.

**`seo-live-url.yml`** — `curl` homepage, optional `robots.txt` + sitemap HEAD, then **`seo-live-content-audit.mjs`**: parse sitemap(s), validate `<loc>` URLs (scheme/host vs `base_url`), sample **HEAD/GET** on up to N URLs, check **`robots.txt`** for `Sitemap:` lines, and on homepage + Lighthouse paths audit **H1**, **`<link rel="canonical">`**, and **`application/ld+json`** (valid JSON). Then Lighthouse SEO on **`base_url`**. Inputs: `content_audit_enabled`, `content_audit_max_url_checks`, `content_audit_strict`. Set repository variable **`BASE_URL`**; job skipped when unset.

---

## Docker Build & Deploy

**`docker-build-deploy.yml`** — Builds a single Docker image with **COMMIT_SHA** tags, updates kustomization and config.env, and sends Slack notifications.

```yaml
# .github/workflows/deploy.yml
name: Build & Deploy
on:
  push:
    branches: [develop]

permissions:
  contents: write
  id-token: write

jobs:
  deploy:
    uses: NeuralTrust/workflows/.github/workflows/docker-build-deploy.yml@main
    with:
      image_name: my-service
      gcp_project_id: ${{ vars.DEV_GCP_PROJECT_ID }}
    secrets:
      WIF_PROVIDER: ${{ secrets.DEV_WIF_PROVIDER }}
      WIF_SERVICE_ACCOUNT: ${{ secrets.DEV_WIF_SERVICE_ACCOUNT }}
      DEPLOY_APP_ID: ${{ secrets.DEPLOY_APP_ID }}
      DEPLOY_APP_PRIVATE_KEY: ${{ secrets.DEPLOY_APP_PRIVATE_KEY }}
```

### Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `image_name` | Yes | — | Docker image name in registry |
| `gcp_project_id` | Yes | — | GCP Project ID |
| `registry` | No | `europe-west1-docker.pkg.dev` | Registry host |
| `repository` | No | `nt-docker` | Artifact Registry repo |
| `dockerfile` | No | `Dockerfile` | Dockerfile path (relative to context) |
| `context` | No | `.` | Docker build context |
| `build_target` | No | — | Docker multi-stage target |
| `build_args` | No | — | Non-secret build args (KEY=VALUE, one per line) |
| `tag_prefix` | No | — | Tag prefix (e.g., `gpu-`) |
| `tag_suffix` | No | — | Tag suffix (e.g., `-with-models`) |
| `kustomize_name` | No | `image_name` | Image name in kustomization.yaml |
| `overlay_dev_path` | No | `k8s/overlays/dev` | Dev overlay path |
| `overlay_prod_path` | No | `k8s/overlays/prod` | Prod overlay path |
| `free_disk_space` | No | `false` | Free ~30GB disk before build (needed for large base images like pytorch/cuda) |
| `accept_vulnerability_risk` | No | `false` | Push and deploy despite fixable CRITICAL/HIGH findings, reporting them as warnings |

### What it does

1. Builds the Docker image **without pushing it**, loading it into the local daemon
2. Injects `APP_VERSION=<commit-sha>` as a build arg
3. Scans that image with Trivy (CRITICAL/HIGH, fixable only). **Fixable findings stop the run here** — nothing is pushed and no overlay is updated. `accept_vulnerability_risk: true` downgrades this to a warning
4. Pushes the image with tags `COMMIT_SHA`, `latest`, `cache` — the same builder, so every layer is a cache hit
5. Updates `kustomization.yaml` (image tag) and `config.env` (`APPLICATION_VERSION`)
6. Commits and pushes overlay updates (deploy workflows use `paths-ignore: k8s/**` so this does not retrigger builds)
7. Sends Slack notification

Before any of this, the build stops if a `BUILD_SECRETS` key looks like a
credential (see below).

### Build args vs build secrets

| Secret | Reaches the build as | Use for |
|--------|----------------------|---------|
| `BUILD_SECRETS` | `--build-arg KEY=VALUE` | Values that must stay out of the log but are not credentials, such as a public site key read from a repository secret |
| `DOCKER_SECRETS` | BuildKit secret, `RUN --mount=type=secret,id=KEY` | Tokens, passwords, connection strings |

`BUILD_SECRETS` only masks values in the job log. Inside the build each entry is
an ordinary build arg: BuildKit records it in the history of every stage that
uses it, a `RUN` that writes it to a file (for example `git config ... insteadOf`)
bakes it into that layer, and `cache_mode: max` pushes those builder layers to
the registry cache ref. Anyone who can pull the cache can read it back.

To stop that, the build fails when a `BUILD_SECRETS` key contains `TOKEN`,
`PASSWORD`, `PASSWD`, `SECRET` or `CREDENTIAL`, or has `KEY`, `APIKEY` or `PAT`
as a whole `_`-separated word. `NEXT_PUBLIC_*` keys are allowed, because Next.js
publishes them to the browser anyway. Non-secret values such as a cache-busting
run id belong in `build_args`.

A private Go module fetch, done the safe way. `github_token_build_secret`
mints a read-only App token for the org's repositories and mounts it as the
BuildKit secret of that id; do not also pass that id in `DOCKER_SECRETS`:

```yaml
    with:
      github_token_build_secret: GH_TOKEN
    secrets:
      DEPLOY_APP_ID: ${{ secrets.DEPLOY_APP_ID }}
      DEPLOY_APP_PRIVATE_KEY: ${{ secrets.DEPLOY_APP_PRIVATE_KEY }}
```

```dockerfile
# The token is mounted for this RUN only and never written to a file.
RUN --mount=type=secret,id=GH_TOKEN \
    if [ -s /run/secrets/GH_TOKEN ]; then \
      export GIT_CONFIG_COUNT=1 \
             GIT_CONFIG_KEY_0="url.https://x-access-token:$(cat /run/secrets/GH_TOKEN)@github.com/.insteadOf" \
             GIT_CONFIG_VALUE_0="https://github.com/"; \
    fi && \
    go mod download
```

---

## Multi-Image Build & Deploy

**`multi-image-deploy.yml`** — Matrix-based parallel build of multiple images + kustomization update.

```yaml
jobs:
  deploy:
    uses: NeuralTrust/workflows/.github/workflows/multi-image-deploy.yml@main
    with:
      images: '[{"name":"api","target":"api"},{"name":"worker","target":"worker"}]'
      kustomize_images: '[{"kustomize_name":"api","image_name":"api"}]'
      gcp_project_id: ${{ vars.DEV_GCP_PROJECT_ID }}
    secrets:
      WIF_PROVIDER: ${{ secrets.DEV_WIF_PROVIDER }}
      WIF_SERVICE_ACCOUNT: ${{ secrets.DEV_WIF_SERVICE_ACCOUNT }}
      DEPLOY_APP_ID: ${{ secrets.DEPLOY_APP_ID }}
      DEPLOY_APP_PRIVATE_KEY: ${{ secrets.DEPLOY_APP_PRIVATE_KEY }}
```

### Image Build Config

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `name` | Yes | — | Docker image name |
| `target` | No | — | Build target |
| `context` | No | `.` | Build context |
| `dockerfile` | No | `Dockerfile` | Dockerfile path |
| `build_args` | No | — | Extra build args |
| `tag_prefix` | No | — | Tag prefix |
| `tag_suffix` | No | — | Tag suffix |

### Workflow Inputs

Beyond `images`, `kustomize_images` and `gcp_project_id`, the same inputs as
[Docker Build & Deploy](#docker-build--deploy) apply, including:

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `accept_vulnerability_risk` | No | `false` | Push and deploy every image despite fixable CRITICAL/HIGH findings, reporting them as warnings |

Each image is scanned in its own matrix leg, before that image is pushed. One
blocked image fails its leg and stops the kustomization update for the whole set.

---

## Build & Push Image

**`build-push-image.yml`** — Standalone Docker build + push, for repos that
compose the build with their own scan, release or deployment steps rather than
using [Docker Build & Deploy](#docker-build--deploy).

```yaml
jobs:
  build:
    uses: NeuralTrust/workflows/.github/workflows/build-push-image.yml@main
    with:
      image_name: my-service
      gcp_project_id: ${{ vars.DEV_GCP_PROJECT_ID }}
    secrets:
      WIF_PROVIDER: ${{ secrets.DEV_WIF_PROVIDER }}
      WIF_SERVICE_ACCOUNT: ${{ secrets.DEV_WIF_SERVICE_ACCOUNT }}
```

Build, tagging and caching inputs match [Docker Build & Deploy](#docker-build--deploy).
Two inputs govern scanning:

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `scan_before_push` | No | `false` | Scan the built image and refuse to push on fixable CRITICAL/HIGH findings |
| `accept_vulnerability_risk` | No | `false` | With `scan_before_push`, report findings as warnings and push anyway |

The gate is **off by default** here: callers of this workflow scan at another
point in their pipeline or run warn-only by design. Turn it on unless something
else already scans the image before it is deployed.

Outputs: `image_ref`, `image_tag`, plus `scan_result` and `scan_blocked` when
scanning is enabled.

---

## Multi-Image Release (Legacy)

**`multi-image-release.yml`** — Always rebuilds. Use `multi-image-release-promote.yml` instead.

---

## Python Package Publish

**`python-publish.yml`** — Builds a Python package (wheel + sdist) and publishes it to a GCP Artifact Registry Python repository. Supports both `uv` and `poetry` build tools.

### Quick Start

```yaml
# Using uv (default) — e.g., TrustTest
jobs:
  publish:
    uses: NeuralTrust/workflows/.github/workflows/python-publish.yml@main
    with:
      gcp_project_id: ${{ vars.PROD_GCP_PROJECT_ID }}
    secrets:
      WIF_PROVIDER: ${{ secrets.PROD_WIF_PROVIDER }}
      WIF_SERVICE_ACCOUNT: ${{ secrets.PROD_WIF_SERVICE_ACCOUNT }}
```

```yaml
# Using poetry — e.g., internal-sdk
jobs:
  publish:
    uses: NeuralTrust/workflows/.github/workflows/python-publish.yml@main
    with:
      gcp_project_id: ${{ vars.PROD_GCP_PROJECT_ID }}
      build_tool: poetry
      python_version: '3.10'
    secrets:
      WIF_PROVIDER: ${{ secrets.PROD_WIF_PROVIDER }}
      WIF_SERVICE_ACCOUNT: ${{ secrets.PROD_WIF_SERVICE_ACCOUNT }}
```

### Typical Pipeline

Python library repos follow a slightly different pattern from Docker-based services:

```
┌──────────────┐     ┌──────────────────────────────────────────────────────┐
│ Push develop │────▶│ publish-dev.yml → python-publish (dev_version: true) │
│              │     │ → DEV AR registry as X.Y.(Z+1).dev<run number>       │
└──────────────┘     └──────────────────────────────────────────────────────┘

┌──────────────┐     ┌──────────────────────────────────────────────────────┐
│ PR → main    │────▶│ ci.yml → Lint + SAST/security + metadata validation   │
└──────────────┘     └──────────────────────────────────────────────────────┘

┌──────────────┐     ┌──────────────────────────────────────────┐
│ Push main    │────▶│ auto-release.yml → AI Semver Bump + GitHub│
│              │     │ Release + update pyproject.toml version    │
└──────────────┘     └─────────────────┬────────────────────────┘
                                       │ triggers
                    ┌──────────────────▼──────────────────────────────────┐
                    │ release.yml → python-publish → PROD AR registry     │
                    └────────────────────────────────────────────────────┘
```

### Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `gcp_project_id` | Yes | — | GCP Project ID that owns the Artifact Registry |
| `build_tool` | No | `uv` | Build tool: `uv` or `poetry` |
| `python_version` | No | `3.11` | Python version |
| `ar_location` | No | `europe-west1` | Artifact Registry location |
| `ar_repository` | No | `nt-python` | Artifact Registry Python repository name |
| `working_directory` | No | `.` | Working directory containing `pyproject.toml` |
| `dev_version` | No | `false` | Publish `X.Y.(Z+1).dev<run number>` instead of the `X.Y.Z` in `pyproject.toml`. Set it in `publish-dev.yml`: the registry rejects a version it already holds, so publishing the unchanged release version from every `develop` push fails after the first. Dev builds are pre-releases, so `pip` installs them only with `--pre` or an exact pin |

### Secrets

| Secret | Required | Description |
|--------|----------|-------------|
| `WIF_PROVIDER` | Yes | GCP Workload Identity Federation provider |
| `WIF_SERVICE_ACCOUNT` | Yes | GCP service account email |

---

## Main → develop sync

**`sync-main-to-develop.yml`** — Keeps `develop` from drifting behind `main`.

Releases flow one way, `develop` → `main`. Some commits land on `main` without coming from
`develop`: hotfixes merged straight to `main`, and the release bot's version, changelog and
prod overlay commits. While `develop` lacks them:

- **The next promote PR loses its approvals.** With branch rules that dismiss stale approvals,
  every push to `main` changes the promote PR's merge-base, and GitHub dismisses each
  approval with *"The merge-base changed after approval."* It looks as if contributors no
  longer count as reviewers; the real cause is that `develop` is behind `main`.
- **Releases rebuild instead of promoting.** The released tree differs from the dev image's
  tree in the files only `main` changed (see [Why a promote can become a rebuild](#why-a-promote-can-become-a-rebuild)).

The fix in both cases is to merge `main` back into `develop`. This workflow does the
opening for you.

### What it does

On every push to `main`:

1. Lists the **non-merge** commits on `main` that `develop` lacks. A push that only adds the
   promote merge commit has none, and nothing happens.
2. If an open PR with head `main` and base `develop` already exists, leaves it: its head is
   `main`, so it already shows the new commits.
3. Otherwise opens one, titled `chore: sync main into develop`, listing the missing commits.

It never merges. Merge the sync PR with **Create a merge commit**, never squash — a squash
gives `develop` new SHAs for `main`'s commits and the drift comes back.

`pr-metadata.yml` does not require a Linear issue on a `main` → `develop` PR, and
`ai-review.yml` and `pre-commit.yml` skip it, since its commits were checked on `main`.

**Conflicts.** They cannot be resolved on `main` itself. Cut a branch from `develop`, merge
`origin/main` into it, resolve, open it against `develop` and close the sync PR.
`ai-review.yml` gives a back-merge with conflict resolutions a full review.

### Quick Start

```yaml
# .github/workflows/sync-develop.yml
name: Sync main into develop
on:
  push:
    branches: [main]

permissions:
  contents: read
  pull-requests: write

concurrency:
  group: sync-main-into-develop
  cancel-in-progress: false

jobs:
  sync:
    uses: NeuralTrust/workflows/.github/workflows/sync-main-to-develop.yml@main
    secrets:
      DEPLOY_APP_ID: ${{ secrets.DEPLOY_APP_ID }}
      DEPLOY_APP_PRIVATE_KEY: ${{ secrets.DEPLOY_APP_PRIVATE_KEY }}
```

### Inputs

| Input | Default | Description |
|-------|---------|-------------|
| `source_branch` | `main` | Branch that receives hotfixes and release-bot commits |
| `target_branch` | `develop` | Development branch to keep in sync. A repo without it is skipped |
| `pr_title` | `chore: sync main into develop` | Title of the sync PR (must pass `pr-metadata.yml`) |

### Secrets

| Secret | Required | Description |
|--------|----------|-------------|
| `DEPLOY_APP_ID` | Yes | Id of the GitHub App that opens the sync PR. The App needs **Pull requests: write** and **Contents: read** on the repo. A PR opened with the default `GITHUB_TOKEN` does not trigger the repo's `pull_request` workflows, so required checks would never report on it; there is no PAT or `GITHUB_TOKEN` fallback |
| `DEPLOY_APP_PRIVATE_KEY` | Yes | Private key for `DEPLOY_APP_ID`. The workflow mints a token scoped to the calling repo with only those two permissions |

---

## Smoke Test

**`smoke-test.yml`** — Post-deploy verification for FluxCD/GitOps, where a deploy lands asynchronously. Four modes:

| Mode | Checks | Needs |
|------|--------|-------|
| `http` (default) | Polls a health endpoint until it reports `expected_version` | A runner that can reach the URL |
| `gitops` | Flux Kustomization Ready on `expected_revision`, then `rollout status` of every Deployment/StatefulSet in the namespace | WIF secrets and a runner that can reach the GKE control plane |
| `both` | `gitops`, then `http` | Both of the above |
| `commit-status` | The commit status Flux's notification-controller posts on the applied commit | `statuses: read` only; no cluster access, works from hosted runners against private clusters |

`commit-status` needs, on the cluster side, a notification-controller `Provider` of type `github` and an `Alert` with `eventSeverity: info` on the Kustomization. Flux names the status context `kustomization/<name>/<hash>`; the default `status_context_prefix` matches it.

### Outcomes

| Result | What happened | Slack | Exit code |
|--------|---------------|-------|-----------|
| **SUCCESS** | New version / revision verified within timeout | None (or green) | 0 |
| **WARNING** | `http`: service healthy but old version still running. `commit-status`: no status on the commit (a newer commit was applied first, or the Alert is missing) | Orange alert | 0 |
| **PROBLEM** | Service not responding, Flux not Ready on the revision, a rollout failed, or Flux reported `failure` | Red alert | 1 |

### Quick Start

```yaml
# HTTP probe after dev deploy
jobs:
  deploy:
    uses: NeuralTrust/workflows/.github/workflows/docker-build-deploy.yml@main
    with:
      image_name: my-service
      gcp_project_id: ${{ vars.DEV_GCP_PROJECT_ID }}
    secrets:
      WIF_PROVIDER: ${{ secrets.DEV_WIF_PROVIDER }}
      WIF_SERVICE_ACCOUNT: ${{ secrets.DEV_WIF_SERVICE_ACCOUNT }}
      DEPLOY_APP_ID: ${{ secrets.DEPLOY_APP_ID }}
      DEPLOY_APP_PRIVATE_KEY: ${{ secrets.DEPLOY_APP_PRIVATE_KEY }}

  smoke-test:
    needs: deploy
    uses: NeuralTrust/workflows/.github/workflows/smoke-test.yml@main
    with:
      health_url: https://api.dev.example.com/health
      expected_version: ${{ github.sha }}
      environment: dev
    secrets:
      SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

```yaml
# Worker on a private cluster: wait for the Flux commit status on the overlay commit
  smoke-test:
    needs: deploy
    if: needs.deploy.outputs.overlay_commit_sha != ''
    uses: NeuralTrust/workflows/.github/workflows/smoke-test.yml@main
    permissions:
      contents: read
      statuses: read
    with:
      mode: commit-status
      status_sha: ${{ needs.deploy.outputs.overlay_commit_sha }}
      flux_kustomization: my-service
      environment: dev
    secrets:
      SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

`docker-build-deploy.yml` exposes `overlay_commit_sha`: the overlay commit it pushed (empty when nothing was pushed). Pass it as `status_sha`, or as `expected_revision` in `gitops` mode.

### Inputs

| Input | Modes | Default | Description |
|-------|-------|---------|-------------|
| `mode` | all | `http` | `http`, `gitops`, `both` or `commit-status` |
| `health_url` | http, both | — | URL to poll (must return 200 with version in body). Required in those modes |
| `expected_version` | http, both | — | Version string to grep for (commit SHA or release tag). Required in those modes |
| `runner` | http, gitops, both | `ubuntu-latest` | Runner label for jobs that reach the service or cluster |
| `timeout_minutes` | http, both | `10` | Max minutes to wait for the HTTP probe |
| `poll_interval` | all | `30` | Seconds between polls |
| `initial_delay` | all | `30` | Seconds to wait before the first poll |
| `environment` | all | `dev` | Environment name for notifications |
| `service_name` | all | repo name | Service name for notifications |
| `flux_kustomization` | gitops, both, commit-status | — | Flux Kustomization name. Required for gitops/both; for commit-status it builds the default context prefix |
| `flux_namespace` | gitops, both | `flux-system` | Namespace of the Kustomization object |
| `workload_namespace` | gitops, both | `flux_kustomization` | Namespace whose rollouts are checked; `-` skips the rollout check |
| `gke_cluster`, `gke_location`, `gcp_project_id` | gitops, both | — | Cluster to read. Required in those modes |
| `flux_timeout_minutes` | gitops, both, commit-status | `10` | Max minutes to wait for Flux |
| `expected_revision` | gitops, both | — | Commit SHA (7+ hex) the Kustomization must have applied before Ready=True counts. Without it, the previous revision's Ready=True passes |
| `status_sha` | commit-status | — | Commit to read statuses from. Required in that mode |
| `status_context_prefix` | commit-status | `kustomization/<flux_kustomization>/` | Status context prefix to match |
| `status_repository` | commit-status | calling repo | `owner/repo` holding `status_sha` |

Secrets: `SLACK_WEBHOOK_URL` (optional, all modes); `WIF_PROVIDER` and `WIF_SERVICE_ACCOUNT` (gitops, both).

### How the HTTP probe works

1. Waits `initial_delay` seconds (gives FluxCD time to detect the kustomization change)
2. Polls `health_url` every `poll_interval` seconds
3. If response contains `expected_version` → **SUCCESS**
4. After `timeout_minutes`, checks one final time:
   - Service responds but version doesn't match → **WARNING**
   - Service doesn't respond → **PROBLEM**
5. Sends Slack notification for WARNING and PROBLEM outcomes

---

## E2E Playwright

**`e2e-playwright.yml`** — Runs Playwright tests from the shared `e2e-tests` Docker image against a deployed service, publishes results to Allure, and uploads HTML/Allure artifacts.

### Quick Start

```yaml
# After dev deploy
jobs:
  deploy:
    uses: NeuralTrust/workflows/.github/workflows/docker-build-deploy.yml@main
    # ...

  e2e:
    needs: deploy
    uses: NeuralTrust/workflows/.github/workflows/e2e-playwright.yml@main
    with:
      service: app
      base_url: https://app.dev.neuraltrust.ai
      expected_version: ${{ github.sha }}
      e2e_tests_channel: prod
      image_tag: latest
    # Cloudflare Zero Trust team name: the org or repo variable CLOUDFLARE_WARP_TEAM.
    secrets:
      CLOUDFLARE_WARP_CLIENT_ID: ${{ secrets.CLOUDFLARE_WARP_CLIENT_ID }}
      CLOUDFLARE_WARP_CLIENT_SECRET: ${{ secrets.CLOUDFLARE_WARP_CLIENT_SECRET }}
      ALLURE_USER: ${{ secrets.ALLURE_USER }}
      ALLURE_PASS: ${{ secrets.ALLURE_PASS }}
      DEV_WIF_PROVIDER: ${{ secrets.DEV_WIF_PROVIDER }}
      DEV_WIF_SERVICE_ACCOUNT: ${{ secrets.DEV_WIF_SERVICE_ACCOUNT }}
      E2E_SECRETS_JSON: ${{ secrets.E2E_APP_SECRETS_JSON }}
```

**Stable vs experimental tests:** `base_url` (dev or prod app) is independent of the test image. By default callers use `e2e_tests_channel: prod` and pull `latest` from the **prod** Artifact Registry (built from `e2e-tests` `main`). Set `e2e_tests_channel: develop` (repo var `E2E_TESTS_CHANNEL` in `app`) to validate in-flight test changes from the **dev** registry (built from `e2e-tests` `develop`).

```yaml
# app — opt into experimental tests while still hitting dev URL
with:
  base_url: https://app.dev.neuraltrust.ai
  e2e_tests_channel: develop   # or vars.E2E_TESTS_CHANNEL=develop
  image_tag: latest
```

### Runners

| Runner | Use case |
|--------|----------|
| `ubuntu-latest` (default) | Public and private URLs — connects Cloudflare WARP before tests |
| `arc-runner-medium` | In-cluster URLs (k8s service DNS) — WARP skipped automatically |

### Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `service` | Yes | — | Playwright service name; used for job naming and artifacts |
| `base_url` | Yes | — | Base URL of the service under test |
| `expected_version` | No | — | Commit SHA expected in health endpoint (empty = skip version gate) |
| `health_path` | No | `/api/health` | Health check path for version polling |
| `e2e_tests_channel` | No | `prod` | `prod` = stable tests (prod registry) · `develop` = experimental tests (dev registry) |
| `image_tag` | No | `latest` | `e2e-tests` image tag in Artifact Registry |
| `runner` | No | `ubuntu-latest` | GitHub Actions runner label |
| `twingate_enabled` | No | `true` | Connect Cloudflare WARP before tests (ignored on ARC runners). The input keeps its old name |
| `grep` | No | — | Playwright `--grep` filter (empty = service default) |
| `allure_project` | No | `service` | Allure `project_id` |
| `e2e_run_enabled` | No | `true` | Run tests (`false` = list only) |
| `version_wait_minutes` | No | `20` | Health gate timeout in minutes |
| `dev_gcp_project_id` | No | `vars.DEV_GCP_PROJECT_ID` | Dev GCP project ID for the `develop` e2e-tests image channel (last resort: parsed from the dev service account email) |
| `prod_gcp_project_id` | No | `vars.PROD_GCP_PROJECT_ID` | Prod GCP project ID for the `prod` e2e-tests image channel |
| `allure_public_url` | No | `https://allure.internal.neuraltrust.ai` | Public Allure URL shown in summaries and used by public runners |
| `allure_internal_url` | No | `http://allure-api.allure.svc.cluster.local:5050` | Internal Allure URL used by ARC runners |
| `e2e_vars_json` | No | `{}` | JSON map of non-secret `E2E_*` variables (login paths, team selectors, workspace names, etc.) |

### Secrets

| Secret | Required | Description |
|--------|----------|-------------|
| `ALLURE_USER` | Yes | Allure server credentials |
| `ALLURE_PASS` | Yes | Allure server credentials |
| `DEV_WIF_PROVIDER` | Yes (or `WIF_PROVIDER`) | GCP WIF used to pull the e2e-tests image for **both** channels (the dev SA reads prod `nt-docker`) |
| `DEV_WIF_SERVICE_ACCOUNT` | Yes (or `WIF_SERVICE_ACCOUNT`) | Dev GCP service account email |
| `PROD_WIF_PROVIDER` / `PROD_WIF_SERVICE_ACCOUNT` | No | Deprecated and ignored. The prod release SA is only mintable from allowlisted repos on `main` / `v*` tags, and E2E runs on any ref |
| `WIF_PROVIDER` / `WIF_SERVICE_ACCOUNT` | No | Deprecated fallback when channel-specific WIF is omitted |
| `CLOUDFLARE_WARP_CLIENT_ID` / `CLOUDFLARE_WARP_CLIENT_SECRET` | No | Service token for headless Cloudflare WARP (public runners). The team name comes from the variable `CLOUDFLARE_WARP_TEAM`. Without them, private URLs do not resolve |
| `E2E_SECRETS_JSON` | No | JSON map of `E2E_*` env vars (overrides individual secrets) |
| `E2E_USER`, `E2E_PASSWORD`, etc. | No | Individual E2E credentials when not using `E2E_SECRETS_JSON` |

Pass non-secret service-specific E2E settings via `e2e_vars_json`; pass credentials through `E2E_SECRETS_JSON` or the individual E2E secrets.

---

## Docker Image Scanning

Container images are scanned with **Trivy** via [`image-scan.yml`](#image-scan-reusable-workflow). Deploy and release workflows call it automatically; you can also invoke it standalone.

### Scan modes

| Pipeline stage | Mode | Blocks? | What is scanned |
|----------------|------|---------|-----------------|
| **Dev deploy** (`docker-build-deploy.yml`, `multi-image-deploy.yml`) | Block, **before the push** | Yes | The locally built image, still in the runner's daemon |
| **Prod release** (`release-promote.yml`, `multi-image-release-promote.yml`) | Block (`exit_code: 1`) | Yes | Dev source (promote) or rebuilt prod image (hotfix) |

Every mode scans for **CRITICAL,HIGH** severity and counts only **fixable** CVEs (`ignore_unfixed: true`).

The dev deploy gate runs inside the `docker-build-push` composite action rather than
as a separate job, because a scan can only prevent a push if it happens before it.
The image is built once with `load: true`, scanned in the daemon, and pushed only on
a pass; the push step reuses the same builder, so it is a cache hit rather than a
second build. Set `accept_vulnerability_risk: true` on the calling workflow to push
anyway — a visible, reviewable override, unlike a silent `.trivyignore` entry.

### Image Scan (reusable workflow)

**`image-scan.yml`** — Pulls an image from Artifact Registry, scans OS packages and application dependencies, prints findings to the job log, and saves the SARIF as a downloadable run artifact.

Findings are **always printed as a table in the job log** and the blocking gate lives there (`exit_code`), so a blocked promote always shows *which* CVEs caused it. The SARIF report is saved as the `trivy-image-sarif` run artifact (7-day retention) — there's no Security-tab upload (we don't have GitHub Advanced Security). Only `contents: read` + `id-token: write` (to pull the image) are needed.

```yaml
jobs:
  scan:
    uses: NeuralTrust/workflows/.github/workflows/image-scan.yml@main
    permissions:
      contents: read
      id-token: write          # GCP WIF auth to pull the image
    with:
      image_ref: europe-west1-docker.pkg.dev/my-proj/nt-docker/my-svc:abc123
      exit_code: '1'           # '0' = warn, '1' = block
    secrets:
      WIF_PROVIDER: ${{ secrets.DEV_WIF_PROVIDER }}
      WIF_SERVICE_ACCOUNT: ${{ secrets.DEV_WIF_SERVICE_ACCOUNT }}
```

### Inputs

| Input | Default | Description |
|-------|---------|-------------|
| `image_ref` | — | Full image reference including registry, project, repo, and tag |
| `severity` | `CRITICAL,HIGH` | Severity levels to scan |
| `exit_code` | `0` | `0` = warn (never blocks), `1` = block on findings |
| `ignore_unfixed` | `true` | Only count vulnerabilities with a fix available |
| `scanners` | `vuln` | Trivy scanners (`vuln` only by default; avoids secret false positives in dependency test fixtures) |
| `trivyignore_path` | *(auto)* | Path to `.trivyignore`; auto-detected from repo root if present |
| `upload_sarif` | `true` | Save the SARIF report as a downloadable run artifact (`trivy-image-sarif`). Name kept for backward compatibility — no longer a Security-tab upload |
| `block_vulnerability_findings` | `false` | Block on findings regardless of `exit_code`. Equivalent to `exit_code: '1'`, expressed as intent |
| `accept_vulnerability_risk` | `false` | Report findings as warnings and pass, overriding both of the above |
| `pr_comment` | `true` | Post the findings table as a PR comment when running on a pull request |
| `runner` | `ubuntu-latest` | Runner label for the scan job |
| `registry` | `europe-west1-docker.pkg.dev` | Registry host for docker login |

### Suppressing false positives

Image scans use `scanners: vuln` by default so prod gates block only on fixable CVEs, not Trivy secret hits in third-party packages (e.g. masked tokens in `trusttest` dataset YAML). Repository secret detection stays in `sast.yml` / Gitleaks.

Add a `.trivyignore` file at the repo root (same convention as `sast.yml`) to suppress accepted CVE findings. Both deploy and release scans auto-detect it.

---

## Slack Notifications

Deploy and release workflows send Slack notifications on success or failure.

**Auto-release** (`ai-release-bump.yml`) posts only on failure, with the reason the GitHub Release was not created (image-scan gate — naming the scanned digest — image lookup error, publish error, or bump failure).

**Deploy notifications** (`docker-build-deploy.yml`, `multi-image-deploy.yml`) report:
- "Deployed" — built, scanned clean, pushed, overlay updated
- "Deployed" in amber with *Reason: accepted vulnerability risk* — pushed with fixable CRITICAL/HIGH findings under `accept_vulnerability_risk`
- "Blocked by image scan" — fixable CRITICAL/HIGH found; **image not pushed, overlay not updated**
- "Failed" — anything else

**Smart release notifications** include the strategy used:
- "promoted from dev" (for develop→main releases)
- "rebuilt (hotfix)" (for direct pushes)
- "Blocked by image scan" (fixable CRITICAL/HIGH CVEs found — see the job log / `trivy-image-sarif` artifact)

To enable:

1. Create a [Slack Incoming Webhook](https://api.slack.com/messaging/webhooks)
2. Add it as an **organization secret**: `SLACK_WEBHOOK_URL`
3. Callers using `secrets: inherit` get notifications automatically

If the secret is not set, the notification step is silently skipped.

---

## Dependabot

All repos include a `dependabot.yml` that creates automated PRs for dependency updates:

| Ecosystem | Schedule | Behavior |
|-----------|----------|----------|
| `github-actions` | Weekly (Monday) | Updates action versions |
| `docker` | Weekly (Monday) | Updates base image versions |
| `gomod` / `pip` / `npm` | Weekly (Monday) | Groups minor+patch updates, ignores major |

PRs target the `develop` branch only. Since all changes must be tested before promotion to `main`, dependency updates follow the same flow: merged into `develop` → tested → promoted via PR to `main`. Dependabot PRs trigger the standard CI pipeline (tests + SAST/security + metadata validation), so safe updates follow the same review path as other changes.

**Security updates are different.** GitHub Dependabot security PRs always open against the repository default branch (`main` in this org). There is no organization-level setting and no `dependabot.yml` key that can change that.

[`dependabot-retarget.yml`](.github/workflows/dependabot-retarget.yml) is the org-wide workaround: twice a day at 00:00 and 12:00 UTC (and `workflow_dispatch`) it searches NeuralTrust for open Dependabot PRs against `main` and moves them onto `develop` when that branch exists. Repos without `develop` stay on `main`. Dependabot rebase can reset the base back to `main`, which is why the job is scheduled rather than one-shot.

Every service still needs a per-repo `.github/dependabot.yml` with `target-branch: develop` so *version* updates (weekly bumps) open against `develop` rather than `main`.

### Private Go modules

Most Go services import private modules from this organization. They
are not on the public Go proxy, so an unauthenticated Dependabot cannot resolve
the module graph — and when resolution fails the **whole `gomod` job fails and
opens no PRs at all**, security fixes included, while `docker` and
`github-actions` updates keep flowing. The repo looks healthy and is not:
`gh api repos/NeuralTrust/<repo>/dependabot/alerts?state=open` shows the alerts
piling up with no PR behind them.

Access is granted **once, at the organization level**, with a Dependabot private
registry of type `git_source` for `https://github.com` authenticated with a
read-only token. It cannot be the CI GitHub App: Dependabot stores a static
credential, and App tokens expire after an hour. Every repo with
access uses it automatically — no `registries:` block in any `dependabot.yml`,
so a service that adopts a private module later is covered without a config
change.

[`scripts/setup-dependabot-private-registry.sh`](scripts/setup-dependabot-private-registry.sh)
creates or updates it idempotently (`--dry-run` to preview). It refuses a token
that cannot read the private module repos, and looks the registry up by type and
URL rather than a stored name. Check what exists with
`gh api /orgs/NeuralTrust/private-registries`.

Two things this does **not** cover, because they are per-repo:

- `dependabot.yml` is read from the **default branch** (`main`). A file that
  exists only on `develop` is inert.
- A repo with no `dependabot.yml` at all gets security PRs only, never the
  weekly version bumps.

---

## Repository Self-Protection ("CI of CIs")

Because every repo in the org consumes these reusable workflows and composite
actions, a mistake here breaks pipelines org-wide. This repo therefore guards
its own Actions surface:

| Feature | File | What it does |
|---------|------|--------------|
| **Dependabot** | [`.github/dependabot.yml`](.github/dependabot.yml) | Weekly `github-actions` updates across `.github/workflows/**` and `.github/actions/**`. Minor/patch grouped into one PR, with a 7-day cooldown so a yanked or compromised release has time to be pulled. |
| **Workflows CI** | [`.github/workflows/workflows-ci.yml`](.github/workflows/workflows-ci.yml) | Runs on any change to `.github/**` or the hygiene scripts. All three jobs are **blocking**: **actionlint** (syntax/shell), **hygiene** (reusable-workflow rules), **zizmor** (Actions security, ratcheted against a baseline). |
| **OpenSSF Scorecard** | [`.github/workflows/scorecard.yml`](.github/workflows/scorecard.yml) | Scheduled supply-chain posture check (branch protection, token scopes, pinned deps, dangerous patterns); SARIF saved as a run artifact. |
| **CODEOWNERS** | [`.github/CODEOWNERS`](.github/CODEOWNERS) | Requires owner review for changes under `.github/` when branch protection enforces it. |
| **zizmor policy** | [`.github/zizmor.yml`](.github/zizmor.yml) | Accepts release-tag (`ref-pin`) pins so intentional `@vN` pins maintained by Dependabot are not flagged as `unpinned-uses`. |
| **zizmor baseline** | [`.github/zizmor-baseline.json`](.github/zizmor-baseline.json) | Per-file accepted finding counts enforced by [`scripts/zizmor-ratchet.py`](scripts/zizmor-ratchet.py). |
| **Hygiene checks** | [`scripts/workflow-hygiene.py`](scripts/workflow-hygiene.py) | Reusable-workflow rules that actionlint and zizmor can't express. |

### Reusable-workflow hygiene (blocking)

`scripts/workflow-hygiene.py` enforces two rules on every workflow that exposes
`workflow_call`. Run it locally before pushing:

```bash
python3 scripts/workflow-hygiene.py
```

| Rule | Why |
|---|---|
| No `uses: ./.github/actions/...` | A reusable workflow runs in the **caller's** checkout, so a local path resolves against the consumer repo, not this one. Composite actions must use `NeuralTrust/workflows/.github/actions/<name>@main`. This is the exact bug that broke consumer deploys. |
| Must declare workflow-level `concurrency:` | Without one, a caller invoking the same reusable workflow twice in a run has no way to scope queueing, and superseded runs keep burning runner minutes. |

Self-triggered workflows in this repo (e.g. `workflows-ci.yml`, `scorecard.yml`)
are **not** covered by the concurrency rule — they aren't consumed by other repos
and set their own concurrency directly.

### zizmor posture (blocking, ratcheted)

zizmor is a **blocking** gate, but is ratcheted rather than all-or-nothing. The
repo carries a backlog of `template-injection` findings where `${{ inputs.* }}`
is interpolated directly into `run:` blocks. Those counts are pinned per file in
`.github/zizmor-baseline.json`; a PR fails when any file goes **above** its
baseline. New findings block, fixes are always allowed.

Disabling the audit outright was rejected: it would hide genuinely new findings.
A blanket `--fix` was also rejected, since it rewrites expansions inside quoted
heredocs where shell expansion never happens.

```bash
# reproduce the gate locally
uvx zizmor@1.25.2 --config .github/zizmor.yml --no-exit-codes --format json . > zizmor.json
python3 scripts/zizmor-ratchet.py zizmor.json

# after fixing findings, lower the baseline so the fix can't regress
python3 scripts/zizmor-ratchet.py zizmor.json --update
```

To work the backlog down, move the interpolation into an `env:` block and use
shell expansion (`${VAR}`, not `${{ env.VAR }}`), then re-run with `--update`.

**To enable the gates fully** (recommended), turn on branch protection for
`main` with: require PR review, require "Workflows CI" status check, and require
review from Code Owners.

---

## Setup Guide

### Automated Setup

Run the setup script to configure all GCP and GitHub infrastructure in one go:

```bash
cd workflows
chmod +x setup-pipeline.sh
./setup-pipeline.sh
```

The script handles:
1. Checking that the GCP Workload Identity Federation (WIF) pools, providers and CI service accounts exist. It does **not** create or bind them: WIF is managed in Terraform in the private `cloud-infrastructure` repo (`gcp-ci-identity/`), which limits the prod SA to allowlisted repos on `main` / `v*` tags
2. Artifact Registry writer for the CI service accounts
3. Cross-project read access (prod SA → dev registry) for the image promote strategy
4. GitHub org-level variables (`DEV_GCP_PROJECT_ID`, `PROD_GCP_PROJECT_ID`)
5. GitHub org-level secrets (WIF providers, service accounts, tokens)

Prerequisites: `gcloud`, `gh`, and `jq` must be installed and authenticated.

### Required Secrets & Variables

**Organization-level variables (not sensitive):**

| Name | Description |
|------|-------------|
| `DEV_GCP_PROJECT_ID` | Dev GCP project ID (source registry for promote, target for dev deploys) |
| `PROD_GCP_PROJECT_ID` | Prod GCP project ID (target for releases) |

**Organization-level secrets:**

| Name | What it is | Why it's needed |
|------|-----------|-----------------|
| `DEV_WIF_PROVIDER` | GCP WIF provider path (dev project) | Authenticates dev deployments to GCP. Format: `projects/<NUMBER>/locations/global/workloadIdentityPools/<POOL>/providers/<PROVIDER>` |
| `DEV_WIF_SERVICE_ACCOUNT` | GCP SA email (dev project) | Identity for dev deployments. Format: `<SA_NAME>@<PROJECT_ID>.iam.gserviceaccount.com` |
| `PROD_WIF_PROVIDER` | GCP WIF provider path (prod project) | Authenticates prod releases to GCP. Same format as above |
| `PROD_WIF_SERVICE_ACCOUNT` | GCP SA email (prod project) | Identity for prod releases. Same format as above |
| `DEPLOY_APP_ID` / `DEPLOY_APP_PRIVATE_KEY` | The CI GitHub App `neuraltrust-deploy` | Creates releases and tags, pushes overlay and version commits, opens sync PRs, and reads private modules. Each job mints its own short-lived token, scoped to the repositories and permissions it needs. See [GitHub tokens](#github-tokens) |
| `GH_TOKEN` | **Deprecated** PAT | Fallback while callers migrate to the App (AUT-1547); removed after that |
| `OPENAI_API_KEY` | OpenAI API key | Powers AI semver bump |
| `SLACK_WEBHOOK_URL` | Slack Incoming Webhook URL *(optional)* | Deploy/release/smoke-test notifications. Can be overridden per-repo with a repo-level secret for different Slack channels |

> **Note:** Callers explicitly reference the correct org secret by name — `deploy.yml` uses `DEV_*` secrets, `release.yml` uses `PROD_*` secrets. The reusable workflows accept generic `WIF_PROVIDER` / `WIF_SERVICE_ACCOUNT` inputs and are unchanged.

**Per-repo secrets (only where needed):**

| Secret | Description |
|--------|-------------|
| `HUGGINGFACE_TOKEN` | HuggingFace model downloads (repos that use HF models) |
| `GOOGLE_API_KEY` | Google API access for tests (repos that need it) |
| `SLACK_WEBHOOK_URL` | Overrides the org-level webhook for per-repo Slack channels |

**IAM requirements (for promote strategy):**

The prod WIF service account needs **read** access to the dev Artifact Registry:

```bash
gcloud artifacts repositories add-iam-policy-binding nt-docker \
  --project=<DEV_GCP_PROJECT_ID> \
  --location=europe-west1 \
  --member="serviceAccount:<PROD_WIF_SA_EMAIL>" \
  --role="roles/artifactregistry.reader"
```

> Run `./setup-pipeline.sh` from the workflows repo to automate the full WIF + secrets setup.

### GitHub tokens

Every job that touches GitHub beyond its own repository mints its own token
from the CI GitHub App `neuraltrust-deploy` with the
[`ci-token`](.github/actions/ci-token/action.yml) action. The token lives one
hour and is scoped to the repositories and permissions that job needs:

| Job | Repositories | Permissions |
|-----|--------------|-------------|
| Overlay push (deploy, release) | this repo | `contents: write` |
| Version bump, tag and release (`ai-release-bump.yml`) | this repo | `contents: write` |
| Promote-candidate lookup (`ai-release-bump.yml`) | this repo | `contents: read`, `pull-requests: read` |
| Private modules (`tests.yml`, `sast.yml`, `pre-commit.yml`, `github_token_build_secret`) | all | `contents: read` |
| Main → develop sync PR | this repo | `contents: read`, `pull-requests: write` |
| Dependabot retarget | all | `pull-requests: write` |

`GITHUB_TOKEN` is not enough for these jobs. A push, tag or release made with
it does not trigger other workflows, so `release.yml` would never run, and it
cannot read the other private repositories.

The org rulesets on `main` and on `v*` tags exempt the App, so it can push to
`main` and create release tags. The App holds repository permissions only
(Contents: write, Pull requests: write, Metadata: read), never an
organization permission.

`GH_TOKEN`, the PAT these workflows used before, is still accepted as a
fallback, and every use logs a `GitHub token fallback` warning. It is removed
once every caller passes `DEPLOY_APP_ID` / `DEPLOY_APP_PRIVATE_KEY` (AUT-1547).

### Workflow Behavior Summary

| Trigger | Docker Tags | Image Scan | Kustomization | config.env | Environment |
|---------|-------------|------------|---------------|------------|-------------|
| Push `develop` | `COMMIT_SHA`, `latest`, `cache` | Warn (non-blocking) | `k8s/overlays/dev` | `APPLICATION_VERSION=<sha>` | Dev |
| PR to `main` | — (no build) | — | — | — | — (CI only) |
| Push `main` | — (no build) | — | — | — | — (creates release) |
| GitHub Release (promote) | `v1.2.3`, `SHA`, `latest`, `cache` | Block (dev source) | `k8s/overlays/prod` (+ `prod-us` when present) | `APPLICATION_VERSION=v1.2.3` | Prod / US |
| GitHub Release (rebuild) | `v1.2.3`, `SHA`, `latest`, `cache` | Block (prod image) | `k8s/overlays/prod` (+ `prod-us` when present) | `APPLICATION_VERSION=v1.2.3` | Prod / US |

---

## Composite Actions

| Action | Description |
|--------|-------------|
| [`docker-build-push`](.github/actions/docker-build-push/action.yml) | Build and push a Docker image (buildx) with shared tag/cache/secrets handling. Shared by all build/release workflows. |
| [`kustomize-set-images`](.github/actions/kustomize-set-images/action.yml) | Update image names/tags in `kustomization.yaml` via `kustomize edit set image` (pinned binary) instead of fragile `sed`. |
| [`update-release-overlays`](.github/actions/update-release-overlays/action.yml) | Release helper: set image tags + `APPLICATION_VERSION` on `k8s/overlays/prod` and, when present, `k8s/overlays/prod-us` in one pass. |
| [`ci-token`](.github/actions/ci-token/action.yml) | Mint a short-lived CI GitHub App token, scoped to the repositories and permissions a job needs, with the deprecated `GH_TOKEN` as a warned fallback. See [GitHub tokens](#github-tokens). |
| [`git-commit-push`](.github/actions/git-commit-push/action.yml) | Commit selected paths and push with `pull --rebase` + retry to avoid overlay-update races. Outputs the pushed commit SHA. |
| [`free-disk-space`](.github/actions/free-disk-space/action.yml) | Free runner disk space for large Docker builds and move Docker storage to the runner's /mnt disk. |
| [`setup-crane`](.github/actions/setup-crane/action.yml) | Install a pinned `crane` binary for image promotion (`crane copy`). |
| [`setup-kreuzberg`](.github/actions/setup-kreuzberg/action.yml) | Install Kreuzberg FFI + Tesseract OCR for Go CGO builds. Used by `tests.yml` when `kreuzberg_enabled: true`. |
