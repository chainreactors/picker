---
title: OAuth Vulnerabilities: How to Test and Fix Them (2026)
url: https://appsec-labs.com/oauth-vulnerabilities/
source: Application Security Blog
date: 2026-12-17
fetch_date: 2026-12-18T07:27:08.162853
---

# OAuth Vulnerabilities: How to Test and Fix Them (2026)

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
/ OAuth Vulnerabilities: How to Test and Fix…

Authorization and Access Control

# OAuth Vulnerabilities: How to Test and Fix Them (2026)

Change the redirect\_uri, state and PKCE values, replay codes and swap ID tokens to find OAuth vulnerabilities, then fix them in ASP.NET Core, Spring, Node.js and the provider.

December 17, 2026
·12 min read

OAuth vulnerabilities are mistakes in how an app or an identity provider runs the OAuth 2.0 and OpenID Connect flows, letting an attacker steal an authorization code, sign a victim in to the wrong account, or take over an account through "Sign in with" buttons. The one-line test: change the `redirect_uri`, `state` and PKCE values and watch what still works. The one-line fix: exact redirect URIs, a session-bound `state`, PKCE and full ID token checks.

**Contents**

* [What an OAuth vulnerability is](#what-it-is)
* [Where OAuth vulnerabilities hide](#where-it-hides)
* [How to test OAuth, step by step](#how-to-test)
* [Real issue or false positive?](#real-or-false-positive)
* [How to fix OAuth flaws in four places](#how-to-fix)
* [A regression test for CI](#regression-test)
* [Tools](#tools)
* [Mistakes that keep OAuth flaws open](#mistakes)
* [What scanners miss](#what-scanners-miss)
* [Questions](#questions)

## What an OAuth vulnerability is

In the authorization code flow, the app sends the browser to the identity provider, the user signs in there, and the provider sends the browser back to the app's `redirect_uri` with a one-time code. The app exchanges the code for tokens. Every step carries a value the attacker can change, and each check the protocol offers is optional for someone writing the code. Here is a callback that skips three of them:

```
// GET /oauth/callback  (vulnerable)
app.get("/oauth/callback", async (req, res) => {
  const tokens = await idp.exchangeCode(req.query.code, REDIRECT_URI);  // no state check: login CSRF
  const profile = await idp.userInfo(tokens.access_token);
  const user = await User.findOne({ email: profile.email });           // email never verified by the provider
  req.session.userId = user.id;                                        // signed in as whoever owns that email
  res.redirect("/");
});
```

Without `state`, an attacker can make a victim's browser complete the attacker's sign-in. Looking the user up by email lets anyone whose provider does not verify email addresses sign in as any user. The base protocol is [RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749), PKCE is [RFC 7636](https://datatracker.ietf.org/doc/html/rfc7636), and the current security advice is the [OAuth 2.0 security best current practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) (2025).

## Where OAuth vulnerabilities hide

* **Redirect URI matching**: prefix or wildcard matching, sub-domains, path traversal, and an open redirect on an allowed host that forwards the code.
* **State**: missing, not compared, or not bound to the browser session (login CSRF, and "connect your account" CSRF that links the attacker's identity to the victim).
* **PKCE**: not used, not required by the provider, or `plain` accepted where `S256` is expected.
* **Authorization codes**: reusable, long-lived, or not bound to the client and redirect URI that requested them.
* **Tokens in URLs**: the implicit flow or a `response_type` switch that puts an access token in the fragment, where scripts, the Referer header and logs can read it.
* **Scope**: scopes added at refresh time, or an API that never checks the scope a token carries ([a scope that is never validated](https://appsec-labs.com/oauth-scope-never-validated/)).
* **ID tokens and account linking**: audience and issuer not checked, accounts matched by email instead of issuer and subject, unverified email claims trusted.
* **Clients**: a client secret shipped in a mobile or single-page app.

## How to test OAuth, step by step

You need a test user at the identity provider, a second test user (the victim), two browser profiles and a proxy. If the app supports several providers, test each one: they validate differently.

### 1. Map the flow

Sign in once with the proxy recording. Note the authorize request, the callback and the token request, and every parameter in them:

```
GET /authorize?response_type=code
    &client_id=web-app
    &redirect_uri=https%3A%2F%2Fapp.example.com%2Foauth%2Fcallback
    &scope=openid%20email%20profile
    &state=Xk2p9vQ7mB4tR8wZ
    &nonce=Q4fT7yHn2LpW9cAe
    &code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
    &code_challenge_method=S256 HTTP/1.1
Host: login.example.com
```

Check which flow it is (`response_type`), whether `state`, `nonce` and `code_challenge` are there, and whether the token exchange happens in the browser or on the server.

### 2. Redirect URI matching

Keep the provider session and change only the `redirect_uri`. The provider must refuse every variant that is not registered, before it asks the user anything:

```
# signed in to the identity provider as your test user; does it send the code to a changed redirect_uri?
AUTHZ="https://login.example.com/authorize?response_type=code&client_id=web-app&scope=openid&state=t1"
for ru in "https://app.example.com/oauth/callback" \
          "https://app.example.com/oauth/callback/../logout?next=https://attacker.example/" \
          "https://app.example.com/oauth/callback?extra=1" \
          "https://app.example.com.attacker.example/oauth/callback" \
          "https://app.example.com@attacker.example/oauth/callback" \
          "https://staging.app.example.com/oauth/callback" \
          "http://app.example.com/oauth/callback" \
          "https://attacker.example/oauth/callback"; do
  loc=$(curl -s -o /dev/null -w '%{redirect_url}' -b idp-cookies.txt \
        "$AUTHZ&redirect_uri=$(jq -rn --arg u "$ru" '$u|@uri')")
  echo "$ru -> ${loc:0:90}"
done
```

A variant that the provider accepts on an allowed host still needs one more step: find a page on that host that sends the URL somewhere else (an open redirect, an external image, an analytics script). That is the chain that delivers the code to an attacker.

### 3. State and login CSRF

Start a sign-in with your attacker user, stop before the callback, and keep the callback URL. Open it in the victim's browser profile. If the victim ends up signed in as the attacker, or the attacker's identity is linked to the victim's account, the `state` check is missing:

```
# 1. the callback without state, and with a state from another browser session
curl -s -o /dev/null -w '%{http_code} %{redirect_url}\n' -b app-cookies.txt \
     "https://app.example.com/oauth/callback?code=$CODE"
curl -s -o /dev/null -w '%...