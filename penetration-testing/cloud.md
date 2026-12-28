# ☁️ Cloud Penetration Testing Guide

**112 test cases in 12 chapters. Read the whole guide on this page, or take a copy.**

[Download PDF](downloads/Cloud-Penetration-Testing-Guide.pdf) | [Download Word](downloads/Cloud-Penetration-Testing-Guide.docx?raw=true) | Previous: [Active Directory and Entra ID](active-directory.md) | [All guides](README.md) | Next: [AI and LLM](ai-llm.md)

**Author:** Rizwan Ahmed | **Version:** 1.0 | **Date:** 27 December 2026

> For authorised testing only. Get written permission before you test anything you do not own.

<details open>
<summary><b>Contents</b></summary>

- [1. About this guide](#1-about-this-guide)
- [2. Before you start](#2-before-you-start)
- [3. Method and tools](#3-method-and-tools)
- [4. Test cases](#4-test-cases)
  - [Part A. Governance and exposure](#part-a-governance-and-exposure)
    - [GOV. Accounts, organisation and rules](#gov-accounts-organisation-and-rules)
    - [EXP. Public exposure](#exp-public-exposure)
  - [Part B. Identity](#part-b-identity)
    - [IAM. Identity and privilege](#iam-identity-and-privilege)
    - [KEY. Credentials and workload identity](#key-credentials-and-workload-identity)
  - [Part C. Data and network](#part-c-data-and-network)
    - [DAT. Storage, databases and encryption](#dat-storage-databases-and-encryption)
    - [NET. Network design](#net-network-design)
  - [Part D. Workloads and delivery](#part-d-workloads-and-delivery)
    - [CMP. Virtual machines and images](#cmp-virtual-machines-and-images)
    - [SRV. Serverless and managed services](#srv-serverless-and-managed-services)
    - [K8S. Containers and Kubernetes](#k8s-containers-and-kubernetes)
    - [CIC. Pipelines and infrastructure as code](#cic-pipelines-and-infrastructure-as-code)
    - [SEC. Secrets management](#sec-secrets-management)
  - [Part E. Detection and response](#part-e-detection-and-response)
    - [LOG. Logging, detection and response](#log-logging-detection-and-response)
- [5. Rating and reporting](#5-rating-and-reporting)
- [6. Closure checklist](#6-closure-checklist)
- [7. References](#7-references)

</details>

## 1. About this guide

In cloud, a finding is usually a setting. The hard part is seeing how several ordinary settings join into a path: a public function, a broad role and a readable secret. The guide uses neutral wording so that the same test applies to AWS, Azure and Google Cloud, and it spends most of its effort on identity.

It holds **112 test cases in 12 chapters**. Each case has a stable ID, a typical severity, a procedure and a clear failure condition. Each chapter ends with the fix and with what a security operations team should see.

### How to read a test case

| Column | Meaning |
|---|---|
| ID | Reference for reports and trackers, for example `CLD-GOV-01` |
| Severity | Typical upper rating if the test fails. Rate the real finding in context |
| How to test | A safe procedure that gives a clear answer |
| Fails if | The condition that makes it a finding |
| Done | Tick when tested. Record Pass, Fail or Not applicable in your tracker |

### Chapters

| Code | Chapter | Tests |
|---|---|---|
| GOV | Accounts, organisation and rules | 9 |
| EXP | Public exposure | 10 |
| IAM | Identity and privilege | 12 |
| KEY | Credentials and workload identity | 8 |
| DAT | Storage, databases and encryption | 10 |
| NET | Network design | 9 |
| CMP | Virtual machines and images | 8 |
| SRV | Serverless and managed services | 8 |
| K8S | Containers and Kubernetes | 13 |
| CIC | Pipelines and infrastructure as code | 10 |
| SEC | Secrets management | 6 |
| LOG | Logging, detection and response | 9 |

## 2. Before you start

Get written permission that names the targets, dates, source addresses and testers. Agree emergency contacts, a way to stop at once, and how the SOC will tell the test from a real attack.

### What you need

- Read-only security audit access to every account, subscription or project in scope
- A low-privilege test identity, and one test workload in each provider
- Architecture diagrams and the infrastructure code repository
- Confirmation of the provider's current testing policy

### Scoping questions worth asking

| Area | Question |
|---|---|
| Estate | How many accounts exist, and who can create a new one? |
| Identity | Where do people sign in, and how do workloads authenticate? |
| Data | Which stores hold regulated data? |
| Delivery | Can anything reach production without a pipeline? |
| Response | Who can act in every account during an incident? |

### Rules that keep the test safe

- Prefer read-only analysis. Prove a path by policy evaluation before using it.
- Create test resources with a unique tag, and remove them at the end.
- Never use credentials found on a workload beyond confirming whose they are.
- Do not run denial of service tests or test the provider's own platform.
- Prove a flaw with the least impact possible, then stop.
- Report critical findings the same day by phone and secure message.
- If you find signs of an earlier compromise, stop, preserve what you saw and call the client contact.

## 3. Method and tools

1. **Map** the environment and confirm scope.
2. **Review** configuration and design, which finds most flaws without risk.
3. **Test** the cases below, starting with the priority chapters.
4. **Compare** your timeline with what the SOC saw.
5. **Report**, support the fix and retest.

**When time is short.** IAM, EXP, KEY and CIC come first, then K8S where clusters are used, and LOG before the end of the test.

| Purpose | Tools |
|---|---|
| Posture review | Prowler, ScoutSuite, Steampipe |
| Identity analysis | PMapper, Cloudsplaining, BloodHound for Azure |
| Kubernetes | kube-bench, Kubescape, kubeaudit |
| Infrastructure code | Checkov, Trivy, KICS |
| Secrets | Gitleaks, TruffleHog |

Tools find candidates. A person confirms findings.

## 4. Test cases

### Part A. Governance and exposure

#### GOV. Accounts, organisation and rules

*CSA CCM, CIS Foundations Benchmarks | CWE-1059*

Read each provider's current testing policy before you start. Policies differ by provider and change over time, and they usually forbid denial of service and any test against the provider's own platform.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| CLD-GOV-01 | Medium | Permission to test | Record the provider policy, account IDs and written client approval. | A planned technique or account is not covered. | ☐ |
| CLD-GOV-02 | Medium | Account inventory | List all accounts, subscriptions and projects, and compare them with billing data. | An account exists outside the organisation. | ☐ |
| CLD-GOV-03 | High | Organisation guardrails | Review service control policies, Azure Policy or organisation policies. | Risky actions are possible in every account. | ☐ |
| CLD-GOV-04 | Medium | Environment separation | Check that production, test and security tooling use separate accounts. | They share an account. | ☐ |
| CLD-GOV-05 | Medium | Tagging and ownership | Sample resources for owner and data class. | Many have neither. | ☐ |
| CLD-GOV-06 | High | Root and owner accounts | Check MFA, keys, contact details and recent use. | Root has access keys, no hardware MFA or regular use. | ☐ |
| CLD-GOV-07 | Medium | Region use | List active regions. | Resources run in unapproved or unmonitored regions. | ☐ |
| CLD-GOV-08 | Medium | Billing alerts | Check for budget and anomaly alerts. | Abuse would be noticed only on the invoice. | ☐ |
| CLD-GOV-09 | Medium | Marketplace and third-party access | List external accounts and vendors with roles. | A vendor has more access than its service needs. | ☐ |

**How to fix it**

- Place every account in one organisation, set preventive guardrails at the top, and lock down unused regions.

**What the SOC should see**

Any root use, accounts leaving the organisation and activity in a region that is normally empty.

#### EXP. Public exposure

*ATT&CK T1190, T1580 | CWE-284, CWE-200*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| CLD-EXP-01 | Critical | Object storage | Test anonymous list, read and write on each bucket and container, with a marker file for write. | Any anonymous access exists without a clear purpose. | ☐ |
| CLD-EXP-02 | Critical | Databases and caches | List public endpoints for databases, search and cache services. | One is reachable from the internet. | ☐ |
| CLD-EXP-03 | High | Snapshots and images | List shared or public disk snapshots, database snapshots and machine images. | One is public or shared with an unknown account. | ☐ |
| CLD-EXP-04 | High | Management ports | List rules that open SSH, RDP and administrative ports to any source. | Any exist. | ☐ |
| CLD-EXP-05 | High | Kubernetes API | Check public access and anonymous permissions. | The API server is open to the internet or answers anonymous requests. | ☐ |
| CLD-EXP-06 | Medium | Load balancers and functions | List public endpoints with no authentication. | An internal service is public. | ☐ |
| CLD-EXP-07 | Medium | Container registries | Check for anonymous pull and push. | Private images are readable. | ☐ |
| CLD-EXP-08 | High | Resource policies | Review storage, queue, key and function policies for wildcard principals. | An external account can use the resource. | ☐ |
| CLD-EXP-09 | Medium | Dangling DNS | Match DNS records with live resources. | A record points to a released resource. | ☐ |
| CLD-EXP-10 | Medium | Shared links and signed URLs | Review lifetime and scope of signed links. | Long-lived links expose sensitive files. | ☐ |

**How to fix it**

- Block public access at organisation level, and require an approved exception with an end date.

**What the SOC should see**

A resource changed to public, a snapshot shared outside the organisation and anonymous reads on storage.

### Part B. Identity

#### IAM. Identity and privilege

*ATT&CK T1078.004, T1098 | CWE-269, CWE-250*

Identity is the perimeter in cloud. Give this chapter the most time.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| CLD-IAM-01 | Critical | Privilege escalation paths | With read access to policies, map which identities can grant themselves more rights, for example by editing policies, passing roles or changing functions. | A low-privilege identity can become administrator. | ☐ |
| CLD-IAM-02 | High | Wildcard permissions | List policies that allow all actions or all resources. | Workloads or people hold them without need. | ☐ |
| CLD-IAM-03 | High | Unused permissions | Compare granted with used permissions over 90 days. | Large unused rights exist. | ☐ |
| CLD-IAM-04 | High | MFA for people | Check console and command line access. | A user can sign in without MFA. | ☐ |
| CLD-IAM-05 | High | Local cloud users | List users that bypass single sign-on. | Any exist beyond emergency accounts. | ☐ |
| CLD-IAM-06 | Critical | Trust policies | Review who can assume each role, including external accounts and any principal. | An unintended party can assume a role. | ☐ |
| CLD-IAM-07 | High | Confused deputy protection | Check for external IDs and source conditions on third-party roles. | They are missing. | ☐ |
| CLD-IAM-08 | High | Role chaining | Follow roles that lead to other roles. | A development role leads to production. | ☐ |
| CLD-IAM-09 | Medium | Permission boundaries | Check that teams who create roles cannot exceed their own rights. | They can create administrators. | ☐ |
| CLD-IAM-10 | High | Privileged role activation | Review standing against time-limited privilege. | Administrators are permanent. | ☐ |
| CLD-IAM-11 | Medium | Conditional access | Test privileged login from an unmanaged device and new network. | It succeeds without further checks. | ☐ |
| CLD-IAM-12 | Medium | Group and inherited access | Trace inherited rights at organisation, folder, management group and subscription level. | Broad rights are inherited unnoticed. | ☐ |

**How to fix it**

- Use single sign-on with short sessions, right-size policies from usage data, and alert on every escalation path that must remain.

**What the SOC should see**

Policy attachments, role trust changes, new administrators and role assumption by a principal that has never used the role.

#### KEY. Credentials and workload identity

*ATT&CK T1552, T1528 | CWE-798, CWE-522*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| CLD-KEY-01 | High | Long-lived keys | List user access keys and service account keys by age and last use. | Keys older than 90 days, or unused keys, exist. | ☐ |
| CLD-KEY-02 | Critical | Keys in code | Search repositories, build logs, images and wikis. | A working key is found. | ☐ |
| CLD-KEY-03 | High | Metadata service | Check whether instances require the hardened, session-based mode. | The legacy mode is accepted. | ☐ |
| CLD-KEY-04 | High | Workload identity | Check that workloads use attached identities and not static keys. | Static keys are stored on instances. | ☐ |
| CLD-KEY-05 | High | Federation conditions | Review trust between build systems and cloud roles. | Any repository or branch can assume the role. | ☐ |
| CLD-KEY-06 | Medium | Default service accounts | Review whether workloads use the default identity with broad rights. | They do. | ☐ |
| CLD-KEY-07 | Medium | Session length | Review maximum session duration for privileged roles. | Sessions last far longer than the task. | ☐ |
| CLD-KEY-08 | High | Key exposure response | Ask how a leaked key would be found and revoked. | There is no tested process. | ☐ |

**How to fix it**

- Replace static keys with federation and attached identities, and enforce the hardened metadata mode by policy.

**What the SOC should see**

Workload credentials used from outside the workload, key use from a new network, and new keys on dormant users.

### Part C. Data and network

#### DAT. Storage, databases and encryption

*ATT&CK T1530, T1537 | CWE-311, CWE-732*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| CLD-DAT-01 | High | Sensitive data location | Run or review discovery scans and compare with the data map. | Sensitive data sits in unapproved places. | ☐ |
| CLD-DAT-02 | Medium | Encryption at rest | Check each storage and database service. | Sensitive stores use no encryption, or a key the client cannot control where policy requires it. | ☐ |
| CLD-DAT-03 | High | Key policies | Review who can use, administer and delete keys. | One role can do all three, or an external account can decrypt. | ☐ |
| CLD-DAT-04 | Medium | Key rotation and deletion | Check rotation and deletion waiting periods. | Keys never rotate or can be deleted at once. | ☐ |
| CLD-DAT-05 | Medium | Encryption in transit | Check that storage and databases reject cleartext. | Cleartext connections are accepted. | ☐ |
| CLD-DAT-06 | High | Cross-account sharing | List all data shared with other accounts. | A share has no owner or purpose. | ☐ |
| CLD-DAT-07 | High | Backup separation | Check that backups sit in a separate account with deletion protection. | One compromised account can destroy data and backups. | ☐ |
| CLD-DAT-08 | Medium | Versioning and object lock | Check critical storage. | Deletion or overwrite cannot be reversed. | ☐ |
| CLD-DAT-09 | Medium | Lifecycle and retention | Compare retention with policy. | Data is kept far longer than needed. | ☐ |
| CLD-DAT-10 | High | Replication and export | Review jobs that copy data to other regions or accounts. | Data leaves approved locations. | ☐ |

**How to fix it**

- Separate key administration from key use, and copy backups to an isolated account with immutable retention.

**What the SOC should see**

Bulk object reads, snapshot sharing, key policy changes and scheduled key deletion.

#### NET. Network design

*ATT&CK T1021, T1041 | CWE-923, CWE-284*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| CLD-NET-01 | High | Security group review | List rules with broad sources and wide port ranges. | Internal services accept any source in the network. | ☐ |
| CLD-NET-02 | High | Peering and transit | Map connections among networks, accounts and data centres. | Development can reach production. | ☐ |
| CLD-NET-03 | Medium | Private endpoints | Check whether platform services are reached privately where required. | Sensitive traffic uses public endpoints. | ☐ |
| CLD-NET-04 | High | Egress | From a test workload, connect to your own host. | Workloads can reach any destination. | ☐ |
| CLD-NET-05 | Medium | Endpoint policies | Check policies on private endpoints. | They allow access to any account's storage. | ☐ |
| CLD-NET-06 | Medium | DNS | Check private zones, resolver rules and query logging. | Queries are not logged or can leave directly. | ☐ |
| CLD-NET-07 | Medium | Flow logs | Check coverage and retention. | Critical networks have none. | ☐ |
| CLD-NET-08 | Medium | WAF and DDoS coverage | List public applications without protection. | A critical application has no WAF, or its origin is exposed. | ☐ |
| CLD-NET-09 | Medium | Administrative access | Check for session-based access in place of open ports or bastions with shared keys. | Shared keys are used. | ☐ |

**How to fix it**

- Allow outbound traffic by exception, segment by environment and sensitivity, and manage hosts through identity-based session tools.

**What the SOC should see**

New peering, rules opened to any source and large transfers to unknown accounts.

### Part D. Workloads and delivery

#### CMP. Virtual machines and images

*ATT&CK T1578, T1651 | CWE-1104, CWE-732*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| CLD-CMP-01 | High | Patch state | Compare image and instance versions with current advisories. | Known exploited flaws are present. | ☐ |
| CLD-CMP-02 | Medium | Image source | Check that images come from an approved, hardened pipeline. | Unknown public images are in use. | ☐ |
| CLD-CMP-03 | High | Secrets in user data | Read start-up scripts and instance tags. | Credentials are stored there. | ☐ |
| CLD-CMP-04 | High | Remote command services | Review who can run commands on instances through the control plane. | Broad roles can run code as administrator on any machine. | ☐ |
| CLD-CMP-05 | High | Instance identity | Review rights of the role attached to each instance. | An internet-facing instance holds broad rights. | ☐ |
| CLD-CMP-06 | Medium | Disk access | Review who can snapshot and mount disks. | A low-privilege role can copy a server's disk. | ☐ |
| CLD-CMP-07 | Medium | Endpoint protection | Check agent coverage. | Cloud workloads are missing from endpoint monitoring. | ☐ |
| CLD-CMP-08 | Medium | Serial console and extensions | Check whether they are enabled and who can use them. | They offer an unmonitored route in. | ☐ |

**How to fix it**

- Rebuild from hardened images, limit remote command rights, and give each workload its own minimal identity.

**What the SOC should see**

Remote command execution, extension installs and snapshots of sensitive disks.

#### SRV. Serverless and managed services

*OWASP Serverless guidance, ATT&CK T1648 | CWE-306, CWE-250*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| CLD-SRV-01 | High | Function authentication | Call each function URL and trigger without credentials. | The function runs. | ☐ |
| CLD-SRV-02 | High | Function privilege | Review the role of each function. | Functions share one broad role. | ☐ |
| CLD-SRV-03 | High | Environment variables | Read function settings with a low-privilege role. | Secrets are visible. | ☐ |
| CLD-SRV-04 | High | Event input | Send crafted events, file names and messages from each trigger source. | Input reaches a query or command. | ☐ |
| CLD-SRV-05 | Medium | Dependencies | Scan packages and layers. | Reachable vulnerable packages are deployed. | ☐ |
| CLD-SRV-06 | Medium | Concurrency and cost limits | Check limits. | One caller can exhaust capacity or budget. | ☐ |
| CLD-SRV-07 | High | Code change rights | List who can update function code or layers. | A low-privilege identity can run code as a stronger role. | ☐ |
| CLD-SRV-08 | Medium | Queues and topics | Review publish and read permissions. | Any identity in the organisation can publish. | ☐ |

**How to fix it**

- Use one role per function, keep secrets in a secrets manager, and authenticate every trigger.

**What the SOC should see**

Function code changes outside a pipeline, new function URLs and unusual run counts.

#### K8S. Containers and Kubernetes

*OWASP Kubernetes Top 10 (2025), CIS Kubernetes Benchmark | CWE-250, CWE-276, CWE-522*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| CLD-K8S-01 | Critical | Cluster administrator binding | List subjects bound to cluster administrator and to wildcards. | A workload, broad group or anonymous user is included. | ☐ |
| CLD-K8S-02 | High | Escalating verbs | List who can create pods, read secrets, bind roles, impersonate and use exec. | Ordinary developers can gain cluster control. | ☐ |
| CLD-K8S-03 | High | Workload settings | Look for privileged containers, host namespaces, host paths, added capabilities and root users. | Any exist without an approved exception. | ☐ |
| CLD-K8S-04 | High | Admission policy | Submit a harmless non-compliant pod in a test namespace. | The cluster accepts it. | ☐ |
| CLD-K8S-05 | High | Secrets | Review how secrets are stored, encrypted and mounted. | Secrets are unencrypted at rest or readable across namespaces. | ☐ |
| CLD-K8S-06 | High | Network policy | From a test pod, connect to other namespaces and the control plane. | No restriction applies. | ☐ |
| CLD-K8S-07 | High | Service account tokens | Check automatic mounting and rights. | Pods hold tokens they do not need. | ☐ |
| CLD-K8S-08 | Critical | Cluster to cloud | From a test pod, check whether the node identity or metadata service is reachable. | A pod can use the node's cloud rights. | ☐ |
| CLD-K8S-09 | Medium | Component exposure | Check dashboard, kubelet, etcd and metrics exposure. | Any answers without authentication. | ☐ |
| CLD-K8S-10 | Medium | Version and nodes | Check control plane, node and add-on versions. | They are out of support. | ☐ |
| CLD-K8S-11 | High | Image provenance | Check registries, scanning and signatures. | Any image from anywhere can run. | ☐ |
| CLD-K8S-12 | High | Audit logging | Check audit policy and delivery to the SIEM. | Exec, secret reads and role changes are not recorded. | ☐ |
| CLD-K8S-13 | Medium | Namespace isolation | Review whether tenants share a cluster safely. | Separation relies on naming alone. | ☐ |

**How to fix it**

- Enforce the restricted pod security level, default-deny network policy and signed images through admission control.

**What the SOC should see**

Exec into pods, secret listing, new privileged pods, role bindings and anonymous API requests.

#### CIC. Pipelines and infrastructure as code

*OWASP CI/CD Top 10, ATT&CK T1195 | CWE-829, CWE-494, CWE-732*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| CLD-CIC-01 | Critical | Pipeline access to production | Trace what a pull request from an ordinary developer can run and reach. | Unreviewed code can use production credentials. | ☐ |
| CLD-CIC-02 | High | Branch protection | Check review, status checks and bypass rights. | An administrator or bot can push straight to production. | ☐ |
| CLD-CIC-03 | High | Secrets in pipelines | Review variables, logs and artefacts. | Secrets are printed or available to all jobs. | ☐ |
| CLD-CIC-04 | High | Runner isolation | Check whether shared runners keep state and who can use them. | One project can affect another. | ☐ |
| CLD-CIC-05 | High | Third-party actions and plugins | Check that they are pinned to a fixed revision. | They follow a changeable tag. | ☐ |
| CLD-CIC-06 | Medium | Infrastructure code scanning | Submit a harmless insecure change in a test branch. | No check fails. | ☐ |
| CLD-CIC-07 | High | State files | Review access to infrastructure state. | State holding secrets is widely readable. | ☐ |
| CLD-CIC-08 | Medium | Drift | Compare deployed resources with code. | Manual changes go unnoticed. | ☐ |
| CLD-CIC-09 | High | Artefact integrity | Check signing and verification before deployment. | Unsigned or altered artefacts deploy. | ☐ |
| CLD-CIC-10 | Medium | Pipeline administrators | List administrators of source, build and registry tools. | The list is long or includes leavers. | ☐ |

**How to fix it**

- Give each pipeline a short-lived, narrowly scoped identity, require review for workflow changes, and verify signatures at deployment.

**What the SOC should see**

Workflow file changes followed by new role use, runner registration and secrets read by unusual jobs.

#### SEC. Secrets management

*ATT&CK T1555.006 | CWE-522, CWE-798*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| CLD-SEC-01 | High | Read access | List identities that can read each secret. | Broad roles can read production secrets. | ☐ |
| CLD-SEC-02 | Medium | Rotation | Check rotation dates and whether rotation is tested. | Secrets never rotate. | ☐ |
| CLD-SEC-03 | High | Secrets outside the vault | Search configuration, parameter stores, tickets and chat exports in scope. | Working secrets are found. | ☐ |
| CLD-SEC-04 | Medium | Versioning and deletion | Check recovery settings. | A secret can be destroyed permanently in one step. | ☐ |
| CLD-SEC-05 | Medium | Access logging | Read a decoy secret. | No alert is raised. | ☐ |
| CLD-SEC-06 | Medium | Separation by environment | Compare development and production secrets. | The same secret is used in both. | ☐ |

**How to fix it**

- Give each workload access to only its own secrets, rotate automatically, and plant decoy secrets.

**What the SOC should see**

Bulk secret reads, first-time access to a secret and any access to a decoy.

### Part E. Detection and response

#### LOG. Logging, detection and response

*CIS Foundations Benchmarks, ATT&CK T1562.008 | CWE-778*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| CLD-LOG-01 | High | Control plane logging | Check that audit logs cover all accounts and regions. | Any account or region is missing. | ☐ |
| CLD-LOG-02 | High | Data access logging | Check logs for sensitive storage, keys and secrets. | Reads are not recorded. | ☐ |
| CLD-LOG-03 | Critical | Log protection | Check who can stop, change or delete logging. | An account administrator can erase the evidence. | ☐ |
| CLD-LOG-04 | Medium | Delivery to the SIEM | Measure delay and completeness. | Logs arrive late or incomplete. | ☐ |
| CLD-LOG-05 | High | Native threat detection | Check that provider detection services are on in every account and region. | Coverage has gaps. | ☐ |
| CLD-LOG-06 | High | Detection test | Perform agreed safe actions: create a key, open a port, share a test snapshot and read a decoy secret. | No alert follows. | ☐ |
| CLD-LOG-07 | Medium | Response access | Check that responders have break-glass roles in every account. | They would need to request access during an incident. | ☐ |
| CLD-LOG-08 | Medium | Isolation | Ask the team to isolate a test instance and disable a test identity. | The process is slow or untested. | ☐ |
| CLD-LOG-09 | Medium | Evidence capture | Check the ability to snapshot disks, memory and logs for a short-lived workload. | Evidence disappears with the workload. | ☐ |

**How to fix it**

- Send logs to a separate security account with locked retention, and test detections after each major change.

**What the SOC should see**

Logging stopped or changed, detection services disabled and guardrail policies removed. These should page someone.

## 5. Rating and reporting

Score with CVSS where it fits, then adjust for context and say why.

| Rating | Meaning | Suggested target to fix |
|---|---|---|
| Critical | Direct loss of money, mass data exposure or full takeover with little effort | Immediate mitigation, fix within 7 days |
| High | Serious impact on some users, systems or data | 30 days |
| Medium | Limited impact, or useful mainly as part of a chain | 90 days |
| Low | Minor exposure or a missing defensive layer | Next planned release |

Use the client's own targets where they exist.

### Worked example

| Field | Content |
|---|---|
| Title | A pull request from any developer can obtain production administrator rights |
| Reference | CLD-CIC-01, CLD-KEY-05, CWE-829 |
| Severity | Critical. No review is needed before the job runs |
| Description | The build job runs on unreviewed pull requests, and the cloud role trusts every branch of the repository. |
| Recommendation | Limit the trust condition to the protected branch and environment, and require approval before jobs run on outside changes. |
| Detection | No alert. Suggested rule: production deployment role assumed by a workflow outside the main branch. |

The example is fictional and shows the level of detail to aim for.

## 6. Closure checklist

- [ ] Every test case is marked Pass, Fail or Not applicable, with a reason for the last
- [ ] Critical and high findings were confirmed by a second tester
- [ ] Test accounts, data, credentials and resources have been removed
- [ ] The SOC received the test timeline and source addresses
- [ ] Missed detections have an owner and a target date
- [ ] Fixes were retested, including obvious variations
- [ ] Residual risk was accepted in writing by someone with the authority to do so
- [ ] Evidence was deleted or archived as agreed

## 7. References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
- [MITRE ATT&CK Cloud Matrix](https://attack.mitre.org/matrices/enterprise/cloud/)
- [OWASP Kubernetes Top Ten](https://owasp.org/www-project-kubernetes-top-ten/)
- [OWASP Top 10 CI/CD Security Risks](https://owasp.org/www-project-top-10-ci-cd-security-risks/)
- [CSA Cloud Controls Matrix](https://cloudsecurityalliance.org/research/cloud-controls-matrix)

Framework and CWE references in each chapter are the closest common match. Choose the most specific one for each finding.

**Use.** For authorised security testing and education only. The author accepts no liability for misuse or for damage caused by testing without permission.

## Related

- [Google SecOps detections](https://github.com/rizwancyberlock-svg/open-yaral-detections) and [Sentinel detections](https://github.com/rizwancyberlock-svg/sentinel-kql-detections): rules to test against
- [SOC triage playbooks](https://github.com/rizwancyberlock-svg/soc-triage-playbooks): how to investigate what these tests should raise

---

Previous: [Active Directory and Entra ID](active-directory.md) | [All guides](README.md) | Next: [AI and LLM](ai-llm.md)
