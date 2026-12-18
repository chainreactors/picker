---
title: How to Test for IDOR (BOLA): A Two-Account Method for 2026
url: https://appsec-labs.com/how-to-test-for-idor/
source: Application Security Blog
date: 2026-12-17
fetch_date: 2026-12-18T07:27:08.972430
---

# How to Test for IDOR (BOLA): A Two-Account Method for 2026

[Skip to content](#hv3-main)

[![AppSec Labs](https://appsec-labs.com/wp-content/uploads/2026/08/appsec-logo-2026-ondark.png)](https://appsec-labs.com/)
☰

* [Penetration Testing Services](/our-services/)
  + [Web Applications](/web-application-penetration-testing/)
  + [APIs](/api-penetration-testing/)
  + [AI & LLM](/ai-llm-penetration-testing/)
  + [Mobile Apps](/mobile-application-penetration-testing/)
  + [Cloud](/cloud-penetration-testing/)
  + [SaaS & Multi-Tenant](/saas-penetration-testing/)
  + [Medical](/medical-device-penetration-testing/)
* [CybeRapid](/cyberapid/)
  + [The platform](/cyberapid/)
  + [Inside a test](/cyberapid/inside-a-test/)
  + [Your workspace](/cyberapid/your-workspace/)
  + [Customer login](https://portal.cyberapid.com/)
* Knowledge
  + [Attacks & Tests](/attack-and-tests/)
  + [Coverage matrix](/attack-and-tests/coverage/)
  + [Testing modes](/testing-modes/)
  + [Research](/research/)
  + [Blog](/blog/)
  + [FAQ](/faq/)
* [About](/about/)
  + [Trust & data handling](/trust/)
  + [Testimonials](/testimonials/)
  + [The Book](/managed-code-rootkits/)
  + [Alumni](/alumni/)
* [Careers](/careers/)
* [Pricing](/pricing/)
* [Contact](/contact_us/)
* EN
  + [עברית](/he/)
[Book a call](/book-a-call/)

[Home](https://appsec-labs.com/)
/ [Blog](https://appsec-labs.com/blog/)
/ How to Test for IDOR (BOLA): A…

Authorization and Access Control

# How to Test for IDOR (BOLA): A Two-Account Method for 2026

A hands-on method for finding IDOR (BOLA): map every object reference, replay it from a second account, cover every verb, then fix it on the server and pin it with a regression test.

December 17, 2026
·15 min read

An IDOR (insecure direct object reference) is an API or page that hands you another user's data, or lets you change it, because you changed an ID in the request. The OWASP API Security Top 10 calls it BOLA (broken object level authorization) and ranks it first. The one-line test: replay user A's request with user B's session. The one-line fix: on the server, check for every object that the caller may read or change it.

**Contents**

* [What IDOR is](#what-it-is)
* [Where IDOR hides](#where-it-hides)
* [How to test for IDOR, step by step](#how-to-test)
* [Real issue or false positive?](#real-or-false-positive)
* [How to fix IDOR in four stacks](#how-to-fix)
* [A regression test for CI](#regression-test)
* [Tools](#tools)
* [Mistakes that keep IDOR open](#mistakes)
* [What scanners miss](#what-scanners-miss)
* [Questions](#questions)

## What IDOR is

An object reference is any value the client sends that names a record on the server: an order number, a user ID, a file name, a UUID, a GraphQL node ID. An IDOR exists when the server looks the record up by that value and returns or changes it without asking whether this caller may touch this record. Authentication worked, because the caller is signed in. Authorization for the object never happened.

Here is the whole bug in a few lines of Express:

```
// GET /api/invoices/:id  (vulnerable)
app.get("/api/invoices/:id", requireLogin, async (req, res) => {
  const result = await db.query(
    "SELECT * FROM invoices WHERE id = $1", [req.params.id]);
  if (result.rows.length === 0) return res.sendStatus(404);
  res.json(result.rows[0]);   // never asks: does this invoice belong to req.user?
});
```

`requireLogin` proves who the caller is. Nothing proves the invoice is theirs. Sign in as anyone, ask for the next invoice number, and the server hands over somebody else's invoice:

```
GET /api/invoices/1043 HTTP/1.1
Host: app.example.com
Authorization: Bearer <token of user B>

HTTP/1.1 200 OK
Content-Type: application/json

{"id": 1043, "customer": "user-a@example.com", "total": "1180.00", "iban": "DE89 3704 0044 0532 0130 00"}
```

The same flaw has three names. IDOR is the older web term (it was its own category in the OWASP Top 10 from 2007 to 2013). BOLA is the API term, [API1 in the OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/). MITRE files it as [CWE-639, authorization bypass through a user-controlled key](https://cwe.mitre.org/data/definitions/639.html). All three sit under broken access control, the first category of the [OWASP Top 10](https://owasp.org/www-project-top-ten/).

Two directions matter when you test. **Horizontal**: user B reaches user A's object at the same privilege level, like the invoice above. **Vertical**: an ordinary user reaches an object or action reserved for a higher role, such as `/api/admin/users/1043` or an update that sets `"role": "admin"`. Horizontal ones leak data; vertical ones usually hand over control. For the wider set of access-control tests (function-level checks, privilege escalation, sessions), see [the authorization testing guide](https://appsec-labs.com/attack-and-tests/authorization-testing/).

## Where IDOR hides

Path parameters are the obvious place, and the one every tester tries first. Look at every place a client can put an ID:

* **Path segments**: `/api/orders/1042`, `/users/1042/addresses/7`. Check both levels.
* **Query strings**: `?accountId=`, `?file=`, `?reportId=`, including parameters the UI never sends.
* **JSON and form bodies**: `userId`, `ownerId`, `orgId` on create and update calls. The server should take these from the session, not from the body.
* **Headers**: `X-User-ID`, `X-Account-ID`, `X-Tenant-ID`, set by a frontend or a mobile app and trusted by the backend.
* **GraphQL**: `node(id:)`, arguments on nested fields, and mutations whose input object carries an ID.
* **Batch and bulk endpoints**: one request carrying many IDs, where the check runs on the first one, or on none.
* **Files and exports**: download links, generated PDFs, export jobs, signed URLs that never expire.
* **Indirect references**: an email address, a phone number, a slug or an invite code that maps to an account.
* **WebSockets and server-sent events**: a subscribe message that names a channel or room ID.
* **Side actions**: "resend", "share" or "duplicate" calls that take an object ID and act on it, or mail it somewhere.

**UUIDs are not a control.** A random ID makes guessing harder, but IDs leak: in list responses, shared links, notification emails, browser history, Referer headers, logs and other users' exports. Test a UUID endpoint exactly like a numeric one: take user A's UUID from A's own traffic and replay it as B. If B gets A's object, the endpoint is vulnerable, however long the ID is.

In a shared (multi-tenant) app the same test across two customer accounts finds the most damaging variant, a cross-tenant IDOR, which leaks one customer's data to another. The [tenant isolation testing guide](https://appsec-labs.com/tenant-isolation-testing/) covers that boundary in depth. Separation between customer accounts is tested by hand in the [SOC 2 & ISO 27001 Pentest](https://appsec-labs.com/soc-2-iso-27001-pentest/).

## How to test for IDOR, step by step

The method that finds IDORs reliably is the **two-account method**: two users of the same role (A and B), plus one user of each higher role if the app has them. Every step below compares what B can do to A's objects with what A can do to them. The [PortSwigger Web Security Academy](https://portswigger.net/web-security/access-control/idor) has practice labs if you want to rehearse it first.

### 1. Create the accounts and capture their sessions

Create two accounts of the same role and one of each higher role. Use separate browser profiles so the sessions never mix. As A, create a few objects (an order, a file, a comment, an invite) and note their IDs. Then keep each session where your tools can use it:

```
# one shell, one variable per identity
export BASE="https://app.example.com"
export A="Authorization: Bearer eyJhbGciOi...A"   # user A: owns the test objects
export B="Authorization: Bearer eyJhbGciOi...B"   # user B: same role, another account
export ADMIN="Cookie: session=..."               #...