---
title: How to fit a Truck In a Box
url: http://blog.quarkslab.com/how-to-fit-a-truck-in-a-box.html
source: Quarkslab's blog
date: 2026-11-30
fetch_date: 2026-12-01T18:15:52.491388
---

# How to fit a Truck In a Box

[Quarkslab's blog](./index.html)

##### [Quarkslab's blog](./index.html)

---

* [Categories](./categories.html)
* [Tags](./tags.html)
* [Authors](./authors.html)

---

* [Quarkslab](https://www.quarkslab.com/)
* [linkedin](https://linkedin.com/company/quarkslab)
* [X](https://x.com/quarkslab)
* [mastodon](https://infosec.exchange/%40quarkslab)
* [bluesky](https://bsky.app/profile/quarkslab.bsky.social)
* [github](https://github.com/quarkslab)

---

* Toggle theme

  + Light
  + Dark

* #### Table of contents
* + [Introduction](#introduction "Introduction")
  + [Device Acquisition and Preparation](#device-acquisition-and-preparation "Device Acquisition and Preparation")
    - [Ordering](#ordering "Ordering")
    - [Receiving and unboxing](#receiving-and-unboxing "Receiving and unboxing")
    - [Manufacturer documentation](#manufacturer-documentation "Manufacturer documentation")
  + [Building the frame](#building-the-frame_1 "Building the frame")
    - [Adaptive/custom pieces](#adaptivecustom-pieces "Adaptive/custom pieces")
  + [Assembly](#assembly_1 "Assembly")
    - [First floor](#first-floor "First floor")
    - [Second floor](#second-floor "Second floor")
    - [Third floor](#third-floor "Third floor")
    - [Front side](#front-side "Front side")
    - [Left and right sides](#left-and-right-sides "Left and right sides")
  + [First power-up](#first-power-up_1 "First power-up")
  + [Conclusion](#conclusion "Conclusion")

# [How to fit a Truck In a Box](./how-to-fit-a-truck-in-a-box.html "Permalink to How to fit a Truck In a Box")

Posted
Tue 01 December 2026

Author
[Julien Rakotomalala](./author/julien-rakotomalala.html)

Category
[Automotive](./category/automotive.html)

Tags
[hardware](./tag/hardware.html),
[automotive](./tag/automotive.html),
[truck](./tag/truck.html),
[embedded-device](./tag/embedded-device.html),
[ECU](./tag/ecu.html),
[Renault](./tag/renault.html),
[T480](./tag/t480.html),
[2026](./tag/2026.html)

---

In this article, we explain how I built a more or less transportable test bench of an European truck.

---

Remember me ? Two years ago, I published an article on [How I built a Car In a Box](https://blog.quarkslab.com/how-i-built-a-car-in-a-box.html). Well, I went bigger:

[![](resources/2026-12-01_how-to-fit-a-truck-into-a-box/bench_pres.jpg)](resources/2026-12-01_how-to-fit-a-truck-into-a-box/bench_pres.jpg)

## Introduction

Like cars, trucks are becoming smarter. They are full of sensors gathering information for various purposes, connected to several ECUs (Electronic Control Units) that compute inputs and, ultimately, act on actuators. This system has existed for years, and the number of domains to which it applies is expanding day by day. These vehicles are also connected to the outside world (telematics, remote diagnostics, over-the-air updates), which widens the attack surface. In Europe, regulations such as **UN R155** require manufacturers to take cybersecurity into account.

So why a truck? This work started with a customer request, but there are other good reasons to look at trucks. Some ECUs of interest do not exist on a car, such as the tachograph, a regulated device that records driving and rest times. Connectivity, fleet management features or remote services also add a different kind of exposure.

Like the [VAGBox](https://blog.quarkslab.com/how-i-built-a-car-in-a-box.html), the goal is simple: gather as many truck ECUs as possible on a single bench. This way, we do not need to keep a whole truck on site. A car is already bulky, and a truck is even more so.

## Device Acquisition and Preparation

The **TruckBox** is made from a 2023 Renault Trucks T480. Renault Trucks has been part of the Volvo Group since 2001, and the two brands share a lot of technology. Trucks such as the Volvo FH or the Renault T High are built on closely related electrical and electronic architectures, which makes the ECUs found on this bench relevant to a wide range of vehicles on European roads.

The client provided a list of mandatory ECUs to include on the test bench, plus a few optional ones. In the end, we fitted all of them. This makes the TruckBox much more complex than the VAGBox: it carries 20 ECUs, compared to 7 on the VAGBox.

Here is the complete list:

ECU type | Description || VMCU | Vehicle Master Control Unit |
| EBS | Electronic Braking System |
| ECM4 | Engine Control Module |
| CCIOM | Centre Chassis I/O Module |
| DDM | Driver Door Module |
| DACU3 | Driver Assistance Control Unit |
| LPOS | Lane Position Object Sensor & FLS (Forward Looking Sensor) |
| TCO | Tachograph |
| APM | Air Product Management |
| SCIM | Safety Cabin Interface Module |
| TECU | Transmission Electronic Control Unit |
| AECU | Anti-theft Electronic Control Unit |
| TGW3 | Telematic Gateway |
| HMIIOM | Human-Machine Interface Input/Output Module |
| IVI | In-Vehicle Infotainment |
| IC | Instrument Cluster |
| VS | Video Switch |
| CCM | Climate Control Module |
| BBM | Body Builder Module |
| SAS | Steering Angle Sensor |

These are the main ECUs found in a truck. Some are related to the powertrain (ECM4, TECU, APM), some to driver assistance systems (DACU3), others handle vehicle security (VS, TGW3, SCIM), and some are for driver comfort (IVI, IC).

### Ordering

The device acquisition methodology is the same as before. There are two options:

* From manufacturers: this solution is the most expensive and ECUs need to be manually calibrated with OEM tools that we do not have.
* From the Internet: this method offers the benefit of choosing from a wide range of vehicles.

Again, we chose the second option (I love scrapyards :D), and here is our donor truck:

[![](resources/2026-12-01_how-to-fit-a-truck-into-a-box/camion.jpg)](resources/2026-12-01_how-to-fit-a-truck-into-a-box/camion.jpg)

[BAS parts](www.basparts.com) is specialized in European heavy vehicle components, and its parts are grouped by vehicle, which allows to get ECUs from the same truck. However, the ECUs are second-hand and most of the time come from accident-damaged vehicles. There is no guarantee that you will receive a working ECU, nor the matching connector.

**Reminder**: Most ECUs are paired to a specific vehicle. In practice, this means they store the VIN of the truck they were originally installed in, along with calibration data, cryptographic keys and sometimes a configuration specific to the vehicle's options. If you mix ECUs coming from different trucks, they may refuse to communicate with each other, throw mismatch errors or simply stay in a degraded mode. To avoid this, make sure to order all your ECUs from the same vehicle. It will save you a lot of time during the integration.

In addition to the ECUs, other parts such as the cabin wiring harness, the steering column stalks, and some dashboard components were purchased. Since some ECUs receive commands directly from the driver through these controls, using the original parts means they do not have to be simulated later. Overall, the cost of the setup was a few thousand euros.

### Receiving and unboxing

[![](resources/2026-12-01_how-to-fit-a-truck-into-a-box/parcel_merge.jpeg)](resources/2026-12-01_how-to-fit-a-truck-into-a-box/parcel_merge.jpeg)

That is a 180 kg parcel!

**BAS Parts** dismantled the requested components asked for directly from the truck, so some of them are still attached to heavy parts. The TECU comes mounted on the mechanical gear shift unit, and the APM is part of the air product management module. We also received accessory parts such as the steering column and several plastic trim pieces. Add the weight of the pallets themselves, and the total adds up quickly.

So, the first day was dedicated to inventory. The next couple of days were spent dealing with the cable spaghetti (the wiring harness). The goal was simple: find the ECU connectors and identify the relationships between ECUs (CAN, LIN, power supply, grounds, etc.). Unfortunately, the harness only covered the cabin, so improvisat...