---
title: Secure high-privilege accounts | Microsoft Learn
description: Steps to secure Global Administrators and other privileged roles, emergency access accounts, privileged service accounts and tenant ownership.
canonicalUrl: https://learn.microsoft.com/en-us/security/saf/scenarios/minimize-damage/ai-enabled-attacks-secure-high-privilege-accounts
platformId: 2fa5a659-7a64-0090-58d1-b507ae5d791b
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
document_id: 23086a9c-376a-c4dc-2787-775ccc9f2f93
document_version_independent_id: 23086a9c-376a-c4dc-2787-775ccc9f2f93
original_content_git_url: https://github.com/MicrosoftDocs/security-pr/blob/live/security-docs/saf/scenarios/minimize-damage/ai-enabled-attacks-secure-high-privilege-accounts.md
site_name: Docs
depot_name: MSDN.security-docs
schema: Conceptual
toc_rel: ../../../zero-trust/toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.security-docs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_url: ''
asset_id: saf/scenarios/minimize-damage/ai-enabled-attacks-secure-high-privilege-accounts
moniker_range_name: ''
source_path: security-docs/saf/scenarios/minimize-damage/ai-enabled-attacks-secure-high-privilege-accounts.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/security/blob/main/security-docs/saf/scenarios/minimize-damage/ai-enabled-attacks-secure-high-privilege-accounts.md
---

# Secure high-privilege accounts

Work through this guide from top to bottom, with your Microsoft team if you have one.

Important

AI is increasing the speed and scale of attacks, so this guidance can change quickly as we learn from new incidents. Act on it now, and check the date on this page each time you return.

Control numbers: each control in this guide has a number in square brackets (for example, [01.13]). Each point under a control adds a further number ([01.13.1]), and each level further in adds another. Notes, limits and links that add to the point above have no number of their own. You can quote these numbers in your own notes and in questions to Microsoft.

| Scope | Source | How to read this |
| --- | --- | --- |
| Global Administrators and other privileged Microsoft Entra roles, emergency access (break-glass) accounts, privileged service accounts, and tenant and billing ownership. | [Quickly put basic security defenses in place against AI-enabled attacks](ai-enabled-attacks-tactical#secure-high-privilege-accounts), section Secure high-privilege accounts. | Start with Quick wins (day 1). Each action sets a target state; Check tells you what to verify. |

**[01.01]** Weigh each recommendation against your organization's policies and practices. If a recommendation isn't practical, record that and skip it. If a recommendation needs an exception, for example because a local regulation requires a different approach, weigh the risk and record the exception and its reason. This guidance isn't legal advice.

## What responders have observed

Observations from Microsoft incident responders and a Microsoft Threat Intelligence blog post (5 November 2026) explain why the controls below matter. Read the post: [Threat actors use agentic AI tooling to find and abuse exposed secrets](https://www.microsoft.com/en-us/security/blog/2026/11/05/threat-actors-use-agentic-ai-tooling-to-find-and-abuse-exposed-secrets/)

- **[Privileged accounts](/en-us/entra/identity/role-based-access-control/privileged-roles-permissions?tabs=admin-center) are the most direct way to take control of the tenant.** Responders see attackers go after Global Administrators, synced admin accounts, and service accounts that hold directory roles.
- **Phishing-resistant authentication has stopped account takeover attempts.** A FIDO2 security key (a hardware passkey) can stop an attempted takeover, even when the attacker targets an emergency access (break-glass) account.
- **Admin access is often over-provisioned and lacks clear ownership:** too many Global Administrators, standing (always-on) access, and billing or tenant ownership tied to people who have left.

## Quick wins (day 1)

Each action takes less than a day. The rest of the page is reference material.

- **[01.02] Count your Global Administrators.** Bring them below five, including the two break-glass accounts, and remove privileged role assignments nobody can justify (see Privileged roles). Learn: [Best practices for Microsoft Entra roles](/en-us/entra/identity/role-based-access-control/best-practices)
- **[01.03] Test your break-glass accounts today.** Sign in with each one using its FIDO2 key, record the test, and set an alert on every use (see Break-glass accounts and Detection). If they don't have FIDO2 keys yet, start with Break-glass accounts. Learn: [Manage emergency access accounts in Microsoft Entra ID](/en-us/entra/identity/role-based-access-control/security-emergency-access)
- **[01.04] Get admins ready for phishing-resistant multifactor authentication (MFA).** Enable passkeys (FIDO2) and Temporary Access Pass (TAP), start the built-in admin template in report-only mode, and check every admin has registered a method (see Admin authentication). Learn: [How to enable passkeys (FIDO2) in Microsoft Entra ID](/en-us/entra/identity/authentication/how-to-authentication-passkeys-fido2); [Configure Temporary Access Pass to register passwordless authentication methods](/en-us/entra/identity/authentication/howto-authentication-temporary-access-pass); [Require phishing-resistant multifactor authentication for administrators](/en-us/entra/identity/conditional-access/policy-admin-phish-resistant-mfa)
- **[01.05] Block self-service password reset (SSPR) for admins.** Set AllowedToUseSspr to false on the tenant authorization policy (see Admin authentication). Learn: [Password policies and account restrictions in Microsoft Entra ID: administrator reset policy differences](/en-us/entra/identity/authentication/concept-sspr-policy#administrator-reset-policy-differences)
- **[01.06] Block legacy authentication and device code flow.** Start in report-only mode (see Tenant-wide baseline). Learn: [Block legacy authentication with Conditional Access](/en-us/entra/identity/conditional-access/policy-block-legacy-authentication); [Block authentication flows with Conditional Access policy](/en-us/entra/identity/conditional-access/policy-block-authentication-flows)
- **[01.07] Find synced and shared admin accounts.** Look for role holders with onPremisesSyncEnabled = true or with only non-interactive sign-ins, and plan dedicated cloud-only replacements (see Privileged roles).
- **[01.08] Reduce root-scope and management group access.** No one holds a standing User Access Administrator assignment at Azure root scope ("/"), and management group role assignments are justified (see Tenant, billing, root-scope and partner access). Learn: [Elevate access to manage all Azure subscriptions and management groups](/en-us/azure/role-based-access-control/elevate-access-global-admin)
- **[01.09] Review partner access.** Remove delegated admin privileges (DAP) and partners you no longer use (see Tenant, billing, root-scope and partner access). Learn: [Introduction to granular delegated admin privileges (GDAP)](/en-us/partner-center/customers/gdap-introduction); [Manage Microsoft-certified solution provider partner relationships](/en-us/microsoft-365/commerce/manage-partners)
- **[01.10] Keep the Microsoft Entra logs.** Send them to Log Analytics or your security information and event management (SIEM) system, and alert on break-glass sign-ins and role changes outside Privileged Identity Management (PIM) (see Detection). Logs aren't retroactive: you only have events from the day you start sending them. Learn: [Integrate Microsoft Entra logs with Azure Monitor logs](/en-us/entra/identity/monitoring-health/howto-integrate-activity-logs-with-azure-monitor-logs)

## Protection

### Privileged roles

1. **[01.11] Keep Global Administrators below five,** including the two break-glass accounts. Make the others eligible through PIM, with a named deputy, so no single person is a dependency. Learn: [Best practices for Microsoft Entra roles](/en-us/entra/identity/role-based-access-control/best-practices)
2. **[01.12] Make Global Administrator (and other privileged roles) just-in-time** using Privileged Identity Management (PIM), so admins activate a role only when they need it. Learn: [Configure Microsoft Entra role settings in Privileged Identity Management](/en-us/entra/id-governance/privileged-identity-management/pim-how-to-change-default-settings)
    - **[01.12.1]** Role settings (at minimum Global Administrator, Privileged Role Administrator, Privileged Authentication Administrator and Security Administrator): activation should require MFA or a phishing-resistant authentication context, plus justification.
    - **[01.12.2]** Keep the maximum activation short, for example 2–4 hours (good practice beyond Microsoft Learn guidance; the default is 8 hours).
    - **[01.12.3]** Require approval to activate every privileged role (all roles Microsoft Entra marks as PRIVILEGED; this label is in preview as of December 2026), not only Global Administrator. Learn: [Privileged roles and permissions in Microsoft Entra ID (preview)](/en-us/entra/identity/role-based-access-control/privileged-roles-permissions?tabs=admin-center)
    - **[01.12.4]** Name at least two approvers who are independent of the requester, with cover for nights and holidays. For example, the identity service owner and a security duty manager. Approvers don't need an admin role themselves. That avoids a circular dependency when only one person holds Global Administrator. This can also help you demonstrate the four-eyes principle to auditors.
    - **[01.12.5]** Keep the break-glass accounts as permanent active assignments, not PIM-eligible (see Break-glass accounts below).
3. **[01.13] Use dedicated cloud-only admin accounts**for every privileged role, not just Global Administrators.
    - **[01.13.1] Check:** no role holder has onPremisesSyncEnabled = true. Admin accounts are separate from daily-use accounts, use an \*.onmicrosoft.com user principal name (UPN), and have no mailbox or productivity licenses (identity licenses are fine).
    - **[01.13.2]** The same applies to admins of on-premises Exchange Server, SharePoint Server and edge devices (VPN gateways, firewalls, remote access appliances). Give them dedicated admin accounts and phishing-resistant MFA where the product supports it (see [Secure internet-facing applications](ai-enabled-attacks-secure-internet-facing-applications)).
4. **[01.14] Remove highly privileged service accounts**(user accounts holding directory roles that scripts or apps use).
    - **[01.14.1] Check:** look for role holders whose sign-ins are only non-interactive, or that are excluded from MFA or Conditional Access (CA) policies.
    - **[01.14.2]** Replace them with a managed identity or a least-privilege workload identity. See [Secure app identities](ai-enabled-attacks-secure-app-identities).

### Break-glass accounts

1. **[01.15] Keep two cloud-only break-glass accounts** with permanent active Global Administrator. They have an \*.onmicrosoft.com UPN, aren't synced, aren't licensed, aren't tied to a named person, and don't depend on anyone's phone. Learn: [Manage emergency access accounts in Microsoft Entra ID](/en-us/entra/identity/role-based-access-control/security-emergency-access)
2. **[01.16] Protect them with FIDO2 hardware keys.** Good practice beyond Microsoft Learn guidance, which recommends passkeys (FIDO2) for emergency access accounts: Register at least two keys per account and store them in separate secure locations (for example, one on-site safe, one off-site). Have more than one custodian so access never depends on a single person. Store keys sealed and under dual control, and log every access to the safe.
3. **[01.17] Exclude break-glass accounts from the phishing-resistant admin policy.**They still sign in with FIDO2 passkeys (see step 2), and those keys are different from the methods your normal admins use.
    - **[01.17.1]** Following Microsoft guidance, exclude them from any enforced Conditional Access policy that blocks or restricts sign-in. The FIDO2 key protects the account, and a misconfigured policy can't lock you out.
    - **[01.17.3]** Test sign-in after every Conditional Access change and alert on every use. If you depart from this guidance, document the decision as a risk acceptance signed by accountable management (for example, the chief information security officer (CISO)).
4. **[01.18] Test break-glass sign-in every 90 days**, and after any CA or authentication method change. Record who tested it and when. Keep these records as audit evidence.

### Admin authentication

1. **[01.19] Target the admin Conditional Access policy to roles, not just to groups.** Start from the built-in template *Require phishing-resistant multifactor authentication for administrators*. Learn: [Require phishing-resistant multifactor authentication for administrators](/en-us/entra/identity/conditional-access/policy-admin-phish-resistant-mfa)
    - **[01.19.1]** Grant: Require authentication strength = **Phishing-resistant MFA**. Resources: **All resources.**
    - **[01.19.2]** Exclude: both break-glass accounts under Users and groups (see Break-glass accounts).
    - **[01.19.3]**Roles: at least the roles the template selects: Global Administrator, Application Administrator, Authentication Administrator, Billing Administrator, Cloud Application Administrator, Conditional Access Administrator, Exchange Administrator, Helpdesk Administrator, Password Administrator, Privileged Authentication Administrator, Privileged Role Administrator, Security Administrator, SharePoint Administrator and User Administrator,
        - **[01.19.3.1]** plus Intune Administrator,
        - **[01.19.3.2]** plus any other role you use that Microsoft Entra labels PRIVILEGED (the label is in preview; for example, Hybrid Identity Administrator, Teams Administrator).
    - **Watch out:** Conditional Access only applies to built-in roles. Administrative-unit-scoped and custom role assignments **aren't covered**, so check for them separately. Role-targeted policies also apply only while a role is active. For PIM-eligible admins, protect activation with the authentication context in the PIM role settings (see Privileged roles), in a separate policy. Learn: [List Microsoft Entra role assignments](/en-us/entra/identity/role-based-access-control/view-assignments); [Configure Microsoft Entra role settings in Privileged Identity Management](/en-us/entra/id-governance/privileged-identity-management/pim-how-to-change-default-settings)
    - **[01.19.4]** Run in report-only mode first. Before you switch the policy On, enable the phishing-resistant methods (next step) and confirm every admin has one registered.
2. **[01.20] Enable phishing-resistant methods *before* enforcing them.** The authentication strength does nothing if the methods are off. Learn: [How to enable passkeys (FIDO2) in Microsoft Entra ID](/en-us/entra/identity/authentication/how-to-authentication-passkeys-fido2)
    - **Note:** Microsoft Authenticator *passwordless phone sign-in* isn't phishing-resistant. A passkey stored in Microsoft Authenticator is. Learn: [Conditional Access authentication strengths](/en-us/entra/identity/authentication/concept-authentication-strengths)
3. **[01.21]** Finish moving off legacy per-user MFA, admins first. Learn: [Microsoft Entra recommendation: Switch from per-user MFA to Conditional Access MFA](/en-us/entra/identity/monitoring-health/recommendation-turn-off-per-user-mfa)
4. **[01.22] Block self-service password reset for admins.** Admin SSPR is on by default and separate from user SSPR. Set AllowedToUseSspr to false on the tenant authorization policy; the change can take up to 60 minutes. Learn: [Password policies and account restrictions in Microsoft Entra ID: administrator reset policy differences](/en-us/entra/identity/authentication/concept-sspr-policy#administrator-reset-policy-differences)
    - **[01.22.1]** If administrators are in scope of the user SSPR policy, exclude them from it explicitly; otherwise they're prompted to register but can't register any methods.
5. **[01.23] Restrict access to the Microsoft Entra admin center** for non-admins. This restriction matters less against automated, AI-driven attacks because it doesn't block Microsoft Graph or PowerShell. Learn: [What are the default user permissions in Microsoft Entra ID?](/en-us/entra/fundamentals/users-default-permissions)

### Tenant, billing, root-scope and partner access

1. **[01.24] Check who owns billing and tenant setup**: no departed staff, no single-person dependency, and no unaccounted-for personal or work accounts. Learn: [Understand your Microsoft business billing account](/en-us/microsoft-365/commerce/manage-billing-accounts?view=o365-worldwide) (Microsoft 365); [Manage access to Azure billing](/en-us/azure/cost-management-billing/manage/manage-billing-access) (Azure)
2. **[01.25]** Keep Azure root-scope access closed: no one holds a standing User Access Administrator assignment at root scope ("/"). Remove elevated access after use. Learn: [Elevate access to manage all Azure subscriptions and management groups](/en-us/azure/role-based-access-control/elevate-access-global-admin)
3. **[01.26]** Review partner and delegated access. Learn: [Introduction to granular delegated admin privileges (GDAP)](/en-us/partner-center/customers/gdap-introduction); [Manage Microsoft-certified solution provider partner relationships](/en-us/microsoft-365/commerce/manage-partners)

### Tenant-wide baseline (also protects admins)

**[01.27]** These policies apply to all users. Exclude the break-glass accounts from each enforced policy (see Break-glass accounts).

1. **[01.28] Require MFA for every user.** Learn: [Require multifactor authentication for all users](/en-us/entra/identity/conditional-access/policy-all-users-mfa-strength)
    - **[01.28.1]** If users need the Microsoft Authenticator app, clarify whether they can use private smartphones.
    - **[01.28.2]** Where private smartphones can't be required, offer FIDO2 security keys as the alternative.
2. **[01.29] Retire SMS, voice, and email** one-time codes. Learn: [Authentication methods policy overview](/en-us/entra/identity/authentication/concept-authentication-methods-manage)
3. **[01.30] Block legacy authentication**. Learn: [Block legacy authentication with Conditional Access](/en-us/entra/identity/conditional-access/policy-block-legacy-authentication)
    - **[01.30.1]** Run in report-only mode first, and inform affected users and app owners.
4. **[01.31] Block device code** flow. Learn: [Block authentication flows with Conditional Access policy](/en-us/entra/identity/conditional-access/policy-block-authentication-flows)
    - **[01.31.1]** Exclude meeting-room devices only through one dedicated group. Make it role-assignable (this can only be set when the group is created) or put it in a restricted management administrative unit, so only privileged admins can change it. Alert on changes to its membership. Learn: [Use Microsoft Entra groups to manage role assignments](/en-us/entra/identity/role-based-access-control/groups-concept); [Restricted management administrative units in Microsoft Entra ID](/en-us/entra/identity/role-based-access-control/admin-units-restricted-management)
    - **[01.31.2]** Run in report-only mode first, and inform affected users and app owners.
5. **[01.32]** Consider blocking Azure Resource Manager (Windows Azure Service Management API), Microsoft Graph Command Line Tools, and Graph Explorer for non-admin users. This policy covers user accounts only, not workload identities. Test the policy in report-only mode first: blocking Azure Resource Manager (the Windows Azure Service Management API) also blocks the Azure portal, the Microsoft Entra admin center, and Azure command-line tools for those users. Learn: [Conditional Access target resources (Windows Azure Service Management API)](/en-us/entra/identity/conditional-access/concept-conditional-access-cloud-apps)
    - **[01.32.1] Check:** a CA policy that includes all users, excludes an admin/developer group, and blocks these resources: *Windows Azure Service Management API*, *Microsoft Graph Command Line Tools* (14d82eec-204b-4c2f-b7e8-296a70dab67e), and *Graph Explorer* (de8bc8b5-d9f9-48b1-a8ad-b748da725064). Learn: [Verify first-party Microsoft applications in sign-in reports](/en-us/troubleshoot/entra/entra-id/governance/verify-first-party-apps-sign-in)
    - **[01.32.2]** If the service principal for one of these apps doesn't exist yet, create it with `New-MgServicePrincipal -AppId <id>` so you can target it. This command requires permission to create service principals (for example, `Application.ReadWrite.All`). Scripts are provided as a guide and should only be used to influence the scripts your team writes. Sample commands are provided as-is, without warranty. Learn: [New-MgServicePrincipal (Microsoft Graph PowerShell)](/en-us/powershell/module/microsoft.graph.applications/new-mgserviceprincipal)

### Don't let on-premises compromise reach the cloud

1. **[01.33]**Stop syncing on-premises admin and service accounts.
    - **[01.33.1] Check:** Microsoft Entra Connect Sync or Cloud Sync scoping (organizational unit (OU) or group filtering) excludes admin OUs, service accounts, and tier 0 (control plane) groups. Learn: [Microsoft Entra Connect Sync: Configure filtering](/en-us/entra/identity/hybrid/connect/how-to-connect-sync-configure-filtering); [Microsoft Entra Cloud Sync: scope provisioning to specific users and groups](/en-us/entra/identity/hybrid/cloud-sync/how-to-configure#scope-provisioning-to-specific-users-and-groups)
    - **[01.33.2]** Tier 0 is the legacy name for the control plane in the [enterprise access model](/en-us/security/privileged-access-workstations/privileged-access-access-model). What counts as tier 0 is defined in [Secure identity stores and systems](ai-enabled-attacks-secure-identity-stores-and-systems) (Identify and label your tier 0).
2. **[01.34]** Block cloud-account takeover through sync matching: turn on `BlockSoftMatch` and block cloud object takeover through hard match (`BlockCloudObjectTakeoverThroughHardMatch`). Learn: [Microsoft Entra Connect Sync service features](/en-us/entra/identity/hybrid/connect/how-to-connect-syncservice-features); [Harden your Microsoft Entra Connect server](/en-us/entra/identity/hybrid/connect/how-to-connect-install-prerequisites#harden-your-microsoft-entra-connect-server)
    - **Note:**`BlockSoftMatch` can cause `InvalidSoftMatch` errors for new hybrid-joined devices. If you need soft matching for a hybrid join, turn `BlockSoftMatch` off temporarily, then turn it back on.
3. **[01.35] Don't let cloud admins depend on anything on-premises**: no synced groups granting roles, no federated authentication for admin UPNs, and no on-premises-managed MFA.

To limit the reverse path, from a cloud compromise to on-premises systems, protect the on-premises identity systems and the sync servers that connect them, as described in [Secure identity stores and systems](ai-enabled-attacks-secure-identity-stores-and-systems).

## Detection

1. **[01.36]** Keep Microsoft Entra logs somewhere that outlasts default retention. Learn: [Microsoft Entra data retention](/en-us/entra/identity/monitoring-health/reference-reports-data-retention)
    - **[01.36.1] Check:** the Microsoft Entra diagnostic setting sends the log categories AuditLogs, SignInLogs, NonInteractiveUserSignInLogs, ServicePrincipalSignInLogs, ManagedIdentitySignInLogs, RiskyUsers, UserRiskEvents and MicrosoftGraphActivityLogs to Log Analytics or Microsoft Sentinel (or another SIEM). Keep at least 90 days; aim for 1 year. Learn: [Configure Microsoft Entra diagnostic settings for activity logs](/en-us/entra/identity/monitoring-health/howto-configure-diagnostic-settings); [Send Microsoft Entra ID data to Microsoft Sentinel](/en-us/azure/sentinel/connect-azure-active-directory)
    - **[01.36.2]** Restrict who holds Log Analytics Contributor or Data Purger on the workspace: both roles can purge log data. Learn: [Manage personal data in Azure Monitor Logs](/en-us/azure/azure-monitor/logs/personal-data-mgmt)
2. **[01.37] Alert on any break-glass sign-in** and any change to break-glass accounts or their authentication methods. Learn: [Manage emergency access accounts in Microsoft Entra ID: monitor sign-in and audit logs](/en-us/entra/identity/role-based-access-control/security-emergency-access#monitor-sign-in-and-audit-logs)
3. **[01.38]**Alert on privileged role changes made outside PIM.
    - **[01.38.1] Check:** AuditLogs alerts for Add member to role, Add eligible member to role and Add member to role outside of PIM (permanent). Learn: [Microsoft Entra audit log categories and activities](/en-us/entra/identity/monitoring-health/reference-audit-activities)
    - **[01.38.2] Check:** someone reviews the PIM security alerts, for example There are too many Global Administrators, Roles are being assigned outside of Privileged Identity Management and Administrators aren't using their privileged roles. Learn: [Configure security alerts for Microsoft Entra roles in Privileged Identity Management](/en-us/entra/id-governance/privileged-identity-management/pim-how-to-configure-security-alerts)
4. **[01.39]**Alert on changes to Conditional Access and authentication policy.
    - **[01.39.1] Check:** AuditLogs alerts for *Add/Update/Delete conditional access policy*, named location changes, authentication methods policy changes and authorization policy changes.
5. **[01.40]**Alert on Azure changes that create exposure: new public IP addresses, network security group rules that open inbound access, and web application firewall (WAF) policy changes.
    - **[01.40.1] Check:** the Azure Activity log operations listed in [Secure internet-facing applications](ai-enabled-attacks-secure-internet-facing-applications#detection) ([04.89.1]).
6. **[01.41] Alert on new authentication methods registered on admin accounts** (*User registered security info*, *Admin registered security info*), especially just after a Temporary Access Pass (TAP) is issued.
7. **[01.42]**Use risk signals for admins.
    - **[01.42.1] Check:** CA policies for **sign-in risk** (High → block, or require phishing-resistant MFA) and **user risk** (High → Require risk remediation, which forces a secure password change for users with passwords) cover admins. Someone reviews Microsoft Entra ID Protection &gt; Risky users / Risky sign-ins weekly. Learn: [Configure and enable risk policies](/en-us/entra/id-protection/howto-identity-protection-configure-risk-policies)
    - **[01.42.2]** If Microsoft Defender XDR is present, make sure Microsoft Entra ID Protection and Microsoft Defender for Cloud Apps alerts flow into the incident queue.
    - **[01.42.3]** In the Defender portal, check Settings &gt; Microsoft Defender XDR &gt; Alert service settings: Microsoft Entra ID Protection alerts default to high-risk detections only (preview setting). Choose the risk levels your security operations team wants. Learn: [Investigate alerts in Microsoft Defender XDR](/en-us/defender-xdr/investigate-alerts)
8. **[01.43]**Review posture regularly.
    - **[01.43.1] Check:** Microsoft Entra admin center &gt; Overview &gt; Recommendations and Identity Secure Score. Review findings monthly. Learn: [What are Microsoft Entra recommendations?](/en-us/entra/identity/monitoring-health/overview-recommendations)