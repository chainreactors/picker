---
title: Keys in the browser bundle of a Bolt.new app: which belong there and which never do
url: https://appsec-labs.com/bolt-app-browser-bundle-keys/
source: Application Security Blog
date: 2026-12-16
fetch_date: 2026-12-17T07:57:22.877402
---

# Keys in the browser bundle of a Bolt.new app: which belong there and which never do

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
/ Keys in the browser bundle of a…

Application Security

# Keys in the browser bundle of a Bolt.new app: which belong there and which never do

What a test looks for in the browser bundle of an app built on Bolt.new: the public key, keys in browser build variables, the service key and server functions.

December 16, 2026
·2 min read

Everything an app built on Bolt.new needs in the browser is packed into a bundle of code that every visitor downloads, and anyone can read that bundle in the browser’s developer tools. Some keys belong in it; others never do. This article covers what a test looks for in the bundle, how keys get into it, and where each kind of key belongs.

## The public key belongs there

The database’s public key (in Supabase, the anon key) is made for the browser: the access policies on each table decide what it may do. Finding it in the bundle is not a problem in itself. What it can reach is the question, and the policies answer it.

## How other keys get into the bundle

* Written straight into a source file that the screens import.
* Set as a build variable meant for the browser: in a project built with Vite, every variable whose name starts with VITE\_ is copied into the bundle when the app is built, whatever its value.
* Used by browser code to call an outside service directly, such as a payment, email or model service, instead of through a server function.

## The service key

The database’s service key (in Supabase, the service\_role key) skips every access policy. In the bundle, it gives anyone full access to every table, whatever the policies say. It belongs only in server functions, stored as a secret.

## Server functions, not browser code

Work that needs a secret, such as taking a payment, sending an email or calling a paid model, belongs in a server function, which keeps its secrets on the server. Bolt Cloud and Supabase both run server functions with secrets of their own. A function then becomes the door the browser knocks on, so the test also calls each function directly, as each kind of user and signed out, and checks that it confirms who is calling before it uses its key.

## What the test checks

* It reads the whole bundle and lists every key, token and service address in it.
* It identifies which service each key belongs to and what kind of key it is: public, limited or secret.
* It reads the build variables that reached the browser for values that should have stayed secret.
* It calls each server function directly, with and without a sign-in.

## What you change

* Move every secret key out of the browser code and its build variables into the secrets of a server function.
* Replace any key that was ever in the bundle: anyone who loaded an earlier version may have kept a copy.
* Keep the service key in server code only.
* Limit any key that has to stay in the browser, such as a map key, to your own domain.

[What we test in an app built on Bolt.new](https://appsec-labs.com/penetration-test-for-bolt-apps/) sets out the full scope of a test, the database policies included; both tests are on [the pricing page](https://appsec-labs.com/pricing/).

Keep reading

## More from the blog

[Application Security

### Race Condition Vulnerability: How to Test and Fix It (2026)

Race coupons, balances and limits with the single-packet attack, read the end state, then fix the check-then-act handler with an atomic update,…

Read it](https://appsec-labs.com/race-condition-vulnerability/)
[Application Security

### Vibe Coding Security Checklist: 14 Checks Before You Launch (2026)

Fourteen checks for an AI-built app before launch: keys, database rules, two-account reads and writes, admin and server functions, files, payments, XSS,…

Read it](https://appsec-labs.com/vibe-coding-security-checklist/)
[Application Security

### JWT Vulnerabilities and How to Test Them (2026)

How to test JSON Web Tokens: unchecked signatures, alg none, algorithm confusion, weak HMAC secrets, kid / jwk / jku injection and…

Read it](https://appsec-labs.com/jwt-vulnerabilities/)

## Tell us what the system does and what worries you.

If a penetration test is not what you need yet, we will say so.

[Book a scoping call](/contact_us/)
[Get a price in 2 minutes](/pricing/#calculator)
[See the test catalogue](/attack-and-tests/)

![AppSec Labs](https://appsec-labs.com/wp-content/uploads/2026/08/appsec-logo-2026-ondark.png)

We do one thing: application penetration testing.
Web, API, mobile, cloud and AI-enabled systems, tested by engineers who build
their own platform.

## Services

* [Web applications](/web-application-penetration-testing/)
* [APIs](/api-penetration-testing/)
* [AI & LLM](/ai-llm-penetration-testing/)
* [Mobile apps](/mobile-application-penetration-testing/)
* [Cloud](/cloud-penetration-testing/)
* [SaaS & multi-tenant](/saas-penetration-testing/)
* [For a SOC 2 audit](/penetration-test-for-soc-2/)
* [For a security review](/penetration-test-for-customer-security-review/)
* [For startups](/penetration-testing-for-startups/)
* [For SaaS](/penetration-testing-for-saas/)
* [For an ISO 27001 audit](/penetration-test-for-iso-27001/)
* [Apps built on Base44](/penetration-test-for-base44-apps/)
* [Apps built on Lovable](/penetration-test-for-lovable-apps/)
* [Apps built on Bubble](/penetration-test-for-bubble-apps/)
* [Apps built on Replit](/penetration-test-for-replit-apps/)
* [Apps built on Bolt.new](/penetration-test-for-bolt-apps/)
* [Apps built with v0](/penetration-test-for-v0-apps/)
* [Apps built on FlutterFlow](/penetration-test-for-flutterflow-apps/)
* [Apps built on Emergent](/penetration-test-for-emergent-apps/)
* [Apps on Supabase](/penetration-test-for-supabase-apps/)
* [AI agents & MCP](/ai-llm-penetration-testing/#ai-agents-mcp)

## Knowledge

* [Attacks & tests](/attack-and-tests/)
* [Coverage matrix](/attack-and-tests/coverage/)
* [Testing modes](/testing-modes/)
* [Research](/research/)
* [Blog](/blog/)
* [FAQ](/faq/)
* [Buying a pentest](/buying-a-penetration-test/)
* [Pentest cost guide](/penetration-test-cost/)
* [Pentest or a tool?](/penetration-test-vs-vulnerability-scan/)
* [How long a pentest takes](/how-long-does-a-penetration-test-take/)
* [The attestation letter](/penetration-test-letter-of-attestation/)
* [The retest](/penetration-test-retest/)
* [Pentest company in Israel](/penetration-testing-company-israel/)
* [Buy a pentest online](/buy-a-penetration-test-online/)
* [PCI DSS pentesting](/pci-dss-penetration-testing/)
* [HIPAA pentesting](/hipaa-penetration-testing/)

## Company

* [About](/about/)
* [Testimonials](/testimonials/)
* [Careers](/careers/)
* [The book](/managed-code-rootkits/)
* [CybeRapid platform](/cyb...