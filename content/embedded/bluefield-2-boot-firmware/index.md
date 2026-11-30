---
title: "BlueField-2 DPU"
date: 2026-12-01T00:30:00+09:00
tags: ["bluefield", "dpu", "smartnic", "secure boot", "uefi", "arm trusted firmware", "펌웨어"]
target: "NVIDIA BlueField-2"
cover: "img/system-connections.png"
toc: true
---

[NVIDIA docs](https://networking-docs.nvidia.com/doca/archive/3-6-0)를 통한 공식 문서 발췌다.

{{< note info >}}
BSP 4.17은 현재 버전이라 BlueField-3 내용이 섞여 있다.
{{< /note >}}

## 무엇인가

서버의 PCIe 슬롯에 꽂는 카드다. 그 안에 리눅스가 도는 ARM 컴퓨터 한 대와 네트워크 카드가 같이 들어 있다. BSP 문서는 ARM AArch64 프로세서와 ConnectX 네트워크 컨트롤러라는 기존 부품 둘을 합친 것이라고 설명한다.

| 항목 | 내용 |
|---|---|
| CPU | 64비트 ARMv8 Cortex-A72 8코어 |
| 메모리 | DDR4 16GB 또는 32GB, ECC, 기판에 납땜 |
| 저장 | eMMC 64GB 또는 128GB |
| 네트워크 | ConnectX-6 Dx. 모델에 따라 SFP56 두 포트 또는 QSFP56 |
| 호스트 연결 | PCIe Gen 3.0/4.0, x8 또는 x16 |

![BlueField-2 카드의 부품면. 번호가 붙은 배치도](img/card-layout.png "MBF2H332A 계열의 부품면. 1 DPU 칩, 2 PCIe, 3 네트워크 포트, 4 포트 LED, 5 DDR4 메모리, 6 NC-SI, 7 USB, 8 1GbE OOB 관리 포트, 9 RTC 배터리. 출처: NVIDIA BlueField-2 Ethernet DPU User Guide")

아래 블록도는 DOCA 문서에 있는 것이다. 400Gb/s와 DPA가 그려져 있어 BlueField-3 기준 그림이다. ARM, 가속기, 프로그래머블 파이프라인, PCIe 스위치, BMC로 나뉘는 큰 구성은 참고할 수 있다.

![BlueField DPU 하드웨어 블록도](img/hardware-overview-bf3.png "BlueField DPU 하드웨어 개요. BlueField-3 기준. 출처: NVIDIA DOCA Documentation v3.6.0")

## 카드 안의 세 컴퓨터

펌웨어가 하나가 아니다.

| | 하드웨어 | 소프트웨어 | 저장 위치 |
|---|---|---|---|
| ARM 시스템 | Cortex-A72, DDR4 | ATF, UEFI, Ubuntu, DOCA | eMMC |
| NIC | ConnectX-6 Dx와 내장 스위치(eSwitch) | NIC 펌웨어 | SPI 플래시 |
| BMC | 관리용 칩. 일부 모델에만 있다 | OpenBMC | 따로 |

셋이 각각 따로 업데이트된다.

![BlueField 내부 연결도. SoC, RShim, eMMC, SPI 플래시, 외부 포트](img/system-connections.png "시스템 연결. SoC 안의 RShim에 Boot FIFO와 TM FIFO가 있고, USB와 PCIe 양쪽에서 닿는다. 보라색이 부팅 경로, 주황색이 콘솔과 네트워크 경로다. eMMC에는 부트 장치 둘과 데이터 파티션이 있고, SPI 플래시에 HCA 펌웨어가 들어 있다. 출처: NVIDIA BlueField BSP v4.17.0")

ARM 쪽에서 도는 소프트웨어는 아래처럼 쌓인다. 맨 아래 ATF와 UEFI가 BSP이고, 그 위가 리눅스다.

![ATF, UEFI, 리눅스 커널, 사용자 공간으로 쌓인 소프트웨어 구성도](img/software-stack.png "BlueField의 인터페이스. 커널에 ConnectX 드라이버(mlx5), NVMe 드라이버, PCIe Root Complex가 있고 사용자 공간에 OVS, DPDK, SPDK가 올라간다. 출처: NVIDIA BlueField BSP v4.17.0")

## 부팅 순서

![BL1 Boot ROM에서 BL2R, BL2, BL31, UEFI를 거쳐 리눅스 커널과 initramfs로 이어지는 흐름도](img/boot-process.png "부팅 과정. 출처: NVIDIA BlueField BSP v4.17.0")

BFB 파일에 들어갈 수 있는 이미지 표를 따라가면 순서가 보인다.

```
BL1 (ROM)
 → BL2R     RIoT Core. BlueField-2에서 쓴다
 → BL2      Trusted Boot Firmware
 → BL31     EL3 런타임 펌웨어
 → BL33     Non-Trusted Firmware. UEFI가 여기다
 → 커널, initramfs
```

BL1부터 BL31까지가 ATF(Arm Trusted Firmware)이고, 문서는 ATF와 UEFI를 합쳐 booter라고 부른다. 각 이미지마다 인증서가 짝으로 들어간다.

![BL1에서 리셋을 받아 BL2R, BL2, BL31, BL33으로 갈라지고 UEFI가 ACPI 테이블 이름, 부팅 이미지 경로, 커널 인자를 읽는 그림](img/bootstream.png "기본 부트스트림. BL2가 BL31과 BL33(UEFI)을 로드하고, UEFI가 ACPI 테이블 이름, 부팅 이미지 경로, 커널 인자를 읽는다. 출처: NVIDIA BlueField BSP v4.17.0")

단계마다 읽는 저장소가 다르다.

| 저장소 | 들어 있는 것 |
|---|---|
| eFuse | 공개키 해시 |
| eMMC 부트 파티션 (두 개) | ATF와 UEFI |
| eMMC 사용자 영역 | 커널, 루트 파일시스템 |
| SPI 플래시 | NIC 펌웨어 |

eMMC 부트 파티션은 전원이 들어오면 하드웨어 제어로 자동 스트리밍되는 영역이다. 둘 중 하나가 primary, 다른 하나가 backup이다. 새 부트로더는 backup 쪽에 쓰고 역할을 바꾼다. 워치독을 걸어 두면, 재부팅 뒤 정해진 시간 안에 리눅스가 올라오지 않을 때 칩이 리셋되고 원래 파티션으로 되돌아간다.

```
mlxbf-bootctl --bootstream bootstream.new --swap --watchdog-swap 60
```

## BFB와 RShim

BFB(BlueField BootStream)는 부팅에 필요한 이미지를 한 파일로 묶은 것이다. 설치용 BFB에는 커널과 initramfs가 더 들어 있어서, 그 initramfs에서 돌면서 eMMC에 OS를 설치하고 NIC 펌웨어를 굽는다.

RShim은 호스트나 BMC 같은 바깥 쪽에서 카드를 다루는 관리 인터페이스다. 문서는 프로비저닝, ARM 코어 리셋, 로그 조회를 지원한다고 적는다. 호스트에서는 PCIe 장치 하나로 보인다.

```
27:00.0 Ethernet controller: ... BlueField-2 integrated ConnectX-6 Dx network controller
27:00.3 DMA controller: ... BlueField-2 SoC Management Interface
```

설치는 호스트에서 BFB를 RShim으로 밀어 넣는 방식이다.

```
bfb-install --bfb <이미지>.bfb --config bf.cfg --rshim rshim0
```

문서의 예시 출력에 `INFO[BL2]: boot mode (rshim)` 이 찍힌다. eMMC가 아니라 RShim에서 들어온 스트림으로 부팅하는 경로가 따로 있다.

소프트웨어를 올리는 경로는 RShim만이 아니다. 아래 그림은 BlueField-3 카드 사진이지만 경로는 같은 방식으로 설명되어 있다. RJ45 관리 포트로 BMC나 ARM에, 고속 네트워크 포트로 ARM에, PCIe로 호스트에서 들어간다.

![카드 사진 위에 RJ45, 네트워크 포트, PCIe에서 칩으로 들어가는 화살표를 그린 그림](img/update-paths-bf3.png "소프트웨어를 갱신하는 경로. BlueField-3 카드 사진. 출처: NVIDIA BlueField BSP v4.17.0")

## 시큐어 부팅

문서의 설명은 이렇다. 수정할 수 없는 ROM 코드가 신뢰의 뿌리다. ROM은 칩 밖에 있는 공개키를 eFuse에 기록된 공개키 해시와 대조해 확인하고, 그 키로 첫 코드를 인증한다. 이후 각 단계가 다음 단계를 검증한 뒤 실행을 넘긴다.

설치 문서에는 신형 BlueField-2 전부와 BlueField-3 전부가 시큐어 부팅이 켜져 있고, ATF/UEFI와 리눅스 커널 등 모든 이미지가 서명되어 있어야 부팅된다고 적혀 있다.

```
sudo mlxbf-bootctl | grep lifecycle
lifecycle state: GA Secured
```

부트로더 업데이트도 이 체인을 탄다. 캡슐 파일은 NVIDIA 키로 서명되어 있고, 다음 부팅 때 UEFI가 서명을 확인한 뒤에야 eMMC 부트 파티션에 기록한다.

UEFI에서 커널까지의 검증은 UEFI db의 인증서를 쓴다. 이 부분은 별도 장이 있는데 아직 읽지 않았다.

## 운영 모드

| 모드 | 호스트를 | ARM 코어 |
|---|---|---|
| NIC 모드 | 신뢰 | BlueField-2에서는 켜져 있지만 기능하지 않는다 |
| DPU 모드 | 신뢰 | 동작. DPU 모델의 기본값 |
| Zero Trust 모드 | 제한 | 동작. DPU 모드에 호스트 격리를 더한 것 |

DPU 모드에서는 NIC의 자원과 기능을 ARM 쪽이 소유한다. 데이터 경로는 둘로 나뉜다.

- 호스트와 네트워크 사이의 트래픽은 처음에 리프리젠터(representor)를 거쳐 ARM 프로세서를 지난다. slow path다.
- ARM 쪽이 eSwitch에 규칙을 넣으면 패킷이 ARM을 거치지 않고 eSwitch에서 바로 처리된다. fast path다.
- ARM 위의 가상 스위치는 새 흐름의 첫 패킷만 처리해 분류하고, 나머지는 eSwitch 규칙으로 넘길 수 있다.

![HOST와 ARM 사이의 eSwitch. 초록 선은 eSwitch만 지나고 빨간 선은 ARM의 OVS를 거친다](img/dpu-mode.png "DPU 모드. 초록이 오프로드된 트래픽, 빨강이 slow path다. 출처: NVIDIA BlueField BSP v4.17.0")

리프리젠터가 무엇인지는 DOCA 문서의 그림이 더 자세하다. 호스트 쪽의 PF0와 VF0~2마다 ARM 쪽에 짝이 되는 인터페이스(`pf0hpf`, `pf0vf0` 등)가 있고, 물리 포트는 `p0` 이다.

![호스트의 PF, VF와 ARM 쪽 리프리젠터의 대응, OVS와 E-Switch를 그린 그림](img/representors.png "커널 리프리젠터 모델. 빨간 화살표는 리프리젠터를 거치는 패킷, 초록 화살표는 규칙이 내장 스위치로 오프로드된 뒤의 패킷이다. 출처: NVIDIA DOCA Documentation v3.6.0")

DOCA Flow 문서에도 같은 구분이 나온다. fast path는 패킷이 E-Switch 안의 파이프만 지나고, slow path는 규칙에 맞지 않은 패킷이 RSS로 소프트웨어에 올라갔다가 소프트웨어가 다시 내보낸다.

![E-Switch FDB 안의 파이프만 지나는 경로](img/flow-fast-path.png "DOCA Flow의 fast path. 출처: NVIDIA DOCA Documentation v3.6.0")

![E-Switch에서 miss가 나 응용 프로그램의 수신 큐로 올라갔다가 송신 큐로 내려오는 경로](img/flow-slow-path.png "DOCA Flow의 slow path. 출처: NVIDIA DOCA Documentation v3.6.0")

시작할 때는 호스트로 가는 네트워크가 막혀 있고, ARM 위의 가상 스위치가 기본 규칙을 로드해야 열린다.

기본 DPU 모드는 호스트를 신뢰한다. Zero Trust 모드는 호스트에게 다음을 하나씩 제한할 수 있다.

- 포트 소유권
- 하드웨어 카운터 접근
- 트레이서 기능
- RShim 인터페이스
- 호스트에서의 펌웨어 플래시

이 모드에서는 카드를 ARM 코어나 BMC 연결로 관리해야 한다.

## 읽은 문서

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
