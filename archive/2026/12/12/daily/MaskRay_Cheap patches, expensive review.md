---
title: Cheap patches, expensive review
url: https://maskray.me/blog/cheap-patches-expensive-review
source: MaskRay
date: 2026-12-12
fetch_date: 2026-12-13T15:10:27.782192
---

# Cheap patches, expensive review

[Skip to content](#main-content)

[MaskRay](https://maskray.me/blog/)

* [Archives](https://maskray.me/blog/archives)
* [tags](https://maskray.me/blog/tags)
* [Feeds](https://maskray.me/feeds/)
* [TIL](https://maskray.me/til/)
* [Presentations](https://maskray.me/presentations/)

# Cheap patches, expensive review

[MaskRay](https://maskray.me/blog "MaskRay")
* 12th Dec 2026
* â¢6 min read
* â¢Tags:
* [llvm](https://maskray.me/blog/tags/llvm/),
* [github](https://maskray.me/blog/tags/github/)

### Table of Contents

* [When effort stops being a signal](#when-effort-stops-being-a-signal)
* ["Mentor, don't rewrite"](#mentor-don-t-rewrite)
* [Credit and accountability](#credit-and-accountability)
* [Closing without a list](#closing-without-a-list)
* [What gets a review](#what-gets-a-review)

Agents made patches cheap; review is as expensive as ever.
In lld/ELF, one component I maintain within llvm-project, between the LLVM 22 and 23 branch points, 147 pull requests carried the `lld:ELF` label (excluding mine and the backport bot's), up from 99 in the previous cycle; 82 people opened one, up from 49, and 49 of them had not sent an lld/ELF patch before.
Many of the new contributors are unfamiliar with lld and use coding agents, and a large fraction of these patches were of poor quality.
Review norms were built on the effort a patch used to take, and they now misfire: the cost shifts from the contributor to the maintainer, and under squash merges the credit shifts the other way.

This post organizes thoughts from many of my earlier Mastodon posts and LLVM Discourse comments.

## When effort stops being a signal

I use coding agents regularly; the problem is not the tools.
The effort it took to write a patch used to be a commitment signal: even a rough patch meant someone had read the surrounding code.
Reviewing generated code that its author only half understands removes the fun part and keeps the exhausting part.

Some marks are unmistakable: "Initial plan", multiple headings, agent trailers, a `copilot/...` branch, and a first CI run that fails on a missing `#include` because the patch was never compiled locally.
Most are subtler, and the patches fall into a few kinds:

* **Wrong root cause or wrong layer.** The agent finds the place where the symptom can be suppressed and adds a special case there, while the actual bug lives elsewhere: a generic invariant deleted to work around one target's parser bug, linker code for what a linker script or a driver option already handles. Explaining why the fix belongs somewhere else takes longer than writing the right fix.
* **A new test file instead of an extended one.** The agent writes a fresh test with its own setup where a few lines in an existing test would cover the case. The suite grows, coverage of one feature scatters across files, and the new test often passes with or without the fix.
* **Complexity without a practical need.** Support for a target nobody links for, a rule for inputs no toolchain emits, an optimization with no measurable end-to-end gain. Generating the code was cheap; maintaining it isn't.
* **Ahead of the design or ABI.** The hard part is the design discussion, and that part can't be delegated.
* **Real issue, fine fix, but a verbose description.** The commit message is four times longer than it needs to be, and the comments restate the code beneath them.

The contributor's own words were the cheapest remaining signal.
LLVM's [AI Tool Use Policy](https://llvm.org/docs/AIToolPolicy.html) requires PR descriptions to be human-written, so that the contributor can "explain it, and the motivation behind it, in their own words".
When the prose is generated too, reviewers can no longer separate genuine work from unreviewed output at a glance.

For a component maintained as volunteer work, maintainer time is the bottleneck, and the policy calls such patches extractive contributions for a reason.

## "Mentor, don't rewrite"

Unless you are the BDFL, the social norm is still "mentor, don't rewrite their patch", and it hasn't adapted.
It assumed a newcomer had already shown some ability: ten years ago, finding a niche project, building it, and locating the code to change all took effort.
Reviewing a rough hand-written patch was an investment in a future contributor; some stayed, and the new regulars reviewed the next newcomers' patches.
This is probably why welcoming new contributors snowballed for so many projects.

People are lazy, me included, and a powerful tool tempts us to put in less effort.
When someone submits model output they haven't read, the feedback goes into the next prompt; the contributor doesn't learn and doesn't become the regular who would have paid the investment back.
Instead of mentoring, maintainers spend their time making sure a plausible patch doesn't quietly break the design.

For many patches, the effort required for review exceeds what it would take me to make the contribution myself.
In some other established communities, it's much more common for an experienced contributor to take over a patch.
Within llvm-project I feel pressure not to do so; some people still judge a maintainer who closes and redoes a PR by pre-LLM norms.

## Credit and accountability

A pattern I've hit reviewing llvm-project PRs:

* A new contributor opens a PR that looks almost entirely LLM-generated, with little sign of human effort.
* It doesn't meet the bar, so I write a commit on top that fixes it, often a substantial rewrite.
* Instead of cherry-picking (which keeps authorship), they copy my diff into a new commit under their own name.
* Another committer squash-merges it. No `Co-authored-by`. My work is now theirs in the history, usually with a verbose PR description.

The reviewer does the engineering, the submitter gets the credit.
You can't always tell who's getting the credit: it only shows at merge time.

Salvaging a low-effort PR misaligns both credit and accountability: the reviewer does the real engineering work, yet a squash commit's Author field names only the submitter, and the reviewer survives at most as a `Co-authored-by` trailer, which is lost if the submitter copies the diff or the merger drops the trailer.
It also creates a perverse incentive: contributors can toss out rough drafts and effectively outsource the hard fixes to maintainers.

Closing the PR (and reimplementing it if the change is worth having) is better than iterating on it or pushing fixup commits to salvage it.
When I reimplement, the commit message credits the original PR or its author if their code or idea survives.

## Closing without a list

Closing sloppy PRs is already normal.
In [An Empirical Study of Maintainer-Identified AI Slop Pull Requests in Free and Open Source Software Projects](https://arxiv.org/html/2611.15159v1), "97.8% are closed, typically in less than a day (median)".

Maintainers need the authority to close such a PR without enumerating its problems.

* Listing them is exactly the unpaid work we are trying to avoid, and it invites another generated revision.
* The burden of showing the patch is not sloppy is on the contributor, and it is an easy one to meet for anyone who did the work: explain the change in your own words.

A close will sometimes hit someone who did the work.
That mistake is cheap to undo: a closed PR can be reopened.
Leaving a sloppy PR open is the expensive mistake, and its cost falls on the few people who maintain the code.

Say no rather than ignore the PR, and give the reason in one line: "taking this over", "needs an RFC first".
The one line costs nothing; the list is what costs.
A PR left open may be approved and merged by another reviewer who knows the code less well.

Review capacity is finite, and in many subsystems PR volume already outpaces it; a fast close costs less than a slow review.

## What gets a review

A PR gets my full review when:

* It looks like past patches in the area. Read a few and match their size, structure, and how they test; usually that ...