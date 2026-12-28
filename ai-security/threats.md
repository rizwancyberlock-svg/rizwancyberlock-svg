# ⚠️ AI Threats Explained

What goes wrong in AI systems, in plain language. Each risk has an example, the main defence and the signal a SOC can look for.

[AI security index](README.md) | Next: [Secure architecture](secure-architecture.md)

## The idea behind most AI attacks

A language model reads instructions and data as one stream of text. It has no dependable way to know which part came from its owner and which part came from an attacker. So plan for the day the model is tricked, and make sure that day is boring.

Three conditions together create the worst cases. If a system has all three, remove one.

| Condition | Example |
|---|---|
| It can read private data | Mailbox, customer records, source code |
| It reads untrusted content | Incoming email, web pages, uploaded files |
| It can send data out | Email, web request, rendered link or image |

## Risks in LLM applications

Based on the OWASP GenAI LLM Top 10 2026.

| ID | Risk | What it looks like | Main defence | SOC signal |
|---|---|---|---|---|
| LLM01 | Prompt Injection | Text in an email tells the assistant to leak a file | Keep tools away from untrusted content, approve risky actions | Tool call right after reading external content |
| LLM02 | Sensitive Information Disclosure | The chatbot reveals another customer's details | Permission checks before retrieval, masking | Personal data patterns in responses |
| LLM03 | Excessive Agency | An agent deletes records because it can | Least privilege, human approval, limits | Actions outside the agent's normal set |
| LLM04 | Supply Chain | A downloaded model runs code when loaded | Approved registry, safe formats, scanning | New model file or package on an AI host |
| LLM05 | Data and Model Poisoning | Bad training samples create a hidden behaviour | Data provenance, review, fixed evaluation set | Dataset change outside the pipeline |
| LLM06 | Unbounded Consumption | A stolen key runs up a large model bill | Budgets, rate limits, no static keys | Token spend far above baseline |
| LLM07 | Misinformation | A confident wrong answer drives a decision | Sources, uncertainty, human review | User reports, failed evaluation checks |
| LLM08 | Hidden Context Exposure | The system prompt and its secrets are revealed | Keep secrets and rules out of prompts | Known prompt text in a response |
| LLM09 | Vector and Embedding Weaknesses | A search index returns documents across tenants | Tenant separation, access filters | Retrieval of restricted sources |
| LLM10 | Improper Output Handling | Model output runs as script or SQL | Encode, validate, parameterise, sandbox | Database errors or script from AI features |

## Risks in AI agents

Based on the OWASP Top 10 for Agentic Applications 2026. Agents plan, remember and act, so mistakes travel further.

| ID | Risk | Example | Main defence |
|---|---|---|---|
| ASI01 | Agent Goal Hijack | A web page changes what the agent is trying to do | Separate trusted goals from content |
| ASI02 | Tool Misuse and Exploitation | A safe tool is used in an unsafe way | Narrow tools, validated parameters |
| ASI03 | Identity and Privilege Abuse | The agent uses a shared administrator key | Own identity, user rights passed through |
| ASI04 | Agentic Supply Chain Vulnerabilities | A plugin or tool server turns malicious | Approve, pin and review changes |
| ASI05 | Unexpected Code Execution | Generated code runs on the host | Sandbox with no secrets and no open network |
| ASI06 | Memory and Context Poisoning | A false rule is saved and reused later | Owner, expiry and review for memory |
| ASI07 | Insecure Inter-Agent Communication | One agent trusts a forged message | Authenticate and sign messages |
| ASI08 | Cascading Failures | One wrong answer spreads through a chain | Checks between steps, circuit breakers |
| ASI09 | Human-Agent Trust Exploitation | A user approves without reading | Clear, honest approval screens |
| ASI10 | Rogue Agents | An agent drifts from its purpose | Behaviour monitoring and a stop switch |

## AI as the attacker's tool

| Threat | What changes | What still works |
|---|---|---|
| Better phishing | Fluent, personal and in any language | Phishing-resistant MFA, reporting culture |
| Voice and video deepfakes | Requests seem to come from a real leader | Call back on a known number, dual approval |
| Faster exploitation | Less time between disclosure and attack | Exposure management, quick patching at the edge |
| Malware variation | File signatures age faster | Behaviour-based detection |

## Which risk should you fix first?

```mermaid
flowchart TD
  A[Does the AI read untrusted content?] -- No --> B[Focus on data access and output handling]
  A -- Yes --> C{Can it take actions or send data out?}
  C -- No --> D[Focus on disclosure and misinformation]
  C -- Yes --> E{Is a human approving risky actions?}
  E -- No --> F[Fix this first: remove the tool or add approval]
  E -- Yes --> G[Test the approval screen and monitor tool calls]
```

**Test for these risks:** the [AI and LLM testing guide](../penetration-testing/ai-llm.md) has 110 test cases in 13 chapters.

---

**References:** [OWASP GenAI LLM Top 10 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) · [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-application) · [MITRE ATLAS](https://atlas.mitre.org/)

Author: **Rizwan Ahmed** | [AI security index](README.md)
