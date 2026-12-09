---
title: Racing past HTTPS-First
url: https://portswigger.net/research/racing-past-https-first
source: PortSwigger Research
date: 2026-12-08
fetch_date: 2026-12-09T13:49:57.051886
---

# Racing past HTTPS-First

[Login](/users)

[ ]

Products    Solutions   [Research](/research) [Academy](/web-security)  Support    Company

[Customers](/customers) [About](/about) [Blog](/blog) [Careers](/careers) [Legal](/legal) [Contact](/contact) [Resellers](/support/reseller-faqs)

[My account](/users/youraccount) [Customers](/customers) [About](/about) [Blog](/blog) [Careers](/careers) [Legal](/legal) [Contact](/contact) [Resellers](/support/reseller-faqs)

[![Burp AT](/_ps-components/0.3.0/fragments/meganav/burp-at.svg) **Burp AT** Agentic AI that extends human-led pentesting.](/burp/burp-at)   [![Burp Suite DAST](/_ps-components/0.3.0/fragments/meganav/enterprise.svg) **Burp Suite DAST** The enterprise-enabled dynamic web vulnerability scanner.](/burp/dast)   [![Burp Suite Professional](/_ps-components/0.3.0/fragments/meganav/professional.svg) **Burp Suite Professional** The world's #1 web penetration testing toolkit.](/burp/pro)   [![Burp Suite Community Edition](/_ps-components/0.3.0/fragments/meganav/community.svg) **Burp Suite Community Edition** The best manual tools to start web security testing.](/burp/communitydownload)  [View all product editions](/burp)

[**Burp Scanner**

Burp Suite's web vulnerability scanner

![Burp Suite's web vulnerability scanner'](/_ps-components/0.3.0/fragments/meganav/burp-suite-scanner.jpg)](/burp/vulnerability-scanner)

[**Attack surface visibility** Improve security posture, prioritize manual testing, free up time.](/solutions/attack-surface-visibility)   [**CI-driven scanning** More proactive security - find and fix vulnerabilities earlier.](/solutions/ci-driven-scanning)   [**Application security testing** See how our software enables the world to secure the web.](/solutions)   [**DevSecOps** Catch critical bugs; ship more secure software, more quickly.](/solutions/devsecops)   [**Penetration testing** Accelerate penetration testing - find more bugs, more quickly.](/solutions/penetration-testing)   [**Automated scanning** Scale dynamic scanning. Reduce risk. Save time/money.](/solutions/automated-security-testing)   [**Bug bounty hunting** Level up your hacking and earn more bug bounties.](/solutions/bug-bounty-hunting)   [**Compliance** Enhance security monitoring to comply with confidence.](/solutions/compliance)

[View all solutions](/solutions)

[**Product comparison**

What's the difference between Pro and DAST?

![Burp Suite Professional vs Burp Suite DAST](/_ps-components/0.3.0/fragments/meganav/burp-suite.jpg)](/burp/dast/resources/dast-vs-professional)

[**Support Center** Get help and advice from our experts on all things Burp.](/support)   [**Documentation** Tutorials and guides for Burp Suite.](/burp/documentation)   [**Get Started - Professional** Get started with Burp Suite Professional.](/burp/documentation/desktop/getting-started)   [**Get Started - DAST** Get started with Burp Suite DAST.](/burp/documentation/dast/setup)   [**Downloads** Download the latest version of Burp Suite.](/burp/releases)

[Visit the Support Center](/support)

[**Downloads**

Download the latest version of Burp Suite.

![The latest version of Burp Suite software for download](/_ps-components/0.3.0/fragments/meganav/latest-burp-suite-software-download.jpg)](/burp/releases)

[ ]

Articles

* [Overview](/research)
* [ ]

  Core Topics

  [Black Hat](/research/black-hat)
  [XSS](/research/cross-site-scripting-research)
  [Request Smuggling](/research/request-smuggling)
  [Template Injection](/research/template-injection)
  [Top 10 Hacking Techniques](/research/top-10-web-hacking-techniques)
* [Articles](/research/articles)
* [ ]

  Meet the Researchers

  [James Kettle](/research/james-kettle)
  [Gareth Heyes](/research/gareth-heyes)
  [Zakhar Fedotkin](/research/zakhar-fedotkin)
  [Tom Stacey](/research/tom-stacey)
* [Talks](/research/talks)
* [RSS](/research/rss)

# Racing past HTTPS-First

[ ]

![Gareth Heyes](/content/images/profiles/callout_gareth_heyes_114px.png)

### [Gareth Heyes](/research/gareth-heyes)

Researcher

[@garethheyes](https://twitter.com/garethheyes)

* **Published:** Tuesday, 8 December 2026 at 14:28 UTC
* **Updated:** Tuesday, 8 December 2026 at 14:28 UTC

![An illustration showing a car racing past a HTTPS-First barrier](/cms/images/c6/59/00fd-article-racing-post-article.png)

## Solving "CORS vulnerability with trusted insecure protocols" in Chrome 157

How a mismatch between two checks in Chrome's HTTPS-Upgrades code lets a page force a plain-HTTP top-level navigation, and why that brings a PortSwigger lab back to life.

Since Chrome 154, "Always Use Secure Connections" is on by default. Chrome upgrades every http:// navigation to https://. If that fails, it shows an "ask before HTTP" warning instead of quietly falling back. That breaks the official solution to our
[CORS vulnerability with trusted insecure protocols](https://portswigger.net/web-security/cors/lab-breaking-https-attack) lab, which needs the victim to load an [XSS](/web-security/cross-site-scripting) on an
HTTP-only
subdomain.

## The bug: two checks that disagree

So we needed a way to create a race condition that would allow us to load a http URL and solve the lab. I looked at the Chrome source code and found the back/forward cache could be useful.

Here's the relevant part of HttpsUpgradesInterceptor::MaybeCreateLoaderOnHstsQueryCompleted:

`// If this is a back/forward navigation to a failed upgrade, then don't
// intercept to upgrade the navigation.
auto* entry = web_contents->GetController().GetPendingEntry();
if (entry && entry->GetTransitionType() &
ui::PAGE_TRANSITION_FORWARD_BACK &&

    tab_helper->has_failed_upgrade(url)) {
  RecordNavigationRequestSecurityLevel(
      NavigationRequestSecurityLevel::kInsecure);

  std::move(callback).Run({});   // <-- load over HTTP, no upgrade
  return;
}`

And here's the check in HttpsUpgradesNavigationThrottle::WillStartRequest that's meant to show the warning in that case:

`if ((handle->GetPageTransition() & ui::PAGE_TRANSITION_FORWARD_BACK &&
     tab_helper->has_failed_upgrade(handle->GetURL())) &&
    !handle->GetURL().SchemeIsCryptographic()) {
  if (IsInterstitialEnabled(interstitial_state_)) {
    ... // show the "ask before HTTP" warning`

The two conditions don't test the same thing:

* Interceptor: "Is the controller's pending entry back/forward?" There's one pending entry per tab, shared by every frame in it.
* Throttle: "Is this navigation back/forward?"

The url checked against has\_failed\_upgrade is the URL being requested, not the pending entry's URL.

So the bypass needs:

1. A tab where http://stock.LAB/?…XSS… has already failed an upgrade. That just takes one blocked navigation to it.

2. A back/forward pending entry belonging to some other frame in that tab, e.g. an iframe doing history.back().

3. An ordinary (link/script) main-frame navigation to the same http://stock.LAB/?…XSS... URL that reaches the interceptor while (2) is still pending.

In that state the interceptor skips the upgrade. The throttle sees a non-back/forward navigation and lets it through. Since there was no upgrade, there's no fallback redirect, so WillRedirectRequest never shows the warning either. The navigation loads over plain HTTP.

The race window is wide. The interceptor's check runs after an async HSTS lookup (a Mojo round trip). The iframe's back navigation stays pending for a full network round trip to the exploit server (~70 ms from the victim). In practice the very first attempt won.

## The full exploit

The exploit works as follows:

* window.open(xss) opens a popup to the stock XSS. Chrome blocks it, but records that this URL failed to upgrade in the popup's tab.
* After three seconds, the exploit page navigates the popup back to /exploit?race, so your script runs in that tab again.
* The popup loads an iframe and, once the page has loaded, navigates the iframe to a second URL. This gives the iframe a history entry to go back to.
* The popup then navigates itself to the XSS URL and immediately ...