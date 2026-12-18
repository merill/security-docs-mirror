---
title: Implement TLS 1.3 with Hybrid Post-Quantum Key Exchange | Microsoft Learn
description: Why TLS 1.3 is the foundation for hybrid PQC, how to enable it on Windows and Azure, and what to plan for.
canonicalUrl: https://learn.microsoft.com/en-us/security/saf/foundations/tls-1-3
platformId: 790d85ef-e1ba-b0da-f3ae-bb8ba61904ba
locale: en-us
uhfHeaderId: MSDocsHeader-Security
page_type: conceptual
breadcrumb_path: /security/breadcrumb/toc.json
feedback_system: Standard
feedback_help_link_type: ''
ms.author: mas
author: MarkSimos
ms.date: 2026-12-18T00:00:00Z
ms.service: security
ms.subservice: zero-trust
ms.topic: concept-article
document_id: 51665225-8f37-b7b0-792d-7aefa7025331
document_version_independent_id: 51665225-8f37-b7b0-792d-7aefa7025331
original_content_git_url: https://github.com/MicrosoftDocs/security-pr/blob/live/security-docs/saf/foundations/tls-1-3.md
site_name: Docs
depot_name: MSDN.security-docs
schema: Conceptual
toc_rel: ../../zero-trust/toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.security-docs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_url: ''
asset_id: saf/foundations/tls-1-3
moniker_range_name: ''
source_path: security-docs/saf/foundations/tls-1-3.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/security/blob/main/security-docs/saf/foundations/tls-1-3.md
---

# Implement TLS 1.3 with Hybrid Post-Quantum Key Exchange

Why TLS 1.3 is the foundation for hybrid PQC, how to enable it on Windows and Azure, and what to plan for

**Applies to:** Windows 11 · Windows Server 2025 · Azure Front Door · Azure App Service · Azure Functions

Transport Layer Security (TLS) 1.3 is the first step in protecting data in transit against attacks on current cryptography by AI or quantum computing. This article explains what Microsoft documents today about implementing TLS 1.3, why it enables hybrid post-quantum cryptography (PQC), which impacts to plan for, and which Microsoft products support it.

Important

Post-quantum standards, product support, and threats are evolving, so this guidance can change. Check the date on this page each time you return.

## Why TLS 1.3 matters for post-quantum cryptography

### Primary threat: real-time attacks on key exchange and authentication

Every TLS connection starts with two jobs that rely on asymmetric (public-key) cryptography. **Authentication** lets the server prove its identity with a certificate and a digital signature, so the client knows it is talking to the real server. Both depend on mathematical problems, such as those behind RSA, elliptic curves, and finite-field Diffie-Hellman, that are assumed to be too hard to solve in practice. **Key exchange** lets the client and server agree on shared secrets that protect the session.

That assumption is under pressure from more than one direction.

First, a cryptographically relevant quantum computer (CRQC) could one day solve these math problems.

Second, AI is now accelerating the mathematical research that uncovers weaknesses in cryptographic algorithms, without the need for a quantum computer. Recent U.S. government guidance emphasizes modernizing cryptographic infrastructure, while noting that recent AI advances don't currently present an immediate, widespread threat to the cryptography in use. The concern is not that a break has happened. It is that a break in asymmetric cryptography could arrive with little warning, and nearly every secure connection depends on it.

The most urgent risk is an attacker who can break asymmetric cryptography **in real time**, fast enough to act during the handshake. That attacker doesn't need to store anything and doesn't need to wait. Two attacks become possible:

- **Breaking the key exchange.** An active attacker positioned on the network recovers the shared secret while the connection is being established. From that point, the attacker can read traffic and alter it in transit.
- **Spoofing and impersonation.** An attacker who can forge a signature, or derive a private key from a public key, can impersonate a trusted server or client. Users and applications believe they are connected to a legitimate service, which exposes credentials, tokens, and data, and allows tampered responses or malicious content to be delivered.

These attacks matter now because their impact is immediate. They don't depend on how long the data stays sensitive, and they threaten integrity and trust as well as confidentiality.

### Secondary threat: harvest now, decrypt later

The second threat is slower but just as real. Attackers can record encrypted network traffic today and decrypt it later, once they can break the key exchange that protected it, whether through a cryptographically relevant quantum computer or through a future analytical breakthrough. This is called harvest now, decrypt later (HNDL). It matters most for data that must stay confidential for many years. Recording traffic is cheap, passive, and invisible to the victim, and a connection that has been recorded can't be reprotected afterward. Real-time attacks and HNDL attack the same asymmetric algorithms, so one migration addresses both.

### How TLS 1.3 helps protect data in transit

TLS 1.3 doesn't make classical cryptography quantum-safe on its own. What it does is remove weaker design choices, shrink the attack surface of the handshake, and provide the extensible negotiation that post-quantum algorithms need. Compared with TLS 1.2 and earlier, TLS 1.3:

- **Always uses ephemeral key exchange.** TLS 1.3 removes RSA key transport and static Diffie-Hellman. Every handshake generates fresh keys, so session secrets aren't derived from the server's long-term certificate key. A later compromise of that key doesn't expose past sessions, and an attacker has to attack each handshake separately. This limits the damage, but it doesn't help if the ephemeral exchange itself is broken, which is why a post-quantum component is also needed.
- **Removes legacy and weak options.** Older ciphers, CBC modes, compression, renegotiation, and weak hash functions are gone. Only authenticated encryption is allowed. There are fewer insecure options for an attacker to force a connection into.
- **Signs the whole handshake.** The server signs a hash of the entire handshake transcript, so an attacker who alters negotiated parameters in transit is detected. TLS 1.3 also includes a built-in signal that detects attempts to downgrade the connection to an older version.
- **Encrypts more of the handshake.** Server certificates and most extensions are encrypted after the first exchange, so a passive observer learns less about who is connecting to what.
- **Negotiates algorithms through extensible lists.** Key exchange groups and signature algorithms are negotiated from lists that can change. That is how hybrid groups that include ML-KEM for key establishment, and later post-quantum signatures such as ML-DSA for authentication, can be added without redesigning the protocol, and how you can change them through configuration if a weakness is found.

For a real-time attack, this means you can require an attacker to break two independent algorithms to recover the session secrets, and you have a path to post-quantum authentication in the same protocol. For harvest now, decrypt later, the same hybrid secrets protect recorded traffic. TLS versions before 1.3 offer neither option.

### Why only TLS 1.3 can carry post-quantum key exchange

TLS 1.0, 1.1, and 1.2 don't support post-quantum key establishment, and they won't. TLS 1.3 negotiates key exchange through supported groups, a flexible, extensible mechanism that lets a client and server agree on any key establishment method both support. That is what allows new methods based on the Module-Lattice-Based Key-Encapsulation Mechanism (ML-KEM, FIPS 203) to be added without redesigning the protocol. Earlier versions can't negotiate these groups.

A group is how the client and server establish shared secrets that are used to protect traffic. A cipher suite is how they then use those secrets to protect traffic. They are separate settings, and enabling TLS 1.3 doesn't by itself change the group. Unless you also enable a hybrid group, you still get classical key exchange.

### What "hybrid" means and why it's the recommended default

Hybrid key exchange runs a classical exchange (such as X25519 or NIST P-256) and ML-KEM together, and derives the session keys from both. The connection stays protected as long as either algorithm remains secure, whether a weakness is found by a quantum computer, by AI-assisted cryptanalysis, or by conventional research. This approach gives you quantum resistance without betting everything on a newer algorithm. Hybrid also supports cryptographic agility: you can change the negotiated group through configuration rather than by redesigning applications.

Microsoft recommends using hybrid key exchange. Where a specific requirement calls for pure post-quantum key exchange, ML-KEM-only groups are also available in recent Windows updates.

The hybrid groups defined for TLS 1.3 are:

| Group | Classical component | Post-quantum component | When to use |
| --- | --- | --- | --- |
| X25519MLKEM768 | X25519 | ML-KEM-768 | Best browser interoperability and the usual first choice. Not available in legacy FIPS mode. |
| SecP256r1MLKEM768 | NIST P-256 | ML-KEM-768 | Environments that need NIST-curve classical components. |
| SecP384r1MLKEM1024 | NIST P-384 | ML-KEM-1024 | Highest security level, for example where CNSA 2.0 is in scope. |

### What hybrid key exchange does and doesn't protect

Hybrid key exchange protects the secrets that are negotiated in the TLS handshake. An attacker who can't break both the classical and the post-quantum component can't recover the secrets, so can't read or alter the connection in real time and can't decrypt recorded traffic later. It doesn't change how the peer is authenticated. Currently, server certificates and signatures still use classical algorithms such as RSA and ECDSA, so an attacker who can forge those signatures in real time could still impersonate a server, even if the key exchange is hybrid. Closing that gap requires post-quantum signatures such as ML-DSA and a migration of certificates and PKI, which takes longer because applications, certificate authorities, and trust stores all have to change. Recent Windows updates support post-quantum authentication in TLS 1.3, and you can start testing it now. Run both tracks, but start with key exchange: you can deploy it today without issuing new certificates, and it removes the shared dependency behind both attacks.

## Implement TLS 1.3 on Windows

### TLS 1.3 is on by default

Windows 11 and Windows Server 2022 and later support TLS 1.3 in the Schannel security provider for both client and server roles, and it's enabled by default. No additional configuration is required to turn the protocol on. Windows Server 2019 and earlier, and Windows 10, don't support TLS 1.3, and enabling it on those versions isn't a safe configuration. Upgrade those systems instead.

### Hybrid post-quantum key exchange is not on by default

Having TLS 1.3 doesn't give you post-quantum protection. The ML-KEM hybrid groups are available in Windows 11 24H2 and later and Windows Server 2025, with the required cumulative updates installed, but they are disabled by default. By default, Windows offers the classical groups curve25519, nistP256, and nistP384. Windows Server 2022 supports TLS 1.3 but doesn't offer the hybrid groups.

To enable hybrid key exchange:

1. Confirm the operating system and update level: Windows 11 24H2 or 25H2 with KB5089573 or later, Windows 11 26H1 with KB5095091 or later, or Windows Server 2025 with KB5099536 or later.
2. Add the hybrid groups to the TLS supported groups list and put the one you prefer first. Use Group Policy (ECC Curve Order under Computer Configuration &gt; Administrative Templates &gt; Network &gt; SSL Configuration Settings), or use the TLS PowerShell cmdlets on machines that aren't managed by Group Policy.
3. Keep the classical groups in the list after the hybrid groups so that clients and servers that don't support hybrid can still connect.
4. A restart is rarely needed when groups are changed.
5. Verify which group is negotiated (see Verify the negotiated group later in this article).

```powershell
# Place the hybrid group first in the preferred list
Enable-TlsEccCurve -Name "X25519_MLKEM768" -Position 0
# Review the configured order
Get-TlsEccCurve
```

Important: Group Policy overrides the PowerShell setting. Don't mix both methods on the same machine. If the group order changes after you run the cmdlet, Group Policy is probably overriding it. Always set the hybrid group at position 0, otherwise the machine might not negotiate it.

Note

This example is a simple configuration for testing. In a production system, you'll probably use a more complete and correct set of groups.

## Implement TLS 1.3 on Azure

For Azure services that terminate TLS for you, Microsoft manages much of the work. The key point is that each TLS connection negotiates its key exchange on its own, so hybrid protection applies hop by hop.

### Azure Front Door

Azure Front Door Standard and Premium support TLS 1.3 and hybrid post-quantum key exchange on the connection from the client to the Front Door edge. Hybrid key exchange is on by default, and no customer action is required. Front Door negotiates a hybrid group when the client supports one, and otherwise falls back to a classical group. You can control this per custom domain with a TLS key exchange policy, which is separate from the TLS policy that sets the minimum protocol version and cipher suites.

| Key exchange policy | Supported groups | Use it when |
| --- | --- | --- |
| **Standard** (default) | SecP256r1MLKEM768, X25519MLKEM768, prime256v1, secp384r1, secp521r1 | You want the recommended starting point for most workloads. |
| **Enhanced** | SecP256r1MLKEM768, prime256v1, secp384r1, secp521r1 | You want to exclude X25519-based key exchange. |
| **Custom** | Any of the supported hybrid and classical groups, including SecP384r1MLKEM1024 and X25519 | You need explicit control for security, compliance, or compatibility. |

If you allow TLS 1.2, include at least one classical group in a custom policy. A policy that contains only hybrid groups can't serve TLS 1.2 clients.

### Azure App Service and Azure Functions

Azure App Service and Azure Functions are rolling out support for the X25519MLKEM768 hybrid group for inbound TLS 1.3 connections in public Azure. It is platform managed and opportunistic: you don't change application code, add an app setting, change the minimum TLS version or cipher suites, or obtain a post-quantum certificate. Compatible clients negotiate the hybrid group automatically, and other clients continue with classical key exchange. Availability can vary by region and front end during the rollout. Setting the minimum TLS version to 1.3 doesn't require the hybrid group, and there is no setting to require it.

The rollout covers Windows and Linux Web Apps and Functions apps hosted on App Service infrastructure. Azure Functions on Azure Container Apps isn't included, because it uses Container Apps ingress.

### Layer 4 and pass-through services

Services that pass TLS through without terminating it, such as Azure Load Balancer, don't negotiate TLS themselves. The handshake, including any post-quantum key exchange, happens directly between the client and your backend. Your readiness then depends on the TLS stack of the backend: the operating system, web server, and runtime. Include those backends in your cryptographic inventory and prioritize TLS 1.3 on them.

For services that terminate TLS at the edge, such as Azure Front Door, you can begin the migration without updating every backend at once. Placing an edge service in front of a workload that can't be updated yet protects the client-facing hop while you work on the rest. Protocols that aren't HTTP-based can't be fronted this way and need their own TLS 1.3 plan.

## Developer guidance

Most applications get post-quantum key exchange from the TLS stack beneath them, not from their own code. Your job is to make sure that stack can negotiate TLS 1.3 and the hybrid groups, and that nothing in your code or configuration blocks it.

### Use the platform TLS stack and let it negotiate

- The highest-level design guidance is to make the TLS policy fully configurable outside of the application, such as in a configuration file or an operating system policy.
- Allow TLS 1.3. Don't cap the protocol version at TLS 1.2 in application, framework, or proxy settings.
- Don't hard-code key exchange groups or curves. Pinning a list of classical curves in code or configuration prevents the stack from offering a hybrid group. Prefer the platform defaults, or make the list configurable so you can change it without a release.
- Keep groups and cipher suites separate. A cipher suite restriction doesn't enable or disable a hybrid group, and a group setting doesn't change the cipher suite.
- Update the runtime and libraries. On Windows, applications that rely on Schannel inherit the system's supported groups. Applications that bundle their own TLS library, such as many browsers, open-source servers, and language runtimes, need a library version that supports ML-KEM hybrid groups. For OpenSSL, that means version 3.5 or later.
- Build for crypto-agility. Treat algorithms, groups, and key sizes as configuration. Hybrid is the first change, and further changes, such as pure ML-KEM or post-quantum certificates, will follow.

### Test with larger handshakes

A hybrid handshake carries more data. An ML-KEM-768 public key is 1,184 bytes, compared with 32 bytes for an X25519 key, and a hybrid X25519 plus ML-KEM-768 handshake adds roughly 2 KB overall. The ClientHello message can therefore no longer fit in a single packet. Make sure that your application, load balancers, firewalls, and any code that parses TLS records handle large and fragmented handshake messages correctly.

### Call post-quantum APIs directly only when you need to

If your application implements its own protocol or encrypts application-layer data, it can use ML-KEM directly through Windows cryptographic APIs and Microsoft cryptographic libraries instead of relying on TLS. That is a separate design decision from enabling hybrid TLS and requires its own testing and key-management plan.

### Verify the negotiated group

Enabling a group doesn't guarantee that a given connection uses it. The negotiated group depends on the client, the server, and the TLS version. Verify with a client that you control:

```bash
# OpenSSL 3.5 or later: offer only the hybrid group over TLS 1.3
openssl s_client -connect contoso.example:443 -tls1_3 -groups X25519MLKEM768
```

In the output, look for the negotiated TLS 1.3 group. In a browser, the security panel in developer tools shows the key exchange that was used. On Windows, Schannel doesn't report the negotiated group for each connection, so capture the traffic and inspect the ServerHello message to see which group the server selected. Test through every hop that terminates TLS, because each connection negotiates independently.

## Known impacts to consider

Hybrid post-quantum TLS 1.3 is designed to be a low-friction change, and on managed Azure services it is largely invisible. In your own environments, plan for the following.

| Area | Impact | What to do |
| --- | --- | --- |
| **TLS 1.2 and earlier get no protection** | Connections that negotiate TLS 1.2 or earlier use classical key exchange only, even if the server supports hybrid groups. Legacy clients, devices, and applications that can't use TLS 1.3 stay exposed to HNDL. | Inventory TLS versions in use. Upgrade or isolate clients that can't use TLS 1.3, and put edge services in front of workloads that can't be updated yet. |
| **Both ends must support it** | The hybrid group is used only if the client and server both offer it. Otherwise the connection falls back to a classical group without an error, so you can believe you are protected when you are not. | Measure negotiated groups, not just configuration. Keep classical groups enabled for fallback while the ecosystem catches up. |
| **Not enabled by default on Windows** | Current Windows versions include the hybrid groups but leave them off until you enable them. | Deploy through Group Policy or management tooling, with the hybrid group first and classical groups after it. Don't mix Group Policy and PowerShell. |
| **Larger handshakes** | ML-KEM keys and ciphertexts are much larger than elliptic curve keys. The handshake adds roughly 2 KB and can cause more packets, higher bandwidth use, and slightly longer connection setup. Microsoft testing on Azure Front Door found low CPU overhead (under 1% for the primary groups). On App Service, testing found the expected increase in handshake time. | Reuse connections where you can. Load-test high-rate, short-lived connection patterns and latency-sensitive systems. |
| **Middleboxes and inspection devices** | Firewalls, load balancers, proxies, and TLS inspection or monitoring appliances that parse the ClientHello can fail or silently downgrade when they see large messages or groups they don't recognize. Tools that depend on decrypting traffic must also support TLS 1.3. | Test in a pilot path first. Update or replace devices that break hybrid handshakes, and confirm your monitoring tools support TLS 1.3. |
| **Protection is per hop** | Each TLS connection negotiates separately. Hybrid key exchange on the client-to-Front Door connection doesn't extend to the connection from Front Door to your origin, and App Service's front-end-to-worker connection is negotiated separately. | Map every hop between client and data. Plan origin and internal connections as a later phase, and prioritize the ones carrying sensitive or long-lived data. |
| **Compliance and FIPS considerations** | Not every hybrid group is available in every validated or regulated configuration. For example, X25519-based groups aren't available in legacy FIPS mode. Some regulated environments might require SecP256r1 or SecP384r1 hybrids, or pure ML-KEM. | Follow your organization's cryptographic policy. Choose the group by assurance profile, not just browser compatibility. |
| **Authentication is unchanged** | Hybrid key exchange doesn't make certificates or signatures post-quantum. Certificate chains, code signing, and identity still depend on classical algorithms until the PKI ecosystem moves. | Run a separate track for certificate and PKI readiness, including testing post-quantum certificates in non-production environments. |
| **Limited visibility** | Many platforms don't log the negotiated group by default, so it is hard to tell how much of your traffic is protected. | Add negotiated-group telemetry where you can, and use packet captures or test clients for spot checks. |

## Products that support hybrid post-quantum TLS 1.3 today

The following products document support for TLS 1.3 hybrid key exchange as of the last update date of this article. The list will grow as more services complete their rollout, so check each product's documentation for current availability by region and cloud.

| Product | What is supported | Default | Documentation |
| --- | --- | --- | --- |
| **Windows 11** (24H2, 25H2, 26H1) | Hybrid groups X25519MLKEM768, SecP256r1MLKEM768, and SecP384r1MLKEM1024 in Schannel. Pure ML-KEM and ML-DSA authentication are available in later updates. | Off by default. Enable with Group Policy or PowerShell. | [TLS supported groups in Windows 11 24H2 and later](/en-us/windows/win32/secauthn/tls-supported-groups-in-windows-11-24h2-and-later)**Windows, TLS 1.3 and post-quantum crypto FAQ**https://techcommunity.microsoft.com/blog/post-quantum-crypto-tech-blog/windows-tls-1-3-and-post-quantum-crypto-faq/4556389 |
| **Windows Server 2025** | Same hybrid groups in Schannel for TLS 1.3 server and client roles, with the required cumulative update. | Off by default. Enable with Group Policy or PowerShell. | [TLS supported groups in Windows 11 24H2 and later](/en-us/windows/win32/secauthn/tls-supported-groups-in-windows-11-24h2-and-later)**Preparing for a post-quantum future with TLS in Windows**https://techcommunity.microsoft.com/blog/microsoft-security-blog/preparing-for-a-post-quantum-future-with-tls-in-windows/4572619 |
| **Azure Front Door** (Standard and Premium) | Hybrid key exchange on the client-to-edge connection, with classical fallback and a configurable key exchange policy. | On by default. No action required. | [TLS key exchange policy in Azure Front Door](/en-us/azure/frontdoor/tls-key-exchange-policy)[Configure an Azure Front Door TLS policy](/en-us/azure/frontdoor/tls-policy)**Azure Front Door now supports post-quantum resilient hybrid TLS 1.3**https://techcommunity.microsoft.com/blog/post-quantum-crypto-tech-blog/azure-front-door-now-supports-post-quantum-resilient-hybrid-tls-1-3/4571081 |
| **Azure App Service** and **Azure Functions** (public Azure) | X25519MLKEM768 on inbound TLS 1.3 connections to apps on App Service infrastructure. Azure Functions on Container Apps is excluded. | Platform managed and rolling out. No customer setting. | **Preparing Azure App Service and Azure Functions TLS for post-quantum cryptography**https://azure.github.io/AppService/2026/11/09/post-quantum-tls-app-service-azure-functions.html |

Microsoft 365 services aren't listed because service-level details for hybrid post-quantum TLS haven't been published yet. Check the Microsoft 365 documentation for updates.