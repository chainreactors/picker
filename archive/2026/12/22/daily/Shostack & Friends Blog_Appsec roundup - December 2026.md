---
title: Appsec roundup - December 2026
url: https://shostack.org/blog/appsec-roundup-dec-2026/
source: Shostack & Friends Blog
date: 2026-12-22
fetch_date: 2026-12-23T08:02:19.235838
---

# Appsec roundup - December 2026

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
3. Appsec roundup - December 2026

Shostack + Friends Blog

# Appsec roundup - December 2026

Adam Shostack, Shostack + Associates

LLMs, LLMs some formal methods, and more LLMs.
![a photograph of a robot, sitting in a library, working on a jigsaw puzzle. The robot holds up the jigsaw puzzle, and snow is falling inside the library](/images/blog/img/2025/appsec-roundup-winter-1000w.png)

This month leads off with a pair of posts on strategic responses
to LLMs. The first is [Preparing Critical Services for AI-Driven Cyber
Risk](https://www.linkedin.com/pulse/warning-before-wave-preparing-critical-ee7re/) by the Alliance for Critical Infrastructure. The second
is  [200 days into the frontier: What we know and what to do now](https://www.jpmorganchase.com/about/technology/blog/frontier-ai)
by the JPMorganChase’s Global Technology Leadership Team.

I really like the four questions from the Alliance: What can we not
afford to lose, How quickly can we act, Have we proved we can
recover, and Who owns the remaining risk?

The JPMorgan post is longer, and I might quibble a bit, but having
them say “Make technology currency non-negotiable” is a big deal,
as is “Build security in, not on.”

It could easily have led off with articles on ARTEX or
cryptography. Brian Krebs has a great overview of ARTEX, [AI Attack Tools are Making Margin Calls on Tech
Debt](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/), quoting Patrick Gray, “for too long people really have
relied on the fact that there aren’t enough man hours in the
underground to go and exploit everything, and AI changes that.”
There was also a lot of sturm und drag in the cryptography space,
which we’ve been tracking in [Pointers to cryptographic analysis](https://shostack.org/blog/pointers-to-cryptographic-analysis/).

### AI

* Lenny Zeltzer posted [Tips for Leaders on
  Delegating Security Work to AI Agents](https://zeltser.com/delegating-security-to-ai-agents-tips), which includes some
  nice models of what AI can do (read, write, send outside a team,
  spend, or delete) and more.
* The State of California has filed suit against Open AI, alleging
  that OpenAI “engaged in unlawful, unfair, or fraudulent acts or
  practices, which constitute unfair competition” and that OpenAI
  has created a public nuisance. The complaint is [here](https://oag.ca.gov/system/files/attachments/press-docs/complaint-oai-cyber.pdf).
* As noted above, ARTEX has a lot of people having
  problems. Reuters reports on [Allstate investigates AI-driven cyberattacks, sees
  no material financial impact](https://www.reuters.com/legal/government/allstate-investigates-ai-driven-cyberattacks-sees-no-material-financial-impact-2026-12-15/), which is interesting and
  proabably hinges on the vague definitions of materiality. But it
  may also reflect that the AI tools don’t yet have a pipeline to
  the markets which buy pilfered copies of data. **Yet**. Expect the
  market to address the gap.
* Rad Kawar at Thinkst notes that you can [Ask Artex to shut itself down](https://blog.thinkst.com/2026/12/ask-artex-to-shut-itself-down.html), which is a
  result not of it being a good guy tool, but of it using LLMs.
* Cryptography: Also noted above and repeated for those skimming, [Pointers to cryptographic analysis](https://shostack.org/blog/pointers-to-cryptographic-analysis/)

### Threat Modeling

* Kurt Schlosser has a story about a [Startup
  uses motion sensors and AI to tell families when an aging parent’s
  routine changes](https://www.geekwire.com/2026/startup-uses-motion-sensors-and-ai-to-tell-families-when-an-aging-parents-routine-changes/). They recognized that privacy could be a huge
  threat to their business, and designed a system with privacy by
  design. Very cool. [Thessai](https://thessai.com/)’s tag line is “Know that your elders are safe without invading their privacy.”

### Appsec

* Google announced Anneal, an experimental tool for [Formal verification for Rust programs in Lean 4](https://github.com/google/anneal)
* A group of folks have released [Verified Garbage](https://github.com/pyca/verified-garbage) “is an experimental cryptography library,
  implemented entirely by LLMs. All of the cryptography primitives
  are formally verified using Lean.” I’m curious what precisely
  it’s verifying.
* Hillel Wayne has a post about [Formal Methods Theater](https://buttondown.com/hillelwayne/archive/formal-methods-theater/) on their
  substack.
* Anthropic released [Rattle](https://github.com/anthropics/rattle), a “research preview” of a language
  with some formal verification. Only a few days later, Modestas
  Valauskas released [Three bugs in Anthropic's verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/). His
  discussion is worth reading to help contextualize formal methods.
* Vulnerability database specialist Jericho has a deep series on [VDB Woes: A series about the problems that make “simple” vulnerability databases not so simple.](https://jericho.blog/2026/12/01/vdb-woes-a-series-about-the-problems-that-make-simple-vulnerability-databases-not-so-simple/)

### Regulation

* On December 11, the Australian Signals Directorate's Australian Cyber Security Centre (ASD's ACSC) published joint guidance for the adoption of Agentic AI with the Canadian Centre for Cyber Security (Cyber Center), New Zealand's National Cyber Security Centre (NCSC-NZ), United Kingdom's National Cyber Security Centre (NCSC-UK), United States’ Cybersecurity and Infrastructure Security Agency (CISA), and United States' National Security Agency (NSA). It updates an earlier joint release to now include guidance about agent harnesses, including a recommended best practice to treat the harness itself as a security-critical component that should be included in threat models. The
  [full guidance is on the Australian site](https://www.cyber.gov.au/news/updated-joint-guidance-on-careful-adoption-of-agentic-ai-services).

---

### Shostack + Associates News

* Adam’s talk at OWASP is featured in SC’s [OWASP Global AppSec: Paradigm shifts and circular
  code-checking](https://www.scworld.com/resource/owasp-global-appsec-paradigm-shifts-and-circular-code-checking)
* Adam was a featured guest in [Uncompromised: Anticipate the Threat](https://shostack.org/blog/archimedes-grand-rounds-uncompromised-anticipate-the-threat/) by
  Archimedes, and the recording is available.

Image by midjourney: ”a photograph of a robot, sitting in a library, working on a jigsaw puzzle. The robot is spotlighted by light streaming in through a small window, through which you can it's snowing.” I appreciate how this one is holding up the jigsaw and it’s snowing inside, both demonstrating AI is bad at concepts.

Originally published by Adam on 22 Dec 2026

Categories:
  [ai](/blog/category/ai)
  [application security](/blog/category/application-security)
  [software engineering](/blog/category/software-engineering)
  [security](/blog/category/security)

## Our Favorite Content

[General threat modeling posts](/blog/category/threat-modeling)

[The Security Principles of Saltzer and Schroeder, illustrated with Star Wars](/blog/the-...