---
title: Linux Kernel All Supported Versions -- Device Core `waiting_for_supplier`/`state_synced`/`coredump` Sysfs Removal Self-Deadlocks Against Each Attribute's Own `device_lock()`-Taking Callback
url: https://seclists.org/fulldisclosure/2026/Dec/89
source: Full Disclosure
date: 2026-12-29
fetch_date: 2026-12-30T08:53:26.918369
---

# Linux Kernel All Supported Versions -- Device Core `waiting_for_supplier`/`state_synced`/`coredump` Sysfs Removal Self-Deadlocks Against Each Attribute's Own `device_lock()`-Taking Callback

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

[![Previous](/images/left-icon-16x16.png)](88)
[By Date](date.html#89)
[![Next](/images/right-icon-16x16.png)](90)

[![Previous](/images/left-icon-16x16.png)](88)
[By Thread](index.html#89)
[![Next](/images/right-icon-16x16.png)](90)

![](/shared/images/nst-icons.svg#search)

# Linux Kernel All Supported Versions -- Device Core `waiting\_for\_supplier`/`state\_synced`/`coredump` Sysfs Removal Self-Deadlocks Against Each Attribute's Own `device\_lock()`-Taking Callback

---

*From*: Daniel Owens via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Tue, 29 Dec 2026 13:58:15 +0000

---

```
The Linux kernel -- versions 6.1.0<=6.1.196, 6.6.0<=6.6.166, 6.12.0<=6.12.123, 6.18.0<=6.18.71, 7.3.0<=7.3.11, and
7.4.0 -- device model core defines three sysfs attributes, `waiting_for_supplier`, `state_synced`, and `coredump`,
whose `show()` and/or `store()` callback takes the owning device's `device_lock()` while a concurrent driver-core
thread can remove at least one of those same attributes with the identical lock already held by the removing thread, so
the attribute removal's blocking wait for every in-flight callback to return can never be satisfied by a callback that
is itself blocked waiting for the lock the remover already holds.

Impact
A thread that reaches `device_remove_file()` -- for `waiting_for_supplier` or `state_synced` -- or
`driver_sysfs_remove()` (for `coredump`) while already holding that device's `device_lock()` -- the ordinary condition
of a thread inside `really_probe()`, `driver_bound()`, or `__device_release_driver()`, each of which the driver core's
own API contract, enforced by every real caller through `__device_driver_lock()`, requires to run under said lock --
can never return if, at that same moment, another thread is inside the attribute's own `show()` or `store()` callback
waiting on the identical `dev->mutex`.  Both threads then block permanently -- the remover inside `kernfs`'s
active-reference drain, the reader or writer inside `device_lock()`.
```

> ```
> From an attack-surface standpoint, the read-side paths (`waiting_for_supplier_show()` across all affected versions and
> `state_synced_show()` from 6.1.y onward) are world-readable (`0444` / `0644`) under default `sysfs` permissions,
> meaning that an unprivileged local user or process can trigger the deadlock during routine device bind or unbind
> activity, including at boot, where `waiting_for_supplier` remains exposed from `device_add()` until `driver_bound()`
> removes it.  The write-side paths (`state_synced_store()` from 6.4 onward and `coredump_store()` across all affected
> versions) require write access to the `sysfs` attribute (typically `root` / `CAP_SYS_ADMIN`), representing a local
> Denial-of-Service (DoS) condition for an already-privileged user or management daemon racing device unbind or probe
> failure.
> ```

```
Also important, the issue at hand is the driver core correctly honouring its own documented locking contract, thereby
resulting in a classic ABBA deadlock condition.  `driver_probe_device()`'s documentation states that the function must
be called with the device lock held, and `__device_driver_lock()` -- literally `device_lock(dev)` -- enforces said
contract at every entry point, including `device_driver_attach()` and `__driver_attach()`.  As such, it is in honouring
said contract, and because `kernfs_drain()` (`fs/kernfs/dir.c`) blocks a remover until every in-flight callback
returns, that the two sides deadlock rather than merely contend.

As a note, `really_probe()` and `__device_release_driver()` frequently run on shared kernel workqueues for asynchronous
probing and deferred-probe retries, so a thread wedged this way stalls every other operation on that device that
requires `device_lock()` -- such as further `sysfs` accesses, suspend/resume, or additional probe or remove attempts --
and can also block unrelated devices queued behind it on the same workqueue, resulting in a broader stall that most
likely requires a reboot to clear.

Examples
Sample Code
A review of the underlying code that causes the deadlock found that while it is an issue across all of the
aforementioned versions, there are key differences between versions.  `state_synced` is `DEVICE_ATTR_RO`, with only
`state_synced_show()` and without a write-side hazard on 6.1.196; from 6.4 onward -- so, from the tested versions,
6.6.166, 6.12.123, 6.18.71, 7.3.11, and 7.4.0 -- it is `DEVICE_ATTR_RW` and `state_synced_store()` carries the
identical lock-against-removal hazard on the write path as on the read path.  Moreover, 7.4.0 and 7.3.11 read and set
the synced flag through the wrapper functions `dev_state_synced()` and `dev_test_and_set_state_synced()`, while
6.18.71, 6.12.123, 6.6.166, and 6.1.196 directly touch `dev->state_synced`, although this is a minor detail and does
nothing to increase, decrease, or otherwise affect the deadlock, since both still execute under `device_lock()`.  With
these caveats in mind, we shall walk through the underlying responsible code with a single-version focus.

All three affected attributes share one shape: a `show()` or `store()` callback that takes `device_lock(dev)` for its
own body and a removal path that reaches `device_remove_file()` or `driver_sysfs_remove()` while that identical lock is
already held by the removing thread.  The snippets below, all from the Linux 7.4.0 source tree unless stated otherwise,
show that shape for each attribute in turn, the real call chain proving the lock is genuinely held across the removal,
the kernfs primitive that turns the contention into an unconditional block, and the two removal sites that were
reviewed and tested but that do not risk deadlock.

`waiting_for_supplier_show()`, the reader side, takes `device_lock(dev)` around its entire body, to read the device's
firmware-node (`fwnode`) supplier-link state, and then releases it before returning.  The same attribute is removed by
`device_links_driver_bound()`, called from `driver_bound()`, which is, itself, called from `really_probe()`'s success
path, with every valid path into that function taking `device_lock(dev)` first, via `__device_driver_lock()`, and
holding it for the whole call.

`state_synced_show()` and, from 6.4.y onward, `state_synced_store()` take `device_lock(dev)` the same way, while
`device_remove()` removes the attribute while that lock is held, reached from `really_probe()`'s failure paths and from
`__device_release_driver()`.

`coredump` is `DEVICE_ATTR_WO` -- write-only, without a `show()` -- so the hazard here is the write-side mirror of the
same shape: `coredump_store()` takes `device_lock(dev)` for its own body and `driver_sysfs_remove()` removes the
attribute while that identical lock is already held by the removing thread, reached from the same `really_probe()`
failure paths described above and from `__device_release_driver()`.  Kernfs's active-reference drain blocks on any
in-flight file operation, not only a `read()`, so a thread parked inside `coredump_store()`'s `device_lock(dev)` call
blocks the remover in the same manner that a blocked `show()` callback would.

The removal call is not a simple unlink -- `device_remove_file()` and `sysfs_remove_file()` reach `kernfs_remove()`,
which calls `kernfs_drain()`, with that function containing a blocking wait for every in-flight callback on the node to
finish.

As a side note, even with `CONFIG_LOCKDEP` enabled, `lockdep` only tracks `kn->dep_map` versus `dev->mutex` if both
locking classes hav...