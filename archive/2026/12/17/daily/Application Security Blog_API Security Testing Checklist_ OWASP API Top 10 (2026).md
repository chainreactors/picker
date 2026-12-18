---
title: API Security Testing Checklist: OWASP API Top 10 (2026)
url: https://appsec-labs.com/api-security-testing-checklist/
source: Application Security Blog
date: 2026-12-17
fetch_date: 2026-12-18T07:27:07.270732
---

# API Security Testing Checklist: OWASP API Top 10 (2026)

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
/ API Security Testing Checklist: OWASP API Top…

API Security

# API Security Testing Checklist: OWASP API Top 10 (2026)

Every OWASP API Security Top 10 risk mapped to concrete requests: inventory, two-user and two-role authorization tests, resource limits, SSRF, misconfiguration, old versions and fixes.

December 17, 2026
·12 min read

API security testing means calling an API directly, as several users and roles, to find what it returns or allows that it should not. This checklist maps each OWASP API Security Top 10 risk to concrete requests you can copy. The one-line test: replay every request as a second user and a lower role. The one-line fix: authorize every object, property and function on the server.

**Contents**

* [What API security testing is](#what-it-is)
* [Where API flaws hide](#where-it-hides)
* [How to test API security: the checklist](#how-to-test)
* [Real issue or false positive?](#real-or-false-positive)
* [How to fix the most common API flaws](#how-to-fix)
* [A regression test for CI](#regression-test)
* [Tools](#tools)
* [Mistakes that keep API flaws open](#mistakes)
* [What scanners miss](#what-scanners-miss)
* [Questions](#questions)

## What API security testing is

A web UI shows a user only some of what the API can do. The API itself answers anyone who can send an HTTP request, so the test skips the UI: every endpoint, every method, every parameter, as every identity. Most serious API bugs are authorization bugs, where the code runs fine but never asks whether this caller may do this. A short example:

```
// POST /api/users/:id/role  (vulnerable)
// the UI shows this action to admins only; the API never checks
router.post("/api/users/:id/role", requireLogin, async (req, res) => {
  await db.query("UPDATE users SET role = $1 WHERE id = $2", [req.body.role, req.params.id]);
  res.sendStatus(204);
});
```

Any signed-in user can promote themselves, because the only check is in the UI. The [OWASP API Security Top 10 (2023)](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) names this broken function level authorization (API5); the same route also takes any user ID from the path, which is API1. The checklist below follows that list, item by item.

## Where API flaws hide

* **Endpoints the UI never calls**: admin functions, exports, debug routes, bulk operations.
* **Old and parallel versions**: `/v1/` next to `/v2/`, the mobile API, a beta host, a partner API.
* **GraphQL**: one endpoint with dozens of resolvers, each needing its own checks.
* **Webhooks and callbacks**: inbound calls that skip the normal authentication, and outbound ones that fetch URLs a user supplied.
* **Background jobs**: exports, reports and imports that run later with more rights than the user who asked.
* **The gateway boundary**: a gateway that checks the token, and a service behind it that trusts every request that arrives.

## How to test API security: the checklist

Before you start, collect: the API documentation (OpenAPI or a Postman collection), two users of the same role in two different customer accounts (A and B), one user of each higher role, and a proxy that records everything. Keep each identity's credentials in a variable (`$A`, `$B`, `$ADMIN`) and only change objects you created for the test.

The whole checklist at a glance:

| ID | Risk | Test | Pass |
| --- | --- | --- | --- |
| API1 | Broken object level authorization | B replays A's object requests, every verb | 403 / 404 |
| API2 | Broken authentication | no token, forged and expired tokens, login and reset limits | 401, then a lockout or a limit |
| API3 | Broken object property level authorization | read: private fields in responses; write: privileged fields in requests | neither leaks nor sticks |
| API4 | Unrestricted resource consumption | huge pages, big bodies, GraphQL aliases, repeated costly calls | a cap or 429 |
| API5 | Broken function level authorization | an ordinary user calls admin functions and methods | 403 |
| API6 | Unrestricted access to sensitive business flows | the purchase, sign-up or referral flow, scripted at volume | a limit that stops it |
| API7 | Server-side request forgery | URLs in webhooks, imports and previews | no internal fetch |
| API8 | Security misconfiguration | CORS, verbose errors, methods, headers, TLS | no reflected origin with credentials, no stack traces |
| API9 | Improper inventory management | old versions, beta and internal paths, other hosts | the same checks, or gone |
| API10 | Unsafe consumption of APIs | unsigned webhooks, third-party data used without checks | refused or validated |

### 0. Inventory: find every endpoint

Start with the documents the API publishes about itself, then look for what they leave out. Wordlists for API paths are in [SecLists](https://github.com/danielmiessler/SecLists):

```
for p in /openapi.json /swagger.json /v3/api-docs /swagger/v1/swagger.json /api-docs /graphql; do
  printf '%-28s %s\n' "$p" "$(curl -s -o /dev/null -w '%{http_code}' "$BASE$p")"
done
# endpoints the documents do not list
ffuf -u "$BASE/api/FUZZ" -w api-endpoints.txt -H "$A" -mc 200,201,204,301,302,401,403,405 -rate 20
```

### 1. Authentication on every endpoint (API2)

Call every documented read endpoint with no credentials at all:

```
# every documented GET, without any credentials: anything but 401 needs a reason
jq -r '.paths | to_entries[] | select(.value.get) | .key' openapi.json | sed 's/{[^}]*}/1/g' |
while read -r path; do
  printf '%-48s %s\n' "$path" "$(curl -s -o /dev/null -w '%{http_code}' "$BASE$path")"
done | grep -v ' 401$'
```

Then test the tokens themselves: tampered claims, `alg` set to `none`, an expired token, a token from another environment. The [JWT vulnerabilities guide](https://appsec-labs.com/jwt-vulnerabilities/) has the full set. Check that sign-in, password reset and one-time codes have rate limits, and that reset tokens expire and work once.

### 2. Object-level authorization (API1)

Replay A's requests with B's credentials. Every object ID in a path, query, body or header gets the same treatment:

```
curl -s -o a.json -w 'A %{http_code}\n' -H "$A" "$BASE/api/invoices/1042"   # A's own object
curl -s -o b.json -w 'B %{http_code}\n' -H "$B" "$BASE/api/invoices/1042"   # must be 403 or 404
```

Repeat for every verb, not just `GET`, and for every item in batch requests. The [IDOR testing guide](https://appsec-labs.com/how-to-test-for-idor/) covers the two-account method step by step.

### 3. Property-level authorization (API3)

Read: look for fields the user should never see, such as password hashes, tokens, other users' email addresses or internal flags:

```
# which fields come back, a...