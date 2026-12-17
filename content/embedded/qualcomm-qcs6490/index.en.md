---
title: "Qualcomm QCS6490"
date: 2026-12-01T04:00:00+09:00
tags: ["qualcomm", "qcs6490", "radxa dragon q6a", "v4l2", "iris", "venus", "camss", "linux kernel"]
target: "Radxa Dragon Q6A (QCS6490)"
cover: "img/qcs6490-chip.png"
toc: true
---

I ordered a board built around the Qualcomm QCS6490. I want to run the video codec, camera processing and power management blocks in this chip directly with the Linux kernel drivers. The end goal is to send patches to those drivers and contribute to the Linux kernel.

{{< note info >}}
The board has not arrived yet. This post is what I read in the official documentation and the kernel source. I have not verified anything on real hardware.
{{< /note >}}

## The chip

QCS6490 and QCM6490 appear together in the same product brief. In the block diagram, the modem box is labeled `Modem (QCM6490)`. Only QCM6490 has the modem.

![QCM6490/QCS6490 block diagram](img/qcs6490-block-diagram.png "QCM6490/QCS6490 block diagram. Source: Qualcomm QCS6490/QCM6490 Product Brief (87-28733-1 Rev. B)")

Below is the actual chip.

![Top side of the QCS6490 chip. The Qualcomm logo and markings are visible](img/qcs6490-package.png "Top side of the QCS6490 chip")

This is what the product brief lists.

| Item | Description |
|---|---|
| CPU | Kryo 670. 1 at 2.7GHz, 3 at 2.4GHz, 4 at 1.9GHz |
| Process | 6nm |
| GPU | Adreno 643, 812MHz |
| VPU | Adreno 633 |
| ISP | Qualcomm Spectra 570L |
| DPU | Adreno 1075 |
| AI | 6th-generation Qualcomm AI Engine, Hexagon DSP |
| Memory | LPDDR5 or LPDDR4x |

The target segments are listed as transportation and logistics, warehousing, retail, manufacturing, healthcare and e-commerce.

## Products that made it into the mainline kernel

I searched `arch/arm64/boot/dts/qcom/` in the Linux kernel for device trees that use this chip family. This is as of `next` in the media tree on November 25, 2026. The product names are the `model` string of each file, copied as is. The date is the month the file first entered the kernel.

The kernel describes this family with a single `kodiak.dtsi`. It was originally named `sc7280.dtsi` and was renamed to kodiak in October 2025. QCS6490, QCM6490, SC7280 and SM7325 boards all include this file.

**QCS6490**

| Company | Product (`model`) | Added |
|---|---|---|
| Qualcomm | Robotics RB3gen2 | 2023-11 |
| Radxa | Radxa Dragon Q6A | 2025-09 |
| Thundercomm | Thundercomm RUBIK Pi 3 | 2025-11 |
| Thundercomm | Thundercomm AI Mini PC G1 IoT | 2026-02 |
| Vicharak | Vicharak Axon Mini | 2026-06 |

**QCM6490** (with modem)

| Company | Product (`model`) | Added |
|---|---|---|
| Fairphone | Fairphone 5 | 2023-09 |
| Qualcomm | QCM6490 IDP | 2023-11 |
| SHIFT | SHIFT SHIFTphone 8 | 2024-05 |
| Particle | Particle Tachyon | 2025-09 |

**SM7325** (for smartphones)

| Company | Product (`model`) | Added |
|---|---|---|
| Nothing | Nothing Phone (1) | 2024-10 |
| Motorola | Motorola Edge 30 | 2026-04 |
| Xiaomi | Xiaomi 12 Lite 5G | 2026-06 |
| Xiaomi | Xiaomi 11 Lite 5G NE | 2026-07 |

**SC7280** (for Chromebooks)

| Company | Product (`model`) | Added |
|---|---|---|
| Qualcomm | sc7280 IDP SKU1, SKU2 platform | 2021-03, 2021-08 |
| Qualcomm | sc7280 CRD platform, CRD Pro platform | 2022-03, 2022-12 |
| Google | Google Herobrine | 2022-02 |
| Google | Google Villager (including the LTE model) | 2022-03 |
| Google | Google Evoker (including the LTE model) | 2022-11 |
| Google | Google Zombie (including the LTE and NVMe models) | 2022-12 |

The Google entries are code names of Chromebook boards. I have not verified which manufacturer sold them as which product.

The QCS6490 boards also use `qcom,qcm6490` as the SoC compatible string. The `compatible` of the Dragon Q6A is `"radxa,dragon-q6a", "qcom,qcm6490"`.

This list shows only the products for which someone upstreamed a device tree to mainline. Products that use this chip but never reached mainline are not here.

The Samsung Galaxy A52s 5G is one such example. The GSMArena spec page lists this phone's chipset as Qualcomm SM7325 Snapdragon 778G 5G. That is the same chip as SM7325 in the table above. In the kernel, there is no device tree for a Samsung product in this family (the files that include `kodiak.dtsi`). The same directory has 31 Samsung products, but all of them use other chips.

## What I intend to use

The blocks inside the chip and their drivers are the point.

| Block in the chip | Kernel driver | What to do |
|---|---|---|
| Video codec (the VPU and its firmware) | iris, venus | Actually run decoding and encoding to test patches |
| Camera interface (CSI receiver, ISP front end) | camss | Attach a sensor and check that video comes in |
| Power and clocks for those blocks | Clock, power domain and interconnect drivers | Test the runtime power management paths |

These blocks do not exist in QEMU. The patches I have sent so far targeted virtual drivers such as vivid, so I could check them in QEMU. iris does not probe without the real VPU and its firmware.

## The board

I ordered the 4GB model of the Radxa Dragon Q6A on December 1, 2026.

![Front and back of the Radxa Dragon Q6A, with the parts and connectors labeled](img/q6a-board.jpg "Front and back of the Radxa Dragon Q6A. Source: Radxa Dragon Q6A Product Brief, Revision 1.7")

![Radxa Dragon Q6A system block diagram](img/q6a-system-block-diagram.png "Dragon Q6A system block diagram. Source: Radxa Docs, Dragon Q6A Hardware Information (CC BY 4.0)")

This is what I read on the Hardware Information, Power Interface, Boot Options and microSD Card Slot pages of the Radxa documentation.

| Item | Description |
|---|---|
| Power | 12V. USB Type-C (PD compatible, 2A or more recommended) or a 3-pin 12V input header |
| Boot | By default it starts from the BIOS in the SPI NOR flash. If the microSD card has a system on it, it boots from there |
| Storage | microSD slot, eMMC/UFS module connector, M.2 M Key 2230 slot, QSPI NOR flash |
| Camera | One 4-lane MIPI CSI, two 2-lane |
| Display | HDMI, 4-lane MIPI DSI |
| Network | Gigabit Ethernet, WiFi 6 / BT 5.4 |
| Other | 40-pin GPIO header, EDL button, PoE header |

## What I checked in the kernel

I checked these in the media tree (`next` of `media-committers`).

- The board's device tree, `qcs6490-radxa-dragon-q6a.dts`, is there. Commit `ef254b12ec60`, September 29, 2025.
- In that file the `status` of the `venus` node is `okay`.
- The codec of this chip matches as `qcom,sc7280-venus`. This string is in the supported lists of both drivers, venus and iris.
- In the venus list, this entry is dropped when `CONFIG_VIDEO_QCOM_IRIS` is enabled. One of the two binds, depending on the kernel configuration.
- The firmware file name iris looks for on this chip is `qcom/vpu/vpu20_p1.mbn`.

{{< note todo >}}
Not verified: the voltage of the serial console pins, how to obtain the firmware file, and the procedure for booting a mainline kernel.
{{< /note >}}

## References

- [Qualcomm QCS6490 product page](https://www.qualcomm.com/products/internet-of-things/qcs6490)
- [QCS6490 and QCS5430 Data Sheet (80-23889-1)](https://docs.qualcomm.com/doc/80-23889-1/topic/Introduction.html)
- [GSMArena: Samsung Galaxy A52s 5G specifications](https://m.gsmarena.com/samsung_galaxy_a52s_5g-11039.php)
- [Radxa Dragon Q6A documentation](https://docs.radxa.com/en/dragon/q6a)
- [Radxa Dragon Q6A Hardware Information](https://docs.radxa.com/en/dragon/q6a/hardware-use/hardware-info)
