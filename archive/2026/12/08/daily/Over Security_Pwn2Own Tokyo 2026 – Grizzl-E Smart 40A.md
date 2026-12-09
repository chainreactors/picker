---
title: Pwn2Own Tokyo 2026 – Grizzl-E Smart 40A
url: https://blog.compass-security.com/2026/12/pwn2own-tokyo-2026-grizzl-e-smart-40a/
source: Over Security
date: 2026-12-08
fetch_date: 2026-12-09T13:51:12.263418
---

# Pwn2Own Tokyo 2026 – Grizzl-E Smart 40A

## [Compass Security Blog](https://blog.compass-security.com "Compass Security Blog — Offensive Defense")

### Offensive Defense

* [Home](https://blog.compass-security.com/)
* [Archive](https://blog.compass-security.com/archive/)
* [Contact](https://blog.compass-security.com/contact/)
* [Newsletter](https://blog.compass-security.com/mailing-list-tigerinfo/)

* [Home](https://blog.compass-security.com/)
* [Archive](https://blog.compass-security.com/archive/)
* [Contact](https://blog.compass-security.com/contact/)
* [Newsletter](https://blog.compass-security.com/mailing-list-tigerinfo/)

# [Pwn2Own Tokyo 2026 – Grizzl-E Smart 40A](https://blog.compass-security.com/2026/12/pwn2own-tokyo-2026-grizzl-e-smart-40a/ "Pwn2Own Tokyo 2026 – Grizzl-E Smart 40A")

[December 8, 2026](https://blog.compass-security.com/2026/12/pwn2own-tokyo-2026-grizzl-e-smart-40a/ "Pwn2Own Tokyo 2026 – Grizzl-E Smart 40A")
 /
[Yves Bieri](https://blog.compass-security.com/author/ybieri/)
 /
[0 Comments](https://blog.compass-security.com/2026/12/pwn2own-tokyo-2026-grizzl-e-smart-40a/#respond)

## Overview

In the previous post [Pwn2Own Tokyo 2026 – Alpine iLX-F511](https://blog.compass-security.com/2026/11/pwn2own-tokyo-2026-alpine-ilx-f511/), we covered our exploit against the Alpine IVI. Here, we look at the Grizzl-E Smart 40A charger, which we targeted for Pwn2Own Automotive 2026 in Tokyo. The latest available firmware at the time of our research and the competition was GWM-07.029.1-03\_GCW-10.22-05.7.

Out of the box, the charger broadcasts its own Wi-Fi network and hosts a small local web server. To set it up, one creates an account in the manufacturer’s mobile app, connects the phone to the charger’s Wi-Fi, and uses the app to provide the charger with home Wi-Fi credentials so it can reach the Internet. From then on, the app talks to a cloud server, and the cloud server relays commands to the charger over a persistent WebSocket connection that the charger keeps open. Through this channel, users can set a charging schedule, change the maximum current, and so on. Users who’d rather not use the mobile app can instead point a PC at the charger’s Wi-Fi and configure it directly through the local web server. This local interface not only exposes the Wi-Fi setup, but also allows changing the charger’s Wi-Fi password and downloading logs.

## Analysis

When analyzing a hardware target for Pwn2Own, it’s always a priority to obtain its firmware. United Chargers does not provide an official Grizzl-E firmware download on their website. Thus, we looked at the firmware update mechanism in the mobile app. The app showed that an update was available, and we didn’t want to waste this chance to either get the backend URL to download the firmware ourselves or to capture the transmitted bytes. So, we started to analyze how the mobile app communicates with the charger.

When the user performs an action in the app, the app sends a message to a cloud server. That cloud server holds open a persistent WebSocket connection to the charger and acts as an Open Charge Point Protocol (OCPP) backend, translating app actions into OCPP messages that get pushed down the WebSocket. OCPP itself is the open standard for communication in the EV charging industry. Because the protocol is open and the Grizzl-E Smart was originally designed to interoperate with third-party apps and backends, the local web server also exposes a setting to point the charger at a different OCPP backend entirely.

To analyze the exact messages sent from the backend to the charger, we decided to MitM the WebSocket connection using mitmproxy and DNS redirection. Luckily for us, the charger does not verify the certificate, so we could intercept the WebSocket messages. Triggering a firmware update from the mobile app produced the following OCPP message from the backend to the charger. OCPP frames follow a `[MessageTypeId, UniqueId, Action, Payload]` structure; the payload here carries the firmware location:

```
[2,"3d0a3194-9301-4e9d-bd86-301ecb69648a","UpdateFirmware",{"location":"<IP>/files/GWM-07.029-03_GCW-10.22-05.7.bin","retrieveDate":"2025-10-30T17:03:24.564Z"}]
```

The location field had no scheme, so we assumed HTTP(S) and curled it, which timed out. A quick nmap scan of the same host showed an FTP service available instead. The URL contained no credentials, so we tried anonymous FTP login and to our surprise, got straight in. This way, we got our hands on the charger’s firmware.

The Grizzl-E firmware is based on ESP-IDF version 4.4.4 ([link](https://github.com/espressif/esp-idf/tree/v4.4.4)).

```
$ file GWM-07.029.1-03_GCW-10.22-05.7.bin
GWM-07.029.1-03_GCW-10.22-05.7.bin: ESP-IDF application image for ESP32, project name: "GrizzlyEsp", version 159d3c3-dirty, compiled on Jul  9 2025 09:22:05, IDF version: v4.4.4-dirty, entry address: 0x400814F4
```

We can thus use `esptool` on the firmware to retrieve some information:

```
$ esptool.py image-info GWM-07.029.1-03_GCW-10.22-05.7.bin
[CUT BY COMPASS]

Application Information
=======================
Project name: GrizzlyEsp
App version: 159d3c3-dirty
Compile time: Jul  9 2025 09:22:05
ELF file SHA256: ec275befa4a2eaa1f584db20f65ff16e4bca2ee7cfac9242de0af0651a178dde
ESP-IDF: v4.4.4-dirty
Minimal eFuse block revision: 0.0
Maximal eFuse block revision: 0.0
Secure version: 0
```

The ESP32 uses the Xtensa instruction set, which Ghidra supports out of the box. Now, if you just open the firmware in Ghidra without any extra steps, you are going to have a bad time analyzing it. Unlike PE or ELF files, ESP32 firmware has no header describing its memory layout. That layout is documented in the chip’s datasheet, and Espressif has helpfully captured it as System View Description (SVD) files (https://github.com/espressif/svd/tree/main/svd). A Ghidra plugin, SVD-Loader-Ghidra (https://github.com/leveldown-security/SVD-Loader-Ghidra), loads those files and imports the peripheral structs and memory map, so register accesses decompile as GPIO.out instead of raw addresses. It also helps to import known ESP32 ROM function names from this gist ([link](https://gist.github.com/jmswrnr/3095b39f8b1f3631489a5db75a275875)). This write-up by jmswrnr covers the full Ghidra setup and was very helpful: [link](https://jmswrnr.com/blog/hacking-a-smart-home-device#ghidra-setup). Even with all this in place, reversing Xtensa is not really fun. Telling OS code apart from custom code is tedious, and strings and function calls hide behind layers of indirection that take time to untangle.

Nevertheless, after some time we found the web server function handlers:

[![](https://blog.compass-security.com/wp-content/uploads/2026/06/image-15.png)](https://blog.compass-security.com/wp-content/uploads/2026/06/image-15.png)

## Vulnerability

Did you spot the vulnerability? Maybe you missed it because we ranted a bit about how annoying it is to reverse Xtensa. We didn’t have it 100% confirmed yet, but before diving deeper into the firmware, there was something we had to test.

Recall that the Grizzl-E charger allows changing the OCPP backend. Looking at the HTTP POST request that sets the backend, it turned out that the URL can be changed to any arbitrary host, with no credentials required.

The HTTP request to change the backend:

```
POST /ocpp HTTP/1.1
Host: 10.0.0.12
Content-Length: 101
Accept-Language: en-US,en;q=0.9
User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36
Content-Type: application/x-www-form-urlencoded
Accept: */*
Origin: http://10.0.0.12
Referer: http://10.0.0.12/
Accept-Encoding: gzip, deflate, br
Connection: keep-alive

"ocppUrl=wss%3A%2F%2F10.0.0.43%2Focpp1.6%3Fstation%3D&authKey=0123456789abcdef0123&stationId=Compass"
```

The HTTP response:

```
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 0
```

The latest firmware added a password prompt before configuration changes to the OCPP backend setting. But a look at the JavaScript sho...