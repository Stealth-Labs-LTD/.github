<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/Stealth-Labs-LTD/.github/raw/main/profile/assets/repo-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/Stealth-Labs-LTD/.github/raw/main/profile/assets/repo-light.png">
  <img alt="Stealth Labs. Shared CI/CD and org defaults." src="https://github.com/Stealth-Labs-LTD/.github/raw/main/profile/assets/repo-light.png" width="100%">
</picture>

# Stealth Labs — Shared GitHub Config

Org-wide defaults and reusable workflows for all Stealth Labs repositories.

## What's here

| Path | Purpose |
|------|---------|
| `pull_request_template.md` | Org-wide default PR template (repos inherit this automatically) |
| `.github/workflows/` | Reusable workflows called by individual repos |
| `workflow-templates/` | Starter workflows shown in the GitHub UI (Actions > New workflow) |
| `docs/` | How the shared workflows behave: [security baseline](docs/security-baseline.md) |
| `profile/` | The public org page at github.com/Stealth-Labs-LTD. Banners are rendered by `profile/assets/src/render.sh`. The members-only page lives in `.github-private` |

## Required on every pull request: security-baseline.yml

`.github/workflows/security-baseline.yml` is the security check every pull request has to pass. Org rulesets in both orgs run it automatically on pull requests to the default branch, so repos don't add it, and nobody can switch it off or bypass it, admins included.

It asks one question: **did this pull request make anything worse?** It fails only on problems the pull request **adds**. Problems already on the base branch are shown as warnings and don't block.

| Check | Tool | Fails when the pull request adds |
|-------|------|----------------------------------|
| `secrets` | TruffleHog | a live (or unverifiable) secret in its commits |
| `code` | Semgrep, default rules | a high-severity finding |
| `dependencies` | OSV-Scanner | a dependency with a known vulnerability |
| `workflows` | zizmor | a high-severity issue in a workflow or action file it adds or changes |
| `infrastructure` | Trivy | a high or critical misconfiguration in Terraform, Dockerfiles, Kubernetes, Helm, CloudFormation or ARM (not Bicep) |

**[docs/security-baseline.md](docs/security-baseline.md)** has the detail:

- where it blocks and where it only reports;
- what you'll see on a pull request;
- how to suppress a false positive;
- what to do about "Expected — Waiting for workflow to run";
- how changes go live: from `main`, so test them from a branch first.

## Required on customer repos: repo-properties.yml

`.github/workflows/repo-properties.yml` checks that a repo has the custom properties its tier asks for. The `customer-project` org ruleset runs it on pull requests to a customer repo's default branch. It has one check for now:

| Check | Fails when |
|-------|------------|
| `project` | a customer repo has no `project` custom property |

`project` names the repo's project. Use the Linear project's slug, as the end of the project's URL (`my-project-0123456789ab`). If the project isn't in Linear, use its codename instead. The org only accepts lowercase words joined by hyphens. It's optional on other tiers, but worth setting.

Unlike the security baseline, it fails on how the repo is set up, not on what a pull request adds. A repo admin fixes it under **Settings > Custom properties**, with no commit, then reruns the check.

## Reusable workflows

These live in `.github/workflows/` and are called via `workflow_call` from each repo's own workflow files.

### security-scans.yml

The whole-repo scan for **releases** and scheduled scans: Semgrep, TruffleHog, and Trivy on dependencies, infrastructure config and the container image. Unlike the pull request baseline, it fails on **any** high or critical issue in the repo, not just new ones. So call it before a release builds or deploys, and keep it out of pull request checks, where it would fail on issues the pull request didn't add.

Two current limits:

- The infrastructure scan runs only when an `infra/` folder exists.
- The image scan builds only `./Dockerfile`.

```yaml
jobs:
  security:
    uses: Stealth-Labs-LTD/.github/.github/workflows/security-scans.yml@main
    with:
      semgrep-config: p/python p/security-audit p/secrets  # or: p/typescript p/nodejs p/security-audit p/secrets
      scan-image: false   # release.yml scans the image it pushes; don't build and scan it twice
  release:
    needs: [security]   # nothing is released until the scan passes
    uses: Stealth-Labs-LTD/.github/.github/workflows/release.yml@main
```

**Inputs:**
| Input | Default | Description |
|-------|---------|-------------|
| `semgrep-config` | `p/security-audit p/secrets` | Semgrep rule sets (space-separated) |
| `trivy-severity` | `HIGH,CRITICAL` | Trivy severity threshold |
| `infra-path` | `./infra` | Path to infrastructure config for Trivy config scan |
| `scan-image` | `true` | Build `./Dockerfile` and scan the image. Set `false` alongside `release.yml`, which scans the image it pushes |

### lint-and-test.yml

Runs install, lint, typecheck (Node only), and test. Supports Python and Node/TypeScript with sensible defaults and optional overrides.

```yaml
jobs:
  lint-and-test:
    uses: Stealth-Labs-LTD/.github/.github/workflows/lint-and-test.yml@main
    with:
      language: python        # or: node
      language-version: "3.12" # or: "22"
```

**Inputs:**
| Input | Default | Description |
|-------|---------|-------------|
| `language` | (required) | `python` or `node` |
| `language-version` | (required) | Runtime version (e.g. `3.12`, `22`) |
| `install-command` | auto | Override: `pip install -r requirements-dev.txt` (Python) or `npm ci` (Node) |
| `lint-command` | auto | Override: `ruff check .` (Python) or `npx eslint .` (Node) |
| `typecheck-command` | auto | Override: skipped (Python) or `npx tsc --noEmit` (Node) |
| `test-command` | auto | Override: `pytest --tb=short -q` (Python) or `npm test` (Node) |

**Note:** If pytest finds no tests (exit code 5), the job warns but still passes. This allows new projects to pass CI before tests are written.

### deploy-cloud-run.yml

Builds and deploys a container to Google Cloud Run. Used for both ephemeral PR previews and persistent release demos.

**After a release, it deploys the released image instead of building another.** Pass `release.yml`'s `image` output to the `image` input: the deploy copies that exact image (same digest) from GHCR into Artifact Registry and deploys it by digest, so what runs is what was scanned, signed and given an SBOM. Without `image` it builds from source, as PR previews and deploys without a release need.

**What it's for:** proofs of concept, demos, PR previews and internal tools that hold public or internal data only. The defaults are built for that and nothing more. Every service goes into the shared `stealthlabs-dev` project and deploys with the shared `GCP_SA_KEY`. It also gets the org's single `OPENROUTER_API_KEY` as a plain env var, so spend isn't split by app and a leaked key has to be rotated for everyone.

It isn't the route for:

- **Customer work.** That ships into the customer's own environment through its own pipeline. Customer data never goes on Stealth Labs systems, and the Responsible AI Policy allows OpenRouter for public and internal data only.
- **HQ apps.** Those run on Azure.

Tag deploys use a GitHub environment called `production` (see [GitHub Deployments + environment auto-classification](#github-deployments--environment-auto-classification)). That's the name of the release target, not a sign the service is production-grade.

If a proof of concept becomes something people rely on, harden it before it grows further:

- Move it to its own project with keyless login, its own runtime service account and secrets from Secret Manager (`secret_env`). See [Deploying to another project](#deploying-to-another-project).
- Add required reviewers to its `production` environment.
- Pin the workflow to a commit instead of `@main`.
- Give it its own OpenRouter key with a spending limit. A repo secret named `OPENROUTER_API_KEY` takes precedence over the org secret of the same name, so the caller workflow doesn't change.

```yaml
jobs:
  preview:
    needs: [lint-and-test]
    uses: Stealth-Labs-LTD/.github/.github/workflows/deploy-cloud-run.yml@main
    with:
      service_name: my-service-pr-42  # omit for default (repo name)
    secrets:
      GCP_SA_KEY: ${{ secrets.GCP_SA_KEY }}
      OPENROUTER_API_KEY: ${{ secrets.OPENROUTER_API_KEY }}
      # Exposes the caller's repo secrets so APP_-prefixed ones get auto-injected
      # as Cloud Run env vars. See "App env vars" below.
      all_secrets: ${{ toJSON(secrets) }}
```

**Note:** `continue-on-error: true` is **not** a valid key on jobs that use `uses: <reusable-workflow>` — GitHub rejects the workflow with a parse error. If preview deploys fail, let them fail the PR — that's the signal you want. The deploy URL appears in the GitHub Actions job summary.

**Inputs:**
| Input | Default | Description |
|-------|---------|-------------|
| `service_name` | repo name | Cloud Run service name |
| `region` | `europe-west2` | GCP region |
| `dockerfile` | `./Dockerfile` | Path to Dockerfile |
| `port` | `8080` | Container port |
| `public` | `false` | Set `true` to disable IAP, for example for a demo shared with a customer. Default is IAP-protected — only `@stealthlabs.uk` Google accounts can access. |
| `app_secret_prefix` | `APP_` | Repo secrets starting with this prefix are auto-injected as env vars (prefix stripped). |
| `runtime_service_account` | (unset) | Cloud Run runtime SA email. Set when the app authenticates to GCP APIs at runtime. See "Runtime service account" below. |
| `project_id` | `stealthlabs-dev` | GCP project to deploy into. See "Deploying to another project" below. |
| `artifact_repository` | `services` | Artifact Registry repository in `project_id` (europe-west2) for the image. |
| `workload_identity_provider` | (unset) | Keyless login instead of `GCP_SA_KEY`: the full Workload Identity Provider name. Set with `service_account`. The caller must grant `id-token: write`. |
| `service_account` | (unset) | Keyless login: the deploy service account to impersonate. |
| `secret_env` | (unset) | Env vars read from Secret Manager in `project_id`, as `NAME=SECRET:VERSION` pairs separated by commas or new lines. Keeps them out of the service's plain config. The runtime SA needs Secret Accessor on each. Don't also set the same name as an `APP_` secret. |
| `owner` | current label, else `stealthlabs` | Who owns the app, for the `owner` label: a `@stealthlabs.uk` email, `first_last`, or a team (`stealthlabs`, `engineering`, `leadership`). |
| `image` | empty (build from source) | Deploy this already-built image: `release.yml`'s `image` output, a digest reference (`ghcr.io/owner/repo@sha256:…`). Copied into Artifact Registry unchanged and deployed by digest. The caller must grant `packages: read` to pull it from GHCR (the **Internal release** template does). |

**Labels:** every deploy sets four labels on the service, which Stealth Labs GCP policy requires:

- `application`: the repo name.
- `environment`: `dev` for PR previews, otherwise `prod`.
- `tier`: the repo's `tier` custom property.
- `owner`: from the `owner` input.

GCP label values can't contain `@` or `.`, so an email becomes `first_last`. The job summary shows the labels it set.

**Secrets:**
| Secret | Required | Description |
|--------|----------|-------------|
| `GCP_SA_KEY` | Unless keyless | GCP service account key JSON for `stealthlabs-dev` (inherited from org secrets). Not needed when `workload_identity_provider` is set. |
| `OPENROUTER_API_KEY` | No | OpenRouter key (inherited from org secrets). Injected as an env var. |
| `all_secrets` | No | Pass `${{ toJSON(secrets) }}` from the caller to auto-inject `APP_*` repo secrets. |

#### GitHub Deployments + environment auto-classification

Every run creates a GitHub Deployment record under the caller repo with `environment_url` populated, so downstream consumers (the catalogue, dashboards, Slack notifiers) can find the live URL via the Deployments API instead of scraping job summaries.

The environment name is derived from the caller's triggering event — no input to pass, no caller-side change needed:

| Caller trigger | Environment name | Use case |
|---|---|---|
| `pull_request` | `preview` (shared across all PRs) | ephemeral PR preview deploys |
| Anything else (tag push, branch push, `workflow_dispatch`, etc.) | `production` | release / persistent deploys |

Two environments total per repo — `production` and `preview` — both auto-created in the caller repo's settings on first use, with no protection rules. To gate production deploys behind a manual approval, add required reviewers to the `production` environment in the caller repo's **Settings → Environments**. The `preview` env stays protection-free.

**Why a shared `preview` env (not one per PR)?** Matches Vercel / Netlify / Heroku review-app conventions: `preview` is a *deployment target*, not a per-PR instance. The Environments UI stays tidy (one entry instead of N), and PR cleanup never has to delete envs. Per-PR traceability is preserved — each PR's *Conversation* page has its own Deployments line with that PR's specific URL, and the Deployments API still returns one record per deploy with its own `ref` / `sha` / `environment_url`.

To find the current production URL of any repo using this workflow:

```bash
gh api 'repos/<owner>/<repo>/deployments?environment=production&per_page=1' \
  --jq '.[0].environment_url'
```

To list all live (non-inactive) preview deploys for a repo:

```bash
gh api 'repos/<owner>/<repo>/deployments?environment=preview&per_page=10' \
  --jq '.[] | {sha, environment_url, created_at}'
```

#### App env vars (no shared-workflow edits needed per service)

Each service has its own env var needs (access codes, feature flags, DB URLs, etc.). Rather than adding every one of them to the shared workflow, store them as **repo-level secrets prefixed with `APP_`**. The shared workflow scans the `all_secrets` bag for matching keys, strips the `APP_` prefix, and injects them:

| Repo secret | Lands on Cloud Run as |
|---|---|
| `APP_ACCESS_CODES` | `ACCESS_CODES` |
| `APP_ACCESS_SECRET` | `ACCESS_SECRET` |
| `APP_UPSTASH_REDIS_REST_URL` | `UPSTASH_REDIS_REST_URL` |
| `APP_ANYTHING` | `ANYTHING` |

This way:
- New env vars require only a `gh secret set APP_X` — no workflow edits
- Org secrets (`OPENROUTER_API_KEY`, `GCP_SA_KEY`) stay explicit and named
- `toJSON(secrets)` exposes *every* secret the caller has access to, but only `APP_*` ones are used — so stray org secrets (PAT tokens, etc.) are never silently leaked onto a deployed service

#### Runtime service account (for apps that need GCP-native auth)

`APP_*` secrets cover external services with API keys (OpenRouter, third-party SaaS). They **don't** cover GCP-native services that authenticate via IAM (Cloud Run API, BigQuery, Cloud Storage, Pub/Sub, Cloud SQL via IAM, etc.). Those need an *identity*, not a secret.

By default, `deploy-cloud-run.yml` doesn't pass `--service-account=` to `gcloud run deploy`, so the deployed service inherits the **default Compute SA** (`<project-number>-compute@developer.gserviceaccount.com`), which has no project-level roles in `stealthlabs-dev`. POC apps that only call external HTTP APIs are fine with this — they don't authenticate to GCP at all.

Apps that *do* need GCP-native auth set `runtime_service_account` to a dedicated SA:

```yaml
jobs:
  deploy:
    uses: Stealth-Labs-LTD/.github/.github/workflows/deploy-cloud-run.yml@main
    with:
      runtime_service_account: myapp-runtime@stealthlabs-dev.iam.gserviceaccount.com
    secrets: { ... }
```

One-off setup (per app, per environment) before the input works:

```bash
# Create the SA
gcloud iam service-accounts create myapp-runtime \
  --display-name="myapp runtime" \
  --project=stealthlabs-dev

# Grant only the roles the app actually needs (principle of least privilege)
gcloud projects add-iam-policy-binding stealthlabs-dev \
  --member="serviceAccount:myapp-runtime@stealthlabs-dev.iam.gserviceaccount.com" \
  --role="roles/run.developer"   # or whichever role(s) the app needs
```

The `github-deployer@…` SA already has `roles/iam.serviceAccountUser` at project level, so no additional per-SA binding is needed for the deploy workflow to attach the runtime SA.

For PR previews on the same app, use a separate runtime SA scoped to the preview environment (e.g. `myapp-preview@…`) so previews can be granted different (typically smaller) roles than prod.

#### Deploying to another project

`stealthlabs-dev` is the default and the right place for almost everything. A few apps run in their own project, which needs keyless login:

```yaml
jobs:
  deploy:
    # Keyless login needs an OIDC token from GitHub: without id-token: write
    # the auth step fails.
    permissions:
      contents: read
      id-token: write
    uses: Stealth-Labs-LTD/.github/.github/workflows/deploy-cloud-run.yml@<commit-sha>
    with:
      project_id: my-other-project
      workload_identity_provider: projects/123456789/locations/global/workloadIdentityPools/github/providers/github
      service_account: myapp-deployer@my-other-project.iam.gserviceaccount.com
      runtime_service_account: myapp-runtime@my-other-project.iam.gserviceaccount.com
      secret_env: DATABASE_URL=myapp-database-url:latest
```

**Who can deploy is decided in the target project, not in this workflow.** Any repo can call this workflow with any `project_id`. The project only accepts the deploy if its Workload Identity Provider trusts the token GitHub issued to the calling repo. So in that project:

- Give the provider an attribute condition naming the repos (and environment) allowed in, using IDs rather than names, for example `assertion.repository_owner_id == "<org id>" && assertion.repository_id == "<repo id>" && assertion.environment == "production"`.
- Grant the deploy SA only to that principal set. Never give the shared dev deploy account (`github-deployer@…`) or broad engineering groups any role there.
- **The deploy SA needs:**
  - Cloud Run Admin (`roles/run.admin`) in the project. This covers deploying, reading the project number, and the IAP step's `run.invoker` grant. Without that grant, IAP-protected services can't be reached; the workflow warns rather than fails.
  - Artifact Registry Writer on the repository.
  - Service Account User on the runtime SA.
- **The runtime SA needs** Secret Accessor on each secret in `secret_env`.
- Pin the workflow to a commit SHA rather than `@main`, so changes here reach that project only when its owners update the pin.

### cleanup-cloud-run.yml

Deletes an ephemeral Cloud Run service and its Artifact Registry image. Used on PR close to tear down previews. Also marks the PR's `preview` GitHub Deployment as `inactive` so the PR's deployment chip goes grey and downstream consumers (catalogue, dashboards) can filter out dead URLs.

```yaml
jobs:
  cleanup:
    uses: Stealth-Labs-LTD/.github/.github/workflows/cleanup-cloud-run.yml@main
    with:
      service_name: my-service-pr-42
    secrets:
      GCP_SA_KEY: ${{ secrets.GCP_SA_KEY }}
```

**Inputs:**
| Input | Default | Description |
|-------|---------|-------------|
| `service_name` | (required) | Cloud Run service name to delete |
| `region` | `europe-west2` | GCP region |

**Deployment record handling:**
- The GitHub Deployment record is NOT deleted — history (commit, time, URL) is preserved for audit.
- A new `inactive` status is POSTed to the latest preview Deployment for the PR's head SHA. After this, the URL link still 404s (Cloud Run service is gone), but the PR's deployment chip in the UI goes grey and queries like `?state=success` skip it.
- If you need the URL link itself to disappear from the GitHub UI, you'd have to DELETE the deployment record entirely — we don't, because losing history isn't worth the cosmetic gain.

> ⚠️ **The calling workflow MUST grant `deployments: write`.** The reusable workflow can't escalate beyond the caller's `GITHUB_TOKEN`. Modern GitHub org/repo defaults grant only `contents: read` + `packages: read`, so without this block the `gh api` call to mark the deployment inactive will silently 403 (Cloud Run + Artifact Registry teardown still succeeds). The `workflow-templates/pr-cleanup.yml` template includes the block by default; existing caller workflows need a one-time edit. Add to your `pr-cleanup.yml`:
>
> ```yaml
> permissions:
>   contents: read
>   deployments: write
> ```

### release.yml

Builds a container image, scans with Trivy, pushes to GHCR with semver + SHA tags, signs with Cosign, generates an SBOM with Syft, and attaches it to the image. Signing and the SBOM name the image by its digest. Language-agnostic — uses whatever Dockerfile is in the repo.

**Output:** `image` — the pushed image by digest (`ghcr.io/owner/repo@sha256:…`), the exact image that was scanned and signed. Pass it to `deploy-cloud-run.yml`'s `image` input so the deploy runs that image rather than building a second one.

This workflow deploys nothing on its own. Paired with `deploy-cloud-run.yml` (as below, and in the **Internal release** template) it is an internal release to Stealth Labs' own Cloud Run in `stealthlabs-dev`, not a customer deployment. Callers reference this file by path, so don't rename it.

```yaml
jobs:
  release:
    uses: Stealth-Labs-LTD/.github/.github/workflows/release.yml@main
  deploy:
    needs: [release]
    uses: Stealth-Labs-LTD/.github/.github/workflows/deploy-cloud-run.yml@main
    with:
      image: ${{ needs.release.outputs.image }}   # the scanned, signed image — no second build
    secrets:
      GCP_SA_KEY: ${{ secrets.GCP_SA_KEY }}
      OPENROUTER_API_KEY: ${{ secrets.OPENROUTER_API_KEY }}
      all_secrets: ${{ toJSON(secrets) }}
```

**Inputs:**
| Input | Default | Description |
|-------|---------|-------------|
| `trivy-severity` | `HIGH,CRITICAL` | Trivy severity threshold |
| `dockerfile` | `./Dockerfile` | Path to Dockerfile |

The caller must set `permissions: { contents: write, packages: write, id-token: write, actions: read }`: `contents: write` attaches the SBOM to the GitHub release, `packages: write` pushes to GHCR, `id-token: write` signs with Cosign and `actions: read` lets the SBOM step fetch its own artifact. The **Internal release** template sets these already.

## Workflow templates

Starter workflows available in the GitHub UI under **Actions > New workflow** for any repo in the org. These are copied into the repo (not referenced), so they serve as a starting point.

| Template | Description |
|----------|-------------|
| PR checks (Python) | Ruff/pytest + Cloud Run preview. Security comes from the org baseline, not this workflow |
| PR checks (Node/TypeScript) | ESLint/tsc/npm test + Cloud Run preview. Security comes from the org baseline, not this workflow |
| PR cleanup | Tears down ephemeral Cloud Run service on PR close |
| Internal release (Stealth Labs Cloud Run) | On a `v*` tag: build, scan, sign, push to GHCR, then deploy that same image to Stealth Labs' own Cloud Run (`stealthlabs-dev`). Internal only, never deploys to a customer environment |

## Starting a new project

Use one of the template repos — they come with caller workflows, local tooling, Dockerfile, Makefile, CLAUDE.md, and editor config pre-configured.

| Template | Language | Includes |
|----------|----------|----------|
| [`template-repo-python`](https://github.com/Stealth-Labs-LTD/template-repo-python) | Python | Ruff, pytest, pre-commit hooks, Python Alpine Dockerfile |
| `template-repo-node` (coming soon) | Node/TypeScript | ESLint, Vitest, Husky + lint-staged, Node Alpine Dockerfile |

Create a new repo from the template, replace the placeholders in CLAUDE.md, run `make setup`, and start coding. The caller workflows and security scans work out of the box.

## Adopting shared workflows in an existing repo

For repos not created from a template:
1. Go to **Actions > New workflow** and pick the relevant starter template (Python or Node)
2. Or copy the examples from the reusable workflow docs above into `.github/workflows/`
3. Add a `pr-cleanup.yml` if using PR preview deploys

The repo needs access to the `GCP_SA_KEY` and `OPENROUTER_API_KEY` secrets for Cloud Run deploys — both are set at org level so all repos inherit them automatically. Add any service-specific env vars as **repo-level secrets prefixed with `APP_`** (e.g. `APP_ACCESS_SECRET`) and they'll flow into Cloud Run automatically via the `all_secrets` passthrough.

**Dockerfile note:** Cloud Run defaults to port 8080 via the `PORT` env var. Make sure your Dockerfile exposes 8080 (or reads `PORT` from the environment) and your app listens on it.
