# Publish Intune Apps with GitHub Actions

This repository provides reusable GitHub Actions workflows for publishing Windows applications to Microsoft Intune as Win32 (`.intunewin`) apps. The `PreinstallApp` directory and its entry workflows are examples that demonstrate how a customer workflow calls a reusable workflow.

Two authentication methods are provided:

| Method | Reusable workflow | Authentication | Recommended use |
| --- | --- | --- | --- |
| OpenID Connect (OIDC) | [`.github/workflows/shared-intune-update-OIDC.yml`](.github/workflows/shared-intune-update-OIDC.yml) | Short-lived GitHub-issued identity token | Preferred for new deployments |
| Client secret | [`.github/workflows/shared-intune-update.yml`](.github/workflows/shared-intune-update.yml) | Microsoft Entra application client secret | Existing automation that cannot yet use OIDC |

Create a customer-specific entry workflow that calls one reusable workflow. Use [`.github/workflows/preinstall-app-OIDC.yml`](.github/workflows/preinstall-app-OIDC.yml) or [`.github/workflows/preinstall-app.yml`](.github/workflows/preinstall-app.yml) as a starting point; these sample callers are triggered by changes under `PreinstallApp/` and are not the reusable publishing implementation.

## What the Workflows Do

Both workflows run on a self-hosted runner and use the shared workflow matching their authentication method. Each run:

1. Checks that all PowerShell files in the application directory use UTF-8 with BOM encoding.
2. Clones the `MSEndpointMgr/IntuneWin32App` PowerShell module.
3. Packages `PreinstallApp/` using `install.ps1` as the setup file.
4. Finds an existing Intune app by its configured display name.
5. Uploads a new package when the app exists, or creates the Win32 app when it does not.
6. Assigns a newly created app to the configured Entra group as an available app.

The sample preinstall application package currently contains a script that installs the .NET LTS SDK and Git for Windows. Its detection script succeeds only when both `dotnet` and `git` commands are present.

## Prerequisites

Before using either workflow, provide:

- A GitHub Actions self-hosted runner with PowerShell, Git, and outbound access to GitHub, Microsoft Graph, and the Microsoft Entra endpoints.
- A Microsoft Entra application registration representing the GitHub deployment identity.
- Microsoft Graph application permission `DeviceManagementApps.ReadWrite.All`, granted tenant-wide admin consent. Add any additional Graph permissions required by your tenant's Intune policy.
- An Entra security group to receive the application assignment, if retaining the default `assignment_target: Group` setting.

The workflow creates the app when it cannot find the configured display name, then applies its group assignment only during creation. Later package updates do not change the existing assignment or app metadata.

## Option 1: OIDC (Recommended)

Use [`.github/workflows/shared-intune-update-OIDC.yml`](.github/workflows/shared-intune-update-OIDC.yml) from a customer-specific entry workflow. OIDC replaces the stored client secret with a short-lived token issued for the workflow run. This reduces secret rotation work and prevents a long-lived credential from being stored in GitHub.

### Configure Microsoft Entra Federated Credentials

1. Create or select the Entra application registration and grant the required Microsoft Graph application permissions with admin consent.
2. In the app registration, open **Certificates & secrets** > **Federated credentials** and add a credential.
3. Select **GitHub Actions deploying Azure resources** as the scenario.
4. Set the organization and repository to the repository containing the customer-specific entry workflow.
5. Restrict the credential to the branch or GitHub environment authorized to publish the app.

### Configure OIDC GitHub Secrets

OIDC requires no `AZURE_CLIENT_SECRET`. Add only:

| Secret | Value |
| --- | --- |
| `AZURE_CLIENT_ID` | Application (client) ID from the Entra app registration |
| `AZURE_TENANT_ID` | Microsoft Entra tenant ID |
| `ASSIGNMENT_GROUP_ID` | Object ID of the Entra group that receives the app |

The reusable OIDC workflow grants `id-token: write`, signs in through `azure/login@v2`, and obtains an app-only Microsoft Graph token from that signed-in Azure CLI session. Keep the `id-token: write` permission in the calling workflow and shared workflow; without it, GitHub cannot issue the OIDC token.

## Option 2: Client Secret

Use [`.github/workflows/shared-intune-update.yml`](.github/workflows/shared-intune-update.yml) from a customer-specific entry workflow with a service principal client secret. This option is simple to configure, but the credential is long-lived and must be rotated before it expires.

### Configure Microsoft Entra

1. Create or select the application registration used by GitHub Actions.
2. Grant the required Microsoft Graph application permissions and grant admin consent.
3. Create a client secret and record its **value** immediately. The secret value cannot be retrieved later.

### Configure Client-Secret GitHub Secrets

In the repository, open **Settings** > **Secrets and variables** > **Actions** and add:

| Secret | Value |
| --- | --- |
| `AZURE_CLIENT_ID` | Application (client) ID from the Entra app registration |
| `AZURE_TENANT_ID` | Microsoft Entra tenant ID |
| `AZURE_CLIENT_SECRET` | Value of the application client secret |
| `ASSIGNMENT_GROUP_ID` | Object ID of the Entra group that receives the app |

The customer-specific entry workflow passes these secrets to the reusable workflow, which authenticates directly to Microsoft Graph using the client secret.

## Create a Customer Entry Workflow

Copy the applicable sample caller, update its trigger and values, then have it call the chosen reusable workflow. The sample entry workflows show the required `uses`, `with`, and `secrets` syntax. Set these reusable-workflow inputs for the application to publish:

| Input | Purpose |
| --- | --- |
| `app_folder` | Directory included in the Win32 package |
| `display_name` | Intune app name used to find or create the app |
| `install_experience` | Installation context: `system` or `user` |
| `logo_file` | Icon inside the application directory |
| `assignment_target` | `AllDevices`, `AllUsers`, `Group`, or empty to skip assignment |
| `assignment_intent` | `required`, `available`, or `uninstall` |

The shared workflows also support inputs for the setup file, display description, publisher, install and uninstall commands, and detection script. Review the `workflow_call` inputs in the applicable shared workflow before adding them to a customer entry workflow.

## Publish and Verify

1. Commit the application changes to the branch configured by the customer entry workflow, or select that workflow in **Actions** and run it manually.
2. Open the workflow run and confirm the packaging and Microsoft Graph authentication steps complete successfully.
3. In the Intune admin center, open **Apps** > **Windows** and verify the app, package, and assignment.

## Security Guidance

Prefer OIDC for new deployments. It avoids a stored client secret and ties token issuance to the specific GitHub repository and branch configured in the Entra federated credential. Limit write access to `main`, protect it with pull requests and review requirements, and scope Entra app permissions to the minimum required for Intune automation.

When using a client secret, store it only as a GitHub Actions secret, set a short expiration, rotate it on a schedule, and revoke it immediately if it is exposed.
