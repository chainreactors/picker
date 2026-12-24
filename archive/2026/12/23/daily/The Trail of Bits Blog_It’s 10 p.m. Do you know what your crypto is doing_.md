---
title: It’s 10 p.m. Do you know what your crypto is doing?
url: https://blog.trailofbits.com/2026/12/23/its-10-p.m.-do-you-know-what-your-crypto-is-doing/
source: The Trail of Bits Blog
date: 2026-12-23
fetch_date: 2026-12-24T08:04:02.168092
---

# It’s 10 p.m. Do you know what your crypto is doing?

[The Trail of Bits Blog

Blog](/ "The Trail of Bits Blog")

[![Trail of Bits Logo](/img/tob.png)](https://trailofbits.com "Trail of Bits")

# It’s 10 p.m. Do you know what your crypto is doing?

[Fredrik Dahlgren](/authors/fredrik-dahlgren/)

December 23, 2026

[cryptography](/categories/cryptography/), [post-quantum](/categories/post-quantum/), [tool-release](/categories/tool-release/)

Page content

* [Answering the call to accelerate post-quantum migration](#answering-the-call-to-accelerate-post-quantum-migration)
* [Why we made Cryptogrep](#why-we-made-cryptogrep)
* [26 libraries, nine languages, and counting](#26-libraries-nine-languages-and-counting)
* [Build your cryptographic inventory](#build-your-cryptographic-inventory)

Before you can migrate to post-quantum cryptography, you need to know which cryptographic algorithms your code uses. Today we’re releasing [Cryptogrep](https://github.com/trailofbits/cryptogrep), a static analysis tool that finds and inventories cryptographic use across an entire codebase. It lets you identify use of 256-bit elliptic curve cryptography or non-post-quantum cryptography and builds a CycloneDX inventory for your codebase. Cryptogrep supports 26 libraries across nine languages, including Go, Java, Kotlin, JavaScript, TypeScript, Python, Swift, C, and C++.

![“It’s 10 p.m. Do you know what your crypto is doing?”](/2026/12/23/its-10-p.m.-do-you-know-what-your-crypto-is-doing/10pmcrypto_hu_324d77b6eacbf54.webp)

## [Answering the call to accelerate post-quantum migration](#answering-the-call-to-accelerate-post-quantum-migration)

On December 2, the NSA released [new guidance](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) urging US companies to accelerate their transition to post-quantum cryptography. On December 5, OpenAI and Anthropic released a [joint statement](https://www.anthropic.com/news/joint-statement-cryptography) confirming that both labs had independently identified previously unknown weaknesses in cryptographic algorithms used to secure the internet. Together, they urged developers to migrate to post-quantum primitives that do not share these weaknesses. However, migrating to quantum-safe alternatives is a multi-step process and requires an up-to-date inventory of the cryptographic code running in your systems. Reviewing internal codebases for cryptographic use is time-consuming and error-prone, and determining which algorithms are vulnerable to quantum attackers requires domain-specific expertise.

## [Why we made Cryptogrep](#why-we-made-cryptogrep)

We built Cryptogrep to expedite this work. Cryptogrep searches an entire codebase for calls to known cryptographic libraries and accesses to cryptographic variables like keys and domain parameters. It records these and outputs the results to stdout as a report. You can also produce the inventory as JSON (which can be passed to downstream tools and agents), SARIF (for use with GitHub code scanning), or a [CycloneDX](https://cyclonedx.org/) cryptographic bill of materials (CBOM), which represents a point-in-time inventory of all cryptography used in the codebase.

Here is an example of running Cryptogrep to find instances of ChaCha20 and XChaCha20 in the Go implementation of the WireGuard VPN. Cryptogrep attempts to classify each cryptographic use by its algorithm (e.g., AES-256, SHA-256, or ChaCha20-Poly1305) and operation (e.g., encrypt, decrypt, sign, or verify), and also displays the corresponding key size when this is known.

![“Cryptogrep finding uses of ChaCha20 and XChaCha20 in the Go implementation of the WireGuard VPN”](/2026/12/23/its-10-p.m.-do-you-know-what-your-crypto-is-doing/10pmcrypto_figure1_hu_a462ee81b8e7bcf9.webp)

Figure 1: Cryptogrep finding uses of ChaCha20 and XChaCha20 in the Go implementation of the WireGuard VPN

We can also use Cryptogrep to identify uses of non-post-quantum secure algorithms. WireGuard relies on the X25519 key exchange, which is not post-quantum secure. This is correctly flagged by the [`quantum-vulnerable`](https://github.com/trailofbits/cryptogrep/blob/e68287dd6124a3b94d0c6790c564bccd3c1679f4/policies/quantum-vulnerable.json) policy, which ships with Cryptogrep.

![“quantum-vulnerable flags use of a non-post-quantum-secure algorithm”](/2026/12/23/its-10-p.m.-do-you-know-what-your-crypto-is-doing/10pmcrypto_figure2_hu_efe5c4e32fc2b7af.webp)

Figure 2: `quantum-vulnerable` flags use of a non-post-quantum-secure algorithm

Cryptographic uses where the underlying algorithm is unknown are flagged separately to ensure nothing is missed.

## [26 libraries, nine languages, and counting](#26-libraries-nine-languages-and-counting)

Since Cryptogrep recognizes calls, types, and constants defined by commonly used cryptographic libraries, it only works with libraries that have already been cataloged. Today, the tool supports 26 libraries across nine different languages, including the following:

* **Go:** `crypto`, `x/crypto`, and Tink
* **Java and Kotlin:** JDK (`java.security`, `javax.crypto`, `javax.net.ssl`), Bouncy Castle (including Spongy Castle), Android (Keystore, biometrics, TLS), AndroidX Security, and AndroidX Biometric
* **JavaScript and TypeScript:** Node.js (`crypto`, `tls`), Web Crypto (`crypto.subtle`), jsonwebtoken, and jose
* **Python:** the standard library (`hashlib`, `hmac`, `secrets`, `ssl`), cryptography, and `bcrypt`
* **Swift:** CryptoKit (also swift-crypto’s `Crypto`), Security, CommonCrypto, and CryptoExtras
* **C and C++:** OpenSSL, macOS/iOS CommonCrypto, Security, libsodium, Mbed TLS (including PSA Crypto), Windows CNG, and Windows CryptoAPI

We’re planning to extend support for additional languages and libraries over the coming weeks and months.

## [Build your cryptographic inventory](#build-your-cryptographic-inventory)

Please download [Cryptogrep](https://github.com/trailofbits/cryptogrep), run it on your code, and tell us if it’s useful! If there is a library or language you use that is missing from the list of supported targets above, please open an issue on the Cryptogrep repository.

#### If you enjoyed this post, share it:

[X](https://x.com/trailofbits "X")

[LinkedIn](https://linkedin.com/company/trail-of-bits "LinkedIn")

[GitHub](https://github.com/trailofbits "GitHub")

[Mastodon](https://infosec.exchange/%40trailofbits "Mastodon")

[Hacker News](https://news.ycombinator.com/from?site=trailofbits.com "Hacker News")

## Related Posts

[### Answering your questions about Anthropic's lattice cryptography results

December 1, 2026

Anthropic’s recently posted quantum algorithms for module lattices do not break lattice-based cryptography.](/2026/12/01/answering-your-questions-about-anthropics-lattice-cryptography-results/)

[### Shipping post-quantum cryptography to Python

June 30, 2026

We added post-quantum cryptography support to `pyca/cryptography`, the eleventh most-downloaded Python package on PyPI, …](/2026/06/30/shipping-post-quantum-cryptography-to-python/)

[### How we avoided side-channels in our new post-quantum Go cryptography libraries

November 14, 2025

We’ve released open-source Go implementations of ML-DSA and SLH-DSA.](/2025/11/14/how-we-avoided-side-channels-in-our-new-post-quantum-go-cryptography-libraries/)

Subscribe

#### Page content

* [Answering the call to accelerate post-quantum migration](#answering-the-call-to-accelerate-post-quantum-migration)
* [Why we made Cryptogrep](#why-we-made-cryptogrep)
* [26 libraries, nine languages, and counting](#26-libraries-nine-languages-and-counting)
* [Build your cryptographic inventory](#build-your-cryptographic-inventory)

#### Recent Posts

* [It’s 10 p.m. Do you know what your crypto is doing?](/2026/12/23/its-10-p.m.-do-you-know-what-your-crypto-is-doing/)
* [Escaping the Lean web editor's sandbox](/2026/12/22/escaping-the-lean-web-editors-sandbox/)
* [Unpatched critical vulnerabil...