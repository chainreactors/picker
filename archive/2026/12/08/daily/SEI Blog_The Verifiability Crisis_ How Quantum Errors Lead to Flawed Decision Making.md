---
title: The Verifiability Crisis: How Quantum Errors Lead to Flawed Decision Making
url: https://www.sei.cmu.edu/blog/the-verifiability-crisis-how-quantum-errors-lead-to-flawed-decision-making/?utm_source=blog&utm_medium=rss&utm_campaign=my_site_updates
source: SEI Blog
date: 2026-12-08
fetch_date: 2026-12-09T13:51:13.713040
---

# The Verifiability Crisis: How Quantum Errors Lead to Flawed Decision Making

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
4. The Verifiability Crisis: How Quantum Errors Lead to Flawed Decision Making

[ ]

### Cite This Post

×

* [AMS](#amsTab)
* [APA](#apaTab)
* [Chicago](#chicagoTab)
* [IEEE](#ieeeTab)
* [BibTeX](#bibTextTab)

AMS Citation

Molina, D., 2026: The Verifiability Crisis: How Quantum Errors Lead to Flawed Decision Making. Software Engineering Institute blog, Accessed December 9, 2026, https://doi.org/10.58012/yjae-ee41.

Copy

APA Citation

Molina, D. (2026, December 8). The Verifiability Crisis: How Quantum Errors Lead to Flawed Decision Making. Retrieved December 9, 2026, from https://doi.org/10.58012/yjae-ee41.

Copy

Chicago Citation

Molina, Daniel. "The Verifiability Crisis: How Quantum Errors Lead to Flawed Decision Making." *Software Engineering Institute blog*. Carnegie Mellon's Software Engineering Institute, December 8, 2026. https://doi.org/10.58012/yjae-ee41.

Copy

IEEE Citation

D. Molina, "The Verifiability Crisis: How Quantum Errors Lead to Flawed Decision Making," *Software Engineering Institute blog*. Carnegie Mellon's Software Engineering Institute, 8-Dec-2026 [Online]. Available: https://doi.org/10.58012/yjae-ee41. [Accessed: 9-Dec-2026].

Copy

BibTeX Code

```
@misc{molina_2026,
author={Molina, Daniel},
title={The Verifiability Crisis: How Quantum Errors Lead to Flawed Decision Making},
month={Dec},
year={2026},
institution={Software Engineering Institute blog},
doi={10.58012/yjae-ee41},
url={https://doi.org/10.58012/yjae-ee41},
note={Accessed: 2026-Dec-9}
}
```

Copy

# The Verifiability Crisis: How Quantum Errors Lead to Flawed Decision Making

![Headshot of Daniel Molina.](/media/images/Molina_Daniel_099_250116.max-180x180.format-webp.webp)

###### [Daniel Molina](/authors/daniel-molina)

###### December 8, 2026

##### PUBLISHED IN

[Quantum Computing](/blog/topics/quantum-computing/)

##### CITE

<https://doi.org/10.58012/yjae-ee41>

Get Citation

##### SHARE

The promise of quantum computing is to enable polynomial or exponential speedups over the best-known classical algorithms for a particular set of problems. The problems range from [simulating quantum mechanics](https://doi.org/10.1007/BF02650179) to [discrete logarithms and factoring](https://ieeexplore.ieee.org/document/365700), which can potentially [break](https://arxiv.org/pdf/2610.37839) certain [encryption types in the future](https://journals.aps.org/prxquantum/abstract/10.1103/j3xf-bw18). These problems were originally considered theoretical challenges, but more recently, experiments have demonstrated quantum advantage in practice.

A central operational risk for quantum computing is the high error rate caused by the noise that is inherent to quantum devices. Additionally, many of the tasks where quantum “advantage” is claimed often have outputs that are difficult to verify classically. This creates a vulnerability: although quantum devices may yield exponential speedups, their outputs may contain errors that are not easily detected, leading to flawed decision making.

In this blog post, we discuss recent approaches for addressing errors in quantum devices. These advances are important to realize the full potential of quantum computing.

## What is Quantum Computing?

Qubits, or quantum bits, are the fundamental units of information in quantum computing. Unlike classical bits, which represent either 0 or 1, qubits can exist in superpositions of the states (∣ 0⟩) and (∣ 1⟩). This means that a qubit can exist in multiple states simultaneously, allowing many possible solutions to be explored simultaneously. Quantum systems can also exploit entanglement, which is a physical connection, even at a distance, between related qubits, producing [nonclassical correlations between distant systems](https://arxiv.org/abs/1508.05949).

These uniquely quantum resources can enable [entanglement-based secure communication](https://doi.org/10.1103/PhysRevLett.67.661), such as [quantum networks that distribute quantum states through entanglement between distant nodes](https://doi.org/10.48550/arXiv.0806.4195). The resources can also enable [enhanced imaging and measurements that can surpass classical limits or provide otherwise inaccessible capabilities](https://doi.org/10.48550/arXiv.2411.08415). Importantly, quantum implementations of [algorithms can offer major speedups over the best-known classical approaches for certain computational problems](https://www.cambridge.org/core/books/quantum-algorithms/EF7A52B88199BC0DA5A2CC99794A8C39).

Qubits can be physically implemented using technologies such as trapped atoms, photons, and superconducting circuits. These technologies rely on different physical mechanisms to initialize, manipulate, and measure quantum states, such as with lasers, microwave pulses, or optical components. At a higher level, however, these physical operations are abstracted into quantum gates, which perform transformations on the states of individual qubits or groups of qubits.

An arrangement of gates forms a quantum circuit. Because quantum measurements are probabilistic, circuits are usually executed many times, producing a distribution of possible outcomes. The resulting distribution is then used to estimate probabilities and extract the information needed to solve the computational problem.

## Why Can Quantum Computers Become Difficult to Simulate Classically?

As quantum systems grow, the mathematical space required to describe their state grows exponentially: each additional qubit doubles the dimension of the state space. This is a consequence of superposition. As a result, sufficiently large and complex quantum systems can become impractical to faithfully simulate using classical computers. Currently, we’re in the [noisy intermediate scale quantum (NISQ) era](https://quantum-journal.org/papers/q-2018-08-06-79/), and already well into the realm of classical intractability, where [supercomputers can’t faithfully model quantum devices past ~50 qubits for circuits with non-trivial complexities](https://arxiv.org/abs/2002.07730).

Experiments such as [Xanadu’s Borealis processor](https://www.nature.com/articles/s41586-022-04725-x) and [Google’s Sycamore processor](https://www.nature.com/articles/s41586-019-1666-5) have demonstrated quantum computations that are extremely expensive to reproduce using known classical methods. These experiments by themselves do not demonstrate practical quantum utility, but they show that quantum devices enter computational regimes that are difficult to reproduce classically.

The same quantum behavior that makes these systems computationally interesting also makes them difficult to control reliably.

## Why is Quantum Computing Error-Prone?

Real-world quantum systems are imperfect. Noise can come from many causes – defects in superconducting materials, imperfect microwave pulses, fluctuations in lasers, photon loss, imperfect optical components, or unwanted interactions between neighboring qubits. External effects such as stray electromagnetic fields, temperature fluctuations, and vibrations can also disturb a quantum system. These disturbances can cause a qubit to lose its quantum state, undergo an unintended operation, or produce an incorrect measurement.

A useful way to think about this is to compare quantum information with an analog signal. Binary digital computers (today’s conventional computing) interpret physical phenomena as discrete 0s and 1s. Modern chip engineering enables small disturbances to be ignored or corrected. Quantum states, on the other hand, contain continuously varying amplitudes and phases. This allows quantum computers to have their special computational ...