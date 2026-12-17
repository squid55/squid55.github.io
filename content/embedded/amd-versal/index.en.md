---
title: "AMD Versal"
date: 2026-12-04T19:00:00+09:00
tags: ["versal", "amd", "xilinx", "fpga", "plm", "secure boot", "linux-xlnx", "mainline"]
target: "AMD Versal adaptive SoC"
cover: "img/boot-phase3.png"
toc: true
---

The first part is excerpted from the [AMD technical documentation](https://docs.amd.com/). The last two
sections are the result of comparing the mainline kernel against AMD's vendor kernel myself. I have not
verified anything on a board. I only read the documents and the public repositories.

{{< note info >}}
The documents I read are UG1304, 2026.2 edition, and AM011 Rev 2.0. This is written against first-generation
Versal, and places where Gen 2 differs are marked separately.
{{< /note >}}

## What it is

An ARM CPU and an FPGA in one chip. The former name is Xilinx, and the previous generation is the Zynq
UltraScale+ MPSoC. That is why it still appears in the Linux kernel under the names `xilinx`, `zynqmp` and `xlnx`.

| Block | Description |
|---|---|
| PS (Processing System) | The application processor (APU) and the real-time processor (RPU) |
| APU | Arm Cortex-A72, 2 cores. Gen 2 has Cortex-A78AE |
| RPU | Arm Cortex-R5F, 2 cores. The two run separately or are tied together in lock-step. Gen 2 has Cortex-R52 |
| PMC (Platform Management Controller) | A separate management unit in charge of boot, configuration, security and monitoring |
| PL (Programmable Logic) | The FPGA part |
| NoC (Network on Chip) | The on-chip network that connects the blocks. The PLM configures the NoC and the DDR controller early in boot |

AM011 says this about the PMC.

> The PMC is in all devices and is required for all operating modes.

## PMC: the manager inside the chip

The single PMC takes over what the CSU and PMU did on Zynq UltraScale+. It has two processors inside.

| | What it is | What it runs |
|---|---|---|
| RCU (ROM Code Unit) | MicroBlaze. Three of them in a TMR configuration | The BootROM, which cannot be modified |
| PPU (Platform Processing Unit) | MicroBlaze. Also a TMR configuration | The PLM firmware |

The PLM (Platform Loader and Manager) does not stop after boot. UG1304 describes it this way.

> performs boot and configuration of the AMD Versal device, and then continuously provides
> services after the initial boot and configuration.

Even after boot has finished, requests to change the power state go to the PMC. The kernel code that calls
this firmware is in `drivers/firmware/xilinx/`.

## Boot sequence

UG1304 divides it into four phases.

```
1 Pre-Boot      The PMC detects power and reads the boot mode pins. Only the RCU is released from reset
2 Boot Setup    The RCU runs the BootROM. It validates the boot header of the PDI and loads the PLM into PPU RAM
3 Load Platform The PPU runs the PLM. It reads the rest of the PDI, configures the PMC, PS, NoC and DDR,
                and loads the APU and RPU programs into memory
4 Post-Boot     The PLM reads a second PDI, and stays around afterwards to provide services
```

![Phase 2. The RCU runs the BootROM and reads the PDI from the boot device](img/boot-phase2.png "Phase 2: Boot Setup. Source: AMD UG1304 Versal Adaptive SoC System Software Developers Guide (2026.2)")

If the boot header is wrong, it moves on to fallback boot. After waking the PLM, the BootROM sleeps until the
next reset.

![Phase 3. The PPU runs the PLM and loads the remaining images of the PDI into DDR and the PL](img/boot-phase3.png "Phase 3: Load Platform. Source: AMD UG1304 (2026.2)")

Up to this point the APU and RPU are held in reset. It is the PLM that loads the programs the two processors
will run into memory (DDR, OCM, TCM).

![Phase 4. The PLM reads PLD.PDI from the second boot device](img/boot-phase4.png "Phase 4: Post-Boot. Source: AMD UG1304 (2026.2)")

For what the PLM does after phase 4, the document lists full PL reconfiguration, partial reconfiguration (DFX),
power management, subsystem restart and error management.

The boot devices, going by the AM011 table of contents, are JTAG, OSPI, QSPI, SD, eMMC and SelectMAP.

## PDI

> The boot image for Versal devices is called a PDI

A PDI (Programmable Device Image) is a file that bundles several images, and each image is in turn divided
into partitions. The PDI read at power-on contains the boot header, the PLM, and the subsystem images. The
contents the document lists are the PLM, the PL configuration, TF-A, U-Boot, the Linux kernel, the rootfs and
the device tree.

A partition holds a CDO file or an ELF for the APU or RPU. The PLM reads the CDO and applies the configuration
to the PMC and PS.

On Gen 2, segmented configuration, which splits the image into Boot.PDI and PLD.PDI, is the default.

## Secure boot

> The root of trust starts with the BootROM, which authenticates and/or decrypts the PLM
> depending on the secure boot mode selected.

There are two schemes, and they can be used together.

| | What it enforces |
|---|---|
| A-HWRoT (Asymmetric) | Only images authenticated with RSA or ECDSA boot |
| S-HWRoT (Symmetric) | Only images whose PLM and MetaHeader are encrypted with the black key in eFUSE boot |

The algorithms that appear in the document are RSA-4096, ECDSA NIST P-384, SHA3/384 and 256-bit AES-GCM.
S-HWRoT requires a PUF KEK. SHA-3 integrity checking is available even when secure boot is not used.

## Linux stack

![The Linux software stack on Versal](img/linux-stack.png "Linux Software Development Stack for Versal Devices. Source: AMD UG1304 (2026.2)")

TF-A runs at EL3 and passes power state requests to the PMC over IPI. Because the APU is AArch64, the same as
Zynq UltraScale+, much of the kernel is shared with that generation.

AMD ships its kernel from its own repository, [linux-xlnx](https://github.com/Xilinx/linux-xlnx). Each release
rides on one LTS kernel.

| Release | Kernel | U-Boot | TF-A |
|---|---|---|---|
| 2024.1 | 6.6 | 2024.01 | 2.10 |
| 2025.1 | 6.12 | 2025.01 | 2.12 |
| 2026.1 | 6.18 | 2026.1 | 2.14 |

## What is in mainline

Searching kernel v7.4-rc2 for drivers with a `"xlnx,versal` or `"amd,versal` compatible, I found 27.

| Area | Files |
|---|---|
| firmware calls | `drivers/firmware/xilinx/zynqmp.c` |
| FPGA | `drivers/fpga/versal-fpga.c` |
| clock, reset, pin | `clk/zynqmp/clkc.c`, `clk/xilinx/clk-xlnx-clock-wizard.c`, `reset/reset-zynqmp.c`, `pinctrl/pinctrl-zynqmp.c` |
| Ethernet | `net/ethernet/cadence/macb_main.c` |
| Storage | `mmc/host/sdhci-of-arasan.c`, `ufs/host/ufs-amd-versal2.c`, `spi/spi-cadence-quadspi.c`, `spi/spi-zynqmp-gqspi.c` |
| PCIe | `pci/controller/pcie-xilinx-cpm.c`, `pci/controller/dwc/pcie-amd-mdb.c` |
| USB | `usb/dwc3/dwc3-xilinx.c` |
| EDAC | `edac/versal_edac.c`, `edac/versalnet_edac.c` |
| sensor | `iio/adc/versal-sysmon.c` |
| RPU | `remoteproc/xlnx_r5_remoteproc.c`, `mailbox/zynqmp-ipi-mailbox.c` |

The only Versal board in the mainline device trees is the Versal NET evaluation board. The other boards exist
only in the vendor kernel. The `ARM/ZYNQ ARCHITECTURE` entry in `MAINTAINERS` catches every file with `zynq` or
`xilinx` in its name, and the maintainer is Michal Simek.

## Fixes missing from the vendor kernel

The vendor kernel stops at the LTS of its release time. I counted how many of the fixes that went into mainline
after that are missing. I had an LLM (Claude) write a script to do the comparison.

The method is as follows. From the 27 files above, collecting the commits after v6.6 that have a `Fixes:` tag
or have "fix" in the subject gives 145. For each commit I checked whether its subject is in the history of the
same file on the vendor branch.

| vendor branch | Base | Already included | Backported | Missing | N/A |
|---|---|---|---|---|---|
| `xlnx_rebase_v6.6_LTS` | 6.6.80 | 0 | 15 | 70 | 60 |
| `xlnx_rebase_v6.12_LTS` | 6.12.70 | 21 | 34 | 58 | 32 |
| `xlnx_rebase_v6.18_LTS` | 6.18.40 | 68 | 28 | 40 | 9 |

"N/A" means the code being fixed is not on that branch, or the file itself is not there.

"Missing" does not mean there is a bug. I only compared subjects, some of the commits fix only comments or
kernel-doc, and `macb` and `cadence-quadspi` are drivers that other companies' chips also use, so they include
fixes that have nothing to do with Versal.

I opened the code and checked exactly one. `mailbox: zynqmp-ipi: Fix out-of-bounds access in mailbox cleanup loop`
(0aead8197f, 2025-09) is a one-line fix.

```c
-	i = pdata->num_mboxes;
+	i = pdata->num_mboxes - 1;
```

`zynqmp_ipi_free_mboxes()` on `xlnx_rebase_v6.6_LTS` still has the line from before the fix, and
`xlnx_rebase_v6.12_LTS` has the fixed line.

Below are a few fixes to Xilinx-only code that the subject comparison reported as missing from the 6.6 branch.
I have not verified these in the code.

| Commit | Subject |
|---|---|
| de87ba848d | EDAC/versal: Check user-supplied data before injecting an error |
| 57b0302240 | PCI: xilinx-cpm: Fix IRQ domain leak in error path of probe |
| 38d6e60b6f | usb: dwc3: xilinx: Prevent spike in reset signal |
| 7c2e86f7b5 | clk: clocking-wizard: Fix output clock register offset for Versal platforms |
| 38dd6ccfdf | remoteproc: xlnx: Only access buffer information if IPI is buffered |
| e9438ab532 | gpio: zynq: fix runtime PM leak on request error path |

When the vendor kernel behaves strangely, the first step is to look at the mainline history of that file.

```bash
git log --oneline v6.6..origin/master -- drivers/mailbox/zynqmp-ipi-mailbox.c
```

## Where to send a bug

| Where the bug is | Where to go |
|---|---|
| Vivado, bitstream, hardware, PLM | AMD support |
| A driver that exists only in the vendor kernel | AMD support |
| A driver that is also in mainline | The kernel mailing lists |

The `Xilinx/linux-xlnx` repository has issues turned off. The public channel on the AMD side is the forum at
[adaptivesupport.amd.com](https://adaptivesupport.amd.com/s/). On the mainline side, giving a file to
`scripts/get_maintainer.pl` prints the recipients, and Xilinx platform patches usually go to
linux-arm-kernel.

## References

[Versal Adaptive SoC System Software Developers Guide (UG1304)](https://docs.amd.com/r/en-US/ug1304-versal-acap-ssdg)

- [Platform Loader and Manager](https://docs.amd.com/r/en-US/ug1304-versal-acap-ssdg/Platform-Loader-and-Manager)
- [Phase 1: Pre-Boot](https://docs.amd.com/r/en-US/ug1304-versal-acap-ssdg/Phase-1-Pre-Boot)
- [Phase 2: Boot Setup](https://docs.amd.com/r/en-US/ug1304-versal-acap-ssdg/Phase-2-Boot-Setup)
- [Phase 3: Boot and Configuration Sequence by PLM](https://docs.amd.com/r/en-US/ug1304-versal-acap-ssdg/Phase-3-Boot-and-Configuration-Sequence-by-PLM)
- [Phase 4: Loading other PDIs](https://docs.amd.com/r/en-US/ug1304-versal-acap-ssdg/Phase-4-Loading-other-PDIs-Secondary-Boot-PLD.PDI)
- [Programmable Device Image](https://docs.amd.com/r/en-US/ug1304-versal-acap-ssdg/Programmable-Device-Image)
- [Secure Boot](https://docs.amd.com/r/en-US/ug1304-versal-acap-ssdg/Secure-Boot)
- [Trusted Firmware-A](https://docs.amd.com/r/en-US/ug1304-versal-acap-ssdg/Trusted-Firmware-A)
- [Linux Software Stack](https://docs.amd.com/r/en-US/ug1304-versal-acap-ssdg/Linux-Software-Stack)

[Versal Adaptive SoC Technical Reference Manual (AM011)](https://docs.amd.com/r/en-US/am011-versal-acap-trm)

- [PMC Subsystem](https://docs.amd.com/r/en-US/am011-versal-acap-trm/PMC-Subsystem)
- [Application Processing Unit](https://docs.amd.com/r/en-US/am011-versal-acap-trm/Application-Processing-Unit)
- [Real-time Processing Unit](https://docs.amd.com/r/en-US/am011-versal-acap-trm/Real-time-Processing-Unit)
- [Versal Device PMC Compared to Previous Devices](https://docs.amd.com/r/en-US/am011-versal-acap-trm/Versal-Device-PMC-Compared-to-Previous-Devices)
- [Boot Modes and Interfaces](https://docs.amd.com/r/en-US/am011-versal-acap-trm/Boot-Modes-and-Interfaces)

Release Notes for Open Source Components

- [2024.1](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/2919038991)
- [2025.1](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/3277651969)
- [2026.1](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/4019978241)

Repositories

- [Xilinx/linux-xlnx](https://github.com/Xilinx/linux-xlnx)
- [Xilinx/u-boot-xlnx](https://github.com/Xilinx/u-boot-xlnx)
- [Xilinx/embeddedsw](https://github.com/Xilinx/embeddedsw)
