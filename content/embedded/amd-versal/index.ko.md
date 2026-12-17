---
title: "AMD Versal"
date: 2026-12-04T19:00:00+09:00
tags: ["versal", "amd", "xilinx", "fpga", "plm", "secure boot", "linux-xlnx", "메인라인"]
target: "AMD Versal adaptive SoC"
cover: "img/boot-phase3.png"
toc: true
---

앞쪽은 [AMD 기술 문서](https://docs.amd.com/)의 발췌다. 뒤쪽 두 절은 메인라인 커널과 AMD의
vendor kernel을 직접 대조한 결과다. 보드에서 확인한 것은 없다. 문서와 공개 저장소만 읽었다.

{{< note info >}}
읽은 문서는 UG1304 2026.2판과 AM011 Rev 2.0이다. 1세대 Versal을 기준으로 적었고, Gen 2가
다른 곳은 따로 표시했다.
{{< /note >}}

## 무엇인가

ARM CPU와 FPGA가 한 칩에 들어 있다. 예전 이름은 Xilinx이고, 앞 세대가 Zynq UltraScale+ MPSoC다.
그래서 리눅스 커널에서는 `xilinx`, `zynqmp`, `xlnx` 라는 이름으로 남아 있다.

| 블록 | 내용 |
|---|---|
| PS (Processing System) | 응용 프로세서(APU)와 실시간 프로세서(RPU) |
| APU | Arm Cortex-A72 2코어. Gen 2는 Cortex-A78AE |
| RPU | Arm Cortex-R5F 2코어. 둘을 따로 쓰거나 lock-step으로 묶는다. Gen 2는 Cortex-R52 |
| PMC (Platform Management Controller) | 부팅, 설정, 보안, 감시를 맡는 별도의 관리 장치 |
| PL (Programmable Logic) | FPGA 부분 |
| NoC (Network on Chip) | 블록 사이를 잇는 칩 내부 네트워크. PLM이 부팅 초기에 NoC와 DDR 컨트롤러를 설정한다 |

AM011은 PMC를 두고 이렇게 적는다.

> The PMC is in all devices and is required for all operating modes.

## PMC: 칩 안의 관리자

Zynq UltraScale+에서 CSU와 PMU가 하던 일을 PMC 하나가 맡는다. 안에 프로세서가 둘 있다.

| | 무엇인가 | 무엇을 돌리나 |
|---|---|---|
| RCU (ROM Code Unit) | MicroBlaze. 셋을 묶은 TMR 구성 | 고칠 수 없는 BootROM |
| PPU (Platform Processing Unit) | MicroBlaze. 역시 TMR 구성 | PLM 펌웨어 |

PLM(Platform Loader and Manager)은 부팅만 하고 끝나지 않는다. UG1304의 설명이다.

> performs boot and configuration of the AMD Versal device, and then continuously provides
> services after the initial boot and configuration.

부팅이 끝난 뒤에도 전원 상태를 바꾸는 요청은 PMC로 간다. 커널에서 이 firmware를 부르는 코드가
`drivers/firmware/xilinx/` 에 있다.

## 부팅 순서

UG1304는 네 단계로 나눈다.

```
1 Pre-Boot      PMC가 전원을 감지하고 boot mode 핀을 읽는다. RCU만 리셋에서 풀린다
2 Boot Setup    RCU가 BootROM을 실행한다. PDI의 boot header를 검증하고 PLM을 PPU RAM에 올린다
3 Load Platform PPU가 PLM을 실행한다. PDI의 나머지를 읽어 PMC, PS, NoC, DDR을 설정하고
                APU와 RPU의 프로그램을 메모리에 올린다
4 Post-Boot     PLM이 두 번째 PDI를 읽고, 그 뒤로도 계속 남아 서비스를 한다
```

![2단계. RCU가 BootROM을 실행해 boot device에서 PDI를 읽는 그림](img/boot-phase2.png "Phase 2: Boot Setup. 출처: AMD UG1304 Versal Adaptive SoC System Software Developers Guide (2026.2)")

boot header가 틀리면 fallback boot로 넘어간다. BootROM은 PLM을 깨운 뒤 다음 리셋까지 잠든다.

![3단계. PPU가 PLM을 실행해 PDI의 나머지 이미지를 DDR과 PL로 올리는 그림](img/boot-phase3.png "Phase 3: Load Platform. 출처: AMD UG1304 (2026.2)")

여기까지 APU와 RPU는 리셋 상태다. 두 프로세서가 실행할 프로그램을 메모리(DDR, OCM, TCM)에 올려놓는
것은 PLM이다.

![4단계. PLM이 두 번째 boot device에서 PLD.PDI를 읽는 그림](img/boot-phase4.png "Phase 4: Post-Boot. 출처: AMD UG1304 (2026.2)")

4단계 뒤에 PLM이 하는 일로 문서는 PL 전체 재구성, 부분 재구성(DFX), 전원 관리, subsystem 재시작,
오류 관리를 든다.

부팅 장치는 AM011 목차 기준으로 JTAG, OSPI, QSPI, SD, eMMC, SelectMAP이다.

## PDI

> The boot image for Versal devices is called a PDI

PDI(Programmable Device Image)는 이미지 여러 개를 묶은 파일이고, 이미지는 다시 partition으로 나뉜다.
전원을 켤 때 읽는 PDI에는 boot header, PLM, 그리고 subsystem 이미지가 들어 있다. 문서가 드는
내용물은 PLM, PL 설정, TF-A, U-Boot, 리눅스 커널, rootfs, device tree다.

partition에는 CDO 파일이나 APU, RPU의 ELF가 들어간다. PLM이 CDO를 읽어 PMC와 PS에 설정을 적용한다.

Gen 2는 Boot.PDI와 PLD.PDI로 나누는 segmented configuration이 기본이다.

## 시큐어 부팅

> The root of trust starts with the BootROM, which authenticates and/or decrypts the PLM
> depending on the secure boot mode selected.

방식이 둘이고 함께 쓸 수 있다.

| | 강제하는 것 |
|---|---|
| A-HWRoT (Asymmetric) | RSA 또는 ECDSA로 인증된 이미지만 부팅한다 |
| S-HWRoT (Symmetric) | PLM과 MetaHeader가 eFUSE의 black key로 암호화된 이미지만 부팅한다 |

문서에 나오는 알고리즘은 RSA-4096, ECDSA NIST P-384, SHA3/384, AES-GCM 256비트다. S-HWRoT에는
PUF KEK가 필요하다. 시큐어 부팅을 쓰지 않을 때도 SHA-3 무결성 검사는 할 수 있다.

## 리눅스 스택

![Versal의 리눅스 소프트웨어 스택](img/linux-stack.png "Linux Software Development Stack for Versal Devices. 출처: AMD UG1304 (2026.2)")

TF-A는 EL3에서 돌고, 전원 상태 요청을 IPI로 PMC에 넘긴다. APU가 Zynq UltraScale+와 같은 AArch64라
커널의 많은 부분을 그 세대와 같이 쓴다.

AMD는 커널을 자기 저장소 [linux-xlnx](https://github.com/Xilinx/linux-xlnx)에서 낸다. 릴리스마다
LTS 커널 하나에 올라탄다.

| 릴리스 | 커널 | U-Boot | TF-A |
|---|---|---|---|
| 2024.1 | 6.6 | 2024.01 | 2.10 |
| 2025.1 | 6.12 | 2025.01 | 2.12 |
| 2026.1 | 6.18 | 2026.1 | 2.14 |

## 메인라인에 있는 것

커널 v7.4-rc2에서 `"xlnx,versal` 또는 `"amd,versal` compatible을 가진 드라이버를 찾으니 27개다.

| 분야 | 파일 |
|---|---|
| firmware 호출 | `drivers/firmware/xilinx/zynqmp.c` |
| FPGA | `drivers/fpga/versal-fpga.c` |
| clock, reset, pin | `clk/zynqmp/clkc.c`, `clk/xilinx/clk-xlnx-clock-wizard.c`, `reset/reset-zynqmp.c`, `pinctrl/pinctrl-zynqmp.c` |
| Ethernet | `net/ethernet/cadence/macb_main.c` |
| 저장 | `mmc/host/sdhci-of-arasan.c`, `ufs/host/ufs-amd-versal2.c`, `spi/spi-cadence-quadspi.c`, `spi/spi-zynqmp-gqspi.c` |
| PCIe | `pci/controller/pcie-xilinx-cpm.c`, `pci/controller/dwc/pcie-amd-mdb.c` |
| USB | `usb/dwc3/dwc3-xilinx.c` |
| EDAC | `edac/versal_edac.c`, `edac/versalnet_edac.c` |
| sensor | `iio/adc/versal-sysmon.c` |
| RPU | `remoteproc/xlnx_r5_remoteproc.c`, `mailbox/zynqmp-ipi-mailbox.c` |

메인라인 device tree에 있는 Versal 보드는 Versal NET 평가 보드 하나다. 나머지 보드는 vendor kernel에만
있다. `MAINTAINERS` 의 `ARM/ZYNQ ARCHITECTURE` 항목이 이름에 `zynq` 나 `xilinx` 가 들어간 파일을 모두
잡고, 관리자는 Michal Simek이다.

## vendor kernel에 없는 수정

vendor kernel은 릴리스 때의 LTS에서 멈춘다. 그 뒤 메인라인에 들어간 수정이 얼마나 빠져 있는지 세어 봤다.
LLM(Claude)에게 스크립트를 짜게 해서 대조했다.

방법은 이렇다. 위 27개 파일에서 v6.6 이후의 커밋 가운데 `Fixes:` 태그가 있거나 제목에 fix가 들어간 것을
모으니 145건이다. 각 커밋의 제목이 vendor branch의 같은 파일 이력에 있는지 봤다.

| vendor branch | 기반 | 이미 포함 | 백포트됨 | 없음 | 해당 없음 |
|---|---|---|---|---|---|
| `xlnx_rebase_v6.6_LTS` | 6.6.80 | 0 | 15 | 70 | 60 |
| `xlnx_rebase_v6.12_LTS` | 6.12.70 | 21 | 34 | 58 | 32 |
| `xlnx_rebase_v6.18_LTS` | 6.18.40 | 68 | 28 | 40 | 9 |

「해당 없음」은 고치는 대상 코드가 그 branch에 없거나 파일 자체가 없는 경우다.

「없음」이 곧 버그라는 뜻은 아니다. 제목만 대조했고, 주석이나 kernel-doc만 고친 것도 섞여 있고,
`macb` 와 `cadence-quadspi` 는 다른 회사 칩도 쓰는 드라이버라 Versal과 상관없는 수정이 들어 있다.

코드를 열어 확인한 것은 하나다. `mailbox: zynqmp-ipi: Fix out-of-bounds access in mailbox cleanup loop`
(0aead8197f, 2025-09)는 한 줄짜리 수정이다.

```c
-	i = pdata->num_mboxes;
+	i = pdata->num_mboxes - 1;
```

`xlnx_rebase_v6.6_LTS` 의 `zynqmp_ipi_free_mboxes()` 에는 고치기 전 줄이 그대로 있고,
`xlnx_rebase_v6.12_LTS` 에는 고친 줄이 있다.

제목 대조로 6.6 branch에 없다고 나온 것 가운데 Xilinx 전용 코드의 수정을 몇 개 적는다. 이쪽은 코드로
확인하지 않았다.

| 커밋 | 제목 |
|---|---|
| de87ba848d | EDAC/versal: Check user-supplied data before injecting an error |
| 57b0302240 | PCI: xilinx-cpm: Fix IRQ domain leak in error path of probe |
| 38d6e60b6f | usb: dwc3: xilinx: Prevent spike in reset signal |
| 7c2e86f7b5 | clk: clocking-wizard: Fix output clock register offset for Versal platforms |
| 38dd6ccfdf | remoteproc: xlnx: Only access buffer information if IPI is buffered |
| e9438ab532 | gpio: zynq: fix runtime PM leak on request error path |

vendor kernel에서 이상한 동작을 보면, 그 파일의 메인라인 이력부터 보는 것이 순서다.

```bash
git log --oneline v6.6..origin/master -- drivers/mailbox/zynqmp-ipi-mailbox.c
```

## 버그를 어디로 보내나

| 버그가 있는 곳 | 갈 곳 |
|---|---|
| Vivado, bitstream, 하드웨어, PLM | AMD 지원 |
| vendor kernel에만 있는 드라이버 | AMD 지원 |
| 메인라인에도 있는 드라이버 | 커널 mailing list |

`Xilinx/linux-xlnx` 저장소는 issue가 꺼져 있다. AMD 쪽 공개 통로는
[adaptivesupport.amd.com](https://adaptivesupport.amd.com/s/)의 포럼이다. 메인라인 쪽은
`scripts/get_maintainer.pl` 에 파일을 주면 받는 사람이 나오고, Xilinx 플랫폼 패치는 대개
linux-arm-kernel로 간다.

## 참고문서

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

저장소

- [Xilinx/linux-xlnx](https://github.com/Xilinx/linux-xlnx)
- [Xilinx/u-boot-xlnx](https://github.com/Xilinx/u-boot-xlnx)
- [Xilinx/embeddedsw](https://github.com/Xilinx/embeddedsw)
