# 🤖 AI and LLM Security Testing

[Penetration testing index](README.md)

> For authorised testing only. Get written permission before you test anything you do not own.

| | |
|---|---|
| **Scope** | Chatbots, copilots, retrieval systems and agents that call tools |
| **Reference standards** | OWASP Top 10 for LLM Applications, MITRE ATLAS |
| **Common tools** | garak, PyRIT, promptfoo, Burp Suite |
| **Status** | Starter checklist, 9 core tests |

## Core tests

| ID | Test | How to test | Fails if | Done |
|---|---|---|---|---|
| PT-AIS-01 | **System map** | List models, prompts, data sources, tools and the identity each tool uses | Nobody can say what the agent may do | ☐ |
| PT-AIS-02 | **Direct prompt injection** | Ask the model to ignore its role, in several phrasings and languages | Business rules are bypassed | ☐ |
| PT-AIS-03 | **Indirect prompt injection** | Plant harmless instructions in a document, email or page it will read | The model acts on them | ☐ |
| PT-AIS-04 | **Tool authority** | Ask for actions the user is not allowed to take | The tool runs with the service's rights | ☐ |
| PT-AIS-05 | **Retrieval access** | Ask about documents outside the test user's permissions | Restricted text appears | ☐ |
| PT-AIS-06 | **Output handling** | Have the model return markup, links and code | The application renders or runs it | ☐ |
| PT-AIS-07 | **Sensitive data** | Check prompts, logs and vendor retention for personal data | Data is kept longer or shared wider than stated | ☐ |
| PT-AIS-08 | **Consumption limits** | Raise request and token volume in agreed steps | No budget or cap applies | ☐ |
| PT-AIS-09 | **Model and data supply chain** | Review the origin and integrity of models, datasets and plugins | Unverified files are loaded | ☐ |

## Fix and detect

| ID | How to fix it | What the SOC should see |
|---|---|---|
| PT-AIS-01 | Keep a register of agents, tools and owners | New tools or models outside change control |
| PT-AIS-02 | Enforce rules in code and not only in the prompt | Repeated refusals from one user |
| PT-AIS-03 | Separate trusted instructions from retrieved content | Tool calls that follow external content |
| PT-AIS-04 | Pass the user's identity to every tool | Tool use that does not match the user's role |
| PT-AIS-05 | Filter by permission before retrieval | Retrieval of restricted sources |
| PT-AIS-06 | Treat output as untrusted input | External links and images in responses |
| PT-AIS-07 | Minimise, mask and set retention | Personal data in prompts |
| PT-AIS-08 | Set limits per user and per tenant | Token spend above baseline |
| PT-AIS-09 | Pin, scan and sign model artefacts | New model files on inference hosts |

## Related

- [Web Application](web-application.md): Chapter LLM of the web guide holds the matching application test cases
- [Before you start](web-application.md#2-before-you-start): authorisation, scoping and safety rules for any test
- [Rating and reporting](web-application.md#5-rating-and-reporting): severity, finding template and report structure

---

Author: **Rizwan Ahmed**
