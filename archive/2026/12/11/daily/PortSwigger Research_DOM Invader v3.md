---
title: DOM Invader v3
url: https://portswigger.net/research/dom-invader-v3
source: PortSwigger Research
date: 2026-12-11
fetch_date: 2026-12-12T16:11:56.294458
---

# DOM Invader v3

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

# DOM Invader v3

[ ]

![Gareth Heyes](/content/images/profiles/callout_gareth_heyes_114px.png)

### [Gareth Heyes](/research/gareth-heyes)

Researcher

[@garethheyes](https://twitter.com/garethheyes)

* **Published:** Friday, 11 December 2026 at 11:02 UTC
* **Updated:** Friday, 11 December 2026 at 16:24 UTC

## The next invasion

![Cybernetic DOM Invader fires orange targeting beams at pixel aliens, supported by scanner drones, beneath the title 'DOM Invader v3'](/cms/images/6b/fc/d773-article-dom-invader-v3-article.png)

DOM Invader has been rewritten from the ground up. Version 3 is a new extension, written in TypeScript, that ships in Burp's browser in place of the original. Everything the original did still works: DOM sources and sinks, web messages, and [prototype pollution](/web-security/prototype-pollution) sources and gadgets. Every one of the original test cases passes.

On top of that, v3 adds new scans for [DOM clobbering](/web-security/dom-based/dom-clobbering), HTML attribute gadgets and URL parameters, and instruments the JSON and XML a page reads. It searches the page's memory, and checks whether an exploit really runs. It also tells you what a page's [Content Security Policy](/web-security/cross-site-scripting/content-security-policy) and Trusted Types will do to a finding before you spend time on it. And everything it does can be driven by an AI agent through a command API.

This post walks through what's new. Each section links to the public test cases that show its feature, so you can try it yourself. There are two sets:
[DOM Invader's test cases](https://portswigger-labs.net/dom-invader/), and
[its prototype pollution test cases](https://portswigger-labs.net/dom-invader-prototype-pollution/). Open them in Burp's browser with DOM Invader switched on.

DOM Invader v3 ships in [Burp 2026.12.2](https://portswigger.net/burp/releases/professional-community-2026-12-2).

[![DOM Invader feature showreal](/cms/images/61/7f/21d0-article-dom-invader-poster.png)](/cms/videos/e5/a0/c877caf3dd57-dom-invader-reel.mp4)

## Finding DOM XSS, and proving it

The core of DOM Invader hasn't changed: inject the canary into a source, and DOM Invader shows you every sink it reaches. V3 takes it a step further and allows you to confirm a vulnerability.

![A DOM XSS finding: the canary in element.innerHTML, with its Defences verdict, Confirmed, and Exploit, Confirm and Show](/cms/images/77/9b/dfd3-article-dom-xss.png)

Confirm
opens the finding's exploit in a background tab and waits for its payload to run. The payload's
alert
carries a number only that run knows, so a confirmation can't come from anything else. The finding is then marked Confirmed, Not confirmed (it didn't run in time: it may need a click, or the value is encoded or blocked), or Can't confirm.
Exploit
gives you the proof of concept, with the payload the sink needs: a script that loads a URL gets
`data:,alert(1)`, since a
`javascript:` URL doesn't run there.
Show
scrolls to the element and highlights it.

Try it:
[augmented-dom-innerhtml](https://portswigger-labs.net/dom-invader/testcases/augmented-dom-innerhtml/?x=), with your canary in
?x=
.
[augmented-dom-jquery](https://portswigger-labs.net/dom-invader/testcases/augmented-dom-jquery/) and the other
augmented-dom-
test cases cover more sinks.

### Will CSP or Trusted Types stop it?

Every sink that can lead to script now has a
Defences
verdict. It says what the frame's Content Security Policy and Trusted Types do to the canary in that sink:

* Not blocked:
  nothing in the policies stops it.
* Restricted:
  possible with more work. An example is HTML injection where inline scripts and handlers are blocked, so you'd look for script gadgets or [dangling markup](/web-security/cross-site-scripting/dangling-markup).
* Blocked:
  for example,
  `eval` without
  `'unsafe-eval'`.

Hover over a verdict for the reasons.

![Two sinks on a page with a nonce-based CSP: eval is Blocked (seen), and element.innerHTML is Restricted](/cms/images/6a/ec/5ab7-article-defences.png)

The policy comes from the frame's response headers and its tags. DOM Invader also records every violatio...