---
title: Rebuild the planet
url: https://thehackernews.com/2026/12/rebuild-planet.html
source: The Hacker News
date: 2026-12-16
fetch_date: 2026-12-17T07:59:34.556120
---

# Rebuild the planet

#1 Trusted Cybersecurity News Platform

Followed by 5.80+ million[**](https://twitter.com/thehackersnews)
[**](https://www.linkedin.com/company/thehackernews/)
[**](https://www.facebook.com/thehackernews)

[![The Hacker News Logo](data:image/png;base64...)](/)

**

**

[Get Updates](#email-outer)

* [Home](/)
* [Newsletter](#email-outer)
* [Webinars](/p/upcoming-hacker-news-webinars.html)

* [Home](/)
* [Threat Intelligence](/search/label/Threat%20Intelligence)
* [Vulnerabilities](/search/label/Vulnerability)
* [Cyber Attacks](/search/label/Cyber%20Attack)
* [Webinars](/p/upcoming-hacker-news-webinars.html)
* [Expert Insights](https://thehackernews.com/expert-insights/)
* [Awards](https://awards.thehackernews.com/)

**

**

**

Resources

* [Webinars](/p/upcoming-hacker-news-webinars.html)
* [Awards](https://awards.thehackernews.com/)
* [Free eBooks](https://thehackernews.tradepub.com)

About Site

* [About THN](/p/about-us.html)
* [Jobs](/p/careers-technical-writer-designer-and.html)
* [Advertise with us](/p/advertising-with-hacker-news.html)

Contact/Tip Us

[**

Reach out to get featured—contact us to send your exclusive story idea, research, hacks, or ask us a question or leave a comment/feedback!](/p/submit-news.html)

Follow Us On Social Media

[**](https://www.facebook.com/thehackernews)
[**](https://twitter.com/thehackersnews)
[**](https://www.linkedin.com/company/thehackernews/)
[**](https://www.youtube.com/c/thehackernews?sub_confirmation=1)
[**](https://www.instagram.com/thehackernews/)

[** RSS Feeds](https://feeds.feedburner.com/TheHackersNews)
[** Email Alerts](#email-outer)

[![cybersecurity](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEin47hMwgY4UBy7fbwE3SsXxhhF4eRAEP5nksyD_C2sFvN_LI3F7yhaqBxTXm-wGzk9VvEhXVWwmov-Ip2LKOvcKmmzv629BiqPobp9N4eNhKnsNZ-26NUZ_GbAJLBL3ObFKq0goxR-haG8KNpN1NVGShJFzsqVNMo7jtad5XeDQpZL1Enh754bMBqgcA7l/s727-nu-rw-lo-l85-e365/ThreatLocker-d.jpg)](https://thehackernews.uk/zero-trust-world-d)

# [Rebuild the planet](https://thehackernews.com/2026/12/rebuild-planet.html)

**The Hacker News**Dec 16, 2026Software Security / Vulnerability Research

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgBQR7I2o2E1FIcR4RO8tnXM4H4DaileZUTMK-d7vzV1XNj1BMddHv2oTSd2IPMTI8KIffU_8_DQH0p0Lv84cGgW3NyeZy2qNf2fWBepWgMPAvX5bQZYLKBbsQKjJG8KqHC_bLdLxSWI5zlJo-eA44MI_e9JLpxoB6snWfOoZve6NKDHV2ZCjA4Bs1KnNo/s1700-nu-rw-lo-l85-e365/planet.jpg)

For the last twelve months, I’ve worried that I was overestimating how fast this would change. Every time I looked back, I’d underestimated it.

I hope I’m not making that mistake again right now.

Every single person and company I’ve talked to with frontier access is staring at a wall. We are too. We’re finding more terrible vulnerabilities than we know how to upstream, and they’re coming in faster than they’re getting out.

Except we’re all locked in a car headed straight at that wall, and it’s speeding up.

The open models are three months behind the frontier ones today. This week’s shitstorm of vulnerabilities in PHP, Brotli, GitLab, and more was all discovered three months ago. We’re kind of out of time already.

We’re all so numb to the vulnerabilities themselves that it’s basically “RCE or bust.” No one is even trying to report things without a full kit.

The maintainers and vendors are even more numb because they got inundated with slop reports for a year, and right when they threw in the towel, the slop turned into weapons-grade uranium.

We’re all still trying, and we’ll keep trying. But we need to think through what’s on the other side of that wall, and hope we find some of those sick Roadster jets to jump over it soon, because the brakes aren’t going to work.

The industry is facing the largest, highest-stakes modernization effort ever, on the shortest timeline ever, and nobody knows yet what it’s modernizing to.

In September, I ended *[The flood is coming and the pipes were already full](https://www.chainguard.dev/unchained/the-flood-is-coming-and-the-pipes-were-already-full)* by asking what the endgame was. My answer was new foundations, and I promised to say more when there was more to say. To be honest, I had no idea what I meant. I was hoping to figure it out soon. Hoping isn’t a plan, though, so here’s mine.

Right now, the whole industry is on a treadmill: find, patch, ship, repeat, and the belt keeps getting faster. The only way off is software that doesn’t need patching every week, and the only way to get that is to kill whole classes of bugs instead of swatting them one at a time. So that’s the bar for everything we ship from here on. It has to slow the treadmill down, not just ride it faster.

Everything that clears that bar, we stand behind. Everything that doesn’t, we replace, and if the replacement doesn’t exist yet, we build it ourselves and open source it. And moving onto it has to be small enough that an agent can do it for you, because a safer library nobody can adopt doesn’t slow anything down.

That’s what we’re building now. The obvious name for it is Chainguard OS 2, but for obvious reasons, we can’t call it that. We can figure out the name later. And until we get this shipped and in all of your hands, we’ll have to keep patching.

Yes, there’s some hypocrisy in that. I’m about to spend a few thousand words telling you backports can’t keep up, and we’re going to keep shipping them anyway. Nobody gets to stop patching the old world until the new one exists.

## You can’t patch your way out of this

Ever since we started Chainguard, we told ourselves we wouldn’t sell snake oil. Today, that means telling you a big chunk of the software running the world is broken, there’s no patching our way out of it, and we can rebuild it. We’re going to do that.

### Find, patch, ship

Nobody owns the whole thing. Someone finds the bug, someone upstream fixes it, someone packages the fix, and someone deploys it. It’s a human vulnerability centipede, and everyone reading this is sewn into it somewhere, upstream of some people and downstream of others, and nobody likes where they are. The finders can’t get anyone to read their reports. The maintainers can’t read fast enough. The vendors can’t see what got fixed. The operators can’t ship fast enough for any of it to matter. We’re in there too: we find with [Harness](https://www.chainguard.dev/products/harness), we upstream, we package. The only rule is that whoever falls behind the stage in front of them becomes the bottleneck, and everything piles up on them. Our whole job is to not be that.

**Find.** How fast bugs get found in the software that exists. That used to depend on how many people were looking. Now, looking is free, so it’s just how many bugs are in there, and that’s set by two things: the design of the code, and how much of it you’re running.

**Patch.** How fast the projects that own the code fix what’s found. This is the bottleneck today. Back in May, [Glasswing had gotten about 6% of its findings upstreamed](https://www.anthropic.com/research/glasswing-initial-update): 97 patched out of 1,596 disclosed. It’s also the speed that’s about to change, because the same models that find are starting to fix.

**Ship.** How often a fix actually makes it into production. A fix in a release still isn’t a fix in production, and that gap is hours at best and months or even years at worst. This one has nothing to do with the software. It’s your change control, your test coverage, and how much risk your board will eat. A startup pushes fifty times a day and a utility ships four times a year, and neither of them is going to deploy a thousand times a month. Nobody sprints forever.

The slow middle is a dam. Findings pile up behind it, which hurts. But nobody has ever had to ship faster than fixes arrive, because fixes have always crawled, and nobody downstream complained. That dam is going right now. The same models that find are starting to fix; every lab is pushing...