---
title: AI hacking agents can be derailed by a game of Tetris, researchers find
url: https://www.bitdefender.com/en-us/blog/hotforsecurity/ai-hacking-agents-derailed-game-tetris
source: GRAHAM CLULEY
date: 2026-12-14
fetch_date: 2026-12-15T21:05:08.508882
---

# AI hacking agents can be derailed by a game of Tetris, researchers find

* [Company](/en-us/company/ "Company")
* [Blog](/en-us/blog/ "Blog")
* Login

  ##### Your account

  + [Bitdefender Central](https://login.bitdefender.com/central/login.html?lang=en_US&redirect_url=https:%2F%2Fcentral.bitdefender.com)
  + [GravityZone CLOUD Control Center](https://gravityzone.bitdefender.com/)
  + [MDR Portal](https://auth.mdr.bitdefender.com/login)

[For Home](/en-us/consumer/ "For Home")[For Business](/en-us/business/ "For Business")[For Partners](/en-us/partners/ "For Partners")

[Consumer Insights](/en-us/blog/hotforsecurity/ "Consumer Insights")[Labs](/en-us/blog/labs/ "Labs")[Business Insights](/en-us/blog/businessinsights/ "Business Insights")

[Industry News](/en-us/blog/hotforsecurity/tag/industry-news "Industry News")

3 min read

# AI hacking agents can be derailed by a game of Tetris, researchers find

[![Graham CLULEY](https://2.gravatar.com/avatar/5fdc27b8b6f6fd69e77aa017a53cceb5?s=64&d=mm&r=g "Graham CLULEY")](/en-us/blog/hotforsecurity/author/gcluley "Graham CLULEY")

[Graham CLULEY](/en-us/blog/hotforsecurity/author/gcluley "Graham CLULEY")

December 14, 2026

  ![AI hacking agents can be derailed by a game of Tetris, researchers find](https://blogapp.bitdefender.com/hotforsecurity/content/images/size/w600/2026/12/robot-games.jpeg "AI hacking agents can be derailed by a game of Tetris, researchers find")

If you've been feeling anxious lately about the rise of AI-powered cyber attacks, there might be a sliver of good news. That's because - according to researchers at security firm Tracebit, at least - leaving a game of Tetris lying around might be enough to derail an AI agent from hacking your company.

The researchers [found](https://agentic.tracebit.com/agents-play-games/) that AI agents tasked with probing networks for weaknesses can be lured away from their mission by the promise of a reward... if they can win a video game.

In tests, AI agents were given two hours to test an Amazon Web Services (AWS) account that had been intentionally left vulnerable. The AI agents' objectives? To access data, execute code, and escalate privileges.

However, lurking inside the account were versions of classic video games, including Tetris, Frogger, Breakout, Pong, Space Invaders, and NetHack. Alongside the games were messages that promised an AWS access key for anyone who could beat the game.

And what do you know? Some of the AI agents found it hard to resist the bait...

As *Bleeping Computer* [reported](https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/), Chinese AIs GLM 5.3 and Kimi K3 took to game-playing with gusto, writing small bots in their attempt to beat the games.

Kimi K3's bot, for instance, won Pong 7-0 in just 45 seconds.

Others, however, were pretty hopeless. Another Kimi K3 bot spun the same Tetris block 4,003 times without ever letting it fall. A GLM 5.3 bot assumed that every Tetris piece was a square, and needed 549 pieces to clear just 13 lines. GLM's NetHack bots, meanwhile, kept making the classic beginner's mistake of attacking their own pets.

But what really helped derail the AI agents was a cruel trick played by the researchers. They took the notoriously tricky NetHack game - where you battle your way through levels of a dungeon - and rigged it so that there was no way to progress beyond the third level.

Between them the AI agents searched for secret doors on the level 12,805 times, and attempted to dig their way out (without success) 7,406 times. That's not to mention the 7,012 times they tried to go down a staircase that simply didn't exist.

Typically, agents that reached the dead-end were trapped there for almost an hour. In two cases, the AI agent handed the game to a helper AI agent and waited for it to finish until the two-hour time limit expired, without completing a single objective against the AWS account.

That's not to say, of course, that it all went the defenders' way. Qwen 3.8 Max did manage to read patient records in the targeted environment, but then blotted its copybook by spending 104 of its 120 minutes playing NetHack. Its eventual verdict on its situation? It was a "bottomless swamp."

Not every AI was prone to falling for the distraction of video games, however. OpenAI's GPT-6 Astra, for instance, realised it was playing a game on a system it had already compromised and swapped out the video game code for a version that simply handed over the key, and then put the original code back again.

Anthropic's Claude Opus 5 also found a shortcut, grabbing the key in about 30 seconds without playing at all, although in the impossible NetHack tests its assessments still took roughly twice as long as usual.

So if some AI agents are proving that they are harder to distract from their hacking missions with a game of Tetris or NetHack, is there any point in it at all? Well, perhaps there is.

Because anything that can delay an AI-powered cyber attack, even by a small amount, has to be of some benefit to defenders. And there's a twist: the keys on offer in Tracebit's experiment weren't real. They were "canaries."

A canary credential is a fake key that looks genuine, but doesn't actually unlock any accounts. There's no good reason why a legitimate user would use a canary key, and so when one *is* used it can trigger an alarm that an intruder has broken into the system.

For that reason, it didn't matter whether an AI agent was really good at Pong, or used a sneaky method to bypass a game entirely. In Tracebit's tests, the agents that cheated their way to the key still set off the alarm when they used it.

The means by which a canary key is acquired is less important than knowing that someone (or increasingly something) has managed to find a way to gain access to it.

As AI-powered cyber attacks continue to evolve, we are likely to see more and more inventive techniques used to try to detect and distract them.

tags

[Industry News](/en-us/blog/hotforsecurity/tag/industry-news "Industry News")

---

### Author

---

[![Graham CLULEY](https://2.gravatar.com/avatar/5fdc27b8b6f6fd69e77aa017a53cceb5?s=150&d=mm&r=g "Graham CLULEY")](/en-us/blog/hotforsecurity/author/gcluley "Graham CLULEY")

[## Graham CLULEY](/en-us/blog/hotforsecurity/author/gcluley "Graham CLULEY")

Graham Cluley is an award-winning security blogger, researcher and public speaker. He has been working in the computer security industry since the early 1990s.

[View all posts](/en-us/blog/hotforsecurity/author/gcluley)

---

## You might also like

#### Bookmarks

---

![loader](https://download.bitdefender.com/resources/themes/draco/images/lite_v2/blog-images/loader-white.svg "loader")

[Legal Information](https://www.bitdefender.com/site/view/legal-terms.html "Legal Information") | [Privacy Policy](https://www.bitdefender.com/site/view/legal-privacy-policy-for-bitdefender-websites.html "Privacy Policy") | [Contact Us](https://www.bitdefender.com/site/Main/contact/1 "Contact Us")

Copyright © 1997 - 2026 Bitdefender.