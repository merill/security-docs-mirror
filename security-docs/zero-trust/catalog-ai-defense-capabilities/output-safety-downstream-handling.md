---
title: 7. Output Safety and Downstream Handling | Microsoft Learn
description: A practical guide to securing enterprise AI with layered defensive controls
canonicalUrl: https://learn.microsoft.com/en-us/security/zero-trust/catalog-ai-defense-capabilities/output-safety-downstream-handling
platformId: 356c491d-8c3b-ed7b-d892-f42cca1c77c5
locale: en-us
uhfHeaderId: MSDocsHeader-Security
page_type: conceptual
breadcrumb_path: /security/breadcrumb/toc.json
feedback_system: Standard
feedback_help_link_type: ''
ms.author: ridive
author: richarddiver-ms
ms.date: 2026-07-28T00:00:00Z
ms.custom: msecd-doc-authoring-1012
ms.topic: concept-article
ms.service: security
ms.subservice: zero-trust
document_id: 0e961ae9-dca5-0100-f156-71cf4fb83122
document_version_independent_id: 0e961ae9-dca5-0100-f156-71cf4fb83122
original_content_git_url: https://github.com/MicrosoftDocs/security-pr/blob/live/security-docs/zero-trust/catalog-ai-defense-capabilities/output-safety-downstream-handling.md
site_name: Docs
depot_name: MSDN.security-docs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.security-docs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_url: ''
asset_id: zero-trust/catalog-ai-defense-capabilities/output-safety-downstream-handling
moniker_range_name: ''
source_path: security-docs/zero-trust/catalog-ai-defense-capabilities/output-safety-downstream-handling.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/security/blob/main/security-docs/zero-trust/catalog-ai-defense-capabilities/output-safety-downstream-handling.md
---

# 7. Output Safety and Downstream Handling

## What this group defends against

The model’s output is treated as untrusted input to the next system. This group counters insecure output handling such as XSS and command injection, sensitive-information disclosure, and exfiltration through rendered output.

## Core capabilities

Output controls treat every model response as untrusted content until it has been validated for its destination and intended use. A response that is safe to display as plain text may still be dangerous when interpreted as markup, a command, a query, code, or an instruction to another agent. The application should therefore classify and transform output, block sensitive disclosure, require structured formats for automation, and obtain human confirmation before consequential actions.

- **Render safely:** apply context-aware encoding and escaping, sanitize structured content, and prevent generated text from being executed or interpreted as application control flow.
- **Validate and protect data:** enforce schemas and allowed values, scan for secrets and regulated information, redact or block sensitive content, and apply classification-based handling.
- **Preserve accountability:** require confirmation before sending, executing, purchasing, deploying, or changing permissions, and retain provenance or watermarking where generated-content traceability is required.

## Which technologies do we use?

Output safety requires both enterprise data-protection services and secure application design. The technologies and practices below classify and prevent sensitive disclosure, filter common web attacks, constrain machine-readable responses to approved schemas, render generated content safely for its destination, and preserve an audit trail from model decision to downstream action.

- **Microsoft Purview Data Loss Prevention (DLP) and Information Protection** — data-protection services that discover and classify sensitive information, apply sensitivity labels and encryption, and enforce policies that warn, block, redact, or audit risky sharing. Use them to inspect AI prompts and responses for sensitive information, secrets, regulated data, and policy-defined content before output is displayed or sent downstream.
- **Azure Web Application Firewall (WAF)** — Layer 7 protection for web applications on Azure Front Door or Application Gateway. Its managed OWASP rules, custom rules, bot controls, rate limits, and detection or prevention modes reduce common HTTP attacks such as cross-site scripting and SQL injection at the application boundary. WAF complements, but does not replace, context-aware output encoding in the application.
- **Schema validation and constrained decoding** — application techniques rather than one product. Require model responses intended for automation to match a narrow JSON or typed schema, reject unknown fields and invalid values, canonicalize data, and map approved values to operations instead of executing free-form text.
- **Context-aware output encoding and safe rendering** — secure-development controls. Encode model output for the exact HTML, URL, JavaScript, SQL, shell, or document context; use templating that escapes by default; prohibit dynamic code execution; and keep generated text out of commands, queries, and application control flow unless it has passed strict validation.
- **Prompt and response auditing** — an instrumentation pattern implemented with application logs, Azure Monitor, Purview Audit, and a SIEM. Record the model and policy decisions, sensitive-data findings, transformations, approvals, destinations, and final action while applying minimization, encryption, access controls, retention, and redaction to the audit data itself.

## Framework mapping

**[OWASP Top 10 for LLM and Generative AI](https://genai.owasp.org/llm-top-10/) (2025)**: Maps to LLM05 Improper Output Handling and LLM02 Sensitive Information Disclosure by treating model output as untrusted input to downstream systems. Encoding, schema validation, DLP, redaction, safe rendering, and confirmation for high-risk actions reduce injection, disclosure, and unsafe automation.

**[MITRE ATLAS](https://atlas.mitre.org/mitigations)**: Maps most directly to AML.M0002 Passive AI Output Obfuscation for reducing output fidelity that could aid model extraction. Output validation, DLP, safe rendering, provenance, and generated-content marking are important complementary controls but should not be presented as named ATLAS mitigations unless a specific current mitigation ID applies.

**[NIST AI RMF 1.0 and NIST AI 600-1](https://www.nist.gov/itl/ai-risk-management-framework)**: Supports **MEASURE** and **MANAGE** by evaluating output safety and reliability, defining disclosure and escalation handling, and requiring human review where downstream use could create material impact.