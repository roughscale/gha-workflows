# Architecture

This repository provides reusable GitHub Actions building blocks for AWS-backed
CI/CD pipelines: AWS authentication, container image build/publish/scan,
Terraform/Terragrunt validation and execution, PR feedback, and deployment
status reporting. It is organization-generic - no account IDs, role names, or
other org-specific data is stored in this repo. Consumers supply that data
themselves, either as direct inputs or via their own infrastructure (see
"Account resolution" below).

## Structure

Two kinds of files, at two different levels of composability:

- **Composite actions** (`<name>/action.yml`) - the reusable building blocks.
  Each does one thing and can call other composite actions in this repo
  directly via `uses: roughscale/gha-workflows/<name>@main`.
- **Reusable workflows** (`.github/workflows/*.yml` with `workflow_call`) -
  thin orchestration layers that wire several composite actions together into
  a complete job, add a `permissions:` block, and expose a `workflow_call`
  interface for consumers to invoke with `uses:` at the job level.

Composite actions cannot declare their own `permissions:` block - they inherit
whatever token scope the calling job has. Reusable workflows are the layer
responsible for declaring the permissions their underlying actions actually
need.

## Design principles

- **OIDC-only AWS authentication, no baked-in account data.** `auth_aws` takes
  `account_id` and `role_name` directly as required inputs with no defaults
  and no internal account lookup table. Every account/role decision is made by
  the consumer.
- **Account resolution is a consumer-composed pattern, not a built-in.**
  `account_id_lookup_aws` resolves an account id from a `platform`/
  `environment` pair via SSM Parameter Store, but it doesn't authenticate
  itself - it depends on running immediately after an `auth_aws` step that
  already has read access to the relevant parameter path. The actual
  parameter values live in the consumer's own AWS account, populated by the
  consumer's own Terraform.
- **Generic-function-first naming.** Actions are named by what they do before
  which tool does it (`auth_aws`, not `aws_auth`; `image_scan_snyk`, not
  `snyk_image_scan`), so a sibling implementation (e.g. a different scanner or
  cloud provider) can be added later without reshuffling existing names.
- **Every external action is pinned to a full commit SHA**, with a trailing
  comment identifying the equivalent tag (e.g. `@abc123... #v1.2.3`). No
  action in this repo is referenced by a mutable tag or branch.
- **One consistent findings-reporting mechanism.** Every scanner (zizmor,
  Trivy, Snyk) reports through reviewdog rather than each having its own
  bespoke annotation logic.

## Subsystems

### AWS authentication and account resolution

- `auth_aws` - exchanges a GitHub OIDC token for temporary AWS credentials in
  a specific account and role, via `aws-actions/configure-aws-credentials`.
  This is the only action in the repo that actually authenticates to AWS.
- `artifact_auth_aws` - authenticates to a shared container image registry.
  Calls `auth_aws` internally, then logs into ECR using the resulting
  credentials. Currently only supports the `container` registry type.
- `account_id_lookup_aws` - resolves an AWS account id from a
  `platform`/`environment` pair via SSM Parameter Store. Depends on a prior
  `auth_aws` step for read access; does not authenticate on its own.

Typical consumer sequence for resolving an account dynamically: `auth_aws`
(into a role with SSM read access) -> `account_id_lookup_aws` ->  `auth_aws`
again (into the resolved target account) -> the actual work.

### Container image pipeline

- `image_build_publish` - builds a container image with Docker Buildx,
  publishes it to a registry, and scans it for vulnerabilities. Internally:
  `artifact_auth_aws` -> Docker Buildx setup -> metadata/tag computation ->
  build and push -> `image_scan_snyk`.
- `image_scan_snyk` - scans a container image for vulnerabilities with Snyk
  and reports findings via reviewdog (SARIF, `github-pr-review` reporter).
  Called by `image_build_publish`; also usable standalone.
- `image_add_tags` - copies an existing image to one or more additional tags
  using Skopeo, without rebuilding it. Calls `artifact_auth_aws` to resolve
  registry credentials.
- `container_image_build_publish.yml` (reusable workflow) - orchestrates the
  full pipeline: optionally frees disk space on the runner, calls
  `image_build_publish`, then conditionally calls `image_add_tags` for any
  extra tags the caller wants applied to the resulting image. Declares
  `contents: read`, `id-token: write`, `checks: write`.

### Terraform / Terragrunt pipeline

- `toolchain_setup_terraform` - installs the Terraform and Terragrunt CLI
  toolchain. A dependency of every other Terraform/Terragrunt action.
- `validate_terraform` - checkout, toolchain install, `terraform init
  -backend=false`, fmt check, `terraform validate`. No AWS credentials
  required.
- `iac_scan_terraform_trivy` - checkout, toolchain install, `terraform init
  -backend=false`, then scans the module for misconfigurations and secrets
  with Trivy, reporting via reviewdog.
- `run_terragrunt` - the execution engine: runs a Terragrunt plan, apply, or
  arbitrary command against a workspace. Handles AWS authentication (via
  `auth_aws`, conditional on the `auth` input), PR comment management (via
  `pr_comment_cleanup`, conditional on `manage_pr_comments`), plan-artifact
  upload/download (so an apply runs exactly what was planned rather than
  re-planning), and renders plan output as a PR comment using `tfplan2md`
  with destructive-change detection. The `envvars` input lets a consumer pass
  arbitrary `KEY=VALUE` pairs through to the job environment before Terragrunt
  runs, for HCL that reads consumer-specific values via `get_env(...)`
  (e.g. a state bucket name) without that data needing to live in this repo.
- `run_terragrunt.yml` (reusable workflow) - thin wrapper exposing
  `run_terragrunt` via `workflow_call`, with a job-level `environment:` gate
  that activates (for GitHub environment protection rules) whenever the run
  is not read-only.
- `workspace_check_terragrunt.yml` (reusable workflow) - validates and scans
  an entire Terragrunt workspace: `terraform fmt` check on the workspace
  root, then discovers submodules and fans out `validate_terraform` and
  `iac_scan_terraform_trivy` across each one as a matrix.

### PR feedback

- `pr_comment_cleanup` - deletes a pull request's previous bot comments that
  match a query string, so re-running a job doesn't accumulate stale comments
  across pushes. Matches comments by substring (a caller-supplied marker
  embedded in the comment body) and author (`github-actions`).
- Static-analysis findings (zizmor, Trivy, Snyk) are reported as inline PR
  review comments via reviewdog's `github-pr-review` reporter, filtered with
  `nofilter` mode so every finding is shown regardless of which lines changed
  in the diff.
- Terragrunt plan output is rendered to markdown via `tfplan2md` (a pinned
  Docker image) and posted as a single PR comment per platform/environment,
  with a marker-based identity so `pr_comment_cleanup` can find and remove it
  on the next run.

### Deployment status reporting

- `deployment_notify` - creates or updates a GitHub Deployment record on a
  target repository, using a GitHub App installation token scoped to that
  repository (`actions/create-github-app-token`) and
  `chrnorm/deployment-action`/`deployment-status`. Standalone - not called by
  any other action or workflow in this repo.

### Dependency automation

- `dependabot_automerge` - approves and auto-merges a Dependabot PR, after
  verifying every commit on the PR was actually authored by Dependabot and
  checking the update type against an allow-list.
- `.github/dependabot.yml` - configures weekly Dependabot update checks
  across every directory in the repository (`/` and `/**`), grouped into a
  single PR per week covering major/minor/patch updates.

### Repository CI

- `ci.yml` - the repository's own CI, not part of its reusable surface.
  Lints every workflow/action file with `actionlint`, then runs `zizmor`
  (a GitHub Actions-specific security linter) and reports findings via
  reviewdog.

## Dependency graph

```mermaid
graph TD
    subgraph "Reusable workflows"
        W1[container_image_build_publish.yml]
        W2[run_terragrunt.yml]
        W3[workspace_check_terragrunt.yml]
    end

    subgraph "Composite actions"
        A1[auth_aws]
        A2[artifact_auth_aws]
        A3[account_id_lookup_aws]
        A4[image_build_publish]
        A5[image_scan_snyk]
        A6[image_add_tags]
        A7[toolchain_setup_terraform]
        A8[validate_terraform]
        A9[iac_scan_terraform_trivy]
        A10[run_terragrunt]
        A11[pr_comment_cleanup]
        A12[deployment_notify]
        A13[dependabot_automerge]
    end

    W1 --> A4
    W1 --> A6
    A4 --> A2
    A4 --> A5
    A6 --> A2
    A2 --> A1

    W2 --> A10
    A10 --> A7
    A10 --> A1
    A10 --> A11

    W3 --> A7
    W3 --> A8
    W3 --> A9
    A8 --> A7
    A9 --> A7

    A3 -. "consumer-composed,\nnot called internally" .-> A1
```

`deployment_notify` and `dependabot_automerge` are standalone - each is called
directly by consumer workflows rather than by anything else in this repo.

## Permissions model

Reusable workflows declare the token permissions their call graph actually
needs:

- `container_image_build_publish.yml` - `contents: read`, `id-token: write`,
  `checks: write`.
- `run_terragrunt.yml` and `workspace_check_terragrunt.yml` - no explicit
  `permissions:` block; they run with whatever default token scope the
  calling repository grants.

Composite actions have no permissions model of their own - `auth_aws` needs
`id-token: write` to exchange an OIDC token, and `pr_comment_cleanup` /
`run_terragrunt`'s plan-comment posting need `pull-requests: write`, both
granted (or not) by whichever job invokes them.
