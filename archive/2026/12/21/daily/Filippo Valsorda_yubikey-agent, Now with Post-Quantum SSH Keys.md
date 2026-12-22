---
title: yubikey-agent, Now with Post-Quantum SSH Keys
url: https://words.filippo.io/yubikey-agent-pqc/
source: Filippo Valsorda
date: 2026-12-21
fetch_date: 2026-12-22T08:08:33.856954
---

# yubikey-agent, Now with Post-Quantum SSH Keys

[![Filippo Valsorda](https://assets.buttondown.email/images/1e8b4251-b3e2-4de1-9b95-9f5d0447644d.png)](https://filippo.io)

21 Dec 2026

# yubikey-agent, Now with Post-Quantum SSH Keys

With the [urgent need to move away from 256-bit elliptic curves](https://words.filippo.io/nsa-advisory/), managing SSH keys has gotten complicated again, forcing unfortunate choices between hardware and algorithm security. [yubikey-agent](https://github.com/FiloSottile/yubikey-agent) v0.2.0 is here to help!

The new version supports post-quantum SSH keys on both current YubiKey 4/5 and upcoming YubiKey 6, and guides you through choosing the best key for each server or service.

If you have a YubiKey, not much time, and some SSH servers to log into, you can just [install yubikey-agent v0.2.0](https://github.com/FiloSottile/yubikey-agent#installation), (re-)run

```
yubikey-agent -setup
```

and do what it says.[1](#fn:short)

## No more one-size-fits-all

yubikey-agent used to generate a single NIST P-256 key and call it a day.

Alas, there’s no obvious SSH key type anymore, especially if you want hardware keys.[2](#fn:FIDO2) The only post-quantum key type supported by an existing version of OpenSSH is `ssh-mldsa44-ed25519`, introduced in OpenSSH 10.6 (October 2026). Unfortunately, Ed25519 support in hardware is poor: only YubiKey 5.7 (May 2024) and later support it in the PIV applet.

OpenSSH just landed `ssh-mldsa87-p384` on master, but it will be a while before that hits slow-moving distributions.[3](#fn:slow) Its keys are (unnecessarily) large and slow, but at least the elliptic curve half is well-supported in hardware and might be safe for a little longer.

Where does that leave us? We have to do the best we can with what we have.

That means generating a small set of keys, where you pick the most secure one supported by each server or service, on a case-by-case basis.

For example, for a YubiKey 5.7, we generate:

1. an `ssh-mldsa87-p384` key with the P-384 part in hardware;
2. an `ssh-mldsa44-ed25519` key with the Ed25519 part in hardware; and
3. an `ecdsa-sha2-nistp384` key in hardware.

For a recently updated server, you pick the second, and at some point transition to the first. For a legacy server, you pick the third.

For a [fancy new YubiKey 6](https://www.yubico.com/pqc-beta-program/),[4](#fn:discl) we generate:

1. an `ssh-mldsa44-ed25519` key with the ML-DSA-44 part in hardware (since the Ed25519 part is perfunctory once ML-DSA is in hardware); and
2. an `ecdsa-sha2-nistp384` key in hardware.

For older YubiKeys, we’re in a bit of a bind, since we can only support the not-yet-available `ssh-mldsa87-p384` and the non-post-quantum `ecdsa-sha2-nistp384`. Still better than `ecdsa-sha2-nistp256`.

It’s important not to put *all* keys on the same server! Authentication has the annoying property of being as weak as its weakest option, so if you have an Ed25519 public key in `authorized_keys`, it doesn’t really matter if your other key is a ~~Porsche~~ `ssh-mldsa87-p384`.

If you need tips on how to test the new key type before removing the old one, [we have you covered](https://github.com/FiloSottile/yubikey-agent#trying-or-choosing-a-specific-key-for-a-server).

yubikey-agent will offer all the keys to ssh,[5](#fn:copyid) so you’ll be able to log in to a server regardless of which key you configured.

## Hybrid keys on PIV applets

I am no fan of hybrid keys for authentication, but for the little time left in the life of elliptic curves, we might as well use them to combine the benefits of hardware keys and post-quantum algorithms.

What’s nice about hardware is that we can tie key usage to assent: one touch, one login. Even if you compromise a computer, you won’t be able to log in to every machine it can access without the user touching a YubiKey many times.

If we put the weaker half of a hybrid in hardware, and store the stronger post-quantum half as a regular secret, an attacker will need to *both* compromise our computer *and* crack the weak algorithm. That’s still better than needing to do only one of those.

(If we can put the stronger post-quantum half of a hybrid in hardware, we don’t really need hybrids, but OpenSSH doesn’t support any pure ML-DSA key type, so we’ll be doing hybrids anyway.)

Then, how do we put hybrid keys on PIV applets designed around a single key/certificate pair?

I [drafted a little specification](https://github.com/C2SP/C2SP/pull/402), which I will propose for inclusion in [C2SP](https://c2sp.org) once I have a minute, originally for age-plugin-yubikey.

The idea is using one of the few PIN-protected objects on a PIV token (Fingerprints, Facial Image, Iris Images, mostly unused) to store an encryption key. With that key, we can encrypt data in per-slot regular objects, making them effectively PIN-protected. This part ~~is~~ would be [c2sp.org/piv-data](https://github.com/C2SP/C2SP/pull/402/changes#diff-5d7fd2537dd4364650d7cd024aa4b30579e6905eabd9151ee1b3dcf18c936f2f).

Then we store the private key of the non-hardware part of the hybrid in such a sealed per-slot object, and the public key in an extension of the X.509 certificate of the slot. This part ~~is~~ would be [c2sp.org/piv-hybrid](https://github.com/C2SP/C2SP/pull/402/changes#diff-21a7baacc8ce85b7c9cefd6b6f1ae553d674b5ae51698c16be7ccba9ce584a85).

YubiKey Manager uses a similar trick (without the wrapping key) to store the PIV Management Key on the YubiKey, protected by the PIN.

## Testing

How do you test software that mostly drives specific hardware? The original yubikey-agent simply had no automated tests.

Instead, I’m pretty satisfied with the new tests in v0.2.0!

We have an internal package that implements a fake YubiKey at the low-level APDU layer. The code being tested uses the fake instead of the PC/SC hardware transport while in CI or rapidly iterating.

The fake can emulate various YubiKey firmware versions, down to the bugs.

Then, we have an opt-in mode where tests are run on both a real hardware YubiKey and on its corresponding fake, side-by-side. The harness checks the two provide exactly the same responses (aside from random values), and has a few safeties to never send destructive operations to non-test YubiKeys. This way, the fidelity checks evolve with the tests automatically, and we can be confident everything that matters to the test suite is faithful.

Before coding agents, such an effort would have been unrealistic. It was still the second-hardest part of this release (after working around a specific bug), but that just meant half a day of work.

Anyway, if you want yubikey-agent to work well with your non-YubiKey PIV token or smart card, send a PR adding a fake implementation of it (or ask me for an address to mail me the hardware so I can add it to this little zoo).

![Three YubiKeys, variously labeled, plugged into a USB hub](https://assets.buttondown.email/images/eb72d8b7-dcc5-4526-82f6-ca696f633e4d.jpeg?w=960&fit=max)

## Other goodies in v0.2.0

You can now use multiple YubiKeys at once.

The agent takes a shared connection now, with only brief transactions, so you can use other programs like ykman and age-plugin-yubikey while the agent is running.

Its setup command now plays nice with YubiKeys set up by age-plugin-yubikey, too.

I spent an inordinate amount of time working around a bug in YubiKeys before 5.4.3, where adding an object larger than a certain size will make the key crash and lose data if you try to modify objects stored *before* it. yubikey-agent alone will not hit it, and will try to set you up not to hit it with common actions you might make with other tools, but ooof.

Lots of other UX, PIN handling, and Linux improvements. For example, yubikey-agent will now hunt for your `$DISPLAY` to pass to the pinentry program on Linux.

Speaking of Linux, if you are on a slow-moving distro, I expect something like Homebrew might be your best bet to get v0.2.0 in time, so I [filed a PR](https://github.com/Homebrew/homebrew-core/p...