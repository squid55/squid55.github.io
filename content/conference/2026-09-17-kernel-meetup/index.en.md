---
title: "Notes from the Korea Linux Kernel Developer Meetup"
description: "Kernel report, security report, BPF memory allocation, GlusterFS, eBPF 2026, and what I heard during networking"
date: 2026-09-18T12:00:00+09:00
lastmod: 2026-09-18T12:00:00+09:00
tags: ["kernel meetup", "kernel security", "eBPF", "slab", "writeup"]
cover: "img/poster.jpg"
toc: true
---

![Poster for Korea Linux Kernel Developer Meetup #11: September 17, 2026, 19:00 to 21:50, main hall of the Korea Conference Center at Gangnam Station](img/poster.jpg)

Yesterday evening (September 17) I went to the 11th Korea Linux Kernel Developer Meetup, held at the Korea Conference Center at Gangnam Station.
It is a place for kernel developers in Korea to exchange technical knowledge.
It is organized by the Software Platform Lab of the LG Electronics CTO Software Center and sponsored by SK hynix and others.
At the door they handed me a box of snacks. It had things like Choco Heim wafers, jellies and Big Pie in it.
I was grateful that they had packed several kinds, in case we ran low on sugar.

There were six sessions.

| Time | Talk | Speaker |
|---|---|---|
| 19:05 | Kernel Report | 박병철 (SK hynix) |
| 19:25 | Kernel Security Report | Hyunwoo Kim (independent vulnerability researcher) |
| 19:45 | (Lightning) AI-OS co-design trends as seen in papers | 한정연 |
| 20:10 | BPF Memory Allocation | Harry Yoo (Meta, slab allocator maintainer) |
| 20:30 | GlusterFS in the Kernel: moving FUSE into the kernel without changing the server | 김지현 (storage company) |
| 20:50 | The State of eBPF 2026 | Bill Mulligan (Isovalent) |
| 21:10 | Networking | |

The order was overall patch trends, security, a lightning talk, the BPF memory view, storage, and then eBPF.
Below is what I wrote down while listening, plus the conversations I had afterward.

## Kernel report: a year of changes

박병철 of SK hynix picked out and introduced changes from the past year, v6.17 through v7.2.
The contact on the slide was `max.byungchul.park@sk.com`.
The speaker opened by saying that it is easy to think "Linux already works fine, what is left to change",
but it is still changing.

What stayed with me is **Slub Sheaves**.

![Slub Sheaves slide. Several CPUs used to access a shared allocation structure at the same time and wait on a lock. Giving each CPU its own local cache (sheaves) removes that.](img/slide-slub-sheaves.jpg "Kernel Report, 박병철 (v6.18)")

The slab allocator takes large pages and cuts them into small objects.
But when an object allocated on CPU 1 follows its task to CPU 10 and is freed there,
the CPUs contend while it is returned to its original page. That is where the synchronization cost comes from.
Sheaves defer that cleanup. The object goes into the freeing CPU's local cache without being cleaned up,
and when the next allocation request arrives on that CPU it is handed out as is. Synchronization between allocation and free is removed altogether.
The speaker said this will become the mainstream approach.

I listened to this part more closely than anything else in the talk because it connects to the BPF memory talk later.
In the end both were about how to avoid locks inside the kernel.

Other things that caught my eye.

- **CPU mitigation options cleaned up (v6.17).** Mitigations that used to be turned on and off per vulnerability
  are now grouped as user→user, user→kernel, guest→guest, guest→hypervisor and cross-thread.
  Most mitigations buy security by giving up performance, so you cannot turn them all on.
  Now the administrator only has to pick the groups that apply to their environment.
- **Handling priority inversion (v6.17).** A patch that prevents priority inversion with proxy execution
  went in as experimental, for ordinary servers and desktops as well, not only PREEMPT_RT environments.
- **Live Update Orchestrator (v6.19).** When replacing the host kernel, the VMs are not all shut down.
  They are paused briefly and reattached to the new kernel through kexec. Google is said to be using it.
- **File system error reporting infrastructure (v7.0).** User space used to be told only that a file had changed.
  Now it is also told that the file system is corrupted. This prevents continuing to use a broken file system without knowing and making it worse.
- **Build-time lock checking (v7.0).** If you annotate "this variable must be accessed with this lock held",
  Clang checks it at build time, instead of you finding out through a deadlock at run time.

![Slide on the full reimplementation of NTFS](img/slide-ntfs.jpg "Kernel Report, 박병철 (v7.1)")

NTFS did exist in Linux, but the speaker said it had been left unmaintained.
This time it was reimplemented almost from scratch and merged. Korean developers did the work, and the speaker said one of them was in the room,
adding that we should go and say hello during the networking time.

![Slide on cache-aware scheduling centered on shared data structures](img/slide-llc-sched.jpg "Kernel Report, 박병철 (v7.2)")

On the scheduler side, it used to look only at which LLC (last level cache) a single task had run on in the past.
Now it gathers threads that share an address space into the same LLC, since they are likely to touch the same memory.

## Kernel security report: what happened this year

Hyunwoo Kim went through the major kernel vulnerabilities disclosed this year in chronological order.
He said he left his company and works as an independent vulnerability researcher, and that this is his fourth year presenting at the kernel developer meetup.
Copying only what was on his introduction slide: Pwnie Awards winner in 2025 and 2026, winner of the
Red Hat Linux LPE category at Pwn2Own Berlin 2025 and 2026, and winner of Google kernelCTF and kvmCTF.
I wrote up what each of those four is separately in [The four stages where kernel vulnerabilities compete](../../notes/kernel-vuln-contests/index.md).
Several of the vulnerabilities covered in this talk are ones he found, reported and patched himself.

![Timeline of major events in 2026: CopyFail in April, Dirty Frag in May, KVM Escape in June and July, Safe RET in August](img/security-timeline.jpg "Kernel Security Report, Hyunwoo Kim")

He first explained a class of vulnerability called page cache write.

![Diagram of the page cache write concept: a file page passed to a pipe with splice is handed to the crypto and network processing paths](img/page-cache-write.jpg)

When a file is read, its contents stay in the page cache.
Passing it to a pipe with `splice()` hands over only a reference to that page, with no copy. That is zero copy.
But if the crypto or network processing code that receives the page
wrongly decides "this is a buffer I am allowed to modify", it modifies the page cache directly, regardless of file permissions.
After that, any process that reads or executes the file sees the tampered contents.

There was a separate reason this class is frightening. A kernel exploit that fails usually causes a kernel panic and leaves a trace,
but this class has a deterministic success rate and does not panic even when it fails. That makes it nearly impossible to find through forensics.

![CopyFail: the AF_ALG AEAD processing path](img/copyfail.jpg "Disclosed April 29")

The first case, **CopyFail**, came out of AF_ALG.
AF_ALG is a socket interface that lets user programs use the kernel's crypto functions.
The speaker himself said "I don't know why you would do encryption in the kernel at all, but".

![Dirty Frag title slide](img/dirty-frag.jpg "Disclosed May 7")

**Dirty Frag** is one the speaker found himself. It is the same class, but it occurred in the network processing path.
There are two of them, one in XFRM/ESP and one in RxRPC. In code that handles SKB fragments, a file page could be modified while it was still referenced.

![Slide on reproducing the LPE per distribution](img/dirty-frag-distros.jpg "Reproduced with the same binary on Ubuntu, RHEL, CentOS Stream and others")

Simply running the same binary on several distributions gave root.

![Fragnesia: a variant brought on by the patch](img/fragnesia.jpg)

This is where the story gets interesting. The patch the speaker first proposed removed the offending fast path entirely,
but the maintainer said the performance loss was too large and took a shared-frag based patch from someone else instead.
For the two months after that, he said, variants kept appearing in the places that patch had missed.
In the end a patch that collected the remaining variants and fixed them all at once was merged.
He said "I suffered for ten days without sleep", and in the same breath that the maintainer thanked him afterward.

![Kernel kill switch proposal](img/killswitch.jpg)

With so many going off one after another, even an extreme proposal like a **kill switch** came up.
When an administrator-designated kernel function is entered, it returns an error without executing its body.
Even after a patch is public, it takes months to reach servers through the distributions, so the idea is to block the feature itself in the meantime.
He said it has only been discussed and has not moved forward yet.

![Handling paralyzed by AI-based reports](img/ai-reports.jpg)

He also said the change caused by AI was large this year.
People who do not understand kernel code ran AI and sent in reports and patches in bulk,
which nearly paralyzed the security team's handling, and so the intake procedure itself was changed.

In the Q&A someone asked: "I hear the delayed disclosure convention is breaking down because of LLMs. What is the mood among practitioners?"
The answer made an impression on me. There used to be a 90-day disclosure policy, but now, he said, it is "not 90 days but 90 minutes".
Embargoes used to hold because not many people in the world could do vulnerability analysis.
Now anyone can, so they have lost their meaning. He said he had personally had an embargo he set get broken.

The second half was about KVM escapes.

![Diagram of the KVM Escape concept: gaining host kernel privileges from a guest](img/kvm-escape.jpg)

Even with root inside a guest, you are supposed to stay confined to the guest.
But part of the code that handles virtual hardware behavior runs inside KVM in the host kernel.
If there is a vulnerability there, the guest can corrupt host kernel memory.

![ITScape: a use-after-free in the KVM/arm64 VGIC ITS](img/itscape.jpg)

**ITScape** was a race condition in the part of arm64 KVM that handles virtual interrupts.
When an ITS cache entry was invalidated, the reference was dropped twice, and an object still in use was freed.
That object belongs to the host kernel, so a race created by the guest was enough to reach the host.

He also talked about a demo in which loading a single module in the guest panics the whole host.
Rent one instance in the cloud, load the PoC, and that entire host is affected.
Command execution is also possible, but he said he has not disclosed that.

![Safe RET Interrupt](img/safe-ret.jpg "Disclosed in August, speculative execution family")

## BPF memory allocation: it comes down to locks

![The BPF Memory Allocation talk, given remotely](img/bpf-memory-allocation.jpg "Harry Yoo, slab allocator maintainer, Meta")

Harry Yoo presented remotely.
He is a maintainer of the Linux kernel slab allocator (listed in the SLAB ALLOCATOR entry of `MAINTAINERS`
together with Vlastimil Babka and Andrew Morton), and is now an engineer at Meta.
At the start of the talk he said "this is not Meta's opinion, it is my own".
The title was BPF memory allocation, but the real subject was **why locking gets hard when a BPF program calls kernel APIs**.

In summary:

- For most kernel locks, the context in which they are taken is decided in advance.
- But there is no telling where a BPF program will be attached. Its execution context is not decided in advance.
- So if a kernel API called from BPF takes just any spinlock, it easily deadlocks.
  Attach BPF to a tracepoint that the page allocator passes through while holding a spinlock,
  have that BPF call the page allocator again, and it hangs right there.

He said the solution came in three stages.
At first it was **pre-allocation**. There is no deadlock, but memory is wasted.
Next, a separate BPF-specific memory allocator was built. Then every feature of the kernel allocator has to be rebuilt one by one,
and the memory it caches cannot be used for anything else.
These days, he said, the direction is for the kernel allocator itself to use a **lock that does not wait** (trylock).
It tries to take the lock, and if that fails it goes to a fallback path. In exchange, the allocation itself can fail.

I also remember the explanation that a BPF program is not a separate task.
It is not an execution unit managed by the scheduler. A task that is already running enters kernel mode,
reaches a certain point, and the program runs briefly and returns.

The sheaves from the earlier kernel report were, in the end, a different answer to the same problem.
Slab removed contention with CPU-local caches, and the BPF side avoids it with locks that do not wait.

## GlusterFS in the kernel

김지현, who develops GlusterFS-based solutions at a Korean storage company,
talked about moving the GlusterFS client from FUSE to a kernel module.
The goal is to leave the server code as it is and move only the client.

FUSE has the cost of requests going back and forth between the kernel and user space.
In the measurement the speaker cited, that cost took up a considerable part of the total,
with the caveat that not all of it is pure FUSE cost.

What interested me was not the performance story but the problems hit during the port.

- The documentation and the actual implementation disagreed in many places, so in the end the code had to be reread and matched.
- Things you write without a second thought in user space stop being ordinary once they enter kernel context. Locks especially.
- The DHT hash table is recomputed in full when bricks are added or removed,
  and unless the logic the existing client used is ported exactly, files written by other clients cannot be found.

The speaker said it is at the stage where basic I/O works, and that POSIX compatibility verification has to finish before the next step.
Storage is a field I don't know well, but the part about not trusting the documentation and checking the implementation
was exactly the same as when I look at V4L2 drivers.

## eBPF 2026: from tool to platform

The last talk was given in English, in person, by Bill Mulligan of Isovalent (now Cisco).
He looks after the Cilium and eBPF communities and is also on the eBPF Foundation board.
There was no interpretation equipment, so we were told to listen on our own phones.

![Trend in the number of reports to security@kernel.org](img/slide-cve-growth.jpg "The State of eBPF 2026, Bill Mulligan, Isovalent")

He showed a graph of kernel security reports rising sharply of late. It overlaps exactly with what I heard in the earlier security session.
As more people look for vulnerabilities with AI, reports explode, and the time it takes a patch to reach servers through the distributions becomes the problem.
So this talk also argued that **mitigations have to be built at the speed of agents**,
and cited the kernel kill switch patch proposed after CopyFail as an example.
It was fun to see the proposal from the security session come up again here.

![Meta case: 50% of servers run more than 180 BPF programs](img/slide-meta-bpf.jpg)

In the Meta case, half of the servers run more than 180 BPF programs,
and to catch bugs that arise when BPF programs interact indirectly through the kernel,
they put a BPF-specific test stage into CI/CD.

![sched_ext case](img/slide-sched-ext.jpg)

He also introduced new uses: implementing schedulers in BPF with sched_ext, GPU profiling, and netkit.
What started as an observability tool has now climbed up to operating system decisions such as scheduling policy.

Listening to this talk, I thought the following.
As AI advances, more vulnerabilities are found, and the bugs in AI-generated code increase too.
To catch them, you need a way to look inside the kernel and block things without rebuilding it.
I wondered whether that is why eBPF is being used more and more.

## Networking: pizza and cola

Afterward there was time to talk over pizza and cola.
I ended up talking with the two people sitting on either side of me. One analyzes vulnerabilities in in-vehicle communication,
and the other was a postdoctoral researcher in embedded security.

They told me about their companies' concerns and direction. Summarized, it was this.
R&D in Korea flows along tied to large manufacturing industries such as automotive, defense, semiconductors and, going forward, robotics,
and within that the direction naturally settles on those industries' security vulnerabilities, compatibility problems between system architectures and operating systems,
and vulnerabilities in the communication parts.
I would not have known this without coming to a place like this in person.

Lately I have been reading vivid in the Linux media subsystem and following how an image sensor device driver works.
Hearing these stories in that state, I could see where they connect.

- eBPF is also used to analyze mobile devices. If so, could it also be used to see
  how the image sensor driver inside a smartphone and the kernel mesh and run together?
- It is not only image sensors. It also leads toward sensors such as ADAS lidar, MCUs, and the kernel's real-time behavior,
  meaning latency problems.
- That creates a point of contact with the automotive, defense and semiconductor manufacturing industries.

Of course there were many terms along the way that I did not know. I also came away thinking there is a lot more I need to learn.

## What is left

- **Confirm sheaves in the code.** I only saw it on slides, so I need to look at the actual implementation.
- **The trylock path in BPF.** I am curious how it handles allocation failure.
- **The page cache write class.** I want to trace for myself the path by which `splice()` hands over a page reference.
- **Sort out the terms I did not know.** The storage part especially was hard to keep up with while listening.

---

The slide photos and captures of presentation material belong to the respective speakers. If I have reported anything wrong, the fault is mine.
