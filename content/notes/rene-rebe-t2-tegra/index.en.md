---
title: "René Rebe, T2 SDE, and Tegra"
description: "Things I looked up after watching a stream by a developer who puts Linux on machines that mainline does not look after"
date: 2026-12-01T01:00:00+09:00
tags: ["t2 sde", "linux", "kernel", "itanium", "tegra", "risc-v", "reverse engineering"]
cover: "img/cover.jpg"
toc: true
---

On the night of November 30 I watched a YouTube channel that streams Linux kernel work live. I looked up the things that appeared on screen one by one, and this is a cleaned-up version of the notes I took.

## René Rebe

The channel is called Code Therapy w/ René Rebe.

- He is the head of a company called ExactCODE in Berlin, Germany. The company's about page says he founded it after working in and contributing to open source for about ten years. It makes scanning and document processing software such as ExactScan and OCRKit.
- He is the main developer and project lead of a Linux distribution called T2 SDE.
- According to the company's about page, he joined the board of the TWAIN Working Group in 2015, and he writes for the German Linux Magazin and other publications.

There is one more channel. It is Bits inside by René Rebe, with about 72,000 subscribers and about a thousand videos. Sorted by popularity, the first one is Without AI: Linux kernel developer writes USB driver in just 3h for Apple Xserve front-panel!. It is two years old and has 2.94 million views. After that come videos of him taking laptops apart or opening up old devices.

![Videos tab of the Bits inside by René Rebe channel. First row, sorted by popularity](img/channel-bits-inside.png "The Bits inside by René Rebe channel, sorted by popularity. Screen as seen on December 1, 2026. The Korean titles are YouTube's automatic translation. Source: youtube.com/@renerebe")

This channel also has videos from nine years ago. Linux kernel driver development: fixing Microsoft Surface Pro Realtek headphone out runs 25 minutes 31 seconds, and its thumbnail is an oscilloscope screen showing a sine wave.

![A sine wave on an oscilloscope screen. The measurements show Frequency 494Hz](img/surface-pro-audio.jpg "Thumbnail of Linux kernel driver development: fixing Microsoft Surface Pro Realtek headphone out. Source: Bits inside by René Rebe, youtube.com/watch?v=a1YkPtfC4LI")

The list of recent streams on the Code Therapy channel shows that he streams almost every day. The long ones run 6 or 8 hours.

![The channel's Live tab. Nine streams from the past week](img/channel-live-list.png "The channel's Live tab. Screen as seen on November 30, 2026. The Korean titles are YouTube's automatic translation. Source: Code Therapy w/ René Rebe")

## T2 SDE

T2 SDE forked from ROCK Linux in 2004. ROCK Linux started in 1996 and was discontinued in 2010.

It supports many kinds of CPU. The news about the 24.5 release in 2024 says it covers 25 CPU architectures and brought back Itanium (IA-64) support.

T2's Discord showed up briefly during the stream. Its per-architecture channels were split into alpha, arm, hppa, ia64, m68k, mips-sgi, ppc-aim-ps3, superh, sparc-sun, riscv and x86.

## What I saw on the stream

### Moving a vendor kernel to mainline

That day's stream was titled LIVE Linux kernel work on Framework RISCV64 and ARM64 laptop modules!. The targets are two mainboard modules that fit into a Framework laptop. One is a RISC-V board with the SpacemiT K3 chip (FML13V05), the other an ARM board with the CIX P1 chip (Orion O6).

A new chip first ships as a tree in which the manufacturer has put its own drivers on top of a specific kernel version. The work was to move those drivers to the latest mainline kernel. He was running Claude Code in a terminal, with sessions open in several tmux windows.

![A table comparing the size of the two boards' vendor kernels, with an instruction being typed below it](img/stream-vendor-table.png "Size of the two boards' vendor trees. Stream screen from November 30, 2026. Source: Code Therapy w/ René Rebe, https://www.youtube.com/watch?v=Vgv9SJCj8LU")

Here is the table from the screen.

| | K3 / FML13V05 (riscv64) | CIX P1 / Orion O6 (arm64) |
|---|---|---|
| Commits | 1190 | 104 |
| Lines added | 2.08 million | 286,000 |
| After removing other boards' DTS and the like | about 122,000 lines, 491 files | about 132,000 lines, 751 files |
| Display | 31,000 | 28,000 |
| Video decoder, camera | 40,000 | 31,000 |
| Audio | 1900 | 8500 |
| PCIe, PHY, USB | 6,000 | 11,000 |

Below the table was an explanation that display and video/camera are the biggest pieces of work on both boards, and that line counts measure size, not difficulty. It also listed what is already in mainline 7.3. K3 has the basics such as clocks, pinctrl, GPIO, I2C, SD/eMMC and Ethernet, and on CIX the firmware handles clocks and power through SCMI, which is said to leave less work on the kernel side.

The instruction being typed was to merge the RISC-V drivers that exist only in the Ubuntu tree and the vendor tree into a new branch based on Linus's upstream v7.3, and to make commits that fix API changes while doing light compile tests.

### When a patch no longer applies

A little later the screen showed T2's build system stopped while building the kernel package. T2 applies the patches it maintains on top of the kernel source one after another. One of them failed.

![A terminal where patches are applied to the kernel source one after another and one of them fails](img/stream-patch-fail.png "A patch failing to apply in the T2 build. Stream screen from November 30, 2026. Source: Code Therapy w/ René Rebe")

```
Applying .../hotfix-mips64-xtalk-bridge-gio.patch
patching file arch/mips/sgi-ip30/ip30-xtalk.c
Hunk #1 FAILED at 212.
1 out of 2 hunks FAILED -- saving rejects to file arch/mips/sgi-ip30/ip30-xtalk.c.rej
```

A patch is an instruction to change a specific place in the target file, so if that part differs in the new kernel it cannot find its place. The patch names that scrolled past on screen were things like `hotfix-longhaul-enable`, `hotfix-mgag200-bigendian`, `hotfix-mips64-ip30-console-devio` and `hotfix-mips64-ip32-r10k`. ip30 and ip32 correspond to `arch/mips/sgi-ip30` and `arch/mips/sgi-ip32` in the kernel.

### The other windows

The other windows had completely different work in them. One was a result report for work dealing with the RISC-V vector extension on Transmeta CPUs (TM5800, TM8000). The folder was named `effasm/rv32`, and there was a line saying the results had been checked against `qemu-system-riscv32`. I could not tell from the screen alone what exactly this work is.

![A result report for the Transmeta work and a table comparing molecule counts per element](img/stream-transmeta.png "Result report for the Transmeta-related work. Stream screen from November 30, 2026. Source: Code Therapy w/ René Rebe")

## Three classes of machine

Looking at the stream and the list of past videos, I sorted the machines he works on into three classes.

| Class | Examples | State in mainline |
|---|---|---|
| New machines that are not fully in yet | Framework's RISC-V and ARM boards | Only the basic drivers are there |
| Old machines that are in but rarely used | SGI's MIPS machines, big-endian machines | The code is there |
| Machines that were dropped | Itanium | Removed in 6.7 |

The first is the vendor tree porting described above.

The second shows in the video titles: Watch Linux Kernel Dev Fix Low-level GPU Big-Endian Driver Bugs, … AGAIN! and The Linux Kernel Experience: Broken. AGAIN!. I read this as meaning that what was fixed breaks again. Patches that T2 carries, such as `hotfix-mgag200-bigendian`, are the same kind of thing.

The third is Itanium. IA-64 support was dropped in Linux 6.7. The removed code is a little over 65,000 lines, and 6.6 is the last version that supported it. The news coverage gives the reason as there being nobody to maintain it and nobody to test it on hardware. T2 said it brought Itanium support back in 24.5, and on the stream screen a branch name like `v6.17-…-ia64` and a sentence about testing 7.1.6 on an rx2660 went by. I understand that it is kept alive as patches outside mainline, but I have not verified who maintains those patches or how.

## Tegra

The title of a stream from four days earlier said he would reverse engineer Nvidia Tegra, so I looked up what Tegra is.

### What it is

Tegra is a family of SoCs that Nvidia made for mobile devices. The first chip, the Tegra APX 2500, was announced in 2008, and the first product to ship with it was Microsoft's Zune HD in 2009.

The Tegra X1 came out in 2015, and the Nintendo Switch uses a custom variant of the X1 (T210). Jetson is the name given to boards for AI uses such as robots and drones. The later X2, Xavier and Orin went mainly into development boards and cars.

### Tegra 2

![A Tegra 2 chip on a circuit board. The die in the middle is marked NVIDIA, T20-H-A2](img/tegra2-xoom.jpg "Tegra 2 (T20-H-A2) on a Motorola Xoom mainboard. Photo: Raimond Spekking, CC BY-SA 4.0, Wikimedia Commons")

| Item | Details |
|---|---|
| CPU | Dual-core ARM Cortex-A9, up to 1GHz |
| NEON | None. The Cortex-A9 implementation in Tegra 2 leaves out ARM's SIMD extension |
| GPU | ULP GeForce. 4 pixel pipelines, 4 vertex pipelines |
| Memory | 32-bit memory controller. LPDDR2-600 or DDR2-667 |
| Graphics API | OpenGL ES 2.0 |
| Cache | L1 32KB/32KB per core, shared L2 1MB |

{{< svg src="tegra2-soc-en.svg" caption="Layout of Tegra 2. A conceptual diagram that draws only what is in the table above. I could not verify the video processing part or the I/O blocks, so I did not draw them" >}}

Products that shipped with it include the Motorola Xoom, the Samsung Galaxy Tab 10.1v and the Asus Eee Pad Transformer.

### grate

There is a project that reimplements the graphics of old Tegra chips as open source. It is called grate, an anagram of Tegra. It describes itself as a collection of tools for reverse engineering the 2D and 3D engines of Tegra 2, 3 and 4. There is an X.Org driver called `xf86-video-opentegra`, and the merge request to get it into Mesa is shown as not yet merged.

### The stream screen

On the November 25 stream he was working on Tegra 2 shaders.

![A screen where Claude Code asks for a choice during work on the Tegra 2 shader compiler](img/stream-tegra2-shader.png "Tegra 2 shader work. Stream screen from November 25, 2026. Source: Code Therapy w/ René Rebe")

This is what can be read from the screen.

- He is looking at shader files inside the `xf86-video-opentegra` source.
- He is checking the ALU decoding of the libcgc disassembler against encodings verified on real hardware.
- The program has stages called MFU, TEX and ALU.
- One hypothesis did not match two existing programs, so he checked whether Nvidia's reference compiler can still be downloaded. What was downloaded is the Linux package for Tegra20 (r16.5).
- The question at the bottom asks how the compiler should handle a shader that exceeds one row of 4 registers. The option marked as recommended is to support only one row for now and raise an error beyond that. The other option is to implement it by guessing from the observed patterns and leave it marked unverified until it is tested on hardware.

I did not manage to find out what MFU, TEX and ALU each do, or what exactly a row is.

## References

- [Code Therapy w/ René Rebe, stream of November 30, 2026](https://www.youtube.com/watch?v=Vgv9SJCj8LU)
- [Bits inside by René Rebe](https://www.youtube.com/@renerebe/videos)
- [Linux kernel driver development: fixing Microsoft Surface Pro Realtek headphone out](https://www.youtube.com/watch?v=a1YkPtfC4LI)
- [ExactCODE about page](https://exactcode.com/about/)
- [T2 SDE Linux Project](https://www.t2linux.com/about.html)
- [T2 SDE (Wikipedia)](https://en.wikipedia.org/wiki/T2_SDE)
- [T2 Linux 24.5 Released (Slashdot)](https://news.slashdot.org/story/24/04/29/2325210/t2-linux-245-released)
- [Intel Itanium IA-64 Support Removed With The Linux 6.7 Kernel (Phoronix)](https://phoronix.com/news/Intel-IA-64-Removed-Linux-6.7)
- [Tegra (Wikipedia)](https://en.wikipedia.org/wiki/Tegra)
- [NVIDIA's Tegra 2 Take Two: The GeForce ULV GPU (AnandTech)](https://www.anandtech.com/show/4098/nvidias-tegra-2-take-two-more-architectural-details-and-design-wins/3)
- [Motorola Xoom - nvidia Tegra 2 T20-H-A2 on main board (Wikimedia Commons)](https://commons.wikimedia.org/wiki/File:Motorola_Xoom_-_nvidia_Tegra_2_T20-H-A2_on_main_board-0121.jpg)
- [grate-driver](https://gitlab.com/grate-driver)
- [grate (NLnet)](https://nlnet.nl/project/Grate/)
