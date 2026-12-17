---
title: "Four stages where kernel vulnerabilities compete"
description: "Pwnie Awards, Pwn2Own, kernelCTF, kvmCTF. What each one judges, how to enter, and where to find past entries, taken from the official rules"
date: 2026-11-24
toc: true
# Not shown in lists (home, sections, tags, RSS, search). Reached only through the link in the meetup write-up
build:
  list: never
  publishResources: false
---

At the [kernel developer meetup](../../conference/2026-09-17-kernel-meetup/index.md#kernel-security-report-what-happened-this-year),
김현우's self-introduction slide had four names on it: Pwnie Awards, Pwn2Own Berlin, Google
kernelCTF and kvmCTF. I did not know what any of them were, so I read the rules on the official pages
and wrote them down. The point is to find them again later, when I look at past entries or try
entering.

This is what I read on November 24, 2026. The rules change often. Amounts and dates have to be
checked against the originals before entering.

## At a glance

| | Kind | Place | At stake | Target |
|---|---|---|---|---|
| Pwnie Awards | Award ceremony | DEF CON, Las Vegas | Trophy | The year's research |
| Pwn2Own Berlin | Annual contest | OffensiveCon, Berlin. On-site | Prize money | Fully patched products |
| kernelCTF | Standing reward program | Online | $71,337 | Linux kernel |
| kvmCTF | Standing reward program | Online | Up to $250,000 | KVM hypervisor |

The first two are held on fixed dates, and the last two are kept open by Google. All four require a
vulnerability that is not yet known.

## kernelCTF

It is part of Google's Vulnerability Reward Program (VRP). You use a 0-day vulnerability in the Linux
kernel to escalate privileges on a server Google keeps open, read the flag, and get a reward. I read
the version of the rules that applies from September 4, 2026.

**Target.** There is currently one target. It is named `hardened-v1-7.x` and is Linux 7.2-rc5, x86_64.
Mitigations are turned on, and features that were often used in attacks are turned off.

| On | Off |
|---|---|
| kCFI, IBT | `CONFIG_IO_URING` |
| `SLAB_VIRTUAL` | `CONFIG_USER_NS` |
| `KMALLOC_PARTITION_TYPED` | `CONFIG_TLS` |
| Slab merging disabled | Unprivileged BPF |

The targets used to be split into LTS, COS and mitigation, with bonuses. The current rules drop that
and pay a fixed amount for one exploit that meets the conditions.

**Reward.** $71,337. There are no tiers or bonuses.

**Process.**

{{< svg src="kernelctf-flow-en.svg" caption="Figure 1. After winning the slot come the report, the patch, and the disclosure" wide=true >}}

In a week when a slot opens, submissions open on Monday at 12:00 UTC and close on Friday at 12:00 UTC.
The LTS kernel is bumped every 2 to 4 weeks on average. Only one submission is accepted per kernel
version.

1. Get a researcher token through the form.
2. Pack the precompiled `exploit` binary, the source and the build files into a `.tar.gz`. The server
   does not recompile; it runs the binary as is.
3. Run the evaluation.
   ```bash
   python3 client/cli.py exploit_binary --action evaluate --researcher-token <token>
   ```
4. On success the server gives you the flag. Submit it through the stage 1 form.

Connections are limited to two per IPv4 address and are dropped after 60 minutes. One researcher can
run up to 10 evaluations per open slot.

**Score.** If several people submit in one slot, the higher score wins.

```
score = 2 × (reliability %) + max(100 − average time taken (seconds), 0)
```

The maximum is 300 points and the score has to exceed 140. Reliability has to be 70% or more over 20
runs, and a single run has to finish within 5 minutes.

**Conditions on the vulnerability.**

- It has to be a 0-day. There must be no patch commit in mainline and it must never have been
  disclosed. A syzkaller report also counts as disclosure.
- Bugs first reported anywhere other than `security@kernel.org` are not accepted. The rules give
  Pwn2Own as the example.
- The bug also has to trigger on LTS 6.12. Full privilege escalation is not required there; showing
  that the system crashes is enough.
- For the same vulnerability, only the first submitter is recognized.

**After winning.** Report to the kernel security team within 7 days. Once the patch lands, submit the
stage 2 form within 7 days. The exploit has to be published within 90 days of the patch commit being
submitted.

**Past submissions.** Published exploits accumulate in the repository. Folder names are
`CVE-year-number_target`, and each contains a vulnerability description (`docs/vulnerability.md`), an
exploit description (`docs/exploit.md`), and the source.

- Exploits: <https://github.com/google/security-research/tree/master/pocs/linux/kernelctf>
- Rules: <https://google.github.io/security-research/kernelctf/rules.html>
- The rules page links to the table of submission status.
- Questions are taken in the `#kernelctf` channel on Discord.

The rules page does not say how to run the same environment locally. The server-side README is said
to cover local testing, but I have not read it.

## kvmCTF

Same scheme, with KVM as the target. KVM is the virtualization feature built into the Linux kernel.
The task is to start inside a virtual machine and reach the host outside it.

**Target.** The host is Linux v6.18.54 and the guest is Debian 12.5. Only guest-to-host attacks are
accepted. QEMU, host-to-KVM attacks, and hardware-side vulnerabilities such as CPU or memory are not
accepted. The bug has to reproduce on upstream mainline.

**Reward.** The rewards cannot be stacked.

| What was achieved | Amount |
|---|---|
| Full VM escape | $250,000 |
| Arbitrary memory write | $100,000 |
| Arbitrary memory read | $50,000 |
| Relative memory write | $50,000 |
| Denial of service | $20,000 |
| Relative memory read | $10,000 |

The relative-address tiers apply only when the host is run with KASAN enabled.

**Process.** Reserve a time slot and connect during that time. The same command is used to reserve
and to connect.

```bash
socat FILE:`tty`,raw,echo=0 ssl:kvmctf.ctfcompetition.com:1337,cafile=server_cert.pem
```

When reserving, you enter an email address and choose whether to enable KASAN on the host. A key
arrives in the terminal and by email.

The flag depends on what was achieved. For a VM escape, read `/root/rce_flag` on the host. For an
arbitrary write, overwrite a given address and then call hypercall number 100. For an arbitrary read,
read the address written in the guest's `/root/addresses`.

Pack the exploit and source into a `.tar.gz`, note its SHA256, and report through the Google Bug
Hunters site. The rest is similar to kernelCTF. Report to the kernel security team within 7 days, and
your name has to appear in the patch's `Reported-by` with the same email. Publish the exploit within
90 days of disclosure, and that PR has to be merged before the reward is paid.

- Rules: <https://google.github.io/security-research/kvmctf/rules.html>
- Host environment bundle: <https://storage.googleapis.com/kvmctf/latest.tar.gz>
  (said to contain the kernel patches, config, vmlinux, bzImage and the qemu command line. I have not downloaded it)
- Submissions go under `pocs/linux/kvmctf/` in the repository.

## Pwn2Own Berlin

A contest run by Trend Micro's Zero Day Initiative. I read the 2026 rules.

**Dates and place.** In 2026 it was held in Berlin from May 14 to 16, during OffensiveCon.
The demonstration has to be done on site. I did not find remote participation in the rules.

**Categories.** There are ten: virtualization, web browsers, enterprise applications, servers, local
privilege escalation, containers, AI databases, coding agents, local inference, and NVIDIA.

**Local privilege escalation category.** The Red Hat Linux LPE on the slide belongs to this category.

| Item | Details |
|---|---|
| Target | Red Hat Enterprise Linux for Workstations |
| Prize | $20,000 |
| Master of Pwn points | 2 |
| Condition | Start from an account that is neither administrator nor root, and execute code at high privilege through a kernel vulnerability |

**Entering.** Send mail to `pwn2own@trendmicro.com` saying which category you will enter. A ZDI
researcher account is required. The 2026 registration deadline was May 7, one week before the
contest. One registration per company.

**Attempts.** Up to three. Each attempt has 10 minutes, and all three together have to finish within
30 minutes. If several contestants enter the same target, the order is drawn by lot. The first to
succeed gets the prize for that target. Later slots get reduced prize money, but the points stay the
same.

**Afterwards.** The winner hands over the working exploit and a write-up right away. The
vulnerability is passed to the vendor, and the exploit and write-up become the property of the
organizer.

**Who cannot enter.** Employees of the organizer and of the co-sponsors cannot enter. Neither can
residents of countries under US sanctions.

- Rules: <https://www.zerodayinitiative.com/Pwn2OwnBerlin2026Rules.html>
- Results are posted daily on the ZDI blog. <https://www.zerodayinitiative.com/blog>

One thing to keep in mind is that it cannot be combined with kernelCTF. kernelCTF does not accept a
bug that was submitted to Pwn2Own.

## Pwnie Awards

An award, not a contest. The home page says it celebrates both excellence and incompetence in
information security. It has run since 2007.

**Ceremony.** The schedule on the home page lists DEF CON, Las Vegas. It says the nominees are
announced at Summercon in July. The page I read had the 2025 schedule. The 2026 schedule had not been
posted.

**Categories.** The 2025 call for nominations lists eleven.

- Best privilege escalation bug
- Best remote code execution bug
- Best desktop bug, best mobile bug
- Best cryptographic attack
- Most innovative research, most under-hyped research
- Epic achievement
- Best song
- Lamest vendor response, most epic fail

**Nomination and judging.** You pick a category and nominate through a Google form. Nominations open
in April. Accepted nominees are voted on by a selected committee. Since 2023, all past winners take
part in the judging. There is no mention of prize money, and winners receive a trophy.

- Home page: <https://pwnies.com/>
- Past winners: <https://pwnies.com/winners/> (on the day I read it, it went up to 2023)

## For later

For studying past entries, the public kernelCTF repository is the most useful. Exploits that were
actually rewarded, and their descriptions, are collected there by CVE. The older submissions are for
the `lts`, `cos` and `mitigation` targets, though, and the current `hardened` target has more features
turned off than those did.

If I enter, kernelCTF comes first. It is online, not tied to a date, and the whole procedure from
connecting to submitting is documented. Pwn2Own means going to Berlin and succeeding within 10 minutes
on a fixed day.

Either way, the first thing needed is a kernel vulnerability nobody knows about. The patches I sent
recently were found with fault injection and only trigger with permission to load a module. What
these programs accept are bugs an unprivileged user can reach.
