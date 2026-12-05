---
title: Detecting Police Cars Using Wi-Fi and Bluetooth
url: https://www.schneier.com/blog/archives/2026/12/detecting-police-cars-using-wi-fi-and-bluetooth.html
source: Schneier on Security
date: 2026-12-04
fetch_date: 2026-12-05T10:02:58.274747
---

# Detecting Police Cars Using Wi-Fi and Bluetooth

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

## Detecting Police Cars Using Wi-Fi and Bluetooth

SØPHIA is an Android app that [detects](https://www.thedrive.com/news/your-phone-can-spot-undercover-cop-cars-for-you-using-wifi-and-bluetooth) undercover police cars by their electromagnetic broadcasting:

> More details from the dev:
>
> “SØPHIA observes wireless information available to your phone. Some drones, cameras, vehicles, and other equipment may be observable when they emit supported signals within range. Not every device broadcasts a detectable signal.”
>
> “A signal or manufacturer match is context, not proof of who owns a device or what it’s being used for. SØPHIA does not read private messages or pinpoint a transmitter’s location.?
>
> For spotting police cars, this could be a great companion to a radar detector. A modern police car is loaded with electronics: body cams, dash cams, in-car routers, laptops, fleet telematics, and all the docks and gateways that tie it together. Plenty of that gear is constantly announcing itself over Bluetooth and Wi-Fi so it can pair with everything else. An unmarked Charger can look like any other Charger, but it can’t easily hide that it’s broadcasting like a rolling IT closet.

Tags: [Android](https://www.schneier.com/tag/android/), [Bluetooth](https://www.schneier.com/tag/bluetooth/), [cars](https://www.schneier.com/tag/cars/), [police](https://www.schneier.com/tag/police/), [Wi-Fi](https://www.schneier.com/tag/wi-fi/)

[Posted on December 4, 2026 at 7:02 AM](https://www.schneier.com/blog/archives/2026/12/detecting-police-cars-using-wi-fi-and-bluetooth.html) •
[6 Comments](https://www.schneier.com/blog/archives/2026/12/detecting-police-cars-using-wi-fi-and-bluetooth.html#comments)

### Comments

Tom •
[December 4, 2026 7:51 AM](https://www.schneier.com/blog/archives/2026/12/detecting-police-cars-using-wi-fi-and-bluetooth.html/#comment-460191)

Are there places left in the world where a radar detector is of any relevance at all? AFAIK all speed detection kit now works by detecting the blue/red-shift of a short burst of reflected IR or UV laser light – very difficult to detect with any reliability at all, because the chances of it hitting your detector are very slim.

Snarki, child of Loki •
[December 4, 2026 9:25 AM](https://www.schneier.com/blog/archives/2026/12/detecting-police-cars-using-wi-fi-and-bluetooth.html/#comment-460194)

Pro tip:
when setting up a wifi router/hotspot, use the SSID “FBIVAN3”.

Clive Robinson •
[December 4, 2026 10:49 AM](https://www.schneier.com/blog/archives/2026/12/detecting-police-cars-using-wi-fi-and-bluetooth.html/#comment-460200)

@ ALL,

The police vehicle does not have to “transmit” to be detected.

Some years ago on this blog around the time of the Ed Snowden cache and the TAO ATN catalogue I mentioned this as an indicator of how out of date or deliberately restricted the catalogue was.

Put simply if somebody is “Direction Finding”(DF) they rotate an antenna in the RF field. This can be done mechanically or electronically, manually or automatically. With electronically and automatically being the preferred way as it does not require “operator training” over reading a seven segment display of a relative bearing to the front of the car.

The thing about an antenna is it converts the field to a movement of charge on it, which in turn creates a field that is in turn radiated. This is phase related to the first field, if the antenna does not move the resulting phase remains constant thus is usually imperceptible.

To see this imagine a wave tank or rippling stream in which you put an upright stick you will see a pattern much like you will with the bows of a boat that remains constant.

This is what the antenna or any conductor or dielectric does. If it is static then the phase of the field remains static, if however it moves the phase moves in sympathy to the rate of movement and direction.

The thing is though, if the phase change is dynamic / changing in practical terms it is detectable as a Frequency Modulated transmission on the transmitted signal (as well as AM signal).

If the antenna rotates at a constant rate as happens with automated direction finding antennas then in effect it transmits a tone at this rate, and this can be detectable at a distance of quite a few meters.

So back to detecting police cars… As part of trying to catch stolen vehicles, car owners can have a device fitted that transmits an identity. Many police cars have been fitted with a direction finding unit to locate the cars and hopefully the thieves.

Thus any signal that is close to the resonant frequency of those antennas will be reradiated with the rotation imposed as a tone.

This can be detected and the tone radiated by it’s rotation can be used to locate it’s direction by a non rotating antenna with a pair of such antennas used to triangulate it’s position.

Back in the 1980’s as I’ve mentioned I used to have involvement with “FM Pirate Radio” which the authorities wished to stop.

In the early days the broadcasts were recorded on cassette tape which were swapped over “at the top of the hour”. To cover “the gap” some stations used a receiver for picking up the news from a commercial broadcaster and rebroadcasted it, giving the impression of a live broadcast.

This unfortunately gave a “time window” when the authorities could catch someone “in the act”.

To get around this and allow “live broadcasts” a friend and I developed various “link transmitters” that could be used from a remote studio. Initially we used the old Band 1 VHF frequencies that had been used for 405 line black and white TV transmissions as getting the receiver out of old TV sets from “jumble sales” was easy.

The authorities as a response then went after the link transmitter. Because as “engineers” we sat around drinking tea in a nearby cafe, and “listening in” to the link transmission we started to hear these DF induced tones shortly before a raid hit.

It was this that gave rise to a little research and realisation thus we developed an alarm box for “select customers” who would then “switch studios”.

It was a cat and mouse game with the authorities not realising they had become the mouse in the game. And thus failing their political masters.

They eventually switched to propaganda of claiming it was funded by drugs money and the like, which at the time it certainly was not.

Though once they put the idea out there… Yup the drug dealers did start to move in and at the first sign of that I got out as I could see the way things were “Going to go “Pete Tong” fairly quickly.

I had the advantage of having always been low-key and keeping it all well away from my own doorstep. My friend due to his wife who liked “the glamour” of the night club visits and music industry events and what went with it was not low key and thus trouble came to their door step and hospital visits resulted.

I also “moved house” and “jo...