---
title: "Secure Boot on EN683: From Root of Trust to Kernel"
description: "Secure boot theory and the EN683 boot flow: OTP, chain of trust, key hierarchy, and the SDK signing and verification process"
date: 2026-10-27T02:30:00+09:00
tags: ["secure boot", "en683", "risc-v", "u-boot", "otp"]
pdf: "secure-boot-en683-20261027.pdf"
---

The PDF below is written in Korean.

Following the build scripts of the EN683 SDK and the U-Boot source, I worked out how signatures are verified from the BootROM to the kernel after power-on. The first half is theory such as hashes, signatures, OTP and the chain of trust. The second half is what is actually verified where on the EN683, and the parts I could not confirm from the source.
