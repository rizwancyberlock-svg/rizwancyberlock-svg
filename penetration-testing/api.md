# 🔌 API Penetration Testing

[Penetration testing index](README.md)

> For authorised testing only. Get written permission before you test anything you do not own.

| | |
|---|---|
| **Scope** | REST, GraphQL, SOAP and gRPC services, with or without a user interface |
| **Reference standards** | OWASP API Security Top 10 (2023) |
| **Common tools** | Postman, Burp Suite, InQL, ffuf |
| **Status** | Starter checklist, 10 core tests |

## Core tests

| ID | Test | How to test | Fails if | Done |
|---|---|---|---|---|
| PT-API-01 | **Build an inventory** | Compare the specification with gateway logs, mobile traffic and older versions | Undocumented or retired endpoints respond | ☐ |
| PT-API-02 | **Object-level authorisation** | Swap object IDs between two test users on every endpoint | Another user's object is returned | ☐ |
| PT-API-03 | **Property-level authorisation** | Send read-only fields in updates and inspect raw responses | Protected fields can be read or written | ☐ |
| PT-API-04 | **Function-level authorisation** | Call administrative operations with a standard token | The operation runs | ☐ |
| PT-API-05 | **Token validation** | Test expired tokens and tokens with the wrong audience or issuer | Any of them is accepted | ☐ |
| PT-API-06 | **Resource limits** | Raise page size, batch size and request rate in agreed steps | No ceiling exists | ☐ |
| PT-API-07 | **Sensitive business flows** | Automate a purchase, booking or sign-up at the agreed volume | Nothing separates automation from people | ☐ |
| PT-API-08 | **Server-side requests** | Supply a collaborator address to webhook and import fields | The server connects to it | ☐ |
| PT-API-09 | **Schema validation** | Send wrong types, unknown fields and deep nesting | Unhandled errors or stored junk appear | ☐ |
| PT-API-10 | **gRPC and internal APIs** | Check reflection, transport security and authentication between services | Internal calls rely on network position alone | ☐ |

## Fix and detect

| ID | How to fix it | What the SOC should see |
|---|---|---|
| PT-API-01 | Publish an inventory with an owner and retirement date | Calls to endpoints missing from the specification |
| PT-API-02 | Check ownership of every object on the server | One token reading many sequential IDs |
| PT-API-03 | Use explicit input and output schemas | Writes to privileged fields |
| PT-API-04 | Deny by default for each role | Admin routes called by ordinary clients |
| PT-API-05 | Validate every claim at each service | Signature and audience failures by client |
| PT-API-06 | Limit by client, cost and payload size | Large responses and rate spikes |
| PT-API-07 | Add device, velocity and behaviour checks | Machine-paced transactions |
| PT-API-08 | Allow-list destinations and isolate egress | New outbound hosts from API nodes |
| PT-API-09 | Reject anything outside the schema | Bursts of 4xx and 5xx from one client |
| PT-API-10 | Use mutual TLS and per-service identity | East-west calls from unexpected services |

## Related

- [Web Application](web-application.md): Part E of the web guide covers REST, GraphQL and WebSockets in more depth
- [Before you start](web-application.md#2-before-you-start): authorisation, scoping and safety rules for any test
- [Rating and reporting](web-application.md#5-rating-and-reporting): severity, finding template and report structure

---

Author: **Rizwan Ahmed**
