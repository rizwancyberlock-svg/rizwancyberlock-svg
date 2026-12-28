# 🔌 API Penetration Testing Guide

**116 test cases in 14 chapters. Read the whole guide on this page, or take a copy.**

[Download PDF](downloads/API-Penetration-Testing-Guide.pdf) | [Download Word](downloads/API-Penetration-Testing-Guide.docx?raw=true) | Previous: [Web application](web-application.md) | [All guides](README.md) | Next: [Mobile](mobile.md)

**Author:** Rizwan Ahmed | **Version:** 1.0 | **Date:** 27 December 2026

> For authorised testing only. Get written permission before you test anything you do not own.

<details open>
<summary><b>Contents</b></summary>

- [1. About this guide](#1-about-this-guide)
- [2. Before you start](#2-before-you-start)
- [3. Method and tools](#3-method-and-tools)
- [4. Test cases](#4-test-cases)
  - [Part A. Discovery and design](#part-a-discovery-and-design)
    - [INV. Inventory and documentation](#inv-inventory-and-documentation)
    - [GWY. Gateway, transport and configuration](#gwy-gateway-transport-and-configuration)
  - [Part B. Identity and access](#part-b-identity-and-access)
    - [AUTH. Authentication](#auth-authentication)
    - [OBJ. Object-level authorisation](#obj-object-level-authorisation)
    - [PRP. Property-level authorisation](#prp-property-level-authorisation)
    - [FUN. Function-level authorisation](#fun-function-level-authorisation)
  - [Part C. Input, consumption and logic](#part-c-input-consumption-and-logic)
    - [INP. Input handling and injection](#inp-input-handling-and-injection)
    - [RES. Resource consumption](#res-resource-consumption)
    - [BIZ. Sensitive business flows](#biz-sensitive-business-flows)
    - [EGR. Server-side requests and third-party APIs](#egr-server-side-requests-and-third-party-apis)
  - [Part D. Protocol-specific testing](#part-d-protocol-specific-testing)
    - [GQL. GraphQL](#gql-graphql)
    - [RPC. gRPC and SOAP](#rpc-grpc-and-soap)
    - [EVT. Event-driven and streaming APIs](#evt-event-driven-and-streaming-apis)
    - [LGA. Logging and detection](#lga-logging-and-detection)
- [5. Rating and reporting](#5-rating-and-reporting)
- [6. Closure checklist](#6-closure-checklist)
- [7. References](#7-references)

</details>

## 1. About this guide

APIs carry most business traffic and have no interface to hide behind. The serious flaws are rarely exotic. They are missing checks on who may see which object, which field and which function, repeated across hundreds of endpoints. This guide follows that reality and gives authorisation three chapters of its own.

It holds **116 test cases in 14 chapters**. Each case has a stable ID, a typical severity, a procedure and a clear failure condition. Each chapter ends with the fix and with what a security operations team should see.

### How to read a test case

| Column | Meaning |
|---|---|
| ID | Reference for reports and trackers, for example `API-INV-01` |
| Severity | Typical upper rating if the test fails. Rate the real finding in context |
| How to test | A safe procedure that gives a clear answer |
| Fails if | The condition that makes it a finding |
| Done | Tick when tested. Record Pass, Fail or Not applicable in your tracker |

### Chapters

| Code | Chapter | Tests |
|---|---|---|
| INV | Inventory and documentation | 9 |
| GWY | Gateway, transport and configuration | 10 |
| AUTH | Authentication | 11 |
| OBJ | Object-level authorisation | 10 |
| PRP | Property-level authorisation | 8 |
| FUN | Function-level authorisation | 7 |
| INP | Input handling and injection | 11 |
| RES | Resource consumption | 9 |
| BIZ | Sensitive business flows | 8 |
| EGR | Server-side requests and third-party APIs | 7 |
| GQL | GraphQL | 7 |
| RPC | gRPC and SOAP | 8 |
| EVT | Event-driven and streaming APIs | 6 |
| LGA | Logging and detection | 5 |

## 2. Before you start

Get written permission that names the targets, dates, source addresses and testers. Agree emergency contacts, a way to stop at once, and how the SOC will tell the test from a real attack.

### What you need

- The current specification or collection for each API, and gateway logs for comparison
- Two users in each role and in two tenants, plus one client credential for each integration type
- Test keys for paid services such as SMS and email, with a spending cap
- A list of partner and internal consumers who could be affected

### Scoping questions worth asking

| Area | Question |
|---|---|
| Consumers | Who calls each API: browser, mobile, partner, internal service or batch job? |
| Authentication | Which methods are used, and who issues and revokes the credentials? |
| Tenancy | How is one customer separated from another, and where is that checked? |
| Versions | Which versions are live, and which are meant to be retired? |
| Limits | What are the documented rate, size and cost limits? |

### Rules that keep the test safe

- Use disposable records for every write and delete test.
- Raise load in small agreed steps. One slow request is enough to show a missing limit.
- Tell partners before testing shared endpoints or webhooks.
- Prove a flaw with the least impact possible, then stop.
- Report critical findings the same day by phone and secure message.
- If you find signs of an earlier compromise, stop, preserve what you saw and call the client contact.

## 3. Method and tools

1. **Map** the environment and confirm scope.
2. **Review** configuration and design, which finds most flaws without risk.
3. **Test** the cases below, starting with the priority chapters.
4. **Compare** your timeline with what the SOC saw.
5. **Report**, support the fix and retest.

**When time is short.** OBJ, FUN and AUTH come first, then PRP, BIZ and INP. Leave header and documentation checks until those are done.

| Purpose | Tools |
|---|---|
| Proxy and clients | Burp Suite, OWASP ZAP, Postman, Bruno, grpcurl |
| Discovery | Kiterunner, ffuf, Arjun, Akto or gateway logs |
| Authorisation testing | Autorize, AuthMatrix |
| GraphQL | InQL, GraphQL Voyager |
| Schema testing | Schemathesis, RESTler |

Tools find candidates. A person confirms findings.

## 4. Test cases

### Part A. Discovery and design

#### INV. Inventory and documentation

*OWASP API9:2023 | CWE-1059, CWE-200*

You cannot protect an API that nobody knows is running. Build your own list first, then compare it with the client's. The gap between the two is usually the first finding.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| API-INV-01 | Medium | Specification against reality | Collect OpenAPI, WSDL, GraphQL schema and proto files, then compare them with gateway logs and proxied client traffic. | Live endpoints are missing from the specification. | ☐ |
| API-INV-02 | High | Retired versions | Replace the version in path, header and media type with older and newer values, such as v1, beta and internal. | An old version responds with weaker controls. | ☐ |
| API-INV-03 | Medium | Hidden hosts | Search certificate logs, DNS, mobile apps and JavaScript for other API hosts, including staging and partner gateways. | A non-production host is public or serves production data. | ☐ |
| API-INV-04 | Medium | Exposed documentation | Request common documentation paths and consoles without a session. | Internal operations or a live test console are public. | ☐ |
| API-INV-05 | Medium | Undocumented parameters | Fuzz for extra query, body and header fields on each endpoint and watch for changes in behaviour. | A hidden field alters data scope, price or privilege. | ☐ |
| API-INV-06 | Medium | Undocumented methods | Send every HTTP verb to each resource, along with method override headers. | An unlisted verb works. | ☐ |
| API-INV-07 | Low | Sample data in documents | Read examples in specifications, collections and developer portals. | Real keys, tokens or personal data appear. | ☐ |
| API-INV-08 | High | Public collections | Search public API workspaces and code repositories for the client's hosts. | Working credentials or internal collections are public. | ☐ |
| API-INV-09 | Medium | Data classification | Map which endpoints return personal, financial or health data, and to whom. | Nobody can say which endpoints carry regulated data. | ☐ |

**How to fix it**

- Publish from one gateway, generate the inventory from traffic as well as from code, and give each version an owner and a retirement date.
- Run a contract check in the pipeline so an endpoint cannot ship without a specification.

**What the SOC should see**

Requests to paths that are not in the specification, and traffic to versions past their retirement date.

#### GWY. Gateway, transport and configuration

*OWASP API8:2023 | CWE-1188, CWE-319, CWE-942*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| API-GWY-01 | High | Gateway bypass | Call the back-end service directly by address, internal host name or alternate port. | The service answers without passing the gateway. | ☐ |
| API-GWY-02 | High | Trusted headers | Send identity headers that the gateway normally adds, such as user ID, role or client certificate subject. | The service trusts them from an outside caller. | ☐ |
| API-GWY-03 | Medium | TLS | Check protocol versions, ciphers, certificate chain and plain HTTP on every API host. | Weak TLS or cleartext is accepted. | ☐ |
| API-GWY-04 | High | Mutual TLS | Connect without a certificate, with a self-signed one, and with a valid one that belongs to another client. | The connection succeeds, or identity is not tied to the certificate. | ☐ |
| API-GWY-05 | High | CORS | Send foreign, null and lookalike origins to authenticated endpoints. | The origin is reflected with credentials allowed. | ☐ |
| API-GWY-06 | Medium | Error detail | Send malformed JSON, wrong types, oversized values and unknown content types. | Stack traces, queries, host names or versions are returned. | ☐ |
| API-GWY-07 | Medium | Debug and management endpoints | Look for health, metrics, trace, environment and admin routes. | They disclose configuration or allow changes without authentication. | ☐ |
| API-GWY-08 | Medium | Path normalisation | Compare encoded slashes, dot segments, double slashes, trailing characters and letter case at the gateway and the service. | The two disagree and a protected route opens. | ☐ |
| API-GWY-09 | Medium | Response headers and caching | Check content type, `nosniff` and `Cache-Control` on sensitive responses. | Private responses can be cached or read as HTML. | ☐ |
| API-GWY-10 | Medium | Unused features | Look for enabled verbs, content types and plugins that nobody needs. | Extra attack surface is live without a purpose. | ☐ |

**How to fix it**

- Accept traffic at the service only from the gateway, authenticated by mutual TLS or a signed token, and strip inbound identity headers at the edge.

**What the SOC should see**

Service traffic that has no matching gateway log entry, and inbound requests that carry internal identity headers.

### Part B. Identity and access

#### AUTH. Authentication

*OWASP API2:2023 | CWE-287, CWE-307, CWE-798*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| API-AUTH-01 | Critical | Missing authentication | Replay every request with credentials removed, blank and malformed. | Any protected endpoint responds normally. | ☐ |
| API-AUTH-02 | High | Token validation | Present tokens that are expired, not yet valid, altered, or issued for another audience, issuer or environment. | Any of them is accepted. | ☐ |
| API-AUTH-03 | Critical | Signature handling | Change a claim without re-signing, remove the signature, and switch the algorithm on a test token. | The altered token works. | ☐ |
| API-AUTH-04 | High | Token type confusion | Send an ID token or refresh token where an access token belongs. | The API accepts it. | ☐ |
| API-AUTH-05 | High | Login throttling | Send repeated failures to login, OTP and token endpoints up to the agreed cap, then vary client-controlled headers. | No limit applies, or it can be reset by the caller. | ☐ |
| API-AUTH-06 | High | API keys as the only control | Find where keys are issued and used. Try one from a different source and for a different operation. | A single static key grants access to user data from anywhere. | ☐ |
| API-AUTH-07 | Medium | Keys in the wrong place | Look for keys and tokens in URLs, logs, client code and error messages. | Credentials are exposed to people or systems that should not have them. | ☐ |
| API-AUTH-08 | High | Client credentials flow | Review which services hold secrets, the scopes they have, and how secrets rotate. | One shared secret serves many services with broad scope. | ☐ |
| API-AUTH-09 | Medium | Revocation | Use a token after logout, password change, key deletion and user disablement. | Access continues well beyond the event. | ☐ |
| API-AUTH-10 | Medium | Refresh token handling | Reuse a refresh token after it has been rotated. | Both old and new tokens work and no alert is raised. | ☐ |
| API-AUTH-11 | High | Machine identity lifecycle | List service accounts and keys with no owner or recent use. | Orphaned identities still work. | ☐ |

**How to fix it**

- Validate signature, issuer, audience, expiry and token type in one shared library, with the algorithm fixed on the server.
- Replace static keys with short-lived tokens bound to a client certificate or proof-of-possession key.

**What the SOC should see**

Signature or audience failures by client, one credential used from several networks, and token requests outside a service's usual pattern.

#### OBJ. Object-level authorisation

*OWASP API1:2023 | CWE-639, CWE-862*

This is the most common serious API flaw. Use two users in each of two tenants and test every endpoint that takes an identifier. Reading the code or the resolver helps you find paths that traffic does not show.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| API-OBJ-01 | Critical | Read another user's object | Swap the identifier in path, query, body, header and cookie. | The other user's object is returned. | ☐ |
| API-OBJ-02 | Critical | Change another user's object | Repeat with PUT, PATCH and DELETE on disposable test data. | The object is modified or removed. | ☐ |
| API-OBJ-03 | Critical | Cross-tenant access | Use tenant A's token with tenant B's object and tenant identifiers. | Data crosses the tenant boundary. | ☐ |
| API-OBJ-04 | High | Identifier variants | Try arrays, wildcards, nested objects, duplicated parameters, numeric strings and encoded values. | A variant passes the check that the plain value fails. | ☐ |
| API-OBJ-05 | High | Mismatched identifiers | Put your own ID in one position and the victim's in another, such as path against body. | The check reads one value and the action uses the other. | ☐ |
| API-OBJ-06 | High | Indirect references | Test file names, export IDs, invoice numbers and message IDs, not only primary keys. | A secondary reference has no ownership check. | ☐ |
| API-OBJ-07 | High | Lists, search and filters | Widen filters, remove the owner filter and sort by fields that are not shown. | Results include other users' records. | ☐ |
| API-OBJ-08 | Medium | Existence disclosure | Compare responses for objects that exist but are forbidden and objects that do not exist. | The difference reveals valid identifiers. | ☐ |
| API-OBJ-09 | High | Bulk and batch endpoints | Mix your own and other users' identifiers in one batch. | The batch is authorised on its first item only. | ☐ |
| API-OBJ-10 | High | Background jobs | Start an export or report that runs later with service rights. | The job returns data the requester could not read directly. | ☐ |

**How to fix it**

- Check ownership in the data access layer for every object, using the identity from the token.
- Add automated tests that call each endpoint with the wrong user and expect a denial.

**What the SOC should see**

One token touching many object IDs in sequence, a high ratio of 403 and 404 responses, and access to several tenants from one identity.

#### PRP. Property-level authorisation

*OWASP API3:2023 | CWE-213, CWE-915*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| API-PRP-01 | High | Excessive response data | Compare the raw response with what the client shows, for each role. | Sensitive fields are sent and hidden only in the interface. | ☐ |
| API-PRP-02 | High | Mass assignment on create | Add fields such as role, status, balance, owner and tenant to creation requests. | The server stores them. | ☐ |
| API-PRP-03 | High | Mass assignment on update | Send the complete read model back with protected fields changed. | A protected field changes. | ☐ |
| API-PRP-04 | Medium | Nested and array properties | Repeat inside nested objects and lists. | Checks apply only at the top level. | ☐ |
| API-PRP-05 | High | Field selection | Request extra fields through parameters such as fields, expand and include. | Restricted fields or related objects are returned. | ☐ |
| API-PRP-06 | Medium | Merge and patch formats | Use JSON Patch and merge patch where supported, targeting protected paths. | The patch bypasses field rules. | ☐ |
| API-PRP-07 | Medium | Errors that echo data | Trigger validation errors on protected fields. | The current or expected value is revealed. | ☐ |
| API-PRP-08 | Medium | Write-only fields | Check that passwords, secrets and full card numbers never appear in any response. | A write-only value can be read back. | ☐ |

**How to fix it**

- Define separate input and output models for each role, and reject unknown properties.

**What the SOC should see**

Requests containing privileged field names from ordinary clients.

#### FUN. Function-level authorisation

*OWASP API5:2023 | CWE-285, CWE-863*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| API-FUN-01 | Critical | Administrative operations | Replay each administrator call with a standard user's token. | The operation runs. | ☐ |
| API-FUN-02 | High | Guessable admin routes | Derive admin paths from naming patterns, then test each. | An unlinked admin route is open to standard users. | ☐ |
| API-FUN-03 | High | Verb change | Where a role can read, try to create, change and delete. | Only the read verb is checked. | ☐ |
| API-FUN-04 | High | Scope enforcement | Use a token with narrow scope on operations outside it. | Scope is recorded in the token but never enforced. | ☐ |
| API-FUN-05 | High | Partner and internal roles | Call partner operations with customer tokens and the reverse. | Audience separation is missing. | ☐ |
| API-FUN-06 | Medium | Feature flags | Call operations for features that are not enabled for the account. | The flag hides the button and nothing more. | ☐ |
| API-FUN-07 | High | Role change in progress | Lower a role while a token is active and repeat privileged calls. | The old role is honoured until the token expires, and that window is long. | ☐ |

**How to fix it**

- Deny by default, declare the required role and scope beside each route, and fail the build when a route has none.

**What the SOC should see**

Administrative routes called by ordinary clients, and any change in the mix of operations used by an integration.

### Part C. Input, consumption and logic

#### INP. Input handling and injection

*CWE-20, CWE-89, CWE-78, CWE-611 | OWASP Top 10 A05:2025*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| API-INP-01 | Critical | SQL and NoSQL injection | Test every field, including sort, filter and JSON operators, with harmless true, false and short delay probes. | The query structure changes. | ☐ |
| API-INP-02 | Critical | Command and template injection | Test fields passed to converters, mailers and report tools using arithmetic or a DNS callback. | The value is evaluated. | ☐ |
| API-INP-03 | High | Schema enforcement | Send wrong types, nulls, extremes, extra fields and deep nesting. | Unhandled errors occur or invalid data is stored. | ☐ |
| API-INP-04 | High | Content type switch | Resend JSON as XML, form data and multipart. | A different parser accepts it with fewer checks. | ☐ |
| API-INP-05 | High | XML external entities | On any XML or SOAP input, reference your collaborator host. | The server makes the request. | ☐ |
| API-INP-06 | Medium | Duplicate keys | Send the same JSON key twice with different values. | The gateway validates one value and the service uses the other. | ☐ |
| API-INP-07 | Medium | Numeric precision | Send large integers, exponents, negative zero and long decimals. | Values are rounded or overflow between services. | ☐ |
| API-INP-08 | Medium | Unicode and encoding | Send lookalike characters, null bytes and mixed encodings in identifiers. | Two layers treat the value differently. | ☐ |
| API-INP-09 | High | File handling | Apply the web guide's file upload tests to upload endpoints. | Unsafe files are stored or processed. | ☐ |
| API-INP-10 | High | Stored output | Store markup through the API and open it in every consuming interface. | A consumer renders it as script. | ☐ |
| API-INP-11 | High | Deserialisation | Identify typed or polymorphic JSON and binary formats, then test with a DNS-only marker. | The type named by the client is instantiated. | ☐ |

**How to fix it**

- Validate against a strict schema at the edge and again in the service, and use one JSON parser configuration throughout.

**What the SOC should see**

Bursts of 400 and 500 responses from one client, and database error patterns linked to one endpoint.

#### RES. Resource consumption

*OWASP API4:2023 | CWE-770, CWE-400*

Agree volumes in writing. Show that a limit is absent by raising load in small steps, and stop as soon as the trend is clear.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| API-RES-01 | High | Rate limit presence | Send steady requests slightly above the documented limit. | No limit applies. | ☐ |
| API-RES-02 | High | Rate limit key | Change address headers, API key, user, letter case and path variants. | Any of these resets the counter. | ☐ |
| API-RES-03 | Medium | Page and batch size | Request progressively larger pages and batches. | The server returns any size asked for. | ☐ |
| API-RES-04 | Medium | Expensive operations | Time wide searches, exports, reports and image work one at a time. | One cheap request causes costly work with no queue. | ☐ |
| API-RES-05 | Medium | Payload size | Send bodies slightly above the documented maximum. | There is no maximum. | ☐ |
| API-RES-06 | High | Third-party cost | Find calls that send SMS, email or paid lookups, then repeat within the cap. | A caller can spend the client's money without limit. | ☐ |
| API-RES-07 | Medium | Concurrency | Open several slow connections up to the agreed number. | Connections are held without a timeout. | ☐ |
| API-RES-08 | Medium | Decompression | Send a small compressed body that expands modestly beyond the size limit. | Limits apply before decompression only. | ☐ |
| API-RES-09 | Medium | Quota reporting | Check for clear limit headers and a 429 response with a retry time. | Clients cannot tell that they are limited, which invites retry storms. | ☐ |

**How to fix it**

- Limit by identity, cost and concurrency, not only by address, and set timeouts and budgets on paid services.

**What the SOC should see**

Spend on SMS and email by client, response size outliers and 429 trends.

#### BIZ. Sensitive business flows

*OWASP API6:2023 | CWE-799, CWE-841, CWE-362*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| API-BIZ-01 | High | Automated purchase or booking | Run a full purchase flow by script at the agreed volume. | Nothing separates automation from people. | ☐ |
| API-BIZ-02 | High | Skipped steps | Call the final step without the earlier ones. | The server accepts an incomplete flow. | ☐ |
| API-BIZ-03 | High | Parallel requests | Send simultaneous redemptions, withdrawals or approvals. | A single-use action succeeds more than once. | ☐ |
| API-BIZ-04 | High | Client-calculated values | Change totals, fees, discounts and currency. | The server trusts the client's figure. | ☐ |
| API-BIZ-05 | Medium | Idempotency | Replay a completed request with the same key, then with a new key. | Duplicate transactions are created. | ☐ |
| API-BIZ-06 | Medium | Referral and trial abuse | Create test accounts to claim the same benefit repeatedly. | The benefit can be farmed. | ☐ |
| API-BIZ-07 | High | Webhook authenticity | Send an unsigned, altered and replayed webhook. | The event is processed. | ☐ |
| API-BIZ-08 | Medium | Webhook registration | Register a callback to your own host and review what is sent. | Sensitive data goes to an unverified address. | ☐ |

**How to fix it**

- Keep state on the server, make critical updates atomic, and sign and timestamp webhooks.

**What the SOC should see**

Flows completed faster than a person could manage, and repeated transaction references.

#### EGR. Server-side requests and third-party APIs

*OWASP API7:2023, API10:2023 | CWE-918, CWE-346*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| API-EGR-01 | High | Outbound request control | Supply your collaborator address in URL, webhook, import and image fields. | The server connects to it. | ☐ |
| API-EGR-02 | High | Internal reach | With approval, request a harmless internal address and compare errors and timing. | Internal hosts can be told apart or read. | ☐ |
| API-EGR-03 | Critical | Metadata service | Request a harmless metadata value only. Do not collect credentials. | The metadata service is reachable from the application. | ☐ |
| API-EGR-04 | High | Redirect following | Point to an allowed host that redirects elsewhere. | The new target is not checked again. | ☐ |
| API-EGR-05 | High | Trust in upstream data | Using a test stub, return oversized, malformed and script-bearing data from a partner API. | The application stores or renders it unchecked. | ☐ |
| API-EGR-06 | Medium | Upstream transport | Check certificate validation on calls to partners. | Invalid certificates are accepted. | ☐ |
| API-EGR-07 | Medium | Upstream failure | Make a partner stub slow, unavailable and wrong. | The service fails open or waits without a timeout. | ☐ |

**How to fix it**

- Send all outbound calls through an egress proxy with an allow-list, and validate partner responses against a schema.

**What the SOC should see**

New outbound destinations from API hosts and calls to metadata addresses.

### Part D. Protocol-specific testing

#### GQL. GraphQL

*OWASP API1, API4 and API8:2023 | CWE-862, CWE-770*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| API-GQL-01 | Medium | Schema exposure | Query introspection, then check field suggestions and error text if it is disabled. | The full schema is available to anonymous callers. | ☐ |
| API-GQL-02 | Critical | Authorisation on every path | Reach the same object by direct query, nested relation, search, node lookup and subscription. | One path skips the check. | ☐ |
| API-GQL-03 | High | Mutation access | Run each mutation with the lowest role. | A restricted mutation works. | ☐ |
| API-GQL-04 | High | Batching and aliases | Put several login or code attempts in one request within the cap. | Limits count requests and not operations. | ☐ |
| API-GQL-05 | Medium | Depth, breadth and cost | Increase nesting and list size in small steps. | No limit is enforced. | ☐ |
| API-GQL-06 | Medium | GET and form requests | Send queries by GET and with form content types. | Mutations run cross-site. | ☐ |
| API-GQL-07 | High | Resolver injection | Run injection probes on arguments and custom scalars. | A resolver concatenates input. | ☐ |

**How to fix it**

- Authorise in the business layer, limit depth and cost, and prefer persisted queries for first-party clients.

**What the SOC should see**

Introspection in production, high alias counts and unusually expensive operations.

#### RPC. gRPC and SOAP

*OWASP API8:2023 | CWE-306, CWE-319, CWE-611*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| API-RPC-01 | Medium | gRPC reflection | Query the reflection service without credentials. | The full service definition is available. | ☐ |
| API-RPC-02 | High | gRPC authentication | Call each method without metadata, then with another service's identity. | Methods trust network position. | ☐ |
| API-RPC-03 | High | gRPC transport | Check for plaintext channels between services and at the edge. | Traffic is unencrypted. | ☐ |
| API-RPC-04 | Medium | Message limits | Send messages slightly above the limit, and long-lived streams up to the agreed count. | No size, time or stream limit applies. | ☐ |
| API-RPC-05 | Medium | gRPC-Web and transcoding | Compare controls on the HTTP and gRPC versions of a method. | One route has weaker checks. | ☐ |
| API-RPC-06 | High | SOAP action mismatch | Send a SOAPAction header that differs from the body operation. | Authorisation uses one and execution uses the other. | ☐ |
| API-RPC-07 | High | WS-Security | Test missing, expired, replayed and wrapped signatures. | The message is accepted. | ☐ |
| API-RPC-08 | Medium | WSDL exposure | Request the WSDL and referenced schemas publicly. | Internal operations are described to anyone. | ☐ |

**How to fix it**

- Require mutual TLS with a per-service identity, disable reflection in production, and disable DTDs in SOAP parsers.

**What the SOC should see**

East-west calls between services that have no business relationship.

#### EVT. Event-driven and streaming APIs

*OWASP API1 and API2:2023 | CWE-862, CWE-1385*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| API-EVT-01 | High | Cross-origin WebSocket | Open the socket from a foreign origin with the user's cookies. | The connection is authenticated. | ☐ |
| API-EVT-02 | High | Channel authorisation | Subscribe to another user's or tenant's channel or topic. | Messages are delivered. | ☐ |
| API-EVT-03 | High | Publish rights | Publish as a user who should only read. | The message is accepted and distributed. | ☐ |
| API-EVT-04 | Medium | Token expiry in a live session | Keep a connection open beyond token expiry and logout. | The connection stays authorised. | ☐ |
| API-EVT-05 | Medium | Message validation | Alter message fields and apply the injection and access tests. | Checks exist on the REST version only. | ☐ |
| API-EVT-06 | High | Broker exposure | Look for reachable Kafka, MQTT or AMQP listeners. | A broker accepts anonymous or shared credentials. | ☐ |

**How to fix it**

- Authorise at subscribe and publish time, re-check on expiry, and keep brokers off public networks.

**What the SOC should see**

Subscriptions to many channels by one identity, and new broker clients.

#### LGA. Logging and detection

*OWASP Top 10 A09:2025 | CWE-778, CWE-532*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| API-LGA-01 | Medium | Security events | Compare your test timeline with API and gateway logs. | Denials, token failures or admin actions are missing. | ☐ |
| API-LGA-02 | Medium | Useful detail | Check that logs hold identity, client, object, operation, outcome and correlation ID. | An analyst could not tell who read which object. | ☐ |
| API-LGA-03 | High | Secrets and personal data in logs | Search for tokens, keys, passwords and full payloads. | Sensitive values are stored in clear. | ☐ |
| API-LGA-04 | High | Object access detection | Read many objects in sequence with a test account and wait for an alert. | No alert is raised. | ☐ |
| API-LGA-05 | Medium | End-to-end tracing | Follow one request across gateway, service and database. | The trail breaks between layers. | ☐ |

**How to fix it**

- Log object-level decisions, mask secrets at source, and send gateway and service logs to the SIEM with a shared correlation ID.

**What the SOC should see**

Turn each confirmed finding into a rule. Object enumeration, token misuse and retired version use are the three worth building first.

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
| Title | Any partner can read any customer's orders by changing `orderId` |
| Reference | API-OBJ-01, OWASP API1:2023, CWE-639 |
| Severity | Critical. One request, any partner token, all customers affected |
| Description | The service checks the token but not whether the order belongs to the calling partner. |
| Recommendation | Filter by partner ID from the token in the data access layer. Add a negative test for every endpoint. |
| Detection | None. Suggested rule: one client requesting more than 50 distinct order IDs in ten minutes. |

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

- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700)
- [MITRE CWE](https://cwe.mitre.org/)

Framework and CWE references in each chapter are the closest common match. Choose the most specific one for each finding.

**Use.** For authorised security testing and education only. The author accepts no liability for misuse or for damage caused by testing without permission.

## Related

- [Google SecOps detections](https://github.com/rizwancyberlock-svg/open-yaral-detections) and [Sentinel detections](https://github.com/rizwancyberlock-svg/sentinel-kql-detections): rules to test against
- [SOC triage playbooks](https://github.com/rizwancyberlock-svg/soc-triage-playbooks): how to investigate what these tests should raise

---

Previous: [Web application](web-application.md) | [All guides](README.md) | Next: [Mobile](mobile.md)
