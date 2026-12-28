# 🏗️ Secure AI Architecture

How to design an AI application, a retrieval system or an agent so that a tricked model cannot do much harm.

Previous: [Threats](threats.md) | [AI security index](README.md) | Next: [Detection and response](detection-and-response.md)

**Jump to:** [Reference design](#reference-design) · [Design rules](#seven-design-rules) · [Retrieval systems](#retrieval-systems-rag) · [Agents](#agents) · [MCP and tool servers](#mcp-and-tool-servers) · [Keys and secrets](#keys-and-secrets) · [Release checklist](#release-checklist)

## Reference design

```mermaid
flowchart LR
  U[User] --> A[Application<br/>login and session]
  A --> G[AI gateway<br/>limits, masking, logging]
  G --> M[Model]
  M --> O[Output checks]
  O --> A
  G --> R[Retrieval service<br/>filters by user rights]
  R --> D[(Documents and index)]
  M --> P[Policy check]
  P --> T[Tools<br/>run as the user]
  P --> H[Human approval]
  G --> S[(SIEM)]
  P --> S
  T --> S
```

| Layer | What it must do | What goes wrong without it |
|---|---|---|
| Application | Authenticate the user and carry the identity through | Every request looks like the same service account |
| AI gateway | One controlled route to models, with limits, masking and logs | Keys spread through code and nobody sees usage |
| Retrieval | Return only what this user may read now | The assistant becomes a way round file permissions |
| Policy check | Decide in code whether a tool call is allowed | The prompt becomes the only security control |
| Tools | Do one narrow thing with the user's rights | A simple request can reach everything |
| Output checks | Encode, validate and strip active content | Model output runs as script or a query |
| Logging | Record prompt, sources, tools, approvals and output | No incident can be investigated |

## Seven design rules

1. **Enforce rules in code.** A prompt is guidance. It is not an access control.
2. **Use the user's rights.** Never let the assistant see or do more than the person using it.
3. **Treat everything the model reads as untrusted.** This includes email, web pages, files and tool results.
4. **Treat everything the model writes as untrusted.** Validate it before anything executes or displays it.
5. **Break the dangerous combination.** Private data, untrusted content and a way out should not meet in one session.
6. **Ask a person before anything that cannot be undone.** Show the exact action, recipient and content.
7. **Set limits.** Cap requests, tokens, steps, time and money.

## Retrieval systems (RAG)

| Control | How to do it | How to check it |
|---|---|---|
| Permission filter | Apply the source system's access rules before search results reach the model | Ask as a user without access |
| Fresh permissions | Sync access changes quickly, or check at query time | Remove access and ask again |
| Tenant separation | Separate indexes, or enforce a tenant filter on the server | Query as another tenant |
| Write control | Limit who can add or change indexed content | Try to add a document as an ordinary user |
| Source labels | Keep the source, owner and date with every chunk | Check that answers cite real sources |
| Removal | Delete from the index when the source is deleted | Search for a deleted document |

## Agents

| Risk | Control |
|---|---|
| Too much authority | Give each agent its own identity with only the rights its task needs |
| Long-lived credentials | Issue short-lived tokens for each task |
| Unlimited autonomy | Cap steps, run time, spend and retries |
| Unsafe code | Run it in a sandbox with no secrets and restricted network access |
| Poisoned memory | Show stored memory to the user, let it expire, and never store instructions from outside content |
| No way to stop | Provide a tested stop switch that also revokes credentials |

**Approval that works.** An approval screen should say what will happen, to whom and with what data. If people approve fifty requests a day, the control has already failed. Ask less often, and only for actions that matter.

## MCP and tool servers

The Model Context Protocol (MCP) connects models to tools and data. Treat every server as third-party software with access to your systems.

- Keep an approved list with owner, version and source. Block the rest.
- Read tool names and descriptions during review, because the model reads them as instructions. Review again when they change.
- Require authentication on every remote server.
- Accept only tokens issued for that server. The MCP specification forbids passing a client's token through to another service.
- Ask for consent for each client, which prevents confused deputy attacks through a shared client ID.
- Bind local servers to the local machine, and check the origin of browser requests.
- Validate parameters in the server. Never build shell commands or queries from them.

## Keys and secrets

- Prefer workload identity to static model keys, and turn local keys off where the platform allows it.
- Keep any key that remains in a secrets manager or key management platform, with an owner and rotation.
- Never place secrets in a system prompt, tool description or example.
- Encrypt prompt logs, indexes and training data, with keys held separately from the data. High-value keys belong in an HSM.
- Sign models and datasets, and verify the signature before loading.

## Release checklist

- [ ] The system has an owner, a purpose and a list of data sources and tools
- [ ] Access is checked in code, with the user's identity
- [ ] No secret appears in a prompt, tool definition or client code
- [ ] Untrusted content cannot trigger an action without approval
- [ ] Output is encoded or validated before use
- [ ] Limits exist for requests, tokens, steps and spend
- [ ] Logs reach the SIEM, with sensitive values masked
- [ ] The stop switch has been tested
- [ ] Security testing is complete and serious findings are closed
- [ ] The SOC has a playbook and knows whom to call

---

**References:** [MCP security best practices](https://modelcontextprotocol.io/docs/latest/tutorials/security/security_best_practices) · [OWASP GenAI Security Project](https://genai.owasp.org/) · [Google Secure AI Framework](https://saif.google/)

Author: **Rizwan Ahmed** | [AI security index](README.md)
