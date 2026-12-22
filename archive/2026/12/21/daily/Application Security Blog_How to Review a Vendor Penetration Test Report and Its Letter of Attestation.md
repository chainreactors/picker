---
title: How to Review a Vendor Penetration Test Report and Its Letter of Attestation
url: https://appsec-labs.com/how-to-review-a-vendor-penetration-test-report/
source: Application Security Blog
date: 2026-12-21
fetch_date: 2026-12-22T08:08:40.264501
---

# How to Review a Vendor Penetration Test Report and Its Letter of Attestation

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
/ How to Review a Vendor Penetration Test…

Application Security

# How to Review a Vendor Penetration Test Report and Its Letter of Attestation

A reviewer's guide to a vendor's penetration test: the scope it should cover, the parts of a credible report, what a letter of attestation proves, how to read dates, retests and severity, and the red flags.

December 21, 2026
·11 min read

To review a vendor's penetration test report, check five things: what was tested and what was left out, who tested it and when, how each finding is described and rated, whether the fixes were retested, and whether the letter of attestation matches the report. A letter alone proves little. The report behind it, read with the questions below, tells you whether the test covered the product you are about to trust with your data.

**Contents**

* [What a vendor's penetration test should cover](#what-to-cover)
* [What a credible report contains](#credible-report)
* [What a letter of attestation is, and what it is not](#letter-of-attestation)
* [Reading scope, dates, retests and severity](#reading-the-details)
* [Red flags](#red-flags)
* [Questions to ask the vendor](#questions-to-ask)
* [Frequently asked questions](#faq)

## What a vendor's penetration test should cover

Start from what the vendor's product will do for you, not from what the report says it covered. If you will send customer data to the product through its API, sign your staff in through its web app and manage the account from its admin console, all three belong in scope. A test that covered only the marketing site, or only one of two apps, answers a question you did not ask.

For a typical software-as-a-service product, a sound scope includes:

* **The production application, or a faithful copy of it.** A staging environment is fine when it runs the same code and configuration; ask how it differs from production.
* **Every way in:** the web app, the public API, the mobile apps if you will use them, and the sign-in flows, single sign-on included.
* **Testing while signed in, with more than one role.** Most serious flaws sit behind the login: one user reading another user's records, or an ordinary user reaching an admin action. A test with a single account cannot find them.
* **Separation between customer accounts.** In a product that serves many customers from one system, the test should show that one customer cannot read or change another customer's data. For you, as one of those customers, this is often the most important line in the report.
* **The parts of the infrastructure in the vendor's own hands:** exposed hosts, storage buckets and the configuration of the cloud services the product runs on, as far as the cloud provider's terms allow.

Published methods help you judge depth. The [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) and the [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) describe what a thorough application test looks at, and [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) covers the planning and reporting of security testing in general. A report that names its method and maps its tests to one of them is far easier to judge than one that only promises industry best practice.

Components the vendor does not control, such as the cloud provider's own platform or a payment processor, are normally out of scope. That is reasonable, as long as the report says so and the vendor can tell you how it relies on those providers.

## What a credible report contains

A credible report lets a stranger understand what was done, what was found and how sure the testers are of it. Look for these parts:

* **An executive summary** that states the overall result in plain words, with the number of findings at each severity.
* **The scope and the method:** the exact targets (domains, apps, API versions), the user roles used, the dates of testing, and what was excluded and why.
* **Each finding on its own:** a title, a severity with the reason for it, the affected part of the product, the steps or the request that show the issue (the proof of concept), the impact in business terms, and a specific fix.
* **Evidence you could repeat:** requests and responses, screenshots, or both, enough for the vendor's engineers to reproduce the issue without asking.
* **The retest result** of each finding, when a retest was done: fixed, partly fixed or still open, with the date it was checked.
* **The testing company's name, the report date and a version**, so you know which edition you are reading.

Vendors often share a summary or a redacted copy instead of the full report, because the full report describes how to attack their product. That is a fair position. A summary should still carry the scope, the dates, the count of findings at each severity and their status today. A redacted report should hide technical details, not whole findings: if the numbering jumps from finding 3 to finding 7, ask what the missing ones were about.

Findings that are well written read like instructions a developer could follow. A finding that says only that something is vulnerable, with no request, no affected page and no fix, tells you that nobody looked closely, whatever its severity.

## What a letter of attestation is, and what it is not

A letter of attestation is a short, signed statement from the testing company: which company and product were tested, what the scope was, when the testing took place and how it was done. Vendors share it because it is safe to share: it shows that a test happened without describing how to break in. Our page on [what a penetration test letter of attestation holds](https://appsec-labs.com/penetration-test-letter-of-attestation/) explains each part and links a sample letter.

A letter is not the report. It does not describe the findings and it cannot show the depth of the testing. Many testing companies leave the findings out of the letter on purpose, because a letter is made to be passed around. Nor is a letter a verdict: one test cannot prove that a product has no weaknesses or meets a standard, and a letter that claims either is claiming too much. When the result matters to your review, ask for the report or a summary of it, with the findings by severity and the status of each.

Check a letter against these points:

* It names the testing company, and that company is independent of the vendor, not the vendor's own team writing on its own letterhead.
* It names the product and the scope you care about, not another product of the same vendor.
* It gives the test dates, and they are ...