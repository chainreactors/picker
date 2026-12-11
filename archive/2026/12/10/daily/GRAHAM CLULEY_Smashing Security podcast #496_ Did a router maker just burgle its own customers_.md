---
title: Smashing Security podcast #496: Did a router maker just burgle its own customers?
url: https://grahamcluley.com/smashing-security-podcast-496/
source: GRAHAM CLULEY
date: 2026-12-10
fetch_date: 2026-12-11T17:21:24.131495
---

# Smashing Security podcast #496: Did a router maker just burgle its own customers?

[Skip to content](#content)

[![

](https://grahamcluley.com/wp-content/uploads/2026/10/reel-poster.webp)](/wp-content/uploads/2026/01/graham-cluley-reel.mp4)

[CHECK AVAILABILITY](/#form "Hire cybersecurity expert Graham Cluley to speak at your event")

[GRAHAM CLULEY](https://grahamcluley.com/)

Cybersecurity keynote speaker

×

[Graham Cluley](/ "Graham Cluley")

[Speaking](/ "Speaking")  ⦁  [Writing](/writing/ "Writing")  ⦁  [Podcast](/podcasts/ "The Smashing Security podcast")  ⦁  [Contact](/contact/ "Contact Graham Cluley")  ⦁  [About](/about/ "About Graham Cluley")

[CHECK AVAILABILITY](/#form "Hire cybersecurity expert Graham Cluley to speak at your event")

[CHECK AVAILABILITY](/#form "Hire cybersecurity expert Graham Cluley to speak at your event")

MENU

[Speaking](/ "Home") ·
[Writing](/writing/ "Writing") ·
[Podcast](/podcasts/ "Podcast") ·
[Contact](/contact/ "Contact") ·
[About](/about-this-site/ "About")

⁠This week's sponsor: [Browse privately with a secure VPN that safeguards your privacy. Unblock content worldwide. Get 64% Off Proton VPN.](https://grahamcluley.com/go/protonvpn/)

[ⓘ](/sponsorship/ "Learn more about sponsoring this website")

# Smashing Security podcast #496: Did a router maker just burgle its own customers?

Hacking stories and cybersecurity insights

[![Graham Cluley](https://grahamcluley.com/wp-content/uploads/2023/07/cropped-cluley-250-jpeg-70x70.webp)

Graham Cluley](https://grahamcluley.com/author/grahamcluley/ "Link to other articles by Graham Cluley") @ 11:01 am, December 10, 2026

![](/wp-content/uploads/2024/11/bluesky-icon-48-1.png "Bluesky") [@grahamcluley.com](https://bsky.app/profile/grahamcluley.com "Link to @grahamcluley.com on Bluesky")
![](/wp-content/uploads/2025/06/linkedin-icon-48.png "LinkedIn") [/ grahamcluley](https://www.linkedin.com/in/grahamcluley/ "Follow Graham Cluley on LinkedIn")

![Smashing Security podcast #496: Did a router maker just burgle its own customers?](https://grahamcluley.com/wp-content/uploads/2026/12/ss-episode-496.webp "Smashing Security podcast #496: Did a router maker just burgle its own customers?")

Your house is burgled, so you call a locksmith. They fix the lock, and everything seems fine. Two weeks later, your video doorbell shows someone letting themselves in again. It’s the locksmith, and they’ve only just got round to mentioning it. That’s basically what a router maker did to its own customers.

Meanwhile, we ask: when is a bit not a bit? Why does cryptography’s alphabet soup of numbers have everyone panicking about the wrong things?

All this and more in episode 496 of the “Smashing Security” podcast with cybersecurity expert and keynote speaker Graham Cluley, and special guest Paul Ducklin.

[![Podcast artwork](https://media.redcircle.com/images/2026/12/9/15/5fdb75e7-f983-4232-8f3b-740365ae4295_smashing-security-logo-3000px.jpg)](https://www.smashingsecurity.com)

Smashing Security #496

[Listen in Apple PodcastsListen](https://podcasts.apple.com/podcast/id1195001633 "Listen in Apple Podcasts")[Listen in SpotifyListen](https://open.spotify.com/show/3J7pBxEu43nCnRTSXaan8S "Listen in Spotify")

### [Did a router maker just burgle its own customers?](https://www.smashingsecurity.com/496)

Other apps:[Apple Podcasts](https://podcasts.apple.com/podcast/id1195001633)[Spotify](https://open.spotify.com/show/3J7pBxEu43nCnRTSXaan8S)[Overcast](https://overcast.fm/itunes1195001633)[Pocket Casts](https://pca.st/podcast/4da3e600-b831-0134-106e-25324e2a541d)[Podcast Addict](https://podcastaddict.com/episode/https%3A//op3.dev/e/audio4.redcircle.com/episodes/fe15fc53-f96d-41fc-819d-cd58af043c49/stream.mp3)[AntennaPod](https://antennapod.org/deeplink/subscribe?url=https%3A%2F%2Fwww.smashingsecurity.com%2Frss&title=Smashing%20Security)[Copy feed URL](https://www.smashingsecurity.com/rss)

↺
15

↻
30
0:00

Learn more

0:00
0:00

0:00

1×

Enjoying the show? [Listen in Apple Podcasts](https://podcasts.apple.com/podcast/id1195001633) and hit Follow.Enjoying the show? [Listen in Spotify](https://open.spotify.com/show/3J7pBxEu43nCnRTSXaan8S) and hit Follow.×

Show full transcript
▼

![Transcript](https://grahamcluley.com/wp-content/uploads/2026/04/transcript.webp)This transcript was generated automatically, probably contains mistakes, and has not been manually verified.

GRAHAM CLULEY

They said some users reviewing their device logs may see outbound investigation connections.

PAUL DUCKLIN

Investigation connections?

GRAHAM CLULEY

Yes.

PAUL DUCKLIN

It's an interesting choice of words.

GRAHAM CLULEY

To this particular IP address.

PAUL DUCKLIN

I know where this is going. It's them, isn't it?

GRAHAM CLULEY

Yeah, it was them. Smashing Security, episode 496. Did a router maker just burgle its own customers? With Graham Cluley and special guest Paul Ducklin.

Hello, hello, and welcome to Smashing Security, episode 496. My name's Graham Cluley.

PAUL DUCKLIN

And my name is still Paul Ducklin.

GRAHAM CLULEY

Still Paul Ducklin. Haven't been upgraded just yet, Duck.

PAUL DUCKLIN

No.

GRAHAM CLULEY

Is it possible to upgrade a duck?

PAUL DUCKLIN

Well, I—

GRAHAM CLULEY

Where do ducks come on the pecking order?

PAUL DUCKLIN

Oh dear, I walked into that. I consider the duck my totem animal, but I accept geese and swans as honorary totems too. I put them all on the same pedestal, Graham.

GRAHAM CLULEY

All right.

PAUL DUCKLIN

No, very egalitarian in my anassitude.

GRAHAM CLULEY

Well, all right, let's get on with it. Before we kick off, let's thank this week's wonderful sponsors, CoreView and Vanta. We'll be hearing more about them later on in the podcast.

Unknown

This week on Smashing Security.

GRAHAM CLULEY

We won't be talking about how WhatsApp's new scam alert feature tries to spot fraudsters without reading your messages.

Unknown

You'll hear no discussion of—

GRAHAM CLULEY

How a hack forced the US State Department to shut down its worldwide system for paying diplomats.

Unknown

And we won't even mention—

GRAHAM CLULEY

How Nestlé, the world's biggest food maker, is reportedly facing an $80 million ransomware demand. So Duck, what are you going to be talking about this week?

PAUL DUCKLIN

I am going to be asking the question, when is a bit not a bit?

GRAHAM CLULEY

And I'm gonna be talking about the locksmith who let themselves into your house through the hole the burglar made in your window and forgot to mention it for 2 weeks.

All this and much more coming up in this episode of Smashing Security. This episode is sponsored by Tenant & Observer for Microsoft 365 from CoreView.

And I've gotta ask, Joe, why are you wearing a cape?

JOE

Good evening. I have come to observe your tenant. Simply grant me write access to production, global admin, purely so that I may look.

GRAHAM CLULEY

No, I'm not going to do that.

JOE

I promise I will touch nothing.

GRAHAM CLULEY

Nobody gives write access to a production tenant just to have a look, and Tenant Observer doesn't ask for it.

Tenant Observer for Microsoft 365 from CoreView connects through one Microsoft Graph app that can only read, and Microsoft enforces that scope, not a man in a cape.

JOE

It is a very nice cape.

GRAHAM CLULEY

You give consent.

JOE

You invite it in.

GRAHAM CLULEY

Fine, you can see it in Entra, and you revoke it when you want.

JOE

Like garlic.

GRAHAM CLULEY

Yes, like garlic, Joe. And the day you connect becomes your starting point. Tenant Observer watches for drift and keeps a before and after record of each setting it checks.

JOE

Before and after? I don't show up in before and after pictures or mirrors.

GRAHAM CLULEY

Which is why you're not getting access to anything. Find out more about Tenant Observer at smashingsecurity.com/coreview.

And thanks to Tenant Observer from CoreView for supporting the show.

JOE

Could I at least have read-only access to your fridge?

GRAHAM CLULEY

Why?

JOE

There is a black pudding in there calling my name. Bleh!

GRAHAM CLULEY

Now, c...