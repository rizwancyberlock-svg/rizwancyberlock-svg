# 📱 Mobile Application Penetration Testing

[Penetration testing index](README.md)

> For authorised testing only. Get written permission before you test anything you do not own.

| | |
|---|---|
| **Scope** | Android and iOS applications and the APIs behind them |
| **Reference standards** | OWASP MASVS and MASTG |
| **Common tools** | MobSF, jadx, apktool, Frida, Burp Suite |
| **Status** | Starter checklist, 9 core tests |

## Core tests

| ID | Test | How to test | Fails if | Done |
|---|---|---|---|---|
| PT-MOB-01 | **Hard-coded secrets** | Unpack the application and search code, resources and libraries | Keys with server-side privilege are present | ☐ |
| PT-MOB-02 | **Local storage** | Use the application, then inspect preferences, databases, caches and backups on a test device | Tokens or personal data are stored unprotected | ☐ |
| PT-MOB-03 | **Transport security** | Proxy traffic with an untrusted certificate, then with a trusted one | Invalid certificates are accepted | ☐ |
| PT-MOB-04 | **Exported components** | List activities, services, receivers and URL schemes, then call them from a test application | A component runs without permission checks | ☐ |
| PT-MOB-05 | **Deep links** | Open links with altered parameters | A link triggers a sensitive action or loads foreign content | ☐ |
| PT-MOB-06 | **WebViews** | Review JavaScript bridges, file access and loaded origins | Untrusted content can reach native functions | ☐ |
| PT-MOB-07 | **Biometric login** | Check whether success releases a hardware-backed key or only returns true | The check exists only in the interface | ☐ |
| PT-MOB-08 | **Data leakage** | Check logs, clipboard, screenshots, notifications and third-party SDK traffic | Sensitive data leaves the application | ☐ |
| PT-MOB-09 | **Tamper resistance** | Run a modified build on a test device | The server cannot distinguish it from the original | ☐ |

## Fix and detect

| ID | How to fix it | What the SOC should see |
|---|---|---|
| PT-MOB-01 | Keep secrets on the server and rotate exposed keys | Known application keys used from unusual clients |
| PT-MOB-02 | Use the platform keystore and exclude data from backups | Not visible centrally, so rely on build checks |
| PT-MOB-03 | Use platform validation, and pin where the risk justifies it | TLS failures reported by the application |
| PT-MOB-04 | Export only what is needed and check the caller | Unexpected deep link parameters at the API |
| PT-MOB-05 | Use verified links and validate every parameter | Sensitive actions with no preceding navigation |
| PT-MOB-06 | Restrict origins and remove unused bridges | Content loaded from unknown domains |
| PT-MOB-07 | Bind authentication to a keystore key | New device use without step-up |
| PT-MOB-08 | Mask sensitive screens and review every SDK | Outbound SDK traffic holding identifiers |
| PT-MOB-09 | Use platform attestation, checked by the server | Attestation failures by version |

## Related

- [API](api.md): Test the back end with the API checklist
- [Before you start](web-application.md#2-before-you-start): authorisation, scoping and safety rules for any test
- [Rating and reporting](web-application.md#5-rating-and-reporting): severity, finding template and report structure

---

Author: **Rizwan Ahmed**
