---
title: Secure internet-facing applications | Microsoft Learn
description: Steps to secure websites, APIs and the platforms they run on, assuming attackers find and probe them within hours of a new vulnerability.
canonicalUrl: https://learn.microsoft.com/en-us/security/saf/scenarios/minimize-damage/ai-enabled-attacks-secure-internet-facing-applications
platformId: faf3feb5-777c-2b09-1efe-6871829ec7ae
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
document_id: b92f846f-fadb-8c33-7390-fd55c1bce397
document_version_independent_id: b92f846f-fadb-8c33-7390-fd55c1bce397
original_content_git_url: https://github.com/MicrosoftDocs/security-pr/blob/live/security-docs/saf/scenarios/minimize-damage/ai-enabled-attacks-secure-internet-facing-applications.md
site_name: Docs
depot_name: MSDN.security-docs
schema: Conceptual
toc_rel: ../../../zero-trust/toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.security-docs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_url: ''
asset_id: saf/scenarios/minimize-damage/ai-enabled-attacks-secure-internet-facing-applications
moniker_range_name: ''
source_path: security-docs/saf/scenarios/minimize-damage/ai-enabled-attacks-secure-internet-facing-applications.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/security/blob/main/security-docs/saf/scenarios/minimize-damage/ai-enabled-attacks-secure-internet-facing-applications.md
---

# Secure internet-facing applications

Work through this guide from top to bottom, with your Microsoft team if you have one.

Important

AI is increasing the speed and scale of attacks, so this guidance can change quickly as we learn from new incidents. Act on it now, and check the date on this page each time you return.

Control numbers: each control in this guide has a number in square brackets (for example, [04.23]). Each point under a control adds a further number ([04.23.1]). Notes, limits, and links that add to the point above have no number of their own. You can quote these numbers in your own notes and in questions to Microsoft.

| Scope | Source | How to read this |
| --- | --- | --- |
| Anything reachable from the internet: business-critical websites and apps, APIs and API gateways, the platforms they run on (Internet Information Services (IIS) and other web servers, App Service, virtual machines), and the public IP addresses, DNS names, and management interfaces that expose them. Plan on the assumption that automated, AI-enabled attackers find and probe these resources within hours of a new vulnerability becoming public. | Microsoft Learn, Microsoft security guidance, and the US Cybersecurity and Infrastructure Security Agency (CISA). For current campaigns, check the Microsoft Security Response Center (MSRC) Security Update Guide and CISA's Known Exploited Vulnerabilities catalog. | Each point gives the target state in bold, followed by additional information. Product names, licensing, and preview status were checked against Microsoft Learn on 11 December 2026; check the linked articles before you act. Attacker activity is summarized as defender observations only. |

**Contents**

**[04.01]** Weigh each recommendation against your organization's policies and practices. If a recommendation isn't practical, record that and skip it. If a recommendation needs an exception, or local regulations require a different approach, weigh the risk against the benefit. Then record the exception, its reason, and the accepted risk. This guidance isn't legal advice.

## What responders have observed

Observations from Microsoft incident response, Microsoft Threat Intelligence, and current advisories explain why the following controls are important:

- **Plan for exploitation within hours of disclosure.**Assume internet-facing systems are probed by automated tools within hours of a vulnerability becoming public.
    - In December 2026, Microsoft fixed two actively exploited IIS and ASP.NET flaws within days of each other. An Exchange Server flaw in Outlook on the web was added to CISA's Known Exploited Vulnerabilities catalog. Microsoft's guidance for each vulnerability is in the MSRC Security Update Guide.
    - Ref: https://www.cisa.gov/news-events/alerts/2026/12/10/critical-vulnerability-impacting-aspnet-and-net-framework-requires-immediate-patching
    - Ref: https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519
- **Default installations are targets, not just custom apps.**CISA noted that the December 2026 ASP.NET flaw affects default IIS and ASP.NET configurations. National CERT advisories point out that Exchange Server and SharePoint Server run on the same platform. Products that you don't usually treat as websites can also be exposed.
    - Ref: https://cert.europa.eu/publications/security-advisories/2026-024/
- **Agentic tooling finds and works the exposure at machine speed.**ARTEX, an AI-driven penetration testing framework abused by many threat actors since its release in July 2026, is mainly a web application testing tool. It looks for injection flaws (SQL, server-side template, and XML external entity injection), file upload flaws, authentication bypass, and insecure direct object references. It also does network reconnaissance and credential attacks. Depending on the target's defenses, it can get from reconnaissance to persistent, privileged access in minutes.
    - Ref: https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/
- **Static blocks are short-lived; behavioral signals are more reliable.** Operators change source addresses and user agents to get past static or signature-based blocking. Microsoft's most reliable signal is behavioral: many different requests in a short time, and retries of variations on the same technique at machine speed.
- **A compromised web app is a way into everything it can reach.** In the campaign Microsoft reported in November 2026, it saw shell commands embedded in user agent strings, attempts to obtain App Service authentication tokens, and reconnaissance of Foundry Tools (formerly Azure AI services). Secrets are also found shipped to browsers in JavaScript (see [Secure app identities](ai-enabled-attacks-secure-app-identities)).
    - Ref: https://www.microsoft.com/en-us/security/blog/2026/11/05/threat-actors-use-agentic-ai-tooling-to-find-and-abuse-exposed-secrets/
- **Patching doesn't remove an attacker who already has access.**Stolen ASP.NET machine keys can keep access working after patching, and rotating keys alone doesn't remove an attacker. Rotate machine keys once patched (see Response).
    - Note: Microsoft Defender Antivirus and Defender for Endpoint detect, and in supported configurations block, several of the post-exploitation behaviors seen in these attacks. Learn more: [Critical ASP.NET and IIS vulnerabilities: Exploitation, mitigation, and Microsoft guidance](https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/)

## Quick wins (day 1)

Each action takes less than a day and needs no new license unless noted. Start with the logging action, because logs aren't retroactive. The rest of the page is reference material.

- **[04.02] Find what you expose.** Using Azure Resource Graph, list public IP addresses, management ports open to the internet, and web application firewall (WAF) policies that aren't in Prevention mode. Give each result an owner. Learn more: [Run your first Resource Graph query in the Azure portal](/en-us/azure/governance/resource-graph/first-query-portal)
- **[04.03] Close RDP, SSH, and WinRM to the internet.** Use Azure Bastion, or just-in-time VM access (needs Defender for Servers Plan 2). Confirm that admins can connect through Bastion or just-in-time access before you remove the rules. Learn more: [Deploy Azure Bastion from the Azure portal](/en-us/azure/bastion/quickstart-host-portal); [Enable just-in-time VM access in Defender for Cloud](/en-us/azure/defender-for-cloud/enable-just-in-time-access)
- **[04.04] Switch WAF policies to Prevention with the vendor's current managed rule set.** On Azure Front Door, managed rule sets need the Premium tier. Turn on WAF logs first (see the logging quick win) and review what the policy would block. Add exclusions for false positives, then switch. Learn more: [Policy settings for Azure WAF on Azure Front Door](/en-us/azure/web-application-firewall/afds/waf-front-door-policy-settings); [Create WAF policies for Application Gateway](/en-us/azure/web-application-firewall/ag/create-waf-policy-ag)
- **[04.05] Turn off App Service FTP and basic authentication publishing (the SCM or advanced tools site, and FTP), and turn off remote debugging.** First check which deployment pipelines still use publishing credentials (see Lock down App Service). Learn more: [Disable basic authentication for App Service deployments](/en-us/azure/app-service/configure-basic-auth-disable)
- **[04.06] Patch known-exploited vulnerabilities on internet-facing systems first (start with CISA's Known Exploited Vulnerabilities catalog).** If you have Defender for Endpoint Plan 2 or Defender for Servers, filter devices on the internet-facing tag and find their exploitable vulnerabilities with advanced hunting (see [04.32]). Learn more: [Investigate internet-facing devices in Defender for Endpoint](/en-us/defender-endpoint/investigate-machines); [Advanced hunting in Microsoft Defender XDR](/en-us/defender-xdr/advanced-hunting-overview)
- **[04.07] If you can't patch today, block the known exploit requests at the WAF.** Use the vendor's published custom rules, or your own; they supplement patching, they don't replace it (see Patch fast). Learn more: [Custom rules for Azure WAF on Azure Front Door](/en-us/azure/web-application-firewall/afds/waf-front-door-custom-rules); [Custom rules for WAF v2 on Azure Application Gateway](/en-us/azure/web-application-firewall/ag/custom-waf-rules-overview)
- **[04.08] Turn on diagnostic logs for WAF, App Service and IIS, and send them to Log Analytics or your security information and event management (SIEM) system.** Logs aren't retroactive. Learn more: [Diagnostic settings in Azure Monitor](/en-us/azure/azure-monitor/data-collection/diagnostic-settings); [Collect IIS logs with Azure Monitor Agent](/en-us/azure/azure-monitor/vm/data-collection-iis)
- **[04.09] Find and close edge-device management interfaces (VPN, firewall, load balancer) that answer from the internet** (see Lock down edge devices).

## What a compromised web app gives away

These are the residual-risk assumptions behind the containment and response steps. Assume an attacker who can run code in the app gets all of the following.

- **The app's identity, and everything it can reach.**Code running in an App Service app can get tokens for the app's managed identity from the local endpoint (IDENTITY\_ENDPOINT). The X-IDENTITY-HEADER value that endpoint requires is there for the app to read. It helps against server-side request forgery (SSRF), not against code running in the app.
    - Access changes can take hours to apply: managed identity tokens are cached for around 24 hours and can't be refreshed early. Plan to rotate what the identity could read, not just remove its roles. Learn more: [Managed identities for App Service and Azure Functions](/en-us/azure/app-service/overview-managed-identity); [Managed identity best practice recommendations](/en-us/entra/identity/managed-identities-azure-resources/managed-identity-best-practice-recommendations)
- **Its configuration and secrets.** Connection strings, API keys and app settings, including values resolved from Key Vault references, are available to code running in the app. Key Vault references keep secrets out of source code and deployment files, not out of an attacker's reach once they're on the host. Learn more: [Use Key Vault references as App Service app settings](/en-us/azure/app-service/app-service-key-vault-references)
- **Its signing and encryption keys.**On ASP.NET, the machine key lets an attacker forge data the app trusts, and a stolen key keeps working after the vulnerability is patched.
    - Ref: https://www.microsoft.com/en-us/security/blog/2025/02/06/code-injection-attacks-using-publicly-disclosed-asp-net-machine-keys/
- **Its network position.** Whatever the host can reach, the attacker can reach: internal systems, management interfaces, and the internet for downloading tools and sending data out.

## Process outline

- **Turn on logging first** (see Detection). Logs aren't retroactive.
- **Find what you expose:** public IP addresses, DNS names, apps, APIs, management interfaces, edge devices, and products that embed a web server such as Exchange Server and SharePoint Server, each with an owner.
- **Rank it:** what's running and which version, what's vulnerable or known to be exploited, and what's critical. How you do this depends on your licenses (see Understand your exposure).
- **Close what doesn't need to be public:** management ports, storage and Key Vault endpoints, deployment endpoints, and old sites and their DNS records.
- **Put a WAF in front of the rest,** in Prevention mode, and make sure it can't be bypassed.
- **Patch fast,** and have a pre-approved way to block requests or take an element offline when you can't.
- **Contain:** least-privilege identities, segmentation, restricted outbound traffic and no secrets on the host.
- **Detect and rehearse:** alert on exploitation and persistence, and pre-approve containment.

## Understand your exposure

You need two views, and each misses things the other finds:

- **[04.10] From outside:** what the internet can actually see, including assets missing from your inventory.
- **[04.11] From inside:** what your cloud and hosts say is exposed, with owners and versions.

### What counts as exposed

- **[04.12] Public IP addresses** and what answers on them: load balancers, virtual machines, firewalls, and VPN and remote access gateways.
- **[04.13] DNS names** you own, including names that still point at resources you've deleted (dangling DNS). Someone else can claim those and serve content under your domain.
- **[04.14] Websites and APIs**, and their admin and deployment endpoints: App Service advanced tools (Kudu) and FTP endpoints, admin portals and API documentation pages.
- **[04.15] Products that embed a web server**, such as Exchange Server, SharePoint Server and other products built on IIS and ASP.NET.
- **[04.16] Platform services** with public network access: storage accounts, key vaults, SQL servers and Foundry Tools. They aren't websites, but they're reachable from the internet.
- **[04.17] Container platforms:** Kubernetes API servers (Azure Kubernetes Service (AKS) gives the API server a public IP address by default), ingress controllers and Services of type LoadBalancer.
- **[04.18] Management ports** open to the internet: RDP, SSH and WinRM.

### Triage

- **[04.19] Critical: fix today.**
    - **[04.19.1]** A vulnerability known to be exploited, on anything reachable from the internet.
    - **[04.19.2]** Management ports or edge-device admin interfaces open to the internet.
    - **[04.19.3]** An out-of-support operating system or framework reachable from the internet, for example IIS on Windows Server 2012 or 2012 R2. Learn more: [Microsoft Lifecycle: products ending support in 2026](/en-us/lifecycle/end-of-support/end-of-support-2026)
    - **[04.19.4]** Storage accounts or key vaults holding secrets or sensitive data with public network access.
- **[04.20] High: fix this cycle.**
    - **[04.20.1]** A public site or API with no WAF, a WAF in Detection mode, or an origin that can be reached directly.
    - **[04.20.2]** App Service FTP or basic authentication publishing credentials enabled, or remote debugging on.
    - **[04.20.3]** An internet-facing app whose identity holds broad Azure or Microsoft Graph permissions.
    - **[04.20.4]** No web, WAF or endpoint logging.
- **[04.21] Everything else:** review in the normal cycle.
- **[04.22]** For every critical and high item: name an owner, put a WAF in Prevention mode in front where it applies, and set up alerting.

### What you can see, by license

Coverage as checked on Microsoft Learn (December 2026). CSPM is cloud security posture management, EASM is Microsoft Defender External Attack Surface Management, and Exposure Management is Microsoft Security Exposure Management. Learn more: [Protect your resources with Defender CSPM](/en-us/azure/defender-for-cloud/tutorial-enable-cspm-plan); [What is Microsoft Security Exposure Management?](/en-us/security-exposure-management/microsoft-security-exposure-management); [Use and manage discovery in Defender EASM](/en-us/azure/external-attack-surface-management/using-and-managing-discovery)

| To find… | No extra license | Defender for Cloud | Defender XDR and Defender EASM |
| --- | --- | --- | --- |
| Public IPs, open ports, and network rules in Azure | Resource Graph queries | Free: management port and network security group recommendations. Defender CSPM: Internet exposure analysis (actual reachability) | Exposure Management: internet-exposed resources |
| Assets missing from your inventory | Review DNS zones and public IP ranges; run the dangling DNS script | Defender CSPM includes an EASM integration | Defender EASM discovery from seeds; Exposure Management's external attack surface initiative |
| Vulnerable software on internet-facing hosts | Vendor advisories and your patch reports | Defender for Servers vulnerability assessment; agentless scanning (Defender CSPM or Servers Plan 2) | Defender for Endpoint's internet-facing tag plus vulnerability data; EASM's CISA known exploits dashboard |
| Web app and platform service settings | Resource Graph; Azure Policy in audit mode | Free recommendations for HTTPS, TLS, FTP, remote debugging and public network access | Not covered |
| Paths from the internet to critical assets | Not covered | Defender CSPM: attack path analysis and cloud security explorer | Exposure Management: attack paths and choke points |

### No extra license (any Azure subscription)

You can see most of your Azure exposure, but you collect it yourself and it's only point-in-time.

- **[04.23] Inventory Azure exposure with Resource Graph**: public IP addresses and what they're attached to, network security group rules that allow inbound traffic from the internet, App Service settings, platform services with public network access, and WAF policies that aren't in Prevention mode. Learn more: [Run your first Resource Graph query in the Azure portal](/en-us/azure/governance/resource-graph/first-query-portal)
    - **[04.23.1] Check:** every result has an owner and a reason to be public.
- **[04.24] Keep finding it with Azure Policy.** Assign the built-in policies in audit mode at management group scope, then move to deny once existing resources are remediated or exempted. Deny also blocks updates to existing non-compliant resources. Learn more: [Create a policy assignment in the Azure portal](/en-us/azure/governance/policy/assign-policy-portal)
    - **[04.24.1]** Exposure: "Network interfaces should not have public IPs"; "App Service apps should disable public network access"; "Function apps should disable public network access"; "Storage accounts should disable public network access"; "Azure Key Vault should disable public network access". "Network interfaces should not have public IPs" only has a Deny effect, so it can't be assigned in audit mode: assign it last, after you have recorded exceptions, and use Resource Graph to audit public IPs until then.
    - **[04.24.2]** WAF: "Web Application Firewall (WAF) should be enabled for Application Gateway"; "Azure Web Application Firewall should be enabled for Azure Front Door entry-points"; "Web Application Firewall (WAF) should use the specified mode for Application Gateway" (and for Azure Front Door Service).
    - **[04.24.3]** App Service: "App Service apps should only be accessible over HTTPS"; "App Service apps should use the latest TLS version"; "App Service apps should require FTPS only"; "App Service apps should have local authentication methods disabled for FTP deployments" (and for SCM site deployments); "App Service apps should have remote debugging turned off".
    - **[04.24.4] Check:** Policy &gt; Compliance shows these assignments and their non-compliant resources. Learn more: [Azure Policy built-in definitions for App Service](/en-us/azure/app-service/policy-reference)
- **[04.25] Find dangling DNS.** Run Microsoft's Get-DanglingDnsRecords script (GitHub) against your DNS zones. For DNS zones hosted outside Azure, export the CNAME records and pass them to the script in an input file. Learn more: [Prevent dangling DNS entries and avoid subdomain takeover](/en-us/azure/security/fundamentals/subdomain-takeover)
- **[04.26] Look from outside too.** Resource Graph only sees Azure. List your registered domains, external DNS providers, other clouds and on-premises public ranges, and have whoever runs the perimeter review what answers on them.
- **Limits:** Azure only, point-in-time, no vulnerability data and no view of what's actually reachable. Re-run monthly.

### With Microsoft Defender for Cloud

- **[04.27] The free tier (Foundational CSPM) already flags some of the basics.**Look for these recommendations:
    - **[04.27.1]** "Management ports should be closed on your virtual machines"; "Internet-facing virtual machines should be protected with network security groups"; "All network ports should be restricted on network security groups associated to your virtual machine".
    - **[04.27.2]** "Web Application should only be accessible over HTTPS"; "TLS should be updated to the latest version for web apps"; "FTPS should be required in web apps"; "Remote debugging should be turned off for Web Applications". Each has a Function App equivalent.
    - **[04.27.3]** "Storage account public access should be disallowed"; "Azure Key Vault should have firewall enabled or public network access disabled"; "Public network access on Azure SQL Database should be disabled"; "Azure AI Services resources should restrict network access".
    - **[04.27.4]** "Web Application Firewall (WAF) should be enabled for Application Gateway", and the equivalent for Azure Front Door. Learn more: [Defender for Cloud networking recommendations reference](/en-us/azure/defender-for-cloud/recommendations-reference-networking)
- **[04.28] Defender CSPM (paid) shows what's actually reachable.** Internet exposure analysis combines public IPs and load balancers with routing and firewall rules to mark resources as internet-facing. The plan also adds attack path analysis, cloud security explorer, agentless vulnerability scanning for VMs, and an external attack surface (EASM) integration that needs no separate EASM license. Learn more: [Protect your resources with Defender CSPM](/en-us/azure/defender-for-cloud/tutorial-enable-cspm-plan); [External attack surface management in Defender for Cloud](/en-us/azure/defender-for-cloud/concept-easm)
    - **[04.28.1] Check:** Defender for Cloud &gt; Environment settings &gt; subscription &gt; Defender plans shows Defender CSPM on. Learn more: [Internet exposure analysis in Defender for Cloud](/en-us/azure/defender-for-cloud/internet-exposure-analysis)
- **[04.29] Defender for Servers covers the hosts.** Both plans include Defender for Endpoint and vulnerability assessment. Plan 2 adds agentless scanning, just-in-time VM access and file integrity monitoring. Learn more: [Protect your servers with Defender for Servers](/en-us/azure/defender-for-cloud/tutorial-enable-servers-plan)
- **[04.30] Turn on threat detection for the platforms you expose:** Defender for App Service (web shells, scanners and other attacks on apps), Defender for APIs (APIs published through API Management), Defender for Resource Manager (suspicious management operations), and Defender for Storage and Defender for Key Vault (unusual access to data and secrets). Learn more: [Protect your applications with Defender for App Service](/en-us/azure/defender-for-cloud/tutorial-enable-app-service-plan); [Protect your APIs with Defender for APIs](/en-us/azure/defender-for-cloud/defender-for-apis-deploy); [Protect your resources with Defender for Resource Manager](/en-us/azure/defender-for-cloud/tutorial-enable-resource-manager-plan); [Deploy Microsoft Defender for Storage](/en-us/azure/defender-for-cloud/tutorial-enable-storage-plan); [Protect your key vaults with Defender for Key Vault](/en-us/azure/defender-for-cloud/tutorial-enable-key-vault-plan)

### With Microsoft Defender for Endpoint and Exposure Management

- **[04.31] Defender for Endpoint marks internet-facing devices.**It uses external scans and each device's own inbound connections, and tags the device internet-facing in the device inventory. The same tag filters the Defender Vulnerability Management weaknesses and recommendations pages.
    - **[04.31.1] Check:** Defender portal &gt; Assets &gt; Devices, filtered on the internet-facing tag, matches your own list of internet-facing servers.
    - Limits: Windows devices only, and the tag drops off after 48 hours without new events. Learn more: [Investigate internet-facing devices in Defender for Endpoint](/en-us/defender-endpoint/investigate-machines)
- **[04.32] Combine it with vulnerability data to rank patching.** In advanced hunting, DeviceInfo has IsInternetFacing; DeviceTvmSoftwareVulnerabilities (CveTags includes ZeroDay) and DeviceTvmSoftwareVulnerabilitiesKB (IsExploitAvailable, CvssScore) show what's exploitable. Vulnerability data comes with Defender for Endpoint Plan 2, Defender for Servers, or Defender Vulnerability Management. There's no CISA Known Exploited Vulnerabilities (KEV) column, so check the catalog yourself. Learn more: [Advanced hunting in Microsoft Defender XDR](/en-us/defender-xdr/advanced-hunting-overview); [DeviceTvmSoftwareVulnerabilities table reference](/en-us/defender-xdr/advanced-hunting-devicetvmsoftwarevulnerabilities-table)
- **[04.33] Exposure Management combines these views.** Its overview lists internet-exposed resources (cloud assets, devices, and shadow resources); you can mark critical assets and work through attack paths and choke points. Check which licenses include it in the Exposure Management prerequisites article (linked below). Learn more: [What is Microsoft Security Exposure Management?](/en-us/security-exposure-management/microsoft-security-exposure-management); [Prerequisites and support in Microsoft Security Exposure Management](/en-us/security-exposure-management/prerequisites); [Work with attack paths in Microsoft Security Exposure Management](/en-us/security-exposure-management/work-attack-paths-overview)
    - **[04.33.1] Check:** Exposure Management &gt; Exposure insights &gt; Initiatives shows the External Attack Surface Protection and Critical Asset Protection initiatives. Use their scores as your before/after measure. Learn more: [Review security initiatives in Microsoft Security Exposure Management](/en-us/security-exposure-management/initiatives)
    - **[04.33.2]** Hunting: ExposureGraphNodes, using NodeProperties.rawData.IsInternetFacing for devices and exposedToInternet for virtual machines. The table is still documented as preview. Learn more: [Query the enterprise exposure graph](/en-us/security-exposure-management/query-enterprise-exposure-graph)

### With Microsoft Defender EASM

- **[04.34] Microsoft Defender External Attack Surface Management (Defender EASM) discovers internet-facing assets that are missing from your inventory.** It starts from seeds (organization names, domains, IP blocks, hosts, email contacts, autonomous system numbers (ASNs), and Whois organizations) and follows connections outward. Approved assets are rescanned daily. Dashboards include Attack surface summary, Security posture, Open Worldwide Application Security Project (OWASP) Top 10, Common Weakness Enumeration (CWE) top 25 software weaknesses, and CISA known exploits. Learn more: [Use and manage discovery in Defender EASM](/en-us/azure/external-attack-surface-management/using-and-managing-discovery)
    - **[04.34.1] Check:** create a Defender EASM resource first. Then go to EASM &gt; Getting Started &gt; Build my Attack Surface, review Candidate assets, approve the ones you own and give each an owner. Learn more: [Create a Defender EASM Azure resource](/en-us/azure/external-attack-surface-management/deploying-the-defender-easm-azure-resource)
    - Billing: Defender EASM is billed per billable asset (approved host:IP pairs, domains, and IP addresses). Check the billable assets article and current Defender EASM pricing for trial terms and prices. Data Connections send asset data and insights to Log Analytics or Azure Data Explorer. Learn more: [Understand billable assets in Defender EASM](/en-us/azure/external-attack-surface-management/understanding-billable-assets); [Use data connections in Defender EASM](/en-us/azure/external-attack-surface-management/data-connections)
    - **[04.34.2]** If you have Defender CSPM, use its EASM integration first. Exposure Management's External Attack Surface Protection initiative also works from a pre-built footprint without an EASM resource, but without asset-level detail. Learn more: [External attack surface management in Defender for Cloud](/en-us/azure/defender-for-cloud/concept-easm)

## Protection

### Do first

- **[04.35] Patch every known-exploited vulnerability on internet-facing systems now. Start with anything listed in CISA's Known Exploited Vulnerabilities catalog, or tagged ZeroDay or exploit available in Defender Vulnerability Management. For current campaigns, including Exchange Server, check the MSRC Security Update Guide.** Learn more: [Vulnerabilities in my organization (Defender Vulnerability Management)](/en-us/defender-vulnerability-management/tvm-weaknesses)

### Know what you expose

- **[04.36] Keep a current inventory of everything internet-facing, each with an owner.**
    - **[04.36.1] Check:** a current inventory of public IPs, public DNS records, and web apps and APIs with public endpoints, each with an owner.
    - **[04.36.2] Check:** the inventory records what each one runs (product, framework, and version), so you can tell within an hour whether a new advisory affects you. For example, an advisory can affect ASP.NET on .NET Framework but not ASP.NET Core.
    - **[04.36.3]** Microsoft Security Exposure Management and Defender EASM can help discover what you missed (see Understand your exposure).
- **[04.37] Remove what doesn't need to be public.**
    - **[04.37.1]** Decommission old sites, and delete their DNS records at the same time so nobody else can claim the names.
    - **[04.37.2]** For storage accounts, key vaults, SQL servers, and Foundry Tools resources that only your apps use, set up private endpoints (or allowed networks) first, check that the apps still connect, and then turn off public network access. Learn more: [Set the default public network access rule for Azure Storage](/en-us/azure/storage/common/storage-network-security-set-default-access); [Configure network security for Azure Key Vault](/en-us/azure/key-vault/general/network-security)
    - **[04.37.3] Check:** the Azure Policy public network access assignments show no unexpected non-compliant resources.
    - **[04.37.4]** Internal apps that are published only for remote users: use Microsoft Entra application proxy or Microsoft Entra Private Access, with Conditional Access, instead of a public IP address (see Lock down edge devices). This requirement doesn't apply to Exchange Outlook on the web or the Exchange admin center when Extended Protection is on. Learn more: [Add an on-premises app for remote access through Microsoft Entra application proxy](/en-us/entra/identity/app-proxy/application-proxy-add-on-premises-application); [Learn about Microsoft Entra Private Access](/en-us/entra/global-secure-access/concept-private-access)
- **[04.38] Claim your custom domains in App Service.** Add the asuid TXT record with the app's domain verification ID for every custom domain, so no other subscription can bind it if the app is deleted. Use Azure DNS alias records where they apply, so the record goes when the resource goes. Learn more: [Set up an existing custom domain in Azure App Service](/en-us/azure/app-service/app-service-web-tutorial-custom-domain); [Azure DNS alias records overview](/en-us/azure/dns/dns-alias); [Prevent dangling DNS entries and avoid subdomain takeover](/en-us/azure/security/fundamentals/subdomain-takeover)

### Patch fast

- **[04.39] Patch internet-facing infrastructure quickly.**Plan for exploitation within hours of a vulnerability becoming public.
    - **[04.39.1] Check:** known-exploited vulnerabilities on internet-facing systems are patched, or mitigated, the same day. For other critical internet-facing vulnerabilities, a defined patch target is set, owned by your organization's risk owner, and measured in hours or days rather than the monthly cycle.
    - **[04.39.2] Check:** someone is subscribed to vendor security advisories for each exposed product.
    - **[04.39.3] Check:** no internet-facing system runs an out-of-support OS, framework, or product version. If something can't be fixed, take it off the internet.
    - **[04.39.4]** Prioritize anything that's internet-facing and known to be exploited: listed in CISA's Known Exploited Vulnerabilities catalog, or tagged ZeroDay or with an exploit available in Defender Vulnerability Management.
    - **[04.39.5]** Then check for compromise and rotate secrets on anything that was exposed and unpatched during the exploitation window (see Response).
    - Ref: CISA Known Exploited Vulnerabilities catalog (cisa.gov/known-exploited-vulnerabilities-catalog)
    - **[04.39.6]** Patched means installed and restarted. Check the installed version, not just that the update was offered: some fixes, such as .NET Framework updates, ship separately from the Windows cumulative update.
- **[04.40] Have a plan for when you can't patch quickly:** a WAF custom rule (the vendor's published custom rules, or your own), taking the affected element offline, restricting access to known addresses, or isolating the host. These actions supplement patching; they don't replace it. Get these actions pre-approved (see Response). Learn more: [Custom rules for Azure WAF on Azure Front Door](/en-us/azure/web-application-firewall/afds/waf-front-door-custom-rules); [Custom rules for WAF v2 on Azure Application Gateway](/en-us/azure/web-application-firewall/ag/custom-waf-rules-overview)
- **[04.41] Know who patches what.** Microsoft patches the App Service platform, but not your code, its libraries, or custom containers. Vendors patch appliances and SaaS front ends; track their advisories.

### Put a WAF in front, and keep it in Prevention mode

- **[04.42] Put request filtering in front of every public website and API** (a WAF, such as Azure Front Door or Application Gateway WAF), so you can block requests. Learn more: [Policy settings for Azure WAF on Azure Front Door](/en-us/azure/web-application-firewall/afds/waf-front-door-policy-settings); [Create WAF policies for Application Gateway](/en-us/azure/web-application-firewall/ag/create-waf-policy-ag)
    - **[04.42.1] Check:** WAF policy mode is set to Prevention (not Detection), with the vendor's current managed rule set enabled.
    - **[04.42.2]** On Azure Front Door, managed rule sets need the Premium tier; Standard supports custom rules only. Learn more: [Comparison of Azure Front Door tiers and Azure CDN](/en-us/azure/frontdoor/front-door-cdn-comparison)
    - **[04.42.3] Check:** Resource Graph lists no WAF policy outside Prevention mode, and Azure Policy reports no front end without a WAF.
- **[04.43] Make sure the WAF can't be bypassed.**The origin only accepts traffic from the WAF (access restrictions, private endpoints, or IP and header checks).
    - **[04.43.1]** App Service behind Front Door: an access restriction for the AzureFrontDoor.Backend service tag with an X-Azure-FDID header filter set to your Front Door's ID. Both must match; the service tag alone lets in traffic from any Front Door profile.
    - **[04.43.2]** Apply the same rules to the advanced tools (SCM) site, or select Use main site rules.
    - **[04.43.3]** App Service behind Application Gateway: a service endpoint on the gateway subnet with an access restriction allowing only that subnet, or a private endpoint. Learn more: [Application Gateway integration with App Service](/en-us/azure/app-service/overview-app-gateway-integration)
    - **[04.43.4]** Front Door Premium can reach origins over Private Link (App Service, storage, internal load balancers, API Management, Application Gateway, and Container Apps). Then turn off public access on the origin. Learn more: [Connect Azure Front Door Premium to an App Service origin with Private Link](/en-us/azure/frontdoor/standard-premium/how-to-enable-private-link-web-app)
    - **[04.43.5]** Virtual machines: network security groups allow web traffic only from the WAF.
    - **[04.43.6] Check:** a request straight to the origin (its azurewebsites.net name or public IP address) is refused. Learn more: [Set up Azure App Service access restrictions](/en-us/azure/app-service/app-service-ip-restrictions)
- **[04.44] Be able to add a custom block rule quickly**, and rehearse it. Blocking a site element, or a whole site, might be better than a successful compromise. Learn more: [Custom rules for Azure WAF on Azure Front Door](/en-us/azure/web-application-firewall/afds/waf-front-door-custom-rules); [Custom rules for WAF v2 on Azure Application Gateway](/en-us/azure/web-application-firewall/ag/custom-waf-rules-overview)
    - **[04.44.1]** Know who can change the WAF policy, how long a change takes to apply, and how to scope a rule to one host or path.
    - **[04.44.2]** When rules break the site, fix the break tactically: tune the specific rule or exclusion rather than switching the whole policy back to Detection. Learn more: [WAF exclusion lists in Azure Front Door](/en-us/azure/web-application-firewall/afds/waf-front-door-exclusion)
- **[04.45] Use rate limits and bot protection, not just IP blocks.** Agentic tools change addresses and user agents, so IP blocks only help briefly. Rate-limit custom rules (Front Door, and Application Gateway WAF v2 with Core Rule Set (CRS) 3.2 or later) slow down machine-speed probing. Bot protection needs Front Door Premium, or the Bot Manager rule set on Application Gateway. Learn more: [Configure a WAF rate-limit rule for Azure Front Door](/en-us/azure/web-application-firewall/afds/waf-front-door-rate-limit-configure); [Create rate limiting custom rules for Application Gateway WAF v2](/en-us/azure/web-application-firewall/ag/rate-limiting-configure); [Configure bot protection for Azure WAF on Front Door](/en-us/azure/web-application-firewall/afds/waf-front-door-policy-configure-bot-protection); [Configure bot protection for WAF on Application Gateway](/en-us/azure/web-application-firewall/ag/bot-protection)

### Lock down App Service

- **[04.46]**Turn off the ways an attacker could deploy to or browse your app. Microsoft has seen ARTEX use the advanced tools (Kudu) endpoint.
    - **[04.46.1]** Set SCM Basic Auth Publishing Credentials and FTP Basic Auth Publishing Credentials to Off (Configuration &gt; General settings). Before you switch them off, check which pipelines still use publishing credentials (AppServiceAuditLogs) and move them to Microsoft Entra ID-based deployment. Learn more: [Disable basic authentication for App Service deployments](/en-us/azure/app-service/configure-basic-auth-disable)
    - **[04.46.2]** Set FTP state to Disabled (or FTPS only if FTP is really needed). Learn more: [Deploy content to App Service using FTP/S (FTP state settings)](/en-us/azure/app-service/deploy-ftp)
    - **[04.46.3]** Turn remote debugging off. Learn more: [Configure an App Service app (general settings)](/en-us/azure/app-service/configure-common)
    - **[04.46.4] Check:** the policies for local authentication on FTP and SCM site deployments, FTPS only and remote debugging (see No extra license) report the app as compliant.
    - **[04.46.5]** Sign-ins with publishing credentials are logged in AppServiceAuditLogs. Learn more: [Enable diagnostic logs for App Service](/en-us/azure/app-service/troubleshoot-diagnostic-logs)
- **[04.47]**HTTPS only, with TLS 1.2 or later.
    - **[04.47.1] Check:** HTTPS Only = On and Minimum Inbound TLS Version = 1.2 or higher (1.2 is the default for new apps; 1.3 is available). The advanced tools site has its own setting. Learn more: [Configure an App Service app (general settings)](/en-us/azure/app-service/configure-common); [TLS/SSL in Azure App Service](/en-us/azure/app-service/overview-tls)
- **[04.48]** Keep secrets out of app settings and code. Use Key Vault references (@Microsoft.KeyVault(SecretUri=…)), with the app's managed identity holding Key Vault Secrets User on that vault only (for vaults that use Azure RBAC; for vaults that use access policies, Get permission on secrets). See [Secure identity stores and systems](ai-enabled-attacks-secure-identity-stores-and-systems). Learn more: [Use Key Vault references as App Service app settings](/en-us/azure/app-service/app-service-key-vault-references)
- **[04.49]** Give the app's managed identity only what the app needs. An attacker who exploits the app gets everything that identity can access. See [Secure app identities](ai-enabled-attacks-secure-app-identities).
- **[04.50]** Use private endpoints for apps that don't need to be public, and turn off public network access. Private endpoints need the Basic tier or higher. Learn more: [Use private endpoints for App Service apps](/en-us/azure/app-service/overview-private-endpoint)

### Lock down virtual machines and IIS

- **[04.51]** No management ports open to the internet. Use Azure Bastion (Microsoft recommends the Premium SKU for production; it adds session recording and private-only deployment) or just-in-time VM access, which needs Defender for Servers Plan 2. Learn more: [Deploy Azure Bastion from the Azure portal](/en-us/azure/bastion/quickstart-host-portal); [Enable just-in-time VM access in Defender for Cloud](/en-us/azure/defender-for-cloud/enable-just-in-time-access); [Azure Bastion SKU comparison](/en-us/azure/bastion/bastion-sku-comparison)
    - **[04.51.1] Check:** these Defender for Cloud recommendations have no unhealthy resources: "Management ports should be closed on your virtual machines" and "Management ports of virtual machines should be protected with just-in-time network access control". Learn more: [Defender for Cloud networking recommendations reference](/en-us/azure/defender-for-cloud/recommendations-reference-networking)
- **[04.52]** Run IIS application pools with least privilege. Use the default ApplicationPoolIdentity, not LocalSystem or a domain account, and grant file access to IIS AppPool\&lt;pool name&gt; only where it's needed. Learn more: [IIS application pool identities](/en-us/iis/manage/configuring-security/application-pool-identities)
- **[04.53]** Keep IIS request filtering at safe settings: deny the .. URL sequence, leave allowDoubleEscaping off, block requests for web.config (with a file-extension or hidden-segment rule) and deny TRACE. This reduces risk generally; it isn't a fix for any specific vulnerability. Test changes on a non-production site first. Learn more: [IIS request filtering configuration](/en-us/iis/configuration/system.webServer/security/requestFiltering/)

### Lock down Exchange Server and SharePoint Server

These products run on IIS and ASP.NET, so everything in Lock down virtual machines and IIS applies to them too. They also have their own protections; check that these protections are on. Treat these servers as high-value assets (see [Secure identity stores and systems](ai-enabled-attacks-secure-identity-stores-and-systems)), and administer them with dedicated admin accounts (see [Secure high-privilege accounts](ai-enabled-attacks-secure-high-privilege-accounts)).

- **[04.54] Exchange Server: run a supported version only.** Exchange Server 2016 and 2019 reached end of support on 14 October 2025; Exchange Server Subscription Edition (SE) is the supported on-premises version. Install the latest cumulative update and security update. Learn more: [Exchange Server 2019 and 2016 end of support roadmap](/en-us/troubleshoot/exchange/administration/exchange-2019-2016-end-of-support)
- **[04.55] Keep the Exchange Emergency Mitigation (EM) service on.** It checks Microsoft's service hourly and automatically applies interim mitigations for actively exploited threats to the Exchange versions each mitigation covers. It needs outbound HTTPS to officeclient.microsoft.com (exclude that from TLS inspection) and to the certificate revocation endpoints. It doesn't replace security updates. Learn more: [Exchange Emergency Mitigation service](/en-us/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-emergency-mitigation-service)
    - **[04.55.1] Check:** Get-OrganizationConfig | Format-List MitigationsEnabled and Get-ExchangeServer | Format-List Name,\*Mitigations\* both show MitigationsEnabled True, and Test-MitigationServiceConnectivity.ps1 (in V15\Scripts, run on a Mailbox server) returns Success.
- **[04.56] Keep Antimalware Scan Interface (AMSI) integration on**, with an AMSI-capable antimalware product such as Microsoft Defender Antivirus. It scans HTTP requests and blocks malicious ones before Exchange handles them. It's on by default and needs Windows Server 2016 or later. Learn more: [AMSI integration with Exchange Server](/en-us/exchange/antispam-and-antimalware/amsi-integration-with-exchange); [Configure Microsoft Defender Antivirus on Windows Server](/en-us/defender-endpoint/microsoft-defender-antivirus-windows-server-configure)
    - **[04.56.1] Check:** Get-SettingOverride shows no override that disables HttpRequestFiltering.
- **[04.57] Turn on Extended Protection.** It's on by default from Exchange Server 2019 Cumulative Update 14 (CU14); on older builds, use the ExchangeExtendedProtectionManagement.ps1 script. Extended Protection doesn't work with SSL offloading: a load balancer or WAF in front of Exchange must use SSL bridging with the same certificate as Exchange. Before you turn it on, make TLS settings the same on every Exchange server, exclude the front-end Exchange Web Services (EWS) virtual directory on servers published through the Hybrid Agent, and test third-party products. Learn more: [Configure Windows Extended Protection in Exchange Server](/en-us/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-extended-protection)
    - **[04.57.1] Check:** run the Exchange Server Health Checker script, which checks Extended Protection prerequisites, before and after you turn it on, and fix what it reports.
- **[04.58] Don't publish more than you need.** By default, Outlook on the web also exposes the Exchange admin center (/ecp) to the internet. Block admin center access from outside your admin networks with Client Access Rules, and publish Outlook on the web only where users need it. Before you add other rules, create a priority 1 rule that always allows remote PowerShell from your admin networks, so admins aren't locked out; the first rule can take up to 24 hours to apply. Learn more: [Procedures for Client Access Rules in Exchange Server](/en-us/exchange/clients/client-access-rules/procedures-for-client-access-rules); [Turn off access to the Exchange admin center](/en-us/exchange/architecture/client-access/disable-exchange-admin-center-access)
- **[04.59] Turn on the attack surface reduction (ASR) rule Block Webshell creation for Servers** on Exchange servers that run Defender for Endpoint (it applies to Exchange servers on Windows Server 2016 or later only). Learn more: [Configure attack surface reduction rules](/en-us/defender-endpoint/attack-surface-reduction-rules-configure); [Attack surface reduction rules reference](/en-us/defender-endpoint/attack-surface-reduction-rules-reference)
- **[04.60] SharePoint Server: run a supported version only.** SharePoint Server 2016 and 2019 reached end of support in July 2026; SharePoint Server Subscription Edition is the supported on-premises version. Install the latest public update. Learn more: [SharePoint updates](/en-us/officeupdates/sharepoint-updates); [SharePoint Server 2016 lifecycle](/en-us/lifecycle/products/sharepoint-server-2016)
- **[04.61] Check AMSI integration is on.** It's on by default from the September 2023 updates and mandatory from the September 2025 public update, so an older build is the main reason it might be missing. Learn more: [Configure AMSI integration with SharePoint Server](/en-us/sharepoint/security-for-sharepoint-server/configure-amsi-integration)
    - **[04.61.1] Check:** the farm is on a current public update, and an AMSI-capable antimalware product (for example Microsoft Defender Antivirus) is running on every SharePoint server.
- **[04.62] Both: run Defender for Endpoint (endpoint detection and response (EDR) and Defender Antivirus) on every Exchange and SharePoint server, and make sure alerts reach a responder.** For current Exchange and SharePoint advisories, check the MSRC Security Update Guide and the Exchange Team blog. Learn more: [Onboard servers to Microsoft Defender for Endpoint](/en-us/defender-endpoint/onboard-server)

### Lock down APIs

- **[04.63] Put APIs behind a gateway** with authentication and rate limiting. Never expose admin or management endpoints anonymously. Learn more: [Mitigate OWASP API threats with API Management](/en-us/azure/api-management/mitigate-owasp-api-threats)
    - **[04.63.1]** API Management: validate tokens (validate-azure-ad-token for Microsoft Entra ID, validate-jwt for other issuers) and limit calls with rate-limit-by-key and quota-by-key (not available on the Consumption tier). Learn more: [API Management policy reference: validate-azure-ad-token](/en-us/azure/api-management/validate-azure-ad-token-policy); [API Management policy reference: validate-jwt](/en-us/azure/api-management/validate-jwt-policy); [API Management policy reference: rate-limit-by-key](/en-us/azure/api-management/rate-limit-by-key-policy); [API Management policy reference: quota-by-key](/en-us/azure/api-management/quota-by-key-policy)
    - **[04.63.2]** Make the backend accept only API Management: client certificates, a managed identity, or private networking. Learn more: [Secure API Management backends with client certificate authentication](/en-us/azure/api-management/api-management-howto-mutual-certificates)
    - **[04.63.3] Check:** nothing in your environment still relies on the API Management direct management API (it was retired on 15 March 2025). Learn more: [API Management direct management API retirement (March 2025)](/en-us/azure/api-management/breaking-changes/direct-management-api-retirement-march-2025)
    - **[04.63.4]** Turn on Defender for APIs for APIs published through API Management. Learn more: [Protect your APIs with Defender for APIs](/en-us/azure/defender-for-cloud/defender-for-apis-deploy)

### Lock down containers and Kubernetes

- **[04.64] Restrict the Kubernetes API server.** AKS gives each cluster's API server a public IP address by default. Use a private cluster, or limit access with API server authorized IP ranges (these need the Standard load balancer and can't be combined with a private cluster). Learn more: [API server authorized IP ranges in AKS](/en-us/azure/aks/api-server-authorized-ip-ranges); [Create a private AKS cluster](/en-us/azure/aks/private-clusters)
    - **[04.64.1] Check:** az aks show --resource-group &lt;resource group&gt; --name &lt;cluster name&gt; --query apiServerAccessProfile shows authorized IP ranges, or the cluster is private.
- **[04.65] Publish apps only through an ingress that sits behind the WAF.**A Service of type LoadBalancer with a public IP address goes around it.
    - **[04.65.1]** Defender for Containers raises alerts when a Kubernetes Service or dashboard is exposed to the internet.
- **[04.66] Turn on Defender for Containers.** It scans registry images, running containers and nodes for vulnerabilities without an agent, flags cluster misconfigurations, and detects threats at cluster, node and workload level. Alerts can be investigated in Defender XDR. Learn more: [Enable Defender for Containers](/en-us/azure/defender-for-cloud/defender-for-containers-enable-plan); [Defender for Containers overview](/en-us/azure/defender-for-cloud/defender-for-containers-introduction)
- **[04.67] Use Azure Policy for Kubernetes to block unsafe workloads, for example privileged containers.** Audit first, then enforce. Learn more: [Secure AKS clusters with Azure Policy](/en-us/azure/aks/use-azure-policy)
- **[04.68] Keep secrets out of images and plain Kubernetes secrets.** Use Microsoft Entra Workload ID so pods authenticate with a federated identity instead of stored credentials, keep secrets in Key Vault, and give each workload only the access it needs (see [Secure app identities](ai-enabled-attacks-secure-app-identities)). Learn more: [Microsoft Entra Workload ID on AKS](/en-us/azure/aks/workload-identity-overview)
- **[04.69] Keep nodes and Kubernetes patched:** use a node OS auto-upgrade channel (NodeImage or SecurityPatch, never None) together with cluster auto-upgrade, and stay on a supported Kubernetes version. Use a planned maintenance window. Learn more: [Auto-upgrade node OS images in AKS](/en-us/azure/aks/auto-upgrade-node-os-image); [Automatically upgrade an AKS cluster](/en-us/azure/aks/auto-upgrade-cluster)

### Lock down edge devices

- **[04.70] Treat VPN gateways, firewalls, load balancers and remote access appliances as internet-facing applications.** They're a frequent first way in.
- **[04.71] Keep an inventory of every edge device, with vendor, model, software version, support end date and owner.**Subscribe the owner to the vendor's security advisories.
    - **[04.71.1] Check:** if you have Defender for Endpoint or Defender Vulnerability Management, set up authenticated network scans. They discover switches, routers, firewalls and VPN gateways through read-only Simple Network Management Protocol (SNMP) and show their vulnerabilities in the device inventory. Learn more: [Network device discovery and vulnerability management](/en-us/defender-endpoint/network-devices)
- **[04.72] Never expose management interfaces to the internet.**Admin web consoles, SSH and SNMP answer only on a management network.
    - **[04.72.1] Check:** from outside your network, the management interface of each edge device doesn't answer. Use EASM or an external scan (see Understand your exposure).
- **[04.73] Patch edge devices outside the monthly cycle when a vulnerability is known to be exploited.** For known-exploited vulnerabilities, patch or apply the vendor's mitigation the same day, as for other internet-facing systems. If there's neither a patch nor a mitigation, restrict access or take the service offline.
- **[04.74] Patching might not evict an attacker.** For a known-exploited flaw, follow the vendor's guidance on checking for compromise before you declare the device clean.
- **[04.75] Send device logs to your SIEM.** In Microsoft Sentinel, use the Syslog via Azure Monitor Agent (AMA) or Common Event Format (CEF) via AMA connectors through a log forwarder. Learn more: [Ingest Syslog and CEF messages to Microsoft Sentinel with the Azure Monitor Agent](/en-us/azure/sentinel/connect-cef-syslog-ama); [Syslog and CEF via AMA connectors for Microsoft Sentinel](/en-us/azure/sentinel/cef-syslog-ama-overview)
- **[04.76] Require multifactor authentication (MFA) for VPN and remote access, phishing-resistant where possible.** Use Microsoft Entra ID as the identity provider if the vendor supports it. Device administrators use dedicated admin accounts (see [Secure high-privilege accounts](ai-enabled-attacks-secure-high-privilege-accounts)).
- **[04.77] Plan to publish fewer things.** Microsoft Entra application proxy publishes internal web apps with Microsoft Entra pre-authentication and Conditional Access, without inbound firewall ports. Microsoft Entra Private Access (Global Secure Access) can replace VPN access to internal resources. Both need licenses and planning, so treat them as a follow-on project, not a day-1 action. Learn more: [Add an on-premises app for remote access through Microsoft Entra application proxy](/en-us/entra/identity/app-proxy/application-proxy-add-on-premises-application); [Learn about Microsoft Entra Private Access](/en-us/entra/global-secure-access/concept-private-access)

### Contain

- **[04.78] Contain internet-facing resources as much as possible.**If you can't secure something, isolate it.
    - **[04.78.1] Check:** internet-facing workloads are segmented (their own network or subnet). Network rules deny inbound paths back into the internal environment, and outbound traffic is restricted to what the app needs. Learn more: [Azure network security groups overview](/en-us/azure/virtual-network/network-security-groups-overview)
    - **[04.78.2] Check:** internet-facing hosts aren't joined to the production domain and don't hold credentials for internal systems. Exception: Exchange Server and SharePoint Server need domain membership. Protect them as described in Lock down Exchange Server and SharePoint Server and [Secure identity stores and systems](ai-enabled-attacks-secure-identity-stores-and-systems).
    - **[04.78.3] Check:** the app runs with a least-privilege identity (a managed identity where possible), with no standing admin rights. See [Secure app identities](ai-enabled-attacks-secure-app-identities).
    - **[04.78.4]** Restricting outbound traffic matters as much as inbound: it stops an attacker on the host downloading tools or sending data out.
- **[04.79] Keep secrets out of what you publish.** Don't include keys, connection strings, or tokens in client-side code or public repositories. See [Secure identity stores and systems](ai-enabled-attacks-secure-identity-stores-and-systems).
    - **[04.79.1] Check:** secret scanning and push protection are on for your repositories (GitHub, or GitHub Advanced Security for Azure DevOps), and built JavaScript is checked for keys before release. Learn more: [Configure GitHub Advanced Security for Azure DevOps](/en-us/azure/devops/repos/security/configure-github-advanced-security-features)
- **[04.80] Isolate what you can't fix yet.** An out-of-support or unpatchable system that must stay up goes behind the WAF with a tight allow list, in its own segment, with a retirement date.
- **[04.81] Plan distributed denial-of-service (DDoS) protection for critical endpoints.** Every public IP in Azure gets infrastructure protection by default. DDoS IP Protection and DDoS Network Protection add tuned mitigation. Network Protection also adds rapid response support and cost protection. Learn more: [Azure DDoS Protection tier comparison](/en-us/azure/ddos-protection/ddos-protection-sku-comparison)

## Detection

- **[04.82] Check that you're logging critical information and collecting it in a central location.**Logs aren't retroactive, so turn them on now.
    - **[04.82.1] Check:** web and app access logs, application error logs, and WAF logs are sent to Log Analytics, Sentinel, or another SIEM, and kept for at least 90 days. Learn more: [Diagnostic settings in Azure Monitor](/en-us/azure/azure-monitor/data-collection/diagnostic-settings)
    - **[04.82.2]** Application Gateway: access and firewall logs, in `AGWAccessLogs` and `AGWFirewallLogs` when the diagnostic setting uses resource-specific tables. `ClientIp` is the nearest client, so behind another proxy it shows the proxy's address. Learn more: [Application Gateway diagnostic logs](/en-us/azure/application-gateway/application-gateway-diagnostics)
    - **[04.82.3]** Azure Front Door: the `FrontDoorAccessLog` and `FrontDoorWebApplicationFirewallLog` categories, which land in the `AzureDiagnostics` table. Learn more: [Monitor Azure Front Door](/en-us/azure/frontdoor/monitor-front-door)
    - **[04.82.4]** App Service: `AppServiceHTTPLogs`, `AppServiceAuditLogs` (FTP and advanced tools sign-ins), `AppServiceAppLogs` and, where available for your OS and stack, `AppServiceConsoleLogs` and `AppServicePlatformLogs`. Nothing is collected until a diagnostic setting exists. Learn more: [Enable diagnostic logs for App Service](/en-us/azure/app-service/troubleshoot-diagnostic-logs)
    - **[04.82.5]** IIS on virtual machines: IIS logs collected by the Azure Monitor Agent through a data collection rule, into `W3CIISLog`. `W3CIISLog` doesn't include the `X-Forwarded-For` field: if the VM sits behind a WAF or proxy, also collect the IIS log as a custom text log, or rely on the WAF logs for the client address. Learn more: [Collect IIS logs with Azure Monitor Agent](/en-us/azure/azure-monitor/vm/data-collection-iis)
    - **[04.82.6]** The Azure Activity log, in the same workspace, for changes to public IPs, network rules, WAF policies, and app configuration. Learn more: [Activity log in Azure Monitor](/en-us/azure/azure-monitor/fundamentals/activity-log)
    - **[04.82.7] Check:** when the app sits behind a WAF or proxy, the original client IP (for example the `X-Forwarded-For` header) is captured in backend logs.
    - **[04.82.8]** Front Door sends the connecting address in `X-Azure-SocketIP` and the claimed client address in `X-Azure-ClientIP`, which can be spoofed. It also appends the connecting address to `X-Forwarded-For`. Log both. Application Gateway uses `X-Forwarded-For`. Without them, backend logs only show the WAF's address.
- **[04.83] Run EDR on every internet-facing host** you manage (for example Defender for Endpoint or Defender for Servers), and make sure its alerts reach someone. Learn more: [Onboard servers to Microsoft Defender for Endpoint](/en-us/defender-endpoint/onboard-server)
- **[04.84] Run antivirus on every internet-facing host you manage** (for example Microsoft Defender Antivirus), and keep its signatures and product version up to date. Learn more: [Configure Microsoft Defender Antivirus on Windows Server](/en-us/defender-endpoint/microsoft-defender-antivirus-windows-server-configure)
    - **[04.84.1] Check:** for EDR and antivirus, generate an authorized test alert and confirm it reaches the designated security responder. Learn more: [Run a detection test on a device onboarded to Defender for Endpoint](/en-us/defender-endpoint/run-detection-test)
- **[04.85] Turn on Defender for App Service for apps hosted on App Service (see With Microsoft Defender for Cloud).** Learn more: [Protect your applications with Defender for App Service](/en-us/azure/defender-for-cloud/tutorial-enable-app-service-plan)
- **[04.86] Alert on signs of compromise**, not just errors:
    - **[04.86.1]** the web server or app process starting shells or scripting engines; once you baseline legitimate use, make it a custom detection rule in Defender XDR. Learn more: [Create custom detection rules in Microsoft Defender XDR](/en-us/defender-xdr/custom-detection-rules)
    - **[04.86.2]** new executable or script files appearing in web content or upload folders, including several web shells with incrementing names (on App Service Premium plans on Windows, `AppServiceFileAuditLogs` records content changes)
    - **[04.86.3]** spikes in WAF blocks against a single app or path
    - **[04.86.4]** outbound connections from the web tier to unexpected destinations, including webhook services
    - **[04.86.5]** the app's identity being used from an address that isn't the app's (Key Vault and storage logs record the caller's IP address)
    - **[04.86.6]** Defender for Endpoint alerts such as Possible Web Server compromise activity, Possible IIS web shell, Suspicious IIS worker process behavior and Possible reverse shell, and Defender for App Service alerts
- **[04.87] Look for machine-speed probing in WAF and web logs:** one client requesting many different paths or parameters within minutes, retries of small variations, and command-line or scripting user agents, including ARTEX's defaults (`artex-enrich/` and `norma/`). Treat these as triage signals; operators change their user agents.
    - **[04.87.1]** Microsoft Sentinel's community Malformed user agent analytics rule (Azure-Sentinel GitHub repository) can flag these.
    - Ref: https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/
- **[04.88] Hunt for exploitation of current advisories.** When an advisory publishes log patterns or indicators, search WAF, reverse proxy, and web server logs (including IIS HTTPERR logs) for them, back to the start of the exploitation window. The MSRC customer guidance and Microsoft Security blog post for each advisory list what to look for.
- **[04.89] Watch for new exposure.**Alert on newly created public IPs or public endpoints, and on WAF policy changes (mode, rules, exclusions).
    - **[04.89.1]** Alert on these Azure Activity log operations: `Microsoft.Network/publicIPAddresses/write`, `Microsoft.Network/networkSecurityGroups/securityRules/write`, `Microsoft.Network/FrontDoorWebApplicationFirewallPolicies/write`, `Microsoft.Network/ApplicationGatewayWebApplicationFirewallPolicies/write`, and `Microsoft.Web/sites/config/write`. The list isn't exhaustive; add the operations your deployments use. Learn more: [Activity log in Azure Monitor](/en-us/azure/azure-monitor/fundamentals/activity-log)
    - **[04.89.2]** Defender CSPM and Exposure Management show newly internet-exposed resources; Defender EASM shows new Candidate assets.
- **[04.90] Turn on automatic attack disruption in Defender XDR.** Microsoft recommends it against ARTEX-style attacks: it contains affected devices during an attack. Its automatic device isolation is in preview and works only on end-user workstations onboarded to Defender for Endpoint, so it won't isolate your web servers; for servers, use the next item. Learn more: [Configure automatic attack disruption in Microsoft Defender XDR](/en-us/defender-xdr/configure-attack-disruption)
- **[04.91] Stop IIS from starting unusual processes.** No attack surface reduction rule covers it (Block Webshell creation for Servers applies to Exchange servers only). Use a Defender XDR custom detection rule based on [04.86.1], with automatic device isolation, or an App Control for Business policy. Start alert-only, and turn on automatic isolation only after baselining and with pre-approval from the service owner. Learn more: [Create custom detection rules in Microsoft Defender XDR](/en-us/defender-xdr/custom-detection-rules); [Deploying App Control for Business policies](/en-us/windows/security/application-security/application-control/app-control-for-business/deployment/appcontrol-deployment-guide)

## Response

- **[04.92] Pre-approve the containment actions**so nobody waits for sign-off during an incident:
    - **[04.92.1]** add a WAF block rule. Learn more: [Custom rules for Azure WAF on Azure Front Door](/en-us/azure/web-application-firewall/afds/waf-front-door-custom-rules); [Custom rules for WAF v2 on Azure Application Gateway](/en-us/azure/web-application-firewall/ag/custom-waf-rules-overview)
    - **[04.92.2]** take a site element (or the whole site) offline or into maintenance mode
    - **[04.92.3]** isolate a host. Learn more: [Take response actions on a device in Microsoft Defender for Endpoint](/en-us/defender-endpoint/respond-machine-alerts)
    - **[04.92.4]** stop an App Service app, or remove a public IP address or the network rule that exposes it
    - **[04.92.5]** remove the app identity's role assignments
- **[04.93] Preserve evidence before rebuilding.**Snapshot disks and export logs.
    - **[04.93.1]** Export WAF, web server, and platform logs for the whole window, and keep a copy of the deployed content and configuration. On hosts with Defender for Endpoint, collect an investigation package. Learn more: [Take response actions on a device in Microsoft Defender for Endpoint](/en-us/defender-endpoint/respond-machine-alerts)
- **[04.94] Assume exposed and unpatched means compromised.** For a known-exploited vulnerability, treat any internet-facing host that was unpatched during the exploitation window as compromised until checked. Check for compromise, and rotate machine keys and other secrets where exposure can't be ruled out.
- **[04.95] Rebuild from known-good source** rather than cleaning in place, and **rotate every credential the app or host could reach**: connection strings, keys, and app identities.
    - **[04.95.1]** Rotate ASP.NET machine keys after patching, then restart IIS. Rotation alone doesn't remove an attacker who already has access.
    - **[04.95.2]** Rotate the secrets the app's identity could read (Key Vault secrets, storage keys, and shared access signature (SAS) tokens, database and API credentials) rather than relying on removing its roles: managed identity tokens are cached for around 24 hours.
    - **[04.95.3]** This 24-hour cache is separate from the 60–90 minute default lifetime of app access tokens described in [Secure app identities](ai-enabled-attacks-secure-app-identities).
    - **[04.95.4]** Replace TLS certificates whose private keys were on the host.
- **[04.96] Check for persistence before declaring the incident closed:** new files in web content, new accounts, scheduled tasks, and added app credentials (see [Secure app identities](ai-enabled-attacks-secure-app-identities)).
    - **[04.96.1]** Also: new IIS modules or handlers, changed web.config files, new App Service deployment slots or deployment sources, and use of VM Run Command.
- **[04.97] Block known indicators, but don't rely on them.** Add attacker addresses from the incident and from current threat intelligence to a WAF block rule (and to the malicious named location in [Secure app identities](ai-enabled-attacks-secure-app-identities)); expect them to change.
- **[04.98] Look for the same attacker elsewhere:** other apps receiving the same requests or addresses in WAF logs, the same web shell names on other hosts, and the app's identity being used from other addresses.
- **[04.99] Start tracking reporting deadlines.** A compromised internet-facing system can be a reportable incident. Know your regulatory deadlines before you need them, and name one person who decides on notification and tracks them. Check regional reporting deadlines with your legal team.

## Measure progress

**[04.100]** Measure these metrics before you start and again after each cycle. Your organization sets the targets marked "agreed".

| Key performance indicator (KPI) | How to measure | Target |
| --- | --- | --- |
| Internet-facing systems with an unpatched known-exploited vulnerability | Advanced hunting ([04.32]), checked against the CISA KEV catalog; edge devices from authenticated network scans or vendor advisories | 0 |
| Public websites and APIs without a WAF in Prevention mode, or whose origin can be reached directly | Resource Graph, Azure Policy WAF assignments, and a direct request to each origin | 0 |
| Management ports (RDP, SSH, WinRM) and edge-device admin interfaces reachable from the internet | Resource Graph; Defender for Cloud recommendation Management ports should be closed on your virtual machines; external scan or EASM | 0 |
| Median time from a known-exploited listing (or vendor fix) to installed and restarted on internet-facing systems | Patch records compared with the date of the listing | Same day for known-exploited (KEV); agreed target for the rest |
| Internet-facing assets with a named owner and a recorded product and version | Your exposure inventory compared with Resource Graph and EASM or Exposure Management | 100% |

## Map to your existing tools

If you already use these tools, treat this page as the urgent subset of that work, not a separate program.

| Action on this page | Where it shows up | Zero Trust pillar / Security Adoption Framework (SAF) technology |
| --- | --- | --- |
| Know what you expose | Exposure Management: internet-exposed resources and the External Attack Surface Protection initiative; Defender CSPM Internet exposure analysis; Defender EASM | Infrastructure, Network |
| Patch fast | Defender Vulnerability Management recommendations and Microsoft Secure Score for Devices; Exposure Management Resolve Now (Patch); Defender for Servers vulnerability assessment | Endpoints, Infrastructure |
| WAF in front, in Prevention mode | Defender for Cloud recommendations for WAF on Application Gateway and Front Door; Azure Policy WAF mode assignments | Network, Applications |
| Lock down App Service | Defender for Cloud recommendations (HTTPS, TLS, FTPS, remote debugging, public network access); Azure Policy | Applications |
| Lock down VMs, IIS, Exchange and SharePoint | Defender for Cloud: Management ports should be closed on your virtual machines; Secure Score for Devices; Exposure Management Critical Asset Protection initiative | Infrastructure, Endpoints |
| Lock down edge devices | Defender for Endpoint authenticated network scans in the device inventory, with vulnerabilities in Defender Vulnerability Management | Network |
| Contain | Defender CSPM attack paths; Exposure Management attack paths and choke points | Network, Infrastructure |
| Detection and Response | Microsoft Sentinel and Defender XDR; automatic attack disruption | Security operations |

**[04.101]** Automated checks that cut the effort of your first assessment: Defender for Cloud recommendations, Microsoft Secure Score and the Zero Trust Assessment. The Zero Trust Assessment isn't a supported Microsoft product; check its documentation before you run it. Its Infrastructure pillar uses Defender for Cloud recommendations. Learn more: [Microsoft Secure Score](/en-us/defender-xdr/microsoft-secure-score); [What is the Zero Trust Assessment?](/en-us/security/zero-trust/assessment/overview)

## Out of scope

- Product-specific hardening is out of scope, except for the Exchange Server and SharePoint Server settings in Lock down Exchange Server and SharePoint Server. For the IIS and ASP.NET specifics of current campaigns, see Microsoft's security guidance for each CVE.