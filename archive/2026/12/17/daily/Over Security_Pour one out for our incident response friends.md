---
title: Pour one out for our incident response friends
url: https://blog.talosintelligence.com/pour-one-out-for-our-incident-response-friends/
source: Over Security
date: 2026-12-17
fetch_date: 2026-12-18T07:28:27.129071
---

# Pour one out for our incident response friends

[Blog](/)

[ ]

* [Intelligence Center](https://talosintelligence.com/reputation)

  [ ]

  + [# Intelligence Center](https://talosintelligence.com/reputation)
  + BACK
  + [Intelligence Search](https://talosintelligence.com/reputation_center)
  + [Email & Spam Trends](https://talosintelligence.com/reputation_center/email_rep)
* [Vulnerability Research](https://talosintelligence.com/vulnerability_info)

  [ ]

  + [# Vulnerability Research](https://talosintelligence.com/vulnerability_info)
  + BACK
  + [Vulnerability Reports](https://talosintelligence.com/vulnerability_reports)
  + [Microsoft Advisories](https://talosintelligence.com/ms_advisories)
* [Incident Response](https://talosintelligence.com/incident_response)

  [ ]

  + [# Incident Response](/incident_response)
  + BACK
  + [Reactive Services](https://talosintelligence.com/incident_response/services#reactive-services)
  + [Proactive Services](https://talosintelligence.com/incident_response/services#proactive-services)
  + [Emergency Support](https://talosintelligence.com/incident_response/contact)
* [Blog](https://blog.talosintelligence.com)
* [Support](https://support.talosintelligence.com)

More

* Security Resources

  [ ]

  # Security Resources

  + BACK

  Security Resources
  + [Open Source Security Tools](https://talosintelligence.com/software)
  + [Intelligence Categories Reference](https://talosintelligence.com/categories)
  + [Secure Endpoint Naming Reference](https://talosintelligence.com/secure-endpoint-naming)
* Media

  [ ]

  # Media

  + BACK

  Media
  + [Talos Intelligence Blog](https://blog.talosintelligence.com)
  + [Threat Source Newsletter](https://blog.talosintelligence.com/category/threat-source-newsletter/)
  + [Beers with Talos Podcast](https://talosintelligence.com/podcasts/shows/beers_with_talos)
  + [Talos Takes Podcast](https://talosintelligence.com/podcasts/shows/talos_takes)
  + [Talos Videos](https://www.youtube.com/channel/UCPZ1DtzQkStYBSG3GTNoyfg/featured)
* Company

  [ ]

  # Company

  + BACK

  Company
  + [About Talos](https://talosintelligence.com/about)
  + [Careers](https://talosintelligence.com/careers)

# Pour one out for our incident response friends

By
[Joe Marshall](https://blog.talosintelligence.com/author/joe-marshall/)

Thursday, December 17, 2026 14:00

[Threat Source newsletter](https://blog.talosintelligence.com/category/threat-source-newsletter/)

Whooooweeeee! What a heck of a past 60 days. [NemesIIS](https://blog.talosintelligence.com/cve-2026-142748-nemesiis-exploitation/), am I right? Or was it [PHP2Shell](https://blog.talosintelligence.com/two-critical-rces-in-php-core/)? [Terminal2Shell](https://terminal2shell.com/)? [IIS2Bleed](https://iis2bleed.com/)? I can’t keep them straight anymore, even the joke websites, and odds are most you can’t either. This is our new normal. The Known Exploited Vulnerability (KEV) database, published by CISA, tracks CVEs that have been weaponized and are doing damage. As of writing this, CISA's KEV catalog has reached 1,826 entries, and 342 of them were added in 2026. That's up roughly 40% (!!!) from 2025's 245 and it’s the biggest year since the catalog's 2022 launch backfill. *And* the year isn’t even over yet. My bet is we hit 360.

The tempo and severity of our new world has forced me to conclude that there are two classes of consumers as it comes to patching and change management in IT: The Quick and the Dead. The game has changed, and businesses that don’t want to see themselves on a ransomware cartel site are going to be forced to adapt or see agentic offensive framework (AOF)-assisted spray-and-pray attacks ruin them.

Business-critical systems that can’t go offline without cogent recovery and failover are real issues, and no one wants to eat the risk if a patch fails or causes instability. *I get it.* Consider the alternative: Your 30 day critical patching window is now short by about 29 days, 23 hours. In many ways this was *always* the case. We knew that patches are reversed, and the vulnerability is discovered and weaponized super fast. What’s changed is the speed and scale, and that’s all thanks to AI and the advent and adoption of AOFs. The amount of damage you can do at scale and in parallel is the new frontier for adversaries. Sucks, doesn’t it?

If you want to hold your finger up in the air and test the winds of change, go look at the current market for retainers in incident response. They are booked up in a way never seen before across every shop and vendor. [Many are not accepting new customers](https://www.cnbc.com/2026/11/30/overwhelmed-cyber-firms-turn-away-hack-victims-as-ai-powered-attacks-surge.html)! The absolute volume here is stupendous and unprecedented, and I hate to say it, but this is our new normal.

Speaking of new normal — let’s take a moment to give a shout out to our DFIR responders out there. Look after your mental health and look after each other. This is peak burnout territory, so make sure you’re working with your teams and leadership to rotate your work exposure and dosage. The superlative human [Matt Linton](https://www.linkedin.com/in/mattlinton/), who runs DFIR for Mandiant/Google, [published an outstanding survey](https://mattlinton.com/blog/dfir-burnout-survey/) measuring burnout. Matt is a volunteer firefighter, incident responder, and a very experienced IR professional. He understands trauma, burnout, and the high cost of this work to people. Read the blog post. We, as an industry, are running *really hot* for burnout, and he has the data to prove it.

When this crisis is over, and it eventually must be, there will others hurt by this. Not just the victims, but the helpers. We must look after each other. It’s the only way we all make it.

This is our last newsletter of 2026, so we’ll see you in the new year, friends!

## The one big thing

Talos' latest [podcast episode](https://www.buzzsprout.com/2018149/episodes/20272191) highlights the rapid escalation of agentic offensive frameworks (AOFs) like ARTEX and CyberStrikeAI. In recent Talos Incident Response engagements, guests Yuri Kramarz and Craig Jackson have seen these tools operate around the clock to scan networks, identify vulnerabilities, and harvest credentials at unprecedented speeds. By automating the discovery of basic security gaps, these frameworks allow threat actors to establish footholds and move laterally before human defenders even realize what hit them.

### Why do I care?

These tools actively hunt for systems lacking endpoint detection and response (EDR) coverage, deliberately establishing footholds in your network's blind spots to evade detection. Furthermore, they completely upend traditional behavioral detection methodologies. Unlike human adversaries who rely on predictable habits and playbooks, AOFs exhibit erratic and illogical behaviors, like executing the same command a dozen times in a single second.

### So now what?

Defenders need to get back to basics and make attackers waste their compute tokens on robust cyber hygiene. Start by drastically reducing your attack surface by auditing exposed IP spaces, shutting down forgotten legacy applications, and locking down credential management, including SSH keys. Ensure your EDR deployment is as close to 100 percent as possible and harden those connectors so AI tools cannot easily disable them. Finally, update your tabletop exercises to account for the human toll of fighting a 24/7 automated adversary and start integrating AI into your own defensive workflows.

Listen to the [Talos Takes episode](https://www.buzzsprout.com/2018149/episodes/20272191) for more intel from the defenders who are facing AOF incidents every day.

## Top security headlines of the week

**Multiple ransomware groups hit Microsoft NemesIIS vulnerability**
Microsoft shared threat intelligence about active exploitation of the vulnerability Friday. Ransomware groups quickly entered the fray and are targeting vulnerable servers at scale. ([Cybersecurity Div...