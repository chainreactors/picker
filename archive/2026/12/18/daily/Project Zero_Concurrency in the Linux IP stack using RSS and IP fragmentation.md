---
title: Concurrency in the Linux IP stack using RSS and IP fragmentation
url: https://projectzero.google/2026/12/linux-ip-concurrency.html
source: Project Zero
date: 2026-12-18
fetch_date: 2026-12-19T07:10:54.136691
---

# Concurrency in the Linux IP stack using RSS and IP fragmentation

[Project Zero](/)

---

[ ]

* [blog archive](/archive.html)
* [bug reports](https://project-zero.issues.chromium.org/savedsearches/7162405)
* [about](/about-pz.html)
* [Working at PZ](/working-at-project-zero.html)
* [0day: spreadsheet](/0day.html)
* [0day: Root Cause Analyses](https://googleprojectzero.github.io/0days-in-the-wild/rca.html)
* [vulnerability disclosure policy](/vulnerability-disclosure-policy.html)
* [reporting transparency](/reporting-transparency.html)
* search

# Concurrency in the Linux IP stack using RSS and IP fragmentation

[2026-Dec-18](/2026/12/linux-ip-concurrency.html "Permalink to this post")
Jann Horn

The recent Linux kernel TCP race condition [CVE-2026-98432](https://git.kernel.org/linus/e3f33b0a1d89d738e2b913dab519226eaf76e15b) can be triggered through concurrent processing of incoming packets associated with a single TCP connection. The main publicly-discussed approach to trigger such concurrent processing is Multipath TCP. This post describes an alternate way to cause such concurrent processing through the interaction of Receive-Side Scaling and IP fragmentation.

My goal here is not to explore how feasible it is to exploit this bug in practice, since that likely depends on environmental factors and the process model used by the targeted userspace TCP server. Instead, I want to show the mechanism of how this type of concurrency can occur to encourage comprehensive remediation of the issue.

Thanks to Willem de Bruijn for discussing the idea and pointing me to relevant documentation.

## Background: Receive-Side Scaling (RSS)

If youâre not familiar with Receive-Side Scaling (RSS), you may want to read the [Linux kernel documentation](https://www.kernel.org/doc/html/latest/networking/scaling.html#rss-receive-side-scaling) or [Microsoft documentation](https://learn.microsoft.com/en-us/windows-hardware/drivers/network/introduction-to-receive-side-scaling). Here is a summary:

For performance reasons, modern network interface controllers (NIC) distribute incoming packets across multiple hardware queues, each of which has its own interrupt number that the operating system can route to a specific CPU core. This allows the operating system to distribute incoming network traffic across multiple CPU cores, which each read packets from their assigned hardware queue. For efficiency, packets associated with a single logical connection should be routed to the same queue, so that they stay ordered and donât cause lock contention or cache contention between CPU cores. This is normally done by having the network card hash source/destination information from the packet, and selecting a hardware queue based on the hash. Typically, the hashed information is the 4-tuple (meaning the source/destination IP addresses and TCP/UDP port numbers), though it can also just be the source/destination IP addresses.

There are other related software mechanisms such as RPS/RFS; in this post, I assume that those are disabled.

You can see this in action by running the following command on a machine with a network card that supports RSS:

```
bpftrace -e 'fentry:tcp_v4_rcv {$skb=args.skb; $ip=(struct iphdr*)($skb->head+$skb->network_header); $tcp=(struct tcphdr*)$skb->data; printf("[cpu %d] %s:%u -> %s:%u\n", cpu, ntop($ip->saddr), bswap($tcp->source), ntop($ip->daddr), bswap($tcp->dest));}'
Attached 1 probe
```

Then, establish some TCP connections to the machine from another machine via IPv4, for example with `nc`, and send data over them. You should see output like this, showing that packets with the same 4-tuple arrive on the same hardware queue, while different 4-tuples are distributed across different hardware queues:

```
[cpu 1] 172.16.243.1:52672 -> 172.16.243.81:22
[cpu 1] 172.16.243.1:52672 -> 172.16.243.81:22
[cpu 1] 172.16.243.1:52672 -> 172.16.243.81:22
[cpu 0] 172.16.243.1:52688 -> 172.16.243.81:22
[cpu 0] 172.16.243.1:52688 -> 172.16.243.81:22
[cpu 0] 172.16.243.1:52688 -> 172.16.243.81:22
[cpu 1] 172.16.243.1:52672 -> 172.16.243.81:22
[cpu 1] 172.16.243.1:52672 -> 172.16.243.81:22
[cpu 1] 172.16.243.1:52672 -> 172.16.243.81:22
[cpu 1] 172.16.243.1:52672 -> 172.16.243.81:22
[cpu 0] 172.16.243.1:52688 -> 172.16.243.81:22
[cpu 0] 172.16.243.1:52688 -> 172.16.243.81:22
[cpu 0] 172.16.243.1:52688 -> 172.16.243.81:22
[cpu 0] 172.16.243.1:52688 -> 172.16.243.81:22
[cpu 0] 172.16.243.1:52688 -> 172.16.243.81:22
[cpu 1] 172.16.243.1:52672 -> 172.16.243.81:22
```

RSS by itself can already make some types of race conditions (involving mutable global state in kernel networking code) triggerable. For example, [CVE-2019-8717](https://project-zero.issues.chromium.org/issues/42450986) was a remotely reachable kernel race leading to double-free in macOS, which I only managed to trigger back then by attaching two network interfaces to the tested system. I think back then, I didnât realize that RSS exists, so I didnât test whether it could instead be triggered by sending packets to the target machine over the network from multiple source IP addresses.

## Sidenote: irqbalance

If you see traffic with one 4-tuple arrive on different CPU cores over time, that might be due to the `irqbalance` daemon reassigning the IRQ affinities of the hardware queues; you can see in `/proc/interrupts` which CPU cores interrupts from each hardware queue have been delivered to. The Broadcom BCM5762 NIC Iâm testing with only has two hardware receive (`rx`) queues, and on my test system, its IRQ affinities stay fixed:

```
cat /proc/interrupts
            CPU0       CPU1       CPU2       CPU3
[...]
  51:          0          0          0      15603  IR-PCI-MSIX-0000:01:00.0    0-edge      eth0-tx-0
  52:      15655          0          0          0  IR-PCI-MSIX-0000:01:00.0    1-edge      eth0-rx-1
  53:          0         35          0          0  IR-PCI-MSIX-0000:01:00.0    2-edge      eth0-rx-2
[...]
```

## RSS and IP fragmentation

When an IP packet is fragmented, some of the fragments do not contain TCP/UDP headers, and so it is impossible for the NICâs RSS logic to determine port numbers for such fragments.

Regarding such cases, [Microsoft documentation](https://learn.microsoft.com/en-us/windows-hardware/drivers/network/rss-hashing-types) says:

> *If a NIC receives a packet that has both IP and TCP headers, NDIS\_HASH\_TCP\_IPV4 should not always be used. In the case of a fragmented IP packet, NDIS\_HASH\_IPV4 must be used. This includes the first fragment which contains both IP and TCP headers.*

In other words, IP-fragmented TCP packets are hashed in a different way than normal TCP packets (based only on IP addresses), and will therefore typically end up on a different hardware queue.

To demonstrate this, with the same `bpftrace` command as before running on the target system, this can be observed by sending packets to the target system with `hping3.` This utility can send TCP packets and force IP fragmentation with the flag `-f`. The following shows commands run on the sending system, plus indented lines showing resulting `bpftrace` output on the target system:

```
hping3 -c 10 -s 1 -p ++1 172.16.243.81
    [cpu 1] 172.16.243.1:1 -> 172.16.243.81:1
    [cpu 0] 172.16.243.1:2 -> 172.16.243.81:2
    [cpu 1] 172.16.243.1:3 -> 172.16.243.81:3
    [cpu 0] 172.16.243.1:4 -> 172.16.243.81:4
    [cpu 1] 172.16.243.1:5 -> 172.16.243.81:5
    [cpu 0] 172.16.243.1:6 -> 172.16.243.81:6
    [cpu 1] 172.16.243.1:7 -> 172.16.243.81:7
    [cpu 1] 172.16.243.1:8 -> 172.16.243.81:8
    [cpu 0] 172.16.243.1:9 -> 172.16.243.81:9
    [cpu 1] 172.16.243.1:10 -> 172.16.243.81:10
hping3 -c 10 -s 1 -p ++1 172.16.243.81 -f
    [cpu 0] 172.16.243.1:1 -> 172.16.243.81:1
    [cpu 0] 172.16.243.1:2 -> 172.16.243.81:2
    [cpu 0] 172.16.243.1:3 -> 172.16.243.81:3
    [cpu 0] 172.16.243.1:4 -> 172.16.243.81:4
    [cpu 0] 172.16.243.1:5 -> 172.16.243.81:5
    [cpu 0] 172.16.243.1:6 -> 172.16.243.81:6
    [cpu 0] 172.16.243.1:7 -> 172.16.243.81:7
    [cpu 0] 172.16.243.1:8 -> 172.1...