# 🤖 AI Security

**Securing AI systems, and defending against attackers who use AI.** Practical notes for security teams, from threat to design, detection, governance and testing.

## Index

| Section | What you will find |
|---|---|
| ⚠️ **[Threats](threats.md)** | LLM and agent risks from the OWASP 2026 lists, with example, defence and signal |
| 🏗️ **[Secure architecture](secure-architecture.md)** | Reference design, retrieval systems, agents, MCP, keys and a release checklist |
| 🚨 **[Detection and response](detection-and-response.md)** | What to log, detection ideas, 8 published rules, 6 playbooks and the first hour |
| 📜 **[Governance and safe use](governance.md)** | Frameworks, shadow AI, usage policy, risk tiers and a 90-day plan |
| 🎯 **[Testing guide](../penetration-testing/ai-llm.md)** | 110 test cases in 13 chapters, also as [PDF](../penetration-testing/downloads/AI-LLM-Penetration-Testing-Guide.pdf) |

## How the pieces connect

```mermaid
flowchart LR
  T[Threats<br/>what can go wrong] --> A[Architecture<br/>limit the damage]
  A --> X[Testing<br/>prove it]
  X --> D[Detection<br/>see it happen]
  D --> R[Response<br/>contain it]
  R --> T
  G[Governance<br/>who decides and who owns it] --- A
  G --- D
```

## Where should I start?

| I am a | Read this first |
|---|---|
| SOC analyst or detection engineer | [Detection and response](detection-and-response.md) |
| Architect or developer | [Secure architecture](secure-architecture.md) |
| Penetration tester | [Testing guide](../penetration-testing/ai-llm.md) |
| Security manager or CISO | [Governance and safe use](governance.md) |
| New to the subject | [Threats](threats.md) |

## Five things to remember

1. A model can be tricked. Design so that it does not matter much.
2. Rules belong in code, and not only in the prompt.
3. An agent needs its own identity, few rights and a stop switch.
4. If tool calls are not logged, an AI incident cannot be investigated.
5. Give people a good approved tool, or they will find their own.

---

The test for private data, untrusted content and a way out, used on the [threats](threats.md) page, follows an idea described by [Simon Willison](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/).

Author: **Rizwan Ahmed** | [Profile](https://github.com/rizwancyberlock-svg)
