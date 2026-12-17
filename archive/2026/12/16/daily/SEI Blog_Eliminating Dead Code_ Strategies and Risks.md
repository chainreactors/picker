---
title: Eliminating Dead Code: Strategies and Risks
url: https://www.sei.cmu.edu/blog/eliminating-dead-code-strategies-and-risks/?utm_source=blog&utm_medium=rss&utm_campaign=my_site_updates
source: SEI Blog
date: 2026-12-16
fetch_date: 2026-12-17T07:59:18.139524
---

# Eliminating Dead Code: Strategies and Risks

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
4. Eliminating Dead Code: Strategies and Risks

[ ]

### Cite This Post

×

* [AMS](#amsTab)
* [APA](#apaTab)
* [Chicago](#chicagoTab)
* [IEEE](#ieeeTab)
* [BibTeX](#bibTextTab)

AMS Citation

Serafini, K., Beck, S., Plakosh, D., Popowski, J., and Robert, J., 2026: Eliminating Dead Code: Strategies and Risks. Software Engineering Institute blog, Accessed December 17, 2026, https://doi.org/10.58012/v2r2-he07.

Copy

APA Citation

Serafini, K., Beck, S., Plakosh, D., Popowski, J., & Robert, J. (2026, December 16). Eliminating Dead Code: Strategies and Risks. Retrieved December 17, 2026, from https://doi.org/10.58012/v2r2-he07.

Copy

Chicago Citation

Serafini, Kevin, Stephen Beck, Daniel Plakosh, Jason Popowski, and John Robert. "Eliminating Dead Code: Strategies and Risks." *Software Engineering Institute blog*. Carnegie Mellon's Software Engineering Institute, December 16, 2026. https://doi.org/10.58012/v2r2-he07.

Copy

IEEE Citation

K. Serafini, S. Beck, D. Plakosh, J. Popowski, and J. Robert, "Eliminating Dead Code: Strategies and Risks," *Software Engineering Institute blog*. Carnegie Mellon's Software Engineering Institute, 16-Dec-2026 [Online]. Available: https://doi.org/10.58012/v2r2-he07. [Accessed: 17-Dec-2026].

Copy

BibTeX Code

```
@misc{serafini_2026,
author={Serafini, Kevin and Beck, Stephen and Plakosh, Daniel and Popowski, Jason and Robert, John},
title={Eliminating Dead Code: Strategies and Risks},
month={Dec},
year={2026},
institution={Software Engineering Institute blog},
doi={10.58012/v2r2-he07},
url={https://doi.org/10.58012/v2r2-he07},
note={Accessed: 2026-Dec-17}
}
```

Copy

# Eliminating Dead Code: Strategies and Risks

![Headshot of Kevin Serafini.](/media/images/Serafini_Kevin_0555_260714.max-180x180.format-webp.webp)
![Headshot of Stephen Beck.](/media/images/Beck_Stephen_010_241009.max-180x180.format-webp.webp)

###### [Kevin Serafini](/authors/kevin-serafini), [Stephen Beck](/authors/stephen-beck), [Daniel Plakosh](/authors/daniel-plakosh), [Jason Popowski](/authors/jason-popowski), and [John E. Robert](/authors/john-robert)

###### December 16, 2026

##### PUBLISHED IN

[Software Engineering Research and Development](/blog/topics/software-engineering-research-development/)

##### CITE

<https://doi.org/10.58012/v2r2-he07>

Get Citation

##### SHARE

Dead code is a safety, reliability, and assurance concern in C/C++ and other common programming languages. In the [Ariane 5 Flight 501 failure](https://docenti.ing.unipi.it/~a009435/issw/extra/esa-x-1819eng.pdf), developers reused code from the Ariane 4 project but didn’t remove functions that were no longer needed. Dead code in the form of an unused conversion function triggered an overflow exception that activated the self-destruct mechanism during a test flight, resulting in a $370 million loss.

This incident underscores why dead code is a significant safety, reliability, and assurance concern. Dead code can hide logic defects, expand security attack surfaces, and undermine certification evidence when structural code coverage is required. This blog post, adapted from [a recently published paper](/library/unused-code-a-hidden-time-bomb/), highlights the risk of dead code and outlines best practices and tools that software developers can use to detect or prevent forms of unreachable and dead code.

Dead code causes insidious failures. It encompasses both unintended code paths and obsolete code that may execute unexpectedly. Developers often mistakenly assume that dead code is unreachable. When it is triggered, however, the results can be catastrophic. Practitioners must actively test for and protect against these issues to avoid disproportionately severe consequences.

This post presents examples of dead code and some of the failures that it can cause. It uses C/C++ for the examples, but the core concepts apply to most languages with a handful of exceptions. For example, languages like Rust, Java, and C# contain features that prevent many of these issues, which will be discussed below. The following is an example of dead code that results in behavior that can be quite surprising to those unfamiliar with the way optimizers work:

```
#include <iostream>

typedef int (*TFuncPtr)(void);

static TFuncPtr FuncPtrDetonate = NULL;

static int Detonate(void) {
	std::cout << "*** KABOOM!!!  ***" << std::endl;
	return 0;
}

void SetDetonate(void) {
	FuncPtrDetonate = Detonate;
	std::cout << "SetDetonate Called" << std::endl;
}

int main() {
#if 0
	SetDetonate();
#endif
	if (FuncPtrDetonate == NULL) {
		std::cout << "*** NULL ***" << std::endl;
     }

	return FuncPtrDetonate();
}
```

This code example declares a function pointer type `TFuncPtr` and defines three functions. The `Detonate()` function represents a typical critical function activation. The `SetDetonate()` function assigns `Detonate()` to a function pointer. Finally, `main()` calls the appropriate functions, although it contains a directive that prevents `SetDetonate()` from being called.

When this code is compiled without optimization and executed, it works as expected. The program checks `FuncPtrDetonate` to see if it is NULL. Upon confirmation, the program prints the expected message. It then tries to call the function, resulting in a segmentation fault due to the NULL pointer.

```
[C++]: clang++ -o kaboom kaboom.cc && ./kaboom
*** NULL ***
zsh: segmentation fault  ./kaboom
```

However, if compiled with optimization and executed (tested with all options, -O1 and above, on clang++), there is an unexpected result. Even though `FuncPtrDetonate` is NULL, which is shown by the print statement and should result in a segmentation fault, the function `Detonate()` is called!

```
[C++]: clang++ -O1 -o kaboom kaboom.cc && ./kaboom
*** NULL ***
*** KABOOM!!!  ***
```

Without optimization, the compiler translates the code exactly as written. With optimization enabled, however, the compiler may assume certain execution paths are impossible and inline the call to `Detonate()`. In this example, `SetDetonate()` becomes dead code because the preprocessor directive should have prevented it from being called. Because calling a NULL function pointer constitutes undefined behavior, the optimizer is permitted to perform speculative optimization under the assumption that such behavior will not occur. While the optimizer is technically within its rights, this specific decision leads to the execution of unintended code. In safety-critical applications, this can be catastrophic. Even in non-life-threatening contexts, such failures are difficult to detect and increase both complexity and maintenance costs.

## Defining Dead Code

The terms dead code, unused code, and unreachable code are used interchangeably by standards bodies and throughout the literature. For example, entry [CWE-561 in MITRE’s Common Weakness Enumeration database](https://cwe.mitre.org/data/definitions/561.html) defines dead code as “code that can never be executed in a running program. The surrounding code makes it impossible for a section of code to ever be executed.”

CERT also [defines code that cannot be executed as dead code](https://cmu-sei.github.io/secure-coding-standards/sei-cert-perl-coding-standard/recommendations/miscellaneous-msc/msc00-pl/), whereas MISRA [defines](https://www.perforce.com/p/resources/qac/what-misra-overview-misrastandard) it as unreachable code. Further, MISRA defines dead code as any operation that is “executed but whose removal would not affect program behavior.” [AUTOSAR C++14](https://www.autosar.org/) applies a similar definition of dead code, which is “operations that execute but hav...