---
title: "What a bootloader is"
description: "Following the boot from OpenSBI to U-Boot to Linux on QEMU virt, step by step"
date: 2026-10-21T00:45:00+09:00
tags: ["bootloader", "u-boot", "opensbi", "risc-v", "qemu"]
pdf: "bootloader-20261021.pdf"
---

The PDF below is written in Korean.

On QEMU virt, I stopped at each stage that turns a machine fresh out of power-on into the state the kernel expects. With gdb I captured the registers at the moment OpenSBI hands off to U-Boot, then booted Linux from U-Boot with `booti` and got as far as `/init`.

Related post: [What a device tree is](../devicetree/index.md)

- U-Boot v2024.10: <https://github.com/u-boot/u-boot/tree/v2024.10>
- Linux v6.12.59: <https://github.com/gregkh/linux/tree/v6.12.59>
