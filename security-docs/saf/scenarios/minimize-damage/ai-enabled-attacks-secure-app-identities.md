---
title: Secure app identities | Microsoft Learn
description: Steps to secure app registrations, service principals and managed identities, and the permissions, owners and credentials attached to them.
canonicalUrl: https://learn.microsoft.com/en-us/security/saf/scenarios/minimize-damage/ai-enabled-attacks-secure-app-identities
platformId: 6218aeb2-4c56-00fb-0bae-2c52fc2621af
locale: en-us
uhfHeaderId: MSDocsHeader-Security
page_type: conceptual
breadcrumb_path: /security/breadcrumb/toc.json
feedback_system: Standard
feedback_help_link_type: ''
ms.author: mas
author: rayne-wiselman
ms.service: security
ms.topic: how-to
ms.date: 2026-12-15T00:00:00Z
document_id: 580cd981-2db8-7a63-5891-901d56c1c4cd
document_version_independent_id: 580cd981-2db8-7a63-5891-901d56c1c4cd
original_content_git_url: https://github.com/MicrosoftDocs/security-pr/blob/live/security-docs/saf/scenarios/minimize-damage/ai-enabled-attacks-secure-app-identities.md
site_name: Docs
depot_name: MSDN.security-docs
schema: Conceptual
toc_rel: ../../../zero-trust/toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.security-docs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_url: ''
asset_id: saf/scenarios/minimize-damage/ai-enabled-attacks-secure-app-identities
moniker_range_name: ''
source_path: security-docs/saf/scenarios/minimize-damage/ai-enabled-attacks-secure-app-identities.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/security/blob/main/security-docs/saf/scenarios/minimize-damage/ai-enabled-attacks-secure-app-identities.md
---

# Secure app identities

Work through this guide from top to bottom, with your Microsoft team if you have one.

Important

AI is increasing the speed and scale of attacks, so this guidance can change quickly as we learn from new incidents. Act on it now, and check the date on this page each time you return.

Control numbers: each control in this guide has a number in square brackets (for example, [03.26]). Each point under a control adds a further number ([03.26.1]), and each level further in adds another. Notes, limits and links that add to the point above have no number of their own. You can quote these numbers in your own notes and in questions to Microsoft.

| Scope | Source | How to read this |
| --- | --- | --- |
| App registrations, enterprise apps (service principals) and managed identities, plus the permissions, owners and credentials attached to them.Out of scope: Microsoft Entra Agent ID agent identities and agent identity blueprints (generally available). Blueprints hold credentials like app registrations and need the same controls, but they’re covered separately. | [Quickly put basic security defenses in place against AI-enabled attacks](ai-enabled-attacks-tactical), and Microsoft Threat Intelligence, Threat actors use agentic AI tooling to find and abuse exposed secrets (5 November 2026), linked under What responders have observed. | Each point gives the target state in bold and a Check line saying where to look. Licensing, preview status, defaults and dates were recorded in December 2026; check the linked Microsoft Learn articles before you act. Attacker activity is summarized as defender observations only. |

**[03.01]** Weigh each recommendation against your organization's policies and practices. If a recommendation isn't practical, record that and move on. If a recommendation needs an exception, or local regulations require a different approach, weigh the risk of the exception against its benefit, and record the exception, its reason, and the accepted risk. This guidance isn't legal advice.

Features marked preview are subject to the Supplemental Terms of Use for Microsoft Azure Previews and might change before general availability. See: [Supplemental Terms of Use for Microsoft Azure Previews](https://azure.microsoft.com/support/legal/preview-supplemental-terms/)

## What responders have observed

These observations come from Microsoft incident response work and the Microsoft Threat Intelligence post. They explain why the controls below matter; they don't describe how to carry out the activity.

- **Exposed client secrets give attackers initial access.** They're easy for threat actors to find: leaked publicly, committed to Git, hard-coded in apps, or even served in JavaScript from websites. Agentic tooling (AI agents that run attack steps automatically) tries them at machine speed. In one campaign, Microsoft Threat Intelligence saw an agent sign in successfully as dozens of applications.
- **A stolen credential yields whatever the app was granted.** An app signing in as itself gets a token which carries all of its application permissions. There's no user and no multifactor authentication (MFA). Grants seen in use include User.ReadWrite.All and Mail.Send.
- **Popular third-party apps are the main target** (HR, identity management, code management, and similar). That target list includes vendor-owned, multitenant apps. Each customer tenant has its own service principal and grants. But the credential sits on the vendor's app registration and works in all of them, so one stolen credential gets a token in every tenant that consented to the app.
- **Activity then moves into Azure.** Responders see the app's Azure roles used to read **Key Vaults** and **Storage**, through calls to Azure Resource Manager, Azure Resource Graph, and Microsoft Graph made with curl and Python clients. The secrets found there are then used to take data out. The Microsoft Threat Intelligence post also names App Service settings, connection strings and publishing credentials, Azure Kubernetes Service (AKS) cluster credentials, Foundry Tools (formerly Azure AI services) keys, virtual machine (VM) Run Command, and secrets stored in Azure DevOps. Each needs its own control. Source: [Threat actors use agentic AI tooling to find and abuse exposed secrets (Microsoft Security blog)](https://www.microsoft.com/en-us/security/blog/2026/11/05/threat-actors-use-agentic-ai-tooling-to-find-and-abuse-exposed-secrets/)
- Microsoft has seen an AI agent go from scanning GitHub for exposed secrets to exfiltrating data from Azure Key Vault in five minutes.
- **Initial access is mostly through client secrets.** Certificates are just as useful to an attacker and keep working once stolen. Certificates with private keys are often stored in Key Vault, so a vault an attacker can read exposes them too.

## Quick wins (day 1)

Each action takes less than a day and needs no new license unless noted. The rest of the page is reference material.

- **[03.02] Turn on the app logs.** Send ServicePrincipalSignInLogs, ManagedIdentitySignInLogs, AuditLogs and MicrosoftGraphActivityLogs to a Log Analytics workspace (see Logging). Logs aren't retroactive. Microsoft Graph activity logs need Microsoft Entra ID P1 or P2. Learn: [Integrate Microsoft Entra logs with Azure Monitor logs](/en-us/entra/identity/monitoring-health/howto-integrate-activity-logs-with-azure-monitor-logs)
- **[03.03]** Stop users registering apps and creating tenants (see Tenant settings and crown-jewel apps). Learn: [Restrict member users' default permissions in Microsoft Entra ID](/en-us/entra/fundamentals/users-default-permissions)
- **[03.04]** Restrict user consent to verified publishers, or turn it off, and turn on the admin consent workflow (see Tenant settings and crown-jewel apps). Learn: [Configure how users consent to applications](/en-us/entra/identity/enterprise-apps/configure-user-consent)
- **[03.05] Find your crown-jewel apps.** Flag Critical permissions and Azure Owner or User Access Administrator roles, and give each app two accountable owners (see Triage).
- **[03.06]** Rotate any secret found in code first, then remove it, and turn on secret scanning with push protection (see [Secure identity stores and systems](ai-enabled-attacks-secure-identity-stores-and-systems)). Learn: [Configure GitHub Advanced Security for Azure DevOps](/en-us/azure/devops/repos/security/configure-github-advanced-security-features)
- **[03.07]** Check that Block foreign service principal credentials is on, and block password addition for new apps with the created-after date (see Credentials and app policies). Learn: [Restrictions on service principal credentials in Microsoft Entra ID](/en-us/entra/identity-platform/service-principal-credential-restrictions)
- **[03.08]** Block workload identities from known-malicious addresses that Microsoft Threat Intelligence publishes (see What responders have observed, and Workload ID Premium and Conditional Access). Needs Microsoft Entra Workload ID Premium. Learn: [Conditional Access for workload identities](/en-us/entra/identity/conditional-access/workload-identity)
- **[03.09] Turn on app governance if you have Microsoft Defender for Cloud Apps.** It needs 90 days of data before it can flag unused permissions (see App governance). Learn: [Turn on app governance for Microsoft Defender for Cloud Apps](/en-us/defender-cloud-apps/app-governance-get-started)

## How app tokens behave

These facts about app tokens decide how long an attacker keeps access after you act, and shape the response steps:

- **An app-only access token is valid for a random 60–90 minutes by default** (75 on average), and there's no refresh token. Learn: [Access tokens in the Microsoft identity platform](/en-us/entra/identity-platform/access-tokens)
- **Managed identity tokens are cached for around 24 hours**. The Azure infrastructure caches them per resource, so changes to a managed identity's group or role membership can take hours to take effect, and you can't force a new token. Learn: [Managed identity best practice recommendations](/en-us/entra/identity/managed-identities-azure-resources/managed-identity-best-practice-recommendations)
- **Nothing revokes a token once it's issued.** Disabling the app, removing or rotating its credentials, and Conditional Access are only checked when a token is *issued*. A token an attacker already holds keeps working until it expires.
- **A token lifetime policy may stretch that window**, tenant-wide or per app, up to one day. Learn: [Configurable token lifetimes in the Microsoft identity platform](/en-us/entra/identity-platform/configurable-token-lifetimes)
- **Continuous access evaluation (CAE) typically won't apply.** CAE can cut a token off when the service principal is disabled, deleted or at high risk, but only for Microsoft Graph, only for single-tenant apps, and only if the caller asks for a CAE token (the cp1 client capability). An attacker's client won't ask for one, so assume CAE gives no protection here. Learn: [Continuous access evaluation for workload identities](/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation-workload)
- **Once you disable an app, assume the attacker keeps access for up to 90 minutes after its last token was issued**, or longer if a lifetime policy applies. Service principal sign-in logs show when that was, if you collect them. If the app requests CAE tokens (cp1 capability), they last up to 24 hours. Microsoft Graph rejects them as soon as the service principal is disabled, but other resources keep honoring them until they expire. For a managed identity, allow up to 24 hours. Anything already taken, such as storage keys, shared access signature (SAS) tokens, Key Vault secrets or publishing credentials, keeps working regardless of the token window (see Response).

## Process outline

1. **Turn on logging first** (see Detection section). Logs aren't retroactive.
2. **Enumerate apps**: app registrations, enterprise apps, and managed identities (portal, or Microsoft Graph PowerShell and Azure Resource Graph).
3. **Understand what each one can do**: API permissions, Microsoft Entra roles, Azure roles, owners, and credentials. How you do this depends on whether app governance and Microsoft Entra Workload ID Premium are available. See *Understand app permissions*.
4. **Find the risky ones**: the highly privileged, the dormant, and the badly configured (no owner, secrets instead of certificates, credentials that never expire, third-party apps with broad grants). Use app governance, the risky permissions in *Triage*, or both.
5. **Fix**: cut permissions, change credentials, block, or remove. Before disabling the app, check its recent sign-ins, owners, and downstream dependencies, and agree on rollback (see Response).
6. **Contain what's left**: Conditional Access for workload identities, app management policies, and alerts.

## Understand app permissions

**[03.10]** An app's real privilege is the sum of everything below. Review every item, not only the first.

- **[03.11] Application permissions** (app roles). The app acts as itself, usually across the whole tenant. This is what a stolen secret unlocks, and what appears in the token's roles claim.
- **[03.12] Delegated permissions** (scopes). The app acts for a signed-in user and can't exceed that user's access. Admin consent (consentType = AllPrincipals) applies to every user.
- **[03.13] Microsoft Entra roles** assigned to the service principal, for example Application Administrator or Global Administrator.
- **[03.14] Azure roles** on management groups, subscriptions, resource groups, and resources. This is the Azure pivot: Owner, Contributor, User Access Administrator, and Key Vault and Storage roles.
- **[03.15] Permissions inside other services** that Microsoft Entra doesn't show: Exchange Online role-based access control (RBAC) for Applications, SharePoint Sites.Selected grants, Azure DevOps, and third-party SaaS.
- **[03.16] Owners.** Owners of the app registration or service principal can add credentials, so an owner is as privileged as the app. Apps can own other apps.
- **[03.17] Credential holders:**
    - **[03.17.1]** For an app registered in your tenant, you do, or whoever you gave the secret to (for example a SaaS integration).
    - **[03.17.2]** For a multitenant app, the vendor does: you can't rotate them, only limit the grants and disable the app.
    - **[03.17.3]** For an app or user-assigned managed identity with a federated credential, whoever can produce a matching token does: for example, anyone who can run a workflow in the GitHub repository and branch named in the credential's subject. Learn: [Configure an app to trust an external identity provider](/en-us/entra/workload-id/workload-identity-federation-create-trust)
    - **[03.17.4]** For a user-assigned managed identity, anyone who can attach it to compute (Managed Identity Operator, or Contributor on a VM or App Service) or add a federated credential to it.

### Triage

- **[03.18]**Critical: can take over the tenant.
    - **[03.18.1]** RoleManagement.ReadWrite.Directory
    - **[03.18.2]** AppRoleAssignment.ReadWrite.All (can grant itself any permission)
    - **[03.18.3]** Application.ReadWrite.All (can add credentials to any app and act as it)
    - **[03.18.4]** Directory.ReadWrite.All
    - **[03.18.5]** Policy.ReadWrite.ConditionalAccess
    - **[03.18.6]** Policy.ReadWrite.AuthenticationMethod
    - **[03.18.7]** Policy.ReadWrite.PermissionGrant
    - **[03.18.8]** UserAuthenticationMethod.ReadWrite.All
    - **[03.18.9]** Domain.ReadWrite.All
    - **[03.18.10]** PrivilegedAccess.ReadWrite.\*
    - **[03.18.11]** RoleAssignmentSchedule.ReadWrite.Directory
    - **[03.18.12]** DelegatedPermissionGrant.ReadWrite.All (can grant itself delegated permissions for every user)
    - **[03.18.13]** Policy.ReadWrite.ApplicationConfiguration (can turn off app management policies)
    - **[03.18.14]** Policy.ReadWrite.CrossTenantAccess
    - **[03.18.15]** RoleEligibilitySchedule.ReadWrite.Directory
    - **[03.18.16]** PrivilegedAssignmentSchedule.ReadWrite.AzureADGroup and PrivilegedEligibilitySchedule.ReadWrite.AzureADGroup (PIM for Groups)
    - **[03.18.17]** Organization.ReadWrite.All (includes certificate-based authentication settings)
    - **[03.18.18]** Exchange.ManageAsApp together with an Exchange administrator role
    - **[03.18.19]** any Entra role marked PRIVILEGED Learn: [Microsoft Entra built-in roles](/en-us/entra/identity/role-based-access-control/permissions-reference)
    - **[03.18.20]** Owner, User Access Administrator or Role Based Access Control Administrator in Azure.
- **[03.19]**High: can read, change, or send data at scale, or harvest secrets.
    - **[03.19.1]** Mail.\*
    - **[03.19.2]** Files.\*
    - **[03.19.3]** Sites.\*
    - **[03.19.4]** Notes.\*
    - **[03.19.5]** User.ReadWrite.All
    - **[03.19.6]** Group.ReadWrite.All and GroupMember.ReadWrite.All (Critical if any group holds Azure roles, app assignments, or Conditional Access exclusions)
    - **[03.19.7]** Application.ReadWrite.OwnedBy (can add credentials to apps it owns)
    - **[03.19.8]** Exchange Online and SharePoint Online app roles
    - **[03.19.9]** Key Vault data roles
    - **[03.19.10]** Contributor or Storage Account Contributor (both can read storage account keys)
    - **[03.19.11]** Virtual Machine Contributor (Run Command), Website Contributor (App Service settings and publishing credentials), Azure Kubernetes Service Cluster Admin and Cluster User roles, Cognitive Services Contributor (lists keys) and Automation Contributor
- **[03.20] Everything else**: review in the normal cycle.
- **[03.21]** Critical and high apps need named owners, no client secrets, Conditional Access where it applies, and alerting.

### What you can see, by license

Coverage as of December 2026. Usage & insights and Microsoft Graph activity logs need Microsoft Entra ID P1 or P2.

| To find… | Entra ID P1/P2, no add-on | With app governance | With Workload ID Premium |
| --- | --- | --- | --- |
| Each app's permissions, roles, and owners | Portal one app at a time, or script it with Microsoft Graph PowerShell | Privilege level and permissions for every non-Microsoft app | No additional coverage |
| Permissions an app doesn't use | Compare grants with Graph activity logs yourself | *In use* / *not in use* per permission (90 days) | No additional coverage |
| Unused apps and credentials | Usage & insights reports (P1/P2) | App hygiene policies (Unused app policy not available as of December 2026; credential policies need Workload ID Premium) | Entra recommendations, plus credential hygiene in app governance |
| Azure roles held by apps | Azure Resource Graph | Not covered | Access reviews of service principals (also needs Microsoft Entra ID P2 or ID Governance) |
| Signs of compromise | Alerts you build on the logs | Built-in threat detections (alert only) | Risky workload identities, in full detail |
| Stopping a compromised app | Disable it | Disable it, manually or by policy | Block on location or risk with Conditional Access (single-tenant apps only) |

Defender for Cloud isn't in the table: with the Defender Cloud Security Posture Management (CSPM) plan it adds Azure role coverage for apps and managed identities. See With Defender for Cloud.

#### Without add-on licenses

With Microsoft Entra ID P1 or P2 and no add-on licenses, you can see everything, but you collect it yourself and it's only point-in-time.

- **[03.22]**One app at a time, in the portal. Suitable for crown-jewel apps; too slow for a whole tenant.
    - **[03.22.1]** Microsoft Entra admin center &gt; Enterprise apps &gt; *app* &gt; Permissions (*Admin consent* and *User consent* tabs) and Owners; App registrations &gt; *app* &gt; Certificates & secrets. Learn: [Review permissions granted to enterprise applications](/en-us/entra/identity/enterprise-apps/manage-application-permissions)
    - **[03.22.2]** Roles & admins &gt; *role* &gt; Assignments lists service principals alongside users. For Azure: *scope* &gt; Access control (IAM) &gt; Role assignments.
- **[03.23]** The whole tenant, scripted (read-only): application permissions and Entra roles with Microsoft Graph PowerShell, Azure roles with Azure Resource Graph. Then flag matches against the risky permissions in *Triage*.
    - **[03.23.1]** Also check: delegated grants made for every user (Get-MgOauth2PermissionGrant -All, where ConsentType is AllPrincipals); owners (Get-MgApplicationOwner, Get-MgServicePrincipalOwner); and credentials (PasswordCredentials and KeyCredentials on both objects, plus Get-MgApplicationFederatedIdentityCredential).
    - **[03.23.2]** Investigate any credential on a service principal rather than its app registration. It's a common way for an attacker to keep access (persistence).
- **[03.24]**Check whether each app is used:
    - **[03.24.1]** Last activity per app and per credential: Entra ID &gt; Monitoring & health &gt; Usage & insights &gt; *Service principal sign-in activity* and *Application credential activity* (preview, needs P1 or P2). Learn: [Usage and insights report in Microsoft Entra ID](/en-us/entra/identity/monitoring-health/concept-usage-insights-report)
    - **[03.24.2]** What it actually calls: MicrosoftGraphActivityLogs records every Graph request with the app, IP address, user agent, URI and the roles in its token. Compare a month of calls with the grants. Needs P1 or P2 and a diagnostic setting, and only covers Graph. Learn: [Access Microsoft Graph activity logs](/en-us/graph/microsoft-graph-activity-logs-overview)
- **Limits:** no privilege scoring, no usage per permission and no alerting unless you build them. Re-run monthly.

#### With app governance (Defender for Cloud Apps)

- **[03.25]** Turn it on now, even if you won't act on it yet. It needs 90 days of data before it can flag unused permissions, and needs a Defender for Cloud Apps license. See *App governance*under Protection.
    - **[03.25.1]** Once initialized, it can show, sort and filter immediately useful information, even without the learning period.
- **[03.26]** For every non-Microsoft OAuth app, including third-party multitenant apps, it shows: privilege level (Microsoft's own classification); whether each permission is in use (90 days); data accessed (30 days); publisher verification; last use; Entra roles held; and a risk score. Learn: [OAuth app visibility and insights](/en-us/defender-cloud-apps/app-governance-visibility-insights-overview)
    - **[03.26.1]** Check: Microsoft Defender portal &gt; Cloud apps &gt; App governance. Filter to High privilege, then look for permissions not in use.
- **[03.27]** Hunt across apps with the OAuthAppInfo table in advanced hunting (preview). Learn: [OAuthAppInfo table in advanced hunting](/en-us/defender-xdr/advanced-hunting-oauthappinfo-table)
- **Gaps:** no Microsoft first-party apps, no managed identities and no Azure roles. Use Microsoft Graph PowerShell and Azure Resource Graph for those.

#### With Workload ID Premium

Workload ID Premium is mostly about *controlling* app sign-ins (see *Workload ID Premium and Conditional Access*), but it also adds:

- **[03.28]** Full detail in Microsoft Entra ID Protection &gt; Risky workload identities. Without the license you still get the detections, with limited detail. They include *Leaked Credentials*, *Suspicious Sign-ins*, *Anomalous service principal activity*, *Microsoft Entra threat intelligence* and *Suspicious API Traffic* (abnormal Graph traffic or directory enumeration). They cover single-tenant and multitenant apps, but not managed identities. Learn: [Securing workload identities with Microsoft Entra ID Protection](/en-us/entra/id-protection/concept-workload-identity-risk)
- **[03.29]** Microsoft Entra recommendations (preview): Remove unused applications, Remove unused credentials from applications and Renew expiring application credentials. Learn: [What are Microsoft Entra recommendations?](/en-us/entra/identity/monitoring-health/overview-recommendations)
- **[03.30]** Access reviews of service principals in privileged Entra and Azure roles (also needs Microsoft Entra ID P2 or ID Governance). Learn: [Create an access review of Azure resource and Microsoft Entra roles in PIM](/en-us/entra/id-governance/privileged-identity-management/pim-create-roles-and-resource-roles-review)
- **[03.31]** App governance's credential hygiene policies (unused and expiring credentials). Learn: [Secure OAuth apps with app hygiene features](/en-us/defender-cloud-apps/app-governance-secure-apps-app-hygiene-features)

#### With Defender for Cloud

- **[03.32]** Turn on Permissions Management (cloud infrastructure entitlement management, CIEM) in the Defender CSPM plan settings. It assesses service principals and managed identities in Azure, with recommendations such as *Azure overprovisioned identities should have only the necessary permissions* and *Permissions of inactive identities in your Azure subscription should be revoked*. This is the paid Defender CSPM plan (it also covers Amazon Web Services (AWS) and Google Cloud (GCP) identities). Learn: [Enable cloud infrastructure entitlement management (CIEM) in Defender for Cloud](/en-us/azure/defender-for-cloud/enable-permissions-management)

## Protection

### Tenant settings and crown-jewel apps

- **[03.33] Turn on the logs you need** before you change anything. See Detection. Without service principal sign-in logs you can't tell when an attacker's last token was issued, or what it reached. Source: [Threat actors use agentic AI tooling to find and abuse exposed secrets (Microsoft Security blog)](https://www.microsoft.com/en-us/security/blog/2026/11/05/threat-actors-use-agentic-ai-tooling-to-find-and-abuse-exposed-secrets/)
- **[03.34]**Stop users registering apps or creating tenants.
    - **[03.34.1] Check:** Entra admin center &gt; Users &gt; User settings. Users can register applications = **No** and Restrict non-admin users from creating tenants = **Yes**. Learn: [Restrict member users' default permissions in Microsoft Entra ID](/en-us/entra/fundamentals/users-default-permissions)
    - **[03.34.2]** Graph: authorizationPolicy.defaultUserRolePermissions.allowedToCreateApps = false and allowedToCreateTenants = false.
- **[03.35]**Restrict user consent and grant admin consent sparingly.
    - **[03.35.1] Check:** Enterprise apps &gt; Consent and permissions &gt; User consent settings = **Do not allow user consent**, or *Allow user consent for apps from verified publishers, for selected permissions* with only low-risk permissions classified. Learn: [Configure how users consent to applications](/en-us/entra/identity/enterprise-apps/configure-user-consent); [Configure permission classifications](/en-us/entra/identity/enterprise-apps/configure-permission-classifications)
    - **[03.35.2] Check:** Group owner consent is **off**. Group owner consent is now managed with app consent policies for group owners: confirm that none allows group owners to consent. Learn: [Manage app consent policies for group owners](/en-us/entra/identity/enterprise-apps/manage-group-owner-consent-policies)
    - **[03.35.3]** Admin consent requests (Enterprise apps &gt; Consent and permissions &gt; Admin consent settings &gt; *Users can request admin consent to apps they are unable to consent to*) should be on. Microsoft Learn recommends the admin consent workflow when user consent is restricted, so users have a sanctioned path instead of workarounds. Name reviewers who triage requests, and decline anything in the Critical or High triage groups until it has had a security review. Learn: [Configure the admin consent workflow](/en-us/entra/identity/enterprise-apps/configure-admin-consent-workflow)
- **[03.36] Review your most critical ("crown jewel") apps.** That means anything in the *Critical* or *High*triage groups above: a risky Graph permission, an Entra directory role, or Owner / User Access Administrator / Key Vault data roles in Azure.
    - **[03.36.1] Confirm owners.** Every app has at least two accountable owners, all current staff, and no other owners. App owners can add credentials, so an owner is effectively as privileged as the app.
    - **[03.36.2] Cut permissions** to what the app actually uses.
    - **[03.36.3] Replace client secrets** with a managed identity (Azure-hosted), workload identity federation (GitHub, Azure DevOps, Kubernetes, other clouds), or, as the least preferred option, a certificate. A certificate sitting in a Key Vault that an attacker can read is no better than a secret. Learn: [Configure an app to trust an external identity provider](/en-us/entra/workload-id/workload-identity-federation-create-trust)
    - **[03.36.4] Harden federated credentials.** A federated credential with a broad subject carries the same risk as a leaked secret. Bind GitHub credentials to a specific repository and environment with required reviewers, not any branch or pull request. Avoid wildcard (flexible) subjects. Review federated credentials on user-assigned managed identities as well as apps. Learn: [Flexible federated identity credentials (preview)](/en-us/entra/workload-id/workload-identities-flexible-federated-identity-credentials)
    - **[03.36.5] Have a credential replacement plan for each one**: who rotates it, how, and what breaks. Confirm application ownership, downstream dependencies, service impact and rollback procedures before removing permissions or rotating credentials.
- **[03.37] Treat app-administration roles as privileged.***Application Administrator* and *Cloud Application Administrator* can add credentials to *any* app. Learn: [Microsoft Entra built-in roles](/en-us/entra/identity/role-based-access-control/permissions-reference)
    - **[03.37.1] Check:** Privileged Identity Management (PIM) and the phishing-resistant admin policy in [Secure high-privilege accounts](ai-enabled-attacks-secure-high-privilege-accounts) cover these roles. Learn: [What is Microsoft Entra Privileged Identity Management?](/en-us/entra/id-governance/privileged-identity-management/pim-configure)

### Reduce permissions

- **[03.38] Prefer delegated over application permissions**, and challenge broad grants that vendors or internal developers ask for.
    - **[03.38.1] Check:** Enterprise apps &gt; *app* &gt; Permissions. Application permissions in the Critical or High triage groups need a documented owner and justification. Learn: [Review permissions granted to enterprise applications](/en-us/entra/identity/enterprise-apps/manage-application-permissions)
- **[03.39] Ask vendors to justify third-party grants.** A vendor's multitenant app is only as safe as the vendor's handling of its credential, and whatever you grant it is what an attacker gets. Ask what each application permission is for and how the credential is protected, and prefer scoped or delegated access.
- **[03.40]**Scope application permissions to the data they need where the service supports it.
    - **[03.40.1]** Exchange Online: use RBAC for Applications (it replaces Application Access Policies) so a Mail.\* app only reaches specific mailboxes: New-ServicePrincipal, New-ManagementScope, New-ManagementRoleAssignment -App &lt;id&gt; -Role "Application Mail.Read" -CustomResourceScope &lt;scope&gt;, then Test-ServicePrincipalAuthorization. **Then remove the tenant-wide Mail.\* grant in Entra**, or the scoping achieves nothing. Scoped assignments take 30 minutes to 2 hours to apply, so confirm the app still works before you remove the Entra grant. Learn: [Role Based Access Control for Applications in Exchange Online](/en-us/exchange/permissions-exo/application-rbac)
    - **[03.40.2]** SharePoint/OneDrive: use Sites.Selected instead of Sites.Read.All or Files.Read.All. Consent alone gives no access; grant each site with POST /sites/{site-id}/permissions. To scope below site level, use Lists.SelectedOperations.Selected, ListItems.SelectedOperations.Selected, or Files.SelectedOperations.Selected. Granting site permissions needs Sites.FullControl.All (app-only) or a SharePoint Administrator (delegated), so keep the app that grants them separate and tightly controlled. Learn: [Overview of Selected permissions in OneDrive and SharePoint](/en-us/graph/permissions-selected-overview)
- **[03.41]**Cut Azure roles held by apps and managed identities.
    - **[03.41.1]** No Owner, User Access Administrator, or Role Based Access Control Administrator at subscription scope or above. Contributor only where it's needed: Contributor and Storage Account Contributor can both read storage account keys.
    - **[03.41.2] Don't give service principals Key Vault Administrator, Key Vault Secrets Officer, or Key Vault Secrets User broadly.** Assign at vault scope, to the app that owns the vault. On vaults still using access policies, Contributor or Key Vault Contributor can grant itself access to secrets. See [Secure identity stores and systems](ai-enabled-attacks-secure-identity-stores-and-systems). Learn: [Azure RBAC vs. access policies for Key Vault](/en-us/azure/key-vault/general/rbac-access-policy)
    - **[03.41.3]** After confirming no workload or pipeline still uses keys, publishing credentials, or local accounts, turn off key-based and local access where the service allows it, so an Azure role alone can't harvest a key: disableLocalAuth on Foundry Tools (formerly Azure AI services), basic authentication publishing credentials off on App Service, and local accounts disabled on Azure Kubernetes Service (AKS). Learn: [Disable local authentication in Foundry Tools](/en-us/azure/ai-services/disable-local-auth)
        - Learn: [Disable basic authentication in Azure App Service deployments](/en-us/azure/app-service/configure-basic-auth-disable)
        - Learn: [Manage local accounts with Microsoft Entra integration in AKS](/en-us/azure/aks/local-accounts)
    - **[03.41.4] Check:** Azure Resource Graph, filtered to these roles, returns only assignments you can justify.
    - **[03.41.5] Check:** on vaults that still use access policies, no service principal has access you can't justify. Move those vaults to the Azure RBAC permission model: first create equivalent role assignments for each principal that still needs access, then switch the vault and test. Learn: [Migrate to Azure role-based access control from access policies](/en-us/azure/key-vault/general/rbac-migration)
- **[03.42]**Require assignment for sensitive enterprise apps.
    - **[03.42.1] Check:** Enterprise apps &gt; *app* &gt; Properties &gt; *Assignment required?* = **Yes**, so only assigned users can get tokens. Learn: [Properties of an enterprise application](/en-us/entra/identity/enterprise-apps/application-properties)

### Credentials and app policies

- **[03.43] Find secrets in code and stop new ones being committed.** This issue is the root cause in the Microsoft Threat Intelligence post. Source: [Threat actors use agentic AI tooling to find and abuse exposed secrets (Microsoft Security blog)](https://www.microsoft.com/en-us/security/blog/2026/11/05/threat-actors-use-agentic-ai-tooling-to-find-and-abuse-exposed-secrets/)
    - **[03.43.1] Check:** GitHub secret scanning and push protection are on for every repository, GitHub Secret Protection for Azure DevOps is on for Azure DevOps repos, and Defender for Cloud DevOps security is connected to both. Learn: [Configure GitHub Advanced Security for Azure DevOps](/en-us/azure/devops/repos/security/configure-github-advanced-security-features); [Overview of Microsoft Defender for Cloud DevOps security](/en-us/azure/defender-for-cloud/defender-for-devops-introduction)
    - **[03.43.2]** Treat any secret found as compromised: rotate it first, then remove it from the code. Deleting the commit isn’t remediation; the credential works until it’s rotated.
    - **[03.43.3]** Move the apps that own them off secrets (managed identity, workload identity federation, or certificates). Learn: [Migrate applications away from secret-based authentication](/en-us/entra/identity/enterprise-apps/migrate-applications-from-secrets)
- **[03.44] Set up Microsoft Entra application management policies.** They're now in the portal (Entra ID &gt; Enterprise apps &gt; Application policies) as well as Graph. Learn: [Configure restrictions on how applications can be configured](/en-us/entra/identity/enterprise-apps/configure-app-management-policies)
    - Prerequisites: Security Administrator plus Cloud Application Administrator or Application Administrator, or Global Administrator. The Workload ID FAQ lists app management policies as a free feature (December 2026), so they don't need Workload ID Premium.
    - **[03.44.1]** Turn on Block password addition (or Restrict max password lifetime if secrets must stay), Block custom passwords, Restrict max certificate lifetime, and Block multitenant applications unless you publish multitenant apps.
    - **[03.44.2] Check *Block foreign service principal credentials* is on**, and leave it on. It stops credentials being added to a third-party app's service principal in your tenant, a common persistence technique. Learn: [Restrictions on service principal credentials in Microsoft Entra ID](/en-us/entra/identity-platform/service-principal-credential-restrictions)
        - **[03.44.2.1]** Microsoft started enabling this by default on 7 December 2026, gradually, so confirm rather than assume. The rollout only turns on Block foreign service principal credentials (not Block service principal credentials) and doesn’t remove existing credentials. It can block a vendor process that adds credentials to its service principal in customer tenants.
    - **[03.44.3]** Consider *Block service principal credentials* too, since credentials belong on the app registration. Find any service principals that legitimately hold credentials first (for example, SAML single sign-on apps, which keep their signing certificates on the service principal), and exclude them.
    - **[03.44.4] Check** (Graph): Get-MgPolicyDefaultAppManagementPolicy (GET /policies/defaultAppManagementPolicy): isEnabled = true. applicationRestrictions and servicePrincipalRestrictions contain passwordAddition, customPasswordAddition and symmetricKeyAddition (state enabled), or passwordLifetime if secrets must stay. asymmetricKeyLifetime has maxLifetime = P180D (180 days; this is an example, so match it to your certificate rotation). For service principal credentials, also check servicePrincipalRestrictions.credentials: foreignServicePrincipalCredentialAddition (state enabled) and, if you use it, credentialAddition. Learn: [Get tenantAppManagementPolicy (Microsoft Graph)](/en-us/graph/api/tenantappmanagementpolicy-get)
    - **[03.44.5]** Use the *created after* date (restrictForAppsCreatedAfterDateTime) to apply restrictions to new apps first, then bring existing apps in once their owners are ready. Save a copy of the current policy before you change it.
    - **[03.44.6]** Restrict certificates to those issued by your own certificate authorities (CAs) with trustedCertificateAuthority (Graph only), and consider the identifier URI restrictions on the same policy.
- **[03.45] Turn on the app instance property lock for apps you own** (App registrations &gt; *app* &gt; Authentication &gt; *App instance property lock*). It stops credentials being added to the app's service principals. It's on by default for apps created since June 2026; older apps need it set. Choose all properties unless the app needs signing (SAML) or token-encryption keys set on its service principals. Learn: [How to configure app instance property lock for your applications](/en-us/entra/identity-platform/howto-configure-app-instance-property-locks)
    - **[03.45.1] Check** (Graph): servicePrincipalLockConfiguration on apps created before June 2026 has isEnabled and allProperties set to true.
- **[03.46] Keep app access tokens at the default lifetime.**A longer lifetime is a longer window for a stolen token.
    - **[03.46.1] Check:** Get-MgPolicyTokenLifetimePolicy returns no policy that raises AccessTokenLifetime, either tenant-wide (IsOrganizationDefault = True) or assigned to apps (Get-MgPolicyTokenLifetimePolicyApplyTo -TokenLifetimePolicyId &lt;id&gt;, and each service principal's tokenLifetimePolicies). Learn: [Configurable token lifetimes in the Microsoft identity platform](/en-us/entra/identity-platform/configurable-token-lifetimes)
- **[03.47] Limit who can change secrets**: keep app owners to named accountable people, and keep *Application / Cloud Application Administrator* assignments minimized and just-in-time. Learn: [What is Microsoft Entra Privileged Identity Management?](/en-us/entra/id-governance/privileged-identity-management/pim-configure)
- **[03.48] Remove unused and expired credentials.**No app should hold more than one active credential, except during a rotation.
    - **[03.48.1] Check:** App registrations &gt; *app* &gt; Certificates & secrets, and Federated credentials.
    - **[03.48.2]** Usage & insights &gt; *Application credential activity* shows when each credential was last used. Learn: [Usage and insights report in Microsoft Entra ID](/en-us/entra/identity/monitoring-health/concept-usage-insights-report)
- **[03.49] Plan regular, non-emergency rotation** so that rotating credentials during an incident is a rehearsed procedure.

### Workload ID Premium and Conditional Access

- **[03.50] Get Microsoft Entra Workload ID Premium.** It's a separate license, not part of Microsoft Entra ID P1 or P2. Learn: [Frequently asked questions about Microsoft Entra Workload ID](/en-us/entra/workload-id/workload-identities-faqs)
    - **[03.50.1]** The Workload ID FAQ says one license in the tenant unlocks the features for all workload identities, and that only workload identities eligible for premium features require licensing.
    - **[03.50.2]** Full risk detail in ID Protection and access reviews of service principals also need it; access reviews also need Microsoft Entra ID P2. For pricing, see the Workload ID FAQ linked above.
    - Trial: 90-day free trial (30 days in the Modern commerce channel) from the Workload ID page in the Microsoft Entra admin center. The trial isn't available in Azure Government clouds.
- **[03.51] Define named locations first** (Conditional Access &gt; Named locations). Limits: 195 named locations, 2,000 IP ranges each. Learn: [Conditional Access network assignment and named locations](/en-us/entra/identity/conditional-access/concept-assignment-network)
    - ***[03.51.1]*** *Corporate*: public IP ranges you own and your apps run from (data center egress, Azure NAT gateway and firewall addresses), marked trusted. Build each app's list from IPAddress in AADServicePrincipalSignInLogs.
        - **[03.51.1.1]** Azure-hosted workloads without fixed egress (App Service, Functions or Container Apps without VNet integration and a NAT gateway) use shared outbound IPs that change, and named locations accept only IP ranges or countries, not service tags. Route their egress through a NAT gateway or Azure Firewall before enforcing Policy 2 (allow crown-jewel apps only from known locations, below), or it breaks them. Include IPv6 ranges. Learn: [Configure Azure NAT Gateway integration for App Service](/en-us/azure/app-service/overview-nat-gateway-integration)
    - ***[03.51.2]*** *Known malicious*: attacker addresses from incidents and threat intelligence. Agentic infrastructure such as ARTEX keeps reusing addresses (see [Secure internet-facing applications](ai-enabled-attacks-secure-internet-facing-applications#what-responders-have-observed), What responders have observed); Microsoft Threat Intelligence publishes current addresses in its reports, such as the 5 November 2026 post linked under What responders have observed on this page. Block exact addresses, not autonomous system numbers (ASNs), and date each entry: these addresses are often cloud or virtual private server (VPS) addresses that get reused, so old entries can end up blocking something legitimate. Where an address is a Tor exit node, consider blocking Tor exit nodes for workload identities rather than one address.
- **[03.52]**Policy 1: block workload identities from known-malicious locations. It's unlikely to break anything, so do it first.
    - **[03.52.1] Check:** a Conditional Access policy with these settings: *Users or workload identities* = *Workload identities*; Include = your service principals (selected directly, or ServicePrincipalsInMyTenant in Graph); Target resources = *All resources*; Conditions &gt; Network (Locations) includes the malicious named location; Grant = **Block**.
    - **[03.52.2]** Assign service principals directly: policies assigned through groups aren't enforced for them.
    - **[03.52.3]** Block the same addresses for users with a user-scoped policy.
- **[03.53] Policy 2: allow crown-jewel apps only from known locations.** Network: include *Any location*, exclude the corporate named location, Grant = **Block**. Run in Report-only, check the results in *Service principal sign-ins*, then enforce app by app. Learn: [Conditional Access report-only mode](/en-us/entra/identity/conditional-access/concept-conditional-access-report-only)
    - **[03.53.1]** Some organizations block every app outside corporate locations. This option is the strongest option, but it is likely to block some legitimate traffic.
- **[03.54] Policy 3: block high-risk workload identities.** Conditions &gt; *Service principal risk* = High, Grant = **Block**. For example, a service principal that never called Microsoft Graph suddenly doing so raises its risk. Run in Report-only first, and use it in addition to named locations, not instead of them, until risk detection for apps matures. Learn: [Securing workload identities with Microsoft Entra ID Protection](/en-us/entra/id-protection/concept-workload-identity-risk)
- **[03.55] Know the gaps.** These policies only cover single-tenant apps registered in your tenant. **Managed identities, Microsoft apps, and third-party multitenant apps aren't covered**, including the stolen vendor credential case. For those, minimize grants, watch them (ID Protection and app governance still flag multitenant apps), and be ready to disable them; put managed identities in access reviews. Like all Conditional Access policies, these policies only act at the time of token issuance. Learn: [Conditional Access for workload identities](/en-us/entra/identity/conditional-access/workload-identity)

### App governance (Defender for Cloud Apps customers)

- **[03.56] Turn on app governance now.**It's available with a Microsoft Defender for Cloud Apps license; some billing regions are excluded.
    - **[03.56.1] Check:** Microsoft Defender portal &gt; Settings &gt; Cloud Apps &gt; App governance &gt; *Use app governance* is on, and Cloud apps &gt; App governance lists your apps.
    - **[03.56.2]** Allow up to 10 hours after turning it on.
    - Prerequisites: a Defender for Cloud Apps license, a supported Microsoft Entra role (Cloud App Security Administrator can turn it on but not view it), and a billing address in a supported country. Learn: [Turn on app governance for Microsoft Defender for Cloud Apps](/en-us/defender-cloud-apps/app-governance-get-started)
- **[03.57] Create policies for overprivileged, newly registered and highly privileged apps**, and app hygiene policies for unused apps and unused or expiring credentials (the credential ones need Workload ID Premium). Use the risky Graph permissions in *Triage* to prioritize. Learn: [Create and manage OAuth app policies in app governance](/en-us/defender-cloud-apps/app-governance-app-policies-create)
    - **[03.57.1]** Templates include Overprivileged app, New highly privileged app, New app with non-Graph API permissions, New high risk app, New uncertified app and Increase in users.
    - **[03.57.2]** As of December 2026, policies that use *Last used*, including the *Unused app* template, aren't available. Use Usage & insights for unused apps instead.
- **[03.58] Keep automatic actions off** until you understand the impact. Its only automatic action is disabling the app.
- **[03.59] Make sure its threat detections reach someone.** They're alert-only, and include: Unused app newly accessing APIs; Dormant OAuth App predominantly using MS Graph or Exchange Web Services recently seen to be accessing ARM workloads; App accessed from unusual location post certificate update; OAuth App using unusual user agent; and Application initiating multiple failed KeyVault read activity with no success. Learn: [Investigate OAuth app threat detection alerts](/en-us/defender-cloud-apps/app-governance-anomaly-detection-alerts)
    - **[03.59.1] Check:** Microsoft Defender portal &gt; Alerts, filtered to *Service/detection sources* = App governance, is in someone's triage queue.

### Clean up

- **[03.60]**Identify unused apps and remove them. Disable first, wait, then delete.
    - **[03.60.1] Check:** Usage & insights &gt; *Service principal sign-in activity* (or app governance) shows no activity in 90+ days. Learn: [Usage and insights report in Microsoft Entra ID](/en-us/entra/identity/monitoring-health/concept-usage-insights-report)
    - **[03.60.2]** To disable: Enterprise apps &gt; your app &gt; Properties &gt; *Enabled for users to sign in?* = **No**. Deleted service principals can be restored for 30 days; managed identities can't be restored. Learn: [Disable user sign-in for an application](/en-us/entra/identity/enterprise-apps/disable-user-sign-in-portal)

## Detection

### Logging

- **[03.61] Keep app sign-in and change logs.** Logs aren't retroactive, and by default Microsoft Entra keeps them for only 7 days (Free) or 30 days (P1 or P2). Learn: [Microsoft Entra data retention](/en-us/entra/identity/monitoring-health/reference-reports-data-retention)
    - **[03.61.1] Check:** Microsoft Entra diagnostic settings send ServicePrincipalSignInLogs, ManagedIdentitySignInLogs, AuditLogs and MicrosoftGraphActivityLogs (plus RiskyServicePrincipals and ServicePrincipalRiskEvents) to a Log Analytics workspace or Microsoft Sentinel. Keep at least 90 days. Microsoft Graph activity logs need Microsoft Entra ID P1 or P2. Setting this up needs at least the Security Administrator role and an Azure subscription with a Log Analytics workspace. Learn: [Integrate Microsoft Entra logs with Azure Monitor logs](/en-us/entra/identity/monitoring-health/howto-integrate-activity-logs-with-azure-monitor-logs)
    - **[03.61.2]** Turn them on before you change anything. Without service principal sign-in logs you can't tell when an attacker's last token was issued, or what it reached.
    - **[03.61.3]** In Log Analytics they appear as AADServicePrincipalSignInLogs, AADManagedIdentitySignInLogs, AuditLogs, MicrosoftGraphActivityLogs, AADRiskyServicePrincipals and AADServicePrincipalRiskEvents.
    - **[03.61.4]** MicrosoftGraphActivityLogs is high volume. Keep cost down with a lower-cost table plan (Basic or Auxiliary logs, or the Sentinel data lake) or a data collection rule transformation, rather than not collecting it. Check the plan's limits before you switch: alerts stop working on a table moved to the Auxiliary / Lake plan, and on the Basic plan queries are billed separately and data older than 30 days is treated as long-term retention. Keep the table on the Analytics plan if you alert on it (see Alerting) or rely on it for investigation (Response Step 5). Learn: [Configure a table plan in a Log Analytics workspace](/en-us/azure/azure-monitor/logs/logs-table-plans); [Transformations in Azure Monitor](/en-us/azure/azure-monitor/data-collection/data-collection-transformations)
    - **[03.61.5]** Microsoft Defender XDR: the CloudAppEvents table logs events from Microsoft 365 and other cloud apps when the Microsoft 365 app (and any third-party apps) is connected. Use it to build queries that look for signs of compromise. Learn: [CloudAppEvents table in advanced hunting](/en-us/defender-xdr/advanced-hunting-cloudappevents-table)
- **[03.62] Log *reads* wherever secrets live.** Key Vault (AuditEvent), Storage (for example StorageBlobLogs) and Azure API Management (ApiManagementGatewayLogs) only log data access once each resource has a diagnostic setting. Learn: [Azure Key Vault logging](/en-us/azure/key-vault/general/logging); [Monitor Azure Blob Storage](/en-us/azure/storage/blobs/monitor-blob-storage); [Monitor API Management](/en-us/azure/api-management/monitor-api-management)
- **[03.63]** The Azure Activity Log records changes and actions such as listing storage keys, but generally not *reads*, so an app quietly enumerating Azure might only show up as tokens for Azure Resource Manager in the sign-in logs. Learn: [Activity log in Azure Monitor](/en-us/azure/azure-monitor/fundamentals/activity-log)
    - **[03.63.1]** If you have Defender for Cloud, turn on Defender for Key Vault, Storage and Resource Manager. Learn: [Overview of Microsoft Defender for Key Vault](/en-us/azure/defender-for-cloud/defender-for-key-vault-introduction); [What is Microsoft Defender for Storage](/en-us/azure/defender-for-cloud/defender-for-storage-introduction); [Overview of Microsoft Defender for Resource Manager](/en-us/azure/defender-for-cloud/defender-for-resource-manager-introduction)
    - **[03.63.2]** Also collect the Azure DevOps audit stream and the Microsoft 365 unified audit log. Both help scope this activity in Azure DevOps, SharePoint and Exchange. Azure DevOps auditing is in public preview and off by default (as of December 2026); turn it on in Organization settings &gt; Policies first. Learn: [Create audit streaming in Azure DevOps](/en-us/azure/devops/organizations/audit/auditing-streaming); [Search the audit log in Microsoft Purview](/en-us/purview/audit-search)

### Alerting

Build each alert as a scheduled query on the logs collected under Logging. Learn: [Create scheduled analytics rules in Microsoft Sentinel](/en-us/azure/sentinel/create-analytics-rules); [Create Azure Monitor log search alert rules](/en-us/azure/azure-monitor/alerts/alerts-create-log-alert-rule)

- **[03.64]**Alert on bad or expired secrets.
    - **[03.64.1]**`AADServicePrincipalSignInLogs` with `ResultType` 7000215 (invalid client secret) or 7000222 (expired client secret) means someone holds a credential for your app. For certificate-based apps, 700027 (client assertion failed signature validation) is the equivalent. Learn: [Microsoft Entra authentication and authorization error codes](/en-us/entra/identity-platform/reference-error-codes)
    - **[03.64.2]** A failure followed by a success from the same address is urgent.
    - **[03.64.3]** Alert when an app uses a credential type it shouldn't: `ClientCredentialType` shows a client secret for an app that should only use certificates or federated credentials. Also alert on a `ServicePrincipalCredentialKeyId` or `FederatedCredentialId` you didn't issue.
- **[03.65] Alert on one address signing in as several apps**: three or more in an hour, with mixed success. This is the spray pattern: one source trying many apps' credentials in a short time.
- **[03.66] Alert on apps reaching for new resources**: an app that has only ever used Graph suddenly getting tokens for Azure Resource Manager, Key Vault or Storage (`ResourceDisplayName`), or one app getting tokens for all of them in a short window.
- **[03.67]**Alert on new credentials added to existing apps. This is a common persistence technique.
    - **[03.67.1]**`AuditLogs`: Add service principal credentials, and Update application - Certificates and secrets management (including federated credentials). Learn: [Microsoft Entra audit log categories and activities](/en-us/entra/identity/monitoring-health/reference-audit-activities)
- **[03.68]**Alert on new permissions and consent.
    - **[03.68.1]**`AuditLogs`: Add app role assignment to service principal, Add delegated permission grant and Consent to application, especially for permissions in the Critical or High triage groups.
- **[03.69] Alert on ownership changes**: Add owner to application and Add owner to service principal.
- **[03.70] Alert on new apps and new multitenant apps** (*Add application*, *Add service principal*) created by anyone outside the expected admin group.
- **[03.71] Watch app behavior**: service principal sign-ins from new IPs or countries; Graph calls with curl or Python user agents, or spikes in search and list calls (`MicrosoftGraphActivityLogs`); Key Vault `SecretGet` / `SecretList` and storage key listing by apps that don't normally do it.

### Reviewing

- **[03.72]**Review risk and governance signals.
    - **[03.72.1] Check:** these are reviewed, or flow into the incident queue: Microsoft Entra ID Protection &gt; Risky workload identities; app governance alerts; Microsoft Defender XDR alerts such as Multiple Service Principal Sign-ins from Single IP and Potentially compromised OAuth application identified through attack activity analysis; and Microsoft Defender for Identity alerts such as Suspicious service principal sign-in following credential addition. Learn: [Securing workload identities with Microsoft Entra ID Protection](/en-us/entra/id-protection/concept-workload-identity-risk)
- **[03.73] Repeat the enumeration regularly** (for example, monthly): high-privileged apps, owners, credential expiry and unused apps.

## Response

- **[03.74] Know the timings and impact in advance.** For each crown-jewel app, record whether a token lifetime policy applies, what breaks when it's disabled, and who must approve potential downtime.
- **[03.75] Plan how to recover a compromised app.**Rotating secrets alone isn't enough: existing tokens stay valid, and the attacker might have added their own credentials or owners. Work through these steps in order:
    - **[03.75.1] Step 1. Preserve evidence before you remove anything:** export the app's credential key IDs, federated credentials, owners, permissions, and audit logs, so you can match ServicePrincipalCredentialKeyId in sign-ins to the stolen credential.
    - **[03.75.2] Step 2. Disable the service principal:** Enterprise apps &gt; your app &gt; Properties &gt; Enabled for users to sign in? = No (accountEnabled = false). Despite the label, this stops the app itself from getting new tokens in your tenant (sign-ins fail with AADSTS7000112). Learn: [Disable user sign-in for an application](/en-us/entra/identity/enterprise-apps/disable-user-sign-in-portal)
    - **[03.75.3] Step 3. Deactivate the app registration,** if it's registered in your tenant: App registrations &gt; your app &gt; Deactivate. This blocks new tokens in every tenant and keeps the configuration, so you can reactivate it later (Graph beta: isDisabled). Learn: [Deactivate an app registration](/en-us/entra/identity/enterprise-apps/deactivate-app-registration)
    - **[03.75.4] Step 4. Block new app creation:** confirm Users can register applications = No, and review who holds the Application Administrator and Cloud Application Administrator roles and which apps hold Application.ReadWrite.All.
    - **[03.75.5] Step 5. Keep it disabled for at least 90 minutes after its last token was issued,** or longer if a token lifetime policy applies. Find the last successful sign-in in AADServicePrincipalSignInLogs. TokenIssuedAt in MicrosoftGraphActivityLogs shows when each token still in use was issued. Without the logs, count 90 minutes from when you disabled it. For a managed identity, allow up to 24 hours.
    - **[03.75.6] Step 6. Rotate and remove credentials while it's disabled:** remove all secrets, certificates, and federated credentials, including ones the attacker added, then issue new ones. Don't leave the old ones in place "just in case".
    - **[03.75.7] Step 7. Rotate what the app could reach:** every secret, key, and certificate in any Key Vault it could read, storage account keys and SAS tokens, connection strings, and App Service publishing credentials. Assume the attacker has them. Add Foundry Tools (formerly Azure AI services) keys, AKS credentials (rotate cluster certificates and disable local accounts), Azure DevOps service connections and personal access tokens (PATs), and any credentials in documents the app could read in SharePoint or OneDrive.
    - **[03.75.8] Step 8. Remove attacker changes:** unexpected owners, permissions, consent grants and Azure role assignments, other apps created by the same actor, and any VM created or Run Command used during the incident.
    - **[03.75.9] Step 9. Check configuration changes beyond credentials:** redirect URIs, signInAudience changed to multitenant, new requiredResourceAccess entries, and the app instance property lock turned off.
    - **[03.75.10] Step 10. Revoke sessions** for users whose data the attacker reached, and revoke Azure DevOps PATs and SSH keys that might be exposed.
    - **[03.75.11] Step 11. Re-enable the app** once the owners, permissions, and credentials are clean, ideally behind a location-based Conditional Access policy.
- **[03.76] If it's a third-party (multitenant) app,** you can't rotate the vendor's credential or deactivate their registration. Disable the service principal in your tenant, tell the vendor, review what the app did (AADServicePrincipalSignInLogs, MicrosoftGraphActivityLogs), and re-enable it only once the vendor confirms the credential is replaced. Ask the vendor for the compromised credential's keyId and exposure window, and hunt for it with ServicePrincipalCredentialKeyId. If you're a managed service provider (MSP) or Cloud Solution Provider (CSP) partner, also review Partner Center access and granular delegated admin privileges (GDAP) relationships, and tell affected customers.
- **[03.77] If it's a managed identity,** you can't disable it like an app. Remove its Azure role assignments and federated credentials, or detach a user-assigned identity from its compute, and allow up to 24 hours for cached tokens to expire.
- **[03.78] Block the attacker's addresses** for workload identities and for users, using the malicious named location (see Workload ID Premium and Conditional Access).
- **[03.79] Look for the same attacker elsewhere:** other apps signing in from the same addresses, and 7000215 / 7000222 failures for apps not yet compromised.
- **[03.80] Malicious consent grant:** disable the service principal, remove its delegated and application grants, and review what the consenting users' tokens accessed.