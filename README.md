<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Rizwan%20Ahmed&fontSize=52&fontColor=ffffff&fontAlignY=38&desc=Security%20Engineer%20%E2%80%A2%20Security%20Researcher%20%E2%80%A2%20Detection%20Engineering&descAlignY=58&descSize=18" alt="Rizwan Ahmed - Security Engineer and Security Researcher" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=36BCF7&center=true&vCenter=true&width=640&lines=Building+open-source+tools+for+defenders+%F0%9F%9B%A1%EF%B8%8F;AI+Security+%E2%80%A2+LLMs+%E2%80%A2+Agents+%E2%80%A2+MCP;Penetration+Testing+Guides+%E2%80%A2+Attack+to+Detection;SIEM+%2F+SOAR+%E2%80%A2+Google+SecOps+%E2%80%A2+YARA-L;Database+Activity+Monitoring+%E2%80%A2+IBM+Guardium;HSM+%26+Key+Management+%E2%80%A2+Thales+Luna;Detect+%E2%86%92+Triage+%E2%86%92+Respond" alt="Typing intro"/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rizwan-ahmed-cdc/)
[![Detection Gallery](https://img.shields.io/badge/Detection%20Gallery-Browse%20312%20rules-1a5fd0?style=for-the-badge&logo=googlecloud&logoColor=white)](https://rizwancyberlock-svg.github.io/open-yaral-detections/)
[![Pen Testing](https://img.shields.io/badge/Pen%20Testing-1%2C142%20tests-C8102E?style=for-the-badge&logo=owasp&logoColor=white)](penetration-testing/README.md)
[![AI Security](https://img.shields.io/badge/AI%20Security-LLMs%20and%20agents-7C3AED?style=for-the-badge)](ai-security/README.md)

</div>

---

## 👋 About me

I'm a **Security Engineer and security researcher on the defender side**. I build detections, design SOC workflows and harden the systems that hold an organization's most sensitive data and keys. I also write penetration testing guides that pair each area's tests with the fix and the signal a SOC should see, and practical notes on securing AI systems and agents.

- 🛡️ **SIEM / SOAR:** Google Security Operations (Chronicle), YARA-L 2.0, UDM, detection-as-code
- 🗄️ **Database Activity Monitoring:** IBM Guardium policies, SQL threat detection, data-access governance
- 🔐 **Cryptography & HSMs:** Thales Luna HSM, CipherTrust Manager, PKI and key custody
- 🤖 **AI security:** LLM and agent threats, secure design, detection, governance and testing
- 🎯 **Security testing research:** web, API, mobile, network, Active Directory, cloud, AI and data platform guides
- 📚 **Learning in public:** I explain security concepts clearly and turn them into tools other defenders can use

## 📑 Index

| Section | What you will find |
|---|---|
| 🔎 [Detection and response](#-detection-and-response) | Detection rules, playbooks, SIEM onboarding and query translation |
| 🤖 [AI security](#-ai-security) | Threats, secure architecture, detection, governance and testing |
| 🎯 [Penetration testing](#-penetration-testing) | 8 full guides with 1,142 test cases |
| 🧰 [Tech I work with](#-tech-i-work-with) | Platforms, languages and frameworks, each with a short overview |
| 📊 [At a glance](#-at-a-glance) | What is published so far |
| 🌱 [Currently](#-currently) | What I am working on now |

## 🔎 Detection and response

<table>
<tr>
<td width="33%" valign="top">

### 🛡️ [open-yaral-detections](https://github.com/rizwancyberlock-svg/open-yaral-detections)
An open YARA-L 2.0 library for Google SecOps: **312 ATT&CK-mapped rules** across Windows, Linux, Microsoft 365, Defender, Azure, Entra, AWS, GCP, FortiGate, Cisco, CrowdStrike, SentinelOne, F5, Guardium, DLP, CyberArk, ARCON and Thales HSMs. Includes 7 dashboards and a searchable web gallery.

</td>
<td width="33%" valign="top">

### 🔷 [sentinel-kql-detections](https://github.com/rizwancyberlock-svg/sentinel-kql-detections)
**208 Microsoft Sentinel analytics rules** for Entra ID, Defender XDR, Defender for Office 365, Microsoft 365, Azure, AWS, GCP and network data. Every query is validated against Microsoft's Sentinel schemas in CI.

</td>
<td width="33%" valign="top">

### 🧩 [siem-onboarding-kit](https://github.com/rizwancyberlock-svg/siem-onboarding-kit)
Onboard log sources into **Google SecOps, Sentinel, Splunk and QRadar** the right way: **22 source guides** (what to collect, ingestion, sizing, field mapping, health checks) and a planner that turns a client inventory into EPS/GB-per-day and the exact detections it enables.

</td>
</tr>
<tr>
<td width="33%" valign="top">

### 🧭 [soc-triage-playbooks](https://github.com/rizwancyberlock-svg/soc-triage-playbooks)
**90 decision-tree playbooks** that turn an alert into a verdict, with Sentinel KQL and SecOps UDM queries, TP/FP indicators, containment and escalation. Ships as a printable **SOC IR Field Guide** (PDF and website). Covers AD tier 0, identity, email, SaaS, endpoint, ESXi, Kubernetes, cloud, **AI & agents**, DAM, DLP, PAM and HSM.

</td>
<td width="33%" valign="top">

### 🪨 [rosetta-siem](https://github.com/rizwancyberlock-svg/rosetta-siem)
Translate detection queries between **YARA-L ⇄ KQL ⇄ SPL ⇄ AQL**, in any direction. Zero dependencies, round-trip tested, and it warns explicitly instead of silently mistranslating. Converts 309 of the 312 rules in the YARA-L library.

</td>
</tr>
</table>

```mermaid
flowchart LR
  O["🧩 siem-onboarding-kit<br/>Onboard the right logs"] --> D
  O --> K
  D["🛡️ open-yaral-detections<br/>Detect in Google SecOps"] --> T["🧭 soc-triage-playbooks<br/>Triage & respond"]
  K["🔷 sentinel-kql-detections<br/>Detect in Microsoft Sentinel"] --> T
  D --> R["🪨 rosetta-siem<br/>Run it on any SIEM"]
  R --> T
  P["🎯 penetration-testing<br/>Test the controls"] --> D
  P --> K
```

## 🤖 AI security

Securing AI systems, and defending against attackers who use AI. **[Open the AI security index](ai-security/README.md)**

<table>
<tr>
<td width="33%" valign="top">

### ⚠️ [Threats](ai-security/threats.md)
The OWASP 2026 risks for LLM applications and agents, each with an example, a defence and a signal.

</td>
<td width="33%" valign="top">

### 🏗️ [Secure architecture](ai-security/secure-architecture.md)
Reference design for LLM apps, retrieval, agents and MCP servers, with a release checklist.

</td>
<td width="33%" valign="top">

### 🚨 [Detection and response](ai-security/detection-and-response.md)
**8 published rules and 6 playbooks**, what to log, and the first hour of an AI incident.

</td>
</tr>
<tr>
<td width="33%" valign="top">

### 📜 [Governance and safe use](ai-security/governance.md)
Frameworks, shadow AI, a usage policy, risk tiers and a 90-day plan.

</td>
<td width="33%" valign="top">

### 🎯 [Testing guide](penetration-testing/ai-llm.md)
**110 tests in 13 chapters** · [PDF](penetration-testing/downloads/AI-LLM-Penetration-Testing-Guide.pdf)

</td>
</tr>
</table>

## 🎯 Penetration testing

**1,142 test cases in 8 full guides** for authorised testing, written so that every finding can become a detection. Read them here on GitHub or take a PDF. **[Open the penetration testing index](penetration-testing/README.md)**

<table>
<tr>
<td width="25%" valign="top">

### 🕸️ [Web application](penetration-testing/web-application.md)
**396 tests in 36 chapters**

[Read](penetration-testing/web-application.md) · [PDF](penetration-testing/downloads/Web-Application-Penetration-Testing-Guide.pdf)

</td>
<td width="25%" valign="top">

### 🔌 [API](penetration-testing/api.md)
**116 tests in 14 chapters**

[Read](penetration-testing/api.md) · [PDF](penetration-testing/downloads/API-Penetration-Testing-Guide.pdf)

</td>
<td width="25%" valign="top">

### 📱 [Mobile](penetration-testing/mobile.md)
**86 tests in 10 chapters**

[Read](penetration-testing/mobile.md) · [PDF](penetration-testing/downloads/Mobile-Application-Penetration-Testing-Guide.pdf)

</td>
<td width="25%" valign="top">

### 🌐 [Network and infrastructure](penetration-testing/network.md)
**91 tests in 11 chapters**

[Read](penetration-testing/network.md) · [PDF](penetration-testing/downloads/Network-Infrastructure-Penetration-Testing-Guide.pdf)

</td>
</tr>
<tr>
<td width="25%" valign="top">

### 🏰 [Active Directory and Entra ID](penetration-testing/active-directory.md)
**114 tests in 13 chapters**

[Read](penetration-testing/active-directory.md) · [PDF](penetration-testing/downloads/Active-Directory-Entra-ID-Penetration-Testing-Guide.pdf)

</td>
<td width="25%" valign="top">

### ☁️ [Cloud](penetration-testing/cloud.md)
**112 tests in 12 chapters**

[Read](penetration-testing/cloud.md) · [PDF](penetration-testing/downloads/Cloud-Penetration-Testing-Guide.pdf)

</td>
<td width="25%" valign="top">

### 🤖 [AI and LLM](penetration-testing/ai-llm.md)
**110 tests in 13 chapters**

[Read](penetration-testing/ai-llm.md) · [PDF](penetration-testing/downloads/AI-LLM-Penetration-Testing-Guide.pdf)

</td>
<td width="25%" valign="top">

### 🗄️ [Database, HSM and key management](penetration-testing/data-platform.md)
**117 tests in 12 chapters**

[Read](penetration-testing/data-platform.md) · [PDF](penetration-testing/downloads/Database-HSM-Key-Management-Testing-Guide.pdf)

</td>
</tr>
</table>

## 🧰 Tech I work with

Click any badge for a short overview: what it is, how it works, main components, use cases and how it protects.

**[Security platforms](tech/security-platforms.md)**
[![Google SecOps](https://img.shields.io/badge/Google%20SecOps-4285F4?style=flat-square&logo=googlecloud&logoColor=white)](tech/security-platforms.md#google-secops)
[![Microsoft Sentinel](https://img.shields.io/badge/Microsoft%20Sentinel-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)](tech/security-platforms.md#microsoft-sentinel)
[![IBM QRadar](https://img.shields.io/badge/IBM%20QRadar-052FAD?style=flat-square&logo=ibm&logoColor=white)](tech/security-platforms.md#ibm-qradar)
[![IBM Guardium](https://img.shields.io/badge/IBM%20Guardium-052FAD?style=flat-square&logo=ibm&logoColor=white)](tech/security-platforms.md#ibm-guardium)
[![Thales Luna HSM](https://img.shields.io/badge/Thales%20Luna%20HSM-242A75?style=flat-square)](tech/security-platforms.md#thales-luna-hsm)
[![ARCON PAM](https://img.shields.io/badge/ARCON%20PAM-0066B3?style=flat-square)](tech/security-platforms.md#arcon-pam)
[![CrowdStrike](https://img.shields.io/badge/CrowdStrike-FC0000?style=flat-square)](tech/security-platforms.md#crowdstrike-falcon)
[![Illumio](https://img.shields.io/badge/Illumio-F97316?style=flat-square)](tech/security-platforms.md#illumio)

**[Languages & frameworks](tech/languages-and-frameworks.md)**
[![YARA-L](https://img.shields.io/badge/YARA--L%202.0-34A853?style=flat-square)](tech/languages-and-frameworks.md#yara-l-20)
[![KQL](https://img.shields.io/badge/KQL-0078D4?style=flat-square)](tech/languages-and-frameworks.md#kql)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](tech/languages-and-frameworks.md#python)
[![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-C8102E?style=flat-square)](tech/languages-and-frameworks.md#mitre-attck)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)](tech/languages-and-frameworks.md#github-actions)

**Compliance context:** PCI DSS · SOC 2 · HIPAA · GDPR

## 📊 At a glance

| Published | Count | Where |
|---|---|---|
| Google SecOps detections | 312 | [open-yaral-detections](https://github.com/rizwancyberlock-svg/open-yaral-detections) |
| Microsoft Sentinel detections | 208 | [sentinel-kql-detections](https://github.com/rizwancyberlock-svg/sentinel-kql-detections) |
| SOC triage playbooks | 90 | [soc-triage-playbooks](https://github.com/rizwancyberlock-svg/soc-triage-playbooks) |
| Penetration test cases | 1,142 | [penetration-testing](penetration-testing/README.md) |

[![Followers](https://img.shields.io/github/followers/rizwancyberlock-svg?style=flat-square&label=Followers)](https://github.com/rizwancyberlock-svg?tab=followers)
[![Stars](https://img.shields.io/github/stars/rizwancyberlock-svg?affiliations=OWNER&style=flat-square&label=Stars)](https://github.com/rizwancyberlock-svg?tab=repositories)
[![Last update](https://img.shields.io/github/last-commit/rizwancyberlock-svg/rizwancyberlock-svg?style=flat-square&label=Last%20update)](https://github.com/rizwancyberlock-svg/rizwancyberlock-svg/commits/main)

## 🌱 Currently

- 🔭 Expanding detection coverage: Okta, Kubernetes, Palo Alto and Zscaler packs
- 🤖 Growing the AI security section with more detections for agents
- 🎯 Turning the penetration testing guides into matching detections
- 🧪 Building a browser playground for rosetta-siem
- ✍️ Writing deep-dives on DAM and HSM monitoring, two areas few people publish about

## 🤝 Let's collaborate

Open to collaborating on **detection engineering, SOC automation, AI security and data-security monitoring**. If one of my projects helped your team, a ⭐ helps other defenders find it. PRs with new rules, playbooks and test cases are always welcome.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=100&section=footer" width="100%" alt=""/>
