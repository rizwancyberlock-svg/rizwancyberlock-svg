# 🧪 Languages and Frameworks

What I use to write detections, automate work and describe attacker behaviour, with a small example of each.

**Jump to:** [YARA-L 2.0](#yara-l-20) · [KQL](#kql) · [SPL](#spl) · [Python](#python) · [MITRE ATT&CK](#mitre-attck) · [GitHub Actions](#github-actions)

[Back to profile](https://github.com/rizwancyberlock-svg) | [Security platforms](security-platforms.md)

---

## YARA-L 2.0

**What it is.** The detection language of Google Security Operations. It is made for log events in the Unified Data Model, unlike classic YARA, which looks inside files.

**Key features**
- Single-event and multi-event rules
- Correlation across users, hosts and time windows
- Reference lists, entity context and risk scores

**How it works.** A rule has sections. *Events* says what to look for, *match* groups it by a field and time window, *condition* sets the threshold, and *outcome* adds context to the alert.

```text
rule many_failed_logins {
  meta:
    severity = "MEDIUM"
  events:
    $e.metadata.event_type = "USER_LOGIN"
    $e.security_result.action = "BLOCK"
    $e.target.user.userid = $user
  match:
    $user over 10m
  condition:
    #e > 20
}
```

**Use cases.** Brute force, impossible travel, rare process chains, data exfiltration, and any behaviour that needs several events to prove.

**Why teams choose it.** Rules are readable, they can be versioned like code, and one rule covers every log source that is mapped to UDM.

**How it helps defend.** It turns a hunting idea into a permanent detection. See my [open YARA-L library](https://github.com/rizwancyberlock-svg/open-yaral-detections).

---

## KQL

**What it is.** Kusto Query Language, the query language of Microsoft Sentinel, Defender XDR and Azure Monitor.

**Key features**
- Pipe-based syntax that reads from top to bottom
- Strong time series, join and summarise functions
- The same skill works for detection, hunting and reporting

**How it works.** A query starts with a table and passes rows through steps that filter, shape and count them.

```kusto
SigninLogs
| where TimeGenerated > ago(1h)
| where ResultType != "0"
| summarize Failures = count(), Users = dcount(UserPrincipalName) by IPAddress
| where Users > 10
```

**Use cases.** Password spray, risky sign-ins, mailbox rule abuse, cloud changes, and SOC dashboards.

**Why teams choose it.** Quick to learn, fast on large data, and used across the Microsoft security stack.

**How it helps defend.** One query can be a hunt today and a scheduled alert tomorrow. See my [Sentinel detections](https://github.com/rizwancyberlock-svg/sentinel-kql-detections).

---

## SPL

**What it is.** Search Processing Language, used to search and analyse machine data in Splunk. I use it mainly when translating detections between SIEMs.

**Key features**
- Pipe-based commands for filtering, statistics and correlation
- Works on raw text as well as parsed fields
- Accelerated searches through data models

**How it works.** A base search selects events, and each command after a pipe changes the result.

```text
index=auth action=failure
| stats count dc(user) AS users BY src_ip
| where users > 10
```

**Use cases.** Correlation searches, reports, investigation, and migration of rules to another SIEM.

**Why teams choose it.** It is flexible with untidy data and has years of public examples.

**How it helps defend.** Knowing it lets a team carry proven detections across a migration. See [rosetta-siem](https://github.com/rizwancyberlock-svg/rosetta-siem).

---

## Python

**What it is.** A general-purpose language and the usual choice for security automation.

**Key features**
- Clear syntax and a large set of libraries
- Good support for APIs, files and data work
- Runs almost anywhere, from a laptop to a cloud function

**How it works in security.** A script collects data from an API or file, checks or enriches it, then sends the result to a case, report or another tool.

```python
def is_spray(events, min_users=10):
    """Return source addresses that failed against many users."""
    seen = {}
    for e in events:
        if e["result"] == "failure":
            seen.setdefault(e["src_ip"], set()).add(e["user"])
    return [ip for ip, users in seen.items() if len(users) >= min_users]
```

**Use cases.** Alert enrichment, SOAR actions, log parsing, rule validation, and report generation.

**Why teams choose it.** Fast to write, easy to review, and supported by most security products.

**How it helps defend.** It removes repeated manual work, so analysts spend time on decisions and response is quicker and more consistent.

---

## MITRE ATT&CK

**What it is.** A public knowledge base of how real attackers behave, arranged as tactics (the goal) and techniques (the method).

**Key features**
- Covers enterprise, cloud, mobile and industrial systems
- Links techniques with groups, software, data sources and mitigations
- Gives red teams, blue teams and management one shared vocabulary

**How it works.** Each detection or finding is mapped to a technique ID. The map then shows what is covered, what is not, and which gap matters most.

| Tactic | Example technique | What to look for |
|---|---|---|
| Initial Access | T1566 Phishing | Risky attachment or link opened |
| Credential Access | T1110 Brute Force | Many failures, then a success |
| Lateral Movement | T1021 Remote Services | New administrator logins between hosts |
| Exfiltration | T1567 Over Web Service | Large upload to a new site |

**Use cases.** Detection coverage, threat hunting, purple team exercises, incident reports, and product evaluation.

**Why teams choose it.** It is free, vendor neutral and based on observed attacks.

**How it helps defend.** It moves attention from indicators that change daily to behaviour that attackers find hard to change. Coverage is a guide, though, and a mapped rule is only useful once it has been tested.

---

## GitHub Actions

**What it is.** Automation built into GitHub. It runs jobs when code changes, on a schedule or on request.

**Key features**
- Workflows kept as YAML next to the code
- Hosted and self-hosted runners
- Reusable actions, approvals and protected environments

**How it works.** An event such as a pull request starts a workflow. Jobs run on a runner, and their result can block or allow the change.

```yaml
name: validate-rules
on: [pull_request]
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: python tools/check_rules.py rules/
```

**Use cases.** Detection-as-code, rule syntax checks, documentation builds, secret scanning, and scheduled reports.

**Why teams choose it.** No separate build server, close to the code, and easy to audit.

**How it helps defend.** A broken or untested detection cannot reach production unnoticed. Protect the pipeline too: use read-only permissions by default, pin third-party actions, and keep secrets out of pull request jobs.

---

**References:** [YARA-L 2.0](https://docs.cloud.google.com/chronicle/docs/detection/yara-l-2-0-overview) · [KQL](https://learn.microsoft.com/kusto/query/) · [Python](https://docs.python.org/3/) · [MITRE ATT&CK](https://attack.mitre.org/) · [GitHub Actions](https://docs.github.com/actions)

Examples are simplified for learning. Tune thresholds and test them on your own data before use.

Author: **Rizwan Ahmed** | [Back to profile](https://github.com/rizwancyberlock-svg)
