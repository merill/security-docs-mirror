---
layout: Conceptual
title: Secure identity to get ready for AI with Microsoft Entra | Microsoft Learn
canonicalUrl: https://learn.microsoft.com/en-us/security/zero-trust/sfi/secure-identity-to-get-ready-for-ai
uhfHeaderId: MSDocsHeader-Security
breadcrumb_path: /security/breadcrumb/toc.json
feedback_system: Standard
feedback_help_link_type: ''
ms.author: v-cjwoodling_microsoft
author: cjwoodling6
description: Learn how to prepare identities for AI with Microsoft Entra through phishing-resistant authentication, privileged access controls, and monitoring.
ms.date: 2026-12-01T00:00:00.0000000Z
ms.service: security
ms.subservice: zero-trust
ms.topic: concept-article
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1028
locale: en-us
document_id: 28d6288e-3724-03a9-f150-a1db08a90f4e
document_version_independent_id: 28d6288e-3724-03a9-f150-a1db08a90f4e
original_content_git_url: https://github.com/MicrosoftDocs/security-pr/blob/live/security-docs/zero-trust/sfi/secure-identity-to-get-ready-for-ai.md
site_name: Docs
depot_name: MSDN.security-docs
page_type: conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.security-docs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_url: ''
asset_id: zero-trust/sfi/secure-identity-to-get-ready-for-ai
moniker_range_name: 
monikers: []
item_type: Content
source_path: security-docs/zero-trust/sfi/secure-identity-to-get-ready-for-ai.md
cmProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/fcc3cd4a-59ea-47a2-9cc1-784142a5a25d
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/57eae307-c3a1-4cac-b645-1a899934bac8
spProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/d7a55faf-a992-4e27-aa3a-eadc9830e778
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/ee561821-1ac7-45a8-9409-6ba5eb7a5b97
platformId: 27744fd4-3808-1090-990d-ea5e341ca390
---

# Secure identity to get ready for AI with Microsoft Entra | Microsoft Learn

**Security imperative: Get ready for AI** **Job to be done: Secure identity**

Securing identity to get ready for AI starts with your existing identities: get users and admins onto phishing-resistant MFA and eliminate standing privilege with Privileged Identity Management (PIM). That foundation is what helps organizations extend least-privilege access and identity governance to new AI workloads and agents, reducing unnecessary exposure as AI adoption expands. Start by strengthening authentication for users and administrators and reducing unnecessary standing privilege. These controls provide a foundation for AI readiness, but workload and agent identities also require explicit ownership, lifecycle management, least-privilege permissions, and supported access controls.

## Context and problem

AI can increase the scale and sophistication of identity-based attacks, including phishing, social engineering, and credential compromise. Organizations remain exposed when identities rely on phishable authentication methods or retain unnecessary privileged access. These attacks can exploit existing identity-security gaps, including phishable authentication methods and unnecessary standing privilege. When a compromised identity has excessive permissions, those permissions increase its potential impact.

Passwords and basic MFA sit on accounts that can change everything, and privilege is assigned permanently rather than activated when needed. Identities commonly hold far more access than they use, so one compromised account inherits the full blast radius.

## Solution

Six complementary practices can help organizations strengthen identity security for AI adoption. Prioritize and sequence implementation according to exposure, dependencies, and operational readiness. Combine phishing-resistant authentication, reduced standing privilege, supported access policies, risk response, and continuous validation.

## Guidance

Security practitioners, including identity administrators, can secure identity in their organizations by following this step-by-step actionable guidance, implemented through Microsoft Entra. Validate each practice against your licensing, supported identities and access scenarios, and operational recovery requirements.

| **Step** | **Recommended action** | **Resource** |
| --- | --- | --- |
| 1. Protect privileged accounts first | Prioritize phishing-resistant authentication for privileged users using supported methods and policy controls. Validate administrator coverage and recovery arrangements together. Maintain at least two cloud-only emergency-access accounts with authentication, monitoring, and tested recovery procedures aligned to Microsoft's emergency-access guidance. | [Secure your Microsoft Entra identity infrastructure](/en-us/azure/security/fundamentals/steps-secure-identity) |
| 2. Extend phishing-resistant authentication to the workforce | Plan a phased rollout of phishing-resistant authentication using supported methods, such as Windows Hello for Business, FIDO2 security keys, passkeys, and certificate-based authentication. Match methods to user needs, device readiness, and security requirements, then gradually enforce authentication strengths through Conditional Access.Pilot supported methods and access scenarios before expanding enforcement. Track credential readiness, enforced authentication strength, and observed sign-in usage separately. | [Plan a phishing-resistant passwordless authentication deployment](/en-us/entra/identity/authentication/how-to-deploy-phishing-resistant-passwordless-authentication) |
| 3. Eliminate standing privilege | Use Microsoft Entra Privileged Identity Management (PIM) to convert supported permanent privileged role assignments to eligible, just-in-time access. Require approval for role activation where appropriate, maintain documented emergency-access arrangements, and separately review unnecessary permissions assigned to service principals and AI agents.Govern employee, guest, and partner access through entitlement management and lifecycle workflows. | [Assign Microsoft Entra roles in PIM](/en-us/entra/id-governance/privileged-identity-management/pim-how-to-add-role-to-user)[Assign Microsoft Entra roles through entitlement management (preview)](/en-us/entra/id-governance/entitlement-management-roles) |
| 4. Cover every user and resource with Conditional Access | Define the users, resources, and access scenarios in scope. Block legacy authentication where applicable, and apply supported device and authentication requirements. Test policy effects and recovery paths, document exceptions, and monitor coverage gaps. | [Azure identity management and access control best practices](/en-us/azure/security/fundamentals/identity-management-best-practices) |
| 5. Respond to identity risk with supported access controls | Use Microsoft Entra ID Protection signals in risk-based Conditional Access policies. Select risk thresholds and supported remediation controls appropriate to the population and authentication methods, including passwordless scenarios. Validate continuous access evaluation support for the clients and resources in scope, and test the end-to-end response to relevant risk and revocation events. | [Continuous access evaluation in Microsoft Entra](/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation) |
| 6. Make coverage continuous | Export sign-in and audit logs to Microsoft Sentinel or Azure Monitor, alert on privileged activations, run recurring access reviews, and audit application consent grants.Treat identity hardening as an ongoing operating practice: inventory the populations and access paths in scope, prioritize exposure, validate compatibility, pilot changes, and expand enforcement in stages. Assign owners to gaps, document time-limited exceptions and recovery procedures, and validate both remediation and subsequent regression. | [Secure your Microsoft Entra identity infrastructure](/en-us/azure/security/fundamentals/steps-secure-identity) |

## Outcomes

- Reduced exposure to credential phishing: Phishing-resistant authentication reduces reliance on phishable factors in the scenarios where it is enforced.
- Reduced standing exposure: Eligible, time-bound roles limit how long elevated access is held. Permissions, activation controls, resource boundaries, and session protections still determine potential impact.
- Improved activity attribution: Named identity ownership and appropriate logging support investigation; attribution depends on telemetry completeness and operational context.

## Key success factors

To measure progress, consider tracking the following:

- Phishing-resistant MFA enforcement coverage for a defined population and access scope, with credential registration/readiness and observed usage reported separately.
- Count and age of uncovered scenarios, named remediation owners, and a defined cadence for validating coverage.
- Number of successful SMS, voice, and legacy authentication sign-ins, trending toward zero.
- Percentage of privileged roles converted from permanent assignment to eligible, just-in-time activation.
- Conditional Access coverage across users, devices, applications, and user identities, with remaining gaps named.
- Time to enforce access restrictions following identity risk detection, measured across supported applications and access scenarios.
- [Identity Secure Score](https://zt.microsoft.com/) against target, trending up quarter over quarter.

## Summary

Strengthen identity security for AI adoption by combining phishing-resistant authentication, reduced standing privilege, supported access policies, risk response, and continuous validation. Prioritize changes according to exposure and readiness and address workload and agent permissions explicitly. Sustain progress through named ownership, tested recovery, managed exceptions, and evidence that controls remain effective.

**By securing identity in sequence, you can govern access to get ready for AI.**