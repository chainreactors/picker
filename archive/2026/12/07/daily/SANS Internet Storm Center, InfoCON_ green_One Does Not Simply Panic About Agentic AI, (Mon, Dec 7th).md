---
title: One Does Not Simply Panic About Agentic AI, (Mon, Dec 7th)
url: https://isc.sans.edu/diary/rss/33582
source: SANS Internet Storm Center, InfoCON: green
date: 2026-12-07
fetch_date: 2026-12-08T12:32:21.171175
---

# One Does Not Simply Panic About Agentic AI, (Mon, Dec 7th)

# [Internet Storm Center](/)

[Sign In](/login.html)
[Sign Up](/register.html)

Handler on Duty: [Johannes Ullrich](/handler_list.html#johannes-ullrich "Johannes Ullrich")

Threat Level: [green](/infocon.html)

* [previous](/diary/33578)
* [next](/diary/33584)

Click HERE to learn more about classes Kevin is teaching for SANS

# [One Does Not Simply Panic About Agentic AI](/forums/diary/One%2BDoes%2BNot%2BSimply%2BPanic%2BAbout%2BAgentic%2BAI/33582/)

**Published**: 2026-12-07. **Last Updated**: 2026-12-07 20:05:35 UTC
**by** [Kevin Tackett](/handler_list.html#kevin-tackett) (Version: 1)

[0 comment(s)](/diary/One%2BDoes%2BNot%2BSimply%2BPanic%2BAbout%2BAgentic%2BAI/33582/#comments)

If you've been reading any cybersecurity marketing lately, you will have been told that Agentic Offensive Frameworks (AOFs) are about to rewrite the threat landscape. Every vendor has a story about autonomous AI attackers and the dangers they pose, and every story ends with a product.

I'm not going to link to any of that, because they are mostly sales pitches, and the sales pitch is the point: fear sells.

So, let's be clear about what we do and don’t need to be scared of.

**What I'm seeing:** Clients I work with have seen an increase in attack activity. That part is real. But the activity I have looked at is often noisy and meandering. The LLM driving it does plenty of things that don't need doing: redundant probes, irrelevant paths, retries that make no sense. It is fast and persistent, but it is not subtle. (That said, this has been my experience across a limited set of environments, it’s not a statistical claim; if your logs say something different, I'd like to hear about it.)

**What that means:** Agents mostly automate what attackers were already doing: recon, enumeration, and testing known weaknesses. They don't invent new categories of attack. What has changed is speed and cost. The period of time between "something got exposed" and "someone found it" is shrinking, and an exposure that used to sit unnoticed for months may now be found in hours.

That is why the advice we give our clients is the same advice we have always given, just more urgent: Don't panic. Do the basics, and do them faster.

## Knowing Where you Stand

This means you need two things:

* An understanding of what you have exposed. That includes your SaaS footprint, not just what’s in your IP space.
* An understanding of what those services and applications do in practice.

*Here are my IPs* is not an inventory. A list of addresses tells you almost nothing.

A useful asset inventory answers, for each external-facing thing:

| Field | Question is Answers |
| --- | --- |
| Asset | What is it (host, domain, SaaS tenant, cloud resource)? |
| App/Service | What is actually running there? |
| Function | What does it do for the business? |
| Data Handled | What kind of data, and how sensitive? |
| Owner | Who is responsible for it? Who do we call when it breaks or is attacked? |
| Exposure | Internet-facing, partner-facing, internal only? |
| Last Verified |  |

The ***owner*** is the piece of data that matters the most in practice, and the one that’s most often empty.

## Looking Where You’re Going

The asset inventory practice falls down most often in SaaS and cloud. Teams sign up for services, spin up resources, and connect things without telling anyone. The IdP only knows about the apps connected to it, procurement only knows about the ones that were purchased, and the CMDB only knows what someone typed in.

That’s also assuming you have any of those in place.

A real example from testing that I've done: we found a client’s internal applications, stood up by various teams, exposed to the internet. Nobody did anything malicious or intentional The applications got placed into a cloud environment, and nobody realized that the configuration made them reachable from the outside.  At the same time, no one on the security team knew these applications existed, which meant that no one was watching them. An agent doesn't need to be clever to find something like that. It only needs to look, and it will look faster than you can.

## Seeing What Others Can See

The tools and techniques attackers use to build a picture of you are mostly open source and free. So, you should run them against yourself (against domains and assets you own or are authorized to test, of course). Some tools to look at are:

* BBOT  which is a modular OSINT framework that can run a passive subdomain enumeration.
* gungnir monitors certificate transparency logs in real time and can filter against a list of your root domains
* ShadowSaaS is a tool for testing Subdomain Takeover & Dangling CNAME vulnerabilities.

Here’s a sample workflow to try, which you can adapt as you get more comfortable with it:

1. Start passive. Enumerate what is publicly known about your domains without touching your infrastructure. Certificate transparency logs and public DNS data are a good start.  Using BBOT, we start a passive subdomain enumeration with:

bbot -t example.com -p subdomain-enum -rf passive

2. Watch for new names. Certificate issuance is one of the earliest signals that something new exists.  This is where we use gungnir:

gungnir -r roots.txt

Every certificate issued for your domain should be one you recognize. If you don’t recognize any of them, find out whose they are.

3. Verify what's alive. Take what you found and check what responds, and what it is. Note the technology, the login pages, the default pages. BBOT's web modules can help, or use your favorite HTTP probing tool.

4. Look beyond your infrastructure at SaaS. ShadowSaaS and similar tools can help find SaaS tenants and services tied to your organization that nobody told you about.

5. Reconcile against your inventory. For everything you find, fill in answers to the questions in the table above. Anything that has no owner, no known function, or no known data classification is your first priority.

6. Repeat on a regular schedule. The attacker's recon is continuous, so yours should be too. A quarterly review does not match a threat that moves in hours. Run this at least once a week.

Start running it this week. The most valuable outcome is not the tool output, it's the list of things you didn't know about, each of which now needs an owner.

## Now We’re Not Panicking

AI-driven attacks are the same things we’ve always faced, just faster and noisier versions of them. This means that the defense is also the same as it has always been: know what you have, know what it does, know who owns it, and shrink the time it takes you to notice when something changes. If your inventory is wrong, the AI attacker’s speed works against you. If it's right, that speed matters a lot less.

What do you use to keep your external inventory honest? Share your approach in the comments, or send it through the contact form.

-- Kevin "Johnson" Tackett

Keywords: [ai](/tag.html?tag=ai)

[0 comment(s)](/diary/One%2BDoes%2BNot%2BSimply%2BPanic%2BAbout%2BAgentic%2BAI/33582/#comments)

Click HERE to learn more about classes Kevin is teaching for SANS

* [previous](/diary/33578)
* [next](/diary/33584)

### Comments

[Login here to join the discussion.](/login)

Top of page

×

![modal content]()

[Diary Archives](/diaryarchive.html)

* [![SANS.edu research journal](https://isc.sans.edu/images/researchjournal5.png)](/j/research)
* [Homepage](/index.html)
* [Diaries](/diaryarchive.html)
* [Podcasts](/podcast.html)
* [Jobs](/jobs)
* [Data](/data)
  + [TCP/UDP Port Activity](/data/port.html)
  + [Port Trends](/data/trends.html)
  + [SSH/Telnet Scanning Activity](/data/ssh.html)
  + [Weblogs](/weblogs)
  + [Domains](/data/domains.html)
  + [Threat Feeds Activity](/data/threatfeed.html)
  + [Threat Feeds Map](/data/threatmap.html)
  + [Useful InfoSec Links](/data/links.html)
  + [Presentations & Papers](/data/presentation.html)
  + [Research Papers](/data/researchpapers.html)
  + [API](/api)
* [Tools](/tools/)
  + [DShi...