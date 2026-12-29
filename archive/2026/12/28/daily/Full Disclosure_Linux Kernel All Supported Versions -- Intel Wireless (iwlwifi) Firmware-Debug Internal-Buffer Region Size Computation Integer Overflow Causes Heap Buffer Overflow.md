---
title: Linux Kernel All Supported Versions -- Intel Wireless (iwlwifi) Firmware-Debug Internal-Buffer Region Size Computation Integer Overflow Causes Heap Buffer Overflow
url: https://seclists.org/fulldisclosure/2026/Dec/83
source: Full Disclosure
date: 2026-12-28
fetch_date: 2026-12-29T09:00:09.295556
---

# Linux Kernel All Supported Versions -- Intel Wireless (iwlwifi) Firmware-Debug Internal-Buffer Region Size Computation Integer Overflow Causes Heap Buffer Overflow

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

[![Previous](/images/left-icon-16x16.png)](82)
[By Date](date.html#83)
[![Next](/images/right-icon-16x16.png)](84)

[![Previous](/images/left-icon-16x16.png)](82)
[By Thread](index.html#83)
[![Next](/images/right-icon-16x16.png)](84)

![](/shared/images/nst-icons.svg#search)

# Linux Kernel All Supported Versions -- Intel Wireless (iwlwifi) Firmware-Debug Internal-Buffer Region Size Computation Integer Overflow Causes Heap Buffer Overflow

---

*From*: Daniel Owens via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Fri, 25 Dec 2026 20:33:36 +0000

---

```
The Linux kernel -- versions 6.1.0<=6.1.196, 6.6.0<=6.6.166, 6.12.0<=6.12.123, 6.18.0<=6.18.71, 7.3.0<=7.3.11, and
7.4.0 -- Intel Wireless (iwlwifi) driver's firmware-debug dump machinery computes the allocation size for an
`IWL_FW_INI_REGION_INTERNAL_BUFFER` region's dump entry with an unchecked thirty-two-bit addition, allowing an integer
overflow that then results in a buffer overflow.

Impact
A firmware-debug-configuration `IWL_FW_INI_REGION_INTERNAL_BUFFER` region Tag-Length-Value (TLV) whose
`internal_buffer.size` field is set close to `U32_MAX` makes the real, unmodified `iwl_dump_ini_mon_smem_get_size()`
return a tiny wrapped value, causing `iwl_dump_ini_mem_prep()` to `vzalloc()` a correspondingly undersized `vmalloc`
buffer (one page at minimum) for the dump entry.  The real, unmodified `iwl_dump_ini_mon_smem_iter()` then performs an
MMIO-sourced read of up to the original, unwrapped `internal_buffer.size` -- up to roughly four gigabytes -- directly
into that undersized buffer, and the one check in `iwl_dump_ini_mem()` that compares the real write size against the
real remaining capacity does not run until after this write has already completed.  Because `vzalloc()` backs the
buffer in `vmalloc` virtual address space -- where adjacent mappings on modern kernels include other `vmalloc`
allocations and kernel thread stacks (`CONFIG_VMAP_STACK`) -- overflowing past the allocation boundary allows a large,
attacker-controlled out-of-bounds write across `vmalloc` space and into adjacent kernel stacks.

Importantly, reachability depends entirely on the integrity of a firmware-debug-configuration file that iwlwifi loads
through the kernel's ordinary firmware-request mechanism from the standard firmware search path, and cannot be
triggered by an unprivileged local process that lacks control over that search path.  Two avenues reach the vulnerable
region type, and both share this same precondition: 1) the ordinary iwlwifi firmware image's own embedded debug-info
TLVs, parsed by `iwl-drv.c`'s firmware-TLV loop at the `IWL_UCODE_TLV_TYPE_DEBUG_INFO`/`IWL_UCODE_TLV_TYPE_REGIONS`
cases, which call `iwl_dbg_tlv_alloc(drv->trans, tlv, false)` whenever `iwlwifi_mod_params.enable_ini` is set -- and
`ENABLE_INI` (`iwl-dbg-tlv.h:14`) is that module parameter's own compiled-in default, so this path runs on the ordinary
firmware blob every iwlwifi install already loads, with no special configuration; and 2) a separate, optional
`iwl-debug-yoyo.bin` file that `iwl_dbg_tlv_load_bin()` (`iwl-dbg-tlv.c:534-553`) unconditionally probes for and loads
from the same firmware search path on every normal device probe if present, with identical downstream handling.  Either
way, an attacker able to plant or corrupt a file on the firmware search path already needs the same tier of access
(root or control over the initramfs/firmware supply chain) that would let them substitute any other kernel-loaded
firmware blob.  In other words, the buffer-overflow primitive is very much present, but it is gated behind
firmware-file integrity rather than remote or unprivileged local reachability.

Examples
Sample Code
As shown below, `iwl_dump_ini_mon_smem_get_size()` lacks the overflow guard its structurally equivalent siblings in the
same file carry, with `check_add_overflow()`/`check_mul_overflow()` being leveraged across the siblings.
`iwl_dump_ini_mon_smem_get_size()` reads `size = le32_to_cpu(reg->internal_buffer.size)` -- a field taken verbatim from
a `struct iwl_fw_ini_region_tlv` that originates in a firmware-debug-configuration TLV, without an upper bound of any
kind -- then computes `size += sizeof(struct iwl_fw_ini_monitor_dump) + sizeof(struct iwl_fw_ini_error_dump_range)`
(seventy-two bytes combined) as a plain, unchecked `u32` `+=` at lines 1124-1125.  A `reg->internal_buffer.size` close
to `U32_MAX` then wraps this sum to a small value.

It should be noted that versions prior to 7.4.0 lack the guards such that the asymmetry is introduced specifically in
the pinned v7.4.0 tree, where a hardening pass added `check_add_overflow()`/`check_mul_overflow()` to three of the four
structurally similar functions but missed `iwl_dump_ini_mon_smem_get_size()`.  On the five older trees, the identical
unchecked-addition overflow is present in `iwl_dump_ini_mon_smem_get_size()` exactly as it is in 7.4.0, where this is
not simply sibling asymmetry, but, rather, an integer overflow into a buffer overflow across all of the types in
question.

Moreover, upstream callers fail to perform any validation, as well -- `iwl_dbg_tlv_alloc_region()`
(`drivers/net/wireless/intel/iwlwifi/iwl-dbg-tlv.c`), the function that parses a region TLV out of a firmware-debug
configuration and decides whether to accept it, validates the region `id` (`>= IWL_FW_INI_MAX_REGION_ID`) and `type`
(`<= IWL_FW_INI_REGION_INVALID || >= IWL_FW_INI_REGION_NUM`) and, for the sibling `IWL_FW_INI_REGION_DRAM_BUFFER` type,
validates `dram_alloc_id` against `ARRAY_SIZE(trans->dbg.fw_mon_ini)` -- but for `type ==
IWL_FW_INI_REGION_INTERNAL_BUFFER` (line 244), it stores `le32_to_cpu(reg->internal_buffer.size)` into
`trans->dbg.imr_data.sram_size` (lines 247-248) without any range or sanity check whatsoever, keeping the raw TLV
(`*active_reg = kmemdup(tlv, tlv_len, GFP_KERNEL)`), itself, verbatim, such that said unvalidated field is what
`iwl_dump_ini_mon_smem_get_size()` later reads.  This was confirmed across all reviewed versions of the kernel.

That the allocation that follows trusts the overflowed, and, as such, wrapped `get_size()` result completely means that
when `iwl_dump_ini_mem_prep()` (`fw/dbg.c:1348,1350,1355`) computes `size = ops->get_size(fwrt, reg_data)`, it rejects
only `size < sizeof(*header)` -- a valiant attempt but simply too late -- and allocates `entry = vzalloc(sizeof(*entry)
+ sizeof(*tlv) + size)`.  A wrapped, tiny `size`, therefore, produces a correspondingly undersized `vzalloc` allocation.

The allocation's real size is then ignored completely: `iwl_dump_ini_mon_smem_iter()` (`fw/dbg.c:360-374`) sets
`range->range_data_size = reg->internal_buffer.size` at line 369 -- the *original*, unwrapped TLV field, not the
wrapped `get_size()` output -- and at lines 370-371 calls `iwl_trans_read_mem_bytes_no_grab(fwrt->trans, addr,
range->data, le32_to_cpu(reg->internal_buffer.size))`, an MMIO-sourced read of that same original, potentially
multi-gigabyte size, written directly into `range->data` -- a pointer that sits inside the undersized `vzalloc()`
allocation.  `iwl_trans_read_mem_bytes_no_grab()` (`iwl-trans.h:948-953`) is a thin wrapper that divides the byte count
by four and calls `iwl_trans_read_mem_no_grab()` (`iwl-trans.c:574-580`), which in turn calls
`trans->ops->read_mem_no_grab(trans, addr, buf, dwords)` without a bounds check of its own -- the real transport
backing this call trusts the caller's length completely.

The only check that could catch the mismat...