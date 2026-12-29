---
title: Linux Kernel All Supported Versions -- NVM Express (NVMe) Multipath Asymmetric Namespace Access Log Buffer Reallocated Without Holding Its Own Lock
url: https://seclists.org/fulldisclosure/2026/Dec/86
source: Full Disclosure
date: 2026-12-28
fetch_date: 2026-12-29T09:00:08.918284
---

# Linux Kernel All Supported Versions -- NVM Express (NVMe) Multipath Asymmetric Namespace Access Log Buffer Reallocated Without Holding Its Own Lock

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

[![Previous](/images/left-icon-16x16.png)](85)
[By Date](date.html#86)
![Next](/images/right-icon-16x16.png)

[![Previous](/images/left-icon-16x16.png)](85)
[By Thread](index.html#86)
![Next](/images/right-icon-16x16.png)

![](/shared/images/nst-icons.svg#search)

# Linux Kernel All Supported Versions -- NVM Express (NVMe) Multipath Asymmetric Namespace Access Log Buffer Reallocated Without Holding Its Own Lock

---

*From*: Daniel Owens via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Mon, 28 Dec 2026 00:59:02 +0000

---

```
The Linux kernel -- versions 6.1.0<=6.1.196, 6.6.0<=6.6.166, 6.12.0<=6.12.123, 6.18.0<=6.18.71, 7.3.0<=7.3.11, and
7.4.0 -- NVM Express (NVMe) multipath driver frees and reallocates its Asymmetric Namespace Access (ANA) log buffer
during controller identification without holding the required mutex, resulting in a race condition, NULL-pointer
dereference, and use-after-free.  Note that this remains present even after `drivers/nvme/host/multipath.c` underwent a
substantial, unrelated refactor.

Impact
A Non-Volatile Memory Express over Fabrics (NVMe-oF) controller or target that triggers a re-identify (growing its
reported ANA log size) while a concurrent namespace scan -- for example, `nvme_queue_scan()` invoked via a Namespace
Attribute Changed Asynchronous Event Notice or `sysfs` controller rescan overlapping controller
reset/re-identification, or controller teardown calling `nvme_mpath_uninit()` alongside an in-flight reader -- calls
`nvme_mpath_add_disk() -> nvme_parse_ana_log()` can cause the host to read a freed or partially reallocated buffer,
producing either a NULL-pointer dereference or a use-after-free read, depending on exact scheduling.  Since
`nvme_parse_ana_log()` only reads from `ctrl->ana_log_buf` rather than writing to it, the realistic security impact is
a host kernel panic / Denial of Service (DoS).  Importantly, attackers need only control or influence the timing of a
connected NVMe-oF target's identification responses and nothing else.

Examples
Sample Code
As demonstrated via the snippets below -- line numbers from the post-refactor >= 6.18 layout -- the `ctrl->ana_log_buf`
buffer is freed, reallocated, and republished without proper locking in two key sites -- `nvme_mpath_init_identify()`
and `nvme_mpath_uninit()` -- while every genuine reader examined takes `ctrl->ana_lock` and assumes that doing so makes
the buffer safe to dereference.  Additionally, in `nvme_mpath_init_identify()`, calling `nvme_mpath_uninit()` before
`kvmalloc()` creates a subtle secondary partial-failure bug: `nvme_mpath_uninit()` frees `ctrl->ana_log_buf`, sets it
to NULL, and resets `ctrl->ana_log_size = 0` before the replacement allocation is attempted, so if `kvmalloc()`
subsequently fails with `-ENOMEM` (or before `ctrl->ana_log_size = ana_log_size` executes later in the function), the
controller is left in a torn-down state with a NULL ANA log buffer rather than preserving its previous working buffer.

```c
int nvme_mpath_init_identify(struct nvme_ctrl *ctrl, struct nvme_id_ctrl *id)
{
        /* ... */
        if (ana_log_size > ctrl->ana_log_size) {
                nvme_mpath_stop(ctrl);
                nvme_mpath_uninit(ctrl);
                ctrl->ana_log_buf = kvmalloc(ana_log_size, GFP_KERNEL);
                if (!ctrl->ana_log_buf)
                        return -ENOMEM;
        }
```
Code snippet from `drivers/nvme/host/multipath.c`, lines 1588-1589 and 1624-1630, showing the stopping, uninitialising,
`kvmalloc()`, and pointer reassignment executing without any locking and tearing down the existing buffer before
verifying that the new allocation succeeds

```c
void nvme_mpath_uninit(struct nvme_ctrl *ctrl)
{
        cancel_work_sync(&ctrl->ana_work);
        timer_delete_sync(&ctrl->anatt_timer);
        kvfree(ctrl->ana_log_buf);
        ctrl->ana_log_buf = NULL;
        ctrl->ana_log_size = 0;
}
```
Snippet from `drivers/nvme/host/multipath.c`, lines 1642-1655, showing the `kvfree()` and pointer reassignments without
any locking -- note that on < 6.18.y branches, `timer_delete_sync()` is absent and `cancel_work_sync(&ctrl->ana_work)`
resides here rather than in `nvme_mpath_stop()`, though neither difference affects the locking race

```c
                mutex_lock(&ns->ctrl->ana_lock);
                ns->ana_grpid = le32_to_cpu(anagrpid);
                nvme_parse_ana_log(ns->ctrl, &desc, nvme_lookup_ana_group_desc);
                mutex_unlock(&ns->ctrl->ana_lock);
```
Snippet from `drivers/nvme/host/multipath.c` (`nvme_mpath_add_disk()`), lines 1514-1517, showing how readers accessing
the ANA log pointers properly acquire `ana_lock` first

Dynamic Testing
A two-kthread harness reproduced the race using the kprobe-resolved `nvme_mpath_uninit()` and `nvme_parse_ana_log()`
functions, with a writer thread calling the free-and-reallocate sequence in a tight loop with no lock while a reader
thread acquires `ana_lock` and calls `nvme_parse_ana_log()` in the same tight loop, exactly as every genuine caller
does.

```text
Oops: general protection fault, probably for non-canonical address 0xdffffc0000000001
KASAN: null-ptr-deref in range [0x0000000000000008-0x000000000000000f]
RIP: 0010:nvme_parse_ana_log+0x98/0x530
Call Trace:
 reader_thread+0x6c/0xc0 [trig]
 kthread+0x24c/0x300
Kernel panic - not syncing: Fatal exception
```
Sample serial console capture showing a reader thread crashing on a NULL `ana_log_buf` inside `nvme_parse_ana_log()` --
this NULL-pointer dereference failure mode was captured, for example, on all three attempts on 6.12.123 and on the
first two of three attempts on 6.18.71

```text
BUG: KASAN: slab-use-after-free in nvme_parse_ana_log+0x380/0x530
```
Sample serial console capture showing the second failure mode -- a use-after-free read -- captured, for example, on
6.12.123 (after one retry), 6.18.71 (third attempt), and 7.3.11 (first attempt), confirming the race is reachable
across the codebases

Suggested Fix
The buffer replacement in `nvme_mpath_init_identify()` must hold `ctrl->ana_lock` while updating `ctrl->ana_log_buf`
and `ctrl->ana_log_size`, while keeping `cancel_work_sync(&ctrl->ana_work)` outside `ctrl->ana_lock` to avoid an ABBA
deadlock with `nvme_ana_work() -> nvme_read_ana_log()`, which acquires `ctrl->ana_lock`.  Zero-allocating the
replacement buffer (`kvzalloc()`) before swapping it into `ctrl->ana_log_buf` also prevents concurrent
`nvme_parse_ana_log()` readers from parsing uninitialized heap memory prior to `nvme_read_ana_log()` populating the new
buffer and resolves the `-ENOMEM` partial-failure state cleanly.

More specifically, the following should be done to resolve this issue:
* In `drivers/nvme/host/multipath.c`'s `nvme_mpath_init_identify()`, stop multipath, cancel `ana_work` and
`anatt_timer`, and zero-allocate the replacement buffer (`kvzalloc()`) prior to acquiring `ctrl->ana_lock`, returning
`-ENOMEM` immediately on allocation failure without disturbing the existing buffer.
* Acquire `mutex_lock(&ctrl->ana_lock)`, swap `ctrl->ana_log_buf` and update `ctrl->ana_log_size = ana_log_size`
atomically under the lock, release `mutex_unlock(&ctrl->ana_lock)`, and then call `kvfree()` on the old buffer pointer
-- ensuring readers never observe a freed, NULL, or uninitialized buffer and avoiding sleeping allocations or
`cancel_work_sync()` calls under `ana_lock`.
* Audit `nvme_mpath_uninit()`'s other call sites (e.g., controller teardown and error paths) for the same missing-lock
pat...