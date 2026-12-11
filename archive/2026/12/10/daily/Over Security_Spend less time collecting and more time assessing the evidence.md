---
title: Spend less time collecting and more time assessing the evidence
url: https://www.intel471.com/blog/spend-less-time-collecting-and-more-time-assessing-the-evidence
source: Over Security
date: 2026-12-10
fetch_date: 2026-12-11T17:20:58.177030
---

# Spend less time collecting and more time assessing the evidence

[![Intel 471](https://cdn.sanity.io/images/fo9xc2x1/production/93fea1393c1c41cc700e939325848b7117804e8f-678x209.png?h=76&fm=webp&fit=max&auto=format)](/)PlatformUse Cases[Why Intel 471](/why-intel-471)ResourcesCompany

Search[Send a request](/company/contact)

# Spend less time collecting and more time assessing the evidence

Dec 10, 2026

![](https://cdn.sanity.io/images/fo9xc2x1/production/8e17f8259ee64d48b497a899616a4a8af4952a7e-1440x730.png?w=1920&h=800&fm=jpg&q=95&fit=crop&crop=center&auto=format)

#### How Agent471 Plan Mode helps you move from intelligence questions to evidence-backed answers.

No two organizations share the same priority intelligence requirements (PIRs). Each set is shaped by the stakeholders who depend on it, from the SOC to the board, translating into many questions that need answers. What are the main cyber threats to our sector? Which actors are targeting it? Which adversary activities targeting critical providers could expose data, provide access to our environment or interrupt services?

Each of those questions is a collection problem before it can be analyzed. Analysts have to pick the right sources, weigh them against their own environment, chase leads across separate tools and separate claims from corroborated evidence. That can take hours before anyone can judge what the evidence means.

[Agent471](https://www.intel471.com/platform/agent471), the native AI agent in the Verity471 cyber intelligence platform, makes it easy for analysts to query large intelligence data sets and get answers without learning special search syntax. Analysts can use Chat Mode for focused, single-dimension questions or Plan Mode for broader, multidimensional ones.

Unlike a general-purpose LLM, Agent471 works from Intel 471's closed-source underground collection, your own Exposure findings and Hunt package data, not the public web. All findings link back to the original report, post or alert, and every judgment on human-sourced intelligence carries an Admiralty grade, so analysts can weigh the evidence.

In this blog post, we explore Agent471 Plan Mode, which builds a collection plan the way an analyst would while leaving the analyst in control of scoping the collection and evaluating results. Plan Mode asks scoping questions first, then drafts a collection plan that breaks the request into tasks across the Intelligence, Exposure and Hunt modes you subscribe to. General-purpose AI tools can plan research too with access to intelligence data. Plan Mode provides a guided workflow built for complex threat intelligence research, which sets a "done when" test for every task and shows the analyst the plan before any collection starts. Once the analyst approves the plan, subagents work through research tasks in parallel and return a consolidated, sourced assessment across the research tasks, plus a list of intelligence gaps — the parts of the question the available data couldn't answer.

The natural place to start with a broad question and then turn those into tactical collection requirements. For a financial services organization, that’s, “What are the main cyber threats to the financial services sector?” When asked, Verity471 identified seven main threats from the past six months (the three in bold are explored in this blog):

* **Phishing, vishing and account takeover, including real-time MFA interception**
* **Ransomware, data theft and extortion**
* Third-party, software-supply-chain and application compromise
* Banking trojans and malicious mobile applications
* Payment-card theft and attacks on merchant infrastructure
* DDoS and politically motivated disruption
* **State-linked intrusions into identities, cloud services and network devices**

Below, we show how Agent471 Plan Mode drilled down on each of the threats above. The first profiles a threat group known for using phishing and MFA interception. The second asks which ransomware groups claimed breaches at three suppliers. The third looks for underground interest in a critical vulnerability already exploited by a state-linked campaign.

### **1. Threat actor TTP analysis and profiling**

**The job:** Threat group BlackFile uses phishing techniques and is going after financial services firms and law firms. For the Friday executive brief, leadership wants to know what tools the group uses, how its attacks unfold and how they map to the company’s defenses. The analyst didn’t know **BlackFile** had announced it had ceased operations before the scoped window of three months prior to December 3, 2026.

**Where Plan Mode helps:** You don't need to know up front which data sets to search or how to scope the request. Tell the agent the actor, persona or activity type you care about. It asks how far back to look and what to focus on, then splits the work into tasks. Typical tasks cover tooling, attack methods, targeting patterns and MITRE ATT&CK mapping, each tied back to the source report or underground post.

#### **Worked example: Profiling an emerging threat group**

BlackFile, a now-retired extortion brand, was known for social engineering against cloud identities, focused on financial services and law firms over roughly 90 days. After appearing in early February, on May 11, 2026, BlackFile announced on its DLS it would cease operations. Soon after, a data leak site (DLS) for the **Redact** ransomware group appeared and claimed that all operations under the BlackFile name had permanently ceased and the group would continue to operate under the Redact moniker. Plan Mode combined finished intelligence reports, forum threads and Telegram messages, then returned a profile of tooling organized the way an analyst would brief it, including finished intelligence reports our analysts produced on Blackfile infrastructure after the group announced its operations had ceased. In Agent471, analysts can open inline citations in a side-by-side view to research finished intelligence reports on Redact and handles related to that group as well as related Breach Alerts.

![](/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Ffo9xc2x1%2Fproduction%2F78a0a037b147bf1724de40f8796df079b15f153f-1127x891.png%3Fw%3D1127%26fm%3Dwebp%26q%3D90%26fit%3Dmax%26auto%3Dformat&w=3840&q=90)

Left: the intelligence collection plan for the BlackFile profile, with four requirements, their tasks, sources and task status. Right: the profile, with the answer to Task 4, the reconstructed attack sequence mapped to MITRE ATT&CK, highlighted.

* **A bottom line on TTP analysis first.** Impersonate IT support, capture logins through a fake sign-on page, take over accounts, steal cloud data and extort.
* **Tooling with limits attached.** Agent471 identifies the phishing kit and infrastructure fingerprint, with 113 prospective targets labeled not confirmed victims.
* **Capability kept apart from compromise.** Real-time MFA relay was assessed as a capability, not proof that any account was compromised.
* **Claims weighed against evidence.** Extortion claims against law firms are presented as claims, not confirmed breaches.
* **An attack sequence mapped to ATT&CK.** Each stage, from voice phishing to device registration, is mapped to ATT&CK and labeled a reconstructed playbook.

### **2. Collection plan development**

**The job**: "My watchers just flagged breach alerts for three of our suppliers. My board wants to know about the ransomware or data extortion groups that claimed these breaches. Provide an overview of the threat actor group's activity in the past three months, including TTPs and targeting by sector and geography."

**Where Plan Mode helps:** Answering that question means searching across Verity471 breach alerts and data leak site posts to confirm what an actor claimed, finished intelligence reporting for TTPs, and sector and geographic targeting data. Plan Mode works out that collection by first asking scoping questions, then drafting a collection plan that maps each part of the question to the right Verity471 data. You r...