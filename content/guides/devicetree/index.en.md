---
title: "What a device tree is"
description: "Dumping the QEMU virt DTB, reading it, editing it, and following it through each boot stage"
date: 2026-10-21T00:46:00+09:00
tags: ["devicetree", "linux", "u-boot", "risc-v", "qemu"]
pdf: "devicetree-20261021.pdf"
---

The PDF below is written in Korean.

I dumped the device tree of the QEMU virt board with `dumpdtb` and took apart its syntax and binary structure. Then I followed what OpenSBI and U-Boot add to it during boot, and how the kernel turns nodes into devices and binds drivers to them. At the end I edited the DTS myself and booted with it.

Related post: [What a bootloader is](../bootloader/index.md)

- Devicetree specification: <https://www.devicetree.org/specifications/>
- Linux v6.12.59: <https://github.com/gregkh/linux/tree/v6.12.59>
