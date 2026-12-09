---
title: A patching playbook built from 500+ merged fixes
url: https://blog.trailofbits.com/2026/12/08/a-patching-playbook-built-from-500-merged-fixes/
source: The Trail of Bits Blog
date: 2026-12-08
fetch_date: 2026-12-09T13:49:56.716712
---

# A patching playbook built from 500+ merged fixes

[The Trail of Bits Blog

Blog](/ "The Trail of Bits Blog")

[![Trail of Bits Logo](/img/tob.png)](https://trailofbits.com "Trail of Bits")

# A patching playbook built from 500+ merged fixes

[Trail of Bits](/authors/trail-of-bits/)

December 08, 2026

[patch-the-planet](/categories/patch-the-planet/), [open-source](/categories/open-source/), [ai](/categories/ai/)

Page content

* [The playbook for shipping fixes faster](#the-playbook-for-shipping-fixes-faster)
* [Turn your findings into fixes](#turn-your-findings-into-fixes)

Agents can rapidly exploit unpatched vulnerabilities to compromise the systems you depend on. Today we’re sharing a patching playbook that helps you build, test, and review fixes more quickly, leading to faster merges that narrow the window for exploitation. We created the playbook using lessons we’ve learned from our work on Patch the Planet, which has produced over [500 merged fixes](https://trailofbits.com/patch-the-planet/dashboard/) for critical open-source software like PHP, Node.js, SQLite, and OpenSSL. At its core are plugins that streamline the essential workflows involved in patching: reproducing bugs, proving repairs, checking for regressions, and packaging evidence for reviewers.

Before you start, do the following:

1. [**Apply for Daybreak access**](https://openai.com/daybreak/)**.** Choose one confirmed or suspected bug from your backlog to use with this workflow as a starting point.
2. **Install the skills.** Add [`patching-bugs`](https://github.com/trailofbits/skills/tree/main/plugins/patching-bugs), [`regression-hunt`](https://github.com/trailofbits/skills/tree/main/plugins/regression-hunt), and [`review-walkthrough`](https://github.com/trailofbits/skills/tree/main/plugins/review-walkthrough) from the [Trail of Bits skills marketplace](https://github.com/trailofbits/skills) as well as [`$threat-model`](https://github.com/openai/plugins/blob/main/plugins/codex-security/skills/threat-model/SKILL.md) from OpenAI.
3. **Prepare the repository.** Start from a clean checkout with a working build. Put build, test, and contribution instructions in [`AGENTS.md`](https://learn.chatgpt.com/docs/agent-configuration/agents-md). Put project-specific reproduction requirements, information on how to verify fixes, and behavior that patches must preserve in `PATCHING_GUIDELINES.md`. For an example of what to write, see [the patching skill we wrote for GPAC](https://github.com/gpac/gpac/pull/3953/files), which documents how to reproduce and test fixes within GPAC’s own architecture, following its coding conventions and maintainers’ evidence requirements.

## The playbook for shipping fixes faster

We created this playbook by analyzing our engineers’ experiences with maintainers who reviewed their patches. It’s the result of about 33,500 upstream commits we checked for breakage, thousands of our engineers’ Codex sessions, and the threat models, guides, and skills that maintainers improved or adopted from our work.

**1. Give your agent a threat model**

With a threat model, agents can check a bug report’s assumptions about how the software is used and what an attacker can control. It allows agents to rank findings accurately by risk, so an engineer can close weak findings and prioritize the most urgent patches.

For liboqs, Scott Arciszewski built [a threat model](https://github.com/open-quantum-safe/liboqs/blob/main/.github/THREAT_MODEL.md) and used it to remove seven of 22 candidate findings and downgrade five more. It maps the library’s security goals, attacker-controlled inputs, and trust boundaries to concrete vulnerability classes, and then sets scope and evidence requirements: supported platforms and APIs, a reproducible path to impact, and checks that distinguish security findings from known limitations or caller misuse. The maintainers found it useful enough to adapt it for [oqs-provider](https://github.com/open-quantum-safe/oqs-provider/pull/824).

For validator.js, Sam Moelius recommended closing 25 of 32 advisory proposals because they had no security effect, and [the project’s threat model](https://github.com/validatorjs/validator.js/blob/master/THREAT_MODEL.md) now treats a wrong validation result as a security bug only when it has a security effect.

See [GPAC’s](https://github.com/gpac/gpac/blob/master/THREAT_MODEL.md) and [Envoy’s](https://github.com/envoyproxy/envoy/blob/main/.agents/threat_model/THREAT_MODEL.md) threat models for more examples, as well as our [threat model guide](https://blog.trailofbits.com/2025/02/28/threat-modeling-the-trail-of-bits-way/).

**Here’s how to write and use threat models for patching:**

1. **Draft the threat model (if you don’t have one).** Run [`$threat-model`](https://github.com/openai/plugins/blob/main/plugins/codex-security/skills/threat-model/SKILL.md) in Codex from the repository root.
2. **Review its assumptions.** Confirm the supported deployments, attacker-controlled inputs, trust boundaries, evidence requirements, severity rules, and exclusions with a maintainer or codebase owner.
3. **Commit and use it.** Save the reviewed model as `THREAT_MODEL.md` at the repository root. Triage findings against it and update it when the project’s entry points, trust boundaries, or supported deployments change.

Make sure to update your threat model as your project evolves. As part of Patch the Planet, we reviewed Keycloak, an open-source identity and access management platform, and worked with its maintainers to validate our findings. Since that review, the maintainers have written a threat model for each new feature. One Keycloak maintainer, Bruno Oliveira da Silva, reported that this approach helped his team catch security weaknesses in experimental features before they became officially supported.

**2. Reproduce your bugs and verify your fixes**

Use agents to reproduce the bug before writing a patch, and to verify that the patch actually fixes the issue and doesn’t break anything. Your agents will need information about what your project accepts as evidence that the bug exists and that the patch fixes it.

Our [`patching-bugs`](https://github.com/trailofbits/skills/tree/main/plugins/patching-bugs) plugin applies the same standard: to ensure that agents do not check their own work, it uses separate agents to reproduce the bug, confirm it, write the fix, and verify the repair against the baseline, patched, and reverted code.

**Here’s how to use `patching-bugs`:**

1. **Give `patching-bugs` a falsifiable report.** Supply the report, expected security property, and any project-specific reproduction requirements. (One example: “Uploads must remain inside the upload directory.”)
2. **Reproduce before patching.** The workflow runs the proof of concept on unmodified code and asks a separate agent to confirm the result. If the bug does not reproduce, it stops without writing a patch.
3. **Require proof of the repair.** Accept the patch only when the test fails on the baseline, passes on the patched tree, and fails again after the patch is reverted.

Eric Kilmer wrote [the GPAC patching skill](https://github.com/gpac/gpac/pull/3953) because its maintainers found that earlier AI output fell below their expectations. The skill captures GPAC-specific knowledge about reproducing bugs against the current code, tracing fixes through its architecture, and following its coding and test conventions. It also encodes the project’s reporting requirements and maintainer feedback on what evidence makes a patch ready for review. One maintainer reported that most of their incoming contributions now follow it.

Similarly, Clinton Thomas [added a rule to Scapy’s security policy](https://github.com/secdev/scapy/pull/5121) that every reported bug must reproduce on unmodified source, alongside the same packet exchange with the malicious trigger removed.

**3. Check every fix for regressions**

A fix can pass its test and still break something else. When we analyzed more than 130 Trail of Bits patches merg...