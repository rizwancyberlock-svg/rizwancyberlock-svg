# 🌐 Network and Infrastructure Penetration Testing

[Penetration testing index](README.md)

> For authorised testing only. Get written permission before you test anything you do not own.

| | |
|---|---|
| **Scope** | External perimeter, internal network, remote access and segmentation |
| **Reference standards** | PTES, NIST SP 800-115 |
| **Common tools** | Nmap, Nessus, testssl.sh, Wireshark |
| **Status** | Starter checklist, 9 core tests |

## Core tests

| ID | Test | How to test | Fails if | Done |
|---|---|---|---|---|
| PT-NET-01 | **Perimeter inventory** | Compare client records with scans of owned ranges and certificate data | Unknown hosts answer | ☐ |
| PT-NET-02 | **Exposed management** | Look for RDP, SSH, VPN portals, hypervisors and appliance consoles | Management is reachable from the internet or user networks | ☐ |
| PT-NET-03 | **Missing patches** | Run an authenticated scan and confirm important findings by version or safe check | A known exploited flaw is present | ☐ |
| PT-NET-04 | **Default and shared credentials** | Test vendor defaults within the attempt limit | A default or shared account works | ☐ |
| PT-NET-05 | **Segmentation** | From each zone, test which ports reach the protected zone | A path exists that policy does not allow | ☐ |
| PT-NET-06 | **Name resolution and relay exposure** | Observe LLMNR, NBT-NS and mDNS, and check SMB and LDAP signing settings | Legacy protocols are on or signing is optional | ☐ |
| PT-NET-07 | **Cleartext protocols** | Capture traffic at an approved point | Telnet, FTP, HTTP basic authentication or SNMP v1/v2c carries credentials | ☐ |
| PT-NET-08 | **Network device hardening** | Review configuration, firmware and administrator access | Unsupported firmware or weak administration | ☐ |
| PT-NET-09 | **Egress control** | Test outbound ports and DNS from a server segment to your own host | Servers can reach any destination | ☐ |

## Fix and detect

| ID | How to fix it | What the SOC should see |
|---|---|---|
| PT-NET-01 | Reconcile assets continuously | Scans seen at the perimeter, matched to the test window |
| PT-NET-02 | Use a jump host with MFA and restrict sources | Management logins from new networks |
| PT-NET-03 | Rank by exposure and known exploitation | Exploit signatures against affected assets |
| PT-NET-04 | Use unique, vaulted credentials | Built-in account logins |
| PT-NET-05 | Deny by default between zones and retest after changes | Denied flows to sensitive zones |
| PT-NET-06 | Disable legacy protocols and require signing | Unexpected hosts answering name queries |
| PT-NET-07 | Replace with encrypted versions | Use of retired protocols |
| PT-NET-08 | Apply a baseline and manage out of band | Configuration changes outside a window |
| PT-NET-09 | Allow only required destinations | New outbound destinations and unusual DNS volume |

## Related

- [Active Directory](active-directory.md): Windows domain testing continues in the Active Directory checklist
- [Before you start](web-application.md#2-before-you-start): authorisation, scoping and safety rules for any test
- [Rating and reporting](web-application.md#5-rating-and-reporting): severity, finding template and report structure

---

Author: **Rizwan Ahmed**
