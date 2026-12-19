---
title: Hide and Sid: the packer that hides everything except its own name
url: https://starlabs.sg/blog/2026/12-hide-and-sid-the-packer-that-hides-everything-except-its-own-name/
source: Blog on STAR Labs
date: 2026-12-18
fetch_date: 2026-12-19T07:10:46.674621
---

# Hide and Sid: the packer that hides everything except its own name

[![STAR Labs](/images/logo.png)](/)

[About](/about/)
[Services](/services/)
[Advisories](/advisories/)
[Blog](/blog/)
[Achievements](/achievements/)
[Publications](/publications/)
[Team](/team/)
[RSS](/index.xml)

MENU

Research
December 18, 2026
By Jacob Soo
26 min read

# Hide and Sid: the packer that hides everything except its own name

## TL;DR

We unpacked 56 Android samples and every one of them was wrapped in the same packer. It signs its own name on every sample: `Sid`. The samples have different package names, lures and first-seen dates, but each one carries a `libsid_<hex>.so` library, a set of `Sid*` classes and a signing certificate whose common name is `SID FUD`.

`Sid` is probably sold as a service and does not care what it wraps. It packs two samples of one socket RAT (DEVIL and “Service Girls”, both [Groklem](https://starlabs.sg/blog/2026/11-groklem-an-android-banker-that-rents-grok-to-read-your-texts/) underneath), Firebase, HTTP, Telegram and Cloudflare-Worker SMS stealers, and a banker that calls itself `BT`.

![How a Sid sample is unwrapped and where attribution comes from: outer crypto to stage-2 in memory, then per-family string crypto to the C2, then the shared secret or endpoint that names the operator](/blog/2026/images/SID-FUD-fig00-flow.svg)

## 1. Finding the cluster

The signing certificate. Every sample carries one certificate with subject `CN=SID FUD, OU=Security, O=SID, L=Unknown, C=XX`, serial `0xed14546fdca0e429`, valid from 21 July 2026 to 21 July 2027, sha256 `a3444b42987d0ecfe8cb1d33a48d7c5c7ff9a5eab37a81591f8794d7d96b6cf3`. “FUD” is crimeware slang for fully undetectable. This is not the shared Android debug certificate, and in our collection it signs only `Sid` samples. jadx-gui shows it under APK signature:

![jadx-gui APK signature view of the DEVIL sample aac2e133: valid v2 and v3 signatures, Signer 1 subject CN=SID FUD, OU=Security, O=SID, L=Unknown, C=XX, serial 0xed14546fdca0e429, valid Jul 21 2026 to Jul 21 2027, SHA-256 fingerprint A3 44 4B 42 … 6B 6C F3](/blog/2026/images/SID-FUD-fig32-sid-cert.png)

Of the 56 samples, 55 use it for all three signature schemes (v1 JAR, v2 and v3). The exception is the AXIS sample `c8f132dc`. Its ZIP contents are byte-for-byte the same as the other AXIS sample, `a5b0ddad`, including `META-INF/SID_FUD.SF` and `META-INF/SID_FUD.RSA`. Only the APK Signing Block differs: in `c8f132dc` the v2 and v3 signatures were redone with a different certificate, subject `CN=np, OU=np, O=np, L=åäº¬, ST=æ±è, C=ä¸­å½`, valid 2021 to 3020, SHA-256 fingerprint `492682f877607ee99df2ddd2bd5953fd727bdf6e19d397de9dbbafd582bcad75`.

The `np` certificate also signs six unrelated families in our collection (Bapps, Velora, GhostX eChallan, Mirax, SurxRat and Telegram Phish Proxy), so it says nothing about `Sid` or the operator. A hunt that reads only the v2/v3 signer misses this sample, but the YARA rule in section 8 still catches it through the JAR signature files.

![jadx-gui APK signature view of c8f132dc: v2 and v3 signer CN=np, OU=np, O=np, L=åäº¬, ST=æ±è, C=ä¸­å½, SHA-256 49 26 82 F8 … 82 BC AD 75](/blog/2026/images/SID-FUD-fig34-c8f1-v2.png)

![The same APK in jadx-gui with META-INF/SID_FUD.RSA open: the v1 JAR signature, whose raw certificate still carries the SID FUD, Security, SID, Unknown, XX subject](/blog/2026/images/SID-FUD-fig35-c8f1-v1rsa.png)

The loader classes. The outer `classes.dex` is a thin loader with eight classes in the default package: `SidAntiRoot`, `SidAntiTamper`, `SidFileless`, `SidLowSlow`, `SidNativeBridge`, `SidNetworkEvasion`, `SidSandboxCheck` and `SidStringDecrypt`. `SidFileless` has one method, `executeInMemory`, which hands the decrypted stage-2 to `InMemoryDexClassLoader`:

![jadx-gui on aac2e133: the defpackage node expanded to the eight Sid* classes, and SidFileless.executeInMemory(Context, byte[]) calling new InMemoryDexClassLoader(ByteBuffer.wrap(bArr), context.getClassLoader())](/blog/2026/images/SID-FUD-fig33-sid-classes.png)

The files. Every sample ships `lib/<abi>/libsid_<8 hex>.so` (the hex differs in each sample), which is a decoy (section 4), and an `assets/` tree with 17 to 35 tiny junk files (`dmpN_<hex>.so`, `d0_<hex>.so`, `d1_<hex>.so` and random names) plus one encrypted payload of 113 KB to 11.4 MB. The payload has a random name, a misleading extension (`.cfg`, `.png`, `.raw`, `.bin`, `.so`, `.dat`) and sits under a nested random directory.

The package names are random and shaped `com.<4>.<4>.<4>` (for example `com.utqq.hfmb.zcgr`) and the stage-2 gets a new random one.

Any one of the certificate, the `libsid_[0-9a-f]{8}\.so` name or the `Sid*` classes is enough to find the cluster (section 8). Under the packer are a DEVIL RAT sample, Indian bank, government and shopping lures (UCO Bank, AXIS, Bank of India, PM KISAN, m-Parivahan, RTO e-Challan, BILL UPDATE, Bigbasket, Jio Mart), Latin-American accessibility bankers (CLARO/CNT/TIGO “5G”, SALUD), a binance crypto-OTP stealer, and a few other skins (Lock, System Service, CUSTOMER SUPPORT, SEXY CHAT, Flashlight, Service Girls, w8premiumyt).

## 2. Layer 0: the stub and the chaff

Everything in the APK apart from the loader is there to slow down an analyst or trip up automated unpackers.

Most generic Android unpackers do not reverse each packer. They guess which file is the payload and try a few ciphers on it. The usual guesses are:

1. **the largest file in `assets/`**;
2. **a file whose name or extension looks like code**: `*.dex`, `*.jar`, `*.zip`, `*.so`, or names like `payload`, `data`, `classes`;
3. **skip what looks like media or config**: `*.png`, `*.jpg`, `*.webp`, `*.xml`, `*.json`, `*.cfg`;
4. **native libraries first**, because that is often where the real decryptor lives.

`Sid` has something against each of these. This is the `assets/` and `lib/` listing of the DEVIL sample:

![Every entry under assets/ and lib/ in the DEVIL sample, largest first: one 7.46 MB entropy-8 blob with a .bin extension under a five-level random path, the loader dex, one real image and page, two 443/523-byte libsid ELF stubs, and 20+ junk files of 10 to 63 bytes, including fake .so files that are not ELF](/blog/2026/images/SID-FUD-fig10-asset-table.png)

* Guess 1 works here, since the payload is the largest file, but it sits among junk files of 10 to 63 bytes with random names in random folders.
* Guess 2 is what most of the junk is for. The `assets/dmpN_<hex>.so` files carry a `.so` extension but are 14 to 16 bytes of random data, not ELF. The real payload is called `t2d6b7d40.bin` here, `kf8975bdc.cfg` in a UCO sample, and `me308497a4e.png` in another.
* Guess 3 fails because several samples name the payload `.png` or `.cfg`, so an unpacker that skips images and config files never tries to decrypt it.
* Guess 4 leads to the `libsid_<hex>.so` stub (section 4), which is a 443-byte ELF with no real code.

What works on `Sid` is to pick the payload by its bytes instead of its name, extension or folder. The measure is [Shannon entropy](https://en.wikipedia.org/wiki/Entropy_%28information_theory%29): how evenly a file uses the 256 possible byte values, in bits per byte, on a scale from 0 to 8. A file of one repeated byte scores 0. Text and code score around 4 to 5 (DEVIL’s `classes.dex` and `assets/m.html` both score 4.22 over their first 8 KB). Compressed or encrypted data uses every byte value about equally and scores close to 8. The DEVIL payload scores 7.98.

Two things make this reliable:

* A file of n bytes cannot score above log2(n). A 15-byte junk file tops out at 3.9 whatever is in it, so the junk files never come close.
* Real compressed files score high too. DEVIL’s real image `assets/gp.png` scores 7.84, and the ART profile `assets/dexopt/baseline.prof` in `166fc5eb` scores 7.28. But both start with a real file header (`89 50 4E 47` for PNG, `pro\0` for the profile), while the `Sid` payload starts with random bytes, because its first 8 or 16 bytes are the cipher IV. Skipping fil...