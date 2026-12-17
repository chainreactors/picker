---
title: The Second Incident: why reporting a ransomware attack is harder than it should be
url: https://www.securityartwork.es/2026/12/16/the-second-incident-why-reporting-a-ransomware-attack-is-harder-than-it-should-be/
source: Security Art Work
date: 2026-12-16
fetch_date: 2026-12-17T07:59:28.804615
---

# The Second Incident: why reporting a ransomware attack is harder than it should be

[Security Art Work](https://www.securityartwork.es/en/)

Blog de Seguridad de la Información de S2 Grupo

#### Un blog de

[![](https://www.securityartwork.es/wp-content/uploads/2019/01/S2grupo-300x164.png "S2 Grupo")](https://www.s2grupo.es)

# The Second Incident: why reporting a ransomware attack is harder than it should be

16 de December de 2026 Por [Lucía Abril](https://www.securityartwork.es/en/author/lucia-abrilv/) [Leave a Comment](https://www.securityartwork.es/2026/12/16/the-second-incident-why-reporting-a-ransomware-attack-is-harder-than-it-should-be/#respond)

*Teaser*: Containment is only half of the story. Within hours of a ransomware detection, the same incident must be described to several authorities, under several frameworks, in several vocabularies. Law is not the problem. Information is, indeed.

**07.55.** The EDR fires on a cluster of virtual machines in a cloud environment: files are being renamed and encrypted, shadow copies deleted. By **08.30** the SOC has the ransomware family, the initial access vector, a handful of affected hosts and a growing list of indicators. By **09.40**, management confirms this is a real incident. At that moment, a second incident begins.

Imagine the victim is a cloud service provider established in Belgium, with customers in the Netherlands. Under NIS2, it must assess whether the incident is relevant. If it is, it must send an early warning within 24 hours of becoming aware of it, a fuller notification within 72 hours and a final report within a month. Customers in another Member State may raise further obligations. If personal data were involved, the GDPR starts its own 72-hour clock. Each of these routes has its own criteria, its own recipients, its own forms and, above all, its own words.

What makes this frustrating is that, underneath the different wording, the questions are mostly the same: what happened, what was affected, how serious it was and how long it lasted. Yet people who are trying to contain the attack and end up describing the same incident three or four times, in three or four vocabularies, under time pressure. The answers drift apart, figures change from one report to the next and a few months later nobody can say with certainty which number led to conclusion.

Part of the problem lies in the way reporting questions are built. Consider a question that looks perfectly innocent on a notification form: “was the service unavailable for more than hour for more than 5% of users?” In a single tick box, it combines four different things: a fact (15 of 250 relevant users were affected), a rule (more than one hour and more than 5% users affected), a calculation (15 out of 250 is 6%), and a decision (yes, the incident is significant). When all of this is fused into one answer, the fact itself is never recorded, only the conclusion. If three jurisdictions applied three different thresholds, the same person would have to answer three versions of the same question, and each answer would be a judgement made in the middle of a crisis. Also, if the number of affected users were corrected later, every one of those answers would have to be revisited by hand.

Pulling these elements apart changes the nature of the problem. Facts can be recorded once, as they become known. Rules can be kept as configuration, prepared calmly long before any incident takes place. Rules can be kept as configuration, prepared calmly long before any incident takes place. The decision then becomes the result of evaluating the rules against the facts, and the obligation, meaning who must be notified, by when and with what content, follows from that decision. A threshold is not a fact, a fact is not a decision, and a decision is not an obligation. Keeping them separate is what allows the same fact to be evaluated against every applicable rule and allows every assessment to be recalculated automatically when a figure changes, with a clear trace of which rule was applied to which value.

This is also where **the security team has more to offer than it usually realises. Much of what regulators ask for already exists in the security stack**, only in other vocabularies: the ransomware family in the EDR or a MISP object, the initial access as an ATT&CK technique such as T1078 or T1566, exfiltration (TA0010) that turns an availability incident into a possible personal data breach, indicators as STIX or MISP attributes, and the exploited CVE as the root cause that final reports require. The gap is not the information but the translation. Normalised once into a shared of concepts, with the original identifier kept for traceability, these findings can feed every report without anyone retyping them at three in the morning.

A further lesson is that information should be organised by what it is and not by the moment in which it is asked. The number of affected users is usually requested at intake, reused in the significance assessment and copied into the final report, often with slightly different definitions each time. A more robust approach keeps what can be prepared in advance, such as rules, thresholds, deadlines, authorities and the organization’s own profile, apart from what only becomes known during the incident: what happened and what it caused. Decisions and obligations then follow from both. When a new regulation such as the Cyber Resilience Act arrives, it becomes a new configuration rather than yet another form built from scratch.

Incident reporting will not become simpler because there are fewer regulations; if anything, there will be more. It can become simpler if organizations, authorities and tool vendors agree on the information those regulations depend on. Treating reporting as what really is, a second incident that competes for the same people as containment, is the first step. Separating facts from rules, distinguishing detection from awareness, and reusing what the SOC already produces are the next ones. Each fact should be captured once and reported everywhere it is needed.

[Facebook](https://www.facebook.com/sharer/sharer.php?u=https%3A%2F%2Fwww.securityartwork.es%2F2026%2F12%2F16%2Fthe-second-incident-why-reporting-a-ransomware-attack-is-harder-than-it-should-be%2F "Facebook")[X (Twitter)](https://twitter.com/intent/tweet?text=The%20Second%20Incident%3A%20why%20reporting%20a%20ransomware%20attack%20is%20harder%20than%20it%20should%20be&url=https%3A%2F%2Fwww.securityartwork.es%2F2026%2F12%2F16%2Fthe-second-incident-why-reporting-a-ransomware-attack-is-harder-than-it-should-be%2F "X (Twitter)")[LinkedIn](https://www.linkedin.com/shareArticle?mini=true&url=https%3A%2F%2Fwww.securityartwork.es%2F2026%2F12%2F16%2Fthe-second-incident-why-reporting-a-ransomware-attack-is-harder-than-it-should-be%2F&title=The%20Second%20Incident%3A%20why%20reporting%20a%20ransomware%20attack%20is%20harder%20than%20it%20should%20be "LinkedIn")

### Leave a Reply

Your email address will not be published. Required fields are marked \*

Comment \*

Name \*

Email \*

Website

[ ]  He leído y acepto la [política de privacidad](/politica-de-privacidad/). \*

Δ

* [![](data:image/svg+xml...)Español](https://www.securityartwork.es/)

#### Pages

* [About](https://www.securityartwork.es/about-2/)
* [Authors](https://www.securityartwork.es/authors/)
* [Cookies Policy](https://www.securityartwork.es/cookies-policy/)
* [Guest posts](https://www.securityartwork.es/guest-posts/)
* [Legal Notice](https://www.securityartwork.es/legal-notice/)
* [Privacy Policy](https://www.securityartwork.es/privacy-policy/)

#### Search

#### Authors

* [Antonio Villalón](https://www.securityartwork.es/en/author/avillalon/) (230)
* [Manuel Benet](https://www.securityartwork.es/en/author/mbenet/) (226)
* [Antonio Sanz](https://www.securityartwork.es/en/author/asanz/) (108)
* [Colaboradores](https://www.securityartwork.es/en/author/colaboradores/) (88)
* [Maite Moreno](https://www.securityartwork.es/en/author/mmoreno/) (73)
* [Roberto Amado](https://www.security...