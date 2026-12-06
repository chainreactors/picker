---
title: nginx2root: From nginx HTTP/2 RCE to a Verified Linux Host-Root Shell
url: https://qideng.substack.com/p/nginx2root-from-nginx-http2-rce-to
source: Over Security
date: 2026-12-05
fetch_date: 2026-12-06T09:37:02.445236
---

# nginx2root: From nginx HTTP/2 RCE to a Verified Linux Host-Root Shell

[![Man in Cybersecurity](https://substackcdn.com/image/fetch/$s_!P8f0!,w_40,h_40,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fcc86080c-a2eb-4640-8d40-830783bc82fc_144x144.png)](/)

# [Man in Cybersecurity](/)

SubscribeSign in

Translate

# nginx2root: From nginx HTTP/2 RCE to a Verified Linux Host-Root Shell

### CVE-2026-123007 meets SCTPhantom: a public comparison lab, defensive detections, and the real source behind an nginx2shell-to-host-root chain

[![Qi Deng's avatar](https://substackcdn.com/image/fetch/$s_!P8f0!,w_36,h_36,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fcc86080c-a2eb-4640-8d40-830783bc82fc_144x144.png)](https://substack.com/%40ev1lkow)

[Qi Deng](https://substack.com/%40ev1lkow)

Dec 05, 2026

∙ Paid

Share

[![Conceptual illustration of the nginx2root chain crossing from an HTTP/2 web service through a container boundary into the Linux host kernel.](https://substackcdn.com/image/fetch/$s_!PYvu!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fecc57099-f8a8-4d99-9b70-df8348dffac7_1536x864.png "Conceptual illustration of the nginx2root chain crossing from an HTTP/2 web service through a container boundary into the Linux host kernel.")](https://substackcdn.com/image/fetch/%24s_%21PYvu%21%2Cf_auto%2Cq_auto%3Agood%2Cfl_progressive%3Asteep/https%3A//substack-post-media.s3.amazonaws.com/public/images/ecc57099-f8a8-4d99-9b70-df8348dffac7_1536x864.png)

*Cover: AI-generated conceptual artwork. The execution evidence in this article comes from the preserved reference run, not the illustration.*

The interesting part of a container-escape demo is not printing `uid=0`. It is proving **which machine and which namespaces that UID belongs to**, and then proving the shell is still alive.

On December 3, 2026 at 00:29 UTC—4:29 p.m. Pacific on December 2—my nginx2root reference run did that. An actual HTTP/2 exploit executed inside the nginx worker as UID/GID 101. A checksum-verified second stage then reached Linux host root. The runner authenticated the callback, checked the host's initial namespaces, and sent a fresh challenge over a live PTY.

The retained verification line is:

```
Interactive host shell verified: uid=0 init=systemd
```

That is a recorded result, not a replacement for the underlying evidence. The distinction matters: a crashed worker is not RCE, a connection to a listener is not an authenticated shell, and container-local root is not necessarily host root.

This article introduces the public [nginx2root research repository](https://github.com/ikow/nginx2root-poc), explains the two vulnerabilities, and shows what defenders can reproduce without running the complete chain. Then I walk through the actual nginx-to-shell source, the kernel handoff, and the checks that made the final result meaningful. The complete provider-independent `exp.sh` entrypoint and Python orchestrator are included at the end. A self-contained reconstruction appendix supplies every reviewed source file, so no separate source-package download is required.

## Two vulnerabilities, not one magic request

The chain crosses two separate boundaries:

* **HTTPS client → nginx worker** — **Vulnerability:** CVE-2026-123007; **Result:** HTTP/2 accounting failure, followed by a build- and heap-sensitive RCE path
* **Container process → Linux host** — **Vulnerability:** CVE-2026-64564, SCTPhantom; **Result:** SCTP kernel use-after-free used by the reference-specific second stage

Credit for the original nginx research belongs to [Stephen Fewer / Rapid7](https://www.rapid7.com/blog/post/etr-nginx-remote-code-execution-vulnerability-cve-2026-123007/). The SCTPhantom research comes from [Tencent Matrix](https://matrix.tencent.com/en/2026/08/06/sctphantom-CVE-2026-64564). My work here is the integration, environment calibration, delivery path, verification, and reproducible packaging—not a claim to have discovered either CVE.

### The nginx accounting mistake

HTTP/2 puts an upper bound on flow-control credit. nginx reserves connection credit when it queues response DATA, but queued bytes can be returned when a stream is canceled before transmission finishes.

In affected versions, the connection-window bound does not fully include that queued-but-unsent DATA. A carefully ordered combination of connection credit, stream credit, and a settings change can make stream cleanup refund credit after the connection is already at its maximum. The next unsigned bounds calculation wraps instead of rejecting another increment.

The public accounting PoC stops there. The full RCE research goes further into signed-length and memory-copy behavior, which brings in binary layout, libc dispatch, CPU features, allocator state, disclosure, and reclamation. Treating those later stages as a portable one-packet exploit would be misleading.

### The kernel lifetime mistake

SCTPhantom is a different bug in Linux's SCTP handling. The [kernel CNA record](https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/64xxx/CVE-2026-64564.json) describes an association whose `new_transport` pointer can outlive the transport it references after an ASCONF address deletion. A transport can be freed while a later path still reaches it.

That creates a local privilege-escalation opportunity only where the affected kernel path and required process capabilities are reachable. The reference environment used Debian's `6.12.95+deb13-amd64` kernel. Its nginx container was already privileged and allowed the needed namespace operations. I did not turn those permissions on during the exploit run, and I am not claiming that every nginx container can be escaped this way.

## A public PoC with a meaningful success condition

The repository includes an accounting-only client and a real vulnerable-versus-patched nginx lab. Both containers use digest-pinned upstream images, ordinary HTTP/2-over-TLS configuration, and the image's existing 896-byte page. There is no mock server that simply prints a success message.

```
git clone https://github.com/ikow/nginx2root-poc.git
cd nginx2root-poc
docker compose -f env/compose.yaml build probe
docker compose -f env/compose.yaml up -d vulnerable patched
docker compose -f env/compose.yaml run --rm --no-deps probe \
  --insecure https://vulnerable
docker compose -f env/compose.yaml run --rm --no-deps probe \
  --insecure https://patched
docker compose -f env/compose.yaml down
```

The vulnerable image is nginx 1.31.8; the patched comparison is 1.31.9. The probe reports success only after observing both server-side flow-control resets, the exact ten-byte public response, and a fresh PING acknowledgment on the same connection. It does not send the later large-window amplifier, disclose heap memory, execute a shell command, or run a kernel payload.

The `--insecure` flag is for the disposable lab's self-signed certificate. The full calibration, exit codes, image hashes, and measured results are in the repository. A version match or successful ALPN negotiation is useful inventory, but it is not the PoC's success condition.

## What defenders can do now

The [nginx advisory](https://nginx.org/en/security_advisories.html) identifies 1.30.7 and 1.31.9 as the first fixes for the HTTP/2 issue. For the kernel issue, the current CNA record lists first-fixed baselines of 5.10.265, 5.15.216, 6.1.183, 6.6.148, 6.12.101, 6.18.42, 7.1.6, and 7.2. These are historical first-fix numbers, not a recommendation to install an old release instead of a currently supported, patched vendor build.

Patch the two components independently. Check your distribution's backports, and verify the running kernel after the necessary reboot. A fixed package on disk does not mean the currently running kernel contains the fix.

The public repository also includes:

* A read-only nginx/kernel...