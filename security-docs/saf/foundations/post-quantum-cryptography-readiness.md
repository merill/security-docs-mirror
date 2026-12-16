---
title: Plan cryptographic agility and post-quantum readiness | Microsoft Learn
description: Learn how to use SAF to build cryptographic agility, including hybrid and post-quantum cryptography, across strategy, architecture, and operations.
canonicalUrl: https://learn.microsoft.com/en-us/security/saf/foundations/post-quantum-cryptography-readiness
platformId: bc6d65d3-4d56-f40f-c37b-780db7ad418c
locale: en-us
uhfHeaderId: MSDocsHeader-Security
page_type: conceptual
breadcrumb_path: /security/breadcrumb/toc.json
feedback_system: Standard
feedback_help_link_type: ''
ms.author: mas
author: MarkSimos
ms.date: 2026-12-16T00:00:00Z
ms.service: security
ms.subservice: zero-trust
ms.topic: concept-article
document_id: 00a2ad89-bd63-39bb-5455-bfb5a6f7f55f
document_version_independent_id: 00a2ad89-bd63-39bb-5455-bfb5a6f7f55f
original_content_git_url: https://github.com/MicrosoftDocs/security-pr/blob/live/security-docs/saf/foundations/post-quantum-cryptography-readiness.md
site_name: Docs
depot_name: MSDN.security-docs
schema: Conceptual
toc_rel: ../../zero-trust/toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.security-docs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_url: ''
asset_id: saf/foundations/post-quantum-cryptography-readiness
moniker_range_name: ''
source_path: security-docs/saf/foundations/post-quantum-cryptography-readiness.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/security/blob/main/security-docs/saf/foundations/post-quantum-cryptography-readiness.md
---

# Plan cryptographic agility and post-quantum readiness

This article is part of the Microsoft Security Adoption Framework (SAF) reference guidance.

Cryptographic agility is the ability of an organization to rapidly and safely change which cryptographic algorithms it uses. To achieve it, your organization must be able to discover, prioritize, and update cryptographic dependencies over time at enterprise scale.

Building this capability is foundational for maintaining trust in security controls and is an urgent priority for organizations. This capability is important because the likelihood is increasing that some current cryptographic algorithms that underpin technical controls across modern environments will be weakened or defeated sooner than many organizations expect.

Quantum computing is the most widely recognized driver, but AI is beginning to accelerate cryptanalysis, which finds new ways to defeat cryptography with or without a quantum computer.

Quantum-resistant algorithms are commonly referred to as post-quantum cryptography (PQC). Migrating to PQC is the most urgent use of cryptographic agility today, but it won't be the last. Because no single algorithm can be relied on to resist every future attack, the most resilient approach is hybrid cryptography, which combines classical and quantum-resistant algorithms so that protection holds as long as at least one of them remains secure.

## How this impacts security and organizational risk

If attackers can break cryptography in use through quantum computing, traditional cryptanalysis, or AI-assisted cryptanalysis, they can undermine trust in core security controls and significantly increase organizational risk.

Cryptography provides foundational trust for much of the technology environment. Authentication, digital signatures, software integrity, and secure communications such as TLS depend directly on cryptography, while many other security controls depend indirectly on those capabilities. This means a cryptographic break affects far more than encryption: it can affect identities, applications, infrastructure, devices, software updates, communications, and the trust relationships between them.

Cryptographic risk affects almost all security domains because authentication, signing, and encryption are embedded across:

- Cloud and on-premises applications
- Identity and access systems
- Security service edge (SSE) and VPN infrastructure
- Network, storage, and platform infrastructure
- IoT and OT systems
- Partner and supply-chain integrations

## What causes this challenge

Current cryptography depends on hard mathematical problems that are practical to compute in one direction and difficult to reverse. This design is like mixing paint colors together: mixing two colors is easy, but separating the result back into the exact original colors is extremely difficult. Cryptography relies on this one-way property to protect keys, identities, and data.

That protection lasts only as long as nobody finds a practical way to "unmix the paint." Several developments can break this one-way property:

- **Quantum computing** can reverse some of these problems efficiently for certain algorithm families. These problems include the public-key algorithms widely used for key exchange and digital signatures.
- **Traditional cryptanalysis** periodically finds weaknesses in algorithms, including newer ones. For example, [SIKE](https://www.microsoft.com/research/project/sike/), a post-quantum candidate algorithm, was broken in 2022 by researchers using a classical computer.
- **AI-assisted cryptanalysis** can speed up the search for mathematical shortcuts, implementation flaws, and side channels. This capability might expose weaknesses that attackers can exploit with or without a quantum computer.

As these capabilities mature, organizations need to:

1. Identify vulnerable or weakened algorithms and dependencies.
2. Replace them with hybrid cryptography that combines established classical and quantum-resistant algorithms.
3. Maintain readiness to replace individual algorithms again as the threat environment, cryptanalysis, standards, and guidance evolve.

This is why cryptographic agility is critical, not optional.

The objective isn't only to replace today's vulnerable algorithms. Organizations need the ability to change cryptography repeatedly as standards, threats, implementations, and cryptanalytic understanding evolve. **PQC creates the immediate migration need; cryptographic agility creates the durable ability to adapt as cryptography changes again.**

For a short video overview of how quantum computing and AI affect today's cryptography, and what organizations can do now, see *Tech in Five: What's the fuss with cryptography right now?* by John Savill.

## Use hybrid cryptography to avoid single-algorithm risk

Hybrid cryptography combines two or more independent algorithms, typically an established classical algorithm and a quantum-resistant algorithm, in the same key exchange or signature. When properly constructed, a hybrid approach remains secure as long as at least one of its algorithms remains secure. This approach is like using two different locks on a door: an attacker must defeat both.

The SIKE example shows why this approach matters: SIKE was a promising quantum-resistant candidate until researchers broke it by using a classical computer. A deployment that combined SIKE with a classical algorithm would still be protected by the classical algorithm.

Hybrid cryptography supports cryptographic agility in three ways:

- **Defense in depth**: a break in one algorithm, whether from quantum computing, traditional cryptanalysis, or AI-assisted cryptanalysis, doesn't expose protected data or trust relationships on its own.
- **Easier replacement**: individual algorithms can be swapped out when they're no longer adequate, without redesigning the whole system.
- **Diverse foundations**: combining algorithms based on different mathematical problems reduces the chance that a single advance weakens all of them.

Hybrid approaches are already in wide use. For example, much of today's TLS traffic uses hybrid key exchange that combines a classical elliptic curve algorithm with ML-KEM.

## How urgent is it to build cryptographic agility?

Three factors make early action important:

- **Transition lead time is long**: large estates require time to plan, map dependencies, build supporting infrastructure such as PKI, and deploy changes in phases.
- **Harvest now, decrypt later risk exists now**: long-lived sensitive data can be captured today and decrypted later, by a quantum computer or by any future break of the algorithm protecting it.
- **Breakthroughs can arrive without warning**: quantum hardware progress is publicly visible, but algorithm improvements have repeatedly lowered the estimated resources needed, and an AI-assisted or traditional cryptanalysis breakthrough could arrive with little notice.

At an operational level, building cryptographic agility is a large-scale software, hardware, and infrastructure modernization program. Cryptography is embedded throughout operating systems, applications, services, protocols, certificates, libraries, firmware, devices, and partner dependencies. Organizations should therefore treat it as an ongoing program rather than a single cryptographic upgrade.

Starting early can also help organizations avoid resource and supply constraints as adoption accelerates. Many organizations could need the same specialized products and services at roughly the same time.

This creates a dynamic similar to preparing for a natural disaster: organizations that prepare early can obtain the resources they need deliberately, while organizations that wait until urgency is widespread might face shortages, higher costs, limited alternatives, and increased exposure to low-quality products or scams.

Delaying increases the chance of compressed timelines, supplier constraints, and rushed implementation risk.

## SAF approach for cryptographic agility

Use SAF to coordinate cross-functional execution:

- **Strategy and governance**: establish ownership, sponsorship, priorities, and risk tolerance.
- **Architecture**: build enterprise cryptography and trust-chain inventory and dependency maps, and define target hybrid cryptography patterns that allow individual algorithms to be replaced.
- **Disciplined execution**: sequence changes by risk, business criticality, and attack-path impact.
- **Operations and validation**: monitor rollout quality, regressions, and control effectiveness, and track new cryptanalysis findings and algorithm deprecation guidance.

## Planning a cryptographic agility program

A practical transition plan should include:

1. **Discover** where vulnerable or weakened algorithms are used and which systems depend on them.
2. **Evaluate** vendor and platform support timelines for hybrid and quantum-resistant options.
3. **Plan** phased migration waves and rollback-safe change windows.
4. **Implement** with governance, testing, and evidence tracking.

Additional planning considerations:

- **Treat this as a program**: cryptographic agility spans multiple teams and disciplines.
- **Prefer hybrid deployments**: combine established classical and quantum-resistant algorithms rather than relying on any single algorithm, so that a future break in one doesn't expose your data or trust relationships.
- **Use platform cryptography libraries**: rely on operating system and platform cryptography libraries rather than cryptography built into individual applications, so algorithm changes can be made in fewer places.
- **Prepare for different update types**: migration paths can vary significantly. Some dependencies can be addressed through software or configuration updates, while others might require new cryptographic libraries, certificates, firmware, hardware, or replacement of systems whose vendors no longer provide suitable updates. Track vendor support for hybrid and quantum-resistant implementations as part of migration planning.
- **Start long-lead projects early**: some changes require longer-term investment than a software or configuration update. For example, you might need to set up a parallel certificate authority (CA) and public key infrastructure (PKI) hierarchy that issues hybrid or quantum-resistant certificates alongside your existing ones. This can involve new or upgraded hardware security modules (HSMs), new root and issuing CAs, distributing new trust anchors to every device, application, and partner that validates your certificates, and operating both hierarchies until older systems are retired. Identify these projects early so their timelines don't limit how quickly you can respond to a new weakness. Once in place, this infrastructure also makes future algorithm changes faster.
- **Plan for performance and capacity impact**: hybrid and quantum-resistant algorithms often use larger keys and signatures, which can increase bandwidth and CPU use. Test larger key sizes early so they don't block a future change.
- **Prioritize strategically**: focus first on high-value assets, identity and control planes, core trust services, and data that must stay confidential for many years.
- **Monitor cryptanalysis developments**: track guidance from standards bodies such as NIST on weakened or deprecated algorithms, including findings from AI-assisted research. Feed that guidance into your inventory and migration priorities so that a new weakness becomes a planned change rather than an emergency.