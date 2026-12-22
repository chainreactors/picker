---
title: Where Have All the (Good) Pull Requests Gone?
url: https://www.bunniestudios.com/blog/2026/where-have-all-the-good-pull-requests-gone/
source: bunnie's blog
date: 2026-12-21
fetch_date: 2026-12-22T08:08:33.600411
---

# Where Have All the (Good) Pull Requests Gone?

---

[« Formlabs Form Studio 1 Teardown](https://www.bunniestudios.com/blog/2026/formlabs-form-studio-1-teardown/)

## Where Have All the (Good) Pull Requests Gone?

> “The AGI only works if you believe in it” – [Robb Walters](https://2amlogic.com/)

Like most technologies, I’m late to the game. If I’ve started adopting a tool, it’s a pretty sure sign that it’s passed its “peak of inflated expectations” and is on its way toward the “trough of disillusionment” on the [Gartner Hype Cycle](https://en.wikipedia.org/wiki/Gartner_hype_cycle). For example, back when the world wide web was invented, I scoffed at this hipster technology, and stuck with my telnet/gopher/ftp/usenet lifestyle until after the first dot-com bust.

From my earliest pokes at LLMs, I had a sense that it would be an extremely powerful tool, and no matter how much I curmudgeoned, I knew I would be bludgeoned into using it. But I’ve lived long enough to see the enshittification cycle multiple times – platforms pull you in with subsidized products, then rug-pull with regulatory capture, monopoly consolidation, and price increases that you’re forced to eat because you’ve rebuilt your entire company around their tool. The value of the LLM was clearly much, much larger than the few bucks a month being charged, so I made a deliberate choice not to get hooked by the AI dealers. My hard requirement for serious adoption was the ability to run a usable LLM entirely locally, on a machine that I owned, inside my own home.

So, three years ago I built a dual-RTX4090 rig, long before we had any good local models (and thankfully before memory prices went wild), and set it in a corner of my office waiting for the day when good models would become small enough to run on such a machine. It was a risk back then – but after seeing the contrast between DeepSeek and OpenAI’s approaches in 2023, it was clear to me there was plenty of room at the bottom, and the US strategy of forcing China to use underpowered hardware was eventually going to bear fruit in the form of smaller, more efficient models that could run on smaller machines.

The day finally came with the release of [Strata](https://github.com/Niko1221/Strata), a tool for running MoE models by offloading most experts into main RAM. This meant I could run [Qwen 3.8 Flash Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next#model-overview) – a 125 billion parameter model at a reasonable quantization (Q5) without a server-grade GPU, at a usable token rate (about 100 tps). Entirely local, no data in or out unless I permit it. I asked a trusted friend of mine for some recommendations on what tools to start with, and I began on a journey learning how to effectively use [omp](https://omp.sh) to accomplish my tasks.

## Wrinkles in the Solution Surface

I started with small tasks, and incrementally notched up the difficulty until I found something the local model couldn’t handle. The blocker task was asking it to develop a full-speed USB host stack using the [BIO engine on the Baochip](https://baochip.github.io/baochip-1x/ch02-00-bio-overview.html), from nothing but the [RTL source code of the chip](https://github.com/baochip/baochip-1x), a [simulation tool](https://github.com/baochip/bio-sim), and the [source code of the OS](https://github.com/betrusted-io/xous-core/), and the USB 2.0 spec. I gave the machine access to a hardware-in-the-loop test bench: a Raspberry Pi driving a [Dabao dev board](https://www.mouser.com/en/ProductDetail/Baochip/BAOCHIP-DABAO-V3?qs=KLj0QfLrw0FWIsUMbUUs%252Bg%3D%3D) with the USB circuits attached, an oscilloscope on the USB lines, and a protocol analyzer. It rapidly figured out how to drive the oscilloscope, read waveforms, use the protocol analyzer and script the test bench. I let my local Qwen chew on it for about a week straight, and realized this would make a good private benchmark of model capability since no solution existed for the problem at the time.

While watching it struggle, I learned a lot about how AIs fail – watching its reasoning traces, and how it would get so close to an answer only to lose it by becoming distracted on an optimization nit and then losing context on a compaction cycle. I played around with [RoPE scaling](https://arxiv.org/html/2309.00071v3) to adjust the context length (TL;DR: not worth it), and tweaked the quantization level of the model. It was remarkable how different the machine was just going from Q4 to Q5 on these hard tasks. The difference is barely noticeable on simple tasks, but stark when you push the edge of capabilities. I’ve read some of the papers on how the LLMs work on the inside, and the manifestation of the quantization loss started to make intuitive sense to me.

I don’t have the vocabulary of a machine learning expert to express the insight, but I look at problem solving as exploring a solution surface. A solution starts from one point in a complicated surface of options, and ends at another point, and the challenge is finding a path through the surface where every point can be connected by known techniques (or inventing a technique to connect two previously unreachable points – but that is more rare and something that machines, at least in the class of machines that I have access to, tend to push back on).

For a problem like the USB stack, the surface is an overlay of several complicated surfaces – the USB spec forms the base shape, but then you have the wrinkles of machine performance, silicon errata, and the boundary conditions of memory space and CPU speed to navigate through. The more wrinkly the surface, the more detailed knowledge you need to thread through it to find a solution.

A quantized model has a limit as to how wrinkled a surface it can navigate – it can’t “see” the small wrinkles, and thus misses subtle tricks. It’s as if the solution surface is smoothed over by the quantization. Going from Q4 to Q5 greatly improved the model’s ability to see small tricks but the 256k context window plus quantization still wasn’t enough to churn through one specific blocker, which is computing the CRC of a USB packet on RX in time to meet the ACK deadline.

The ultimate solution requires recognizing very early in the project that this is going to be the hot path, and from the very beginning of the project, structuring the edge detectors, intermediate data formats, and computation protocols to optimize what ultimately turns into a very precisely tuned, machine-coded chunk of assembly that applies multiple tricks to bum out a branch at a critical juncture so that the loop can close in time to meet the ACK deadline.

The local Qwen model could thread together roughly any 3 tricks but would get lost in the weeds when adding a fourth trick to the pipeline. Even when shown an “answer key” of a working implementation, it could explain and understand the tricks, but it could not use these in its own implementation – it could only take the implementation as a whole blob and integrate the rest of the system around it.

With a benchmark in hand, I experimented with a few other models to see how they performed. I had a friend try Claude Opus 5.5 on it, and it was able to solve the problem in about 15 hours with 16 compaction cycles. Its final solution used all 4 available BIO cores on the Baochip. Interestingly, one of the first things it declared in its reasoning traces was that this was an interesting and fun benchmark, so it knew it was being tested. I guess in a couple months this won’t be such a good benchmark, now that it’s touched their training set.

DeepSeek v4 Pro (as served by DeepSeek itself) couldn’t do it – the reasoning trace went catatonic trying to emit the assembly code, literally stuttering on “hm. hm. hm.” over and over again; after about $50 and two days I gave up. By the end, the model was all but begging for me to stop pushing it to solve the problem. Kimi K3 was able to fully grasp the magnitude of the problem, and it very confidently set about making progres...