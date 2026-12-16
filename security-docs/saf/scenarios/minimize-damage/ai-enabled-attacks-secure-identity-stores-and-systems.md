---
title: Secure identity stores and systems | Microsoft Learn
description: Steps to secure the places credentials and secrets live, and the on-premises systems that issue or control identity, as tier 0 assets.
canonicalUrl: https://learn.microsoft.com/en-us/security/saf/scenarios/minimize-damage/ai-enabled-attacks-secure-identity-stores-and-systems
platformId: 794723bf-0304-8be3-3cfc-c5ba50fb8455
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
document_id: e08115c9-d7ee-cd3b-5bc6-6b98e2e21773
document_version_independent_id: e08115c9-d7ee-cd3b-5bc6-6b98e2e21773
original_content_git_url: https://github.com/MicrosoftDocs/security-pr/blob/live/security-docs/saf/scenarios/minimize-damage/ai-enabled-attacks-secure-identity-stores-and-systems.md
site_name: Docs
depot_name: MSDN.security-docs
schema: Conceptual
toc_rel: ../../../zero-trust/toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.security-docs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_url: ''
asset_id: saf/scenarios/minimize-damage/ai-enabled-attacks-secure-identity-stores-and-systems
moniker_range_name: ''
source_path: security-docs/saf/scenarios/minimize-damage/ai-enabled-attacks-secure-identity-stores-and-systems.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/security/blob/main/security-docs/saf/scenarios/minimize-damage/ai-enabled-attacks-secure-identity-stores-and-systems.md
---

# Secure identity stores and systems

Work through this guide from top to bottom, with your Microsoft team if you have one.

Important

AI is increasing the speed and scale of attacks, so this guidance can change quickly as we learn from new incidents. Act on it now, and check the date on this page each time you return.

Control numbers: each control in this guide has a number in square brackets (for example, [02.11]). Each point under a control adds a further number ([02.11.2]). Notes, limits, and links that add to the point above have no number of their own. You can quote these numbers in your own notes and in questions to Microsoft.

| Scope | Source | How to read this |
| --- | --- | --- |
| The places credentials and secrets live (identity stores), and the on-premises systems that issue or control identity. Treat all of them as highest-tier assets. This guide calls them tier 0, the legacy name for the control plane in the [enterprise access model](/en-us/security/privileged-access-workstations/privileged-access-access-model): compromising any one of them can give an attacker long-term access. | [Quickly put basic security defenses in place against AI-enabled attacks](ai-enabled-attacks-tactical) (sections [Credentials and secrets](ai-enabled-attacks-tactical#credentials-and-secrets), [Response readiness](ai-enabled-attacks-tactical#response-readiness)). | Each point gives the target state in bold, followed by a Check line that tells you what to verify. |

**[02.01]** Weigh each recommendation against your organization's policies and practices. If a recommendation isn't practical, record that and skip it. If a recommendation needs an exception, for example because a local regulation requires a different approach, record the exception, its reason, and the accepted risk. This guidance isn't legal advice.

## What Microsoft incident responders have observed

Attackers' automated tools quickly find secrets in code and pipelines quickly. Broad Azure Key Vault roles at high scope give one stolen app credential access to every secret. On-premises compromise still reaches the cloud through sync, federation, and certificate services. Autonomous agent attacks often start in the cloud and can move from the cloud to on-premises if Microsoft Entra Connect syncs privileged identities.

## Quick wins (day 1)

Each action takes less than a day and needs no new license unless noted. The rest of the page is reference material.

- **[02.02] Document your tier 0.** List domain controllers, Active Directory Federation Services (AD FS), Active Directory Certificate Services (AD CS), Microsoft Entra Connect Sync or Cloud Sync servers, and privileged access management (PAM) systems or password vaults, each with an owner (see On-premises identity systems). Learn more: [Tier model for Active Directory Domain Services](/en-us/windows-server/identity/ad-ds/tier-model)
- **[02.03] Close Remote Desktop Protocol (RDP), Secure Shell (SSH), and Windows Remote Management (WinRM) to the internet on jump boxes and tier 0 servers** (see Jump boxes / bastion hosts).
- **[02.04] Check Windows Local Administrator Password Solution (LAPS) and empty admin groups.** Windows LAPS (or a similar local credential management solution) is on every member server and workstation, and Enterprise Admins and Schema Admins are empty (see On-premises identity systems). Learn more: [What is Windows LAPS?](/en-us/windows-server/identity/laps/laps-overview); [Appendix E: Securing Enterprise Admins Groups in Active Directory](/en-us/windows-server/identity/ad-ds/plan/security-best-practices/appendix-e--securing-enterprise-admins-groups-in-active-directory)
- **[02.05] Check AD CS templates.** Find templates where the enrollee supplies the subject and low-privileged groups can enroll (see AD Certificate Services). Learn more: [Certificate security posture assessments (Microsoft Defender for Identity)](/en-us/defender-for-identity/security-posture-assessments/certificates)
- **[02.06] Turn on Microsoft Defender for Identity (or a similar identity threat detection solution)** to help identify attacks on domain controllers, AD FS, AD CS, and Microsoft Entra Connect (active and staging) servers. Make sure sensors are healthy and coverage is complete. Needs a Defender for Identity license (for example, Microsoft 365 E5). Learn more: [Microsoft Defender for Identity overview](/en-us/defender-for-identity/what-is); [Configure sensors for AD FS, AD CS, and Microsoft Entra Connect](/en-us/defender-for-identity/deploy/active-directory-federation-services)
- **[02.07] Forward the logs.** Send domain controller Security logs and Azure Key Vault AuditEvent logs to your security information and event management (SIEM) system, and alert on tier 0 group changes (see Detection). Learn more: [Azure Key Vault logging](/en-us/azure/key-vault/general/logging)
- **[02.08] Check every Azure Key Vault.** Use the Azure role-based access control (Azure RBAC) permission model (for existing vaults, create the role assignments before you switch), turn on purge protection (it can't be turned off later), and remove Key Vault data roles at management group or subscription scope (see Azure Key Vault). Learn more: [Secure your Azure Key Vault](/en-us/azure/key-vault/general/secure-key-vault)
- **[02.09] GitHub: Turn on secret scanning with push protection, and rotate anything it finds before you clean history** (see Build secrets). Push protection blocks pushes that contain secrets. Needs GitHub Secret Protection for private GitHub repositories, and GitHub Secret Protection for Azure DevOps for Azure Repos. Learn more: [Set up secret scanning (GitHub Advanced Security for Azure DevOps)](/en-us/azure/devops/repos/security/github-advanced-security-secret-scanning?view=azure-devops)
- **[02.10] Restrict personal access tokens (PATs).** In Azure DevOps, restrict global and full-scoped PAT creation (see Build secrets). Learn more: [Manage personal access tokens using policies (for administrators)](/en-us/azure/devops/organizations/accounts/manage-pats-with-policies-for-administrators?view=azure-devops)
    - **[02.10.1]** Existing global PATs stop working on 27 January 2027; move anything that still uses one to an organization-scoped PAT or Microsoft Entra authentication. Learn more: [Use personal access tokens](/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate?view=azure-devops)

## Protection

### Identity stores

#### Azure Key Vault

- **[02.11] Use the Azure RBAC permission model, not vault access policies.**
    - **[02.11.1]** Before you switch an existing vault, create the equivalent Azure role assignments, then switch the permission model, then test. You need rights to create role assignments (for example, Owner or User Access Administrator) and to update the vault (for example, Key Vault Contributor). Learn more: [Migrate to Azure RBAC from access policies](/en-us/azure/key-vault/general/rbac-migration)
    - **[02.11.2] Check: Azure RBAC** on every vault. Learn more: [Provide access to Key Vault keys, certificates, and secrets with Azure role-based access control](/en-us/azure/key-vault/general/rbac-guide)
- **[02.12] Don't give service principals or broad groups Key Vault Administrator, Key Vault Secrets Officer, or Key Vault Secrets User**at the Tenant Root Group, a management group, or a subscription. Assign at vault scope (individual secret scope only for the exceptions Microsoft documents).
    - **[02.12.1] Check:**`Get-AzRoleAssignment` at the tenant root management group (its ID is the tenant ID) and each subscription returns no Key Vault data-plane roles for apps or large groups. You need read access at the root management group to run this check. Learn more: [Get-AzRoleAssignment (Az PowerShell reference)](/en-us/powershell/module/az.resources/get-azroleassignment)
    - **[02.12.2]** If an app genuinely needs broad access, treat it as privileged and monitor it closely. See [Secure app identities](ai-enabled-attacks-secure-app-identities).
- **[02.13] Use one vault per application per environment**, so one compromised identity doesn't expose every secret. Learn more: [Secure your Azure Key Vault](/en-us/azure/key-vault/general/secure-key-vault)
- **[02.14] Turn on purge protection, and restrict network access.**
    - **[02.14.1] Check:** Properties &gt; Purge protection = **Enabled** (it can't be turned off later; see the note below). Networking &gt; Public access = **Disabled** (set up private endpoints and confirm that apps and pipelines connect through them before you disable public access), or restricted to selected networks. If Azure DevOps pipelines read secrets from the vault, check the note under Build secrets before you disable public access. Learn more: [Configure network security for Azure Key Vault](/en-us/azure/key-vault/general/network-security)
    - Note: once purge protection is on, it can't be turned off or overridden by anyone, including Microsoft. Learn more: [Azure Key Vault recovery management with soft delete and purge protection](/en-us/azure/key-vault/general/key-vault-recovery)
- **[02.15] Configure automatic rotation of keys, secrets, and certificates.**
    - **[02.15.1]** Reduce the risk of compromise and support your organization's security policies.
    - **[02.15.2] Check:** every key has a rotation policy (Key Vault &gt; Objects &gt; Keys &gt; select the key &gt; Rotation policy), and secrets have expiry dates with near-expiry alerts. Secrets rotate through Event Grid and Azure Functions; certificates renew through their issuance policy. Learn more: [Configure cryptographic key auto-rotation in Azure Key Vault](/en-us/azure/key-vault/keys/how-to-configure-key-rotation); [Understanding autorotation in Azure Key Vault](/en-us/azure/key-vault/general/autorotation)
- **[02.16] Turn on Microsoft Defender for Key Vault** on every subscription that holds a vault and make sure someone triages its alerts. This is a paid Microsoft Defender for Cloud plan. Learn more: [Overview of Microsoft Defender for Key Vault](/en-us/azure/defender-for-cloud/defender-for-key-vault-introduction)

#### Azure API Management

- **[02.17] Keep backend credentials out of policies and plain named values.** Store them as Key Vault-referenced named values. Learn more: [Use named values in Azure API Management policies](/en-us/azure/api-management/api-management-howto-properties)
- **[02.18] Limit who can manage the instance** (Owner, Contributor, API Management Service Contributor), and rotate subscription keys on a schedule. Learn more: [How to use role-based access control in Azure API Management](/en-us/azure/api-management/api-management-role-based-access-control)

#### Secret storage systems (PAM, password vaults, other secret stores)

- **[02.19] Treat them as tier 0.** Admins use dedicated accounts with phishing-resistant multifactor authentication (MFA), the systems are only administered from privileged access workstations (PAWs), and bulk exports or reveals are logged. Learn more: [Securing devices as part of the privileged access story](/en-us/security/privileged-access-workstations/privileged-access-devices)

#### Build secrets (Git, Azure DevOps, pipelines)

- **[02.20] Remove credentials from Git, Azure DevOps and public JavaScript.**
    - **[02.20.1] Check:** secret scanning with push protection is on for every repository (GitHub secret scanning, or GitHub Secret Protection for Azure DevOps). Learn more: [Set up secret scanning (GitHub Advanced Security for Azure DevOps)](/en-us/azure/devops/repos/security/github-advanced-security-secret-scanning?view=azure-devops)
    - **[02.20.2] Check:** public web apps' client-side JavaScript has no keys, connection strings or shared access signature (SAS) tokens.
    - **[02.20.3] Rotate anything found before you rewrite history.** Deleting it from the repo doesn't make it safe.
- **[02.21] Remove stored secrets from pipelines.**
    - **[02.21.1] Check:** Azure DevOps service connections use **workload identity federation** rather than a secret. Learn more: [Manually set an Azure Resource Manager workload identity service connection](/en-us/azure/devops/pipelines/release/configure-workload-identity?view=azure-devops)
    - **[02.21.2] Check:** variable groups are linked to Key Vault, and service connections aren't granted to *all pipelines*.
    - Note: Azure DevOps can't link a variable group to an Azure RBAC vault that is reachable only through a private endpoint. Check this before you disable public access on vaults that pipelines use. Learn more: [Link a variable group to secrets in Azure Key Vault](/en-us/azure/devops/pipelines/library/link-variable-groups-to-key-vaults?view=azure-devops)
    - **[02.21.3]** Pipelines that must read a private vault need an agent with network access to it (a self-hosted agent or Virtual Machine Scale Sets agents). Learn more: [Access a private key vault from your pipeline](/en-us/azure/devops/pipelines/release/key-vault-access?view=azure-devops)
- **[02.22] Lock down personal access tokens (PATs).**
    - **[02.22.1] Check:** Organization settings &gt; Microsoft Entra: *Restrict global personal access token creation*, *Restrict full-scoped personal access token creation* and *Enforce maximum personal access token lifespan* are **On**. *Automatically revoke leaked personal access tokens* is **On** (the default). These policies need the Azure DevOps Administrator role and an organization connected to Microsoft Entra ID. Learn more: [Manage personal access tokens using policies (for administrators)](/en-us/azure/devops/organizations/accounts/manage-pats-with-policies-for-administrators?view=azure-devops)
    - **[02.22.2] Revoke PATs when staff leave** as part of the leaver process.
- **[02.23] Keep pipeline tokens scoped to their own project.**
    - **[02.23.1] Check:** Organization settings &gt; Pipelines &gt; Settings: Limit job authorization scope to current project for non-release pipelines and Limit job authorization scope to current project for release pipelines are On. Learn more: [Access repositories, artifacts, and other resources (job authorization scope)](/en-us/azure/devops/pipelines/process/access-tokens?view=azure-devops)

### On-premises identity systems

- **[02.24] Identify and label your tier 0**: AD domain controllers, AD Federation Services, AD Certificate Services, Microsoft Entra Connect Sync or Cloud Sync servers, on-premises or hybrid Exchange servers (Exchange holds high Active Directory permissions), secret storage servers, jump boxes / bastion hosts, and whatever hosts or backs them up (hypervisors, backup systems). Use only tier 0 PAWs for tier 0 administration. In the enterprise access model, tier 0 is called the control plane; see [Mapping legacy tiers to the enterprise access architecture](/en-us/security/zero-trust/security-adoption-discipline-identity-access-enterprise-model#mapping-legacy-tiers). Microsoft's AD tier model lists Exchange Server as tier 1; the tier 0 treatment here rests on the Active Directory permissions Exchange holds by default (unless Active Directory split permissions are in place). Learn more: [Tier model for Active Directory Domain Services](/en-us/windows-server/identity/ad-ds/tier-model); [Securing devices as part of the privileged access story](/en-us/security/privileged-access-workstations/privileged-access-devices); [Configure Exchange Server for split permissions](/en-us/exchange/permissions/split-permissions/configure-exchange-for-split-permissions)
    - **[02.24.1] Check:** a written list exists, with an owner for each item.
- **[02.25]** For hardening Exchange Server and SharePoint Server that are reachable from the internet, see [Secure internet-facing applications](ai-enabled-attacks-secure-internet-facing-applications#lock-down-exchange-server-and-sharepoint-server) (Lock down Exchange Server and SharePoint Server).
- **[02.26] Only administer tier 0 from tier 0.**Tier 0 admin accounts never sign in to lower-tier servers or workstations.
    - **[02.26.1] Check:** Group Policy *Deny log on* rights block tier 0 accounts on lower tiers. Learn more: [Deny log on locally (security policy setting)](/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/deny-log-on-locally)
    - **[02.26.2] Check:** privileged user accounts are in **Protected Users** (test first; never add service or computer accounts), and *Enterprise Admins* and *Schema Admins* are empty except when in use. Learn more: [Protected Users security group](/en-us/windows-server/security/credentials-protection-and-management/protected-users-security-group)
- **[02.27] Have a tested AD forest recovery plan.** Keep offline or immutable backups of at least two domain controllers (DCs) per domain. Make sure recovery credentials, backup keys and procedures stay accessible if production identity systems are unavailable. Test restoration periodically and document the results. Learn more: [Active Directory forest recovery guide](/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-guide)

#### AD domain controllers

- **[02.28] Keep them patched, isolated and minimal**: no internet browsing or productivity apps, no extra roles, Print Spooler disabled. Learn more: [Identity infrastructure security assessments (Microsoft Defender for Identity)](/en-us/defender-for-identity/security-posture-assessments/identity-infrastructure)
- **[02.29] Rotate the KRBTGT account password regularly**, at least every 180 days, the interval the US Defense Information Systems Agency (DISA) Windows Server Security Technical Implementation Guide (STIG) sets for domain controllers (for example, rule WN25-DC-000430 in the Windows Server 2025 STIG); Microsoft doesn't specify an interval. Each rotation is two resets: wait at least the maximum ticket lifetime between them (10 hours by default; longer if you changed that setting), and allow for replication. If you suspect compromise, follow the same two-reset procedure as part of your incident response plan. Learn more: [Active Directory Forest Recovery - Reset the krbtgt password](/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-reset-the-krbtgt-password)

#### AD Certificate Services

- **[02.30] Remove dangerous certificate templates**: no template that combines all three: the enrollee supplies the subject, the client authentication extended key usage (EKU) is set, and low-privileged groups can enroll. Learn more: [Certificate security posture assessments (Microsoft Defender for Identity)](/en-us/defender-for-identity/security-posture-assessments/certificates)
    - **[02.30.1] Check:** template permissions and *Supply in the request* settings on every published template.
- **[02.31] Protect web enrollment from NTLM relay** (HTTPS with Extended Protection for Authentication), or remove web enrollment if unused. Learn more: [Certificate security posture assessments (Microsoft Defender for Identity)](/en-us/defender-for-identity/security-posture-assessments/certificates)
- **[02.32] Review AD CS against the Microsoft Defender for Identity certificate security assessments.** Learn more: [Certificate security posture assessments (Microsoft Defender for Identity)](/en-us/defender-for-identity/security-posture-assessments/certificates)

#### AD Federation Services

- **[02.33] Migrate apps to Microsoft Entra ID and convert federated domains to managed authentication** where possible. That removes the token-signing key as a target. Learn more: [Migrate from federation to cloud authentication](/en-us/entra/identity/hybrid/connect/migrate-from-federation-to-cloud-authentication)
- **[02.34]**If you keep AD FS, the token-signing certificate and its servers are tier 0.
    - **[02.34.1] Check:** every federated domain matches what you expect.

#### Microsoft Entra Connect Sync and Cloud Sync

- **[02.35] Treat the sync server as tier 0** and keep it on a current version. As of December 2026, Microsoft requires Microsoft Entra Connect Sync version 2.6.84.0 or later with application-based authentication by 7 April 2027. Learn more: [Prerequisites for Microsoft Entra Connect](/en-us/entra/identity/hybrid/connect/how-to-connect-install-prerequisites)
- **[02.36] Turn on password hash sync even if federated** (for leaked-credential detection and as a fallback). Learn more: [What is password hash synchronization with Microsoft Entra ID?](/en-us/entra/identity/hybrid/connect/whatis-phs)

#### Jump boxes / bastion hosts

- **[02.37] Never expose RDP, SSH or WinRM directly to the internet.** Learn more: [What is Azure Bastion?](/en-us/azure/bastion/bastion-overview); [Enable just-in-time access](/en-us/azure/defender-for-cloud/enable-just-in-time-access)
    - **[02.37.1] Check:** no network security group (NSG) or firewall rule allows 3389/22/5985/5986 from *Any*.
- **[02.38] Require phishing-resistant MFA to sign in**, and allow no internet browsing or email. Learn more: [Get started with phishing-resistant passwordless authentication deployment in Microsoft Entra ID](/en-us/entra/identity/authentication/how-to-plan-prerequisites-phishing-resistant-passwordless-authentication)

## Detection

- **[02.39] Send domain controller logs to a SIEM before they roll over.**
    - **[02.39.1] Check:** DC Security logs are forwarded to a SIEM (by Azure Monitor Agent or Windows Event Forwarding). Otherwise, the log is large enough to cover your investigation window: at least 90 days; aim for 1 year. Learn more: [Connect Microsoft Sentinel to other Microsoft services with a Windows agent-based data connector](/en-us/azure/sentinel/connect-services-windows-based)
    - **[02.39.2] Check:** advanced audit policy covers Account Logon, Account Management, DS Access (Directory Service Changes), Logon/Logoff and Kerberos service ticket operations. Learn more: [Configure Windows event auditing (Microsoft Defender for Identity)](/en-us/defender-for-identity/deploy/configure-windows-event-collection)
- **[02.40] Alert on tier 0 group membership changes** (Domain Admins, Enterprise Admins, Schema Admins, Administrators, Account Operators, Backup Operators) and new accounts in tier 0 organizational units (OUs).
- **[02.41] Monitor AD CS.** Turn on certification authority (CA) auditing (`certutil -setreg CA\AuditFilter 127`), then restart the Certificate Services service and turn on the Audit Certification Services audit policy (Success and Failure). Review certificate requests and issuance for privileged identities. Scripts are provided as a guide and should only be used to influence the scripts your team writes. Sample commands are provided as is, without warranty. Learn more: [Configure Windows event auditing (Microsoft Defender for Identity)](/en-us/defender-for-identity/deploy/configure-windows-event-collection)
- **[02.42] Monitor AD FS and federation.**
    - **[02.42.1]** Collect AD FS audit events. Learn more: [Configure Windows event auditing (Microsoft Defender for Identity)](/en-us/defender-for-identity/deploy/configure-windows-event-collection)
    - **[02.42.2]** In the Microsoft Entra audit logs (`AuditLogs` table), alert on *Set federation settings on domain*, *Set domain authentication* and *Add unverified domain*. Learn more: [Microsoft Entra audit log categories and activities](/en-us/entra/identity/monitoring-health/reference-audit-activities)
- **[02.43] Watch the sync accounts.** Alert on sign-ins by the Microsoft Entra Connect Sync account in Microsoft Entra ID from anywhere other than the sync server. With application-based authentication, watch the service principal sign-in logs instead.
- **[02.44] Log Key Vault access.**
    - **[02.44.1] Check:** each vault's Diagnostic settings send AuditEvent to Log Analytics. Learn more: [Azure Key Vault logging](/en-us/azure/key-vault/general/logging)
    - **[02.44.2]** Alert on spikes in SecretGet, access from unfamiliar identities or IP addresses, permission changes and purge operations. Microsoft Defender for Key Vault also alerts on suspicious activity (see Azure Key Vault).
- **[02.45] Log the build system.**
    - **[02.45.1] Check:** Azure DevOps auditing (in public preview as of December 2026, off by default, and only for organizations connected to Microsoft Entra ID) is turned on and streamed to your SIEM, and GitHub audit log streaming is on. Learn more: [Create audit streaming for Azure DevOps](/en-us/azure/devops/organizations/audit/auditing-streaming?view=azure-devops)
    - **[02.45.2]** Alert on new full-scoped PATs, service connection changes and new pipeline permissions.