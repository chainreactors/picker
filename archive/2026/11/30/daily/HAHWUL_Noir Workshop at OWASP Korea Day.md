---
title: Noir Workshop at OWASP Korea Day
url: https://www.hahwul.com/posts/2026/owasp-korea-day-2026-hands-on/
source: HAHWUL
date: 2026-11-30
fetch_date: 2026-12-01T18:15:52.626329
---

# Noir Workshop at OWASP Korea Day

[Skip to content](#main-content)

[HAHWUL](https://www.hahwul.com/)

[Posts](/posts/)
[Notes](/notes/)
[Projects](/projects/)
[About](/about/)

⌘K

# Noir Workshop at OWASP Korea Day

2026.11.30

EN

[KO](/ko/posts/2026/owasp-korea-day-2026-hands-on/ "Noir Workshop at OWASP Korea Day")

Running an OWASP Noir Workshop at OWASP Korea Day 2026

On November 28, 2026, I ran the OWASP Noir hands-on session at OWASP Korea Day 2026. It was my first time running this kind of session, so I felt a little awkward and worried about how it would go. I think it went smoothly, and I'm relieved.

![Noir hands-on slides open on a laptop at OWASP Korea Day](images/workshop-venue.webp)

Quite a few issues and PRs came in on the day of the event. Most of the PRs ended up getting merged.

## Preparation

With people coming in from different backgrounds, it was hard to guess how much experience they'd have. So I looked at how developer conferences in other countries ran their hands-on sessions. Most kept the technical material light and focused on giving people a chance to make their first contribution. I wanted to run a session where anyone could give contributing a try, whether they were experienced developers, just getting started, or from a different field altogether.

## Session Design

So I focused on two things. First, a website that showed people how to contribute. Second, a bot that could give them quick feedback.

### Workshop Website

I split the website into chapters covering contributions you could make with just a browser, code changes, and vulnerability reports.

![The OWASP Noir hands-on guide homepage and its four contribution tasks](images/workshop-website.webp)
*<https://owasp-noir.github.io/owasp-korea-day>*

That brought in a mix of code and documentation PRs. We even received a vulnerability report through a Security Advisory.

For example, [PR #3949](https://github.com/owasp-noir/noir/pull/3949) added a rule to tag endpoints that use LEA encryption as `crypto`. It was opened and merged on the day of the event.

![Merged Noir PR #3949 adding the LEA tag rule](images/workshop-pr-3949.webp)

### Hak Bot

I expected a lot of issues and PRs to come in over a short period, and that's what happened. I usually give small coding and review tasks to Hak Bot (the mascot), so I set it up to handle contributions during the event.

![Hak Bot reviewing PRs submitted during OWASP Korea Day](images/hak-bot.jpg)

Of course, I couldn't escape the curse. Right as we started, I found out that Hak Bot's PEM key had expired. I rushed to set it up again during the session and left the reviews to Claude in the meantime.

I think that's how I managed to run the session on my own without too much trouble.

## Conversations

Apart from the hands-on work, I talked with attendees about open source, security, AI, and a few other things. It was nice hearing different perspectives, and I came away with a few things to think about too. Looking back, those conversations are what I remember most.

## Takeaways

There were two things I wanted to share in this post.

First, you get a lot out of talking to other people. Even if you don't come away with a technical insight, showing up and exchanging ideas with people in the community is worthwhile.

Second, contributing to open source isn't hard. The first time can feel awkward. If you give it a try anyway, that first contribution can lead to more, and both you and the project can grow along the way.

Finally, I'd like to thank the OWASP Seoul chapter and staff for putting the event together, as well as the speakers and everyone who came.

Hope to see you again!

[post](https://www.hahwul.com/tags/post/)

[← Previous
Why I Build Gori](/posts/2026/why-i-build-gori/)
[All posts →
Blog posts about security, development, and more.](/posts/)

[TAGS](/tags/)
[USES](/about/uses/)
[CONTACT](/contact/)
[SPONSOR](/sponsor/)
[FEEDS](/feeds/)
[PRIVACY](/privacy/)

Developed and Designed by Me
2026 HAHWUL.

Esc

All
Posts
Notes
Projects
Archive
Pages

All
EN
KO

Type to search posts, notes, projects and the archive.