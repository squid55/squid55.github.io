---
title: "BlueField-2 DPU"
date: 2026-12-01T00:30:00+09:00
tags: ["bluefield", "dpu", "smartnic", "secure boot", "uefi", "arm trusted firmware", "firmware"]
target: "NVIDIA BlueField-2"
cover: "img/update-paths-bf3.png"
toc: true
---

These are excerpts from the official documentation, read through the [NVIDIA docs](https://networking-docs.nvidia.com/doca/archive/3-6-0).

{{< note info >}}
BSP 4.17 is the current version, so BlueField-3 material is mixed in.
{{< /note >}}

## What it is

A card that plugs into a server's PCIe slot. Inside it are an ARM computer that runs Linux and a network card, together. The BSP documentation describes it as a combination of two existing parts: an ARM AArch64 processor and a ConnectX network controller.

| Item | Description |
|---|---|
| CPU | 64-bit ARMv8 Cortex-A72, 8 cores |
| Memory | DDR4 16GB or 32GB, ECC, soldered to the board |
| Storage | eMMC 64GB or 128GB |
| Network | ConnectX-6 Dx. Two SFP56 ports or QSFP56, depending on the model |
| Host connection | PCIe Gen 3.0/4.0, x8 or x16 |

![Component side of the BlueField-2 card. A numbered layout drawing](img/card-layout.png "Component side of the MBF2H332A family. 1 DPU chip, 2 PCIe, 3 network ports, 4 port LEDs, 5 DDR4 memory, 6 NC-SI, 7 USB, 8 1GbE OOB management port, 9 RTC battery. Source: NVIDIA BlueField-2 Ethernet DPU User Guide")

The block diagram below is from the DOCA documentation. It shows 400Gb/s and a DPA, so it is drawn for BlueField-3. The overall division into ARM, accelerators, programmable pipeline, PCIe switch and BMC is still a useful reference.

![BlueField DPU hardware block diagram](img/hardware-overview-bf3.png "BlueField DPU hardware overview. Drawn for BlueField-3. Source: NVIDIA DOCA Documentation v3.6.0")

## Three computers in the card

There is more than one firmware.

| | Hardware | Software | Stored in |
|---|---|---|---|
| ARM system | Cortex-A72, DDR4 | ATF, UEFI, Ubuntu, DOCA | eMMC |
| NIC | ConnectX-6 Dx and the embedded switch (eSwitch) | NIC firmware | SPI flash |
| BMC | A management chip. Only on some models | OpenBMC | Separate |

Each of the three is updated separately.

![BlueField internal connection diagram. SoC, RShim, eMMC, SPI flash, external ports](img/system-connections.png "System connections. The RShim inside the SoC has a Boot FIFO and a TM FIFO, reachable from both USB and PCIe. Purple is the boot path, orange is the console and network path. The eMMC has two boot devices and a data partition, and the SPI flash holds the HCA firmware. Source: NVIDIA BlueField BSP v4.17.0")

The software that runs on the ARM side stacks up as shown below. ATF and UEFI at the bottom are the BSP, and above them is Linux.

![Software layout stacked as ATF, UEFI, Linux kernel and user space](img/software-stack.png "BlueField interfaces. The kernel has the ConnectX driver (mlx5), the NVMe driver and the PCIe Root Complex, and OVS, DPDK and SPDK sit in user space. Source: NVIDIA BlueField BSP v4.17.0")

## Boot sequence

![Flow diagram from the BL1 Boot ROM through BL2R, BL2, BL31 and UEFI to the Linux kernel and initramfs](img/boot-process.png "Boot process. Source: NVIDIA BlueField BSP v4.17.0")

Following the table of images that can go into a BFB file shows the order.

```
BL1 (ROM)
 → BL2R     RIoT Core. Used on BlueField-2
 → BL2      Trusted Boot Firmware
 → BL31     EL3 runtime firmware
 → BL33     Non-Trusted Firmware. This is where UEFI is
 → kernel, initramfs
```

BL1 through BL31 are ATF (Arm Trusted Firmware), and the documentation calls ATF and UEFI together the booter. Each image comes paired with a certificate.

![BL1 takes the reset and branches into BL2R, BL2, BL31 and BL33, and UEFI reads the ACPI table name, the boot image path and the kernel arguments](img/bootstream.png "Default bootstream. BL2 loads BL31 and BL33 (UEFI), and UEFI reads the ACPI table name, the boot image path and the kernel arguments. Source: NVIDIA BlueField BSP v4.17.0")

Each stage reads from a different store.

| Store | What it holds |
|---|---|
| eFuse | Public key hash |
| eMMC boot partitions (two) | ATF and UEFI |
| eMMC user area | Kernel, root filesystem |
| SPI flash | NIC firmware |

The eMMC boot partitions are areas that are streamed automatically under hardware control when power comes on. One of the two is primary and the other is backup. A new bootloader is written to the backup side and the roles are swapped. With the watchdog armed, if Linux does not come up within the set time after a reboot, the chip is reset and it goes back to the original partition.

```
mlxbf-bootctl --bootstream bootstream.new --swap --watchdog-swap 60
```

## BFB and RShim

A BFB (BlueField BootStream) bundles the images needed for boot into one file. An installation BFB additionally contains a kernel and an initramfs, and it runs from that initramfs to install the OS on the eMMC and flash the NIC firmware.

RShim is the management interface for handling the card from the outside, such as from the host or the BMC. The documentation says it supports provisioning, ARM core reset and log retrieval. On the host it shows up as a single PCIe device.

```
27:00.0 Ethernet controller: ... BlueField-2 integrated ConnectX-6 Dx network controller
27:00.3 DMA controller: ... BlueField-2 SoC Management Interface
```

Installation works by pushing the BFB into RShim from the host.

```
bfb-install --bfb <image>.bfb --config bf.cfg --rshim rshim0
```

The example output in the documentation prints `INFO[BL2]: boot mode (rshim)`. There is a separate path that boots from a stream coming in over RShim instead of from the eMMC.

RShim is not the only path for loading software. The figure below is a photo of a BlueField-3 card, but the paths are described in the same way. They go in through the RJ45 management port to the BMC or ARM, through the high-speed network ports to ARM, and over PCIe from the host.

![A card photo with arrows drawn from the RJ45, the network ports and PCIe into the chips](img/update-paths-bf3.png "Paths for updating software. Photo of a BlueField-3 card. Source: NVIDIA BlueField BSP v4.17.0")

## Secure boot

The documentation explains it as follows. ROM code that cannot be modified is the root of trust. The ROM verifies the public key, which lives outside the chip, against the public key hash written in eFuse, and authenticates the first code with that key. After that, each stage verifies the next stage before handing over execution.

The installation documentation says that all newer BlueField-2 and all BlueField-3 devices have secure boot enabled, and that they boot only if every image, including ATF/UEFI and the Linux kernel, is signed.

```
sudo mlxbf-bootctl | grep lifecycle
lifecycle state: GA Secured
```

Bootloader updates go through this chain too. The capsule file is signed with an NVIDIA key, and only after UEFI verifies the signature at the next boot is it written to the eMMC boot partition.

Verification from UEFI to the kernel uses the certificates in the UEFI db. There is a separate chapter on this part and I have not read it yet.

## Modes of operation

| Mode | Host is | ARM cores |
|---|---|---|
| NIC mode | Trusted | On BlueField-2 they are powered on but do not function |
| DPU mode | Trusted | Running. The default on DPU models |
| Zero Trust mode | Restricted | Running. DPU mode plus host isolation |

In DPU mode the ARM side owns the NIC's resources and functions. The data path is split in two.

- Traffic between the host and the network initially goes through a representor and passes through the ARM processor. This is the slow path.
- Once the ARM side installs rules in the eSwitch, packets are handled directly in the eSwitch without going through ARM. This is the fast path.
- The virtual switch on ARM can handle and classify only the first packet of a new flow, and hand the rest over to eSwitch rules.

![The eSwitch between HOST and ARM. The green line passes only through the eSwitch and the red line goes through OVS on ARM](img/dpu-mode.png "DPU mode. Green is offloaded traffic, red is the slow path. Source: NVIDIA BlueField BSP v4.17.0")

The figure in the DOCA documentation shows in more detail what a representor is. For PF0 and each of VF0 to VF2 on the host side, there is a matching interface on the ARM side (`pf0hpf`, `pf0vf0` and so on), and the physical port is `p0`.

![The mapping between the host's PF and VFs and the representors on the ARM side, with OVS and the E-Switch](img/representors.png "Kernel representor model. Red arrows are packets going through the representors, green arrows are packets after the rule has been offloaded to the embedded switch. Source: NVIDIA DOCA Documentation v3.6.0")

The DOCA Flow documentation makes the same distinction. On the fast path a packet passes only through the pipes inside the E-Switch. On the slow path a packet that matches no rule goes up to software through RSS, and software sends it back out.

![A path that passes only through the pipes in the E-Switch FDB](img/flow-fast-path.png "The DOCA Flow fast path. Source: NVIDIA DOCA Documentation v3.6.0")

![A path where a miss in the E-Switch goes up to the application's receive queue and comes back down through the transmit queue](img/flow-slow-path.png "The DOCA Flow slow path. Source: NVIDIA DOCA Documentation v3.6.0")

At startup the network toward the host is blocked, and it opens only once the virtual switch on ARM loads the default rules.

The default DPU mode trusts the host. Zero Trust mode can restrict the host from each of the following, one by one.

- Port ownership
- Access to hardware counters
- Tracer functionality
- The RShim interface
- Flashing firmware from the host

In this mode the card has to be managed from the ARM cores or over the BMC connection.

## References

[NVIDIA BlueField-2 Ethernet DPU User Guide](https://networking-docs.nvidia.com/bluefield2hw)

- [Supported Interfaces](https://networking-docs.nvidia.com/bluefield2hw/supported-interfaces)
- [Specifications](https://networking-docs.nvidia.com/bluefield2hw/specifications)

[NVIDIA BlueField BSP v4.17.0](https://networking-docs.nvidia.com/bsp/4.17.0)

- [BlueField Software Overview](https://networking-docs.nvidia.com/bsp/4.17.0/bluefield-software-overview)
- [Modes of Operation](https://networking-docs.nvidia.com/bsp/4.17.0/modes-of-operation)
- [Appendix - BlueField Boot Flow and BFB Format](https://networking-docs.nvidia.com/bsp/4.17.0/appendix-bluefield-boot-flow-and-bfb-format)
- [Secure Boot](https://networking-docs.nvidia.com/bsp/4.17.0/secure-boot)
- [Updating Platform Firmware](https://networking-docs.nvidia.com/bsp/4.17.0/updating-platform-firmware)
- [SoC Management Interface (RShim)](https://networking-docs.nvidia.com/bsp/4.17.0/soc-management-interface-rshim)
- [Deploying BlueField Software from Host](https://networking-docs.nvidia.com/bsp/4.17.0/deploying-bluefield-software-from-host)
- [Types and Methods of Updating BlueField Software Image](https://networking-docs.nvidia.com/bsp/4.17.0/types-and-methods-of-updating-bluefield-software-image)

[NVIDIA DOCA Documentation v3.6.0](https://networking-docs.nvidia.com/doca/archive/3-6-0)

- [Hardware Architecture](https://networking-docs.nvidia.com/doca/archive/3-6-0/hardware-architecture)
- [DPU Kernel Representors Model](https://networking-docs.nvidia.com/doca/archive/3-6-0/dpu-kernel-representors-model)
- [DOCA Flow](https://networking-docs.nvidia.com/doca/archive/3-6-0/doca-flow)
