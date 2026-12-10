---
title: NemesIIS - patch your Microsoft IIS servers immediately, (Wed, Dec 9th)
url: https://isc.sans.edu/diary/rss/33592
source: SANS Internet Storm Center, InfoCON: yellow
date: 2026-12-09
fetch_date: 2026-12-10T16:07:36.621706
---

# NemesIIS - patch your Microsoft IIS servers immediately, (Wed, Dec 9th)

# [Internet Storm Center](/)

[Sign In](/login.html)
[Sign Up](/register.html)

Handler on Duty: [Guy Bruneau](/handler_list.html#guy-bruneau "Guy Bruneau")

Threat Level: [yellow](/infocon.html)

* [previous](/diary/33588)
* [next](/diary/33594)

Click [HERE](https://www.sans.org/profiles/bojan-zdrnja) to learn more about classes Bojan is teaching for SANS

# [NemesIIS - patch your Microsoft IIS servers immediately](/forums/diary/NemesIIS%2Bpatch%2Byour%2BMicrosoft%2BIIS%2Bservers%2Bimmediately/33592/)

**Published**: 2026-12-09. **Last Updated**: 2026-12-09 18:20:17 UTC
**by** [Bojan Zdrnja](/handler_list.html#bojan-zdrnja) (Version: 1)

[0 comment(s)](/diary/NemesIIS%2Bpatch%2Byour%2BMicrosoft%2BIIS%2Bservers%2Bimmediately/33592/#comments)

EDIT: since the full RCE exploit is out, and this can be easily made wormable, we are raising [Infocon](https://isc.sans.edu/infocon.html) to **YELLOW**.

While we have been flooded with various security vulnerabilities in last few weeks (or is it months?), there was one vulnerability patched yesterday which definitely needs your attention!

The vulnerability is NemesIIS (CVE-2026-142748), which is a Pre-Authentication Remote Code Execution (RCE) vulnerability in the ASP.NET runtime compilation pipeline on Microsoft IIS.

Microsoft released the patch in the December’s bundle (yesterday!) and what needs to be stressed out is that **\*EVERY\*** Microsoft IIS server that runs ASP.NET on .NET framework without these patches is vulnerable.
The only case you are not vulnerable is if you installed the patch, or if you are running ASP.NET Core and .NET 5 or later.

A Proof of Concept exploit has been published, and a real code execution exploit can be easily achieved (and they are already floating around), here’s a screenshot of a compromised Microsoft IIS server in a real-world setup by my colleague Danko:

![](https://isc.sans.edu/diaryimages/images/image(5).png)

While this is running as a defaultapppool account, escalation to SYSTEM is trivial because (as you can see on this screenshot), the account has by default the SeImpersonatePrivilege privilege. In other words – if your IIS server is accessible, and not patched, getting SYSTEM on it is trivial.

We’ve seen a lot of vulnerabilities posted recently where real world exploitation was questionable or difficult (or required you to send gigabytes of traffic). This one is easy, comes in one request and extremely dangerous. **PATCH PATCH PATCH**

Oh yes - I almost forgot. If your server is publicly exposed, and you didn't patch I also suggest that you change your MachineKey. The reason is that an attacker could have dumped your MachineKey and use to to achieve RCE through deserialization (which is there "as a feature") even after you patch!

-- Bojan
[@bojanz](https://x.com/bojanz)
[INFIGO IS](https://www.infigo.is)

Keywords:

[0 comment(s)](/diary/NemesIIS%2Bpatch%2Byour%2BMicrosoft%2BIIS%2Bservers%2Bimmediately/33592/#comments)

Click [HERE](https://www.sans.org/profiles/bojan-zdrnja) to learn more about classes Bojan is teaching for SANS

* [previous](/diary/33588)
* [next](/diary/33594)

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
  + [DShield Sensor](/howto.html)
  + [DNS Looking Glass](/tools/dnslookup)
  + [Honeypot (RPi/AWS)](/tools/honeypot)
  + [InfoSec Glossary](/tools/glossary)
* [Contact Us](/contact.html)
  + [Contact Us](/contact.html)
  + [About Us](/about.html)
  + [Handlers](/handler_list.html)* [About Us](/about.html)

[Slack Channel](/slack/index.html)

[Mastodon](https://infosec.exchange/%40sans_isc)

[Bluesky](https://bsky.app/profile/sansisc.bsky.social)

[X](https://twitter.com/sans_isc)

![](/adimg.html?id=)

© 2026 SANS™ Internet Storm Center
Developers: We have an [API](/api/) for you!   [![Creative Commons License](/images/cc.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

* [Link To Us](/linkback.html)
* [About Us](/about.html)
* [Handlers](/handler_list.html)
* [Privacy Policy](/privacy.html)