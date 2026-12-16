---
title: Contain and recover from an active AI-enabled intrusion in Microsoft cloud | Microsoft Learn
description: How Microsoft DART contains and recovers from an active AI-enabled intrusion in Microsoft cloud, from compromised apps to reconnecting.
canonicalUrl: https://learn.microsoft.com/en-us/security/saf/scenarios/minimize-damage/ai-enabled-attacks-contain-recover
platformId: 992c9759-439c-1f9c-ddde-48b425e76bdd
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
document_id: a32e1d55-558b-d9ff-e4cf-cdd6980772f5
document_version_independent_id: a32e1d55-558b-d9ff-e4cf-cdd6980772f5
original_content_git_url: https://github.com/MicrosoftDocs/security-pr/blob/live/security-docs/saf/scenarios/minimize-damage/ai-enabled-attacks-contain-recover.md
site_name: Docs
depot_name: MSDN.security-docs
schema: Conceptual
toc_rel: ../../../zero-trust/toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.security-docs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_url: ''
asset_id: saf/scenarios/minimize-damage/ai-enabled-attacks-contain-recover
moniker_range_name: ''
source_path: security-docs/saf/scenarios/minimize-damage/ai-enabled-attacks-contain-recover.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/security/blob/main/security-docs/saf/scenarios/minimize-damage/ai-enabled-attacks-contain-recover.md
---

# Contain and recover from an active AI-enabled intrusion in Microsoft cloud

Warning

The actions in this article disrupt systems and business processes. They can stop applications from working and lock users out of the tenant. Take them only in a security compromise situation after a risk discussion with the leaders who have authority to accept that disruption. Experienced administrators should carry them out. They aren't guaranteed to stop an intrusion or remove a persistent attacker.

This article describes how the Microsoft Detection and Response Team (DART) contains and recovers from AI-enabled intrusions in Microsoft cloud environments. It's based on DART's blog post [Containment and recovery operation guidance in the fight against agentic intrusions](https://techcommunity.microsoft.com/blog/microsoft-defender-experts/containment-and-recovery-operation-guidance-in-the-fight-against-agentic-intrusi/4582026). The steps are the same as for any cloud intrusion; AI changes the attacker's speed and scale, which is why the order of operations and response time matter.

It's for organizations that don't have an incident response provider available, and for teams that want to understand the order of operations before they need it.

Consider how your environment is configured to decide which steps apply, and implement the guidance as a whole. Any step you skip might leave a route for the attacker and should be accepted as a risk.

## What this article covers

This article helps you contain and remove an attacker who has access through:

- **Microsoft Entra ID accounts** – user and administrator accounts, their sessions, and the authentication methods registered to them
- **Applications registered in your tenant** – app registrations, service principals and managed identities, and the tokens issued to them
- **Azure** – role assignments at every scope from billing down to resource groups, and the resources attackers commonly use, including Key Vault, Storage, Arc, Bastion and Automation
- **Microsoft 365** – Exchange Online, SharePoint, OneDrive, Teams, Intune and Microsoft Defender for Endpoint configuration

This article doesn't cover:

- **Investigation** – It assumes you confirmed a compromise and have indicators, such as IP addresses, accounts and apps, from your investigation.
- **On-premises identity** – It covers shutting down and reconnecting Microsoft Entra Connect and AD FS, not recovering Active Directory. See On-premises identity and infrastructure.
- **Devices and servers** – Removing malware or attacker tools from endpoints, or rebuilding them.
- **Microsoft, third-party and multitenant apps, and managed identities** – Conditional Access for workload identities applies only to single-tenant apps registered in your tenant. For other apps, disable the service principal, revoke consent and, for third-party apps, work with the vendor. For managed identities, remove their role assignments.
- **Credentials not issued by Microsoft Entra ID** – API keys, personal access tokens, CI/CD pipeline secrets, and access to other clouds, SaaS apps or identity providers.
- **Data already taken** – Containment stops further access. It doesn't undo data theft or replace your notification obligations.

## Before you act

- Confirm who has authority to approve disruptive actions, and who decides on regulatory notification.
- Preserve evidence before you change anything: export sign-in and audit logs and record the current configuration of affected apps and accounts.
- Confirm your emergency access accounts work, and that every emergency policy on this article excludes them.
- Engage your incident response provider if you have one.
- Move incident communication to channels that don't depend on systems that might be compromised.

## Order of operations

| Phase | Goal |
| --- | --- |
| 1. Contain compromised applications | Cut off threat actor use of app identities and their tokens |
| 2. Isolate the cloud identity plane | Stop threat actor sign-ins and regain administrative control |
| 3. Control | Find and remove the access the threat actor created |
| 4. Harden | Close the gaps the threat actor used before you reconnect |
| 5. Reconnect and monitor | Restore normal access safely and watch for return attempts |

## How tokens affect containment

When a service principal authenticates to Microsoft Entra ID, Conditional Access policies for workload identities are evaluated and an access token is issued. That token carries the permissions the app has for the service it calls, and it stays valid until it expires: a random time between 60 and 90 minutes by default, or the configured lifetime. Disabling the app or removing its credentials stops new tokens from being issued. It doesn't invalidate tokens already issued. That's why you keep a compromised app disabled for at least 90 minutes.

Continuous access evaluation (CAE) lets the service that receives a token reject it before it expires, based on events from Microsoft Entra ID. It works only where both the app and that service support CAE. For tokens issued to apps, only Microsoft Graph supports CAE, and only for single-tenant apps registered in your tenant. Microsoft Graph rejects those tokens when the service principal is disabled or deleted, or when Microsoft Entra ID Protection detects high risk. Most apps not built by Microsoft don't support CAE. Even where CAE applies, enforcement can take up to 15 minutes. Don't rely on CAE to cut off a stolen token. Plan on the full token lifetime.

User tokens behave the same way. Revoking a user's sessions invalidates their refresh tokens and browser session cookies, so they must sign in again to get new tokens. Access tokens already issued keep working until they expire, except in services that support CAE, such as Exchange Online, SharePoint Online and Teams. Revoking sessions doesn't apply to external users, such as guests, who sign in through their home organization.

## Phase 1: Contain compromised applications

Response time is critical. The longer an attacker keeps app access, the more they can gather and exfiltrate. You have two choices for a confirmed compromised app: shut it down and accept the outage, or leave it online and accept the risk.

Assess the blast radius first. Review the app's API permissions, especially application permissions, which are often highly privileged or more than the app needs. Service principals can also hold Azure role assignments; an app that is Owner at the tenant root or a Key Vault Administrator gives an attacker a very large blast radius.

### Block malicious and risky workload identities

1. If you're not licensed for Microsoft Entra Workload ID Premium, start a [free trial](/en-us/entra/workload-id/workload-identities-faqs).
2. Create a named location for the malicious IP addresses found during investigation, and keep adding new indicators to it. If you don't have one, also create a named location for your corporate networks.
3. Create a Conditional Access policy named "Block malicious workload identity network access": all owned service principals, all resources, the malicious named locations, Block.
4. Create a Conditional Access policy named "Block risky workload identities": all owned service principals, all resources, service principal risk High, Block.

These policies apply only to single-tenant service principals registered in your tenant. They don't apply to managed identities, or to Microsoft, third-party or multitenant apps. Assign service principals to the policy directly; a policy assigned to a group that contains service principals isn't enforced for them.

### Contain each compromised application

For each app with confirmed compromise or high risk, follow these steps in order. They interrupt the threat actor and cause an outage of the app.

1. Preserve evidence: export the app's recent sign-ins and audit events, and record its owners, credentials, and permissions.
2. Prevent user sign-in: in Microsoft Entra ID, go to **Enterprise applications**, select the app, and under **Properties** set **Enabled for users to sign-in?** to **No**.
3. Deactivate the app registration: in **App registrations**, select the app and select **Deactivate**. If offered, remove all owners.
4. Rotate credentials: under **Certificates & secrets**, remove all client secrets and create new ones. Use certificates or federated credentials instead of secrets where you can, now or as a follow-up.
5. Rotate any secrets the app could read, for example in key vaults it has access to.
6. Remove unnecessary privileges: under **API permissions**, review application permissions and remove any the app doesn't need.
7. Keep the app disabled for at least 90 minutes, longer if a token lifetime policy applies, and around 24 hours for managed identities, so tokens already issued expire.

Store secrets in a key vault, and remove service principals from the **Key Vault Administrator** and **Key Vault Secrets User** roles at the tenant root. Establish a controlled process for sharing secrets.

### Recover each application

After the wait, re-enable the app registration and user sign-in. Monitor the service principal's sign-ins. Expect failed attempts from the threat actor for some time; as long as there are no successful sign-ins from threat actor IP addresses, the app is contained. Ensure your security tools alert immediately on new anomalies. If a mitigated app is compromised again, find out how the threat actor got the new secret, and reassess the security of wherever you store secrets.

Use [app governance](/en-us/defender-cloud-apps/app-governance-get-started) in Microsoft Defender for Cloud Apps to find other high-risk, overprivileged, or unused apps, and add it to regular operational reviews. Turning it on can take up to 10 hours. On the tactical article, see [Review the organization’s most critical applications](ai-enabled-attacks-tactical#workload-identities-and-apps) and [Monitor applications continuously for risky access](ai-enabled-attacks-tactical#workload-identities-and-apps).

## Phase 2: Isolate the cloud identity plane

### Baseline policies

1. Ensure two emergency access accounts are in place, as described in [Manage emergency access accounts in Microsoft Entra ID](/en-us/entra/identity/role-based-access-control/security-emergency-access).
2. Configure named locations for corporate networks and assets.
3. Create or confirm the following Conditional Access policies. Microsoft provides [Conditional Access templates](/en-us/entra/identity/conditional-access/concept-conditional-access-policy-common) for common policies; they can save time during containment.

| Policy | Setting | Guidance on Learn |
| --- | --- | --- |
| CAP 1 | Require MFA for all users | [Require multifactor authentication for all users](/en-us/entra/identity/conditional-access/policy-all-users-mfa-strength) |
| CAP 2 | Require phishing-resistant MFA for all administrators | [Require phishing-resistant multifactor authentication for administrators](/en-us/entra/identity/conditional-access/policy-admin-phish-resistant-mfa) |
| CAP 3 | Restrict access by corporate named locations | [Block access by location](/en-us/entra/identity/conditional-access/policy-block-by-location) |
| CAP 4 | Block legacy authentication | [Block legacy authentication with Conditional Access](/en-us/entra/identity/conditional-access/policy-block-legacy-authentication) |
| CAP 5 | Require MFA for medium and high sign-in risk | [Configure risk policies in Microsoft Entra ID Protection](/en-us/entra/id-protection/howto-identity-protection-configure-risk-policies) |
| CAP 6 | Block access for high user risk during an active attack | [Configure risk policies in Microsoft Entra ID Protection](/en-us/entra/id-protection/howto-identity-protection-configure-risk-policies) |
| CAP 7 | Block device code flow, excluding meeting-room devices and other approved uses | [Block authentication flows with Conditional Access policy](/en-us/entra/identity/conditional-access/policy-block-authentication-flows) |
| CAP 8 | Block access to Microsoft Graph command-line tools and Graph Explorer, by app ID | No public guidance yet |
| CAP 9 | Require security information registration from trusted locations | [Control security information registration with Conditional Access](/en-us/entra/identity/conditional-access/policy-all-users-security-info-registration) |

CAP 6 differs from the published guidance, which uses a secure password change. During an active attack, block high-risk users outright; change it back to require a password change in Phase 5.

CAP 8 affects legitimate use of Microsoft Graph. Identify the apps by app ID, because app names can change.

### Emergency lockdown policies

Use these policies only when you need a broad business interruption to evict a persistent threat actor and regain control of the identity plane.

| Policy | Setting |
| --- | --- |
| CAP A | Allow Teams and Exchange access for a small group of critical staff |
| CAP B | Block all users, excluding the emergency access accounts, the administrators carrying out the response, and the CAP A group |
| CAP C | Block all single-tenant service principals registered in your tenant |

Before you turn on CAP B or CAP C, confirm the exclusions are in place and that an emergency access account can still sign in. CAP C blocks new token requests from every app registered in your tenant, so expect those apps to stop working. It doesn't block managed identities, or Microsoft, third-party, or multitenant apps. Disable those service principals individually. Tokens already issued keep working until they expire.

Before lockdown, verify or reset the emergency access account credentials, including re-registering their FIDO2 security keys, in case the threat actor has access to them. While the lockdown is in place, alert on every emergency access account sign-in.

### Remove attacker sessions and access

1. Revoke all user sessions. In large environments, call [revokeSignInSessions](/en-us/graph/api/user-revokesigninsessions) through Microsoft Graph.
2. Reset the passwords of all administrative role holders, verifying each person's identity from a trusted location.
3. Review and remove unexpected access in Azure Bastion, Intune administrative assignments, Microsoft Defender for Endpoint, Microsoft Purview, Exchange Online, and Azure Key Vault.
4. In hybrid environments, shut down Microsoft Entra Connect and Active Directory Federation Services.

## Phase 3: Control

Once you contain sign-in and authorization, review the following items and remove any unexpected or suspicious access or changes made during the investigation period.

- Microsoft Entra domain names
- Owners of affected applications and service principals
- Role assignments on management groups, subscriptions, and resource groups
- Azure Arc: disable remote access, disable the machine configuration agent, and review installed extensions
- Azure Data Factory, if used
- Azure Storage: role assignments, access keys, and containers, file shares, queues, and tables changed during the investigation period
- Azure Automation and Azure App Service
- Infrastructure as a service: new or changed resources
- Intune: changes to antivirus policies, device configuration policies, and platform and compliance scripts
- Microsoft Defender for Endpoint: alerts for malicious activity, and block unsigned scripts
- Email and collaboration: connector enhanced filtering, Configuration analyzer, forwarding, outbound malware, mailbox delegations, automated investigation and response, priority accounts, and override reports

## Phase 4: Harden before you reconnect

Many of the hardening actions DART takes before reconnecting are also on the tactical article. Complete all of them before you reconnect. Where the tactical article has a related item, the table names it.

| Hardening action | Related tactical guidance |
| --- | --- |
| Restrict application consent to administrators | [Limit who can give applications access to company data](ai-enabled-attacks-tactical#workload-identities-and-apps) |
| Restrict all user access to least privilege; review User Access Administrator assignments at the tenant root | [Keep the number of accounts with full administrative control below five](ai-enabled-attacks-tactical#secure-high-privilege-accounts); [Never give applications organization-wide access to key vaults](ai-enabled-attacks-tactical#credentials-and-secrets) |
| Investigate risky apps with app governance, OAuth app alerts or a scripted review | [Review the organization’s most critical applications](ai-enabled-attacks-tactical#workload-identities-and-apps); [Monitor applications continuously for risky access](ai-enabled-attacks-tactical#workload-identities-and-apps) |
| [Enable SSPR for all users, and disable it for administrators](/en-us/entra/identity/authentication/concept-sspr-policy#administrator-reset-policy-differences) | None yet |
| Restrict guest access and external collaboration | None yet |
| [Disable basic authentication publishing credentials for Azure App Service](/en-us/azure/app-service/configure-basic-auth-disable) | None yet |
| Lock down workstations | None yet |
| Review SharePoint, OneDrive and Teams sharing settings and Defender for Cloud Apps | None yet; see Microsoft 365 settings to review on this article |
| [Restrict access to Azure billing and Enterprise Agreement portals](/en-us/azure/cost-management-billing/manage/manage-billing-access) | [Confirm who owns billing and tenant setup](ai-enabled-attacks-tactical#secure-high-privilege-accounts) |
| [Configure immutable backups for all Tier 0 (control plane) assets](/en-us/azure/backup/backup-azure-immutable-vault-how-to-manage) | None yet |

## Phase 5: Reconnect and monitor

1. If you used the emergency lockdown policies, remove CAP B and CAP C, and monitor closely.
2. Change CAP 6 from block to require a password change.
3. Update named locations for non-corporate locations as needed.
4. Move all administrative role holders to cloud-only accounts, starting with Global Administrators. On the tactical article, see [Use dedicated cloud-only admin accounts for every privileged role](ai-enabled-attacks-tactical#secure-high-privilege-accounts).
5. Reconnect on-premises identity from new installations of Microsoft Entra Connect and, if used, AD FS.

## Investigation areas in Azure

Attackers use cloud infrastructure for persistence, data theft, and takeover. Review these areas internally or with your incident response provider. This section uses *Tier 0*, the legacy name for the control plane in the [enterprise access model](/en-us/security/privileged-access-workstations/privileged-access-access-model), for the identity systems and other assets that control access across your environment.

- Tenant root and billing scope. Any identity with a role at the tenant root management group can reach every subscription. One scope is higher: [billing scopes](/en-us/azure/cost-management-billing/manage/manage-billing-access) in Cost Management + Billing, where a role holder can manage all subscriptions and create new ones. Limit billing scope roles to people with financial oversight and require phishing-resistant MFA.
- Resource groups. Every resource in a resource group inherits the rights assigned to that resource group. If Tier 0 resources share a resource group with other systems, they're only as secure as everyone with access to that group.
- Key Vault. Most high-value secrets live in key vaults. Review the Key Vault roles at the tenant root and assign access at the vault or resource group level.
- Storage. Anyone with administrative access to a storage account has access to all its data, including virtual hard disks.
- Bastion. Attackers compromise or set up Azure Bastion hosts for command and control. Review Bastion hosts and who can use them.
- Arc. Attackers use Azure Arc to move to on-premises systems. Review access, and remove resources that are offline, misconfigured, or unknown.
- Intune. Attackers use Intune to distribute malware, remove management, access sensitive devices, and enroll devices for command and control. Review access and large-scale changes.
- Tier 0 (control plane) in the cloud. Where domain controllers, certificate services, federation services, or Microsoft Entra Connect run in Azure, move them into dedicated Tier 0 resource groups and protect the higher scopes above them. Configure [immutable backups](/en-us/azure/backup/backup-azure-immutable-vault-how-to-manage) for their Recovery Services vaults.

## Microsoft 365 settings to review

- [SharePoint and OneDrive](/en-us/sharepoint/turn-external-sharing-on-or-off): prohibit Anyone links and set an expiry for external sharing links.
- [Teams](/en-us/microsoftteams/trusted-organizations-external-meetings-chat): allow or block specific external domains instead of allowing all, and turn off communication with unmanaged Teams accounts, which attackers abuse with trial tenants and convincing onmicrosoft.com names.
- Exchange Online: review the skip-listing (enhanced filtering) settings, [Configuration analyzer](/en-us/defender-office-365/configuration-analyzer-for-security-policies) and the malware report, and add them to the regular operational review.

## On-premises identity and infrastructure

This article doesn't cover on-premises recovery in detail. See [Octo Tempest: hybrid identity compromise recovery](https://techcommunity.microsoft.com/blog/microsoft-defender-experts/octo-tempest-hybrid-identity-compromise-recovery/4166783) (Microsoft Community Hub) and the [Active Directory tier model for privileged access](/en-us/windows-server/identity/ad-ds/tier-model) on Learn.

## Related

- [Quickly put basic security defenses in place against AI-enabled attacks](ai-enabled-attacks-tactical)
- Incident response playbooks: [compromised and malicious applications](/en-us/security/zero-trust/security-operations-playbook-compromised-malicious-app), [token theft](/en-us/security/zero-trust/security-operations-playbook-token-theft), [app consent grant](/en-us/security/zero-trust/security-operations-playbook-app-consent)
- [Securing privileged access](/en-us/security/privileged-access-workstations/overview)

Last reviewed: December 2026.