---
title: A Christmas Present: Headless for Non-Commercial
url: https://binary.ninja/2026/12/24/headless-for-non-commercial.html
source: Binary Ninja
date: 2026-12-24
fetch_date: 2026-12-25T08:17:58.201536
---

# A Christmas Present: Headless for Non-Commercial

[Skip to main content](#main-content)

[![Binary Ninja](/images/binary-ninja-wordmark-light-2tone.svg)](/)

Features

[Features Overview](/features/)
[Enterprise](/enterprise/)

[Sidekick](https://sidekick.binary.ninja)
[Portal](https://portal.binary.ninja/dashboard)
[Training](/training/)

Support

[Support Overview](/support/)
[Extended Support](/support/extended.html)
[Documentation](/support/#documentation)
[License/Installer Recovery](/recover/)
[Renew Current License](/renew/)
[Slack Signup](https://slack.binary.ninja/)
[FAQ](/faq/)
[Sponsorship Information](/sponsorship/)
[Contact Us](/support/)

[Blog](/blog/)
[Gear](https://shop.binary.ninja)

[Try For Free](/free)
[Purchase](/purchase)

Not a bird, a plane, it's [Binary Ninja 6.0](/2026/09/03/binary-ninja-6.0-krypton.html)! A
super-powered release with more improvements than ever. Massive performance gains, binary similarity, TMS320C6x, MCP, and much more.

[Binary Ninja Blog](/blog/)

# A Christmas Present: Headless for Non-Commercial

By [Jordan Wiens](https://github.com/psifertex)
 2026-12-24

![The Binary Ninja characters in a sleigh pulled by reindeer Phido and Philine. >](/blog/images/christmas-2026/merry-christmas.jpg)

Merry Christmas from all of us at Vector 35! This year we have a present for all Non-Commercial users: headless automation is no longer limited to Commercial and Ultimate. Starting with development build 6.1.11379, Binary Ninja Non-Commercial can use the API without the UI too!

With a Non-Commercial license you can now:

* Run Python scripts without the UI using either the bundled `bnpython3`, or run [`install_api.py`](https://dev-docs.binary.ninja/dev/batch.html#install-the-api) and `import binaryninja` from your own Python environment.
* Write standalone C++ and Rust programs that load the core directly.
* Use the headless MCP server. The standalone `binaryninja_mcp` stdio server ships with Non-Commercial on macOS and Linux, alongside the MCP server built into the UI. Unfortunately Windows does not support the headless MCP due to file system locking making it problematic with our update infrastructure. See the [MCP guide](https://dev-docs.binary.ninja/guide/mcp.html) for client setup.

The [batch processing guide](https://dev-docs.binary.ninja/dev/batch.html) has a lot of information on using headless
that you may find helpful.

## Dev Only

This change is only in development builds until the next stable release. The rest of the website, including the [purchase page](/purchase/) and the stable documentation, wonât reflect these changes until after the [next release](https://github.com/Vector35/binaryninja-api/milestone/32).

If you arenât already on dev and want to try it out, open the `Update Channel` dialog (`[CMD/CTRL] p`, then `Update Channel`), choose the âDevelopmentâ channel, and update to the latest build. Development builds are available to anyone with active support.

## Remaining Restrictions

The [Non-Commercial license](https://docs.binary.ninja/about/license/noncommercial.html) itself hasnât changed. Itâs still for non-commercial use only, and it still allows one running instance of Binary Ninja at a time, so a headless script counts as that instance just like the UI does. Projects also remain a Commercial and Ultimate feature.

If you run into problems, let us know on [Slack](https://slack.binary.ninja/) or [GitHub](https://github.com/Vector35/binaryninja-api/issues).

## Happy New Year

We hope you enjoy this (slightly early) Christmas present from all of us at Vector 35. As a small aside, weâre taking a break from support for the next week, so if you reach out to us, please be aware the team is taking a much-deserved rest. Weâre looking forward to showing you what our plans are for 2027. Happy holidays, and happy reversing!

Tagged

* [announcements](/tag/announcements)

## About Us

Binary Ninja is brought to you by Vector 35, a group of hackers who started to make games and reverse engineering tools. Or, maybe they're game developers who still think they can hack? Either way, they're having fun doing it.

## Contact

Vector 35
PO Box 971
Melbourne, FL 32902

[[email protected]](/cdn-cgi/l/email-protection#03616a6d62717a6d6a6d696243756660776c7130362d606c6e)

+1-321-306-5535

[Join us on Slack](https://slack.binary.ninja/)

[Mailing List Sign-Up](https://41aup4.share-na2.hsforms.com/29wZPDRsySp-r6qz2-yAhQg)

## Resources

* [User Documentation](https://docs.binary.ninja/)
* [API Reference](https://api.binary.ninja/)
* [Support](/support/)
* [FAQ](/faq/)
* [Changelog](/changelog/)
* [Manage Licenses & Downloads](https://portal.binary.ninja/)

Â© 2015-2026 Vector 35. All rights reserved. Binary NinjaÂ® is a registered trademark of Vector 35.

[Software EULA](https://docs.binary.ninja/about/license.html)
[Privacy Policy](/privacy/)
[Service Status](https://status.binary.ninja/)