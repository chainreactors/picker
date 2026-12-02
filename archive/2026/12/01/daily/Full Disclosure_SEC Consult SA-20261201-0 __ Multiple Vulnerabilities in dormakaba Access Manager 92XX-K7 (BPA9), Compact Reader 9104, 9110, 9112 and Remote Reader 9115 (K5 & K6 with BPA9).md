---
title: SEC Consult SA-20261201-0 :: Multiple Vulnerabilities in dormakaba Access Manager 92XX-K7 (BPA9), Compact Reader 9104, 9110, 9112 and Remote Reader 9115 (K5 & K6 with BPA9)
url: https://seclists.org/fulldisclosure/2026/Dec/13
source: Full Disclosure
date: 2026-12-01
fetch_date: 2026-12-02T23:31:57.074067
---

# SEC Consult SA-20261201-0 :: Multiple Vulnerabilities in dormakaba Access Manager 92XX-K7 (BPA9), Compact Reader 9104, 9110, 9112 and Remote Reader 9115 (K5 & K6 with BPA9)

[![](/shared/images/nst-icons.svg#menu)](#menu)
![](/shared/images/nst-icons.svg#close)
[![Home page logo](/images/sitelogo.png)](/)

[Nmap.org](https://nmap.org/)
[Npcap.com](https://npcap.com/)
[Seclists.org](https://seclists.org/)
[Sectools.org](https://sectools.org)
[Insecure.org](https://insecure.org/)

![](/shared/images/nst-icons.svg#search)

[![fulldisclosure logo](/images/fulldisclosure-logo.png)](/fulldisclosure/)

## [Full Disclosure](/fulldisclosure/) mailing list archives

[![Previous](/images/left-icon-16x16.png)](12)
[By Date](date.html#13)
![Next](/images/right-icon-16x16.png)

[![Previous](/images/left-icon-16x16.png)](12)
[By Thread](index.html#13)
![Next](/images/right-icon-16x16.png)

![](/shared/images/nst-icons.svg#search)

# SEC Consult SA-20261201-0 :: Multiple Vulnerabilities in dormakaba Access Manager 92XX-K7 (BPA9), Compact Reader 9104, 9110, 9112 and Remote Reader 9115 (K5 & K6 with BPA9)

---

*From*: SEC Consult Vulnerability Lab via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Tue, 1 Dec 2026 09:55:00 +0000

---

```
SEC Consult Vulnerability Lab Security Advisory < 20261201-0 >
=======================================================================
              title: Multiple Vulnerabilities
           products: dormakaba Access Manager 92XX-K7 (BPA9)
                     dormakaba Compact Reader 9104, 9110, 9112
                     dormakaba Remote Reader 9115 (K5 & K6 with BPA9)
 vulnerable version: See vulnerable version section below
      fixed version: See solution section below
         CVE number: CVE-2026-96426, CVE-2026-96427
             impact: Medium
           homepage:https://www.dormakaba.com/
              found: 2026-02-26
                 by: Stefan Schweighofer (Office Vienna)
                     SEC Consult Vulnerability Lab

                     An integrated part of SEC Consult, an Atos business
                     Europe | Asia

                     https://www.sec-consult.com

=======================================================================

Vendor description:
-------------------
"Today's dormakaba is the result of the merger between two
well-established brands – DORMA and Kaba, both known for
their expertise in access solutions. [...]"

Source:https://www.dormakabagroup.com/en/about-us

Business recommendation:
------------------------
The vendor provides detailed mitigation information in their security
advisory depending on the affected device:
https://www.dormakabagroup.com/en/security-advisories

SEC Consult highly recommends to perform a thorough security review of the
product conducted by security professionals to identify and resolve potential
further security issues.

Vulnerability overview/description:
-----------------------------------
1) dormakaba Access Manager 9230-K7 - RS-485 Replay Attack (CVE-2026-96426)
CVSS:4.0/AV:P/AC:L/AT:P/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:H/SA:N (5.6 Medium)

In the deployed device configuration, which consisted of a dormakaba
Access Manager 9230-K7 and a dormakaba Compact Reader 9110-K5 device, it was
possible to sniff and replay the packets that are responsible for opening
a specific door. Packet authentication or other replay protection mechanisms
are not in place, which enables an attacker to sniff a successful door opening
process once and then replay it at a later point to open the door again.

2) dormakaba Compact Reader 9110-K5 - Unprotected BDM Interface (CVE-2026-96427)
CVSS:4.0/AV:P/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N (6.8 Medium)

Background Debug Mode (BDM) is a debugging interface mainly found on
Freescale Semiconductor microcontrollers. In the dormakaba Compact Reader
9110-K5 device this BDM interface is not locked for the main MCF51AC256B
microcontroller of the system. This enables an attacker with physical access
to a compact reader device to read its firmware or debug the running code.

Proof of concept:
-----------------
1) dormakaba Access Manager 9230-K7 - RS-485 Replay Attack (CVE-2026-96426)
For a successful attack an attacker needs physical access to the RS-485 bus,
either by finding an exposed RS-485 cable or dismounting a compact reader at
an exposed location. By using a USB to RS-485 converter the RS-485 bus can be
sniffed, via the following parameters:
* Baud rate: 19200
* Parity: Even
* Bits: 7
* Stopbits: 1

During an idle state the HEX pattern "04044040424205" is continuously
exchanged. In the tested configuration, a valid door opening process was
always indicated by a request starting with the HEX pattern "021B".
For a successful attack only the first packet starting with the "021B" bytes
had to be replayed on the RS-485 bus. The following python script can be used
to open a door once again, though multiple executions (e.g. 10 replays) were
necessary to open the door reliably in our test setup.

import serial
import serial.rs485
import time

def main():
    port = '/dev/ttyACM1'
    baudrate = 19200
    timeout = 1

    try:
        with serial.Serial(port, baudrate, parity=serial.PARITY_EVEN, timeout=timeout, bytesize=serial.SEVENBITS,
stopbits=serial.STOPBITS_ONE) as ser:
        print(f"Try unlock on {port} at {baudrate} baud...")
        ser.write(b'\x02\x1b[...]\x04')
    except serial.SerialException as e:
        print(f"Error: {e}")

if __name__ == '__main__':
    main()

2) dormakaba Compact Reader 9110-K5 - Unprotected BDM Interface (CVE-2026-96427)
In order to access the BDM interface of the MCF51AC256B microcontroller it
is necessary to open up the housing of the Compact Reader 9110-K5 device.
Once the MCF51AC256B chip is exposed, it is possible to either directly solder
to the relevant pins on the chip or use a PCBite-kit to make the necessary
connections. For the BDM interface the following pins are used:
* GND
* VDD
* RESET
* BKGD

The locations on the PCB can be seen in figure 1 below:

[figure_1_pins]

The PCBite-kit setup is shown in figure 2. The RESET pin (PIN 3) was covered by a
capacitor, but is still reachable without any other modifications to the device.

[figure_2_PCBite]

The PEmicro MULTILINK UNIVERSAL FX Debugger was used to connect to the BDM
interface via the Codewarrior (Version 11.5.0) debugging software from NXP.
In the debugging software it is then possible to create a flash readout task,
that reads out the deployed firmware of the MCF51AC256B microcontroller.
The dumping task then saves the flash region 0x00000000 - 0x0003FFFF to disk.
The result of the dumping task can be seen in figure 3 below:

[figure_3_Codewarrior]

Vulnerable / tested versions:
-----------------------------
The following versions have been tested:
* dormakaba Access Manager 9230-K7: V1.2|BLIB|05.01RB_
* dormakaba Compact Reader 9110-K5: BRCC01.13RA_

According to the vendor, the following products and versions are affected:
* dormakaba Access Manager 92XX-K7
  * Firmware <= 680-07-XK00 with BPA9 communication protocol

* dormakaba Compact Reader 9104, 9110, 9112 & Remote Reader 9115, Gen K5 & K6
  * Firmware <= BRCC 01.13RA_ (9104, 9110)
  * Firmware <= BRPC 11.15RA_ (9112)
  * Firmware <= BRRC 01.15RA_ (9115)

Vendor contact timeline:
------------------------
2026-04-01: Contacting vendor through established channels / direct contacts.
2026-04-02: Vendor provides secure upload link
2026-04-03: Upload link does not work, requesting a different one.
            Received out of office response from vendor.
2026-04-05: Vendor provides new upload URL.
2026-04-13: Submitting advisory to vendor after holidays.
2026-05-08: Meeting with the vendor to discuss the current status.
2026-06-29: Meeting with the vendor to discuss the current status & affected versions.
2026-06-30: Submitting further versioning information to the vendor.
2026-07-29: Meeting with the vendor to discuss the current status.
2026-09-23: Internal CVSS calculation and CVE ID reservation. Sending the vendor
            the CVSS scores and CVE IDs.
2026-10-06: Meeting with the vendor to discuss the current status, C...