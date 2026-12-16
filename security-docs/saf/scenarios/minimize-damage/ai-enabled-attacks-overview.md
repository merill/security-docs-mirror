---
title: Protect your environment against AI-enabled attacks | Microsoft Learn
description: Find Microsoft guidance to prepare for AI-enabled attacks, put basic security defenses in place quickly, and contain and recover from an active intrusion.
canonicalUrl: https://learn.microsoft.com/en-us/security/saf/scenarios/minimize-damage/ai-enabled-attacks-overview
platformId: f5cfcdee-a87d-2d7e-1f6f-4228cf1fc59b
locale: en-us
uhfHeaderId: MSDocsHeader-Security
page_type: conceptual
breadcrumb_path: /security/breadcrumb/toc.json
feedback_system: Standard
feedback_help_link_type: ''
ms.author: mas
author: rayne-wiselman
ms.service: security
ms.topic: overview
ms.date: 2026-12-15T00:00:00Z
document_id: 38862de4-15ee-5144-bbd8-5d0abf4d62d8
document_version_independent_id: 38862de4-15ee-5144-bbd8-5d0abf4d62d8
original_content_git_url: https://github.com/MicrosoftDocs/security-pr/blob/live/security-docs/saf/scenarios/minimize-damage/ai-enabled-attacks-overview.md
site_name: Docs
depot_name: MSDN.security-docs
schema: Conceptual
toc_rel: ../../../zero-trust/toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.security-docs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_url: ''
asset_id: saf/scenarios/minimize-damage/ai-enabled-attacks-overview
moniker_range_name: ''
source_path: security-docs/saf/scenarios/minimize-damage/ai-enabled-attacks-overview.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/security/blob/main/security-docs/saf/scenarios/minimize-damage/ai-enabled-attacks-overview.md
---

# Protect your environment against AI-enabled attacks

Attackers are using AI to increase the speed and scale of their attacks. Some use agentic attack frameworks that automate and rapidly run several stages of an attack. In recent engagements, Microsoft Incident Response found multiple cases where the time from initial targeting to privileged access was less than three hours.

AI doesn't change the fundamentals of security, but it raises the urgency and makes complete coverage more important. An attacker using agents can run many attempts at once and keep going without tiring, so any gaps in controls can be quickly discovered and exploited. Most defenses on these pages are well known and have been recommended for years. What has changed is how quickly a gap turns into an incident.

Attackers increasingly log in rather than break in. AI makes phishing, help-desk social engineering, and credential attacks cheaper and more convincing.

This trend is becoming increasingly urgent because outside help might be delayed or unavailable. When many organizations are attacked at once, incident response firms might not be able to reach everyone quickly. Plan to recover, respond, and prevent with your own resources if you have to.

This page helps you find Microsoft guidance on this threat that matches your situation:

- **Prepare:**[get your organization ready](ai-enabled-attacks-prepare)
- **Tactical:**[quickly put basic security defenses in place](ai-enabled-attacks-tactical)
- **Contain and recover:**[respond to an active intrusion](ai-enabled-attacks-contain-recover)

Important

**If you're under attack now**

Go straight to [Contain and recover from an active AI-enabled intrusion in Microsoft cloud](ai-enabled-attacks-contain-recover). If you have an incident response retainer, engage your provider now. Use communication channels that don't depend on systems that might be compromised.

If you aren't under active attack, run Prepare and Tactical in parallel.

- **Tactical** closes the most common gaps quickly.
- **Prepare** includes steps to ensure the business keeps running when an attack gets through, because no prevention is perfect.

Read [Contain and recover](ai-enabled-attacks-contain-recover) before you need it. Use it as the basis for the exercises in [Prepare step 8](ai-enabled-attacks-prepare#8-build-process-and-run-exercises), and agree in advance who can approve the disruptive steps it describes.

## Three workstreams

| Workstream | What it covers | Who leads | Start here |
| --- | --- | --- | --- |
| Prepare | The ten strategic steps of the Security rapid modernization plan (RaMP): collaborate, be able to recover, be ready to respond, and prevent the most common entry points | Business, technology, and security leaders | [Prepare your organization for AI-enabled attacks: Security rapid modernization plan (RaMP)](ai-enabled-attacks-prepare) |
| Tactical | Configuration and process changes that close the gaps Microsoft Incident Response finds most often, many with licenses you might already have | IT and security administrators | [Quickly put basic security defenses in place against AI-enabled attacks](ai-enabled-attacks-tactical) |
| Contain and recover | Steps to cut off attacker access and regain control during an active intrusion in Microsoft cloud | Incident responders, with pre-approved authority from leaders | [Contain and recover from an active AI-enabled intrusion in Microsoft cloud](ai-enabled-attacks-contain-recover) |

## How to use this guidance

- Recognize that some business disruption from moving fast might be better than a security compromise. Ensure business stakeholders understand the seriousness of the risks so they can make an informed decision about this trade-off.
- The guidance uses Microsoft products, but you can apply the same approach with other technologies you use.
- You can ask an AI assistant your organization has approved to help adapt the guidance and explain how to implement an item in your environment. Check its advice against the linked Microsoft Learn documentation and apply changes through your normal change process.

## Current threat context

Threat details change faster than this guidance. The following information was current as of December 2026.

- Microsoft Threat Intelligence: [What defenders need to know about ARTEX, the agentic AI framework threat actors abuse](https://www.microsoft.com/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/) (25 November 2026)
- Microsoft Security blog: [Critical ASP.NET and IIS vulnerabilities, exploitation and mitigation guidance](https://www.microsoft.com/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/) (11 December 2026)
- Microsoft Security blog: [Beyond patching, protecting your business against AI-enabled attacks like ARTEX](https://www.microsoft.com/security/blog/2026/12/11/beyond-patching-protecting-your-business-against-ai-enabled-attacks-like-artex/) (11 December 2026)
- Microsoft Defender Experts blog: [Containment and recovery operation guidance in the fight against agentic intrusions](https://techcommunity.microsoft.com/blog/microsoft-defender-experts/containment-and-recovery-operation-guidance-in-the-fight-against-agentic-intrusi/4582026) (14 December 2026)
- CISA alert: [Defending Against Malicious Use of Agentic Offensive Frameworks](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks) (30 November 2026)

## Related guidance

- [Microsoft Security Adoption Framework (SAF)](https://aka.ms/SAF)
- [Microsoft Cybersecurity Reference Architectures (MCRA)](https://aka.ms/MCRA)
- [Incident response playbooks](/en-us/security/operations/incident-response-playbooks)
- [Securing privileged access](/en-us/security/privileged-access-workstations/overview)
- [Protect against ransomware and extortion](/en-us/security/ransomware/protect-against-ransomware)
- [Backup and restore plan to protect against ransomware](https://aka.ms/backup)

Last reviewed: December 2026.