---
title: Debugging Routers
url: https://lucumr.pocoo.org/2026/12/12/debugging-routers/
source: Armin Ronacher's Thoughts and Writings
date: 2026-12-12
fetch_date: 2026-12-13T15:10:26.326692
---

# Debugging Routers

[Armin Ronacher](/about/)'s Thoughts and Writings

* [blog](/)* [archive](/archive/)* [projects](/projects/)* [talks](/talks/)* [about](/about/)

# Debugging Routers

written on December 12, 2026

I have been using [Pi](https://pi.dev/) quite excessively for things that are
not coding. In particular, troubleshooting. Because it runs in a terminal, you
can have it running on remote servers trivially and even in recovery consoles.

Models for a while have also been really quite good at debugging networking
equipment. Except that when that is your actual internet, then having it mess
with the router often means that it loses connection to the token source, as it
needs an internet connection to work.

Last night I asked my agent to have a look at the modem that the ISP gave me.
The customer support was already offline, and they did not send me the
credentials for the connection yet, but I knew they were somewhere in the rental
modem. Pi within a minute found the credentials hidden in plain text on the
HTML status page of the router.

Hilariously enough though, my Netgear Orbi, on the other hand, gave me a 500
Internal Server Error when I tried to save those credentials myself in the UI.

I then had the agent figure out what is going on. Apparently, there were some
invisible hidden inputs with bad data that caused the issue. But to make all
of this work, the trick is to use an iPhone or other device with USB tethering
and to have it prioritize this connection over the Wi-Fi.

In **System Settings → Network → Set Service Order** and drag **iPhone USB**
above **Wi-Fi** or whatever you use. That was not entirely obvious from the
dialog. You can, however, also have your agent do the same thing. With that, the
Mac uses the phone for internet access but can still talk to the router over
Wi-Fi. If you tell it, it will also understand what is going on and issue the
right commands to always do the requests to the right network to validate that
stuff works.

Also, a great use case is to have the agent just take a look at the networking
settings and see if it can optimize something. In my case, it definitely
identified some rather unfortunate settings choices, and it managed to finally
unfuck my IPv6 setup, which I just really did not have the motivation for myself.

This entry was tagged
[ai](/tags/ai/) and
[networking](/tags/networking/)

[copy as](/2026/12/12/debugging-routers.md) / [view](/2026/12/12/debugging-routers.md) markdown

© Copyright 2026 by Armin Ronacher.

Content licensed under the Creative Commons
Attribution-NonCommercial 4.0 International [License](https://creativecommons.org/licenses/by-nc/4.0/).

Contact me via mail,
[bluesky](https://bsky.app/profile/mitsuhiko.at),
[x](http://x.com/mitsuhiko), or
[github](http://github.com/mitsuhiko).

You can [sponsor me on github](https://github.com/sponsors/mitsuhiko/).

More info: [imprint](/about#imprint) &
[AI transparency](/ai-transparency).
Subscribe via [atom](/feed.atom "Armin Ronacher's
            Thoughts and Writings") / [RSS](/feed.xml "Armin Ronacher's
            Thoughts and Writings").

Color scheme:
 auto,
 light,
 dark.