---
title: Numa: reading the manual behind the IOCs
url: https://andpalmier.com/posts/numa-manual-behind-iocs/
source: Over Security
date: 2026-12-28
fetch_date: 2026-12-29T08:59:54.833594
---

# Numa: reading the manual behind the IOCs

[↓
Skip to main content](#main-content)

[Andrea Palmieri @andpalmier](/)

[Home](/ "Andrea Palmieri @andpalmier")[About](/about/ "About me")

`⌘K`

[ ]

Close menu

[Home](/)

[About](/about/)

![Numa: reading the manual behind the IOCs](/posts/numa-manual-behind-iocs/featured_hu_c8640875c3975221.jpg)

1. [Andrea Palmieri @andpalmier](/)/
2. [Posts](/posts/)/
3. [Numa: reading the manual behind the IOCs](/posts/numa-manual-behind-iocs/)/

# Numa: reading the manual behind the IOCs

28 December 2026·26 mins

[Threat Intelligence](/tags/threat-intelligence/)[Detection Engineering](/tags/detection-engineering/)[LLM](/tags/llm/)[AI](/tags/ai/)[Security Research](/tags/security-research/)[Agentic Offensive Frameworks](/tags/agentic-offensive-frameworks/)[Threat Hunting](/tags/threat-hunting/)

Author

Andrea Palmieri

Deep dives into malware, phishing, and threat intelligence. Eternal noob and AS Roma fan.

ARTEX and friends -
This article is part of a series.

[Part 1:
ARTEX: reading the source behind the IOCs](/posts/artex-source-behind-iocs/)

[Part 2:
Beyond ARTEX: what 14 AI pentest tools give away](/posts/agentic-frameworks-beyond-artex/)

Part 3:
This Article

## Introduction

This post closes the year, and my series on AOFs (Agentic Offensive Frameworks). It all started with the [ARTEX post](/posts/artex-source-behind-iocs/), where I checked published indicators against ARTEX’s code, and in [part 2](/posts/agentic-frameworks-beyond-artex/) I did the same for 14 more tools. This time, however, I had no code at all.

Earlier this month, [Eyal Sela](https://twitter.com/eyalsela), security researcher and Director of Threat Intelligence at Gambit Security, sent me 3 Markdown files with some notes. They are the manuals of **Numa**, an AI agent system that, according to Eyal, is used by a Russian-speaking operator to break into websites. The manuals had been left in an open directory on one of the operator’s servers.

As in the previous posts, I wanted to understand where each indicator comes from, because that can tell how long it will stay useful. This time the question was: is the indicator written in the manuals, or did the agents make it up? The manuals are copied into every engagement and read at the start of every shift, so what they prescribe should show up whatever model is running, while what the agents make up can change with the next run.

Luckily, I wasn’t the only one looking at Numa. HuntBack had published [an investigation](https://www.lupovis.io/blog/ai-agent-ukraine-police-network-municipal-platform-breach) of another Numa server, so I could compare the rules with what one of the agents actually did, and GIL [reported](https://gil.consulting/intel/reports/numa-password-spray-retail-plesk) Numa password-spraying a German online retail group and a Plesk hosting panel. Eyal’s [thread](https://x.com/eyalsela/status/2130687993312677979) from December 9th describes a campaign active since July 2026, run from more than 75 servers, and the same day Alan Wells (Rocketable) [credited it](https://x.com/alanwells/status/2130762801098743916) for finding Numa behind the attack they had been fighting since October, a story the Wall Street Journal [told on December 20th](https://www.wsj.com/tech/cybersecurity/how-artex-became-the-open-source-weapon-for-global-hackers-543613fc), listing Numa Pentest among the tools that ARTEX inspired.

On my side, I used the manuals, the same lab as the other 2 posts, and Shodan’s history of the operator’s servers. Hope this will be helpful!

**TLDR, as always**

* **The `numa` markers aren’t in the manuals.** The manuals ask for “a unique string”, and the agents picked `numa` in more than 120 different strings on the operator’s servers.
* **The 34 Numa addresses I found are about 22 machines** (37 addresses and about 23 machines with the 3 Eyal found). 8 of the 9 groups of addresses have one geolocated near Moscow and one in France, Poland, the US or the UK. The “direct” IP written in the manual belongs to the server the manuals were taken from.
* **DNS leaks past the proxy pool.** In my lab it leaked from the box even inside proxychains, and some of Numa’s own tools can’t use the proxies at all.
* **The agents don’t always follow the rules.** Half of the machines ran catchers on ports the manual bans, and HuntBack found persistence and bulk data theft, which the manual forbids.
* **Some fingerprints are just defaults.** The Python banner and the certificate JA4X match plenty of unrelated hosts.

And a disclaimer:

* There is no Numa code, so **the lab doesn’t run Numa**. It attempts to rebuild the attack box based on the commands in the manuals, on an isolated Docker network, against my own listener, with no language model involved.
* Everything in this post about the operator’s servers comes from Shodan, the RIPE database, Eyal’s notes and public reports.
* HuntBack’s findings are theirs. I usually don’t name victims, unless they’re already public, and I saw no mentions of victims (people or firms) in the manual shared with me.

## What I received

The manuals are written in Russian, and were captured on November 23rd from an open directory on `54.38.113.195`:

* `RULES.md`, the rules for the agents: authorization, scope, proof, proxies and rate limits;
* `PLAYBOOK-USER.md`, the instructions for the human who drives the agents;
* `CLASSES.md`, a table of vulnerability classes, with the minimum test and what counts as proof for each one.

Eyal also shared their notes on the operator’s servers and on the indicators they found. I couldn’t verify those, so I’ll point it out whenever a number comes from them. The agents’ prompts and helper scripts, which the manuals mention, weren’t included.

SHA-256 of the manuals

| File | SHA-256 |
| --- | --- |
| `RULES.md` | `c4143b52d69c0470eee904d50f02d3fcfc83ce5921f8b489aac72b41b862131c` |
| `PLAYBOOK-USER.md` | `53048475fa939c19254192a5502c513741f67a6de4fbe0405f014724a1381547` |
| `CLASSES.md` | `dee466f5aca99c5d065148a1f8bfd2ded3e2f359e7d9259f8bdd63f290244eab` |

If you search for Numa online, you’ll probably find [NumaSec](https://github.com/FrancescoStabile/numasec), an unrelated open-source AI pentest agent: apart from the name, it has nothing to do with the one analyzed in this post.

## How Numa works

According to the manuals, the human creates an “engagement” for a target, which opens a work folder on the attack box, and then works with 2 chats:

* **Operator**, which does the actual attacking;
* **Analyst**, which checks what Operator claims and retries its dead ends.

The 2 agents pass tasks to each other with `ASK:` and `GIVE:` messages, and a turn can only end with a handoff, `DONE:` or `BLOCKED:`. If you prefer a picture, Eyal drew [a cool diagram](https://x.com/eyalsela/status/2130723271460937861) of the whole setup, based on the same manuals:

> Structure of the NumaPentest Framework [pic.twitter.com/m22v2yAroN](https://t.co/m22v2yAroN)
>
> — Eyal Sela (@eyalsela) [December 9, 2026](https://x.com/eyalsela/status/2130723271460937861?ref_src=twsrc%5Etfw)

How do the agents know they’re allowed to attack the target? It’s all in one line of `RULES.md`:

> Authorization = this engagement (created by the owner in Numa). Nothing else needs to be proven, and there’s no need to ask permission for every step either.

The rest reads like the handbook of a pretty good pentest company: DoS is out of scope, *“one row from the database proves SQLi just as well as a dump”*, and there’s even a 2captcha key for *“solving CAPTCHAs during a legal test of a form”* 🙃. The goal of every shift is code execution on the target, while persistence requires *“explicit permission”*. My favourite part is probably this one, from `PLAYBOOK-USER.md`:

> Stealth is a side effect, not a goal. If the target doesn’t ban and doesn’t look at IPs, the pool only adds latency (median ~780 ms, tail up to ~10 s) and a new risk: the proxy sees our URLs.

The playbook also mentions the 2 PHP bugs known as ...