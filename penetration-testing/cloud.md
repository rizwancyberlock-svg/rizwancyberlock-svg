# ☁️ Cloud Penetration Testing

[Penetration testing index](README.md)

> For authorised testing only. Get written permission before you test anything you do not own.

| | |
|---|---|
| **Scope** | AWS, Azure and Google Cloud accounts, identities, storage, workloads and pipelines |
| **Reference standards** | CIS Benchmarks, MITRE ATT&CK Cloud Matrix |
| **Common tools** | Prowler, ScoutSuite, Trivy, provider CLIs |
| **Status** | Starter checklist, 9 core tests |

## Core tests

| ID | Test | How to test | Fails if | Done |
|---|---|---|---|---|
| PT-CLD-01 | **Provider rules** | Read the provider's current testing policy and confirm account ownership | Planned techniques are not permitted | ☐ |
| PT-CLD-02 | **Public exposure** | List public storage, snapshots, images, databases and load balancers | Data or services are public without a reason | ☐ |
| PT-CLD-03 | **Identity privilege** | Review roles for wildcards, privilege escalation paths and unused rights | A low-privilege identity can gain administrator rights | ☐ |
| PT-CLD-04 | **Long-lived credentials** | List access keys and service account keys by age and last use | Old or unused keys exist | ☐ |
| PT-CLD-05 | **Metadata service** | Check whether workloads require session-based metadata access | Legacy access is allowed | ☐ |
| PT-CLD-06 | **Secrets** | Search functions, images, templates and variables | Secrets are readable by broad roles | ☐ |
| PT-CLD-07 | **Kubernetes** | Review RBAC, pod security, network policy and API server exposure | A workload can reach cluster administrator rights | ☐ |
| PT-CLD-08 | **Pipelines** | Review who can change builds, runners and deployment roles | A pull request can reach production credentials | ☐ |
| PT-CLD-09 | **Audit logging** | Check coverage across regions and accounts, and who can disable it | Logs have gaps or can be deleted by an administrator | ☐ |

## Fix and detect

| ID | How to fix it | What the SOC should see |
|---|---|---|
| PT-CLD-01 | Record permission in the rules of engagement | Test source and principal shared with the SOC |
| PT-CLD-02 | Block public access at organisation level | A resource changed to public |
| PT-CLD-03 | Use least privilege with permission boundaries | Policy attachment and role changes |
| PT-CLD-04 | Prefer federation and workload identity | Key use from a new network or region |
| PT-CLD-05 | Enforce the hardened mode everywhere | Workload credentials used outside the workload |
| PT-CLD-06 | Use a secrets manager with rotation | Bulk secret reads |
| PT-CLD-07 | Enforce admission policy and namespace isolation | Privileged pods and exec sessions |
| PT-CLD-08 | Protect branches and use short-lived deployment identity | Workflow changes followed by new role use |
| PT-CLD-09 | Send logs to a separate, locked account | Logging stopped or altered |

## Related

- [Google SecOps detections](https://github.com/rizwancyberlock-svg/open-yaral-detections) and [Sentinel detections](https://github.com/rizwancyberlock-svg/sentinel-kql-detections): rules to test against
- [Before you start](web-application.md#2-before-you-start): authorisation, scoping and safety rules for any test
- [Rating and reporting](web-application.md#5-rating-and-reporting): severity, finding template and report structure

---

Author: **Rizwan Ahmed**
