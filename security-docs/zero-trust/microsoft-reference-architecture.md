---
title: Microsoft Cybersecurity Reference Architectures (MCRA) | Microsoft Learn
description: Plan security modernization with the help of the MCRA reference architectures.
canonicalUrl: https://learn.microsoft.com/en-us/security/zero-trust/microsoft-reference-architecture
platformId: 7607e975-76b9-0aef-8863-0bb6532d8c72
locale: en-us
uhfHeaderId: MSDocsHeader-Security
page_type: conceptual
breadcrumb_path: /security/breadcrumb/toc.json
feedback_system: Standard
feedback_help_link_type: ''
ms.author: mas
author: MarkSimos
ms.service: security
ms.subservice: zero-trust
ms.topic: overview
ms.date: 2026-12-11T00:00:00Z
ai-usage: ai-assisted
document_id: 9d8a2026-85e2-e89e-c4c5-4eaaa65e50dd
document_version_independent_id: 9d8a2026-85e2-e89e-c4c5-4eaaa65e50dd
original_content_git_url: https://github.com/MicrosoftDocs/security-pr/blob/live/security-docs/zero-trust/microsoft-reference-architecture.md
site_name: Docs
depot_name: MSDN.security-docs
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.security-docs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_url: ''
asset_id: zero-trust/microsoft-reference-architecture
moniker_range_name: ''
source_path: security-docs/zero-trust/microsoft-reference-architecture.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/security/blob/main/security-docs/zero-trust/microsoft-reference-architecture.md
---

# Microsoft Cybersecurity Reference Architectures (MCRA)

The Microsoft Cybersecurity Reference Architectures (MCRA) provide an extensive set of technical architectures for use during Zero Trust security adoption and modernization.

MCRA architectures capture the end-to-end security journey for the *hybrid of everything* technology estate and span legacy IT, multicloud, OT/IoT, AI, and more.

The architectures help you to accelerate planning and execution of security modernization using open standards, Microsoft's security solutions, and third-party security technologies.

The MCRA is a component of the [Microsoft Security Adoption Framework (SAF)](security-adoption-model) that provides a standardized process for planning, prioritizing, designing, and implementing security modernization across an organization based on Zero Trust principles.

## Recent MCRA updates

[Download the latest version of the MCRA](https://download.microsoft.com/download/692e68d0-ddaf-44d7-8136-378f01d9f4a1/MCRA-December-2026.pptx), published in December 2026.

[![Screenshot of some of the diagrams included in the updated Microsoft Cybersecurity Reference Architectures.](media/reference-architecture-overview.png)](media/reference-architecture-overview.png#lightbox)

### Key changes

Key changes in the December 2026 release include:

| Change/update | Details |
| --- | --- |
| Security Rapid Modernization Plan (RaMP) | Added a Security RaMP that describes the top 10 security priorities as AI increases the speed and scale of attacks. |
| AI and agents | Added new introduction slides on how AI and agents change security strategy, architecture, operating models, identities, attack surfaces, and defensive capabilities. Updated the AI Security section for securing AI applications and agents and using AI for defense. |
| Human-agent operating model | Added rules to guide how people, agents, and automation perform security work while preserving human judgment, oversight, and accountability. |
| Threat environment and attack chain | Updated the threat environment for AI-enabled attacks and commoditized advanced techniques. Added AI applications and agents as an attack surface in the attack-chain diagrams, including prompt injection, data poisoning, and agent exploitation. |
| Microsoft Agent 365 | Expanded Microsoft Agent 365 across architecture, identity and access, data security, security operations, product, and role mappings. |
| Microsoft Perception | Added Microsoft Perception to the architecture and guidance for agentic security operations, including red, blue, and green security agents. |
| Security operations | Updated the Security Operations reference architecture with the Integrated Security Operations Center (ISOC), current Microsoft Defender and Microsoft Sentinel capabilities, Microsoft Sentinel data lake and Microsoft Fabric integration, and AI apps and agents. |
| Zero Trust architecture | Updated the Zero Trust architecture and Secure Access and Identity end state to explicitly include AI resources and agent identities while preserving the existing end-to-end Zero Trust model. |
| Data security | Updated the Data Security reference architecture for AI and agents, and distinguished Microsoft Purview security and compliance capabilities from Microsoft Fabric data discovery and governance. |
| Antipatterns and best practices | Revised Common Security Antipatterns, adding technology-centric architecture, lack of lifecycle thinking, neglected security fundamentals, and legacy patterns. |
| Standards and security roles | Updated The Open Group Zero Trust Reference Model and security roles slides and Microsoft mappings, and redesigned the mapping of Microsoft technologies to security roles and disciplines. |
| Microsoft security products | Updated Microsoft 365 E5 security capabilities to Microsoft 365 E7. Refreshed product names, capabilities, and mappings. |
| Security Adoption Framework (SAF) workshops | Redesigned the SAF workshops slide into a catalog view of available engagements. |
| Threat intelligence | Updated Microsoft Threat Intelligence scale to 165+ trillion security signals processed daily. |

## MCRA structure

MCRA illustrates how Microsoft capabilities work together and includes:

- Antipatterns (common mistakes) and best practices.
- Threat trends and attack patterns, including AI-enabled attacks and attacks on AI applications and agents.
- How AI and agents change security strategy, architecture, operating models, and defensive capabilities.
- The importance of end-to-end security and ruthless prioritization of security work, including the Security Rapid Modernization Plan (RaMP) top 10 priorities.
- A human-agent operating model for how people, agents, and automation share security work.
- Guidance for successful Zero Trust end-to-end security adoption.
- Mapping Microsoft capabilities to Zero Trust standards and security roles.

MCRA architecture diagrams cover:

- Microsoft cybersecurity capabilities
- Zero Trust user access, including AI resources and agent identities
- AI security, including securing AI applications and agents and using AI for defense
- Security operations (SecOps/SOC), including agentic security operations
- Data security
- Operational technology (OT)
- Multicloud and cross-platform capabilities
- Attack chain coverage
- Infrastructure and development security
- Security organizational functions

## How do I use the MCRA?

You typically use the architectures as a:

- **Starting template for a security architecture** - Use MCRA architectures to define a target state for cybersecurity capabilities. It's useful because it covers capabilities across the modern enterprise estate that spans AI, on-premises, mobile devices, multiple clouds, and OT/IoT technology.
- **Comparison reference for security capabilities** - Compare Microsoft's recommendations with what you own and implement. Organizations often find they have technology they weren't aware of.
- **Learning tool for Microsoft** - In presentation mode, each capability has a "ScreenTip" with a short description of each capability, and a link to documentation to learn more.
- **Learning tool for security integration** - Architects and technical teams can identify and use integration points in Microsoft security capabilities and their existing capabilities.
- **Learning tool for cybersecurity** - For people new to cybersecurity, the resources provide a learning tool as they take their first steps.