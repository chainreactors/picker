---
title: Linux Kernel All Supported Versions -- Denial of Service (DoS) via Unbounded Status-Polling Loops
url: https://seclists.org/fulldisclosure/2026/Dec/82
source: Full Disclosure
date: 2026-12-28
fetch_date: 2026-12-29T09:00:09.424000
---

# Linux Kernel All Supported Versions -- Denial of Service (DoS) via Unbounded Status-Polling Loops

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

[![Previous](/images/left-icon-16x16.png)](81)
[By Date](date.html#82)
[![Next](/images/right-icon-16x16.png)](83)

[![Previous](/images/left-icon-16x16.png)](81)
[By Thread](index.html#82)
[![Next](/images/right-icon-16x16.png)](83)

![](/shared/images/nst-icons.svg#search)

# Linux Kernel All Supported Versions -- Denial of Service (DoS) via Unbounded Status-Polling Loops

---

*From*: Daniel Owens via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Fri, 25 Dec 2026 01:18:33 +0000

---

```
The Linux kernel -- versions 6.1.0<=6.1.196, 6.6.0<=6.6.166, 6.12.0<=6.12.123, 6.18.0<=6.18.71, 7.3.0<=7.3.11, and
7.4.0 -- contains four driver sites that poll a peripheral-written status field inside a loop whose only exit condition
is the peripheral eventually clearing the field or disconnecting.

Impact
A peripheral that holds the polled status bit high indefinitely -- a malicious or malfunctioning Roccat input device,
Alauda media reader, or Freecom Universal Serial Bus (USB)-to-ATAPI bridge -- pins the calling kernel thread for the
lifetime of the attachment, since none of the four loops has any retry cap or timeout budget.  Because all four loops
sleep via `msleep()`, the calling task remains in `TASK_UNINTERRUPTIBLE` (`D`) state across each iteration: in the
Roccat drivers, this holds the per-device mutex across the unbounded sleep loop and leaves any user-space `sysfs` /
`ioctl` caller unkillable (even via `SIGKILL`) while the peripheral remains attached; in the USB storage drivers
(`alauda` and `freecom`), it stalls the per-device `usb-storage` control thread and SCSI command queue.  In all four
cases, holding the thread in `D` state past `kernel.hung_task_timeout_secs` (120 seconds by default) triggers kernel
hung-task warnings -- and escalates to a full kernel panic on systems configured with `kernel.hung_task_panic=1`.  This
is a locally reachable denial of service bounded only by how long the attacker-controlled peripheral continues
reporting BUSY.

Examples
Sample Code
`drivers/hid/hid-roccat-common.c`'s `roccat_common2_receive_control_status()` loops `do { msleep(50); ...; if (BUSY) {
msleep(500); continue; } ... } while (1)` without a retry counter; `drivers/hid/hid-roccat-kone.c`'s `kone_send()` uses
the same unbounded `do { msleep(50); ... } while (1)` pattern; `drivers/usb/storage/alauda.c`'s `alauda_init_media()`
loops `while (ready == 0) { msleep(20); ... }`; and `drivers/usb/storage/freecom.c`'s `freecom_transport()` loops
`while (fst->Status & FCM_STATUS_BUSY) { msleep(200); ... }`.  None of the four carries a retry cap or a time budget.

```c
static int roccat_common2_receive_control_status(struct usb_device *usb_dev)
{
                int retval;
                struct roccat_common2_control control;

                do {
                                msleep(50);
                                retval = roccat_common2_receive(usb_dev, ROCCAT_COMMON_COMMAND_CONTROL,
                                                                &control, sizeof(struct roccat_common2_control));
                                if (retval)
                                                return retval;
                                switch (control.value) {
                                case ROCCAT_COMMON_CONTROL_STATUS_OK:
                                                return 0;
                                case ROCCAT_COMMON_CONTROL_STATUS_BUSY:
                                                msleep(500);
                                                continue;             /* no retry counter -- loops as long as BUSY is
reported */
                                ...
                                }
                } while (1);
}
```
Code snippet from `drivers/hid/hid-roccat-common.c`, identical on all of the tracked versions, showing unbounded status
polling

```c
/* drivers/usb/storage/alauda.c -- alauda_init_media() */
while (ready == 0) {
                msleep(20);
                if (alauda_get_media_status(us, data) != USB_STOR_XFER_GOOD)
                                return USB_STOR_TRANSPORT_ERROR;
                if (data[0] & 0x10)
                                ready = 1;
}

/* drivers/usb/storage/freecom.c -- status-waiter inside freecom_transport() */
while (fst->Status & FCM_STATUS_BUSY) {
                US_DEBUGP("200ms Hardware busy\n");
                msleep(200);
                result = freecom_readdata(op, us, fst, sizeof(struct freecom_status));
                if (result != USB_STOR_XFER_GOOD)
                                return USB_STOR_TRANSPORT_ERROR;
                ...
}
```
Snippets from `drivers/usb/storage/alauda.c` and `drivers/usb/storage/freecom.c`, showing the same unbounded
status-polling pattern (`drivers/hid/hid-roccat-kone.c`'s `kone_send()` follows the identical `do { ... } while (1)`
loop structure)

Dynamic Testing
In the following, `roccat_common2_receive_control_status()` is called via its real caller
`roccat_common2_send_with_status()` (resolved via kprobe), with two kretprobes standing in for the real USB control
transfers that `roccat_common2_send()`/`roccat_common2_receive()` would otherwise make, forcing twelve consecutive
`ROCCAT_COMMON_CONTROL_STATUS_BUSY` replies before finally reporting success.

```text
F9_ROCCAT: calling the real roccat_common2_send_with_status() (which inlines the former
  roccat_common2_receive_control_status() polling loop) against a peripheral that reports BUSY on
  every poll -- forcing 12 consecutive BUSY replies to confirm the real loop has no retry cap
F9_ROCCAT_DONE: roccat_common2_send_with_status() returned 0 after 13 receive-side polls across
  6781 ms
```
Kernel log (`dmesg`) output showing thirteen real polls across 6,781 milliseconds -- almost exactly `12 * 500ms` (plus
`13 * 50ms`) -- demonstrating that the real, unmodified loop's `msleep(500)` does not have a retry cap: a peripheral
able to hold BUSY indefinitely would hold this call, and the calling kernel thread, indefinitely

Suggested Fix
Add an explicit retry counter and/or an overall time budget (for example, via `jiffies`-based deadline tracking) to
each of the four polling loops, returning `-ETIMEDOUT` or `USB_STOR_TRANSPORT_ERROR` once the budget is exhausted
rather than continuing to poll an unresponsive or hostile peripheral indefinitely.
_______________________________________________
Sent through the Full Disclosure mailing list
https://nmap.org/mailman/listinfo/fulldisclosure
Web Archives & RSS: https://seclists.org/fulldisclosure/
```

---

[![Previous](/images/left-icon-16x16.png)](81)
[By Date](date.html#82)
[![Next](/images/right-icon-16x16.png)](83)

[![Previous](/images/left-icon-16x16.png)](81)
[By Thread](index.html#82)
[![Next](/images/right-icon-16x16.png)](83)

### Current thread:

* **Linux Kernel All Supported Versions -- Denial of Service (DoS) via Unbounded Status-Polling Loops** *Daniel Owens via Fulldisclosure (Dec 27)*

![](/shared/images/nst-icons.svg#search)

## [Nmap Security Scanner](https://nmap.org/)

* [Ref Guide](https://nmap.org/book/man.html)* [Install Guide](https://nmap.org/book/install.html)* [Docs](https://nmap.org/docs.html)* [Download](https://nmap.org/download.html)* [Nmap OEM](https://nmap.org/oem/)

## [Npcap packet capture](https://npcap.com/)

* [User's Guide](https://npcap.com/guide/)* [API docs](https://npcap.com/guide/npcap-devguide.html#npcap-api)* [Download](https://npcap.com/#download)* [Npcap OEM](https://npcap.com/oem/)

## [Security Lists](https:/...