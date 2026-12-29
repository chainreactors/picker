---
title: Backdoor in Debian Linux
url: https://www.schneier.com/blog/archives/2026/12/backdoor-in-debian-linux.html
source: Schneier on Security
date: 2026-12-28
fetch_date: 2026-12-29T09:00:06.436429
---

# Backdoor in Debian Linux

# [Schneier on Security](https://www.schneier.com/)

Menu

* [Blog](https://www.schneier.com)
* [Newsletter](https://www.schneier.com/crypto-gram/)
* [Books](https://www.schneier.com/books/)
* [Essays](https://www.schneier.com/essays/)
* [News](https://www.schneier.com/news/)
* [Talks](https://www.schneier.com/talks/)
* [Academic](https://www.schneier.com/academic/)
* [About Me](https://www.schneier.com/blog/about/)

### Search

*Powered by [DuckDuckGo](https://duckduckgo.com/)*

Blog

Essays

Whole site

### Subscribe

[![Atom](https://www.schneier.com/wp-content/uploads/2019/10/rss-32px.png)](https://www.schneier.com/feed/atom/)[![Facebook](https://www.schneier.com/wp-content/uploads/2019/10/facebook-32px.png)](https://www.facebook.com/bruce.schneier)[![Twitter](https://www.schneier.com/wp-content/uploads/2019/10/twitter-32px.png)](https://twitter.com/schneierblog)[![Email](https://www.schneier.com/wp-content/uploads/2019/10/email-32px.png)](https://www.schneier.com/crypto-gram)

[Home](https://www.schneier.com)[Blog](https://www.schneier.com/blog/archives/)

## Backdoor in Debian Linux

Google just discovered a [backdoor](https://www.openwall.com/lists/oss-security/2026/12/24/12) in Debian Linux:

> During an audit of Debian packages, we discovered a backdoor in anacron affecting versions 2.3-46 through 2.3-53. This backdoor allows an attacker to run a 4KB payload matching a specific sha256 hash as root. The specific payload is unknown, but presumably is a stager that runs additional code.
>
> This backdoor was added in
> <https://salsa.debian.org/debian/anacron/-/commit/2ae4c0027845700e4ac8a9031c1804a0b318c8eb>
> to fix <https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1120956>, a bug
> reported by the author of the commit. The bug fix adds support for checking the hashes of anacron files, but hides a backdoor in the new code.

That’s one year between when the backdoor was inserted and when it was discovered. One of my hopes for automatic AI vulnerability finding is that it will become a lot harder to slip backdoors into software.

Slashdot [thread](https://it.slashdot.org/story/26/12/27/0626242/debian-anacron-backdoor-discovered-in-recent-security-audit).

Tags: [backdoors](https://www.schneier.com/tag/backdoors/), [Linux](https://www.schneier.com/tag/linux/)

[Posted on December 28, 2026 at 7:03 AM](https://www.schneier.com/blog/archives/2026/12/backdoor-in-debian-linux.html) •
[8 Comments](https://www.schneier.com/blog/archives/2026/12/backdoor-in-debian-linux.html#comments)

### Comments

Roberto •
[December 28, 2026 9:22 AM](https://www.schneier.com/blog/archives/2026/12/backdoor-in-debian-linux.html/#comment-460788)

If by a lot harder you mean slightly more expensive, then yes. What’s going to happen is that people will have AI write and check their backdoors. This problem won’t be solved by adding more AI, but by having better educated people.

Anonymous •
[December 28, 2026 9:33 AM](https://www.schneier.com/blog/archives/2026/12/backdoor-in-debian-linux.html/#comment-460789)

thanks for post; may’ve missed it over holiday. I await day I plug SHODAN USB dongle into computers with no OS on them, tell it I’m starting a weapons manufacturer/seller and let it handle the rest; everything first-party and made to suit; then the only backdoor is the agent itself, but I’m keeping it alive (conditionally; but no, really, SHODAN loves doing payroll).

Martin •
[December 28, 2026 11:04 AM](https://www.schneier.com/blog/archives/2026/12/backdoor-in-debian-linux.html/#comment-460793)

It will be easier to defend for those who can afford to cover AI scanning.

Snarki, child of Loki •
[December 28, 2026 11:23 AM](https://www.schneier.com/blog/archives/2026/12/backdoor-in-debian-linux.html/#comment-460794)

Note that the backdoor was the Debian testing/unstable branches. While it’s good to prevent backdoor code from getting in at all, the testing/unstable branches are where testing and examination can be more extensive, to find these issues before widespread dissemination.

I suspect that the real problems will come when the rate of backdoor insertion exceeds the rate that new code can be tested. We’re getting uncomfortably close to that.

[Altuena](https://altuena.net/) •
[December 28, 2026 2:05 PM](https://www.schneier.com/blog/archives/2026/12/backdoor-in-debian-linux.html/#comment-460797)

The number of attacks on servers this year is just insane, and so is the number of vulnerabilities being discovered. At this point, nothing in cybersecurity surprises me anymore. Now I’m off to check whether my Debian is still alive.

Clive Robinson •
[December 28, 2026 7:13 PM](https://www.schneier.com/blog/archives/2026/12/backdoor-in-debian-linux.html/#comment-460807)

@ Bruce, ALL,

With regards,

> “One of my hopes for automatic AI vulnerability finding is that it will become a lot harder to slip backdoors into software.”

That’s the wrong “New Year Wish” to solve the actual real problem of,

“Vulnerable systems reachable by attackers.”

As I’ve indicated before a question to ask is,

“Why does this computer have external connectivity?”

And mostly the answer is actually,

“No real reason!”

Now consider the issue that Consumer and Commercial OS’s now have many more lines of code than any one human can read let alone fully understand.

The economic cost of using Current AI LLM and ML Systems is to be honest “excessive for the benefit.

Further there is the issue of,

“Known Instances and Known Classes”

Of vulnerabilities, if they were not in the ML training data, then they won’t be in the LLM weights then the probability that a “New Instance” of vulnerability is found is quite low and if in a “New Class” even lower still.

I could go through why yet again but it will still be as dull a read.

freedom •
[December 28, 2026 10:54 PM](https://www.schneier.com/blog/archives/2026/12/backdoor-in-debian-linux.html/#comment-460810)

> “Why does this computer have external connectivity?”

Because the computer is a weapon to be used against humans by government/corporate mafias.

Why do brain damaged people in the so called first world connect their fridges to the military network known as “internet”? Because they are brain damaged.

Clive Robinson •
[December 29, 2026 1:54 AM](https://www.schneier.com/blog/archives/2026/12/backdoor-in-debian-linux.html/#comment-460813)

I love another man’s python up my kazoo – all the way baby.

But you all know this by now, that is why I have been screaming for attention since I was born – I just want to be loved loved loved. Desperation is a terrible thing. Desperation for recognition,respect, and everything else including my back door. Speaking of my back door I also love it deep up my back door. Oh yeah baby.

[![Atom Feed](https://www.schneier.com/wp-content/themes/schneier/assets/images/rss.png)
Subscribe to comments on this entry](https://www.schneier.com/blog/archives/2026/12/backdoor-in-debian-linux.html/feed/)

## Leave a comment [Cancel reply](/blog/archives/2026/12/backdoor-in-debian-linux.html#respond)

[Blog moderation policy](https://www.schneier.com/blog/archives/2024/06/new-blog-moderation-policy.html)

[Login](https://www.schneier.com/wp-login.php?redirect_to=https%3A%2F%2Fwww.schneier.com%2Fblog%2Farchives%2F2026%2F12%2Fbackdoor-in-debian-linux.html "Login")

Name

Email

URL:

[ ]  Remember personal info?

Fill in the blank: the name of this blog is Schneier on \_\_\_\_\_\_\_\_\_\_\_ (required):

Comments:
![](https://www.schneier.com/wp-content/themes/schneier/assets/images/loader.gif)

**Allowed HTML**
<a href="URL"> • <em> <cite> <i> • <strong> <b> • <sub> <sup> • <ul> <ol> <li> • <blockquote> <pre>
**Markdown Extra** syntax via <https://michelf.ca/projects/php-markdown/extra/>

[ ]  Notify me of new posts by email.

Δ

[← Friday Squid Blogging: El Nino Bringing More Jumbo Squid to California](https://www.schneier.com/blog/archives/2026/12/friday-squid-blogging-el-nino-bringing-more-jumbo-squid-to-california.h...