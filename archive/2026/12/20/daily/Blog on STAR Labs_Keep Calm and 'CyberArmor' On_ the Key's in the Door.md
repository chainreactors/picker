---
title: Keep Calm and 'CyberArmor' On: the Key's in the Door
url: https://starlabs.sg/blog/2026/12-keep-calm-and-cyberarmor-on-the-keys-in-the-door/
source: Blog on STAR Labs
date: 2026-12-20
fetch_date: 2026-12-21T08:01:59.271390
---

# Keep Calm and 'CyberArmor' On: the Key's in the Door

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
December 20, 2026
By Jacob Soo
17 min read

# Keep Calm and 'CyberArmor' On: the Key's in the Door

Five BTMOB RAT samples from December 2026, all with Brazilian lures, hide the RAT behind [CyberArmor, an open-source Android APK hardening toolkit on GitHub](https://github.com/VexoraWebServices/CyberArmor) (MIT license, v0.1.0). The packed APKs match the format the tool produces. The one thing a normal run of the tool would not produce is the key handling, covered in “One KEK in five samples” below.

CyberArmor uses envelope encryption, the same scheme described in [Google Cloud’s envelope encryption guide](https://docs.cloud.google.com/kms/docs/envelope-encryption). A data encryption key (DEK) encrypts the app’s dex files with AES-256-GCM. A key encryption key (KEK) encrypts, or “wraps”, the DEK. The wrapped DEK sits in the APK next to the encrypted dex files, and the KEK sits in the native library `libcyberarmor.so`, right after a fixed 16-byte marker. So every packed APK carries all the keys needed to decrypt itself. Figure 1 shows the bytes, taken from sample de9c6aa1.

![Byte layout of the KEK in libcyberarmor.so, the payload file, the decryption steps and the inflated dex container](/blog/2026/images/CA-fig01-cyberarmor-byte-layout.png)
*Figure 1. Where CyberArmor keeps its keys, with the real bytes from de9c6aa1.*

## Samples

| sample | dropper label | C2 | first seen |
| --- | --- | --- | --- |
| 3e79ebd1 | CARTAO DE TODOS | 45.158.8.80 | 2026-12-19 |
| de9c6aa1 | Resgate De Pontos Banco Do Brasil Livelo | 151.243.236.126 | 2026-12-19 |
| 55b165f3 | Quinto andar. | 138.255.160.138 | 2026-12-20 |
| fe8faaed | PipocaPlay | 191.234.192.224 | 2026-12-15 |
| 015a616b | POSTO DE COLETA ML | 109.111.45.169 | 2026-12-18 |

Full SHA-256 hashes of each dropper and its `base.apk` are in the IOCs section.

The rest of this post follows de9c6aa1 from the APK a victim installs down to the C2. The other four samples were unpacked the same way.

The dropper only drops `base.apk`. None of the CyberArmor files are in the dropper itself. They only appear once the dropper’s installer stage has decrypted and extracted `base.apk`, so the detection rules at the end match `base.apk`, not the dropper.

```
de9c6aa1.apk (dropper)
  rse.safz.Utqox        decrypts two dex files from its assets            Figures 2-5
  ...Bfesetyyd          decrypts a 5.3 MB asset into base.apk, installs it Figures 6-8
base.apk (CyberArmor)
  com.cyberarmor.stub.StubApp   KEK unwraps the DEK, DEK decrypts 4 dex   Figures 9-15
BTMOB RAT (4 dex files)
  oy / py / je / e0     encrypted config, C2 151.243.236.126              Figures 16-21
```

Class names such as `Utqox`, `Bfesetyyd`, `oy` and `je` are random names chosen by the obfuscator. They mean nothing and change between samples. We use them only to point at the class in the screenshots.

## Stage 1: the dropper’s dex loader

The dropper’s `Application` class is `rse.safz.Utqox`. It holds four byte arrays: `XK`, `K1`, `K2` and `NM`. `master()` XORs `K1` and `K2` with `XK` to build a 32-byte master key, `s()` decodes strings with the same `XK`, and `sk()` returns the constant 146 (Figure 2). `NM` decodes to two asset names, `9bn8ufymsth5c.idx` and `ntyswxphgfxz7.idx`.

![Utqox: the XK, K1, K2 and NM arrays, sk() returning 146, s() and master()](/blog/2026/images/CA-fig02-loader-keys.png)
*Figure 2. `Utqox` fields, `sk()`, `s()` and `master()`.*

`load()` reads each asset named in `NM` and passes it to `pull()` with the master key and the label 104 (Figure 3).

![Utqox.load(): s(NM).split("\n"), master(), pull(asset, master, 104), unmask()](/blog/2026/images/CA-fig03-loader-load.png)
*Figure 3. `Utqox.load()`.*

`pull()` splits each asset into a 16-byte salt, a 12-byte IV and the ciphertext. The AES key is `hkdf(master, salt, 104)`, which is `HMAC-SHA256(HMAC-SHA256(salt, master), [104, 1])`. It decrypts with `AES/GCM/NoPadding`, using the salt plus the byte 104 as additional authenticated data. The first output byte is a flag. The rest goes through `dicto()`, which XORs every byte with 146 and swaps its two halves (nibbles). If bit 0 of the flag is set, the result is inflated (Figure 4).

![Utqox: mac(), hkdf(), dicto(), inflate() and pull()](/blog/2026/images/CA-fig04-loader-pull-hkdf-dicto.png)
*Figure 4. `hkdf()`, `dicto()`, `inflate()` and `pull()`.*

The output is two dex files: 4,716 bytes and 57,752 bytes. The second one contains the installer stage. 55b165f3 and 015a616b use the same loader. The `Application` class has the same name and the two decrypted dex files have the same hashes in all three samples (Figure 5).

![Terminal: the three droppers declare rse.safz.Utqox as their Application class and decrypt to the same two dex files](/blog/2026/images/CA-fig05-same-loader-three-samples.png)
*Figure 5. The same loader and the same decrypted dex files in de9c6aa1, 55b165f3 and 015a616b.*

## Stage 2: the installer

The installer is an `Activity` named `com.mobile.core.service.Bfesetyyd`. The name is random, like the others. It has three fields that matter (Figure 6):

* `B` and `C`, two 32-byte arrays. `w0()` XORs them into the AES key `21e41d688988803be751468f4a19129f335e7adee76184ac59df2b7134e22f2f`.
* `D`, a `char[]` that spells the asset name `DhCiUGsApaAMJBHMSJpfmXGxZAMgIeBzHRsATUirjjtaVa`.
* `L` and `M`, encrypted data and UI strings.

![Bfesetyyd fields B, C, D, L and M](/blog/2026/images/CA-fig06-installer-fields.png)
*Figure 6. `Bfesetyyd` fields.*

`L0()` opens the asset named by `D`, skips a short header, reads a 16-byte IV, decrypts the rest with `AES/CBC/PKCS5Padding` under the `w0()` key, gunzips it, checks for a zip header and returns the `base.apk` entry (Figure 7).

![Bfesetyyd.L0(): getAssets().open(new String(D)), AES/CBC/PKCS5Padding with w0(), GZIPInputStream, then the base.apk entry](/blog/2026/images/CA-fig07-installer-asset-decrypt.png)
*Figure 7. `Bfesetyyd.L0()` decrypts the asset into `base.apk`.*

`T()` installs it with a `PackageInstaller` session: `openWrite("base.apk")`, `fsync`, then `commit` (Figure 8). The same installer code and the same AES key also show up in unrelated droppers in our collection, including RatHat droppers from November 2026, so this stage is a shared dropper builder and not part of BTMOB.

![Bfesetyyd.T(): PackageInstaller session, openWrite(“base.apk”), commit](/blog/2026/images/CA-fig08-installer-packageinstaller.png)
*Figure 8. `Bfesetyyd.T()` installs `base.apk`.*

## Stage 3: CyberArmor

### What CyberArmor is

The README describes CyberArmor as a hardening toolkit in the same class as 360 Jiagu. It takes the dex files out of a built APK, encrypts them behind a native stub loader, points the manifest at the stub, adds optional runtime checks and re-signs the APK. The tool is not malicious, so a match on the rules below means “packed with CyberArmor”, not “malware”.

The installed `base.apk` sets `android:name="com.cyberarmor.stub.StubApp"` in its manifest (Figure 9) and carries `assets/cyberarmor.payload`, `assets/cyberarmor.properties`, `assets/cyberarmor/enc/` and `lib/<abi>/libcyberarmor.so`.

![base.apk manifest: application android:name = com.cyberarmor.stub.StubApp](/blog/2026/images/CA-fig09-manifest-stubapp.png)
*Figure 9. The `base.apk` manifest points at the CyberArmor stub.*

### Settings

`assets/cyberarmor.properties` is plain text (Figure 10). This sample packs 4 dex files. Every `guard.*` option is `false`: no signature check, no anti-debug, anti-ptrace, root, emulator or reverse-engineering tool checks, no screen-capture block. The operator used CyberArmor only to encrypt the dex files and the assets. `guard.protectedAssets` lists the BTMOB resource files that were moved into `assets/cyberarmor/enc/`. The guards are also off i...