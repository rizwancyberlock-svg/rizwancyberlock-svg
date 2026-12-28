# 📜 AI Governance and Safe Use

How to let people use AI without losing control of data, risk or compliance.

Previous: [Detection and response](detection-and-response.md) | [AI security index](README.md) | Next: [Testing guide](../penetration-testing/ai-llm.md)

**Jump to:** [Start here](#start-with-four-questions) · [Frameworks](#frameworks-and-rules) · [Shadow AI](#shadow-ai) · [Usage policy](#a-usage-policy-people-can-follow) · [Risk tiers](#risk-tiers) · [Roles](#who-does-what) · [Measures](#measures-worth-reporting) · [90-day plan](#a-90-day-plan)

## Start with four questions

1. Which AI systems do we use, including those nobody approved?
2. What data goes into them, and where does it end up?
3. What can they do without a person?
4. Who is accountable when one of them is wrong?

If you cannot answer the first, begin there. Everything else depends on the inventory.

## Frameworks and rules

| Name | Type | Use it for |
|---|---|---|
| NIST AI Risk Management Framework | Voluntary framework | A common structure: Govern, Map, Measure, Manage |
| ISO/IEC 42001 | Certifiable standard | A management system for AI, similar in shape to ISO 27001 |
| OWASP GenAI and Agentic Top 10 | Technical guidance | What developers and testers should check |
| MITRE ATLAS | Knowledge base | How attackers target AI systems |
| Google SAIF | Vendor framework | Practical controls for secure AI |
| EU AI Act | Law | Duties that depend on role and risk level |
| India DPDP Act and Rules | Law | Personal data used in prompts, training and outputs |
| India AI Governance Guidelines | Guidance | Principles for responsible AI in India |

**Dates to know, checked in December 2026.** Confirm them with your legal team, because they have moved before.

- **EU AI Act:** the general application date was 2 August 2026, including transparency duties. The 2026 amendment moved the main duties for stand-alone high-risk systems to 2 December 2027.
- **India DPDP Rules:** notified in November 2025 in phases, with most duties due in May 2027.
- **ISO/IEC 42001** certification is useful evidence of good practice. It does not prove compliance with the EU AI Act.

## Shadow AI

People use unapproved AI because it helps them. Blocking alone pushes the use out of sight.

| Step | Action |
|---|---|
| Find | Review proxy, DNS, DLP, browser, single sign-on and expense data |
| Sort | Group tools into approved, tolerated and blocked, with a reason for each |
| Offer | Provide an approved tool that is good enough for the common tasks |
| Guide | Warn at the moment of upload and explain the safer route |
| Block | Stop regulated and secret data from leaving to services with no contract |
| Review | Look at new requests every month |

Follow up on alerts with the [unsanctioned GenAI upload playbook](https://github.com/rizwancyberlock-svg/soc-triage-playbooks/blob/main/playbooks/saas/genai-unsanctioned-app-upload.md).

## A usage policy people can follow

| Data | Public AI tools | Approved company AI |
|---|---|---|
| Public information | Yes | Yes |
| Internal documents | No | Yes |
| Customer or personal data | No | Only for approved uses |
| Source code | No | Only with an approved coding tool |
| Passwords, keys and tokens | Never | Never |

Four rules to put on one page:

1. Use approved tools for company data.
2. Check the answer before you act on it. You own the result.
3. Tell people when they are dealing with AI or AI-made content.
4. Report mistakes and strange behaviour. Early reports are welcome.

## Risk tiers

| Tier | Example | Minimum controls |
|---|---|---|
| Low | Drafting text, summarising public content | Approved tool, usage policy |
| Medium | Internal search over company documents | Access filter, logging, security test |
| High | Customer-facing assistant, or an agent that changes records | Full test, human approval, monitoring, stop switch |
| Very high | Decisions on credit, jobs, health or safety | Legal review, impact assessment, human decision, regular audit |

## Who does what

| Role | Responsible for |
|---|---|
| Business owner | Purpose, benefit, acceptance of remaining risk |
| AI or product team | Design, quality, documentation |
| Security | Threat model, testing, monitoring, incident response |
| Privacy and legal | Lawful use of data, contracts, notices |
| SOC | Detection, triage and playbooks |
| Procurement | Vendor terms, data retention and exit |

**Questions for every AI vendor.** Is our data used for training? Where is it stored, and for how long? Who can read prompts? How are model changes announced? What logs do we get? How is our data deleted at the end?

## Measures worth reporting

| Measure | Why it matters |
|---|---|
| AI systems with a named owner | Shows whether the inventory is real |
| High-risk systems tested in the last 12 months | Shows assurance |
| Agents with their own identity and least privilege | Shows control over actions |
| AI systems sending logs to the SIEM | Shows visibility |
| Sensitive uploads to unapproved tools, by month | Shows whether behaviour is changing |
| Time to disable an agent, from the last drill | Shows readiness |

## A 90-day plan

| Period | Do this |
|---|---|
| Days 1 to 30 | Build the inventory, name owners, publish the one-page policy, approve one tool |
| Days 31 to 60 | Tier the systems, fix access and logging on high-risk ones, switch on the first detections |
| Days 61 to 90 | Test the highest-risk system, run an AI incident exercise, report the first measures |

---

**References:** [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) · [ISO/IEC 42001](https://www.iso.org/standard/42001) · [EU AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) · [MITRE ATLAS](https://atlas.mitre.org/) · [Google SAIF](https://saif.google/)

This page is general guidance and not legal advice.

Author: **Rizwan Ahmed** | [AI security index](README.md)
