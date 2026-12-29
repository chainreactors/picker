---
title: Linux Kernel All Supported Versions -- USB DesignWare Hi-Speed OTG (DWC2) Non-Isochronous Descriptor-DMA Chain-Limit Out-of-Bounds Write
url: https://seclists.org/fulldisclosure/2026/Dec/85
source: Full Disclosure
date: 2026-12-28
fetch_date: 2026-12-29T09:00:09.049500
---

# Linux Kernel All Supported Versions -- USB DesignWare Hi-Speed OTG (DWC2) Non-Isochronous Descriptor-DMA Chain-Limit Out-of-Bounds Write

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

[![Previous](/images/left-icon-16x16.png)](84)
[By Date](date.html#85)
[![Next](/images/right-icon-16x16.png)](86)

[![Previous](/images/left-icon-16x16.png)](84)
[By Thread](index.html#85)
[![Next](/images/right-icon-16x16.png)](86)

![](/shared/images/nst-icons.svg#search)

# Linux Kernel All Supported Versions -- USB DesignWare Hi-Speed OTG (DWC2) Non-Isochronous Descriptor-DMA Chain-Limit Out-of-Bounds Write

---

*From*: Daniel Owens via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Sun, 27 Dec 2026 23:50:20 +0000

---

```
The Linux kernel -- versions 6.1.0<=6.1.196, 6.6.0<=6.6.166, 6.12.0<=6.12.123, 6.18.0<=6.18.71, 7.3.0<=7.3.11, and
7.4.0 -- Universal Serial Bus (USB) DesignWare Hi-Speed OTG (DWC2) gadget (peripheral-mode) driver computes how much
data a single, non-isochronous Descriptor Direct Memory Access (DDMA) transfer may carry on a sixty-four-entry
descriptor chain via two distinct methodologies that disagree, allowing an out-of-bounds write.

Impact
A USB gadget function driver -- or an out-of-tree/vendor gadget function -- that queues a single contiguous (`num_sgs
== 0`) non-isochronous `usb_request` whose length falls in the gap between the chain's true descriptor capacity and
`dwc2_gadget_get_chain_limit()`'s inflated figure -- 32,704 bytes wide for `mps = 512` high-speed bulk/interrupt
endpoints, `(4,161,536, 4,194,240]` bytes, and narrower but still present for every other standard, power-of-two `mps`
-- drives `dwc2_gadget_fill_nonisoc_xfer_ddma_one()` to compute `hs_ep->desc_count = 65` and write a sixty-fifth,
eight-byte descriptor entry (`hs_ep->desc_list[64]`) immediately past the end of the real, fixed 512-byte,
sixty-four-entry DMA-coherent `desc_list` allocation.  This results in an out-of-bounds write into DMA-coherent memory
that the controller hardware itself also reads as its descriptor chain, triggered by the size of a transfer that the
driver itself queues in its own normal gadget-mode descriptor-DMA data path.  Ultimately, this does not require a
malformed USB packet, attacker-side protocol violation, or race window -- only a DWC2 controller instance operating in
descriptor-DMA peripheral mode with a function driver willing to queue an unusually large single contiguous bulk or
interrupt transfer rather than chunking it well below the four-megabyte range that most gadget function drivers use in
practice (it should be noted that `FunctionFS` splits transfers exceeding `PAGE_SIZE` into 4,096-byte scatter-gather
segments when `gadget->sg_supported` is enabled, bypassing this single-buffer path).

Examples
Sample Code
`dwc2_gadget_get_chain_limit()` returns the chain's advertised total capacity as `DEV_DMA_NBYTES_LIMIT *
MAX_DMA_DESC_NUM_GENERIC` -- the raw, unrounded per-descriptor hardware field limit (`DEV_DMA_NBYTES_LIMIT`, which is
defined as `0xffff`) multiplied by the fixed descriptor-chain length (`MAX_DMA_DESC_NUM_GENERIC`, defined as `64`).
The function that actually fills each descriptor, `dwc2_gadget_fill_nonisoc_xfer_ddma_one()`, instead asks
`dwc2_gadget_get_desc_params()` for the real per-descriptor byte limit, which rounds `DEV_DMA_NBYTES_LIMIT` down to a
multiple of the endpoint's `wMaxPacketSize` (`mps`) with `desc_size -= desc_size % mps;` -- a rounding step that is
never applied in `dwc2_gadget_get_chain_limit()`.

Since 65535 -- that is to say, `0xffff` -- is odd, no standard USB bulk or interrupt `wMaxPacketSize` (e.g., 8, 16, 32,
64, 512, or 1024 -- all powers of two) divides it evenly, so this rounding always discards some bytes per descriptor on
real hardware configurations and `dwc2_gadget_get_chain_limit()`'s un-rounded total, as such, always overstates the
chain's true byte capacity by some margin.  For the common high-speed bulk/interrupt case, `mps = 512`, the real
per-descriptor limit is `65535 - (65535 % 512) = 65535 - 511 = 65024` bytes (`127 * 512`), so the chain's true
sixty-four-descriptor capacity is `65024 * 64 = 4,161,536` bytes, while `dwc2_gadget_get_chain_limit()` reports `65535
* 64 = 4,194,240` bytes -- a 32,704-byte phantom capacity.  `desc_list`, the array the descriptors are actually written
into, is allocated at exactly the real fixed size -- `desc_num * sizeof(struct dwc2_dma_desc)` with `desc_num =
MAX_DMA_DESC_NUM_GENERIC = 64` and `struct dwc2_dma_desc` an eight-byte, `__packed` `{ u32 status; u32 buf; }` -- a
fixed 512-byte DMA-coherent buffer that lacks space for a sixty-fifth entry.  `dwc2_hsotg_start_req()` uses the
inflated `dwc2_gadget_get_chain_limit()` value as `maxreq`, the ceiling below which a request's length is passed
through to the descriptor fill code unmodified.  Ultimately, `dwc2_hsotg_ep_queue()` only validates request length
against descriptor-DMA limits for isochronous endpoints (`hs_ep->isochronous`), while bulk, interrupt, and control-IN
endpoints -- though a host-initiated control transfer's `SETUP` packet limits `wLength` to a 16-bit maximum of 65,535
bytes, meaning `EP0 IN` can only reach the vulnerable range if a gadget function driver internally queues an oversized
`usb_request` -- lack the necessary checks, so nothing upstream of `dwc2_gadget_fill_nonisoc_xfer_ddma_one()` rejects a
transfer length in the vulnerable window.

Importantly, this code is identical across all versions examined.

```c
/* Lines 725-746 */
static unsigned int dwc2_gadget_get_chain_limit(struct dwc2_hsotg_ep *hs_ep) {
        const struct usb_endpoint_descriptor *ep_desc = hs_ep->ep.desc;
        int is_isoc = hs_ep->isochronous;
        unsigned int maxsize;
        u32 mps = hs_ep->ep.maxpacket;
        int dir_in = hs_ep->dir_in;

        if (is_isoc)
                maxsize = (hs_ep->dir_in ? DEV_DMA_ISOC_TX_NBYTES_LIMIT :
                                           DEV_DMA_ISOC_RX_NBYTES_LIMIT) *
                                           MAX_DMA_DESC_NUM_HS_ISOC;
        else
                maxsize = DEV_DMA_NBYTES_LIMIT * MAX_DMA_DESC_NUM_GENERIC;   /* 0xffff * 64, NOT rounded to mps */

        /* Interrupt OUT EP with mps not multiple of 4 */
        if (hs_ep->index)
                if (usb_endpoint_xfer_int(ep_desc) && !dir_in && (mps % 4))
                        maxsize = mps * MAX_DMA_DESC_NUM_GENERIC;

        return maxsize;
}
```
Code snippet from `drivers/usb/dwc2/gadget.c`, showing the unrounded max size calculation

```c
/* gadget.c:765 -- computes the REAL per-descriptor limit, rounded DOWN to a multiple of mps */ static u32
dwc2_gadget_get_desc_params(struct dwc2_hsotg_ep *hs_ep, u32 *mask) {
        const struct usb_endpoint_descriptor *ep_desc = hs_ep->ep.desc;
        u32 mps = hs_ep->ep.maxpacket;
        int dir_in = hs_ep->dir_in;
        u32 desc_size = 0;

        if (!hs_ep->index && !dir_in) {
                desc_size = mps;
                *mask = DEV_DMA_NBYTES_MASK;
        } else if (hs_ep->isochronous) {
                /* <<REDACTED>> */
        } else {
                desc_size = DEV_DMA_NBYTES_LIMIT;
                *mask = DEV_DMA_NBYTES_MASK;

                /* Round down desc_size to be mps multiple */
                desc_size -= desc_size % mps;
        }

        /* Interrupt OUT EP with mps not multiple of 4 */
        if (hs_ep->index)
                if (usb_endpoint_xfer_int(ep_desc) && !dir_in && (mps % 4)) {
                        desc_size = mps;
                        *mask = DEV_DMA_NBYTES_MASK;
                }

        return desc_size;
}
```
Snippets from `drivers/usb/dwc2/gadget.c`, lines 765-775 and 783-799,...