---
title: are we anacron-attack safe?
url: https://daniel.haxx.se/blog/2026/12/30/are-we-anacron-attack-safe/
source: daniel.haxx.se
date: 2026-12-30
fetch_date: 2026-12-31T08:48:31.725800
---

# are we anacron-attack safe?

[Skip to content](#content)

[![daniel.haxx.se](https://daniel.haxx.se/blog/wp-content/uploads/2024/11/Daniel-blog-header-colonslash-thin.jpg)](https://daniel.haxx.se/blog/)

# [daniel.haxx.se](https://daniel.haxx.se/blog/)

[Search](#search-container)

Primary Menu

* [About](https://daniel.haxx.se/blog/about/)
* [Privacy](https://daniel.haxx.se/blog/privacy-policy/)

Search for:

![](https://daniel.haxx.se/blog/wp-content/uploads/2019/04/red-door-workshop-672x372.jpg)

[cURL and libcurl](https://daniel.haxx.se/blog/category/floss/curl/)

# are we anacron-attack safe?

[December 30, 2026](https://daniel.haxx.se/blog/2026/12/30/are-we-anacron-attack-safe/) [Daniel Stenberg](https://daniel.haxx.se/blog/author/daniel/) [1 Comment](https://daniel.haxx.se/blog/2026/12/30/are-we-anacron-attack-safe/#comments)

*tldr; we try.*

A few days ago the news broke and [details were posted](https://ygreky.com/2026/12/the-anacron-backdoor/) about [the backdoor](https://salsa.debian.org/debian/anacron/-/commit/2ae4c0027845700e4ac8a9031c1804a0b318c8eb?pow_referer=) *Henri P* planted in the anacron project.

When something like this happens it proves to the world and to us open source developers that planting a backdoor into a project can be done. It is more than just an abstract idea and risk; it has been proven real more than once.

What can we learn from these attacks to make us more resilient and less likely to get hit by a similar scenario?

## xz

Back in 2024 when [the xz backdoor](https://boehs.org/node/everything-i-know-about-the-xz-backdoor) attack happened, it triggered us in curl to think about our processes and we tightened up several details. Primarily:

* we made sure we have no binary blobs anywhere in the source code and we have CI jobs that detect and error if one is added in a PR. There can be no content in our git repository hidden like that.
* we chased down and erased all larger base64 encoded strings for similar reasons: they are now either small to be innocent or they get encoded at runtime. Again to better facilitate reviews and make their purposes visible.
* we made sure our release tarballs are perfectly reproducible and we made scripts we provide to allow user to verify these tarballs easily – so in case the machine doing the releases actually gets compromised, this should be spotted fairly quickly

This of course in addition to all the other processes and security minded things we check for and protect against already.

We believe that an XZ attack is hard to perform on curl. It probably was quite hard already before the xz attack happened, but now it should be even more so.

I also wrote about how we should [verify, not trust](https://daniel.haxx.se/blog/2026/03/26/dont-trust-verify/), earlier this year.

## anacron

This attack was less sophisticated but also was *much* cheaper and faster to make and deploy. It primarily relied on that the project was undermanned and that the submitted “helpful” patch was really big and complicated and did a lot of things at once.

The backdoored functionality was not hidden very well but seems to have presumed that a tired maintainer wouldn’t actually scrutinize the entire thing in detail as long as it brought the features it claimed and that the tests kept running. In itself not a bad presumption and one that turned out working.

The anacron project like xz previously, was probably carefully selected and targeted because it matched several criteria: single overloaded maintainer, deployed in many places and not the least: *runs as root.*

## Once in, it isn’t spotted

This kind of attack really needs to be spotted when the change is offered, before it gets merged. Once it has landed in the code, it is much harder to spot and there will be much fewer critical eyes looking for malicious code. Most users assume the checks were already done: what has been accepted surely is there for good reasons.

Of course, with the modern breed of AI powered code analyzers, I find it surprising that it took a whole year until someone found this backdoor in anacron. In curl we have dozens of people scanning curl every week (in addition to the tooling we use ourselves) and I strongly doubt such an obvious malicious piece of code would linger undetected for long here.

It could indicate that anacron is under-scrutinized in general.

## How would you have detected this attack?

First, as a maintainer we should *of* course have the nerve and energy to say *no thanks, this is too much functionality changed in a single patch*. It is against common software engineering practices for multiple reasons, this is not news to anyone.

*Split it up and submit each change in a separate patch.* That way it would have been much harder to hide the backdoor. Not impossible, just way less likely to go through unnoticed.

Of course rejecting a patch that seemingly fixes a problem requires that the maintainer has the energy and presence to do so. This is not always the case.

A patch like this, converted for your project, would not break any existing test cases and it could even bring with it a few test cases that verify the real functionality it added. It helps to make it look benign.

## Make it your job to say no

Overworked single maintainers are vulnerable. In curl, like probably most other open source projects, we try to involve more people and grow the maintainer team, but that is not something that is easy.

If something is too much for us to deal with, we don’t accept it. We don’t say yes to make the work go away; we say no to not make it our responsibility – until we feel we can deal with it.

This is part of the reason why we did [the summer of bliss](https://daniel.haxx.se/blog/2026/06/15/curl-summer-of-bliss/) this year: to make sure our team holds up.

## Would you detect this?

I review dozens of PRs every day but I cannot promise that I would have seen this. This change should have been split up in multiple smaller ones, then they could have been dealt with one by one in an easier fashion and then the backdoor would probably have been spotted.

Today, a modern code analyzer would most certainly also detect or at least question this part of the code since there is nothing motivating this code and there is no test case verifying its functionality. I’m quite sure the tools we use in curl would have redflagged this, at least when done this bluntly and straight-forward.

I will not claim that we always succeed and I couldn’t possibly claim that we are immune to attacks like this. At least curl is not a single maintainer project and it does not run as root. And we use powerful review and code analyzer tools that probably would spot it.

## Lessons

Quite differently compared to the xz case, we have not updated or modified any of our procedures, guidelines, checks or test cases after reading up about this case. I believe our existing border controls and internal checks would have spotted and eradicated such an attack instantly.

## Never seen

We have so far *never* seen or experienced a backdoor attempt in curl. It might mean that we weren’t clever to spot them, or maybe that our methods and general characteristics have made the attackers rather focus on other, easier, targets.

[cURL and libcurl](https://daniel.haxx.se/blog/tag/curl-and-libcurl/)[Security](https://daniel.haxx.se/blog/tag/security/)

# Post navigation

[Previous Postmandatory libcurl examples](https://daniel.haxx.se/blog/2026/12/29/mandatory-libcurl-examples/)

## One thought on “are we anacron-attack safe?”

1. ![](https://secure.gravatar.com/avatar/e3728bb535d8309361a2e541df14e3383d9e946cf97417a14e0ae3bbed09daf0?s=34&d=monsterid&r=g) **Willy** says:

   [December 30, 2026 at 18:56](https://daniel.haxx.se/blog/2026/12/30/are-we-anacron-attack-safe/#comment-27629)

   I agree that saying “no” is the primary role of a maintainer. Of course it isn’t popular most of the time, but it’s important to keep in mind that if users continue to use software we maintainers emit...