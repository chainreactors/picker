---
title: Pwned as intended: weaponizing documentation at scale
url: https://portswigger.net/research/pwned-as-intended
source: PortSwigger Research
date: 2026-12-12
fetch_date: 2026-12-13T15:10:33.232361
---

# Pwned as intended: weaponizing documentation at scale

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

# Pwned as intended: weaponizing documentation at scale

[ ]

![Zakhar Fedotkin](/content/images/profiles/callout_zakhar_fedotkin_114px.png)

### [Zakhar Fedotkin](/research/zakhar-fedotkin)

Researcher

[@zakfedotkin](https://twitter.com/zakfedotkin)

* **Published:** Saturday, 12 December 2026 at 17:00 UTC
* **Updated:** Saturday, 12 December 2026 at 17:00 UTC

![](/cms/images/35/0e/c18d-article-pwned_as_intended_blog-article.png)

### TLDR

This research uncovers a series of common infrastructure misconfigurations that lead to severe security vulnerabilities: authentication bypass through Akamai Pragma variable disclosure, platform-wide [XSS](/web-security/cross-site-scripting) by chaining Akamai EdgeWorkers [SSRF](/web-security/ssrf) with a [CSP](/web-security/cross-site-scripting/content-security-policy) bypass, and full read/write access to cloud storage through Akamai NetStorage misconfigurations, DoS and blind [XSS](/web-security/cross-site-scripting) through Envoy internal headers, XSS through AWS S3 GetObject response overrides.

### Table of contents

* [AWS S3 GetObject](#aws-s3-getobject)
* [Methodology](#methodology)
* [Case study: Envoy internal requests](#case-study-envoy-internal-requests)
* [Case Study: Akamai environment variables](#case-study-akamai-environment-variables)

+ [EdgeWorkers script debugging](#edgeworkers-script-debugging)
+ [EdgeWorkers SSRF](#edgeworkers-ssrf)
+ [Bypassing Content Security Policy](#bypassing-content-security-policy)
+ [Full control over the failover response](#full-control-over-the-failover-response)
+ [NetStorage API keys exposure](#netstorage-api-keys-exposure)

* [Open-Source Tool](#open-source-tool)
* [Defence and Takeaways](#defence)

### AWS S3 GetObject

While working on my "[Bypassing WAFs with the phantom $Version cookie](https://portswigger.net/research/bypassing-wafs-with-the-phantom-version-cookie)" research, I came across a library that uses HTTP query parameters to control AWS S3 response headers such as Content-Type, Cache-Control, etc. [The AWS documentation](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObject.html) includes a warning about this behavior:

`When you use these parameters, you must sign the request by using either an Authorization header or a presigned URL. These parameters cannot be used with an unsigned (anonymous) request.`

This gave me an idea: what if a proxy sitting in front of AWS S3 signs arbitrary GetObject requests using its own credentials? To test this hypothesis, I created a simple scan check that sends GET requests with the response-content-type parameter to identify websites that support this feature. Surprisingly, it worked on a large number of targets. Let's take this hilarious example from a banking application, where we can turn a harmless JavaScript file into an HTML page that triggers an alert with a single request:

`GET /vendor.js?response-content-type=text/html HTTP/1.1`

You may wonder how this works. And the answer is [AngularJS](/web-security/cross-site-scripting/contexts/client-side-template-injection). An old version of the framework literally contains an XSS gadget in its string constants:

`inertBodyElement.innerHTML =
'<svg><p><style><img src="</style><img src=x onerror=alert(1)//">';`

Because we control the response Content-Type, the browser interprets the JavaScript file as HTML and executes the alert() function.

Of course, triggering an alert in a JavaScript bundle is relatively harmless by itself. However, the impact becomes much more serious when applications store user-controlled content on cloud storage services such as AWS S3 and proxy blindly sign arbitrary URL parameters. Let's take a look at file upload case study. Server generates the download link to the file in format:

`Location: https://redacted.com/attachment/<id>?response-content-disposition=attachment;filename=file&response-content-type=application/octet-stream`

Normally, when a user clicks the link, the browser downloads the file. However, response header overrides can change this behavior and cause the browser to render the file as HTML instead. By itself, this might not look part...