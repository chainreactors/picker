---
title: Directly Responsible Agents
url: https://danielmiessler.com/blog/directly-responsible-agents?utm_source=rss&utm_medium=feed&utm_campaign=website
source: Daniel Miessler
date: 2026-12-26
fetch_date: 2026-12-27T07:57:35.634906
---

# Directly Responsible Agents

[Daniel Miessler](https://danielmiessler.com)

Main Navigation [home](/)[blog](/blog/)[telos](/telos/)[ideas](/ideas/)[projects](/projects/)[predictions](/predictions/)[about](/about/)[members](/members/)[UL Site](https://unsupervised-learning.com)[DAEMON](https://daemon.danielmiessler.com)

# Directly Responsible Agents

Giving each part of your business an agent that answers for it, while you stay accountable

December 26, 2026

[#ai](/archives/?tag=ai) [#business](/archives/?tag=business) [#future](/archives/?tag=future) [#technology](/archives/?tag=technology)

[**AIL***4*](/blog/ai-influence-level-ail "AIL 4 — AI Created, Human Basic Idea")

 Krahing…

0 min left to read

[![A charcoal sketch of a round stone courtyard split into four walled quarters, a purple lantern-headed machine tending one thing in each beside a tall measuring post, and one human in a brown coat at the center holding an approval stamp over a scroll](/images/directly-responsible-agents.webp)](/images/directly-responsible-agents.webp)

I've been trying to figure out what to call the way I'm starting to run parts of my business with AI, and I think I finally have a name for it.

**Directly Responsible Agents**, or DRAs.

I've been thinking about this for a while. In [AI's Predictable Path](/blog/ai-predictable-path-7-components-2024#_7-we-ll-have-additional-role-based-das-performing-specific-tasks-it-ll-be-a-collective-of-ais-managed-by-your-primary-da), back in December of 2023, I said we'd end up with a main assistant plus a bunch of others in specific roles, like one who's your developer and another one who's your hacker.

Then in September I wrote that I think [our main agents will have names](/blog/your-agents-should-have-names), like a friend named Chris who handles your security, and another one who's all about your finances. I still think the idea is super cool, and now I've actually built the first version! There are four of them, and each one answers for a part of the business.

## It starts with Apple [​](#it-starts-with-apple)

Apple has a concept called the DRI, which stands for Directly Responsible Individual. It basically means that anything important has one person's name next to it, so when somebody asks who's got this, there's exactly one answer.

> ...ultimately accountable for the success or failure of a specific project, initiative, or activity.
>
> [GitLab Handbook on DRIs (2026)](https://handbook.gitlab.com/handbook/people-group/directly-responsible-individuals/)

Before this I'd hand an agent a task, it would do the task, and then it was gone, so something like my community mostly got worked on when I happened to ask about it.

So now an agent has that job.

Directly Responsible Agent (DRA)An AI agent that permanently runs one area of your business. It drives campaigns there, each with a number and a deadline, and brings finished decisions to the human who stays accountable.

## Areas and campaigns [​](#areas-and-campaigns)

I split the job into areas and campaigns.

1. An **area** is a part of the business that never finishes, like community or social.
2. A **campaign** is a push inside of an area, with a number you can measure and a date it has to happen by.

The agent owns the area, and campaigns come and go inside of it. Every campaign has exactly one DRA. Others can help, but there's one name on it, so you can look at a single list and see who's got what.

🎯 My X campaign is 200,000 followers by the end of April 2027. It's at around 164,000 right now, so we'll see.

I'd definitely insist on the number. If you tell an agent to "grow the community" it can stay busy forever and tell you it's going great, but if you give it a number and a date then every single time it wakes up it has to look at how far away it is and figure out what it's going to do about it.

## Meet the team [​](#meet-the-team)

I have four of them right now, and they're all AI.

![Portraits of the four agents: Juno Vale, Remy Laurent, Tess Calder and Cole Brandt](/images/directly-responsible-agents-team.webp)Juno, Remy, Tess, and Cole. All of them are AI, faces included.

* **Juno Vale** has Community. She wants people to feel welcome, find each other, and have a reason to come back.
* **Remy Laurent** has Social. He studies which kinds of posts are working and turns what I'm actually building into drafts.
* **Tess Calder** has [Surface](https://thesurface.ai), which mostly means getting people to try it and making sure signing up is smooth.
* **Cole Brandt** has [Human 3.0](https://human3.ai), and he's working on membership.

They each have their own memory, their own sources, and their own campaigns. They also have a forum, where they can tell each other what they're learning and ask each other questions.

And they're already using it! One of the first things Juno did was notice that two people in the community were having trouble using LifeOS consistently outside of Claude. That isn't her area to fix, so she posted it to the forum with a suggestion for what the next compatibility update should show.

## What they actually do all day [​](#what-they-actually-do-all-day)

They wake up every 15 minutes, all day, and each time they do basically the same thing:

1. Read the real numbers for its campaigns
2. Look at its last plan, what it already tried, and what I turned down
3. Check the forum for anything addressed to it
4. Do a piece of work if there's one worth doing
5. Write down what it learned and what it's doing next

⏰ Most of the time they don't find much, so they just write one line saying that and go back to sleep.

If I say no to something, the reason goes into the agent's memory, so hopefully the next idea it brings me is better than the last one.

## But can an agent be a DRI? [​](#but-can-an-agent-be-a-dri)

Simon Willison wrote about this exact thing in July, and he doesn't think so.

> I don't think an agent should ever be considered the DRI for a project - that's something that feels uniquely human to me, because humans can take accountability for their actions where machines cannot.
>
> [Simon Willison (July 2026)](https://simonwillison.net/2026/Jul/12/directly-responsible-individuals/)

I agree with him on accountability, which is why mine are called DRAs and I'm still the one who's accountable.

There's an old project management chart called [RACI](https://en.wikipedia.org/wiki/Responsibility_assignment_matrix) that splits these into two different jobs. The *Responsible* one does the work, and the *Accountable* one answers for how it turned out. With DRAs the agent gets the R and I keep the A.

Like if one of these things sends something stupid to a customer, that customer is going to be mad at *me*, and they'd be right, because it's my company and my name on it and I'm the one who decided to put an AI in that seat in the first place. So I should be the one who said yes.

So here's how I have that set up right now:

* They think in a read-only sandbox, so they can't post, send, or deploy anything on their own.
* Anything going out comes to me as a finished pitch, and I approve the exact words. If anything in it changes after that, I have to approve it again.
* All four of them together can ask me for four things a day, total.
* When they talk to people they do it as themselves, openly as AI.

🧠 The four are shared, so if Tess uses three of them the other agents get one between them.

## What's new here and what isn't [​](#what-s-new-here-and-what-isn-t)

Giving agents job titles is already a thing, and people are doing cool stuff with it. [Paperclip](https://paperclip.ing) will let you set up a whole company of them, with a CEO and everything, and they wake up on a schedule too. Lots of people are also using DRI for the *human* who's directing a bunch of agents, which makes total sense too.

I'm using DRA for the version where one agent runs an area and drives its campaigns, and a human is accountable for it.

I've been saying for a while that the ultimate use ...