---
title: What damage can you do with response header injection?
url: https://portswigger.net/research/response-header-injection
source: PortSwigger Research
date: 2026-12-17
fetch_date: 2026-12-18T07:27:14.951435
---

# What damage can you do with response header injection?

[![PortSwigger](/_ps-components/0.25.0/components/images/site-header-logo-light-surface.svg)![](/_ps-components/0.25.0/components/images/site-header-logo-light-surface.svg)](/)

Products Solutions [Research](/research) [Academy](/web-security) Support Company

[Log in](/users)

Burp Suite products

[Burp ATAgentic AI that extends human-led pentesting.](/burp/burp-at) [Burp Suite DASTDAST with pentester depth, across your whole portfolio.](/burp/dast)[Burp Suite ProfessionalThe world’s number one web penetration testing toolkit.](/burp/pro) [Burp Suite Community EditionThe best manual tools to start web security testing.](/burp/communitydownload)

Explore

[Overview](/burp/burp-at)[Get started](/burp/burp-at/get-started)[Pricing](/burp/burp-at/pricing)[Documentation](/burp/documentation/desktop/burp-at)

[Get started](/burp/burp-at/get-started)[View pricing](/burp/burp-at/pricing)

Behind Burp AT

[The beast needs a cage](/blog/the-beast-needs-a-cage-whats-next-for-appsec-post-mythos)[Can AI do novel security research?](/research/can-ai-do-novel-security-research)[Talks from PortSwigger Research](/research/talks)

Explore

[Overview](/burp/dast)[Features](/burp/dast/features)[Burp Scanner](/burp/vulnerability-scanner)[Hosting options](/burp/dast/hosting-options)[Burp Suite ecosystem](/burp/ecosystem)[Customer stories](/customer-stories/dast)

[Request a demo](/burp/dast/trial)[Pricing](/burp/dast/pricing)

Resources

[Getting started](/burp/dast/resources)[DAST or Professional?](/burp/dast/resources/dast-vs-professional)[Use cases](/burp/dast/resources/use-cases)[Customer support](/burp/dast/resources/customer-support)[Video tutorials](/burp/dast/resources/video-tutorials)[Stakeholder intro template](/burp/dast/resources/introduce-enterprise-edition)[How to evaluate a scanner](/burp/dast/resources/how-to-evaluate-a-web-vulnerability-scanner)[FAQs](/burp/dast/resources/faqs)

Explore

[Overview](/burp/pro)[Features](/burp/pro/features)[Workflow](/burp/pro/workflow)[Burp AT](/burp/burp-at)[Burp MCP Server](/burp/pro/mcp-server)[Burp Scanner](/burp/vulnerability-scanner)[Customer stories](/customer-stories)

[Try for free](/burp/pro/trial)

Get certified

[Burp Suite Certified Practitioner](/web-security/certification)[How to prepare](/web-security/certification/how-to-prepare)[How it works](/web-security/certification/how-it-works)[Practice exam](/web-security/certification/practice-exam)

Get started

[Download Community Edition](/burp/communitydownload)[Getting started guide](/burp/documentation/desktop/getting-started)[Learn in the Web Security Academy](/web-security)[Compare editions](/burp)

[Download](/burp/communitydownload)

[View all product editions](/burp) [Compare Professional and DAST](/burp/dast/resources/dast-vs-professional)

By goal

[Application security testingSee how Burp Suite secures the web.](/solutions)[Attack surface visibilityPrioritise manual testing and free up time.](/solutions/attack-surface-visibility)[CI-driven scanningFind and fix vulnerabilities earlier.](/solutions/ci-driven-scanning)[DevSecOpsShip more secure software, more quickly.](/solutions/devsecops)[Automated scanningScale dynamic scanning and reduce risk.](/solutions/automated-security-testing)[ComplianceComply with confidence.](/solutions/compliance)

By practice

[Penetration testingFind more bugs, more quickly.](/solutions/penetration-testing)[Bug bounty huntingLevel up and earn more bounties.](/solutions/bug-bounty-hunting)

By team

[Organisations](/organizations)[Testers](/testers)[Developers](/developers)

[View all solutions](/solutions)

PortSwigger Research

[Overview](/research)[Articles](/research/articles)[Talks](/research/talks)[RSS feed](/research/rss)

Core topics

[Black Hat](/research/black-hat)[Cross-site scripting](/research/cross-site-scripting-research)[Request smuggling](/research/request-smuggling)[Template injection](/research/template-injection)[Top 10 web hacking techniques](/research/top-10-web-hacking-techniques)

Meet the researchers

[James Kettle](/research/james-kettle)[Gareth Heyes](/research/gareth-heyes)[Zakhar Fedotkin](/research/zakhar-fedotkin)[Tom Stacey](/research/tom-stacey)

[View all research](/research/articles)

Web Security Academy

[Academy homeFree, online web security training.](/web-security)[DashboardPick up where you left off.](/web-security/dashboard)[Learning pathsStructured routes through each topic.](/web-security/learning-paths)[All topicsEvery vulnerability class we teach.](/web-security/all-topics)

Practise

[All labs](/web-security/all-labs)[Mystery labs](/web-security/mystery-lab-challenge)[Hall of fame](/web-security/hall-of-fame)

Get certified

[Burp Suite Certified Practitioner](/web-security/certification)[How to prepare](/web-security/certification/how-to-prepare)[Practice exam](/web-security/certification/practice-exam)[FAQs](/web-security/certification/frequently-asked-questions)

[Start learning](/web-security)

Get help

[Support centerHelp and advice from our experts.](/support)[DocumentationTutorials and guides for Burp Suite.](/burp/documentation)[DownloadsThe latest version of Burp Suite.](/burp/releases)

Get started

[Burp Suite Professional](/burp/documentation/desktop/getting-started)[Burp Suite DAST](/burp/documentation/dast/setup)[Burp AT](/burp/documentation/desktop/burp-at)

[Visit the support center](/support)

PortSwigger

[Customers](/customers)[About](/about)[Careers](/careers)[Blog](/blog)

Get in touch

[Contact](/about/contact)[Resellers](/support/reseller-faqs)[Legal](/legal)

Products

Burp ATAgentic AI that extends human-led pentesting.

Explore

[Overview](/burp/burp-at)[Get started](/burp/burp-at/get-started)[Pricing](/burp/burp-at/pricing)[Documentation](/burp/documentation/desktop/burp-at)

Behind Burp AT

[The beast needs a cage](/blog/the-beast-needs-a-cage-whats-next-for-appsec-post-mythos)[Can AI do novel security research?](/research/can-ai-do-novel-security-research)[Talks from PortSwigger Research](/research/talks)

[Get started](/burp/burp-at/get-started)[View pricing](/burp/burp-at/pricing)

   Burp Suite DASTDAST with pentester depth, across your whole portfolio.

Explore

[Overview](/burp/dast)[Features](/burp/dast/features)[Burp Scanner](/burp/vulnerability-scanner)[Hosting options](/burp/dast/hosting-options)[Burp Suite ecosystem](/burp/ecosystem)[Customer stories](/customer-stories/dast)

Resources

[Getting started](/burp/dast/resources)[DAST or Professional?](/burp/dast/resources/dast-vs-professional)[Use cases](/burp/dast/resources/use-cases)[Customer support](/burp/dast/resources/customer-support)[Video tutorials](/burp/dast/resources/video-tutorials)[Stakeholder intro template](/burp/dast/resources/introduce-enterprise-edition)[How to evaluate a scanner](/burp/dast/resources/how-to-evaluate-a-web-vulnerability-scanner)[FAQs](/burp/dast/resources/faqs)

[Request a demo](/burp/dast/trial)[Pricing](/burp/dast/pricing)

Burp Suite ProfessionalThe world’s number one web penetration testing toolkit.

Explore

[Overview](/burp/pro)[Features](/burp/pro/features)[Workflow](/burp/pro/workflow)[Burp AT](/burp/burp-at)[Burp MCP Server](/burp/pro/mcp-server)[Burp Scanner](/burp/vulnerability-scanner)[Customer stories](/customer-stories)

Get certified

[Burp Suite Certified Practitioner](/web-security/certification)[How to prepare](/web-security/certification/how-to-prepare)[How it works](/web-security/certification/how-it-works)[Practice exam](/web-security/certification/practice-exam)

[Try for free](/burp/pro/trial)

   Burp Suite Community EditionThe best manual tools to start web security testing.

Get started

[Download Community Edition](/burp/communitydownload)[Getting started guide](/burp/documentation/desktop/getting-started)[Learn in the Web Security Academy](/web-security)[Compare editions](/burp)

[Download](/burp/communitydownload)

[View all product editions](/burp)[Compare Professional and DAST](/burp/dast/resources/dast-vs-professional)

S...