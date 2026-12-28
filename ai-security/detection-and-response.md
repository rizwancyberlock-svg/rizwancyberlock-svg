# 🚨 AI Detection and Response

What to log from AI systems, what to detect, and what to do when an alert fires. The rules and playbooks linked here are published in my other projects.

Previous: [Secure architecture](secure-architecture.md) | [AI security index](README.md) | Next: [Governance](governance.md)

**Jump to:** [What to log](#what-to-log) · [Detection ideas](#detection-ideas) · [Published rules](#published-rules) · [Playbooks](#playbooks) · [First hour](#the-first-hour-of-an-ai-incident)

## What to log

| Source | Why it matters | Fields to keep |
|---|---|---|
| AI gateway or application | Shows who asked what | User, session, model, version, tokens, decision |
| Retrieval service | Shows which data the model saw | User, document ID, label, allowed or denied |
| Tool calls | Shows what the AI did | Agent, tool, parameters, target, result, approval |
| Cloud control plane | Shows key, model and logging changes | Identity, action, region, source address |
| Identity provider | Shows agent and application logins | Application ID, resource, address, credential type |
| Content safety service | Shows blocked attacks | Category, action, user, source |
| DLP and web proxy | Shows data going to outside AI services | User, application, label, volume |

Prompts can hold personal and confidential data. Mask them, restrict who can read them and keep them only as long as you need.

## Detection ideas

| Idea | Logic in plain words | Risk covered |
|---|---|---|
| Action after untrusted content | A send, share or delete tool runs soon after an external email or page is read | LLM01, ASI01 |
| Data in a link | A response holds an unfamiliar domain with a long encoded value | LLM02, LLM10 |
| New tool or tool server | An agent calls a tool that is not in its approved list | ASI02, ASI04 |
| Agent outside its scope | An agent identity reaches a resource for the first time | ASI03 |
| Key used from a new network | A model key or agent credential appears from an unknown address | LLM06, ASI03 |
| Spend spike | Token use by one identity is far above its baseline | LLM06 |
| Logging disabled | Model invocation logging is checked, changed or deleted | LLM06 |
| Bulk retrieval | One user pulls many sensitive documents through an assistant | LLM02, LLM09 |
| Model file on a host | A new model or package appears outside the pipeline | LLM04 |
| Repeated refusals | One user triggers many safety blocks in a short time | LLM01 |

**Example logic for the first idea.** Table and field names depend on your own logs.

```kusto
let window = 5m;
AgentToolLogs
| where ToolName in ("read_email", "fetch_url", "open_document") and SourceIsExternal
| project SessionId, UserId, ReadTime = TimeGenerated, SourceName
| join kind=inner (
    AgentToolLogs
    | where ToolName in ("send_email", "share_file", "delete_item", "http_post")
    | project SessionId, ActTime = TimeGenerated, Action = ToolName, Target, Approved
  ) on SessionId
| where ActTime between (ReadTime .. (ReadTime + window))
| where not(Approved)
```

## Published rules

| Rule | Platform | What it catches |
|---|---|---|
| [Bedrock model access or logging probe](https://github.com/rizwancyberlock-svg/open-yaral-detections/blob/main/rules/cloud/aws/aws_bedrock_model_access_or_logging_probe.yaral) | Google SecOps | Models switched on, or logging checked or deleted |
| [Azure AI keys or deployment](https://github.com/rizwancyberlock-svg/open-yaral-detections/blob/main/rules/cloud/azure/azure_ai_service_keys_or_deployment.yaral) | Google SecOps | Keys listed or regenerated, or a model deployed |
| [AI workload threat alert](https://github.com/rizwancyberlock-svg/open-yaral-detections/blob/main/rules/defender/cloud/mdc_ai_workload_threat_alert.yaral) | Google SecOps | Jailbreak, injection and data exposure alerts |
| [Service principal fan-out](https://github.com/rizwancyberlock-svg/open-yaral-detections/blob/main/rules/cloud/entra_id/entra_sp_signin_resource_fanout.yaral) | Google SecOps | An agent identity reaching many resources |
| [Bedrock access or LLMjacking](https://github.com/rizwancyberlock-svg/sentinel-kql-detections/blob/main/detections/cloud/aws-bedrock-model-access-or-llmjacking.yaml) | Microsoft Sentinel | Stolen keys used to enable and run models |
| [Azure OpenAI keys, new caller](https://github.com/rizwancyberlock-svg/sentinel-kql-detections/blob/main/detections/cloud/azure-openai-keys-or-deployment-new-caller.yaml) | Microsoft Sentinel | First-time key listing or deployment |
| [AI workload threat alert](https://github.com/rizwancyberlock-svg/sentinel-kql-detections/blob/main/detections/defender/ai-workload-threat-alert.yaml) | Microsoft Sentinel | Defender for Cloud AI alerts |
| [Service principal, new resource or IP](https://github.com/rizwancyberlock-svg/sentinel-kql-detections/blob/main/detections/identity/service-principal-new-resource-or-ip.yaml) | Microsoft Sentinel | An agent identity used in a new way |

## Playbooks

| Playbook | Use it when |
|---|---|
| [Prompt injection and AI data exfiltration](https://github.com/rizwancyberlock-svg/soc-triage-playbooks/blob/main/playbooks/ai/prompt-injection-ai-data-exfiltration.md) | An assistant follows outside instructions or leaks data |
| [LLMjacking](https://github.com/rizwancyberlock-svg/soc-triage-playbooks/blob/main/playbooks/ai/llmjacking-ai-resource-abuse.md) | Model use or cost jumps, or model access changes |
| [AI agent identity abuse](https://github.com/rizwancyberlock-svg/soc-triage-playbooks/blob/main/playbooks/ai/ai-agent-identity-abuse.md) | An agent or service principal acts outside its scope |
| [Deepfake and AI social engineering](https://github.com/rizwancyberlock-svg/soc-triage-playbooks/blob/main/playbooks/ai/deepfake-social-engineering-fraud.md) | A call or message asks for money, access or an MFA reset |
| [Malicious package or model](https://github.com/rizwancyberlock-svg/soc-triage-playbooks/blob/main/playbooks/ai/malicious-package-model-supply-chain.md) | A model, package or developer tool is suspect |
| [Upload to GenAI or unsanctioned apps](https://github.com/rizwancyberlock-svg/soc-triage-playbooks/blob/main/playbooks/saas/genai-unsanctioned-app-upload.md) | Company data goes to an unapproved AI service |

## The first hour of an AI incident

1. **Stop the action, keep the evidence.** Disable the tool or the agent identity before you delete anything.
2. **Save the session.** Export the prompt, sources, tool calls, approvals and output, plus the model and prompt version.
3. **Find the entry point.** Was it the user, a document, an email, a web page, a tool or memory?
4. **Remove the source.** Quarantine the document or message, and clear any memory or index entry it created.
5. **Scope it.** Search for the same content in other sessions, users and agents.
6. **Rotate.** Replace every credential the agent could reach, and not only the one you saw used.
7. **Decide on notification.** If personal data left, bring in privacy and legal early, because reporting clocks may have started.
8. **Turn it into a control.** Add a test case, a detection and a design change.

**Running the same prompt again may not repeat the behaviour.** Models vary between runs, so the saved session is your evidence.

---

Test the detections with the [AI and LLM testing guide](../penetration-testing/ai-llm.md).

Author: **Rizwan Ahmed** | [AI security index](README.md)
