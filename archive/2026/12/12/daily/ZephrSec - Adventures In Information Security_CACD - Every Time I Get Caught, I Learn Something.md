---
title: CACD - Every Time I Get Caught, I Learn Something
url: https://blog.zsec.uk/cacd/
source: ZephrSec - Adventures In Information Security
date: 2026-12-12
fetch_date: 2026-12-13T15:10:59.136824
---

# CACD - Every Time I Get Caught, I Learn Something

[Skip to content](#main)

[![ZephrSec - Adventures In Information Security](/content/images/size/w400/2025/05/YoutubeHeader-Recovered-1.png)](https://blog.zsec.uk)

* [About Andy Gill/ZephrFish](https://blog.zsec.uk/about/)
* [My Red Team Course](https://lms.zsec.red/courses/malwareless-adversarial-emulation)
* [ZephrSec](https://zephrsec.com)
* [My Books](https://leanpub.com/b/LearningTheRopes)
* [Photo Blog](https://photos.zsec.uk/)

[Buy me a coffee](https://blog.zsec.uk/support/)

Toggle colour scheme
[Buy me a coffee](https://blog.zsec.uk/support/)
[Subscribe](#/portal/signup)
Menu

[2026](/tag/2026/)

# CACD - Every Time I Get Caught, I Learn Something

What is CACD? Continuous Attack, Continuous Defend is a loop where you attack, build a detection, then attack again.

[Andy Gill](/author/andy/)
/
12 December 2026
/
8 min read
/

 views

![](/content/images/size/w30/format/webp/2026/07/L1070430-2.jpg)
![CACD - Every Time I Get Caught, I Learn Something](/content/images/size/w1200/format/webp/2026/07/L1070430-2.jpg)

Sticker on my lens cap as a reminder of photos are important - ZephrSec / ZephrSnaps

On this page

On this page

Those of you who know me online and IRL will know I focus primarily on the Red Team side of the metaphorical security fence with a bit of purple involvement now and again, seen as slightly defensive, mostly offensive, in more ways than one. What this has granted me over the years, is the ability to understand problems with a holistic view and naturally, has gotten me more interested in not only how to bypass controls but equally how to fix things that are found.

As my dayjob entails a lot of finding gaps in controls, misconfigurations and vulnerabilities then subsequently writing about how to plug and fix those gaps, lots of the knowledge I gain from that holistic view feeds into the things I do.

CACD is a term I coined a few years ago, it stands for Continuous Attack, Continuous Defend, it is a bit of a play on the CICD framing and spawned from when messing around with reviewing output from a purple team, I wanted to build a learning loop for other colleagues to better understand how defences are built and how to bypass said defences to continually improve and learn.

![](https://blog.zsec.uk/content/images/2026/11/cacd-loop-1.png)

That said, one area where I want to continue to learn more about is how to make things more secure from the perspective of the other teams, some that others may be less familiar with are green and orange teams, those that build things with the offense and defensive mindset at the forefront.

For those possibly unaware of the terminology, I have written about the existence of different colours of teams in the past and deep dive more in a previous post:

[WTF is Rainbow Teaming?

Alternative Title: 50 Shades of Teams

![](https://blog.zsec.uk/content/images/icon/favicon-1-36950289-a657-49b7-94f1-26f434817397.png)ZephrSec - Adventures In Information SecurityAndy Gill

![](https://blog.zsec.uk/content/images/thumbnail/YoutubeHeader-Recovered-5519e8a8-7614-4c26-80a9-6fc3da02941b.png)](https://blog.zsec.uk/colouredteams/)

## Coloured Teams

Green, yellow and orange teams are something that aren't talked about nearly as much as red, blue and purple. To borrow from my previous post, Daniel Miessler created the Build Attack Defend (B.A.D) triangle, which visualises the different teams at a high level:

![](https://blog.zsec.uk/content/images/2026/07/image-2.png)

The upper half of the triangle focuses on the build element of things and how this feeds into both attack and defend, with orange teaming focusing on building based on attacker knowledge and green doing the opposite parallel on defensive knowledge. Each, in reality, works hand in hand be it tooling, infrastructure or research and development.

Yellow team are the general builders, usually software developers or architects responsible for creating networks, software and other assets. Orange and green are both yellow teams at heart, just with a red or blue mindset feeding into what they build.

Regardless of who you speak to, one thing is apparent over the years I've been doing this, attacker and defender mindsets continue to converge and the motivations are where things differ. The more that purple teams are utilised effectively, the more both red and blue learn from each other and compound each other's learnings. As the goal of purple is for red and blue (generally) to improve the defensive security of an organisation, it's only right that the mindsets begin to converge and thus each side learns from the other and improves the overall posture of defence.

The age old saying of red only needs to be right once whereas blue needs to be right every time is starting to slowly evolve where blue teams mature, security programmes improve and overall estate coverage hardens. The need to understand defensive technologies improves over time. Realistically it is becoming harder and harder as a red team to be only right once, and when you come up against a good blue team or even a team of hybrid offence and defence teams, you'll see the approach needs to adapt to match it.

## Building Properly

That said, the building element of things is something that continues to interest me, it's a methodology I learnt from a good mate of mine, Neil Lines, as he is always an advocate for building out labs of things to try them out and work out how they are put together.

I continue to lab out a lot of what I do today whether it be building out a scenario to replicate an attack path, identifying gaps in security controls and playing through how those controls work, reviewing AI harnesses and looking at workflow hacking in order to find bugs or just pulling on random side quests that aren't security related. They all play into understanding building something before approaching breaking it but equally important is the ability to understand how to defend and fix things. Building things is what led me to build out the [MDE / MDI Ludus repo](https://github.com/ZephrFish/ludus-defender-lab?ref=blog.zsec.uk) that you can download and play around with yourself.

So I have talked a lot about building but what does this mean in reality? Well it consists of labs, detections and new tools.

## The CACD Loop

So what does Continuous Attack, Continuous Defend look like in practice? It's a loop where you attack something, then look at what that attack left behind (logs and telemetry) and whether anything picked it up. Next you build a detection for it or tune the one that's already there or identify where potential breakages exist and fix them up. Then you attack again, this time trying a quieter route past the new detection. Whatever still gets through tells you what to harden next, then round you go again.

![](https://blog.zsec.uk/content/images/2026/11/cacd-hunt-funnel.png)

The CI/CD part of the name comes from how software gets shipped these days, lots of small changes run often with each pass feeding into the next one. CACD works in much the same way. You don't need a big purple team engagement to learn something, one technique and one detection is a full lap.

![](https://blog.zsec.uk/content/images/2026/11/cacd-cicd-comparison.png)

For red teamers it shows what defenders can actually see, whereas for blue teamers it shows what an attack does in practice. If you're building things on the orange or green side, you get both halves at once and thus can learn from both.

Now to show what I mean, the next two sections go round the loop once using Proxmox and my LOLPROX research. You might be wondering what to attack first in your own loop? My post on [Offensive Threat Intelligence](https://blog.zsec.uk/offensive-cti-2/) is a good place to start, as it covers working out what real adversaries are doing.

## Adversarial Pattern Mapping

What do I mean by adversarial pattern mapping? Take a technique, run it, then map out everything it leaves behind and how visible each of t...