---
title: The criticality dial is stuck at 11
url: https://shostack.org/blog/the-criticality-dial-is-stuck-at-11/
source: Shostack & Friends Blog
date: 2026-12-15
fetch_date: 2026-12-16T13:04:29.424867
---

# The criticality dial is stuck at 11

[Skip to main content](#main-content)

[![Shostack and Associates logo, click for Homepage](/img/Shostack-logo-white.png)](/)

* [About](/about)
  + [Shostack + Associates](/about)
  + [Adam Shostack](/about/adam)
  + [Our Partners](/partners)
* [Services](/training)
  + [Training](/training)
  + [Accelerator](/secure-design-accelerator)
  + [Speaking Requests](/speaking)
  + [Consulting](/consulting)
* [Resources](/resources)
  + [Overview](/resources)
  + [Threat Modeling](/resources/threat-modeling)
  + [Books](/books)
  + [Games](/tm-games)
  + [Cyber Public Health](/resources/cyber-public-health)
  + [Lessons Learned](/resources/lessons)
  + [Videos](/resources/videos)
  + [Whitepapers](/resources/whitepapers)
* [Blog](/blog)
* [Contact](/contact)

1. [Shostack + Associates](/)
2. [Blog](/blog)
3. The criticality dial is stuck at 11

Shostack + Friends Blog

# The criticality dial is stuck at 11

Adrienne Dandy, Shostack + Associates

AI is finding more vulnerabilities than anyone can fix. Hype makes that harder.
![A small friendly robot calmly files vulnerability tickets in a wall of orderly and calm cubbies. There's a specific cubby, marked with an orange tag, for critical filings.](/images/blog/img/2026/vulnerability-response-should-be-boring-1000w.jpeg)

In late October, a friend I worked with while I was in a PSIRT role contacted me to ask whether I was dealing with the impact of PHP2Shell and/or Node2Shell (to which I replied that I was thankful for changing my program management focus from incident response to threat modeling). He jokingly asked whether I’d modeled the threat of two major vulnerabilities in a week causing incident responders to decide they have no more \*\*\*\*\* to give. And that was before Java4Shell was announced on November 17. With three named memory corruption vulnerabilities announced in less than a month, you could be excused for thinking that the internet is doing terrible but effective advertisement for SSI’s new [The Bug We Let Live podcast](https://podcast.softwaresafety.org/).

That conversation about PHP2Shell and Node2Shell didn’t happen in a vacuum. It’s been a year of excitement about AI-driven vulnerability discovery, and Anthropic’s [Project Glasswing](https://www.anthropic.com/glasswing) is the best-known example. The pitch is appealing: use frontier models to find the serious bugs before attackers do, and give defenders a head start. Finding these bugs is worth doing, and frontier models may be very good at it. I don’t mind the volume. I mind the urgency stamped on it, because the way everything is labelled urgent is overwhelming defenders everywhere and leaving us less secure.

### Seven months of Glasswing: has the juice been worth the squeeze?

Since Project Glasswing launched in April and Adam [wrote about their initial update](https://shostack.org/blog/vuln-finding-two-inflection-points/), Patrick Garrity of VulnCheck has consistently tracked Project Glasswing. His [seven-month analysis](https://www.vulncheck.com/blog/anthropic-glasswing-november-update) includes a number I keep coming back to. In September, he found that Claude had rated 91.5% of the findings in Anthropic’s ledger critical or high. Maintainers, looking at the same findings, rated 51.3% that way. That’s a criticality dial that looks stuck at 11. And so far, just two of the 442 CVEs Garrity attributes to Anthropic have been exploited in the wild.

Garrity is clear that AI is a valuable tool for finding vulnerabilities and I agree. To me, the issue is that Glasswing launched by declaring a 'Mythos era' of 'thousands of high- and critical-severity' flaws, turning a high-noise scanning effort into a megaphone for executive attention.

### Getting the alarm level right

Attention isn’t always the enemy. Names, logos, and loud announcements arguably helped Heartbleed and Log4Shell get patched. I watched it happen in real time, starting in a PSIRT (Product Security Incident Response Team) a year before Heartbleed, and working in PSIRTs for 12 years across 3 public companies. So I know that there are bugs that deserve some alarm. The trouble is that resources are limited, so treating every finding as a crisis will inevitably misprioritize resources. When everything's a crisis, nothing is. When I mentored newer program managers in customer communications, I always pointed out that both a too-high and a too-low impact assessment for a vulnerability put our customers in danger of misprioritizing our fix relative to the ones they had to schedule for other vendors, or worse, to stop trusting our guidance if we were perceived as "crying wolf" over vulnerability severity. The question for Glasswing isn’t whether its findings matter. It’s whether presenting them at this volume, with this framing, spends the attention the next Log4Shell will need.

Glasswing’s work can be important at the same time that it’s overhyped. I’d argue both that it is overhyped and that the hype isn’t incidental. Glasswing sits inside an industry whose business narrative depends on being “world-changing”. That narrative is a poor fit for Appsec vulnerability disclosure and remediation, which I've seen at its most effective when it's repeatable and evidence-based: a defined intake process, a consistent way to assess each finding against the actual code base that the vulnerability impacts, a schedule development teams can plan around, and an impact analysis that can be understood by customers planning their own updates. At its best, vulnerability response is boring most of the time, with occasional sleepless nights for truly dangerous, widespread, and public bugs.

I’ve been asked how anyone is supposed to know the business impact of a vulnerability. The honest answer is that a maintainer can't know the impact to every project a component is used in, and a vendor can’t know the impact to each of their customers, which speaks directly to the disparity between the Glasswing ledger findings ratings compared to the maintainer ratings. Microsoft certainly doesn’t know what’s on your SQL Server. It can tell you what the flaw could allow an attacker to do and under what conditions but not whether your instance holds payroll data or a test database, which is why a severity score like CVSS describes the flaw, not your risk. Splitting the question into parts helps. The vendor supplies the technical impact and the conditions for exploitation, shared data supplies the likelihood of exploitation, and you supply the context, such as how exposed the system is, what it holds, and what other controls surround it.

The likelihood piece is where good evidence exists. CISA’s [Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) records what attackers are using in the wild. FIRST’s [Exploit Prediction Scoring System (EPSS)](https://www.first.org/epss/) estimates the probability that a vulnerability will see exploitation activity in the next 30 days, drawing on data such as published exploit code and observed attacks. Vendors add their own exploitability ratings, which reflect how well they understand their code (though I've written enough security advisories to know that "there's no evidence of exploitation" is part of the template for everything except those sleepless night advisories). Frameworks like [SSVC](https://www.cisa.gov/resources-tools/resources/stakeholder-specific-vulnerability-categorization-ssvc), from Carnegie Mellon’s CERT Coordination Center and CISA, combine these inputs with local context to produce a decision (track, attend, or act) instead of a single score. None of it is perfect: exploitation data lags, and predictions are probabilities, not guarantees. But the result is consistent, auditable, independent of who found the bug or how loudly it was announced and can be used to make data-driven decisions. Someone still has to supply the local context and make the call, which is where the next problem starts.

### Capacity...