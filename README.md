# Ontologos deployment

Public, on-demand deployment automation for the private [ONTOLOGOS_V1](https://github.com/jktech-training/ONTOLOGOS_V1) application. Maintainers will run workflows manually, choosing the component, approved source commit and target environment.

## Setup status

Last updated on 9 December 2026. Configuration saved in the console is distinct from a successful workflow authentication test.

| Step | Status |
|---|---|
| Public ONTOLOGOS-deploy repository in jktech-training | Complete |
| JktechTraining Admin access to ONTOLOGOS_V1 | Verified |
| Organization-owned Source Reader GitHub App | Created and installed; only ONTOLOGOS_V1 selected |
| App signing key and Actions secret | Pending manual key generation and secret entry; zero App keys and no repository secrets verified on 9 December 2026 |
| Manual private source checkout verification | Workflow committed; execution pending signing key |
| Google Cloud workload identity pool and GitHub OIDC provider | Created, enabled and saved configuration verified |
| Dedicated deployment service account | Created and enabled; no keys; no project roles assigned by this setup |
| Repository-scoped OIDC service-account binding | Saved and verified on 9 December 2026 |
| Deployment resource IAM permissions | Pending confirmed targets |
| Manual OIDC token-exchange verification workflow | Created on main; run #1 passed on 9 December 2026 |
| Application build/deployment workflows | Pending |
| Separate cross-repository trigger credential | Not configured; unnecessary for direct manual runs |

No application deployment, service-account JSON key or personal access token has been created by this setup.

## Repository boundaries

| Repository | Contents |
|---|---|
| Private ONTOLOGOS_V1 | Application source, tests, build definitions and application configuration templates |
| Public ONTOLOGOS-deploy | Workflows and documentation suitable for public visibility |

Never commit application source, customer data, credentials, .env files, private keys, database exports or Terraform state here. Private source checked out by a runner must not appear in public logs, artifacts, caches or workflow summaries.

Standard GitHub-hosted runners are free for public repository workflows, subject to usage limits. Private trigger jobs and Google Cloud usage are billed separately. Calling a public reusable workflow from a private workflow does not move billing to the public repository.

## 1. GitHub App: private-source read access

| Setting | Verified value |
|---|---|
| Owner | jktech-training |
| App | jktech-ontologos-source-reader |
| App ID | 6114617 |
| Installation ID | 190428210 |
| Selected private repository | jktech-training/ONTOLOGOS_V1 only |
| Permissions | Contents: Read-only; mandatory Metadata: Read-only |
| Write / trigger permissions | None |
| Webhooks | Disabled |

[App settings](https://github.com/organizations/jktech-training/settings/apps/jktech-ontologos-source-reader) · [Installed app and repository scope](https://github.com/organizations/jktech-training/settings/installations/190428210)

To finish source checkout:

1. Generate the app signing private key and store it in this repository's Actions secrets as SOURCE_APP_PRIVATE_KEY. Never paste it into documentation, issues, logs or chat.
2. The verification workflow uses the non-secret GitHub App Client ID `Iv23liBx6Tj4J0iuOZmI` directly; no SOURCE_APP_ID variable is required.
3. Created [.github/workflows/verify-source-checkout.yml](.github/workflows/verify-source-checkout.yml) on main. It requests a short-lived installation token restricted to ONTOLOGOS_V1 with Contents: Read, checks the token repository scope and private repository ID, and checks out a validated full commit SHA. Authentication is supplied only to the fetch process, never persisted to Git configuration. Git output is captured rather than printed.
4. After saving SOURCE_APP_PRIVATE_KEY, run **Verify private source checkout** on main with an exact 40-character source_sha. The workflow checks out private files only in an ephemeral temporary directory, verifies HEAD and README.md, then removes the checkout. No private code is executed, printed, cached or uploaded. The token action revokes its installation token in its post-job step. App permissions are read-only; no write test is attempted. A successful run and its evidence link are still pending.

Manual credential step: open the App Credentials > Key pairs page, create a new signing key, and save the complete downloaded PEM file directly as the ONTOLOGOS-deploy repository Actions secret SOURCE_APP_PRIVATE_KEY. Do not create an OAuth client secret or a GCP service-account key. Never paste the PEM into chat or commit it. The browser tool requires the user to enter and submit new credentials themselves.

## 2. Google Cloud GitHub OIDC provider

The pool and provider were created and verified by reopening the saved provider settings. This is keyless federation; no Google service-account JSON key is needed.

| Setting | Saved value |
|---|---|
| Project ID | datamanagement-coip |
| Project number | 494065903645 |
| Pool ID | ontologos-github |
| Provider ID | github-actions |
| Pool / provider status | Enabled |
| Issuer | https://token.actions.githubusercontent.com |
| Audience | Default provider canonical resource audience |
| GitHub organization ID | 259077067 |
| Deployment repository ID | 1488309962 |
| Allowed branch | refs/heads/main |
| Allowed event | workflow_dispatch |
| Allowed workflow | .github/workflows/verify-oidc.yml in ONTOLOGOS-deploy |

[Identity pool](https://console.cloud.google.com/iam-admin/workload-identity-pools/pool/ontologos-github?project=datamanagement-coip) · [Provider configuration](https://console.cloud.google.com/iam-admin/workload-identity-pools/pool/ontologos-github/provider/github-actions?project=datamanagement-coip)

Set the non-secret GCP_WIF_PROVIDER variable to:

~~~text
projects/494065903645/locations/global/workloadIdentityPools/ontologos-github/providers/github-actions
~~~

Default audience:

~~~text
https://iam.googleapis.com/projects/494065903645/locations/global/workloadIdentityPools/ontologos-github/providers/github-actions
~~~

Saved attribute mappings:

| Google attribute | GitHub OIDC claim |
|---|---|
| google.subject | assertion.sub |
| attribute.repository_id | assertion.repository_id |
| attribute.repository_owner_id | assertion.repository_owner_id |

Saved CEL attribute condition (all clauses must pass):

~~~text
assertion.repository_owner_id == '259077067' &&
assertion.repository_id == '1488309962' &&
assertion.ref == 'refs/heads/main' &&
assertion.event_name == 'workflow_dispatch' &&
assertion.workflow_ref == 'jktech-training/ONTOLOGOS-deploy/.github/workflows/verify-oidc.yml@refs/heads/main'
~~~

The numeric IDs are those of the deployment repository and its organization, not the private source repository. Other repositories, branches, events or workflow paths do not satisfy this condition. This has been checked in saved configuration; negative token-exchange tests have not yet been run.

The trust currently permits only the verification workflow path. Before using another deployment workflow or trigger, deliberately review and update the condition; do not remove the restrictions to bypass an authentication failure.

## 3. Cloud authentication and verification

1. Created and verified on 9 December 2026: `ontologos-deploy@datamanagement-coip.iam.gserviceaccount.com` (unique ID `118422170539912145108`). Enabled, with **No keys**. No project roles were assigned during creation. Keep runtime identities separate; do not grant Owner or Editor.
2. Saved and verified on 9 December 2026: `roles/iam.workloadIdentityUser` on that service account only for this repository-scoped principal set:

~~~text
principalSet://iam.googleapis.com/projects/494065903645/locations/global/workloadIdentityPools/ontologos-github/attribute.repository_id/1488309962
~~~

3. The verification workflow uses the project ID, provider path and service-account email explicitly as non-secret configuration. Repository/environment variables have not been configured by this setup; use them when adding target-specific deployment workflows.
4. Created [.github/workflows/verify-oidc.yml](.github/workflows/verify-oidc.yml) on main with workflow_dispatch and only id-token: write at job scope. No checkout is needed for this authentication-only test. google-github-actions/auth is pinned to the official v3.0.0 commit 7c6bc770dae815cd3e89ee6cdf493a5fab2cc093.
5. End-to-end authentication passed: [manual run #1](https://github.com/jktech-training/ONTOLOGOS-deploy/actions/runs/48247150595), triggered by JktechTraining on main on 9 December 2026 at 12:22 PM IST, workflow commit d57a81d29215f6fda6614305c56dfd2bc5751a4c. Overall status Success; authenticate job passed. The action exchanged the GitHub OIDC token and generated a 300-second service-account access token. The next step checked that a token was issued without printing it. No credential file, private source checkout, artifact upload or application deployment was performed.
6. Negative token-exchange tests for unapproved repositories/refs/workflows remain pending. Add deployment resource permissions only when the target component and scope are confirmed.

The provider alone does not grant access to application data or deployment resources. Keep service-account IAM bindings and resource permissions narrowly scoped and record them after verification.

## 4. On-demand workflow sequence

1. Validate private-source checkout using the Source Reader app.
2. Run tests and build one component with non-secret placeholder build settings; keep confidential output out of public logs/artifacts.
3. Verify OIDC authentication separately.
4. Add private Artifact Registry publishing, then deployment to one confirmed development target and an agreed smoke check.
5. Add remaining components using explicit source-folder, entry-point, runtime and service mappings. Retain the previous revision/image for rollback.

Use allowlisted component/environment inputs, validated source SHAs, reviewed workflow changes and per-target concurrency. Confirm authoritative branches, service names, runtimes, required secrets and shared networking with the development team before deployment.

## 5. Keep trigger access separate

Manual runs directly in this public repository require no cross-repository trigger credential. Use Actions > select workflow > Run workflow after the workflow exists.

If a private-repository job must trigger this repository later, use a separate Dispatcher app installed only on ONTOLOGOS-deploy. workflow_dispatch requires Actions: Write; repository_dispatch requires Contents: Write. Choose one mechanism, grant only that permission, and keep its private key in ONTOLOGOS_V1 rather than reusing the Source Reader key. Validate all incoming identifiers; never include secrets/customer data in dispatch payloads.

If app setup is blocked, temporary fine-grained PATs must be separate, explicitly expiring (30 days or the organization's shorter policy), and limited to one selected repository: Contents: Read-only on ONTOLOGOS_V1 for source checkout; only the required trigger permission on ONTOLOGOS-deploy for optional dispatch. Revoke temporary PATs after app access works. Do not create a broad classic repo-scope PAT.

## References

- [GitHub Actions billing](https://docs.github.com/en/actions/concepts/billing-and-usage)
- [GitHub App permissions](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app)
- [Google Cloud deployment federation](https://docs.cloud.google.com/iam/docs/workload-identity-federation-with-deployment-pipelines)
