---
title: The NSA’s Advisory and What It Means for PQC Migration and European Digital Sovereignty
url: https://blog.nviso.eu/2026/12/09/the-nsas-advisory-and-what-it-means-for-pqc-migration-and-european-digital-sovereignty/
source: NVISO Labs
date: 2026-12-09
fetch_date: 2026-12-10T16:05:53.714189
---

# The NSA’s Advisory and What It Means for PQC Migration and European Digital Sovereignty

[Skip to content](#content)

[![NVISO Labs](https://blog.nviso.eu/wp-content/uploads/2022/12/cropped-abn-zcrj_400x400-1.png)](https://blog.nviso.eu/)

[NVISO Labs](https://blog.nviso.eu/)

Cyber security research, straight from the lab! 🐀

* [linkedin](https://www.linkedin.com/company/nviso-cyber)
* mail us
* [our company](https://www.nviso.eu)
* [SSO](https://blog.nviso.eu/wp-admin/edit.php)
* Search for:Search Button

Menu

* [All](https://blog.nviso.eu/)
* [Prevent](https://blog.nviso.eu/category/prevent/)
  + [Application Security](https://blog.nviso.eu/category/prevent/application-security/)
    - [IoT Security](https://blog.nviso.eu/category/prevent/iot-security/)
    - [Web Security](https://blog.nviso.eu/category/prevent/web-security/)
    - [Mobile Security](https://blog.nviso.eu/category/prevent/mobile-security/)
    - [Industrial Security](https://blog.nviso.eu/category/prevent/industrial-security/)
    - [AI Security](https://blog.nviso.eu/category/prevent/application-security/ai-security/)
  + [Cloud Security](https://blog.nviso.eu/category/prevent/cloud-security/)
    - [AWS](https://blog.nviso.eu/category/prevent/cloud-security/aws/)
    - [Azure](https://blog.nviso.eu/category/prevent/cloud-security/azure/)
    - [GCP](https://blog.nviso.eu/category/prevent/cloud-security/gcp/)
    - [Microsoft 365](https://blog.nviso.eu/category/prevent/cloud-security/microsoft-365/)
  + [Awareness](https://blog.nviso.eu/category/prevent/awareness/)
  + [Cyber Strategy](https://blog.nviso.eu/category/prevent/cyber-strategy/)
  + [Red Team](https://blog.nviso.eu/category/prevent/red-team/)
* [Detect](https://blog.nviso.eu/category/detect/)
  + [Blue Team](https://blog.nviso.eu/category/detect/blue-team/)
  + [Purple Team](https://blog.nviso.eu/category/detect/purple-team/)
* [Respond](https://blog.nviso.eu/category/respond/)
  + [Forensics](https://blog.nviso.eu/category/respond/forensics/)
* Other
  + [Events](https://blog.nviso.eu/category/events/)

# The NSA’s Advisory and What It Means for PQC Migration and European Digital Sovereignty

[Milan Velle](https://blog.nviso.eu/author/milan-velle/)

[Cyber Strategy](https://blog.nviso.eu/category/prevent/cyber-strategy/)

December 9, 2026December 9, 2026
7 Minutes

## Introduction

On December 2, 2026, the U.S. National Security Agency (NSA) urged organizations to immediately accelerate their transition to post-quantum cryptography (PQC). The guidance was issued as a [Cybersecurity Advisory](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF), supported the same day by an [NSA press release](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) and a [joint statement from the Office of the National Cyber Director (ONCD), NSA, and the Cybersecurity and Infrastructure Security Agency (CISA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/)).

Two days earlier, on November 30, researchers published a paper describing a theoretical result against the lattice problems that provide the security for quantum-safe algorithms ML-KEM and ML-DSA.

Neither development is a reason to panic. Together, they are a reason to move PQC migration up the priority list, and keep tracking the developments regarding both quantum computers and AI-assisted cryptanalysis. The rest of this post covers what the NSA actually said, what can reasonably be inferred from it, what actually changed, what organizations should do now, and the overall impact on Europe.

## NSA Cybersecurity Advisory

The advisory is titled *Immediate Actions to Push Toward Post-Quantum*. The press release and the joint statement with ONCD and CISA add more context for a broader audience. From these references, four points stand out.

![](https://blog.nviso.eu/wp-content/uploads/2026/12/image-3.png)

### 1. Move to PQC now, faster than previously planned

The NSA directs owners, operators, and vendors of National Security Systems (NSS) to “immediately accelerate the transition to post-quantum cryptography (PQC)”. Under CNSA 2.0, which governs NSS, the only approved general-purpose asymmetric algorithms are ML-KEM and ML-DSA. The advisory signals no new concern about either of them.

**The approved NIST algorithms remain unchanged: Migrate key establishment to ML-KEM and signatures to ML-DSA.**

### 2. The trigger is not a quantum computing breakthrough

The advisory attributes the urgency to “Frontier SI [super intelligence] companies”, meaning large AI labs, that engaged with the U.S. government “to responsibly disclose recent discoveries that impact the security of some cryptographic systems currently in use”. A cryptographically relevant quantum computer is not mentioned anywhere. The reading supported by cryptographer [Filippo Valsorda](https://words.filippo.io/nsa-advisory/), and in our view the most plausible one, is that this is a classical attack on a currently deployed asymmetric algorithm, likely discovered or enabled through advanced AI capabilities.

On December 5, Anthropic and OpenAI confirmed in a joint statement that researchers at each company had independently identified weaknesses in some of the cryptography currently protecting internet traffic, that those weaknesses are mathematical in nature, that they do not affect NIST’s post-quantum standards, and that they pose no immediate threat to the public. Both companies also moved their own PQC migration deadlines forward to the first half of 2027.

**AI-assisted cryptanalysis discovered a weakness in one of our current cryptographic foundations. This has nothing to do with quantum computers, it is a breakthrough in the study how classical computers can break, or speed up breaking, the cryptography currently in use.**

### 3. Inventory checklist implicates 256-bit elliptic curves

This is the part of the advisory that carries the most information about the underlying threat. Organizations are told to “record which algorithms each system uses for key establishment, signatures, and certificates, particularly checking for algorithms not approved in CNSA 2.0 or CNSA 1.0 (e.g., DSA, elliptic curves other than P-384 or P-521 for ECDH or ECDSA, EdDSA, deprecated Diffie-Hellman groups, pairing-based cryptography)”.

Look at what is on that list, and what is not:

* RSA is not on the list.
* P-384 and P-521 are not on the list.
* Everything on the list is either obsolete (DSA, deprecated DH groups) or a fingerprint of 256-bit elliptic curve cryptography: P-256, X25519/Curve25519, Ed25519.

The NSA does not say “ECC-256 is broken”, but it certainly appears to be either broken or weakened.

Browser vendors have moved in the same direction. On December 3, Google announced that Chrome will stop trusting P-256 CA keys as of March 15, 2027. NIST has also signaled that an updated and more aggressive deprecation timeline is coming. Those are independent signals pointing to the same weakness.

**256-bit elliptic curves are likely broken, although we can only assume this at this very moment, as no proof has been provided. “Broken” doesn’t mean the algorithm can be exploited, it means a method has been found that requires substantially less computational work, so it no longer provides the same level of security.**

### 4. The Joint Statement provides more context

The ONCD/NSA/CISA joint statement adds an important qualifier for a non-NSS audience: “Our current assessment, in consultation with these technology companies, is that recent SI advances do not present an immediate and widespread threat to that cryptography”.

In practice, the threat is probably real, but currently costly enough that it is not yet a mass-exploitation risk. That picture is likely to shift as the techniques mature. The technical details have not been p...