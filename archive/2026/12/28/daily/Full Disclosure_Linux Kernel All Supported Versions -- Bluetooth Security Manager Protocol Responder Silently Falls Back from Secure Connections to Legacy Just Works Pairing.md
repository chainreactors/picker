---
title: Linux Kernel All Supported Versions -- Bluetooth Security Manager Protocol Responder Silently Falls Back from Secure Connections to Legacy Just Works Pairing
url: https://seclists.org/fulldisclosure/2026/Dec/84
source: Full Disclosure
date: 2026-12-28
fetch_date: 2026-12-29T09:00:09.168677
---

# Linux Kernel All Supported Versions -- Bluetooth Security Manager Protocol Responder Silently Falls Back from Secure Connections to Legacy Just Works Pairing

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

[![Previous](/images/left-icon-16x16.png)](83)
[By Date](date.html#84)
[![Next](/images/right-icon-16x16.png)](85)

[![Previous](/images/left-icon-16x16.png)](83)
[By Thread](index.html#84)
[![Next](/images/right-icon-16x16.png)](85)

![](/shared/images/nst-icons.svg#search)

# Linux Kernel All Supported Versions -- Bluetooth Security Manager Protocol Responder Silently Falls Back from Secure Connections to Legacy Just Works Pairing

---

*From*: Daniel Owens via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Fri, 25 Dec 2026 21:47:44 +0000

---

```
The Linux kernel -- versions 6.1.0<=6.1.196, 6.6.0<=6.6.166, 6.12.0<=6.12.123, 6.18.0<=6.18.71, 7.3.0<=7.3.11, and
7.4.0 -- Bluetooth Low Energy Security Manager Protocol (SMP) responder finite state machine allows both
`SMP_CMD_PAIRING_CONFIRM` and `SMP_CMD_PUBLIC_KEY` for a Secure Connections (SC) pairing attempt before any Public Key
(PK) has been exchanged, allowing a Pairing Confirm (PC) to skip the SC confirm-check and pair using the pre-SC, legacy
Temporary-Key (TK) negotiation path, downgrading to legacy Just Works (JW) pairing mode.

Impact
As the system moves through the state machine while `SMP_FLAG_SC` is still set, `tk_request()` rejects every
authentication method other than plain Just Works, causing `fixup_sc_false_positive()` to log `bt_dev_err(hdev, "failed
to fall back to legacy SMP")` and return `SMP_UNSPECIFIED` -- aborting the pairing outright rather than downgrading it.
 `tk_request()` only reaches its Just Works success return in this fallback path when the peer's original `auth_req`
lacks the man-in-the-middle (MITM) bit and the local host's `io_capability` is `HCI_IO_NO_INPUT_OUTPUT` (or when MITM
protection was not requested by the peer and the method resolves to `JUST_CFM` converted to `JUST_WORKS` for the
initiator case, which does not apply here since `fixup_sc_false_positive()` only permits the responder role).

Realistically, this means that an active MITM or rogue initiator can silently downgrade a Secure Connections pairing to
legacy Just Works when the local device lacks input/output capabilities (keyboard/display) and is running with default
`HCI_SC_ENABLED` rather than strict `HCI_SC_ONLY` -- a common profile for headless Bluetooth Low Energy peripherals,
such as fitness trackers, sensors, and simple beacons, that rely on LE Secure Connections Just Works for passive
eavesdropping resistance via Elliptic-Curve Diffie-Hellman (ECDH) key exchange because they lack a means to perform
MITM-protected pairing (Passkey Entry or Numeric Comparison).  Because legacy Just Works derives the Short-Term Key
(STK) from `TK = 0` using cleartext nonces (`Mrand`/`Srand`), a silent downgrade strips ECDH passive-eavesdropping
protection while still reporting `BT_SECURITY_MEDIUM` upward to userspace.  For any device with I/O capabilities where
MITM protection is negotiated, the same injected Pairing Confirm triggers a pairing failure (`SMP_UNSPECIFIED`) rather
than a downgrade, because `tk_request()` aborts first.

Examples
Sample Code
The Bluetooth Low Energy Security Manager Protocol (SMP) responder state machine in `net/bluetooth/smp.c` pre-arms
acceptance of the next expected command via a per-session `allow_cmd` bitmask, tested and cleared by the dispatcher
`smp_sig_channel()`.  When this host responds to a peer's Pairing Request in `smp_cmd_pairing_req()`, it always calls
`SMP_ALLOW_CMD(smp, SMP_CMD_PAIRING_CONFIRM)`.  This happens unconditionally, before the immediately following `if
(test_bit(SMP_FLAG_SC, &smp->flags))` block (line 1848 in 7.4.0) that additionally arms `SMP_CMD_PUBLIC_KEY` and
returns to wait for the Public Key exchange when Secure Connections (SC) was negotiated for this pairing.  As such,
both `SMP_CMD_PAIRING_CONFIRM` and `SMP_CMD_PUBLIC_KEY` are simultaneously valid next commands for an SC pairing
attempt before any Public Key has been exchanged.  If a Pairing Confirm arrives first, `smp_cmd_pairing_confirm()`
takes the branch, skips the normal SC confirm-check path (`sc_check_confirm()`), logs `bt_dev_err(hdev, "Unexpected SMP
Pairing Confirm")`, and calls `fixup_sc_false_positive()`.  That function unconditionally clears `SMP_FLAG_SC` and
restarts the pairing via `tk_request()` using the pre-SC, legacy Temporary-Key (TK) negotiation path -- subject to
three gates, none of which cryptographically verifies that the peer's initial Pairing Request was authentic: a
responder-role check, the local `HCI_SC_ONLY` administrative flag, and `tk_request()`'s own requirement that the
resulting method be plain Just Works.  This exact mechanism -- unconditional `SMP_CMD_PAIRING_CONFIRM` pre-arming in
`smp_cmd_pairing_req()` and the three-gated `SMP_FLAG_SC` clear in `fixup_sc_false_positive()` -- is present with
identical logic across all six tracked versions: 6.1.196 (`fixup_sc_false_positive()` at line 2073,
`smp_cmd_pairing_req()` at line 1746, `smp_cmd_pairing_confirm()` at line 2110), 6.6.166 (2080/1753/2117), 6.12.123
(2079/1752/2116), 6.18.71 (2079/1752/2116), 7.3.11 (2048/1721/2085), and 7.4.0 (2050/1723/2087).

```c
        clear_bit(SMP_FLAG_INITIATOR, &smp->flags);

        /* Strictly speaking we shouldn't allow Pairing Confirm for the
         * SC case, however some implementations incorrectly copy RFU auth
         * req bits from our security request, which may create a false
         * positive SC enablement.
         */
        SMP_ALLOW_CMD(smp, SMP_CMD_PAIRING_CONFIRM);

        if (test_bit(SMP_FLAG_SC, &smp->flags)) {
                SMP_ALLOW_CMD(smp, SMP_CMD_PUBLIC_KEY);
                /* Clear bits which are generated but not distributed */
                smp->remote_key_dist &= ~SMP_SC_NO_DIST;
                /* Wait for Public Key from Initiating Device */
                return 0;
        }
```
Code snippet from `net/bluetooth/smp.c` (lines 1838-1853 in 7.4.0), showing `SMP_ALLOW_CMD` arming
`SMP_CMD_PAIRING_CONFIRM` unconditionally for both SC and legacy pairings

```c
        if (test_bit(SMP_FLAG_SC, &smp->flags)) {
                int ret;

                /* Public Key exchange must happen before any other steps */
                if (test_bit(SMP_FLAG_REMOTE_PK, &smp->flags))
                        return sc_check_confirm(smp);

                bt_dev_err(hdev, "Unexpected SMP Pairing Confirm");

                ret = fixup_sc_false_positive(smp);
                if (ret)
                        return ret;
        }
```
Snippet from `net/bluetooth/smp.c` (lines 2085-2098 in 7.4.0), showing the dispatch to `fixup_sc_false_positive()` when
`SMP_CMD_PAIRING_CONFIRM` arrives before `SMP_FLAG_REMOTE_PK` is set

```c
static int fixup_sc_false_positive(struct smp_chan *smp)
{
        ...
        if (test_bit(SMP_FLAG_INITIATOR, &smp->flags))
                return SMP_UNSPECIFIED;

        if (hci_dev_test_flag(hdev, HCI_SC_ONLY)) {
                bt_dev_err(hdev, "refusing legacy fallback in SC-only mode");
                return SMP_UNSPECIFIED;
        }

        bt_dev_err(hdev, "trying to fall back to legacy SMP");

        req = (void *) &smp->preq[1];
        rsp = (void *) &smp->prsp[1];
        smp->remote_key_dist = (req->init_key_dist & rsp->resp_key_dist);
        auth = req->auth_req & AUTH_REQ_MASK(hdev);

        if (tk_request(conn, 0, auth, rsp->io_capability, req->io_capability)) {
                bt_dev_err(hdev, "failed to fall back to legacy SMP");
                return SMP_UNSPECIFIED;
        }

        clear_bit(SMP_FLAG_SC,...