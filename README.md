# Ontologos deployment

Public deployment automation for the private [ONTOLOGOS_V1](https://github.com/jktech-training/ONTOLOGOS_V1) application.

Deployment is on demand. A maintainer will select a component, source commit and target environment in GitHub Actions. Creating this repository does not deploy or modify the running application.

## Setup status

| Step | Status |
|---|---|
| Create public repository in jktech-training | Complete |
| Verify JktechTraining has Admin access to the private source repository | Complete |
| Configure GitHub App source access | Pending |
| Configure optional cross-repository trigger access | Pending; unnecessary for direct manual runs |
| Configure Google Cloud OIDC federation | Pending |
| Add and validate manual build/deployment workflows | Pending |

Update this table after each step has been verified. Never record a planned permission or resource as already configured.

## Repository boundaries

| Repository | Contents |
|---|---|
| Private ONTOLOGOS_V1 | Application code, tests, build definitions and application configuration templates |
| Public ONTOLOGOS-deploy | Workflows and deployment documentation suitable for public visibility |

Never commit application source, customer data, credentials, .env files, private keys, database exports or Terraform state here. A private-source checkout is temporary runner data; it must not be published in logs, artifacts, caches or workflow summaries.

Standard GitHub-hosted runners are free for public repository workflows, subject to usage limits. Private-repository trigger jobs and Google Cloud usage have their own billing. Calling a public reusable workflow from a private workflow does not move billing to the public repository.

## Step 1: Repository foundation

1. Keep this repository public and application source private.
2. Limit workflow modification to trusted maintainers. Review workflow changes before running them with credentials.
3. Use manual workflow_dispatch as the initial deployment entry point. Do not enable push deployments.
4. Pin third-party actions to reviewed full commit SHAs when adding executable workflows.
5. Start with source checkout and build validation, then add cloud authentication, then deployment.
6. Keep the previous deployment revision/image available for rollback.

## Step 2: GitHub App for private-source read access

Preferred app name: Ontologos Source Reader (the registered name must be globally unique).

1. Open jktech-training organization Settings > Developer settings > GitHub Apps > New GitHub App. Organization ownership is preferred; JktechTraining repository Admin access alone does not prove permission to register an organization-owned app.
2. Set the homepage to this repository. Disable webhooks; no callback or webhook server is needed for installation-token automation.
3. Request repository Contents: Read-only. Metadata: Read-only is implicit. Request no organization permissions, account permissions, write permissions or event subscriptions.
4. Restrict installation availability to this account/organization where the GitHub form permits it.
5. Review and approve the app registration and installation. Install on Only select repositories > ONTOLOGOS_V1.
6. Generate the app private key and store it as an Actions secret in ONTOLOGOS-deploy named SOURCE_APP_PRIVATE_KEY. Do not paste the key into documentation, issues, logs or chat.
7. Store the non-secret app ID as Actions variable SOURCE_APP_ID.
8. The workflow must mint a short-lived installation token limited to ONTOLOGOS_V1 with Contents: Read. Checkout uses persist-credentials: false and a validated exact source commit.
9. Verify source read succeeds and that the token has no source write permission. Revoke temporary credentials after migration.

An organization owner may need to perform registration or approve installation. Do not widen access to all organization repositories to work around an approval requirement.

## Step 3: Keep trigger access separate

Direct manual runs from this public repository need no separate dispatch credential. A user with the required repository access can click Actions > select workflow > Run workflow.

If a private-repository button/job must trigger the public pipeline later, create a separate Ontologos Deploy Dispatcher app:

- Install it only on ONTOLOGOS-deploy.
- For workflow_dispatch, request Actions: Write. For repository_dispatch, the endpoint instead requires Contents: Write. Choose one mechanism and grant only its required permission.
- Store its app key only in the private repository as DISPATCH_APP_PRIVATE_KEY, with its ID in DISPATCH_APP_ID.
- Never reuse SOURCE_APP_PRIVATE_KEY for dispatching, or grant the reader app write access.
- A dispatch payload must contain only validated identifiers such as an approved source SHA, component and environment; never secrets or customer data.
- The receiving workflow must fix the source repository, validate permitted inputs and never interpolate untrusted input directly into shell commands.

### Temporary fine-grained PAT alternative

Use only if GitHub App setup is blocked. Set a short explicit expiration (30 days or the organization's shorter policy), select jktech-training as resource owner and select the single required repository.

| Token | Selected repository | Permission | Stored in |
|---|---|---|---|
| SOURCE_READ_TOKEN | ONTOLOGOS_V1 only | Contents: Read-only | ONTOLOGOS-deploy Actions secrets |
| DEPLOY_TRIGGER_TOKEN, optional | ONTOLOGOS-deploy only | Actions: Write for workflow_dispatch; Contents: Write for repository_dispatch | ONTOLOGOS_V1 Actions secrets |

Do not create a classic broad repo-scope PAT. Do not reuse a personal token across the two access paths. Organization approval may be required. Replace and revoke temporary PATs after app installation-token access works.

## Step 4: Google Cloud OIDC federation

Use Workload Identity Federation to obtain short-lived Google Cloud credentials. Do not download or upload a Google service-account JSON key.

Record non-secret deployment configuration in repository/environment variables:

| Variable | Value to record after verification |
|---|---|
| GCP_PROJECT_ID | Approved target project |
| GCP_PROJECT_NUMBER | Numeric project number |
| GCP_REGION | Approved deployment region |
| GCP_WIF_PROVIDER | Full projects/.../locations/global/workloadIdentityPools/.../providers/... resource name |
| GCP_SERVICE_ACCOUNT | Dedicated deployment service-account email |
| SOURCE_APP_ID | Source Reader app ID |

Administrator setup:

1. Verify the active Google identity and target project. Enable the IAM, IAM Service Account Credentials, Security Token Service and relevant deployment APIs as required.
2. Create a dedicated deployment service account. Do not grant Owner or Editor. Runtime service accounts remain separate from the deployment identity.
3. Create an Ontologos workload identity pool and a GitHub OIDC provider with issuer https://token.actions.githubusercontent.com.
4. Map google.subject to assertion.sub, attribute.repository_id to assertion.repository_id and attribute.repository_owner_id to assertion.repository_owner_id.
5. Obtain the actual numeric GitHub organization and deployment repository IDs. Do not substitute the private source repository ID or guess these values.
6. Restrict the provider to the exact numeric organization ID AND deployment repository ID, refs/heads/main, the intended workflow path and event_name == workflow_dispatch. Extend deliberately if another trigger is approved later.
7. For service-account impersonation, grant roles/iam.workloadIdentityUser on the dedicated service account only to the pool principalSet scoped by the deployment repository ID. Never bind the whole pool without repository restrictions.
8. Grant the deployment service account only the resource permissions needed by the chosen component. Add registry push, service deployment, build or runtime-SA actAs permissions only after confirming the deployment method and resource scope. Do not give every workflow access to application runtime secrets.
9. Configure a manual OIDC verification job with permissions contents: read and id-token: write. Authenticate with the provider and dedicated service account; never print access tokens or credential files.
10. Confirm the expected identity authenticates, and review that a different repository, workflow or branch fails the trust conditions. Do not loosen the condition to make a failing test pass.

Protect workflow changes: anyone who can run modified source with deployment credentials may be able to access those credentials or cloud resources. Use reviewed commits, short-lived source tokens and minimum per-job permissions.

## Step 5: First on-demand workflow

Implement in small verified stages:

1. Manual source-checkout validation using the Source Reader app.
2. Frontend tests and build with placeholder non-secret build settings. Do not expose confidential diagnostics or upload source/build artifacts publicly.
3. Separate OIDC authentication verification.
4. Build image into private Artifact Registry with the source SHA recorded.
5. Deploy one confirmed development target, then run the agreed smoke check.
6. Add remaining components using explicit source-folder, entry-point, runtime and service mappings; do not guess handlers from folder names.

Use an allowlist for component/environment inputs and accept an exact validated source SHA. Run from the reviewed main workflow. Keep a per-target concurrency group so simultaneous manual deployments do not race.

Before deploying, confirm current service names, authoritative branches, environment needs, runtime compatibility, shared network dependencies, required secrets and one smoke-test flow with the application team.

## References

- [GitHub Actions billing](https://docs.github.com/en/actions/concepts/billing-and-usage)
- [GitHub App permissions](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app)
- [Google Cloud deployment federation](https://docs.cloud.google.com/iam/docs/workload-identity-federation-with-deployment-pipelines)
