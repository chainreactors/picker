---
title: Linux Kernel All Supported Versions -- Korina Ethernet Media-Check Timer Non-Synchronous Delete on Close
url: https://seclists.org/fulldisclosure/2026/Dec/81
source: Full Disclosure
date: 2026-12-28
fetch_date: 2026-12-29T09:00:09.552265
---

# Linux Kernel All Supported Versions -- Korina Ethernet Media-Check Timer Non-Synchronous Delete on Close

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

[![Previous](/images/left-icon-16x16.png)](80)
[By Date](date.html#81)
[![Next](/images/right-icon-16x16.png)](82)

[![Previous](/images/left-icon-16x16.png)](80)
[By Thread](index.html#81)
[![Next](/images/right-icon-16x16.png)](82)

![](/shared/images/nst-icons.svg#search)

# Linux Kernel All Supported Versions -- Korina Ethernet Media-Check Timer Non-Synchronous Delete on Close

---

*From*: Daniel Owens via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Fri, 25 Dec 2026 00:35:41 +0000

---

```
The Linux kernel's -- versions 6.1.0<=6.1.196, 6.6.0<=6.6.166, 6.12.0<=6.12.123, 6.18.0<=6.18.71, 7.3.0<=7.3.11, and
7.4.0 -- Korina Ethernet driver's `korina_close()` routine deletes its own `media_check_timer` with the asynchronous
delete primitive (`del_timer()` on 6.1.y/6.6.y/6.12.y, renamed `timer_delete()` in 6.15 and beyond, including 6.18.y,
7.3.y, and 7.4.y) on its teardown path, immediately followed in the same function by the synchronous
`cancel_work_sync(&lp->restart_task)` for a sibling work item, demonstrating that the synchronous idiom was known but
not used for this timer.

Impact
A media-check timer callback (`korina_poll_media()`) already dispatched to the timer softirq when `korina_close()` runs
may still be executing, or about to execute, when the non-synchronous delete returns.  Since `korina_poll_media()`
dereferences `lp->phy_dev` and `lp->dev` and re-arms `&lp->media_check_timer` via `mod_timer()`, a concurrent or
re-armed callback can run against freed `korina_private` / `net_device` memory if the device is unbound or unloaded
immediately after `korina_close()` completes.  Importantly, Korina is a MIPS-platform embedded Ethernet controller for
MikroTik RouterBOARD 500 / IDT RC32434 reference hardware (`depends on MIKROTIK_RB532 || COMPILE_TEST` in Kconfig) and
exploitation requires physical or logical control sufficient to trigger a rapid interface down/up or device-unbind
cycle on that platform (particularly on Symmetric Multiprocessing (SMP) or preemptible builds).

Examples
Sample Code
`korina_close()` deletes its own `media_check_timer` with the asynchronous primitive, then proceeds to disable
interrupts, abort in-flight Direct Memory Access (DMA), disable NAPI, synchronously cancel a different work item, free
the descriptor rings, and release both interrupt lines -- without waiting for an in-flight `korina_poll_media()`
callback to drain or preventing it from re-arming the timer.

```c
static int korina_close(struct net_device *dev)
{
                struct korina_private *lp = netdev_priv(dev);
                u32 tmp;

                del_timer(&lp->media_check_timer);

                disable_irq(lp->rx_irq);
                disable_irq(lp->tx_irq);
                korina_abort_tx(dev);
                ...
                korina_abort_rx(dev);
                ...
                napi_disable(&lp->napi);
                cancel_work_sync(&lp->restart_task);
                korina_free_ring(dev);
                free_irq(lp->rx_irq, dev);
                free_irq(lp->tx_irq, dev);
                return 0;
}
```
Snippet from `drivers/net/ethernet/korina.c`, where it is identical across all tracked versions other than `del_timer`
being renamed `timer_delete` -- `cancel_work_sync` sits five lines below the non-synchronous timer delete, in the same
function, demonstrating the asymmetry is an omission rather than a deliberate choice

Dynamic Testing
Korina is a MIPS-platform driver, which was not available for testing, so the below demonstrates the underlying
timer-API race that the use-after-free relies on, via the generic kernel property.  To do this, testing called the real
`timer_setup()`, `mod_timer()`, and `del_timer()`/`timer_delete()` primitives that `korina.c` calls -- giving a timer
callback a fifty-millisecond busy wait (`mdelay`, valid in softirq context) to widen its in-flight window -- while the
main thread called the real non-synchronous delete against it, demonstrating the issue.

```text
DEMO_TIMER: del_timer() returned 0 (0 == the timer was not pending because it was already executing/had already fired
-- del_timer_sync() / timer_delete_sync() is the only primitive that guarantees the callback has fully drained before
returning)
```
`del_timer()` / `timer_delete()` returning `0` for a timer that has already started running demonstrates the exact
non-synchronous delete behaviour this race depends on: the primitive does not provide any guarantee that the callback
has finished executing before the caller proceeds with teardown

Suggested Fix
Replace `del_timer(&lp->media_check_timer)` (`timer_delete(...)` on 6.18.y/7.3.y/7.4.y) with
`del_timer_sync(&lp->media_check_timer)` (`timer_delete_sync(...)` on 6.18.y/7.3.y/7.4.y) in `korina_close()`,
mirroring the synchronous idiom the function already applies to `restart_task`, so that any running media-check
callback drains completely and cannot re-arm the timer during teardown.
_______________________________________________
Sent through the Full Disclosure mailing list
https://nmap.org/mailman/listinfo/fulldisclosure
Web Archives & RSS: https://seclists.org/fulldisclosure/
```

---

[![Previous](/images/left-icon-16x16.png)](80)
[By Date](date.html#81)
[![Next](/images/right-icon-16x16.png)](82)

[![Previous](/images/left-icon-16x16.png)](80)
[By Thread](index.html#81)
[![Next](/images/right-icon-16x16.png)](82)

### Current thread:

* **Linux Kernel All Supported Versions -- Korina Ethernet Media-Check Timer Non-Synchronous Delete on Close** *Daniel Owens via Fulldisclosure (Dec 27)*

![](/shared/images/nst-icons.svg#search)

## [Nmap Security Scanner](https://nmap.org/)

* [Ref Guide](https://nmap.org/book/man.html)* [Install Guide](https://nmap.org/book/install.html)* [Docs](https://nmap.org/docs.html)* [Download](https://nmap.org/download.html)* [Nmap OEM](https://nmap.org/oem/)

## [Npcap packet capture](https://npcap.com/)

* [User's Guide](https://npcap.com/guide/)* [API docs](https://npcap.com/guide/npcap-devguide.html#npcap-api)* [Download](https://npcap.com/#download)* [Npcap OEM](https://npcap.com/oem/)

## [Security Lists](https://seclists.org/)

* [Nmap Announce](https://seclists.org/nmap-announce/)* [Nmap Dev](https://seclists.org/nmap-dev/)* [Full Disclosure](https://seclists.org/fulldisclosure/)* [Open Source Security](https://seclists.org/oss-sec/)* [BreachExchange](https://seclists.org/dataloss/)

## [Security Tools](https://sectools.org)

* [Vuln scanners](https://sectools.org/tag/vuln-scanners/)* [Password audit](https://sectools.org/tag/pass-audit/)* [Web scanners](https://sectools.org/tag/web-scanners/)* [Wireless](https://sectools.org/tag/wireless/)* [Exploitation](https://sectools.org/tag/sploits/)

## [About](https://insecure.org/)

* [About/Contact](https://insecure.org/fyodor/)* [Privacy](https://insecure.org/privacy.html)* [Advertising](https://insecure.org/advertising.html)* [Nmap Public Source License](https://nmap.org/npsl/)

[![](/shared/images/nst-icons.svg#twitter)](https://twitter.com/nmap "Visit us on Twitter")
[![](/shared/images/nst-icons.svg#facebook)](https://facebook.com/nmap "Visit us on Facebook")
[![](/shared/images/nst-icons.svg#github)](https://github.com/nmap/ "Visit us on Github")
[![](/shared/images/nst-icons.svg#reddit)](https://reddit.com/r/nmap/ "Discuss Nmap on Reddit")