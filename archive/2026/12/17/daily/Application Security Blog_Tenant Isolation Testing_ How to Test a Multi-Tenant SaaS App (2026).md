---
title: Tenant Isolation Testing: How to Test a Multi-Tenant SaaS App (2026)
url: https://appsec-labs.com/tenant-isolation-testing/
source: Application Security Blog
date: 2026-12-17
fetch_date: 2026-12-18T07:27:07.598637
---

# Tenant Isolation Testing: How to Test a Multi-Tenant SaaS App (2026)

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
/ Tenant Isolation Testing: How to Test a…

Authorization and Access Control

# Tenant Isolation Testing: How to Test a Multi-Tenant SaaS App (2026)

Sign in to one tenant and try to reach another tenant's objects, searches, files and caches, then fix it with server-side tenant scoping and row-level security.

December 17, 2026
·12 min read

Tenant isolation testing checks that one customer of a multi-tenant SaaS app can never read or change another customer's data. A single missed filter turns a normal bug into a data breach across companies. The one-line test: sign in to tenant A and request tenant B's objects, searches, files and exports. The one-line fix: derive the tenant from the session on the server and scope every query by it.

**Contents**

* [What tenant isolation is](#what-it-is)
* [Where cross-tenant leaks hide](#where-it-hides)
* [How to test tenant isolation, step by step](#how-to-test)
* [Real issue or false positive?](#real-or-false-positive)
* [How to fix tenant isolation in four stacks](#how-to-fix)
* [A regression test for CI](#regression-test)
* [Tools](#tools)
* [Mistakes that keep cross-tenant leaks open](#mistakes)
* [What scanners miss](#what-scanners-miss)
* [Questions](#questions)

## What tenant isolation is

Most SaaS apps keep every customer in one database, separated by a `tenant_id` column (or an `org_id`, `account_id` or `workspace_id`). That design is fine, as long as the server, not the client, decides which tenant a request belongs to, and every query, job and cache honours it. Here is a typical mistake. The query looks scoped, but the tenant comes from the request:

```
// GET /api/invoices/:id  (vulnerable)
app.get("/api/invoices/:id", requireLogin, async (req, res) => {
  const tenantId = req.get("X-Tenant-ID");          // chosen by the client, never checked
  const { rows } = await db.query(
    "SELECT * FROM invoices WHERE id = $1 AND tenant_id = $2", [req.params.id, tenantId]);
  if (rows.length === 0) return res.sendStatus(404);
  res.json(rows[0]);   // a user of tenant A sends tenant B's ID and reads B's invoices
});
```

A user of tenant A only has to send tenant B's ID in the header. The same pattern appears with a subdomain, a path segment or a field in the body. The OWASP API Security Top 10 files the object-level version under [API1, broken object level authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/), and MITRE files a user-controlled key that bypasses authorization as [CWE-639](https://cwe.mitre.org/data/definitions/639.html). Across tenants the impact is larger than inside one account: the data that leaks belongs to another company.

Cross-tenant IDOR is the most common form. The [IDOR testing guide](https://appsec-labs.com/how-to-test-for-idor/) covers the object-level method in depth.

## Where cross-tenant leaks hide

* **Tenant selectors**: a header (`X-Tenant-ID`), a subdomain, a path segment (`/t/acme/`) or a body field that the server trusts instead of checking.
* **Object IDs**: any endpoint that loads by ID and forgets the tenant filter, often on older or rarely used routes.
* **Search and reporting**: one search index or analytics table for every tenant, queried without the tenant term.
* **Exports, files and object storage**: storage keys that do not include the tenant, and signed URLs that never expire.
* **Background jobs, webhooks and emails**: work queued without the tenant, then run with a default or the last tenant seen by the worker.
* **Caches**: a cache key built from the URL alone, so tenant B's answer is served to tenant A.
* **Invitations, user lookup and single sign-on**: inviting another tenant's user, looking users up by email across tenants, or an identity provider mapping a user into the wrong tenant.
* **Connection pools**: a database session variable set for one request and still set when the pooled connection serves the next tenant.
* **Support and admin features**: impersonation, "view as" and internal admin APIs reachable from a customer session.

## How to test tenant isolation, step by step

You need two tenants (A and B), each with an admin and an ordinary user, a proxy recording the traffic, and data you created for the test. Work from tenant A's side, looking for tenant B's data.

### 1. Create two tenants and seed markers

Give tenant B a few records with a unique marker string, so any leak is easy to spot in a response, an email or a file:

```
# two tenants, two users each; one shell variable per identity
export BASE="https://app.example.com"
export A_ADMIN="Authorization: Bearer <tenant A admin>"
export A_USER="Authorization: Bearer <tenant A ordinary user>"
export B_ADMIN="Authorization: Bearer <tenant B admin>"
export B_USER="Authorization: Bearer <tenant B ordinary user>"

# seed tenant B with markers you will search for from tenant A
curl -s -H "$B_ADMIN" -H 'Content-Type: application/json' \
     -d '{"name": "canary-tenant-b-7f3a", "notes": "canary-tenant-b-7f3a"}' "$BASE/api/projects" | jq '{id}'
```

### 2. Find where the tenant comes from

Decode the session token and read the traffic. Note every place a tenant identifier travels: a claim, a header, a subdomain, a path segment, a body field. Each one the client can change is a test case.

```
# where does the server learn the tenant? decode the token's claims (no signature check needed to read them)
python3 -c 'import sys,json,base64; p=sys.argv[1].split(".")[1]; p+="="*(-len(p)%4); print(json.dumps(json.loads(base64.urlsafe_b64decode(p)),indent=2))' "$TOKEN"
# then look at the traffic for the other places a tenant can ride along
jq -r '.log.entries[].request.headers[] | select(.name | test("tenant|org|account|workspace"; "i"))
       | "\(.name): \(.value)"' a-session.har | sort -u
jq -r '.log.entries[].request.url' a-session.har | grep -Eio '//[^./]+\.|/(t|orgs?|tenants?|workspaces?)/[^/?]+' | sort -u
```

If the tenant sits in a signed claim, check that the signature is verified before anything trusts it. The [JWT vulnerabilities guide](https://appsec-labs.com/jwt-vulnerabilities/) has the token tests.

### 3. Swap object IDs across tenants

Collect the paths of tenant B's objects from B's own session, then replay them as tenant A. Every answer other than 404 (or 403) needs a look:

```
# every object ID tenant B owns, replayed with tenant A's session
while read -r path; do
  code=$(curl -s -o /dev/null -w '%{http_code}' -H "$A_USER" "$BASE$path")
  echo "$code $path"
done < tenant-b-object-paths.txt | sort | uniq -c
```

Do it for reads and for writes: `PUT`, `PATCH`, `DELETE` and side actions such as share, duplicate or resend. Check the re...