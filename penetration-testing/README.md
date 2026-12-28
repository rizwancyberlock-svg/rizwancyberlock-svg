# 🎯 Penetration Testing

**1,142 test cases in 8 guides, written from the defender's side.** Every test has a procedure and a clear failure condition. Every chapter ends with the fix and with what the SOC should see.

> For authorised testing only. Get written permission before you test anything you do not own.

## Index

Each guide can be read in full here on GitHub. PDF and Word copies are there if you want to print or edit.

| Guide | Scope | Chapters | Tests | On GitHub | PDF | Word |
|---|---|---|---|---|---|---|
| 🕸️ **[Web application](web-application.md)** | Websites, web APIs, identity, e-commerce and banking logic | 36 | 396 | [Read](web-application.md) | [PDF](downloads/Web-Application-Penetration-Testing-Guide.pdf) | [Word](downloads/Web-Application-Penetration-Testing-Guide.docx?raw=true) |
| 🔌 **[API](api.md)** | REST, GraphQL, SOAP, gRPC and event-driven APIs, with or without a user interface | 14 | 116 | [Read](api.md) | [PDF](downloads/API-Penetration-Testing-Guide.pdf) | [Word](downloads/API-Penetration-Testing-Guide.docx?raw=true) |
| 📱 **[Mobile](mobile.md)** | Android and iOS applications, their device storage and the services behind them | 10 | 86 | [Read](mobile.md) | [PDF](downloads/Mobile-Application-Penetration-Testing-Guide.pdf) | [Word](downloads/Mobile-Application-Penetration-Testing-Guide.docx?raw=true) |
| 🌐 **[Network and infrastructure](network.md)** | External perimeter, internal network, segmentation, wireless, network devices, virtualisation and backup | 11 | 91 | [Read](network.md) | [PDF](downloads/Network-Infrastructure-Penetration-Testing-Guide.pdf) | [Word](downloads/Network-Infrastructure-Penetration-Testing-Guide.docx?raw=true) |
| 🏰 **[Active Directory and Entra ID](active-directory.md)** | On-premises domains, certificate services, hybrid identity and the Entra ID tenant | 13 | 114 | [Read](active-directory.md) | [PDF](downloads/Active-Directory-Entra-ID-Penetration-Testing-Guide.pdf) | [Word](downloads/Active-Directory-Entra-ID-Penetration-Testing-Guide.docx?raw=true) |
| ☁️ **[Cloud](cloud.md)** | AWS, Azure and Google Cloud accounts, identities, data, networks, containers, serverless and pipelines | 12 | 112 | [Read](cloud.md) | [PDF](downloads/Cloud-Penetration-Testing-Guide.pdf) | [Word](downloads/Cloud-Penetration-Testing-Guide.docx?raw=true) |
| 🤖 **[AI and LLM](ai-llm.md)** | Chatbots, copilots, retrieval systems, agents, tool servers and the platforms that run them | 13 | 110 | [Read](ai-llm.md) | [PDF](downloads/AI-LLM-Penetration-Testing-Guide.pdf) | [Word](downloads/AI-LLM-Penetration-Testing-Guide.docx?raw=true) |
| 🗄️ **[Database, HSM and key management](data-platform.md)** | Databases, database activity monitoring, encryption, HSMs and key management platforms | 12 | 117 | [Read](data-platform.md) | [PDF](downloads/Database-HSM-Key-Management-Testing-Guide.pdf) | [Word](downloads/Database-HSM-Key-Management-Testing-Guide.docx?raw=true) |

## Which one do I need?

```mermaid
flowchart TD
  S[What are you testing?] --> W[Website or portal] --> WA[Web application]
  S --> B[Service without a UI] --> AP[API]
  S --> M[Phone app] --> MO[Mobile, then API]
  S --> N[Servers, network, remote access] --> NE[Network, then Active Directory]
  S --> C[Cloud account or cluster] --> CL[Cloud]
  S --> L[Chatbot, copilot or agent] --> AI[AI and LLM, then Web application]
  S --> D[Databases, keys or HSMs] --> DP[Database, HSM and key management]
```

## How every test runs

1. **Authorise.** Written permission, scope, contacts and a way to stop. Each guide opens with this in section 2.
2. **Map.** Assets, roles and data flows.
3. **Test.** Work through the cases with the least impact that proves the point.
4. **Report.** Use the shared [finding template](web-application.md#finding-template).
5. **Detect.** Compare the test timeline with what the SOC saw.
6. **Retest.** Confirm the fix and the new detection.

## From finding to detection

| Step | Project |
|---|---|
| Collect the logs that show the attack | [siem-onboarding-kit](https://github.com/rizwancyberlock-svg/siem-onboarding-kit) |
| Detect it in Google SecOps | [open-yaral-detections](https://github.com/rizwancyberlock-svg/open-yaral-detections) |
| Detect it in Microsoft Sentinel | [sentinel-kql-detections](https://github.com/rizwancyberlock-svg/sentinel-kql-detections) |
| Triage the alert | [soc-triage-playbooks](https://github.com/rizwancyberlock-svg/soc-triage-playbooks) |
| Move a rule to another SIEM | [rosetta-siem](https://github.com/rizwancyberlock-svg/rosetta-siem) |

---

Author: **Rizwan Ahmed** | [Profile](https://github.com/rizwancyberlock-svg) | [LinkedIn](https://www.linkedin.com/in/rizwan-ahmed-cdc/)
