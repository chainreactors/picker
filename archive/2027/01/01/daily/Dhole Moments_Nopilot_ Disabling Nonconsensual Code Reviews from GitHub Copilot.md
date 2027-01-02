---
title: Nopilot: Disabling Nonconsensual Code Reviews from GitHub Copilot
url: https://soatok.blog/2027/01/01/nopilot-disabling-nonconsensual-code-reviews-from-github-copilot/
source: Dhole Moments
date: 2027-01-01
fetch_date: 2027-01-02T08:40:53.145301
---

# Nopilot: Disabling Nonconsensual Code Reviews from GitHub Copilot

[Skip to the content](#site-content)

Search

[Dhole Moments](https://soatok.blog/)

Software, Security, Cryptography, and Furries

Menu

* [Home](https://soatok.blog/)
* [Blog](https://soatok.blog/b/)
* [Explore](https://soatok.blog/explore/)
* [About](https://soatok.blog/about/)

Search

Search for:

Close search

Close Menu

* [Home](https://soatok.blog/)
* [Blog](https://soatok.blog/b/)
* [Explore](https://soatok.blog/explore/)
* [About](https://soatok.blog/about/)

Categories

[Society](https://soatok.blog/tag/society/)

# Nopilot: Disabling Nonconsensual Code Reviews from GitHub Copilot

* Post author

  By [Soatok](https://soatok.blog/author/soatok/)
* Post date

  [January 1, 2027](https://soatok.blog/2027/01/01/nopilot-disabling-nonconsensual-code-reviews-from-github-copilot/)

![Nopilot: Disabling nonconsensual code reviews from GitHub Copilot](https://i0.wp.com/soatok.blog/wp-content/uploads/2027/01/BlogHeader-2027-Nopilot.png?fit=1200%2C675&ssl=1)

I’ve been complaining for years that [tech companies violate consent](https://soatok.blog/2024/02/27/the-tech-industry-doesnt-understand-consent/). The entire AI strategy at most companies is “force it down everyone’s throats,” so there’s no wonder that people hate AI now.

Earlier today, a user submitted [a pull request](https://github.com/fedi-e2ee/public-key-directory-specification/pull/128) with a trivial link fix to the Fediverse E2EE specification repo. To my surprise, a GitHub Copilot code review kicked off.

I never enabled any Copilot features, and vaguely remembered going out of my way to disable some that were enabled by default (fuck you, Microsoft, and your dark patterns), so this astonished me.

I looked for an option to disable it, and could not find one. I even asked Copilot itself, and it couldn’t find a satisfactory solution either.

So I took matters into my own paws.

![Evil Laugh](https://i0.wp.com/soatok.blog/wp-content/uploads/2020/04/soatok_stickerpack-evil-laughter.png?resize=512%2C512&ssl=1)

Art: [CMYKat](https://cmykatgraphics.carrd.co/)

## Introducing Nopilot

**[Nopilot](https://github.com/soatok/nopilot)** is a simple GitHub action you can install in your projects to automatically close (or, at least, fail) pull requests when the user triggers Copilot to do a “code review”.

You can install it [like so](https://github.com/fedi-e2ee/public-key-directory-specification/blob/main/.github/workflows/nopilot.yml). I recommend running [zizmor](https://zizmor.sh/) and Dependabot regularly to keep it up to date in case I screwed something up and need to issue an update.

There are two “modes”:

1. **Fail** simply causes pull requests to have a red X on them.
2. **Close** automatically closes the pull requests once Copilot is summoned.

If you want any other features (e.g., a customizable scolding message to be posted with the closure), feel free to send me a pull request.

### You should submit this to the GitHub Actions marketplace!

Nah.

I’m not a lawyer, but at a glance, I’m *pretty sure* that accepting the Marketplace TOS would be a bad move.

### Why don’t you just move off GitHub instead?

First, that’s kind of rude. (Several people have asked this already, and they generally used more profanity than I wrote in this section’s heading.)

If you find yourself asking (or demanding, as some were) that anyone uproot themself and migrate to some other platform, there’s basically no way you know the constraints they’re operating under.

Finally, quitting is kind of lame. I’d much rather vend a solution to Microsoft’s dark patterns in a way that’s easy for other people to pick up. That’s *way* funnier than a mere boycott.

---

I’m keeping this one brief. Expect longer and more insightful blog posts later in 2027.

(RSS users may have a stale erroneous blog post that went out on New Years Eve in their readers. That was meant to publish if I was inactive too long. Because I was largely away during the holidays, I forgot to kick the can further down the road. Sorry for the scare.)

* Tags

  [AI](https://soatok.blog/tag/ai/), [consent](https://soatok.blog/tag/consent/), [Copilot](https://soatok.blog/tag/copilot/), [dark patterns](https://soatok.blog/tag/dark-patterns/), [GitHub](https://soatok.blog/tag/github/), [Society](https://soatok.blog/tag/society/), [Technology](https://soatok.blog/tag/technology/)

![](https://secure.gravatar.com/avatar/62964206396b67fb3a8985b19dc274f74b1a9232374e189577c0f1388fdc73f2?s=160&d=identicon&r=g)

## By Soatok

Security engineer with a fursona. Ask me about dholes or Diffie-Hellman!

[View Archive →](https://soatok.blog/author/soatok/)

---

[←
Rumors Will Metastasize](https://soatok.blog/2026/12/02/rumors-will-metastasize/)

---

Copyright © 2020 - 2026 Dhole Moments,
written by Soatok Dreamseeker.

Unless otherwise specified, the works on this blog are licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). Any reproduction must include all original content, artwork, and context. Partial or altered copies violate the license.

©
2027 [Dhole Moments](https://soatok.blog/)

[To the top ↑

Up ↑](#site-header)

Close

Ad-blocker not detected

Consider installing a browser extension that blocks ads and other malicious scripts in your browser to protect your privacy and security. [Learn more.](https://stefanbohacek.com/project/detect-missing-adblocker-wordpress-plugin/#resources)

Loading Comments...

Write a Comment...

Email

Name

Website