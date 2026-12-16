---
title: Quickly put basic security defenses in place against AI-enabled attacks | Microsoft Learn
description: The configuration and process changes Microsoft Incident Response most often finds missing in compromised environments, and where to find the steps.
canonicalUrl: https://learn.microsoft.com/en-us/security/saf/scenarios/minimize-damage/ai-enabled-attacks-tactical
platformId: 4e4eab3b-dd4d-6d5b-e194-73ea433aa16d
locale: en-us
uhfHeaderId: MSDocsHeader-Security
page_type: conceptual
breadcrumb_path: /security/breadcrumb/toc.json
feedback_system: Standard
feedback_help_link_type: ''
ms.author: mas
author: rayne-wiselman
ms.service: security
ms.topic: concept-article
ms.date: 2026-12-15T00:00:00Z
document_id: 65cc59ac-a34c-24c6-7654-4f5bae0edda6
document_version_independent_id: 65cc59ac-a34c-24c6-7654-4f5bae0edda6
original_content_git_url: https://github.com/MicrosoftDocs/security-pr/blob/live/security-docs/saf/scenarios/minimize-damage/ai-enabled-attacks-tactical.md
site_name: Docs
depot_name: MSDN.security-docs
schema: Conceptual
toc_rel: ../../../zero-trust/toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.security-docs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_url: ''
asset_id: saf/scenarios/minimize-damage/ai-enabled-attacks-tactical
moniker_range_name: ''
source_path: security-docs/saf/scenarios/minimize-damage/ai-enabled-attacks-tactical.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/security/blob/main/security-docs/saf/scenarios/minimize-damage/ai-enabled-attacks-tactical.md
---

# Quickly put basic security defenses in place against AI-enabled attacks

These configuration and process changes are the ones that Microsoft Incident Response most often finds missing in compromised environments. No control stops every attack, but these controls are most likely to slow attackers down and limit the damage. With executive sponsorship and urgent priority, most organizations can put most of these controls in place within days or weeks.

Work through this guide from top to bottom, with your Microsoft team if you have one, and record what you discussed and decided.

Important

AI is increasing the speed and scale of attacks, so this guidance can change quickly as we learn from new incidents. Act on it now, and check the date on this page each time you return.

Control numbers: each control in this guide has a number in square brackets (for example, [00.09]). You can quote these numbers in your own notes and in questions to Microsoft.

## An AI-enabled threat landscape

AI-enabled attacks don't change the fundamentals of security, but they increase the urgency and the scale.

A human attacker, or a team of them, works with some caution and can eventually run out of ideas. An attacker using AI agents can run many of them at once, and the agents keep trying techniques continuously. Reevaluate controls that appear to be in place but aren't enforced against persistent, automated attempts.

This article summarizes the recommendations by area. Each recommendation links to the Microsoft Learn article with the settings and steps.

This article is a focused call to action: tactical security basics for an enhanced threat environment. Where a recommendation differs from published Microsoft guidance, this article says so and explains the trade-off.

You can work through the recommendations manually in the admin portals, or ask an AI assistant that your organization approves for this content to explain how to implement an item and its trade-offs. Check any AI-generated advice against the linked Microsoft Learn documentation, and apply changes through your normal change process.

The recommendations use Microsoft and Microsoft Defender products. If you use other products, achieve the same outcome with them.

## Before you start

Before making any changes, ensure three things are clear:

- **[00.01] Accountability:** Who in management approves the changes, and which regulatory obligations apply?
- **[00.02] Stakeholders:** Who needs to be consulted or informed? For example, data protection, staff representatives where they exist, and the change advisory board.
- **[00.03] Rollout:** How will you introduce changes without unnecessary disruption? Test each change first without enforcing it, then roll it out in controlled phases. Every change should have a named owner, a test, and a way to reverse it.

**[00.04]** Some of these changes can disrupt users or applications. Depending on the threat and how urgent the situation is, some business disruption might be better than an ongoing compromise. The chief information security officer (CISO) or IT team might need to get that approval in advance so they can act quickly.

These recommendations draw on the work of Microsoft Incident Response (formerly the Detection and Response Team (DART)): what responders find in compromised environments, and what would have stopped the attack or limited the damage. Learn more: [Meet DART, the people behind Microsoft Incident Response](https://techcommunity.microsoft.com/blog/microsoft-defender-experts/meet-dart-the-people-behind-microsoft-incident-response/4457416)

They're grouped into five areas: being ready to respond, privileged accounts, identity systems, application identities, and internet-facing systems. AI-enabled attackers now find and exploit these gaps faster and at greater scale than before. Treat each section as a set of priorities to agree with your teams, not a checklist to complete in one go.

## Response readiness

In almost every incident, the first hours decide how much damage is done. Responders regularly see organizations lose that time: they don't know how to contain a compromised application, they can't see what happened because logs are missing, or they're unsure who decides on reporting to the authorities.

**Objective:** Make decisions, plans, and visibility available before an incident, so the organization can contain an attack quickly, recover in a controlled way, and meet its legal obligations without improvising under pressure.

- **[00.05] Prepare a recovery plan for a compromised application in advance:** Plan the order now. Preserve evidence first, then disable the app and block new app creation. Wait at least 90 minutes (longer if a token lifetime policy applies; around 24 hours for managed identities) for access tokens already issued to expire. Then rotate secrets: the app's own credentials and any secrets it could read. Changing secrets alone leaves attackers in. Use [Contain and recover from an active AI-enabled intrusion in Microsoft cloud](ai-enabled-attacks-contain-recover) as your starting plan. It describes how Microsoft Incident Response contains and recovers from compromised Microsoft Entra accounts, applications, Azure resources, and Microsoft 365 access, in a set order. Learn more: [Incident response playbook: compromised and malicious applications](/en-us/security/zero-trust/security-operations-playbook-compromised-malicious-app)
- **[00.06] Don't assume a brand-new cloud environment will solve a compromise:** Don't rush to rebuild in a new cloud environment after a breach; it's costly and disruptive, and the weaknesses move with you. Remove the attacker and fix the root cause.
- **[00.07] Make sure the security team can see every critical system:** Ensure every business-critical system records security-relevant activity and sends it to central monitoring, so attacks are detected early and incidents can be investigated. Learn more: [Microsoft Sentinel data connectors](/en-us/azure/sentinel/connect-data-sources)
- **[00.08] Know the legal deadlines for reporting a cyber incident and make one person accountable for meeting them:** Regulations that apply to your organization might require incidents to be reported to the authorities within strict and sometimes overlapping timeframes, sometimes in several stages. Find out now which rules apply to your organization and what deadlines they set. Check regional reporting deadlines with your legal team. This article isn't legal advice.

## Secure high-privilege accounts

A compromised privileged account can give an attacker full control. One compromised administrator can create accounts, change security policies, read company data, and lock the organization out of its own environment. Automated attackers look for these accounts first, and every unnecessary or poorly protected one is another way in.

**Objective:** Keep the number of privileged accounts as small as possible, give each one a named owner, protect them with the strongest sign-in methods, and ensure the organization can always regain control through tested emergency access.

- **[00.09] Keep the number of accounts with full administrative control below five:** Limit full administrative control (the Global Administrator role) to fewer than five accounts, including the two emergency-access accounts. Remove unjustified access, and grant elevated rights only when needed, such as with just-in-time activation in Privileged Identity Management (PIM; requires Microsoft Entra ID P2 or Microsoft Entra ID Governance), to reduce the risk of a full takeover. Learn more: [Microsoft Entra ID Governance licensing fundamentals](/en-us/entra/id-governance/licensing-fundamentals); [Best practices for Microsoft Entra roles](/en-us/entra/identity/role-based-access-control/best-practices); [What is Microsoft Entra Privileged Identity Management?](/en-us/entra/id-governance/privileged-identity-management/pim-configure)
- **[00.10] Require phishing-resistant sign-in for all administrators:** Ensure every admin uses a sign-in method that can't be phished, so stolen passwords or one-time codes can't unlock privileged access. Turn phishing-resistant methods on before you enforce them. Learn more: [Require phishing-resistant multifactor authentication for administrators](/en-us/entra/identity/conditional-access/policy-admin-phish-resistant-mfa)
- **[00.11] Protect and test emergency-access accounts:** Keep two emergency access (break-glass) accounts that sign in with passkeys (FIDO2); alert on every use and test access every 90 days. Following Microsoft guidance, exclude them from enforced Conditional Access policies that block or restrict sign-in, including the phishing-resistant admin policy. Learn more: [Manage emergency access accounts in Microsoft Entra ID](/en-us/entra/identity/role-based-access-control/security-emergency-access)
- **[00.12] Use dedicated cloud-only admin accounts for every privileged role:** Use dedicated cloud-only accounts for every privileged role and stop syncing on-premises admin and service accounts, so an on-premises breach can't become a cloud takeover. Learn more: [Protect Microsoft 365 from on-premises attacks](/en-us/entra/architecture/protect-m365-from-on-premises-attacks)
- **[00.13] Identify, govern, and restrict service accounts:** Ensure each one has an owner, holds only the access it needs, is regularly reviewed, and remove those with excessive privileges. Learn more: [Governing Microsoft Entra service accounts](/en-us/entra/architecture/govern-service-accounts)
- **[00.14] Confirm who owns billing and tenant setup:** Ensure billing and tenant control sit only with current, named staff, shared by more than one person, so former employees or unknown accounts can't seize or lock out the environment. Learn more: [About administrator roles in the Microsoft 365 admin center](/en-us/microsoft-365/admin/add-users/about-admin-roles)
- **[00.15] Restrict access to the Microsoft Entra admin center for non-administrators:** Block non-administrators from the Microsoft Entra admin center (setting: Restrict access to Microsoft Entra administration portal) to limit casual exploration, recognizing it's a basic hygiene step that doesn't stop automated attacks using scripts or programmatic access. Learn more: [Default user permissions in Microsoft Entra ID](/en-us/entra/fundamentals/users-default-permissions)
- **[00.16] Detect misuse of privileged access:** Keep Microsoft Entra sign-in and audit logs at least 90 days (aim for 1 year), and alert on break-glass account use, role changes outside the approved process, and changes to security policies or admin sign-in methods. Microsoft Entra ID keeps these logs for 30 days at most, so send them to a Log Analytics workspace or your security information and event management (SIEM) system, and set its retention to at least 90 days. Learn more: [Manage data retention in a Log Analytics workspace](/en-us/azure/azure-monitor/logs/data-retention-configure); [Microsoft Entra data retention](/en-us/entra/identity/monitoring-health/reference-reports-data-retention); [Integrate Microsoft Entra logs with Azure Monitor logs](/en-us/entra/identity/monitoring-health/howto-integrate-activity-logs-with-azure-monitor-logs)
- **[00.17] Prepare for an admin compromise:** Keep a current list of administrators and an emergency-access runbook, preserve evidence before acting, contain and investigate the account, and name one person who decides on notification and tracks reporting deadlines. Learn more: [Incident response playbooks](/en-us/security/operations/incident-response-playbooks)

For the full steps, see [Secure high-privilege accounts](ai-enabled-attacks-secure-high-privilege-accounts).

## Secure identity stores and systems

Identity is the security perimeter. Most attacks today start with a stolen, guessed, or phished credential, not with a technical exploit. Weak verification methods, outdated sign-in protocols, and inconsistent policies give attackers easy ways around multifactor authentication (MFA), often without anyone noticing.

**Objective:** Ensure every sign-in to the organization is protected by strong, consistent, and centrally managed verification. Close the routes attackers use to get around it, and ensure no user or administrator falls outside the controls.

- **[00.18] Retire weak verification methods and finish moving to centrally managed MFA:** Phase out text (SMS), voice, and email codes and move all accounts to centrally managed MFA policies (the Authentication methods policy), administrators first, removing easily intercepted methods and inconsistent protection. The legacy MFA and self-service password reset (SSPR) policies stopped managing authentication methods on 30 September 2025, so confirm the migration is complete. Learn more: [Migrate MFA and SSPR policy settings to the Authentication methods policy](/en-us/entra/identity/authentication/how-to-authentication-methods-manage)
- **[00.19] Require multifactor authentication (MFA) for every user, and phishing-resistant MFA for every privileged role:** Require multifactor authentication for every user, and phishing-resistant methods for all privileged roles including device-management administrators, so stolen passwords alone can't give access to the organization. Learn more: [Require multifactor authentication for all users with Conditional Access](/en-us/entra/identity/conditional-access/policy-all-users-mfa-strength); [Require phishing-resistant multifactor authentication for administrators](/en-us/entra/identity/conditional-access/policy-admin-phish-resistant-mfa)
- **[00.20] Enable strong sign-in methods first, then enforce them:** Enable and roll out phishing-resistant sign-in methods before enforcing them, because a requirement without that groundwork gives no protection and can lock administrators out. Learn more: [Enable passkeys (FIDO2) in Microsoft Entra ID](/en-us/entra/identity/authentication/how-to-authentication-passkeys-fido2)
- **[00.21] Target the admin Conditional Access policy at the administrative roles, not only at groups:** Apply Conditional Access policies directly to built-in administrative roles, not only to groups, and include every privileged role you use. Conditional Access can't target custom roles or roles scoped to administrative units, so cover those administrators separately, for example through a group. That way no administrator falls outside the controls. Learn more: [Conditional Access: users, groups, agents and workload identities](/en-us/entra/identity/conditional-access/concept-conditional-access-users-groups)
- **[00.22] Block outdated and easily abused sign-in routes:** Block legacy sign-in protocols and device code sign-in, allowing only meeting-room devices (for example, Android-based conference room devices in a named network location) through a tightly controlled, monitored exception, so attackers can't bypass MFA or trick users. Learn more: [Block legacy authentication with Conditional Access](/en-us/entra/identity/conditional-access/policy-block-legacy-authentication); [Block authentication flows with Conditional Access policy](/en-us/entra/identity/conditional-access/policy-block-authentication-flows)
- **[00.23] Restrict admin and developer tools to the people who need them:** Consider blocking Azure Resource Manager, Microsoft Graph command-line tools, and Graph Explorer for regular users, allowing only approved admins and developers, so a compromised account can't easily map or change the environment. Test the policy in report-only mode first: blocking Azure Resource Manager (the Windows Azure Service Management API) also blocks the Azure portal, the Microsoft Entra admin center, and Azure command-line tools for those users. Learn more: [Conditional Access target resources (Windows Azure Service Management API)](/en-us/entra/identity/conditional-access/concept-conditional-access-cloud-apps)

For the full steps, see [Secure identity stores and systems](ai-enabled-attacks-secure-identity-stores-and-systems).

## Secure app identities

Applications, service accounts, and, increasingly, AI agents now outnumber people in many environments. They often hold broader access than any individual. Unlike users, they don't sign in with MFA, they rarely have a clear owner, and nobody reviews their activity. That makes them an attractive way for threat actors to get in and stay hidden.

**Objective:** Give every non-human identity an accountable owner, only the access it needs, and credentials that are hard to steal and short-lived. Monitor them continuously so a compromised application can't compromise the organization.

### Workload identities and apps

Responders often find that threat actors didn't break in through a user account but through an application nobody was watching. It might have been over-permissioned, had an unknown owner, accepted access from anywhere, or was approved by an employee who was tricked into consenting.

- **[00.24] Allow applications to sign in only from known locations:** For apps you register yourself, use Conditional Access for workload identities (requires Microsoft Entra Workload ID Premium) to allow sign-in only from your own IP ranges. Multi-tenant apps and managed identities need other controls. Learn more: [Conditional Access for workload identities](/en-us/entra/identity/conditional-access/workload-identity); [Microsoft Entra Workload ID licensing FAQ](/en-us/entra/workload-id/workload-identities-faqs)
- **[00.25] Review the organization’s most critical applications:** Confirm a named owner for each critical application, reduce its permissions to what it needs, and replace client secrets (stored passwords) with managed identities or certificates to limit damage from leaked credentials. Learn more: [Managed identities for Azure resources](/en-us/entra/identity/managed-identities-azure-resources/overview)
- **[00.26] Give applications user-level access where possible, and challenge requests for organization-wide access:** Give applications user-level (delegated) access where possible and challenge vendor and developer requests for organization-wide (application) access, so a compromised application can't reach all company data. Learn more: [Overview of permissions and consent in the Microsoft identity platform](/en-us/entra/identity-platform/permissions-consent-overview)
- **[00.27] Control application credentials through central policies:** Use central policies to control who can change application credentials, limit how long they stay valid, and allow only strong system-generated ones, so leaked or weak credentials have limited value. Learn more: [Configure restrictions on how applications can be configured](/en-us/entra/identity/enterprise-apps/configure-app-management-policies)
- **[00.28] Monitor applications continuously for risky access:** If you have Microsoft Defender for Cloud Apps, turn on app governance and create policies from its templates for new, overprivileged, and highly privileged apps. Use the Microsoft Entra Usage and insights report to find unused apps. Learn more: [Create and manage OAuth app policies in app governance](/en-us/defender-cloud-apps/app-governance-app-policies-create); [Usage and insights report in Microsoft Entra ID](/en-us/entra/identity/monitoring-health/concept-usage-insights-report)
- **[00.29] Restrict app registration and tenant creation to authorized administrators:** Allow only authorized administrators to register applications or create new tenants, preventing unmanaged applications and environments that attackers can use to hide or keep access. Learn more: [Default user permissions in Microsoft Entra ID](/en-us/entra/fundamentals/users-default-permissions)
- **[00.30] Limit who can give applications access to company data:** Limit employees from granting applications access to company data, and let administrators approve organization-wide access only after review, so malicious or careless apps can't quietly obtain data access. Learn more: [Configure how users consent to applications](/en-us/entra/identity/enterprise-apps/configure-user-consent); [Configure the admin consent workflow](/en-us/entra/identity/enterprise-apps/configure-admin-consent-workflow)
- **[00.31] Govern AI agents as a distinct identity type:** Give every AI agent its own governed identity with an accountable sponsor, keep a central inventory, and ensure your AI governance policy covers them, so agent access stays visible and controlled. Learn more: [Owners, sponsors and managers in Microsoft Entra Agent ID](/en-us/entra/agent-id/agent-owners-sponsors-managers)

### Credentials and secrets

A leaked password, key, or token is often all a threat actor needs. No phishing and no exploit are required. Credentials end up in code repositories, public websites, forgotten tokens of former employees, and key vaults that are too widely accessible. Automated threat actors find them within minutes.

- **[00.32] Remove credentials from code and public websites:** Remove and replace credentials exposed in code repositories and public websites, store them in a secure vault, and scan automatically to stop new leaks before attackers find them. Learn more: [Configure GitHub Advanced Security for Azure DevOps](/en-us/azure/devops/repos/security/configure-github-advanced-security-features)
- **[00.33] Cancel personal access tokens as a standard part of the leaver process:** Make canceling personal access tokens a standard step when staff leave, and limit how long tokens stay valid, so former employees or attackers can't keep hidden access. Learn more: [Manage personal access tokens using policies (for administrators)](/en-us/azure/devops/organizations/accounts/manage-pats-with-policies-for-administrators)
- **[00.34] Never give applications organization-wide access to key vaults:** Limit access to specific vaults and treat any exception as highly privileged with close monitoring, so one compromised app can't unlock every secret. Learn more: [Provide access to Key Vault with Azure role-based access control](/en-us/azure/key-vault/general/rbac-guide)
- **[00.35] Protect identity systems and admin access points as highest-tier assets:** Treat identity systems and admin access points as highest-tier assets with restricted access, isolation, priority patching, and continuous monitoring, because compromising them gives attackers control of everything. Learn more: [Enterprise access model](/en-us/security/privileged-access-workstations/privileged-access-access-model)

For the full steps, see [Secure app identities](ai-enabled-attacks-secure-app-identities).

## Secure internet-facing applications

Internet-facing systems are your organization’s most exposed entry point, and attackers constantly scan them. When a new weakness is published, attackers move faster than most patch processes. Assume an exposed, unpatched system is compromised. Without isolation, one breached website can become a breach of the whole organization.

**Objective:** Shrink the window between a published weakness and protection. Agree on emergency patching and accept short-term disruption in advance, block attacks centrally while fixes are rolled out, isolate exposed systems, and ensure the security team can see every entry point.

- **[00.36] Know what you expose:** Keep a current inventory of everything internet-facing (public IP addresses, DNS names, apps, APIs, management interfaces, and edge devices), each with an owner, so you can tell within an hour whether a new advisory affects you. Learn more: [Microsoft Defender External Attack Surface Management overview](/en-us/azure/external-attack-surface-management/overview)
- **[00.37] Patch internet-facing systems immediately, even when it disrupts the business:** Patch known-exploited vulnerabilities on internet-facing systems, or apply mitigations, the same day. Patch everything else within the patch target your risk owner sets. Use the pre-approved emergency patch window (see Agree pre-approved emergency patch windows now) for this, and confirm each update is installed.
- **[00.38] Deploy a web application firewall (WAF) in front of every public website:** Place a web application firewall in front of all public websites, in Prevention mode, to block attacks at scale. This approach buys time to patch and accepts temporary disruption as a far smaller cost than a breach. Learn more: [What is Azure Web Application Firewall?](/en-us/azure/web-application-firewall/overview)
- **[00.39] Isolate internet-facing systems to limit how far an incident can spread:** Separate internet-facing systems from the internal network and allow only known, approved business traffic inward. This approach ensures a breached website can't become a breach of the whole organization.
- **[00.40] Make sure critical security events are recorded and collected centrally:** Confirm that systems, including network edge and remote-access services, record critical security events. Ensure these records are collected centrally and retained so you can detect, investigate, and evidence attacks. Learn more: [Microsoft Sentinel data connectors](/en-us/azure/sentinel/connect-data-sources)
- **[00.41] Agree pre-approved emergency patch windows now:** Agree pre-approved emergency patch windows with the change advisory board now, including on-call arrangements. This approach ensures critical fixes can go in immediately without negotiating during an attack.

For the full steps, see [Secure internet-facing applications](ai-enabled-attacks-secure-internet-facing-applications).

## Other pages in this series

- [Protect your environment against AI-enabled attacks](ai-enabled-attacks-overview)
- [Prepare your organization for AI-enabled attacks: Security rapid modernization plan (RaMP)](ai-enabled-attacks-prepare)
- [Contain and recover from an active AI-enabled intrusion in Microsoft cloud](ai-enabled-attacks-contain-recover)

Last reviewed: December 2026.