---
title: An In Threat Hunting: How to Use AI Before AI Uses You
url: https://www.blackhillsinfosec.com/ai-in-threat-hunting/
source: Black Hills Information Security
date: 2026-12-16
fetch_date: 2026-12-17T07:57:39.534264
---

# An In Threat Hunting: How to Use AI Before AI Uses You

[Skip to main content](#main-content)

[![BHIS](/uploads/media/bhis-text-bhis-f909d4808e69428ba2547d42a650842f.png)![BHIS](/uploads/media/bhis-text-bhis-light-f0fc7d40d92b4eccb72ef18ffe68bef6.png)](/)

Services

[All Services](/services/ "All Services")

[Penetration Testing](/services/traditional-penetrating-testing/ "Penetration Testing")

[Continuous Penetration Testing](/services/antisoc/ "Continuous Penetration Testing")

[Web Application Testing](/services/web-appllication-testing/ "Web Application Testing")

[ActiveSOC](https://activesoc.blackhillsinfosec.com/ "ActiveSOC")

[Fusion PenTest](/fusion-penetration-testing/ "Fusion PenTest")

[AI Security Assessments](/services/ai-security-assessments/ "AI Security Assessments")

[Incident Response](/services/incident-response/ "Incident Response")

[Blue Team Services](/services/blue-team-services/ "Blue Team Services")

[Blockchain Security](/services/blockchain-security/ "Blockchain Security")

[High-Profile Risk Assessments](/services/high-profile-risk-assessments/ "High-Profile Risk Assessments")

[Complete Service Guide](/services/complete-service-guide/ "Complete Service Guide")

[Security Maturity Model](/security-maturity-model/ "Security Maturity Model")

[Governance, Risk and Compliance](/grc/ "Governance, Risk and Compliance")

[Contact Us](/contact-us/ "Contact Us")[BHIS Europe](/eu/ "BHIS Europe")

About Us

[BHIS Tribe of Companies](/bhis-tribe-of-companies/ "BHIS Tribe of Companies")

[Leadership Team](/about/leadership/ "Leadership Team")

[All Staff](/about/admin-staff/ "All Staff")

[Security Consultants](/about/security-consultants/ "Security Consultants")

[BHIS Privacy Policy](/bhis-online-privacy-policy/ "BHIS Privacy Policy")

Free Resources

[Blogs](/blog/ "Blogs")

[Webcasts](/webcasts/ "Webcasts")

[Free Cyber Security Tools](/free-cybersecurity-tools/ "Free Cyber Security Tools")

[Free Cybersecurity Webcasts](/free-cybersecurity-webcasts/ "Free Cybersecurity Webcasts")

[BHIS Podcasts](/bhis-podcasts/ "BHIS Podcasts")

[RITA](/rita/ "RITA")

Training

[BHIS & Antisyphon Training](/bhis-and-antisyphon-training/ "BHIS & Antisyphon Training")

[Wild West Hackin' Fest](/wild-west-hackin-fest/ "Wild West Hackin' Fest")

Community

[Connect](/community/ "Connect")

[Discord](https://discord.gg/BHIS "Discord")

[LinkedIn](https://www.linkedin.com/company/black-hills-information-security/ "LinkedIn")

[YouTube](https://www.youtube.com/c/BlackHillsInformationSecurity/videos "YouTube")

[Bluesky](https://bsky.app/profile/bhinfosecurity.bsky.social "Bluesky")

[Twitter/X](https://twitter.com/BHinfoSecurity "Twitter/X")

[Upcoming Events](/community/events/ "Upcoming Events")

Fun Stuff

[Backdoors and Breaches](/tools/backdoorsandbreaches/ "Backdoors and Breaches")

[Free Lab Fridays](/free-lab-fridays/ "Free Lab Fridays")

[Merch, Zines & More](/spearphish-general-store/ "Merch, Zines & More")

[PROMPT# Zine](/prompt-zine/ "PROMPT# Zine")

[REKCAH](/rekcah/ "REKCAH")

[Books](/tools/books/ "Books")

[Game of Life](/game-of-life/ "Game of Life")

1. [Home](/)
2. [Blog](/blog)
3. An In Threat Hunting: How to Use AI Before AI Uses You

[Threat Hunting](/blog?topic=Threat%20Hunting)[Prompt engineering](/blog?topic=Prompt%20engineering)[Agentic AI](/blog?topic=Agentic%20AI)[Cybersecurity AI](/blog?topic=Cybersecurity%20AI)[Defensive cybersecurity](/blog?topic=Defensive%20cybersecurity)[Offensive cybersecurity](/blog?topic=Offensive%20cybersecurity)

D

[Dr. Tomás A. Peña, D.Sc.](/blog?author=Dr.%20Tom%C3%A1s%20A.%20Pe%C3%B1a%2C%20D.Sc. "See all posts by Dr. Tomás A. Peña, D.Sc.")Guest Author

![](/uploads/media/an-in-threat-hunting-9c39613e620342dc829b767409f60add.png)

|  |
| --- |
| *This article was originally published in the InfoSec Survival Guide: Teal Book — Threat Hunting. Read it free online [HERE](https://www.blackhillsinfosec.com/prompt-zine/), or grab it on the [Spearphish General Store](https://spearphish-general-store.myshopify.com/collections/infosec-survival-guides) (free digital download or a $1.25 physical copy, your call).* |

*This article explores how artificial intelligence (AI) relates to the discipline and activity of threat hunting.*

Before we dive in, let's clarify a common point of confusion: What's the difference between machine learning and artificial intelligence? In short, machine learning is a system's ability to learn from data, while artificial intelligence refers to a system's ability to exhibit human-like intelligence. So, machine learning is really a subset of AI.

In recent years, this distinction has blurred as large language models (LLMs), such as ChatGPT, Grok, and CoPilot, have become synonymous with "AI" in everyday conversation as they are used more in our daily lives. For the purposes of this article, therefore, the term "AI" will refer broadly to machine learning, artificial intelligence, and LLMs—unless otherwise specified. Now that we're on the same page, let's address AI's usefulness in threat hunting in the areas of LLMs and generative AI, and through the lenses of defensive and offensive cybersecurity.

### Leveraging LLMs

As mentioned earlier, LLMs such as ChatGPT are becoming more frequently used in our daily lives, so it's important to understand their vast range of knowledge output, task assistance, and shortcomings. LLMs also provide useful information about threat hunting, from conceptual-level information about a specific topic, to breakdowns of which command-line arguments and flags to use during a network scan.

Once you become proficient at using prompts to find information, you can augment your manual work and automate time-consuming tasks. However, it's important to cross-check the LLM's output because AI can occasionally hallucinate—or provide an incorrect answer based on assessments made during its training period.

### Prompt Engineering

One powerful method for eliciting useful information is to include the concept of a *role* in your prompt. For example, the instruction *"As a cybersecurity manager, give me a list of actions you are required to complete during a cyber incident response,"* may return information more specific to your needs than the same instruction introduced with the phrasing *"As a forensics analyst ..."*.

### Creative Uses for Generative AI

Another breakthrough in recent years is the advancement and application of generative AI, or GenAI, as a branch of AI that generates creative content based on previous learning. This can happen across multiple media formats—text, images, and video. For cybersecurity purposes, GenAI can help generate variations of simulated cyber threats, which can be useful for testing heuristics-based threat hunting where we don't rely on a single signature to identify a threat. It's difficult to capture every potential use of GenAI—let's just say it's an active area of research where your ideas can have a huge impact. One recent development, Agentic AI, relies upon GenAI to execute actions autonomously. While it's easy to get excited about such assistance, caution is advised since agent frameworks often lack built-in security.

### Two Sides of the Cybersecurity Coin

You might be thinking we've cheated a bit by describing a defensive cybersecurity use case above when we're really here to discuss AI in threat hunting, but defensive uses and offensive uses are kind of opposite sides of the same coin. For example, simulating multiple variations of a threat can help improve defensive capabilities, but these simulations are likely to fall short of a real-world offensive capability. However, if the objective is to develop unique offensive cyber capabilities, a similar GenAI-based methodology can be used.

For defense to stay a step ahead of offensive AI capabilities, we must consider potential offensive GenAI uses and techniques, such as those identified in the MITRE ATT&CK® framework. But remember that while you may be tempted to accept AI results and use them immediately, ha...