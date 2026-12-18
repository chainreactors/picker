---
title: Smashing Security podcast #497: How Tetris and Frogger can slow down an AI hacker
url: https://grahamcluley.com/smashing-security-podcast-497/
source: GRAHAM CLULEY
date: 2026-12-17
fetch_date: 2026-12-18T07:28:58.683580
---

# Smashing Security podcast #497: How Tetris and Frogger can slow down an AI hacker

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

# Smashing Security podcast #497: How Tetris and Frogger can slow down an AI hacker

Hacking stories and cybersecurity insights

[![Graham Cluley](https://grahamcluley.com/wp-content/uploads/2023/07/cropped-cluley-250-jpeg-70x70.webp)

Graham Cluley](https://grahamcluley.com/author/grahamcluley/ "Link to other articles by Graham Cluley") @ 7:27 am, December 17, 2026

![](/wp-content/uploads/2024/11/bluesky-icon-48-1.png "Bluesky") [@grahamcluley.com](https://bsky.app/profile/grahamcluley.com "Link to @grahamcluley.com on Bluesky")
![](/wp-content/uploads/2025/06/linkedin-icon-48.png "LinkedIn") [/ grahamcluley](https://www.linkedin.com/in/grahamcluley/ "Follow Graham Cluley on LinkedIn")

![Smashing Security podcast #497: How Tetris and Frogger can slow down an AI hacker](https://grahamcluley.com/wp-content/uploads/2026/12/ss-episode-497.webp "Smashing Security podcast #497: How Tetris and Frogger can slow down an AI hacker")

Researchers hid Tetris, Frogger, and NetHack inside a hacked cloud account and promised the password to any AI hacker who could win. Some agents ignored the data it was sent in to steal and spent hours gaming instead.

Meanwhile, scammers are stealing women’s videos and swapping in AI-generated goth girls. Danny Palmer explains, and recounts how someone slid into his DMs and got answered entirely in Simpsons quotes.

All this and more in episode 497 of the “Smashing Security” podcast with cybersecurity expert and keynote speaker Graham Cluley, and special guest Danny Palmer.

[![Podcast artwork](https://media.redcircle.com/images/2026/12/16/18/b4bad335-d6da-41c9-8fda-9bda3e26129d_smashing-security-logo-3000px.jpg)](https://www.smashingsecurity.com)

Smashing Security #497

[Listen in Apple PodcastsListen](https://podcasts.apple.com/podcast/id1195001633 "Listen in Apple Podcasts")[Listen in SpotifyListen](https://open.spotify.com/show/3J7pBxEu43nCnRTSXaan8S "Listen in Spotify")

### [How Tetris and Frogger can slow down an AI hacker](https://www.smashingsecurity.com/497)

Other apps:[Apple Podcasts](https://podcasts.apple.com/podcast/id1195001633)[Spotify](https://open.spotify.com/show/3J7pBxEu43nCnRTSXaan8S)[Overcast](https://overcast.fm/itunes1195001633)[Pocket Casts](https://pca.st/podcast/4da3e600-b831-0134-106e-25324e2a541d)[Podcast Addict](https://podcastaddict.com/episode/https%3A//op3.dev/e/audio4.redcircle.com/episodes/255ba1a8-7e98-496d-83c7-e8275dc6b1a7/stream.mp3)[AntennaPod](https://antennapod.org/deeplink/subscribe?url=https%3A%2F%2Fwww.smashingsecurity.com%2Frss&title=Smashing%20Security)[Copy feed URL](https://www.smashingsecurity.com/rss)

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

DANNY PALMER

Unfortunately, we've got to the point where it very much feels like the rise of AI LLMs. Still struggle to pronounce that word when I say it out loud.

GRAHAM CLULEY

And you're Welsh, Danny. You should be able to handle words with double Ls.

DANNY PALMER

Double Ls, yeah. As we were discussing before recording, my Welsh language lessons are not going very well at all.

Smashing Security, Episode 497: How Tetris and Frogger Can Slow Down an AI Hacker, with Graham Cluley and special guest Danny Palmer.

Hello, hello, and welcome to Smashing Security, Episode 497. My name's Graham Cluley.

DANNY PALMER

And I'm Danny Palmer.

GRAHAM CLULEY

Hey, Danny, great to have you back on again. Not too long now till Krimbo.

DANNY PALMER

No, it's really creeping up on us. I mean, the year has flown by just stupidly fast.

I'm hoping to be able to take a nice break over Christmas, but with how various cyber events seem to be rolling and rolling up into some sort of crescendo.

I'm sure there's gonna be a bad Christmas present for someone out there.

GRAHAM CLULEY

I mean, let's be honest, there are going to be companies announcing their mega breach probably on Christmas Eve, hoping that the story is hidden away.

Yeah, that's what's gonna happen.

DANNY PALMER

Here's our press release we're putting out at 11:59 on Christmas Eve, hoping that no one will notice.

GRAHAM CLULEY

It's either that or, of course, the hackers themselves are targeting organisations over the holiday period because they're thinking, well, maybe the IT staff, there won't be as many people actually on call to deal and respond to an actual attack.

DANNY PALMER

I mean, that's the case as well. This is stuck in my head from reading some research years ago where I think in Eastern Europe, they celebrate Christmas differently over there.

So Orthodox Christmas is basically early January. I had stats indicating how Russian and Eastern European hackers were doing their business. They all shut down for Christmas as well.

Then they get back to work after their break, refreshed for the new year.

GRAHAM CLULEY

Well, before we kick off, let's thank this week's wonderful sponsor, Bantam. We'll be hearing more about them later on in the podcast.

This week on Smashing Security, we won't be talking about how an AI model could guess your phone PIN by watching a video of your thumb.

You'll hear no discussion of how a global police operation has hit the Akira ransomware gang.

And we won't even mention how British Prime Minister Andy Burnham has warned cyberattacks could cut off access to UK bank accounts.

So, Danny, what are you going to be talking about this week?

DANNY PALMER

I'm gonna be talking about how cyber scammers are stealing videos made by online influencers and are creepily replacing them with AI-generated goth girls.

GRAHAM CLULEY

And I'm gonna be describing how, given the choice, AI agents might prefer to play Frogger than to steal your data.

All this and much more coming up on this episode of Smashing Security.

GRAHAM CLULEY

This episode of Smashing Security is sponsored by Vanta.

GRAHAM CLULEY

It's 2 AM. Somewhere, a security team is drowning.

JOE

Graham, the spreadsheets. There are so many spreadsheets.

GRAHAM CLULEY

Vendor risk assessments unread. Audit evidence scattered like ash in the wind.

JOE

I filled out the same questionnaire 4 times this week, Graham. 4 times!

GRAHAM CLULEY

Some men choose to face this alone. But not tonight.

JOE

Okay, Graham, this is a bit much.

GRAHAM CLULEY

Yeah, fair point. Anyway, Vanta. Thank God. Vanta's a trust management platform that automates the mind-numbing stuff that makes you want to poke your eyes...