---
title: Use hybrid cryptography for data in transit | Microsoft Learn
description: Learn how hybrid cryptography combines classical and post-quantum algorithms to protect data in transit, and how to plan, implement, and validate hybrid TLS key exchange on Azure Front Door, Azure App Service, and Windows.
canonicalUrl: https://learn.microsoft.com/en-us/security/saf/foundations/hybrid-cryptography-data-in-transit
platformId: 68962ba1-9f5d-389f-d26c-2ed1de3993e8
locale: en-us
uhfHeaderId: MSDocsHeader-Security
page_type: conceptual
breadcrumb_path: /security/breadcrumb/toc.json
feedback_system: Standard
feedback_help_link_type: ''
ms.author: mas
author: MarkSimos
ms.date: 2026-12-17T00:00:00Z
ms.service: security
ms.subservice: zero-trust
ms.topic: concept-article
document_id: 4427687d-352b-d9ad-89ee-149d6903196b
document_version_independent_id: 4427687d-352b-d9ad-89ee-149d6903196b
original_content_git_url: https://github.com/MicrosoftDocs/security-pr/blob/live/security-docs/saf/foundations/hybrid-cryptography-data-in-transit.md
site_name: Docs
depot_name: MSDN.security-docs
schema: Conceptual
toc_rel: ../../zero-trust/toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.security-docs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_url: ''
asset_id: saf/foundations/hybrid-cryptography-data-in-transit
moniker_range_name: ''
source_path: security-docs/saf/foundations/hybrid-cryptography-data-in-transit.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/security/blob/main/security-docs/saf/foundations/hybrid-cryptography-data-in-transit.md
---

# Use hybrid cryptography for data in transit

Hybrid cryptography pairs a classical algorithm with a post-quantum algorithm in a single operation, such as a key exchange. Protection holds as long as at least one of the two algorithms remains secure. This approach lets organizations start defending against future quantum attacks without giving up the proven security of classical cryptography.

Microsoft recommends hybrid cryptography as part of a broader cryptographic program that includes cryptographic inventory and cryptographic agility. For more information, see [Plan cryptographic agility and post-quantum readiness](post-quantum-cryptography-readiness).

## Why use hybrid cryptography?

AI is beginning to accelerate cryptanalysis, including the search for mathematical shortcuts in the hard problems that asymmetric algorithms depend on. Many systems use RSA or elliptic-curve cryptography to establish keys and to create and verify signatures. Advances in AI-assisted mathematics could expose previously unknown weaknesses in these algorithms.

A sufficiently capable quantum computer, once one exists, could also break these algorithms. Sensitive data captured today could therefore be decrypted later, which matters for data that must remain confidential for a long time. This concern is known as the *harvest now, decrypt later* (HNDL) threat.

Post-quantum cryptography is designed to resist attacks from both classical and quantum computers. However, newer algorithms still need continued analysis and implementation experience.

A properly designed hybrid construction holds if **at least one component remains secure**, subject to the construction's security assumptions and correct implementation. Hybrid cryptography provides two benefits:

- **Algorithm diversity.** The classical and post-quantum components rely on different mathematical problems. To compromise the exchange, an attacker must break both.
- **Protection during transition.** Because of that diversity, organizations can adopt a newer post-quantum algorithm without risking exposure of their data if that algorithm turns out to be weaker than expected.

Use established protocols and platform implementations. Combining two algorithms yourself doesn't automatically produce a secure hybrid mechanism.

## Use hybrid key exchange with TLS

Different cryptographic operations address different risks. Hybrid key exchange (also called key establishment) is how the two endpoints of a connection agree on the key that encrypts the data they send. That key protects the confidentiality of the data in transit. Using a hybrid key exchange today protects that data against *harvest now, decrypt later* attacks: an attacker who records the traffic can't later recover the key by breaking only the classical algorithm.

Hybrid key exchange doesn't modernize certificates, signatures, or encrypted data at rest. Those needs separate migration work.

Hybrid key exchange requires TLS 1.3, but TLS 1.3 alone doesn't provide it. A connection gets hybrid protection only when both endpoints support the same hybrid group and negotiate it. A TLS 1.3 client that supports only classical groups still connects, with classical key exchange. Hybrid groups are TLS *supported groups*, not cipher suites, so cipher-suite settings don't enable, disable, or prioritize them.

Each hybrid group combines a classical elliptic-curve key exchange with ML-KEM (Module-Lattice-Based Key-Encapsulation Mechanism), a post-quantum key encapsulation mechanism standardized by NIST. Common hybrid groups include:

| Hybrid group (IANA name) | Windows Schannel name | Classical component | Post-quantum component |
| --- | --- | --- | --- |
| X25519MLKEM768 | `x25519_mlkem768` | X25519 | ML-KEM-768 |
| SecP256r1MLKEM768 | `secp256r1_mlkem768` | P-256 | ML-KEM-768 |
| SecP384r1MLKEM1024 | `secp384r1_mlkem1024` | P-384 | ML-KEM-1024 |

X25519MLKEM768 is widely used for browser-based HTTPS traffic.

## Plan your deployment

Before you enable a hybrid mechanism:

- **Inventory cryptography.** Identify protocols, algorithms, libraries, certificates, keys, services, and third-party dependencies.
- **Prioritize by risk.** Start with sensitive data that must remain confidential for a long time, internet-facing services, and critical trust dependencies.
- **Map connection boundaries.** Record where TLS terminates and where separate connections begin, including proxies, gateways, load balancers, and origins. Each connection negotiates its key exchange independently.
- **Confirm platform support.** Check the exact product, operating system build, client, and service configuration.
- **Define fallback policy.** TLS negotiation lets clients that don't support a hybrid group fall back to classical key exchange. That keeps them connected, but without post-quantum protection. Decide which clients can use classical negotiation and which workloads must fail rather than connect without hybrid protection.
- **Pilot and measure.** Test compatibility, negotiated groups, handshake failures, latency, and rollback before you expand deployment.

## Implement hybrid TLS

TLS 1.3 hybrid key exchange is a practical starting point for protecting new connections. Both endpoints must support it, and the connection must negotiate a hybrid group.

### Azure Front Door

Azure Front Door supports hybrid key exchange for the **client-to-Front Door** connection. Its key exchange policy controls which groups Front Door can negotiate for a domain:

| Policy | Hybrid groups included | When to use |
| --- | --- | --- |
| **Standard** (default) | SecP256r1MLKEM768, X25519MLKEM768, plus classical groups | Recommended starting point for most workloads |
| **Enhanced** | SecP256r1MLKEM768, plus classical groups (no X25519-based groups) | When requirements exclude X25519 |
| **Custom** | Any supported group, including SecP384r1MLKEM1024 | Explicit control for security, compliance, or compatibility |

- Review the TLS key exchange policy for your domain.
- Keep **Standard**, or select **Enhanced** or **Custom** when security or compatibility requirements call for it.
- Test with representative TLS 1.3 clients that support a permitted hybrid group.
- Inspect the negotiated group and monitor connection failures.
- Assess the separate **Front Door-to-origin** connection independently. The domain's key exchange policy doesn't configure it.

If TLS 1.2 clients must connect, a custom policy must include a compatible classical group. A connection that falls back to classical key exchange is still encrypted, but it doesn't gain the post-quantum key-establishment protection of a hybrid group.

For more information, see [TLS key exchange policy in Azure Front Door](/en-us/azure/frontdoor/tls-key-exchange-policy).

### Azure App Service and Azure Functions

Azure App Service supports hybrid key exchange with X25519MLKEM768 for compatible TLS 1.3 clients in public Azure. When both the client and the App Service front end support the group, they negotiate it automatically. The platform manages this negotiation, and there's no customer setting to enable or require the hybrid group.

Scope:

- **Covered:** inbound client-to-front-end connections for Web Apps and for Azure Functions apps hosted on App Service infrastructure, on Windows and Linux. This coverage includes app and SCM (Kudu) endpoints, default and custom domains, and mutual TLS (mTLS) connections.
- **Not covered:** the separate connection between the App Service front end and the app worker. It negotiates independently, and hybrid key exchange doesn't extend to it.
- **Not covered:** Azure Functions on Azure Container Apps.

You don't need to change app configuration, minimum TLS version, cipher-suite settings, or certificates and bindings. No post-quantum certificate is required. Setting the minimum TLS version to 1.3 doesn't require hybrid key exchange, because TLS 1.3 clients that support only classical groups can still connect.

For more information, see [Post-quantum hybrid key exchange in Azure App Service](/en-us/azure/app-service/overview-tls#post-quantum-hybrid-key-exchange).

### Windows applications that use Schannel

Windows applications that use Schannel can use hybrid TLS groups when the required platform support and configuration are present. Applications that use another TLS stack must be assessed separately.

In Windows 11 version 24H2 and later, Schannel supports the ML-KEM groups but **disables them by default**. Check the minimum build for your Windows version in [TLS supported groups in Windows 11 versions 24H2 and later](/en-us/windows/win32/secauthn/tls-supported-groups-in-windows-11-24h2-and-later). The ML-KEM groups aren't available in legacy FIPS mode, which is no longer recommended or required for FIPS-approved operation.

- Confirm that the application uses Schannel and supports TLS 1.3.
- Confirm that the target build supports the groups you want to use.
- Configure the groups with Group Policy or the TLS PowerShell cmdlets.
- Test with compatible and classical-only clients. Verify the negotiated group and the expected fallback.
- Roll out gradually and monitor connection failures.

#### Example group order

The following example order prefers hybrid groups first, then a post-quantum-only group, then classical groups, with P-256 and X25519 last:

1. `secp384r1_mlkem1024` (hybrid)
2. `x25519_mlkem768` (hybrid)
3. `mlkem1024` (post-quantum only)
4. `nistP384`
5. `nistP521`
6. `nistP256`
7. `curve25519`

`mlkem1024` is listed after the hybrid groups so that hybrid is preferred, and before the classical groups so that a peer that supports ML-KEM-1024 but no listed hybrid group still gets post-quantum key establishment. Any group that isn't in your list is disabled, so add groups your clients need, such as `secp256r1_mlkem768`.

#### Configure with Group Policy

To configure groups across many computers, go to **Computer Configuration** &gt; **Administrative Templates** &gt; **Network** &gt; **SSL Configuration Settings** &gt; **ECC Curve Order**. List every group you want to enable, in priority order.

#### Configure with PowerShell

To configure a single computer, run the following script in an elevated PowerShell session. The script saves the current list, replaces it with the listed groups in priority order (highest first), and restores the saved list if any step fails.

```powershell
$groups = @(
    'secp384r1_mlkem1024',
    'x25519_mlkem768',
    'mlkem1024',
    'nistP384',
    'nistP521',
    'nistP256',
    'curve25519'
)

# Save the current list so it can be restored.
$original = @(Get-TlsEccCurve)
"Current order:"; $original

function Set-GroupOrder([string[]]$names) {
    foreach ($g in @(Get-TlsEccCurve)) { Disable-TlsEccCurve -Name $g -ErrorAction Stop }
    for ($i = 0; $i -lt $names.Count; $i++) {
        Enable-TlsEccCurve -Name $names[$i] -Position $i -ErrorAction Stop
    }
}

try {
    Set-GroupOrder $groups
}
catch {
    Write-Warning "Configuration failed: $($_.Exception.Message). Restoring the original order."
    Set-GroupOrder $original
    throw
}

"New order:"; Get-TlsEccCurve
```

## Validate and operate

For each deployment, record evidence that the intended protection is actually in use:

- Confirm the **negotiated group**, not just the list of enabled groups.
- Test each TLS termination point and downstream connection separately.
- Test intermediate devices to make sure they can handle larger handshake messages.
- Test compatible, incompatible, and classical-only clients.
- Monitor handshake success, latency, and intermediary compatibility. Hybrid handshakes are larger.
- Track exceptions, fallback, ownership, and a rollback path.

Review algorithm guidance and product support regularly. Hybrid cryptography reduces reliance on a single algorithm. It doesn't replace sound implementation, key management, monitoring, or a continuing migration program.