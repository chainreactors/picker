---
title: A Four-Pillar Framework for Complex System Modernization
url: https://www.sei.cmu.edu/blog/a-four-pillar-framework-for-complex-system-modernization/?utm_source=blog&utm_medium=rss&utm_campaign=my_site_updates
source: SEI Blog
date: 2026-12-01
fetch_date: 2026-12-02T23:31:42.839003
---

# A Four-Pillar Framework for Complex System Modernization

[Skip to main content](#main-content)

icon-carat-right

menu

search

cmu-wordmark

[Carnegie Mellon University

cmu-wordmark](https://www.cmu.edu)

About

Research and Development

Publications and Media

Education

Careers

Search

Mobile Menu

[# SEI Blog](/blog/)

1. [Home](/)
2. [Publications and Media](/publications-media/)
3. [Blog](/blog/)
4. A Four-Pillar Framework for Complex System Modernization

[ ]

### Cite This Post

×

* [AMS](#amsTab)
* [APA](#apaTab)
* [Chicago](#chicagoTab)
* [IEEE](#ieeeTab)
* [BibTeX](#bibTextTab)

AMS Citation

Brown, N., and O'Hearn, B., 2026: A Four-Pillar Framework for Complex System Modernization. Software Engineering Institute blog, Accessed December 2, 2026, https://doi.org/10.58012/whhw-g723.

Copy

APA Citation

Brown, N., & O'Hearn, B. (2026, December 1). A Four-Pillar Framework for Complex System Modernization. Retrieved December 2, 2026, from https://doi.org/10.58012/whhw-g723.

Copy

Chicago Citation

Brown, Nanette, and Brigid O'Hearn. "A Four-Pillar Framework for Complex System Modernization." *Software Engineering Institute blog*. Carnegie Mellon's Software Engineering Institute, December 1, 2026. https://doi.org/10.58012/whhw-g723.

Copy

IEEE Citation

N. Brown, and B. O'Hearn, "A Four-Pillar Framework for Complex System Modernization," *Software Engineering Institute blog*. Carnegie Mellon's Software Engineering Institute, 1-Dec-2026 [Online]. Available: https://doi.org/10.58012/whhw-g723. [Accessed: 2-Dec-2026].

Copy

BibTeX Code

```
@misc{brown_2026,
author={Brown, Nanette and O'Hearn, Brigid},
title={A Four-Pillar Framework for Complex System Modernization},
month={Dec},
year={2026},
institution={Software Engineering Institute blog},
doi={10.58012/whhw-g723},
url={https://doi.org/10.58012/whhw-g723},
note={Accessed: 2026-Dec-2}
}
```

Copy

# A Four-Pillar Framework for Complex System Modernization

![Nanette Brown](/media/images/thumb_big_n-brown_blog_authors_.max-180x180.format-webp.webp)
![Headshot of Brigid O'Hearn.](/media/images/OHearn_Brigid_615_240530.max-180x180.format-webp.webp)

###### [Nanette Brown](/authors/nanette-brown) and [Brigid O'Hearn](/authors/brigid-ohearn)

###### December 1, 2026

##### PUBLISHED IN

[Acquisition Transformation](/blog/topics/acquisition-transformation/)

##### CITE

<https://doi.org/10.58012/whhw-g723>

Get Citation

##### SHARE

As modern operational requirements evolve, the gap between legacy capabilities and mission needs continues to widen. Aging legacy systems can also be costly to maintain and expose systems to increased vulnerability to hackers.

According to the U.S. Government Accountability Office (GAO), these legacy systems consume a vast majority of the $100 billion the federal government spends on technology each year. A [2025 GAO review of 69 federal agencies](https://www.gao.gov/products/gao-25-107795) revealed that legacy systems “most in need of modernization” exist in multiple federal agencies and that these systems support missions responsible for essential government operations, such as healthcare, critical infrastructure, and national security.

These systems vary widely in function and complexity, with the consequence that legacy modernization never follows a one-size-fits-all approach.

This blog post, adapted from a newly released SEI technical report, [*Strategies for System Modernization*](https://dodcio.defense.gov/Portals/0/Documents/Library/StrategiesSystemModernization_DM26-0982.pdf), highlights the diversity of challenges and presents a modernization lifecycle that addresses these challenges, including goals, constraints, strategies, and risks. We provide a four-part framework to select and sequence modernization strategies that fulfill program goals and minimize overall risk. We also provide guidance for implementing a modernization effort using concepts within our framework.

These principles are designed to have broad applicability, ranging from [Department of War (DoW) Command and Control (C2) systems](https://csrc.nist.gov/glossary/term/command_and_control) to [Defense Business Systems (DBSs)](https://www.waru.edu/acquipedia-article/defense-business-systems-dbs), enterprise applications, and embedded systems across various agencies.

## 1. Define Program Modernization Goals

A successful modernization effort requires the definition of three types of modernization goals: mission-based, engineering/operational, and organizational.

### Mission-based goals

Mission-based goals improve mission performance or expand mission scope and user bases. Examples include the following:

* **Improving mission performance.** This includes adding new mission-supporting capabilities, improving functionality and service quality, or improving operator effectiveness.
* **Expanding the scope of missions or users supported by the system.** This includes scaling the user base, adapting the system to support additional user communities and needs, adapting the system to new missions, or supporting the system’s integration into system-of-systems missions.

### Engineering/operational goals

Engineering/operational goals enhance the system's supportability and cyber resilience without impacting current operations. Examples include the following:

* **Enabling a faster change cycle** includes shortening delivery cycles or responding faster to policy changes, threat changes, or field-reported defects.
* **Improving maintainability** includes clarifying system structure, reducing [technical debt](https://www.sei.cmu.edu/projects/managing-technical-debt-with-data-driven-analysis/), improving testability, and streamlining developer onboarding.
* **Improving scalability and resource utilization** includes scaling strategies with system demand.
* **Improving system availability and resilience** includes reducing system failures, speeding up detection and recovery, strengthening cyber posture, and minimizing supply chain risk.
* **Upgrading technology** includes adopting a modern/supported technology base and adhering to widely accepted DoW standards.

### Organizational goals

Organizational goals focus on both strategic and tactical goals for programs that are often part of policy and transformation strategies within the DoW, a military department, a component, or agency. These goals may involve any number of considerations, including strategic competencies, vendor relationships, infrastructure and technology directions, and cost. Examples include the following:

* **Enterprise strategy goals** include eliminating the program’s dependency on legacy systems; improving the program’s focus on internal development; improving its focus on COTS usage; expanding its use of DoW [software factories](https://www.sei.cmu.edu/blog/the-modern-software-factory-and-independent-vv-for-machine-learning-two-key-recommendations-for-improving-software-in-defense-systems/) and delivery pipelines; improving its vendor strategy; avoiding vendor lock-in; consolidating the vendor population; shutting down on-premises hosting facilities; moving to a cloud platform; supporting system reuse and the development and deployment of joint systems; or enabling phased investment and delivery.
* **Sustainment/cost-reduction goals** include reducing licensing costs, the cost of infrastructure overhead, or long-term sustainment costs.

## 2. Factor In Program Constraints

Constraints dictate the selection, sequencing, and implementation of strategies.

Modernization efforts are shaped by three categories of constraints: mission-based, system implementation, and organizational. Each category includes specific factors that must be analyzed to ensure a successful transition.

### Mission-based constraints

Mission-based constraints are intrinsic to warfighter needs and must be addressed during every stage of modernization. Examples of mission-based constraints include the following:

* **Availability constraints** limit the system's tolerance for downtime, maintenance, or data freeze...