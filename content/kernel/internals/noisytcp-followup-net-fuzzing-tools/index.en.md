---
title: "NoisyTCP follow-up: what tools it takes to look for vulnerabilities in net/"
description: "A record of setting up the netdev trees, detector-enabled kernels, a VM, syzkaller and cscope, then looking for the same pattern in MPTCP and conntrack"
date: 2026-11-24
tags: [tcp, mptcp, conntrack, rcu, refcount, syzkaller, kasan, kcsan, cve, networking]
cover: "img/14-vng-boot.jpg"
kernel: "7.4-rc3 (netdev/net c5de2ce2fccd)"
toc: true
---

![virtme-ng boot screen](img/14-vng-boot.jpg "The netdev/net kernel built with detectors enabled, booted under virtme-ng. One scene from the environment set up in this post")

In [NoisyTCP (CVE-2026-99288)](../noisytcp-cve-2026-99288/index.md) I read the fix commits for
the vulnerability found by Hyunwoo Kim. He is the person who presented the
[kernel security report](../../../conference/2026-09-17-kernel-meetup/index.md#kernel-security-report-what-happened-this-year)
at the kernel developers' meetup in September. This post is the next step. It covers what you need
to have in place to look for the same kind of bug yourself: the environment I put together in one
evening, and what I did with it.

One thing up front. I did not find a bug that day. The fuzzer produced no crashes, and in the two
places where I read the code I found no grounds to call anything a bug. What is left is a set of
tools and a table comparing how three protocols guard against the same problem.

## The whole picture

Five things were needed.

```mermaid
flowchart LR
    T["Source trees<br/>netdev/net, stable"] --> B["Kernel build with detectors<br/>KASAN / KCSAN"]
    B --> V["Boot in a VM<br/>virtme-ng"]
    B --> F["Fuzzer<br/>syzkaller"]
    T --> R["Code navigation<br/>cscope, git"]
    V --> D["Reports<br/>dmesg"]
    F --> D
    R --> H["Hypothesis"]
    H --> V
```

| Tool | What it does | Without it |
|---|---|---|
| netdev/net tree | The source that patches are based on | You find again what is already fixed |
| KASAN, KCSAN | Catch memory errors and data races on the spot | A bug goes by silently even if it is there |
| virtme-ng | Boots the built kernel in a few seconds | One reboot per reproduction attempt |
| syzkaller | Generates system call combinations and keeps throwing them | Only the paths a person thought of get tested |
| cscope | Finds the definition and callers of a function | You count the callers of a lockless lookup by hand |

The host is a laptop with 12 cores and 30G of memory, running Ubuntu 22.04.

## Source trees

Networking patches are based on the netdev trees, not on mainline. Fixes go to `net`, features to
`net-next`. I only added remotes to the kernel repository I already had and laid the trees out with
`git worktree`. Objects are shared, so nothing is downloaded again per tree.

```bash
git remote add -t main net https://git.kernel.org/pub/scm/linux/kernel/git/netdev/net.git
git remote add -t main net-next https://git.kernel.org/pub/scm/linux/kernel/git/netdev/net-next.git
git remote add -t linux-6.6.y -t linux-6.12.y -t linux-6.18.y -t linux-7.3.y \
    stable https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git
git fetch net && git fetch net-next && git fetch stable

git worktree add ~/kernel-cve/net      net/main
git worktree add ~/kernel-cve/net-next net-next/main
git worktree add ~/kernel-cve/6.12.y   stable/linux-6.12.y
git worktree add ~/kernel-cve/6.6.y    stable/linux-6.6.y
```

The stable branches are for checking which version first contains the commit that a `Fixes:` tag
points to, and for testing backports. That day I only created the worktrees and did not build them.

The first thing I checked was whether the `net` tree contains the NoisyTCP fix.

```
$ cd ~/kernel-cve/net
$ git log -1 --format='%h %ad %s' --date=short
c5de2ce2fccd 2026-11-20 tcp: fix shift-out-of-bounds in inet_csk_rto_backoff()
$ git merge-base --is-ancestor 4e2b3ef19e0e HEAD && echo present
present
```

### How a CVE gets assigned

A kernel CVE is not something you apply for. The procedure is written down in the kernel document
`Documentation/process/cve.rst`.

![The CVE process in the kernel documentation](img/13-kernel-cve-doc.jpg "docs.kernel.org/process/cve.html. It says CVE numbers are assigned automatically, as part of the stable release process, to fixes that may be security issues (source: The Linux Kernel documentation)")

- CVEs are assigned automatically, as part of the stable release process, to fixes that may be
  security issues. Announcements go out on the linux-cve-announce mailing list.
- In the kernel almost any bug can lead to a security problem, and exploitability is hard to see at
  the time of the fix. So the CVE team leans toward caution and assigns a number to every bug fix
  it identifies. The document gives this as the reason the kernel appears to have so many CVEs.
- If a fix was missed, you report it to `cve@kernel.org`. That address is only for assigning numbers
  to fixes that are already released. An issue that is not fixed yet goes through the security bug
  reporting process, not there.
- Nothing is assigned automatically to an unfixed issue. Assignment happens after the fix lands in
  a stable tree, keyed on the commit ID of the original fix.

This is why the description field of the NVD entry in the previous post was the fix commit's
message verbatim. To get a CVE, you find a bug, fix it, and get that fix into stable.

The CVEs assigned so far can be browsed by cloning the CVE team's repository.

```bash
git clone https://git.kernel.org/pub/scm/linux/security/vulns.git
```

## Kernels with detectors enabled

### Config fragments

The detectors cannot all go into one kernel. KASAN and KCSAN cannot be enabled together, and KMSAN
is clang-only. So I split the configuration into one common fragment with a detector fragment and
subsystem fragments stacked on top.

```
configs/
├── base.config          debug info, KCOV, UBSAN, fault injection, panic settings
├── kasan.config         KASAN, KFENCE, lockdep, kmemleak
├── kcsan.config         KCSAN
├── kmsan.config         KMSAN (I have not tried building it)
└── subsys/net.config    TCP/IP, MPTCP, SMC, 9P, netfilter, veth, BPF socket hooks
```

| Detector | What it catches | That day |
|---|---|---|
| KASAN | Out-of-bounds access, use-after-free, double free | Built, booted, fuzzed |
| KCSAN | Data races | Built, booted |
| KMSAN | Use of uninitialized memory | Fragment written only |
| kmemleak | Memory leaks | Included in the KASAN build |
| lockdep | Lock ordering violations | Included in the KASAN build |

### SLUB_RCU_DEBUG

The bug in the previous post was in a `SLAB_TYPESAFE_BY_RCU` cache. Such a cache hands a freed
object straight back out. KASAN catches an access to freed memory, but if that slot is already
filled with a new object the access looks normal. So use-after-free goes undetected in this kind of
cache.

`CONFIG_SLUB_RCU_DEBUG` defers frees in these caches until after an RCU grace period so that KASAN
can see them. The description in `mm/Kconfig.debug` is one line.

```
config SLUB_RCU_DEBUG
	bool "Enable UAF detection in TYPESAFE_BY_RCU caches (for KASAN)"
```

I put it in `kasan.config`.

```
CONFIG_KASAN=y
CONFIG_KASAN_GENERIC=y
CONFIG_KASAN_INLINE=y
CONFIG_KASAN_VMALLOC=y
CONFIG_KFENCE=y
CONFIG_PROVE_LOCKING=y
CONFIG_DEBUG_KMEMLEAK=y
CONFIG_SLUB_RCU_DEBUG=y
```

### Build script

The source tree is left untouched and build directories are separated with `O=`. Building KASAN and
KCSAN alternately from the same tree does not overwrite either one.

```bash
# ./build.sh <tree> <kasan|kcsan|kmsan> [subsystem...]
out="$CVE/build/$tree-$flavor"
mk=(make -C "$src" O="$out" -j"$(nproc)" CC="ccache gcc")

"${mk[@]}" x86_64_defconfig kvm_guest.config
"$src/scripts/kconfig/merge_config.sh" -m -O "$out" "$out/.config" "${frag[@]}"
"${mk[@]}" olddefconfig
"${mk[@]}"
```

```
$ ./build.sh net kasan net
Kernel: arch/x86/boot/bzImage is ready  (#1)
```

### Options that drop out silently

`olddefconfig` deletes options whose dependencies are not met without saying anything. Writing an
option in a fragment does not mean it is on. So at the end of the build I had the script compare
each line of the fragments against the final `.config`.

```bash
grep -hE '^CONFIG_[A-Z0-9_]+=' "${frag[@]}" | while IFS= read -r line; do
	grep -qxF "$line" "$out/.config" || echo "  MISSING: $line"
done
```

The first build flagged five.

```
=== 반영 안 된 옵션
  MISSING: CONFIG_REFCOUNT_FULL=y
  MISSING: CONFIG_BOOTPARAM_HUNG_TASK_PANIC=y
  MISSING: CONFIG_BOOTPARAM_SOFTLOCKUP_PANIC=y
  MISSING: CONFIG_SMC=y
  MISSING: CONFIG_SMC_DIAG=y
```

| Option | Reason | Fix |
|---|---|---|
| `SMC`, `SMC_DIAG` | It is `depends on INET && INFINIBAND && DIBS` and I had not enabled `DIBS` | Added `CONFIG_DIBS=y` |
| `BOOTPARAM_*_PANIC` | In this tree it is an int, not a bool | Changed to `=1` |
| `REFCOUNT_FULL` | The option no longer exists | Removed |

Had SMC stayed missing, I would have believed I was fuzzing SMC while actually doing nothing.

The size of the build output:

```
$ du -sh build/net-kasan build/net-kcsan
6.2G	build/net-kasan
5.4G	build/net-kcsan
```

## VM

The built kernel is booted with virtme-ng (`vng`). It does not create a disk image. It boots with
the host's root file system shared read-only.

```bash
vng --run build/net-kasan/arch/x86/boot/bzImage --user root -m 4G -p 4 \
    --rwdir=logs --rwdir=repro
```

The screen at the top of this post is the result. The booted kernel version is printed under the
banner and a shell comes up within a few seconds. When the prompt changes to `root@virtme-ng` you
are inside the VM. Ctrl+d exits.

A race condition needs two or more CPUs to show up, so I gave it four vCPUs. After booting I checked
that what I meant to enable was actually there.

```
7.4.0-rc3-00511-gc5de2ce2fccd
# nproc
4
# zcat /proc/config.gz | grep -cE "^CONFIG_(KASAN|SLUB_RCU_DEBUG|KCOV|MPTCP|SMC|NF_CONNTRACK|FAULT_INJECTION)=y"
7
# ip link add v0 type veth peer name v1 && echo veth-ok
veth-ok
# python3 -c "import socket; socket.socket(socket.AF_INET, socket.SOCK_STREAM, 262); print('mptcp-ok')"
mptcp-ok
```

262 is `IPPROTO_MPTCP`. There was no `BUG:` or `WARNING:` in the boot log.

The bug in the previous post required two CPUs to process packets of the same connection at the
same time. Creating that situation needs a multi-queue NIC, and using multi-queue virtio-net in
QEMU means creating a tap device on the host. I did not do that this time. I only enabled
`CONFIG_VETH` and `CONFIG_RPS`, so that I can create a veth pair inside the VM and use RPS to spread
receive processing across CPUs. I have not actually tried to reproduce the race.

## Fuzzer

syzkaller is split into a manager that runs on the host and an executor that runs inside the VM.

![syzkaller process structure](img/10-syzkaller-structure.jpg "syz-manager starts the VMs and puts syz-executor into them over SSH. The executor issues system calls and returns the coverage it gets from kcov over RPC. The corpus and crashes accumulate in workdir (source: google/syzkaller docs/process_structure.png, Apache 2.0)")

### Preparation

syzkaller is built with Go, and it needs a separate disk image to use as the guest.

```bash
cd ~/kernel-cve/tools
git clone https://github.com/google/syzkaller
cd syzkaller && make

mkdir -p ~/kernel-cve/image && cd ~/kernel-cve/image
~/kernel-cve/tools/syzkaller/tools/create-image.sh      # debootstrap, needs sudo
```

`create-image.sh` packs Debian trixie into a 2G ext4 image and generates an SSH key.

```
$ du -h trixie.img
846M	trixie.img
```

On the kernel side, coverage collection has to be enabled. This is what I put in `base.config`.

```
CONFIG_KCOV=y
CONFIG_KCOV_INSTRUMENT_ALL=y
CONFIG_KCOV_ENABLE_COMPARISONS=y
CONFIG_DEBUG_FS=y
CONFIG_CMDLINE_BOOL=y
CONFIG_CMDLINE="net.ifnames=0"
```

### A config with a narrowed scope

Targeting every system call would amount to imitating, on one laptop, what syzbot is already doing.
I narrowed the scope to TCP, MPTCP and SMC sockets plus packet injection.

```json
{
	"target": "linux/amd64",
	"http": "127.0.0.1:56741",
	"workdir": "/home/hyeonjun/kernel-cve/syz-workdir/net",
	"kernel_obj": "/home/hyeonjun/kernel-cve/build/net-kasan",
	"kernel_src": "/home/hyeonjun/kernel-cve/net",
	"image": "/home/hyeonjun/kernel-cve/image/trixie.img",
	"sshkey": "/home/hyeonjun/kernel-cve/image/trixie.id_rsa",
	"syzkaller": "/home/hyeonjun/kernel-cve/tools/syzkaller",
	"procs": 4,
	"type": "qemu",
	"reproduce": true,
	"sandbox": "namespace",
	"vm": { "count": 3, "cpu": 4, "mem": 3072,
		"kernel": "/home/hyeonjun/kernel-cve/build/net-kasan/arch/x86/boot/bzImage",
		"network_device": "virtio-net-pci" },
	"enable_syscalls": [
		"socket$inet_tcp", "socket$inet6_tcp", "socket$inet_mptcp", "socket$inet6_mptcp",
		"socket$inet_smc", "bind$inet", "connect$inet", "listen", "accept4",
		"setsockopt$inet_tcp_*", "getsockopt$inet_mptcp_*",
		"sendmsg$inet", "recvmsg", "sendfile", "splice",
		"syz_emit_ethernet", "syz_extract_tcp_res",
		"socket$nl_generic", "syz_genetlink_get_family_id$mptcp", "sendmsg$MPTCP_PM_CMD_*"
	]
}
```

Only part of `enable_syscalls` is shown here. The names have to match exactly what is in
syzkaller's `sys/linux/*.txt`. At first I put in `setsockopt$inet_mptcp_*` and it died as soon as
it started.

```
[FATAL] unknown enabled syscall: setsockopt$inet_mptcp_*
```

The MPTCP descriptions only have `getsockopt$inet_mptcp_*`. The other thing that caught me was
netlink. Even with `sendmsg$MPTCP_PM_CMD_*` enabled, if `socket$nl_generic`, which creates that
socket, is missing, syzkaller turns all of those commands off. You only find out by reading the
"transitively disabled" list it prints at startup.

### The feature checklist

At startup syzkaller checks what is usable in the guest kernel and shows the result.

![syzkaller startup screen](img/01-syz-features.jpg "The feature checklist and progress that syz-manager prints as it starts. Leak, Fault and NetInjection are enabled, and 197 of 8511 system calls are enabled")

Four lines matter for network fuzzing.

| Item | Meaning |
|---|---|
| `NetInjection : enabled` | Packets can be put into the receive path with `syz_emit_ethernet` |
| `ExtraCoverage : enabled` | Coverage is also collected for code that runs outside system calls, in softirq |
| `Fault : enabled` | Memory allocations are made to fail on purpose so error paths get exercised |
| `Leak : enabled` | Leaks are caught with kmemleak |

KCSAN shows failed because this kernel is the KASAN build. The Wi-Fi, Bluetooth and USB items were
not built into the kernel, so failing is correct for them.

### kmemleak has to be on to be turned on

The first time I started it, the `Leak` line looked like this.

```
Leak                    : failed to write(kmemleak, "scan=off")
```

That was because I had put in `CONFIG_DEBUG_KMEMLEAK_DEFAULT_OFF=y`. If kmemleak is off at boot,
syzkaller cannot control it and leaks are not caught. I removed that line, enlarged the early
buffer and rebuilt.

```
# CONFIG_DEBUG_KMEMLEAK_DEFAULT_OFF is not set
CONFIG_DEBUG_KMEMLEAK_MEM_POOL_SIZE=1000000
```

The cost is speed. Before enabling it the rate was around 170 executions per second, and after
enabling it the rate dropped to near 80 per second.

### Results

![syzkaller web page](img/07-syz-web.jpg "The status page the fuzzer serves (http://127.0.0.1:56741), 52 minutes into the run. crashes is 0")

The numbers at 52 minutes (3095 seconds) into the run:

| Item | Value |
|---|---|
| corpus | 1478 |
| coverage | 26471 |
| exec total | 30789 |
| crashes | 0 |
| syscalls | 197 |

There were no crashes. Coverage rose to 25000 in the first few minutes and grew slowly after that.
I was building the KCSAN kernel at the same time, so the second half slowed down to near 10
executions per second. I don't know whether getting no crash with this much time and scope is
unusual.

## KCSAN

KASAN does not catch data races. A data race is not memory being touched wrongly. It is two CPUs
touching the same memory at the same time without a lock. The KCSAN kernel is built separately.

```
CONFIG_KCSAN=y
CONFIG_KCSAN_REPORT_VALUE_CHANGE_ONLY=y
CONFIG_KCSAN_ASSUME_PLAIN_WRITES_ATOMIC=y
CONFIG_KCSAN_INTERRUPT_WATCHER=y
```

```
$ ./build.sh net kcsan net
$ ./vm.sh net-kcsan
# dmesg | grep -i kcsan
[    1.149364] kcsan: enabled early
[    1.149385] kcsan: non-strict mode configured - use CONFIG_KCSAN_STRICT=y to see all data races
[   39.720105] BUG: KCSAN: data-race in tick_nohz_handler / tick_nohz_idle_got_tick
```

One report came out 40 seconds after boot. It is in the timer tick code, not in networking. I did
not investigate whether this is a race that needs fixing. I used it only as confirmation that the
detector works.

`REPORT_VALUE_CHANGE_ONLY` makes it report only races in which the value actually changed. As the
boot log says, seeing every race requires building with `CONFIG_KCSAN_STRICT=y`. I have not tried
that.

## Code navigation

I left the fuzzer running and read code. syzbot did not catch the bug in the previous post for 11
years. I thought it was the kind of bug better suited to a person taking the fix commit as a
specimen and looking for the same shape elsewhere.

### cscope

Indexing only the files that were actually compiled keeps code for other architectures out of the
search results.

```bash
make -C net O=$PWD/build/net-kasan COMPILED_SOURCE=1 cscope tags
cd build/net-kasan && cscope -d
```

I entered `__inet_lookup_established` under "Find functions calling this function".

![cscope search results](img/02-cscope-callers.jpg "The five places that call __inet_lookup_established(): two wrappers, plus tcp_v4_early_demux, tcp_v4_err and tcp4_check_fraglist_gro")

### Where to look

What went wrong in the previous post was a `SLAB_TYPESAFE_BY_RCU` cache. I listed the places in
`net/` that use this flag.

```
$ git grep -n -E 'SLAB_TYPESAFE_BY_RCU(,|\)| \|)' -- 'net/*.c'
net/9p/client.c:2208:	p9_req_cache = KMEM_CACHE(p9_req_t, SLAB_TYPESAFE_BY_RCU);
net/ipv4/tcp_ipv4.c:3398:	.slab_flags		= SLAB_TYPESAFE_BY_RCU,
net/ipv6/tcp_ipv6.c:2326:	.slab_flags		= SLAB_TYPESAFE_BY_RCU,
net/mptcp/protocol.c:4285:	.slab_flags	= SLAB_TYPESAFE_BY_RCU,
net/mptcp/subflow.c:2201:					      SLAB_TYPESAFE_BY_RCU,
net/netfilter/nf_conntrack_core.c:2672:						SLAB_TYPESAFE_BY_RCU | SLAB_HWCACHE_ALIGN, NULL);
net/smc/af_smc.c:247:	.slab_flags	= SLAB_TYPESAFE_BY_RCU,
net/smc/af_smc.c:260:	.slab_flags	= SLAB_TYPESAFE_BY_RCU,
net/smc/smc_inet.c:33:	.slab_flags	= SLAB_TYPESAFE_BY_RCU,
net/smc/smc_inet.c:80:	.slab_flags	= SLAB_TYPESAFE_BY_RCU,
```

Occurrences in comments are excluded. That leaves TCP, MPTCP, SMC, conntrack and 9P. That day I read two of them, MPTCP and conntrack.

### Who maintains it

The three places I read have different maintainers and different places to send patches. The tree
ships a script that looks things up in the `MAINTAINERS` file.

```
$ ./scripts/get_maintainer.pl --no-git --no-git-fallback --norolestats -f net/mptcp/token.c
Matthieu Baerts <matttbe@kernel.org>
Mat Martineau <martineau@kernel.org>
Geliang Tang <geliang@kernel.org>
"David S. Miller" <davem@davemloft.net>
Eric Dumazet <edumazet@kernel.org>
Jakub Kicinski <kuba@kernel.org>
Paolo Abeni <pabeni@redhat.com>
Willem de Bruijn <willemb@google.com>
Simon Horman <horms@kernel.org>
netdev@vger.kernel.org
mptcp@lists.linux.dev
```

This is per `MAINTAINERS` in the `net` tree (`c5de2ce2fccd`). Clicking a name opens the list of
commits that person has in mainline.

| Code I read | Entry | Maintainers (M) | Reviewers (R) | Mailing list | Base tree |
|---|---|---|---|---|---|
| TCP lookup<br/>`net/ipv4/inet_hashtables.c` | NETWORKING [TCP] | [Eric Dumazet](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=author&q=Eric+Dumazet), [Neal Cardwell](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=author&q=Neal+Cardwell) | [Kuniyuki Iwashima](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=author&q=Kuniyuki+Iwashima) | [netdev](https://lore.kernel.org/netdev/) | [netdev/net](https://git.kernel.org/pub/scm/linux/kernel/git/netdev/net.git) |
| MPTCP<br/>`net/mptcp/` | NETWORKING [MPTCP] | [Matthieu Baerts](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=author&q=Matthieu+Baerts), [Mat Martineau](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=author&q=Mat+Martineau) | [Geliang Tang](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=author&q=Geliang+Tang) | [mptcp](https://lore.kernel.org/mptcp/), netdev | [mptcp_net-next](https://github.com/multipath-tcp/mptcp_net-next) |
| conntrack<br/>`net/netfilter/nf_conntrack_core.c` | NETFILTER | [Pablo Neira Ayuso](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=author&q=Pablo+Neira+Ayuso), [Florian Westphal](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=author&q=Florian+Westphal) | [Phil Sutter](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=author&q=Phil+Sutter) | [netfilter-devel](https://lore.kernel.org/netfilter-devel/), netdev | [netfilter/nf](https://git.kernel.org/pub/scm/linux/kernel/git/netfilter/nf.git) |

All three also fall under NETWORKING [GENERAL] above them. Its maintainers are
[David S. Miller](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=author&q=David+S.+Miller), [Eric Dumazet](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=author&q=Eric+Dumazet), [Jakub Kicinski](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=author&q=Jakub+Kicinski), [Paolo Abeni](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=author&q=Paolo+Abeni) and
[Willem de Bruijn](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=author&q=Willem+de+Bruijn), and the reviewer is [Simon Horman](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=author&q=Simon+Horman).

These overlap with the names on the fix commit in the previous post. Eric Dumazet and Kuniyuki
Iwashima, who gave Reviewed-by, are the maintainer and reviewer of the TCP entry, and Paolo Abeni,
who committed it, is a maintainer of networking as a whole.

### Mailing lists

All patches travel by email. The archives are at lore.kernel.org.

![The netdev archive on lore](img/08-lore-netdev.jpg "lore.kernel.org/netdev, November 24, 2026. The square brackets in the subject are the destination. [PATCH net] is a fix, [PATCH net-next] is a feature (source: lore.kernel.org)")

| Prefix | Meaning |
|---|---|
| `[PATCH net]` | Bug fix. Goes to `netdev/net` |
| `[PATCH net-next]` | Features and cleanups. Goes to `net-next` |
| `[PATCH mptcp-net]` | Goes first to the fixes branch of the MPTCP tree |
| `v2`, `v5` | How many times it has been resent after review |
| `RFC` | A draft asking for comments |

Typing something like `dfn:net/mptcp/token.c` in the search box shows only patches that touch that
file.

When I opened the MPTCP list, at the very top was a 62-patch series of fixes posted that day.

![The mptcp archive on lore](img/09-lore-mptcp.jpg "lore.kernel.org/mptcp, November 24, 2026. [PATCH mptcp-net v2 00/62] mptcp: misc fixes. It had more than 100 replies (source: lore.kernel.org)")

The subjects alone overlap with the code I read below.

```
[PATCH mptcp-net v2 11/62] mptcp: pm: don't leak an orphan when the PM closes its last subflow
[PATCH mptcp-net v2 22/62] mptcp: no sf left: process pending MP_FASTCLOSE
[PATCH mptcp-net v2 24/62] mptcp: process pending close events at accept()
[PATCH mptcp-net v2 31/62] mptcp: drop non-MP_JOIN cookie ACKs on PM listeners
```

The MPTCP close and join paths are a hornet's nest that is being poked right now. Someone put a
stick in and 62 fixes came pouring out. What I did amounts to walking once around the outside of
the nest next to them. I have not read the contents of these patches yet. I only looked at the
subjects.

## The specimen: rereading the fix commit

![Diff of the fix commit](img/03-fix-diff.jpg "git show 4e2b3ef19e0e -- net/ipv4/inet_hashtables.c. Two red lines removed and three green lines added")

```c
if (likely(inet_match(net, sk, acookie, ports, dif, sdif))) {           /* 1. candidate */
	if (unlikely(!refcount_inc_not_zero(&sk->sk_refcnt)))            /* 2. reference */
		goto out;
	if (unlikely(hlist_nulls_unhashed_lockless(&sk->sk_nulls_node) || /* 3. recheck */
		     !inet_match(net, sk, acookie, ports, dif, sdif))) {
		sock_gen_put(sk);                                         /* 4. drop it */
		goto begin;                                               /*    and retry */
	}
```

A lockless lookup has four steps.

```mermaid
flowchart TB
    a["1. Walk the chain and find a candidate whose key matches<br/>(not trustworthy yet)"] --> b{"2. refcount_inc_not_zero()"}
    b -- "it was 0" --> x["Object is dying. Give up"]
    b -- "success" --> c{"3. Check again while holding the reference<br/>Does the key still match<br/>Is it in the data structure"}
    c -- "no" --> d["4. Drop the reference and start over"]
    d --> a
    c -- "yes" --> e["Return"]
```

Step 3 has to come after step 2 because the object can be freed before the reference is taken. If
the check comes first, the object can be freed and replaced by a different object right after the
check. The check is then made against the old object and the reference is taken on the new one.
Once the reference is held the object is not freed, so only a check made at that point is a check
on the object actually being held.

The reference count and `SLAB_TYPESAFE_BY_RCU` do different jobs. The reference count decides when
the object is freed. `SLAB_TYPESAFE_BY_RCU` guarantees only that after the free, the memory is
reused for an object of the same type and nothing else.

### Why the failure paths changed along with it

One paragraph from the commit message:

> Request sockets that were never inserted into ehash can have a nonzero refcount, and a
> stale lookup can hold a transient reference. Therefore, when SYN cookie, Fast Open, and
> request migration paths fail after setting a nonzero refcount, release the references held
> by those paths with reqsk_put() instead of freeing the request directly.

When the lookup changed to "if it is not the one, drop it and look again", it became possible for a
lookup to be holding a reference for a moment.

```mermaid
sequenceDiagram
    participant A as CPU A (lookup)
    participant O as Request socket
    participant B as CPU B (failure path)
    B->>O: Sets the reference count to 1
    A->>O: refcount_inc_not_zero() succeeds (2)
    Note over B: Something fails
    alt Before the fix: __reqsk_free()
        B->>O: Frees without looking at the count
        Note over A: The held pointer points to memory that was freed<br/>or reused for another object
        A->>O: sock_gen_put() decrements someone else's count
    else After the fix: reqsk_put()
        B->>O: Count 2 → 1, not freed
        A->>O: sock_gen_put() takes it 1 → 0, freed here
    end
```

`put` decrements the count by one and frees the object if it reached 0. Whoever lets go first, the
one that lets go last does the freeing.

## MPTCP token lookup

When a new subflow attaches to an existing MPTCP connection (MP_JOIN), the connection is found by
the token carried in the packet.

```c
/* net/mptcp/token.c:295, mptcp_token_get_sock() */
again:
	sk_nulls_for_each_rcu(sk, pos, &bucket->msk_chain) {
		msk = mptcp_sk(sk);
		if (READ_ONCE(msk->token) != token ||
		    !net_eq(sock_net(sk), net))
			continue;

		if (!refcount_inc_not_zero(&sk->sk_refcnt))
			goto not_found;

		if (READ_ONCE(msk->token) != token ||
		    !net_eq(sock_net(sk), net)) {
			sock_put(sk);
			goto again;
		}
		goto found;
	}
```

After taking the reference it rechecks only the token and the namespace. It does not check whether
the socket is in the hash. The shape is the same as the pre-fix code in the previous post.

The difference is on the side that removes the socket from the hash.

![mptcp_token_destroy()](img/04-mptcp-token-destroy.jpg "mptcp_token_destroy() in net/mptcp/token.c. It removes the socket from the chain and then writes 0 to the token")

```c
/* net/mptcp/token.c:431, mptcp_token_destroy() */
	spin_lock_bh(&bucket->lock);
	pos = __token_lookup_msk(bucket, msk->token);
	if (!WARN_ON_ONCE(pos != msk)) {
		__sk_nulls_del_node_init_rcu((struct sock *)pos);   /* remove from chain */
		bucket->chain_len--;
	}
	spin_unlock_bh(&bucket->lock);
	WRITE_ONCE(msk->token, 0);                                  /* clear the key */
```

A TCP request socket kept its addresses and ports after leaving the hash, so it passed the key
recheck. MPTCP clears the key when it removes the socket from the hash. A nonzero token then means
the socket is still in the hash, and the key recheck stands in for "is it in the hash".

There is one moment when it does not stand in for it: between the line that removes the socket
from the chain and the line that writes 0 to the token. The lock is released in between. If a
lookup had already picked up this socket, it can pass the recheck and get back a socket that is
closing. `mptcp_token_destroy()` has three callers, and in all of them the socket is about to be
closed.

```
$ git grep -n 'mptcp_token_destroy(' -- net/mptcp/protocol.c
net/mptcp/protocol.c:2820:	mptcp_token_destroy(msk);     /* mptcp_check_fastclose() */
net/mptcp/protocol.c:3591:	mptcp_token_destroy(msk);     /* mptcp_destroy_common() */
net/mptcp/protocol.c:4239:		mptcp_token_destroy(msk);     /* mptcp_connect() failure */
```

I followed what the side that gets the socket back does with it.

```mermaid
flowchart TB
    s["SYN + MP_JOIN<br/>subflow_check_req() : subflow.c:261"] --> l["Lookup by token, holds a reference<br/>Only reads the port and keys"]
    l --> a["ACK<br/>subflow_syn_recv_sock() : subflow.c:971"]
    a --> h{"HMAC validation"}
    h -- "fails" --> x["Dropped"]
    h -- "passes" --> e{"mptcp_can_accept_new_subflow()<br/>Looks at the state without a lock"}
    e -- "not ESTABLISHED" --> x
    e -- "passes" --> j["mptcp_finish_join() : protocol.c:4031"]
    j --> k{"Under mptcp_data_lock<br/>sk_state == TCP_ESTABLISHED ?"}
    k -- "no" --> r["Subflow reset"]
    k -- "yes" --> ok["Added to conn_list"]
```

The SYN stage passes as long as the token matches. This path is reachable remotely without
authentication. From the ACK stage on, the HMAC computed from the connection's keys has to match.

The place that actually puts the subflow on the connection's list is under a lock, and it looks at
the state again right before doing so.

```c
/* net/mptcp/protocol.c:1043, __mptcp_finish_join() */
	if (sk->sk_state != TCP_ESTABLISHED)
		return false;
```

If the socket is in use elsewhere the join is deferred, and processing the deferred joins goes
through the same function.

![__mptcp_flush_join_list()](img/06-mptcp-flush-join.jpg "__mptcp_flush_join_list() in net/mptcp/protocol.c. It first moves the subflow to conn_list, then resets it if __mptcp_finish_join() fails")

```c
/* net/mptcp/protocol.c:1065, __mptcp_flush_join_list() */
	list_for_each_entry_safe(subflow, tmp, join_list, node) {
		struct sock *ssk = mptcp_subflow_tcp_sock(subflow);
		bool slow = lock_sock_fast(ssk);

		list_move_tail(&subflow->node, &msk->conn_list);
		if (!__mptcp_finish_join(msk, ssk))
			mptcp_subflow_reset(ssk);
		unlock_sock_fast(ssk, slow);
	}
```

There is a moment when the lookup can return a closing socket, but the check under the lock stops
it before a subflow is attached to that socket. I found no grounds to call it a bug. I did not
follow the work scheduled by `mptcp_subflow_reset()` as far as the line where it actually drops the
reference.

That said, this is about the one path I followed. As shown above, 62 fixes have been posted for
the same area. Something I missed may be in there.

The same file also has code that went in together with the fix from the previous post. That means
the author of that fix looked at the MPTCP side as well.

```c
/* net/mptcp/subflow.c:72 */
		if (!refcount_inc_not_zero_acquire(&sk->sk_refcnt)) {
			msk = NULL;
		} else if (READ_ONCE(subflow_req->msk) != msk) {
			sock_put(sk);
			msk = NULL;
		}
```

## conntrack lookup

conntrack is the part of netfilter that tracks connections. A packet goes through conntrack before
the routing decision.

![Packet flow in netfilter](img/11-netfilter-packet-flow.jpg "Packet flow in Netfilter and General Networking. The gray conntrack boxes are where the lookup happens. It is a schematic based on Linux 5.1 (Jan Engelhardt, CC BY-SA 3.0, Wikimedia Commons)")

```c
/* net/netfilter/nf_conntrack_core.c:792, __nf_conntrack_find_get() */
	h = ____nf_conntrack_find(net, zone, tuple, hash);
	if (h) {
		/* We have a candidate that matches the tuple we're interested
		 * in, try to obtain a reference and re-check tuple
		 */
		ct = nf_ct_tuplehash_to_ctrack(h);
		if (likely(refcount_inc_not_zero(&ct->ct_general.use))) {
			/* re-check key after refcount */
			smp_acquire__after_ctrl_dep();

			if (likely(nf_ct_key_equal(h, tuple, zone, net)))
				return h;

			/* TYPESAFE_BY_RCU recycled the candidate */
			nf_ct_put(ct);
		}

		h = NULL;
	}
```

All four steps are there, comments included. `smp_acquire__after_ctrl_dep()` keeps the reads that
follow the reference acquisition from being moved ahead of it. It serves the same purpose as the
`refcount_inc_not_zero_acquire()` that the second commit in the previous post added to TCP.

The recheck looks at four things.

![nf_ct_key_equal()](img/05-conntrack-key-equal.jpg "nf_ct_key_equal() in net/netfilter/nf_conntrack_core.c. The tuple, zone and net are keys, and only nf_ct_is_confirmed() asks about the state of the object")

```c
/* net/netfilter/nf_conntrack_core.c:704, nf_ct_key_equal() */
	/* A conntrack can be recreated with the equal tuple,
	 * so we need to check that the conntrack is confirmed
	 */
	return nf_ct_tuple_equal(tuple, &h->tuple) &&
	       nf_ct_zone_equal(ct, zone, NF_CT_DIRECTION(h)) &&
	       nf_ct_is_confirmed(ct) &&
	       net_eq(net, nf_ct_net(ct));
```

The tuple, zone and net are keys compared against the values being searched for. Only
`nf_ct_is_confirmed(ct)` takes the object as its single argument and asks about the object's state.

A conntrack object is created by `init_conntrack()` on the first packet of a new connection. At
that point the tuple is filled in and there is a reference count, but the object is not yet
inserted into the hash. Only after the packet has passed all the rules is it inserted into the hash
and the confirmed bit set. An object in between is "an object allocated from the same cache, with a
matching key and a nonzero reference count, that is not in the hash". That is the role the SYN
cookie request socket played in the previous post. `nf_ct_is_confirmed()` filters it out.

I found places that set the confirmed bit but none that clear it. If so, an object that has left
the hash still has the bit set. Deletion starts by setting the dying bit first.

```c
/* net/netfilter/nf_conntrack_core.c, nf_ct_delete() */
	if (test_and_set_bit(IPS_DYING_BIT, &ct->status))
		return false;
```

`nf_ct_key_equal()` does not look at dying. Neither does the main caller of the lookup.

```c
/* net/netfilter/nf_conntrack_core.c, resolve_normal_ct() */
	ct = nf_ct_tuplehash_to_ctrack(h);

	/* It exists; we have (non-exclusive) reference. */
	if (NF_CT_DIRECTION(h) == IP_CT_DIR_REPLY) {
		ctinfo = IP_CT_ESTABLISHED_REPLY;
	} else {
		unsigned long status = READ_ONCE(ct->status);

		/* Once we've had two way comms, always ESTABLISHED. */
		if (likely(status & IPS_SEEN_REPLY))
			ctinfo = IP_CT_ESTABLISHED;
		else if (status & IPS_EXPECTED)
			ctinfo = IP_CT_RELATED;
		else
			ctinfo = IP_CT_NEW;
	}
	nf_ct_set(skb, ct, ctinfo);
```

The only bits it reads are `IPS_SEEN_REPLY` and `IPS_EXPECTED`. A packet can get attached to a
dying conntrack. The reference is handed over to the packet by `nf_ct_set()` and dropped by
`nf_conntrack_put()` when the packet is freed.

```c
/* include/linux/netfilter/nf_conntrack_common.h */
static inline void nf_conntrack_put(struct nf_conntrack *nfct)
{
	if (nfct && refcount_dec_and_test(&nfct->use))
		nf_conntrack_destroy(nfct);
}
```

The reference is tied to the packet's lifetime, so the memory stays alive. I have not verified
whether a packet attached to a dying conntrack later touches, in NAT or a helper, something that is
freed after dying.

## Comparing the three protocols

Each one guards against the same problem with a different mechanism.

| | Mechanism that filters out objects not in the hash | Location |
|---|---|---|
| TCP (before the fix) | None | |
| TCP (after the fix) | Checked directly with `hlist_nulls_unhashed_lockless()` | `inet_hashtables.c` |
| MPTCP | Clears the token to 0 when removing from the hash | `token.c:449` |
| conntrack | Sets the confirmed bit when inserting into the hash | `nf_conntrack_core.c:704` |

A missing check was not, by itself, a bug. There were two things to look at. Is there actually an
object that can get through the gap. And if one does, does the side that gets it back check again
under a lock. In TCP the answer to both was no.

## Where this connects to what I saw in xv6

What I saw while working through xv6 showed up here unchanged.

In the [lecture 2 experiment](../../guides/xv6-lec02-experiment/index.md) I looked at the buffer
cache's doubly linked list and `refcnt`. xv6's `bget()` searches the list and increments `refcnt`
while holding `bcache.lock`. There is no gap between the moment of finding and the moment of taking the reference. Linux's TCP lookup removed that lock and fills the gap with a recheck.

```mermaid
flowchart LR
    subgraph X["xv6 bget()"]
        direction TB
        x1["acquire(&bcache.lock)"] --> x2["Find in the list"] --> x3["refcnt++"] --> x4["release(&bcache.lock)"]
    end
    subgraph L["Linux __inet_lookup_established()"]
        direction TB
        l1["rcu_read_lock()"] --> l2["Find in the chain"] --> l3["refcount_inc_not_zero()"] --> l4["Check again"]
    end
```

In the "Memory ordering and sleep locks" section of
[lecture 5 experiment: locks](../../guides/xv6-ch07-experiment/index.md) I looked at RISC-V's
`amoswap.w.aq` and `fence`. The point there was that the compiler and the CPU can reorder reads and
writes, so acquire and release pin the order down. `refcount_inc_not_zero_acquire()` and
`refcount_set_release()` from the second commit in the previous post, and conntrack's
`smp_acquire__after_ctrl_dep()`, do the same job.

Three things were not in xv6: RCU, where the reader takes no lock;
`refcount_inc_not_zero()`, which increments only when the count is not 0; and the recheck after
taking the reference. xv6's `iget()` increments the count while holding a lock, so it does not need
the last two.

## Summary

- What I set up: the netdev trees, kernel builds split per detector, a VM, syzkaller with a narrowed
  scope, and cscope.
- Config options do not get enabled just because you wrote them down. You have to read the final
  `.config` and the fuzzer's feature checklist. SMC was missing because of one dependency, and leak
  detection was off because of one option.
- KASAN only sees use-after-free in `SLAB_TYPESAFE_BY_RCU` caches when `CONFIG_SLUB_RCU_DEBUG` is
  present.
- 52 minutes of fuzzing produced no crashes.
- The MPTCP token lookup and the conntrack lookup resemble the pre-fix code from the previous post
  in places, but each was guarding against the problem with a different mechanism. I found no
  grounds to call either a bug.

I also note what I did not do: a KMSAN build, building the stable trees, reproducing the race with
a multi-queue NIC, reading 9P and SMC, and following post-dying accesses in conntrack.

## References

- [NoisyTCP (CVE-2026-99288)](../noisytcp-cve-2026-99288/index.md)
- Fix commits `4e2b3ef19e0e`, `5b5d8f351dd9` (torvalds/linux)
- netdev tree: <https://git.kernel.org/pub/scm/linux/kernel/git/netdev/net.git>
- syzkaller: <https://github.com/google/syzkaller>
- virtme-ng: <https://github.com/arighi/virtme-ng>
- Kernel CVE repository: <https://git.kernel.org/pub/scm/linux/security/vulns.git>
- [MAINTAINERS](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/MAINTAINERS) (torvalds/linux)
- Kernel documentation `Documentation/dev-tools/kasan.rst`, `kcsan.rst`, `kmemleak.rst`
- Kernel documentation [CVEs](https://docs.kernel.org/process/cve.html)
