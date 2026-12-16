---
title: Introducing Pwned Rewind: Your Data Breach History in Review
url: https://www.troyhunt.com/introducing-pwned-rewind-your-data-breach-history-in-review/
source: Troy Hunt's Blog
date: 2026-12-15
fetch_date: 2026-12-16T13:05:41.358974
---

# Introducing Pwned Rewind: Your Data Breach History in Review

* [Home](https://www.troyhunt.com/)
* [Workshops](https://www.troyhunt.com/workshops/)
* [Speaking](https://www.troyhunt.com/speaking/)
* [Media](https://www.troyhunt.com/media/)
* [About](https://www.troyhunt.com/about/)
* [Contact](https://www.troyhunt.com/contact/)
* [Sponsor](https://www.troyhunt.com/sponsorship/)

**Sponsored by:**

# Introducing Pwned Rewind: Your Data Breach History in Review

16 December 2026

I found my Spotify "Wrapped" review of 2026 kinda interesting. The Duolingo equivalent was also pretty neat. But given the current unprecedented climate of data breaches, where's my Have I Been Pwned version? Pondering this right as ChatGPT Astra 6.3 dropped and people started building (even more) amazing things with a few prompts, I decided to just get on and build it. Ok, have the AI build it, and here it is:

![](https://storage.ghost.io/c/fb/33/fb3391dc-723d-4e74-b95a-d641b5feb38e/content/images/2026/12/2026-12-15_16-12-08.jpg)

But a static image would never do it justice, [so here's a link to run the entire Rewind for one of my own email addresses](https://rewind.haveibeenpwned.com/?ref=troyhunt.com#v1.cv064H7sc29jVacyiQ-WJP1f3YRCW3POi3x1R1DQoS_fvf-5ZsxwKoyHEjzxZGf0GUL4yMaaXNUZOccRdwa0_p7kz8-3uB5UcVqRqnuje-EHMjtARpY35r4RHZ9KFuAckiYQCwOvlrwRzS944rnQzT0kiDbEeq1zB7qZ7hNYZHXkWJ7wiEhVUciqobvNgwLkP-XAdXy2MhNjUd7QjO). Depending on how many breaches you've been in and when they occurred, you'll get a different timeline highlighting different things. You can easily run your own via the button we've just dropped in after [searching on the main HIBP website](https://haveibeenpwned.com/?ref=troyhunt.com):

![](https://storage.ghost.io/c/fb/33/fb3391dc-723d-4e74-b95a-d641b5feb38e/content/images/2026/12/image.png)

And that's pretty much it - your pwned history rewound!

## Techie Bits

If you want to skip my explainer, [everything is open source and available on GitHub](https://github.com/HaveIBeenPwned/Rewind?ref=troyhunt.com). Delve through what's there, and you'll see the way we pass the context of the breaches to show from the main site to Rewind is by representing each incident as a partial hash and base64 encoding it. What that means is that we're only passing over a list of breaches; there's no PII (such as an email address) sent to Rewind. And because it appears after the hash fragment in the URL, the list is never sent to the server and always just remains in the browser.

Speaking of the server, this is a static website served by Cloudflare Pages. Processing happens entirely on the client by pulling down [the total list of breaches from the HIBP API](https://haveibeenpwned.com/API/v3?ref=troyhunt.com#AllBreaches) and then matching them to the encoded list passed in the URL.

Here's a Copilot explainer:

![](https://storage.ghost.io/c/fb/33/fb3391dc-723d-4e74-b95a-d641b5feb38e/content/images/2026/12/image-1.png)

That means you can share a Rewind URL that shows your breach history without disclosing your email address. That does, of course, show which breaches you've been in, so don't share it if that's a problem for you. Breaches flagged as [sensitive](https://haveibeenpwned.com/FAQs?ref=troyhunt.com#SensitiveBreach) never appear in public results so should also never end up in a Rewind link, but if someone reconstructs the URL and manually adds them in, they'll be filtered out before the Rewind plays anyway.

Building Rewind was just a fun little exercise to try and add a bit more interest to the way data breaches are presented at a time where everyone is talking about them. I don't know if it'll stick around after Xmas, we'll see what the feedback is like. Feel free to open issues or submit PRs in the repo too if you have any brilliant ideas. I've built all this with GitHub Copilot on Astra 6.3, but at the rate things are changing, there'll probably be an even better approach by the time you read this. Until then, have some fun with it, and I hope you enjoy this little project.

[Have I Been Pwned](/tag/have-i-been-pwned-3f/)

[Tweet](https://twitter.com/share?text=Troy%20Hunt%3A%20Introducing%20Pwned%20Rewind%3A%20Your%20Data%20Breach%20History%20in%20Review&url=https://www.troyhunt.com/introducing-pwned-rewind-your-data-breach-history-in-review/)
 [Post](https://www.facebook.com/sharer/sharer.php?u=https://www.troyhunt.com/introducing-pwned-rewind-your-data-breach-history-in-review/)
 [Update](https://www.linkedin.com/shareArticle?mini=true&url=https://www.troyhunt.com/introducing-pwned-rewind-your-data-breach-history-in-review/)
 Email
 [RSS](https://feeds.feedburner.com/TroyHunt)

Troy Hunt's Picture

##### Troy Hunt

Hi, I'm Troy Hunt, I write this blog, create courses for Pluralsight and am a Microsoft Regional Director and MVP who travels the world speaking at events and training technology professionals

Please enable JavaScript to view the [comments powered by Disqus.](https://disqus.com/?ref_noscript)

#### Troy Hunt

Hi, I'm Troy Hunt, I write this blog, run "Have I Been Pwned" and am a Microsoft Regional Director who travels the world speaking at events and training technology professionals

#### Upcoming Events

I often run [private workshops](/workshops) around these, here's upcoming events I'll be at:

#### Must Read

* [Data breach disclosure 101: How to succeed after you've failed](/data-breach-disclosure-101-how-to-succeed-after-youve-failed/)
* [Data from connected CloudPets teddy bears leaked and ransomed, exposing kids' voice messages](/data-from-connected-cloudpets-teddy-bears-leaked-and-ransomed-exposing-kids-voice-messages/)
* [Here's how I verify data breaches](/heres-how-i-verify-data-breaches/)
* [When a nation is hacked: Understanding the ginormous Philippines data breach](/when-nation-is-hacked-understanding/)
* [How I optimised my life to make my job redundant](/how-i-optimised-my-life-to-make-my-job/)

Don't have Pluralsight already? [How about a 10 day free trial?](https://pluralsight.pxf.io/c/1196446/424552/7490?u=https%3A%2F%2Fbilling.pluralsight.com%2Findividual%2Fcheckout) That'll get you access to thousands of courses amongst which are dozens of my own including:

1. [OWASP Top 10 Web Application Security Risks for ASP.NET](https://pluralsight.pxf.io/c/1196446/424552/7490?u=https%3A%2F%2Fwww.pluralsight.com%2Fcourses%2Fowasp-top10-aspdotnet-application-security-risks)
2. [What Every Developer Must Know About HTTPS](https://pluralsight.pxf.io/c/1196446/424552/7490?u=https%3A%2F%2Fwww.pluralsight.com%2Fcourses%2Fhttps-every-developer-must-know)
3. [Hack Yourself First: How to go on the Cyber-Offense](https://pluralsight.pxf.io/c/1196446/424552/7490?u=https%3A%2F%2Fwww.pluralsight.com%2Fcourses%2Fhack-yourself-first)
4. [The Information Security Big Picture](https://pluralsight.pxf.io/c/1196446/424552/7490?u=https%3A%2F%2Fwww.pluralsight.com%2Fcourses%2Finformation-security-big-picture)
5. [Ethical Hacking: Social Engineering](https://pluralsight.pxf.io/c/1196446/424552/7490?u=https%3A%2F%2Fwww.pluralsight.com%2Fcourses%2Fethical-hacking-social-engineering)
6. [Modernizing Your Websites with Azure Platform as a Service](https://pluralsight.pxf.io/c/1196446/424552/7490?u=https%3A%2F%2Fwww.pluralsight.com%2Fcourses%2Fmodernizing-websites-microsoft-azure)
7. [Introduction to Browser Security Headers](https://pluralsight.pxf.io/c/1196446/424552/7490?u=https%3A%2F%2Fwww.pluralsight.com%2Fcourses%2Fbrowser-security-headers)
8. [Ethical Hacking: SQL Injection](https://pluralsight.pxf.io/c/1196446/424552/7490?u=https%3A%2F%2Fwww.pluralsight.com%2Fcourses%2Fethical-hacking-sql-injection)
9. [Web Security and the OWASP Top 10: The Big Picture](https://pluralsight.pxf.io/c/1196446/424552/7490?u=https%3A%2F%2Fwww.pluralsight.com%2Fcourses%2Fweb-security-owasp-top10-big-picture)
10. [Ethical Hacking: Hacking Web Applications](https://pluralsight.pxf.io/c/1196446/424552/7490?u=https%3A%2F%2Fwww.pluralsight.com%2Fcourses%2Fethical-hacking-web-applications)

#### This is already the newest post!
[#### Weekly Upd...