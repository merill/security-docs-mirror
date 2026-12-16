---
title: 'Prepare your organization for AI-enabled attacks: Security rapid modernization plan (RaMP) | Microsoft Learn'
description: The 10 steps of the Security rapid modernization plan (RaMP) that matter most when AI-enabled attacks outpace your preparation and resources.
canonicalUrl: https://learn.microsoft.com/en-us/security/saf/scenarios/minimize-damage/ai-enabled-attacks-prepare
platformId: 84284bc3-1802-275e-6932-6b3f9e049c9a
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
document_id: bbd504af-22d1-c3e5-ed44-b991f0ff46bb
document_version_independent_id: bbd504af-22d1-c3e5-ed44-b991f0ff46bb
original_content_git_url: https://github.com/MicrosoftDocs/security-pr/blob/live/security-docs/saf/scenarios/minimize-damage/ai-enabled-attacks-prepare.md
site_name: Docs
depot_name: MSDN.security-docs
schema: Conceptual
toc_rel: ../../../zero-trust/toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.security-docs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_url: ''
asset_id: saf/scenarios/minimize-damage/ai-enabled-attacks-prepare
moniker_range_name: ''
source_path: security-docs/saf/scenarios/minimize-damage/ai-enabled-attacks-prepare.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/security/blob/main/security-docs/saf/scenarios/minimize-damage/ai-enabled-attacks-prepare.md
---

# Prepare your organization for AI-enabled attacks: Security rapid modernization plan (RaMP)

When attacks outpace your preparation and resources, these 10 steps matter most. They focus on limiting downtime and other damage as AI increases the speed and scale of attacks. Many have been recommended for years; AI-enabled attacks make them urgent.

## How to read the plan

[!\[Diagram of the Security rapid modernization plan (RaMP): 10 steps in four phases, across business, security, and technology teams.\](../../media/ai-enabled-attacks-prepare/security-rapid-modernization-plan.png)
 The diagram arranges the 10 steps in four rows, with columns for business, security, and technology teams. Collaborate: steps 1 (build and refine cross-team process) and 2 (build and refine an agentic operating model) span all three teams. Recover: step 3 (define the minimum viable company, and develop and exercise a business continuity plan) spans all three teams. Step 4 (define critical systems) includes focused threat modeling by security and leads into steps 5 (harden critical systems) and 6 (take and validate backups) in the technology column. Respond: step 7 (acquire an incident response retainer and build in-house surge capacity) spans all three teams, with security leading investigations and technology assisting. Step 8 (build process and run exercises) spans all three teams. Prevent: steps 9 (require phishing-resistant MFA) and 10 (fund continuous remediation) span all three teams; technology deploys and enforces MFA and automates patch deployment. A band down the security column says security advises, helps prioritize, and verifies.](../../media/ai-enabled-attacks-prepare/security-rapid-modernization-plan.png#lightbox)

The diagram is from the [Microsoft Cybersecurity Reference Architectures (MCRA)](/en-us/security/zero-trust/microsoft-reference-architecture).

The plan assigns each step to three categories of roles:

- **Business** leaders set priorities and fund the work.
- **Security** teams advise, help prioritize, verify, and lead investigations.
- **Technology** teams build and operate.

The numbers show the recommended order. Collaboration comes first because every other step depends on business, technology, and security leaders working together.

Recovery and response come before prevention because no prevention is perfect and AI can rapidly find and exploit the gaps. When an attack gets through, the ability to contain it and keep the core business running is what protects the organization.

Adapt the order to your own risks and existing capabilities, and run steps in parallel where you can.

| # | Step | Phase | Led by | Related tactical guidance |
| --- | --- | --- | --- | --- |
| 1 | Build and refine cross-team process | Collaborate | All teams | [Before you start](ai-enabled-attacks-tactical#before-you-start); [Know the legal deadlines for reporting a cyber incident and make one person accountable for meeting them](ai-enabled-attacks-tactical#response-readiness) |
| 2 | Build and refine an agentic operating model | Collaborate | All teams | [Govern AI agents as a distinct identity type](ai-enabled-attacks-tactical#workload-identities-and-apps) |
| 3 | Define your minimum viable company | Recover | Business | None yet |
| 4 | Define critical systems | Recover | Technology, with security threat modeling | [Know what you expose](ai-enabled-attacks-tactical#secure-internet-facing-applications) (internet-facing systems only) |
| 5 | Harden critical systems | Recover | Technology | [Secure high-privilege accounts](ai-enabled-attacks-tactical#secure-high-privilege-accounts); [Secure identity stores and systems](ai-enabled-attacks-tactical#secure-identity-stores-and-systems); [Secure app identities](ai-enabled-attacks-tactical#secure-app-identities); [Deploy a web application firewall (WAF) in front of every public website](ai-enabled-attacks-tactical#secure-internet-facing-applications); [Isolate internet-facing systems to limit how far an incident can spread](ai-enabled-attacks-tactical#secure-internet-facing-applications) |
| 6 | Take and validate backups | Recover | Technology | None yet |
| 7 | Acquire an incident response retainer and build surge capacity | Respond | Business funds; security leads; technology assists | None yet |
| 8 | Build process and run exercises | Respond | All teams | [Prepare a recovery plan for a compromised application in advance](ai-enabled-attacks-tactical#response-readiness); [Prepare for an admin compromise](ai-enabled-attacks-tactical#secure-high-privilege-accounts) |
| 9 | Require phishing-resistant MFA | Prevent | Technology deploys; business mandates | [Require phishing-resistant sign-in for all administrators](ai-enabled-attacks-tactical#secure-high-privilege-accounts); [Protect and test emergency-access accounts](ai-enabled-attacks-tactical#secure-high-privilege-accounts); [Secure identity stores and systems](ai-enabled-attacks-tactical#secure-identity-stores-and-systems) |
| 10 | Fund continuous remediation | Prevent | Business funds; technology builds | [Know what you expose](ai-enabled-attacks-tactical#secure-internet-facing-applications); [Patch internet-facing systems immediately, even when it disrupts the business](ai-enabled-attacks-tactical#secure-internet-facing-applications); [Agree pre-approved emergency patch windows now](ai-enabled-attacks-tactical#secure-internet-facing-applications) |

## Collaborate: get all teams and agents working together

### 1. Build and refine cross-team process

If your IT and security teams aren't talking regularly right now, meet immediately to agree how you'll work together on recovery planning, response readiness, and remediation priorities. Then turn those discussions into standing rhythms with clear owners, escalation paths, and decision rights. Bring in business leaders, legal, and communications for recovery and incident decisions.

You don't want to work these out for the first time in a crisis.

### 2. Build and refine an agentic operating model

AI agents can add real capacity across IT and security, helping with analysis, investigation, and remediation as attack volume and speed grow. Without governance, agents working at machine speed can become a new source of risk instead of added capacity.

Define:

- what agents can do on their own, and what they can't and shouldn't do
- what requires human approval
- who owns each agent
- how agent actions are logged and reviewed
- how agent activity can be paused, overridden, or contained when needed

Note

If you already have Microsoft Agent 365 or Microsoft Perception, they include controls that help with these decisions:

- **[Microsoft Agent 365](/en-us/microsoft-agent-365/overview)** covers agents across your organization, whether they come from Microsoft, partners, or your own teams. It lists each agent and its owner. It also lets you approve agents before they're published, decide who can use them, and limit what they can access. It keeps a record of agent activity, and you can block a risky agent immediately.
- **[Microsoft Perception](/en-us/security/agentic-security/operations/agentic-operating-model)** covers the security agents it runs. You choose which agents are turned on and who can run them. Agents ask for approval before critical actions, every session is recorded, and you can stop a session or redirect the agents.

Neither product makes these decisions for you. You still need to agree on owners, approvals, and how to reverse an agent's actions.

## Recover: sustain core business and recover quickly

### 3. Define your minimum viable company

Business leaders identify the minimum viable company (MVC): the minimum set of business functions, people, processes, and suppliers needed to keep operating during a major disruption. This condition often requires manual workarounds and backup communication channels that don't depend on compromised systems.

The MVC is a planning concept that guides prioritization decisions before, during, and after an incident, including steps 4 to 6. Integrate it with your existing business continuity and disaster recovery plans.

### 4. Define critical systems

Technology teams identify the systems the minimum viable company depends on, including shared dependencies that are easy to overlook, such as identity, networking, DNS, and the backup systems themselves. Security teams drive focused threat modeling to identify how an attacker could compromise those systems, which informs what to harden first.

### 5. Harden critical systems

Technology teams apply the strongest protections to critical systems and their dependencies first: tightly controlled administrative access, segmentation, secure configuration, and monitoring. You can't protect everything at once, so start where losing a system would stop the business. [Quickly put basic security defenses in place against AI-enabled attacks](ai-enabled-attacks-tactical) and [Securing privileged access](/en-us/security/privileged-access-workstations/overview) give the specific controls.

### 6. Take and validate backups

Technology teams make sure critical systems are backed up and that the backups are protected. Attackers often target backups early, because destroying them turns an incident into a crisis and increases pressure to pay a ransom. Keep backups isolated or immutable, and protect the accounts that manage them. Regularly test full restoration of whole systems, including identity, not just files, within the recovery time and recovery point objectives the business needs. A backup you've never restored may fail when you need it most.

For a full backup and restore plan, see [Backup and restore plan to protect against ransomware](https://aka.ms/backup), starting with "What to do before an attack".

## Respond: deal with attacks that get through

### 7. Acquire an incident response retainer and build surge capacity

Business leaders fund one or more incident response retainers so expert help and terms are arranged before an incident, not negotiated during one. Actual availability and response times depend on the provider, your agreement, and the circumstances. Security teams lead investigations and build surge capacity in advance: roles, tools, and access. Technology teams assist with system knowledge, log access, and containment actions, and cross-train staff to help during a surge.

### 8. Build process and run exercises

All teams agree how they'll investigate major attacks and contain affected resources quickly, including who investigates, who can isolate systems or disable accounts, and how decisions escalate.

Everyone, including business leaders, takes part in practice exercises to expose and fix gaps before attackers find them. Use [Contain and recover from an active AI-enabled intrusion in Microsoft cloud](ai-enabled-attacks-contain-recover) as the basis for at least one exercise.

## Prevent: close the gaps attackers use to get in

### 9. Require phishing-resistant MFA

Attackers increasingly log in rather than break in, and AI makes it easier for attackers to trick users with convincing communications, to trick help-desk employees, and more. Technology teams deploy and enforce:

- phishing-resistant MFA (passkeys, FIDO2 security keys, or Windows Hello for Business) for all users, starting with administrators and executives
- separate, protected privileged accounts
- stronger identity checks at the help desk for password and MFA resets

Business leaders mandate this standard for everyone, including senior leaders, and accept some user friction. Keep exceptions as close to zero as possible. Ensure each exception is documented, risk-assessed, time-bound, backed by compensating controls, and regularly checked against the systems and accounts that actually exist, including legacy, test, and acquired environments.

Every exception is an unprotected entry point that attackers actively look for. Many major public incidents began with a single account that MFA didn't cover, such as a legacy VPN account, an account on a remote access portal, or a forgotten test account. A policy only protects you where it's enforced.

### 10. Fund continuous remediation

The time between discovery of a vulnerability and its exploitation has collapsed, and AI is speeding up both discovery and exploit development, including automated analysis of newly released patches. Manual patching processes increasingly can't keep up.

Continuous remediation means steadily finding and fixing vulnerabilities, misconfigurations, and exposed assets, and deploying fixes safely with automation. Business leaders fund the re-engineering needed to test and deploy updates automatically and quickly across endpoints, servers, cloud, and internet-facing systems. Technology teams build and run that capability.

The goal is to patch by default: a remediation pipeline fast and reliable enough that routine patching from trustworthy sources is the default, with automated testing and deployment safeguards, so people focus on failures, exceptions, and the highest-risk exposures. Until then, prioritize ruthlessly, starting with the items in [Secure internet-facing applications](ai-enabled-attacks-tactical#secure-internet-facing-applications).

## References

- [Microsoft Digital Defense Report 2026](https://www.microsoft.com/security/security-insider/threat-landscape/2026-digital-defense-report)
- UK NCSC Annual Review 2026: [The impact of AI on cyber threat](https://www.ncsc.gov.uk/collection/annual-review-2026/understanding-threat/ai-impact-cyber-threat)
- Google Threat Intelligence Group: [Agentic Threat Activity Crosses a Significant Threshold](https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold) (16 November 2026)
- [Mandiant M-Trends 2026](https://cloud.google.com/security/resources/m-trends)
- CISA alert: [Defending Against Malicious Use of Agentic Offensive Frameworks](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks) (30 November 2026)
- Microsoft Threat Intelligence: [What defenders need to know about ARTEX](https://www.microsoft.com/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/) (25 November 2026)

Last reviewed: December 2026.