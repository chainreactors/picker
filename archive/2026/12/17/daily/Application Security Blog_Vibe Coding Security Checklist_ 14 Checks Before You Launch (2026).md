---
title: Vibe Coding Security Checklist: 14 Checks Before You Launch (2026)
url: https://appsec-labs.com/vibe-coding-security-checklist/
source: Application Security Blog
date: 2026-12-17
fetch_date: 2026-12-18T07:27:08.689766
---

# Vibe Coding Security Checklist: 14 Checks Before You Launch (2026)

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
/ Vibe Coding Security Checklist: 14 Checks Before…

Application Security

# Vibe Coding Security Checklist: 14 Checks Before You Launch (2026)

Fourteen checks for an AI-built app before launch: keys, database rules, two-account reads and writes, admin and server functions, files, payments, XSS, limits and leftovers.

December 17, 2026
·15 min read

A vibe coding security checklist lists the tests to run on an app an AI builder wrote, before real users and data reach it. The generated database rules, keys and server checks are often missing or too broad. The one-line test: sign in as two users and make each one reach the other's data through the API. The one-line fix: enforce every rule on the server or in the database, never only in the screens.

**Contents**

* [What vibe coding security is](#what-it-is)
* [Where security gaps in vibe-coded apps hide](#where-it-hides)
* [How to test a vibe-coded app: the checklist](#how-to-test)
* [Real issue or false positive?](#real-or-false-positive)
* [How to fix the common gaps in four stacks](#how-to-fix)
* [A regression test for CI](#regression-test)
* [Tools](#tools)
* [Mistakes that keep vibe-coded apps open](#mistakes)
* [What scanners miss](#what-scanners-miss)
* [Questions](#questions)

## What vibe coding security is

Vibe coding means describing an app in plain words and letting an AI builder write it. Security is a different question: what happens when someone skips the screens and talks to the back end directly. Most of these apps keep their data in a hosted database (Supabase or Firebase) that the browser calls itself, so the database rules are the whole defence. A typical generated pattern:

```
// generated page: the admin panel is hidden from ordinary users...
const { data: me } = await supabase.from("profiles").select("role").eq("id", user.id).single();
if (me.role === "admin") showAdminPanel();          // a check that runs only in the browser

// ...but any signed-in user can open the browser console and send the calls themselves:
await supabase.from("profiles").update({ role: "admin" }).eq("id", user.id);   // promote yourself
await supabase.from("orders").select("*");          // every customer's orders, if the table's rules allow it
```

The screen is right: ordinary users never see the admin panel. The data is not protected at all. This is broken access control, the first entry of the [OWASP Top 10](https://owasp.org/Top10/), and it is the pattern behind most of the checks below.

## Where security gaps in vibe-coded apps hide

* **Database rules**: tables without row-level security, Firebase rules left in test mode, and rules that allow any signed-in user instead of the owner.
* **The browser bundle**: secret keys pasted in to make a feature work, and logic such as price, plan or role decided in front-end code.
* **Server functions**: edge functions and API routes that use a secret key and never check who is calling.
* **Fields the user owns**: a profile row that holds `role`, `plan` or `credits` next to the display name.
* **Files, payments, leftovers**: public buckets, a success page that unlocks the plan, and debug routes or `.env` files that stayed public.

## How to test a vibe-coded app: the checklist

Each check below comes with a test you run by hand. You need the app's URL, two test users you created (A and B), a browser with its developer tools open, and curl. For a Supabase back end, set `SB` to the project URL and `KEY` to the public key, both visible in the bundle; sign in as each user and keep their tokens as `TOKEN_A` and `TOKEN_B`. Test only your own app and test accounts, at a gentle pace.

| Check | The by-hand test | Pass |
| --- | --- | --- |
| 1. No secret key in the browser | search the JavaScript bundle for secret keys | only public keys |
| 2. Database rules on every table | read each table with the public key alone | nothing private |
| 3. Two accounts: reads | user B asks for user A's records | empty or 404 |
| 4. Two accounts: writes | user B changes, deletes and creates in A's name | nothing changes |
| 5. No self-promotion | write role, plan or credits on your own row | refused |
| 6. Admin functions on the server | replay the admin's calls as an ordinary user | 401 or 403 |
| 7. Server functions check the caller | call each function with no token, then as user B | 401 / 403 |
| 8. Files | list, download and overwrite another user's files | refused |
| 9. Sign-up and sign-in settings | sign up when the app is invite-only; reset flows | as designed |
| 10. Payments decided on the server | flip the paid flag; forge the webhook | no free plan |
| 11. Untrusted content as HTML | store script payloads in every text field | shown as text |
| 12. Injection in server code | quotes and operators in every server input | no change in behaviour |
| 13. Rate limits on costly calls | repeat sign-in, reset and paid calls | a limit kicks in |
| 14. Leftovers | .env, source maps, debug routes, preview links | nothing served |

### 1. No secret key in the browser

Test by hand: pull every script the app loads and search it for keys that must stay on a server:

```
# pull the JavaScript the browser loads (root-relative /assets/... paths) and look for secrets
curl -s https://app.example.com/ | grep -oE 'src="/[^"]+\.js"' | cut -d'"' -f2 | sort -u > bundles.txt
while read -r js; do curl -s "https://app.example.com$js"; done < bundles.txt > bundle.js
grep -oE 'sb_secret_[A-Za-z0-9_-]+|sk_live_[A-Za-z0-9]+|sk-[A-Za-z0-9_-]{20,}|AKIA[0-9A-Z]{16}' bundle.js | sort -u
grep -o 'service_role' bundle.js | head -1         # also decode every eyJ... key: "role" must be "anon"
```

A Supabase secret or service role key ignores every database rule; a payment or model provider's secret key spends your money. Rotate any key you find, then move the call into a server function.

### 2. Database rules on every table

Test by hand: read each table or collection with the public key and no user signed in:

```
# Supabase: the public key alone, one table at a time (count above zero on a private table = open)
curl -s -o /dev/null -D - -H "apikey: $KEY" -H 'Prefer: count=exact' -H 'Range: 0-0' \
     "$SB/rest/v1/orders?select=*" | grep -i '^content-range'
# Firebase (FlutterFlow and others): the web API key is public too; read a collection signed out
curl -s "https://firestore.googleapis.com/v1/projects/$PROJECT/databases/(default)/documents/orders?key=$API_KEY" \
  | head -c 300                                     # want PERMISSION_DENIED, not documents
```

Do it for every table the bundle names. The [Supabase RLS testing guide](https://appsec-labs.com/supabase-rls-testing/) has every command for this...