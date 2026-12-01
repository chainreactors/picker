---
title: x64dbg – Download, Debug and Script Sessions with the Open-Source Windows Debugger
url: https://www.darknet.org.uk/2026/11/x64dbg-open-source-windows-debugger/
source: Darknet.org.uk
date: 2026-11-30
fetch_date: 2026-12-01T18:15:26.869939
---

# x64dbg – Download, Debug and Script Sessions with the Open-Source Windows Debugger

* [Skip to main content](#genesis-content)
* [Skip to primary sidebar](#genesis-sidebar-primary)
* [Skip to footer](#genesis-footer-widgets)

* [Home](https://www.darknet.org.uk/)
* [About Darknet](https://www.darknet.org.uk/about/)
* [Hacking Tools](https://www.darknet.org.uk/category/hacking-tools/)
* [Popular Posts](https://www.darknet.org.uk/popular-posts/)
* [Darknet Archives](https://www.darknet.org.uk/darknet-archives/)
* [Contact Darknet](https://www.darknet.org.uk/contact-darknet/)
  + [Advertise](https://www.darknet.org.uk/contact-darknet/advertise/)
  + [Submit a Tool](https://www.darknet.org.uk/contact-darknet/submit-a-tool/)

[![darknet.org.uk logo](https://www.darknet.org.uk/wp-content/uploads/2026/03/darknet_header_hacking_cybersec_vF-scaled.png)](https://www.darknet.org.uk/)

Darknet.org.uk

Darknet.org.uk is a cybersecurity site online since 2000. It covers security tools, technical research and hacking news, alongside an archive of earlier posts.

You are here: [Home](https://www.darknet.org.uk/) / [Hacking Tools](https://www.darknet.org.uk/category/hacking-tools/) / x64dbg – Download, Debug and Script Sessions with the Open-Source Windows Debugger

# x64dbg – Download, Debug and Script Sessions with the Open-Source Windows Debugger

Published November 30, 2026 |

Views: 142

x64dbg is a free, open-source debugger for watching a Windows program run when you do not have its source code: set a breakpoint, let the program hit it, and read its registers and memory at that moment. Getting a first session going takes a few minutes. Making that session repeatable, so tomorrow’s run starts exactly where today’s did, uses command-line options the project’s own command-line page never mentions. This guide covers both, from the current release.

![x64dbg: open-source Windows debugger, beside dark clockwork gears held still by a single orange pin.](https://www.darknet.org.uk/wp-content/uploads/2026/11/x64dbg-open-source-windows-debugger-1024x576.webp)

## What is x64dbg?

The README calls it “an open-source binary debugger for Windows, aimed at malware analysis and reverse engineering of executables you do not have the source code for”, with a plugin system for adding your own features. Where a disassembler such as Ghidra reads a program at rest, a debugger runs it and stops it where you choose, which is how you see the values a static listing can only guess at: the key a sample decrypts its strings with, the path it is about to write, the branch a licence check really takes.

Advertisement

Its licence is the GPL v3 with one change, marked at the top of the file as “THIS DOCUMENT HAS BEEN MODIFIED”: an added paragraph says plugins loaded through x64dbg’s plugin interface are not covered and may be distributed under their own terms. GitHub’s licence detection, accordingly, does not recognise it as a standard licence.

The project is active. The current release, 2026.05.27, followed April’s 2026.04.20, and commits were still landing on the development branch in November 2026. It is a Windows debugger. The release notes describe the first “pre-alpha pieces” of a Linux debugger, explicitly not a polished port, and the README’s instructions are for Windows only.

## x32dbg, x64dbg or x96dbg: which one to run

Pick the one that matches the program you are debugging. The README’s instructions are to run `x32\x32dbg.exe` for a 32-bit executable and `x64\x64dbg.exe` for a 64-bit one. `x96dbg.exe` is a launcher: run it if you are unsure and choose the architecture there, and optionally use it to register a shell extension and add desktop shortcuts. “x64dbg” is the name of the whole project as well as of the 64-bit program, which is where the confusion starts.

## How to download and install x64dbg

There is no installer. Each release is a snapshot zip, and the README’s whole installation step is to extract it “in a location your user has write access to”, not somewhere like `Program Files`. The 2026.05.27 file on [the GitHub release page](https://github.com/x64dbg/x64dbg/releases/tag/2026.05.27) is `snapshot_2026-05-27_12-11.zip`, 31,526,833 bytes, and its published SHA-256 is:

d41966dfc5b435a372798245300ca0ab7bb8e48bdbf48512c6fb20fcca427697

|  |  |
| --- | --- |
| 1 | d41966dfc5b435a372798245300ca0ab7bb8e48bdbf48512c6fb20fcca427697 |

Check it in PowerShell before you extract it:

Get-FileHash .\snapshot\_2026-05-27\_12-11.zip -Algorithm SHA256

|  |  |
| --- | --- |
| 1 | Get-FileHash .\snapshot\_2026-05-27\_12-11.zip -Algorithm SHA256 |

Inside the zip everything sits under a `release` folder: `x96dbg.exe` at the top, and `x32` and `x64` folders, each with its debugger, its DLLs and one more program, `headless.exe`, which comes up below. The release page also carries a symbols zip and plugin SDK downloads, which you do not need to start debugging.

Advertisement

Windows Defender raised nothing on this PC when I unpacked the 2026.05.27 snapshot and ran it. That has not always held: the project withdrew its 2025.06.30 snapshot over “a signing issue causing a Windows Defender false positive”, among other problems, and replaced it. If Defender does flag a snapshot, check the zip’s digest against the release page before you allow anything.

## How to use x64dbg: a first session

You need a program you are entitled to take apart. I used `WinHelloCPP.exe`, the small Windows program that Ghidra ships among the exercise files for its own class, because a static reading in Ghidra had already found its `WinMain` at `004014E0`, without a name, and a debugger can confirm that on the running program. It is a 32-bit program, so x32dbg’s build is the right one. If you want to follow along, Ghidra 12.2 has it among its class exercise files, in `docs\GhidraClass\ExerciseFiles` under `WinhelloCPP`; with any other program, the addresses below will be different, but the steps are the same.

The command-line page documents four ways to start: a file to debug, the same file with a command line, the file with a command line and a current directory, or `-p` with a process ID to attach to something already running. So `x32dbg.exe C:\samples\WinHelloCPP.exe` opens the program under the debugger. It does not start at the program’s own code. The first stop is the system breakpoint, inside Windows’ loader in `ntdll`, before the program’s code has run. The next is the entry breakpoint at the address the file’s header gives as its entry point, which in a Visual C++ program is runtime start-up code, not yours. Your own code starts further on, which is why the address from Ghidra matters.

Rather than click through that, I wrote the session as a script and ran it twice: through the console build, which prints everything as text, and then in the x32dbg window itself. Both runs are below. To follow along, put `WinHelloCPP.exe` and the script in one folder, `C:\samples` in the commands here.

x64dbg scripts are its own debugger commands, one per line. This is the whole of it, saved as `first-session.txt`:

// first-session.txt: a replayable x32dbg start-up for WinHelloCPP.exe
log "script start: stopped at {cip}"
bp 004014e0
run
log "entry point: eip={eip}"
run
log "WinMain (FUN\_004014e0): eip={eip}"
log " hInstance = {[esp+4]}"
log " hPrevInstance = {[esp+8]}"
log " lpCmdLine = {[esp+c]} -> {s:[esp+c]}"
log " nShowCmd = {[esp+10]}"
log " next: {i:cip}"
sti
log "after one step: eip={eip} next: {i:cip}"
StopDebug

|  |  |
| --- | --- |
| 1  2  3  4  5  6  7  8  9  10  11  12  13  14  15 | // first-session.txt: a replayable x32dbg start-up for WinHelloCPP.exe  log "script start: stopped at {cip}"  bp 004014e0  run  log "entry point: eip={eip}"  run  log "WinMain (FUN\_004014e0): eip={eip}"  log "  hInstance = {[esp+4]}"  log "  hPrevInstance = {[esp+8]}"  log "  lpCmdLine = {[esp+c]} -> {s:[esp+c]}"  log "  nShowCmd = {[esp+10]}"  log "  next: {i:cip}"  sti  log "after one step: eip={eip}  next: {i:cip}"  StopDebug |

`bp` sets a software breakpoint, `run` continues until the next st...