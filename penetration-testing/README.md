# 🎯 Penetration Testing

**Security testing checklists written from the defender's side.** Every area covers what to test, what counts as a failure, how to fix it and what the SOC should see when it happens.

> For authorised testing only. Get written permission before you test anything you do not own.

## Index

| Area | Scope | Tests | Status |
|---|---|---|---|
| 🕸️ **[Web application](web-application.md)** | Websites, web APIs, identity, e-commerce and banking logic | 396 | Full guide ([Word](Web-Application-Penetration-Testing-Guide.docx)) |
| 🔌 **[API](api.md)** | REST, GraphQL, SOAP and gRPC services, with or without a user interface | 10 | Starter checklist |
| 📱 **[Mobile](mobile.md)** | Android and iOS applications and the APIs behind them | 9 | Starter checklist |
| 🌐 **[Network and infrastructure](network.md)** | External perimeter, internal network, remote access and segmentation | 9 | Starter checklist |
| 🏰 **[Active Directory and Entra ID](active-directory.md)** | On-premises domains, hybrid identity and cloud directories | 10 | Starter checklist |
| ☁️ **[Cloud](cloud.md)** | AWS, Azure and Google Cloud accounts, identities, storage, workloads and pipelines | 9 | Starter checklist |
| 🤖 **[AI and LLM](ai-llm.md)** | Chatbots, copilots, retrieval systems and agents that call tools | 9 | Starter checklist |
| 🗄️ **[Database, HSM and key management](data-platform.md)** | Databases, activity monitoring, encryption and key custody | 9 | Starter checklist |

**461 tests in 8 areas.** Starter checklists hold the core tests for an area and will grow into full guides.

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

1. **Authorise.** Written permission, scope, contacts and a way to stop. See [Before you start](web-application.md#2-before-you-start).
2. **Map.** Assets, roles and data flows.
3. **Test.** Work through the checklist with the least impact that proves the point.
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
