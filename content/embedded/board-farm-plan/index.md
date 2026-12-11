---
title: "책상 위 보드 팜: 구성 계획과 배선, 구매 목록"
description: "보드 4대를 10인치 랙에 올리고 PoE 와 labgrid 로 묶는 계획"
date: 2026-12-11
cover: "img/02-slide-deployment-way.jpg"
tags: [board-farm, labgrid, poe, ci, raspberry-pi-5, jetson, risc-v]
target: "Raspberry Pi 5, Jetson Orin Nano, Radxa QCS6490, SiFive RISC-V"
toc: true
---

## 보드 팜이란

보드 팜은 여러 대의 개발 보드를 한곳에 모아 두고, 사람이 손대지 않고도 전원을 켜고
끄고, 시리얼 콘솔을 읽고, 새 이미지를 올려 부팅할 수 있게 만든 설비다. CI 에 붙이면
커밋마다 실제 하드웨어에서 테스트를 돌릴 수 있다.

보드 한 대를 자동으로 다루려면 세 가지가 필요하다.

| 필요한 것 | 내 구성에서 쓰는 방법 |
|---|---|
| 전원 제어 | 관리형 PoE+ 스위치의 포트별 전원 제어 |
| 콘솔 | USB-UART 어댑터로 보드의 UART 를 호스트에 연결 |
| 이미지 배치 | 네트워크 부팅 (TFTP/NFS) |

동작 흐름은 다음과 같다. 커널을 빌드하고, TFTP 폴더에 놓고, PoE 포트로 전원을 다시
넣고, 시리얼로 부트로더를 제어해 네트워크 부팅을 시키고, 테스트를 돌려 로그를 모은
다음 전원을 끊는다.

## 참고한 발표

계획을 세우면서 참고한 발표는 Francesco Cervigni(Neoncomputing)의
[Demystifying Board Farms: Build a Mini Desktop Board Farm With Standard Tools and Hardware](https://osselceu2026.sched.com/event/2RaYr/demystifying-board-farms-build-a-mini-desktop-board-farm-with-standard-tools-and-hardware-francesco-cervigni-neoncomputing)
다. OSS + ELC Europe 2026 에서 2026년 10월 7일에 발표됐고 영상은
[유튜브](https://youtu.be/q8orBsK0fwk)에 있다.

아래 요약은 초록과 세션 페이지에 첨부된
[슬라이드](https://hosted-files.sched.co/osselceu2026/a8/ELCE_2026_10_07_Cervigni_Neoncoputing_Board_Farms.pdf)
48쪽을 읽고 썼다. 영상은 끝까지 보지 못했다.

발표는 LAVA 기반과 labgrid 기반 미니 보드 팜 두 벌을 시연한다. 두 벌 모두 GitLab
CI/CD 와 10인치 랙을 쓴다.

요지는 보드 팜을 개발이 아니라 배포로 접근하라는 것이다. 자체 도구를 만들지 말고
기성 하드웨어와 표준 프레임워크를 쓰고, 구매 목록과 설정을 중심에 둔다.

- 네트워크, USB, 시리얼의 모든 입출력을 키스톤 패치 패널로 통일한다.
- 전원은 PoE 를 적극적으로 쓰고, 스위치의 전력 예산을 계산한다.
- 듀폰 커넥터를 피하고 페룰과 블록 터미널을 쓴다.
- 운영 면에서는 설치 자동화, Tailscale 같은 VPN, 주기적인 설문(DORA 지표)을 든다.

10인치 랙은 선반 하나에 보드 한 대가 한계라고 한다. 자동화에 필요한 부속까지
같이 올려야 하기 때문이다.

![10인치 선반 위의 Raspberry Pi 3](img/01-slide-tray-size.jpg "10인치 선반과 RPi 3 의 크기 비교. 출처: Francesco Cervigni, Demystifying Board Farms, OSS + ELC Europe 2026")

선반 뒤쪽에는 키스톤 틀을 두고 다른 선반과는 그 틀을 통해서만 연결한다. 포트마다
이름을 붙이고, USB 를 뺀 나머지 신호(시리얼, modbus 등)는 되도록 RJ45 로 뽑는다.

![선반 뒤쪽에 키스톤 틀을 단 구성](img/02-slide-deployment-way.jpg "선반 뒤쪽은 키스톤과 관리형 PoE, 앞쪽은 LED 와 버튼. 출처: Francesco Cervigni, Demystifying Board Farms, OSS + ELC Europe 2026")

슬라이드 가운데 하드웨어 쪽 "Development vs. Deployment" 표는 다음과 같다.

| Development | Deployment |
|---|---|
| Custom front panel connectors (DIY) | Trays and keystone board |
| /dev/ttyUSB0 | Find specialized *→ ETH hw and move to addresses (IP, other protocols) |
| Any DIY | Buying list + configuration |
| Dupont connectors | Ferrule and block terminal |

![Development vs. Deployment 표](img/03-slide-dev-vs-deploy.jpg "출처: Francesco Cervigni, Demystifying Board Farms, OSS + ELC Europe 2026")

비슷한 자료로 OSS EU 2022 의
[Board Farms for Everyone](https://static.sched.com/hosted_files/osseu2022/73/OSSEU22%20-%20Board%20Farms%20for%20Everyone.pdf)
이 있다.

## 용어

| 용어 | 뜻 |
|---|---|
| 키스톤 잭 | 규격 틀에 끼우는 소형 커넥터 모듈. RJ45, USB, HDMI, 나사 터미널 타입이 같은 구멍에 맞는다 |
| 키스톤 패치 패널 | 키스톤 구멍만 뚫린 빈 패널. 10인치 랙용은 보통 12포트다 |
| 패널 커넥터 | 패널에 구멍을 내고 나사로 고정하는 관통형 커넥터 |
| 듀폰 커넥터 | 2.54mm 핀 헤더용 점퍼선. 잠금이 없어 상시 운영에는 맞지 않는다 |
| 페룰 | 연선 끝에 압착하는 금속 슬리브. 나사 터미널에 단단히 물리게 한다 |
| 블록 터미널 | 전선을 나사로 조여 고정하는 단자대. 플러그형은 통째로 뺐다 끼울 수 있다 |
| PoE 스플리터 | PoE 랜선을 데이터 RJ45 와 전원 출력으로 나누는 어댑터 |
| labgrid, LAVA | 보드의 전원·콘솔·부팅을 추상화해 테스트를 자동화하는 프레임워크 |

![키스톤 모듈 여러 종류](img/04-slide-keystone.jpg "키스톤 모듈. 출처: Francesco Cervigni, Demystifying Board Farms, OSS + ELC Europe 2026")

![페룰과 압착기](img/05-ferrules.jpg "페룰과 압착기. 위쪽이 절연 슬리브가 있는 것이다. 사진: Simon A. Eugster, CC BY-SA 3.0, Wikimedia Commons")

## 가진 장비

| 구분 | 장비 | 비고 |
|---|---|---|
| 테스트 대상 | Raspberry Pi 5 + Hailo AI HAT (Hailo-8L) | 네트워크 부팅을 공식 지원한다 |
| 테스트 대상 | Jetson Orin Nano | 플래싱에는 리커버리 핀과 USB 가 필요하다 |
| 테스트 대상 | Radxa 의 Qualcomm 보드 (QCS6490 계열) | 부트로더 복구는 EDL 모드 |
| 테스트 대상 | SiFive RISC-V 보드 | U-Boot TFTP 부팅을 예상한다 |
| 거치 | 10인치 8U 랙 (DeskPi RackMate T1) | 선반 유효 크기 약 212 × 200mm, 1U 는 44.45mm |
| 개발 PC | ThinkPad X13 (Ubuntu) | Ghostty + tmux |

Radxa 보드와 SiFive 보드는 정확한 모델명을 아직 확인하지 못했다.

<!-- 사진: 보드 4대를 나란히 놓은 사진 -->
<!-- 사진: 빈 랙 -->

## 구성

```
제어 호스트 (미니 PC: labgrid, TFTP/NFS, CI 러너, Tailscale)
   ├── 관리형 PoE+ 스위치 ── RJ45 ──> 각 보드 (네트워크 + 전원)
   └── 유전원 USB 허브 ── USB-UART 어댑터 ×4 ── 터미널 배선 ──> 각 보드 UART
```

정한 것은 다섯 가지다.

1. 거치는 10인치 랙으로 한다.
2. 전원과 네트워크는 PoE 로 RJ45 하나에 싣는다. 보드를 껐다 켜는 것은 관리형 PoE+
   스위치의 포트별 전원 제어로 한다. 처음에는 USB 릴레이를 생각했는데 버렸다.
3. 시리얼은 듀폰 점퍼선 대신 나사식 블록 터미널과 페룰로 배선한다. 호스트에서는
   `/dev/ttyUSB0` 대신 `/dev/serial/by-id/...` 나 udev 로 고정한 이름을 쓴다.
4. 소프트웨어는 labgrid 를 먼저 쓴다. 가볍고 pytest 기반이다. LAVA 는 KernelCI 연동이
   필요해지면 검토한다.
5. RPi5 한 대로 전원, 콘솔, 네트워크 부팅을 완성한 뒤 SiFive, Jetson, Radxa 순으로
   늘린다.

<!-- 사진: 나노바나나로 만든 예상 구성 이미지. 캡션에 생성 이미지임을 밝힌다 -->

아래부터는 조립하면서 옆에 두고 볼 값들이다. 전부 제조사 문서에서 읽은 값이고
실물로 확인한 것은 없다. 문서끼리 어긋나는 곳은 어긋난다고 적었다.

## 랙

DeskPi 위키의 [RackMate T1](https://wiki.deskpi.com/rackmate/rackmate-t1) 규격이다.

| 항목 | 값 |
|---|---|
| 외형 | 281 × 200 × 451mm (폭 × 깊이 × 높이) |
| 높이 | 8U. 1U 는 44.45mm 이므로 8U 는 355.6mm |
| 랙 나사 | #10-32, 길이 5/16인치 |
| 1U 선반 (DP-0031) | 전체 폭 250mm, 안쪽 폭 212mm, 깊이 200mm, 높이 43mm |

선반에 올릴 수 있는 장비는 폭 212mm, 깊이 200mm 까지다. 스위치를 고를 때 이 크기가
먼저 걸린다.

DeskPi 가 따로 파는 부속 가운데 보드 팜에 쓸 만한 것은 다음과 같다.

| 모델 | 품목 |
|---|---|
| DP-0031 | 1U 선반 |
| DP-0033 | 1U SBC 선반. 받침 216 × 100mm |
| DP-0060 | 12포트 빈 키스톤 패널 |
| DP-0034 | 12포트 CAT6 패치 패널 |
| DP-0044 | D링 케이블 정리 패널 |
| DR-0007 | 1U 40mm 팬 4개 패널 |

DP-0042 는 이름이 PDU 지만 DC 를 채널별 토글 스위치로 나눠 주는 장치다. 원격 제어가
없어서 전원 자동화에는 쓸 수 없다.

{{< note todo >}}
상자에 선반이 몇 장 들어 있는지는 공식 목록을 찾지 못했다. 가진 랙에서 세어 봐야 한다.
{{< /note >}}

층 배정은 아직 가안이다.

| 위치 | 높이 | 올릴 것 |
|---|---|---|
| 맨 위 | 1U | PoE 스위치 |
| | 2U | Jetson Orin Nano |
| | 2U | RPi5 + HAT |
| | 1U | Radxa |
| | 1U | SiFive |
| 맨 아래 | 1U | 미니 PC, USB 허브 |

Jetson 개발 키트는 방열판과 팬, 다리까지 합쳐 103 × 90.5mm 에 높이 34.77mm 다
([캐리어 보드 규격서](https://developer.nvidia.com/downloads/assets/embedded/secure/jetson/orin_nano/docs/jetson_orin_nano_devkit_carrier_board_specification_sp.pdf) 4장).
1U 안쪽 높이에는 들어가지만 위로 배선할 틈이 거의 남지 않는다.

## PoE

### 규격

[Ethernet Alliance 의 802.3bt 개요](https://ethernetalliance.org/wp-content/uploads/2019/12/WP_EA_Overview8023bt_V2p1_FINAL.pdf)에
나오는 값이다.

| 규격 | 스위치가 포트에 내는 전력 | 장치가 받는 전력 |
|---|---|---|
| 802.3af (PoE) | 15.4W | 13W |
| 802.3at (PoE+) | 30W | 25.5W |
| 802.3bt Type 3 | 60W | 51W |
| 802.3bt Type 4 | 90W | 71.3W |

"포트당 30W" 스위치에서 보드가 실제로 쓸 수 있는 것은 25.5W 다. HAT 이나 스플리터의
변환 손실은 여기서 또 빠진다.

표준 PoE 는 스위치가 장치의 식별 저항(25kΩ)을 확인한 뒤에만 전압을 건다. 패시브
PoE 는 확인 없이 항상 전압이 걸려 있어서 PoE 를 모르는 장치를 망가뜨릴 수 있다
([Ethernet Alliance](https://ethernetalliance.org/blog/2018/02/06/the-hazards-of-passive-poe/)).
시리얼을 RJ45 로 뽑을 계획이라면 그 포트에 PoE 케이블이 꽂히는 일이 없어야 한다.

### 전력 계산

| 보드 | 문서의 값 | 출처 |
|---|---|---|
| RPi5 | 최대 약 12W | Raspberry Pi 5 출시 글 |
| Hailo-8L M.2 모듈 | 보통 1.4~1.9W, 최대 6.6W | Hailo 데이터시트 |
| Jetson Orin Nano | 모듈 전력 모드 7W, 15W, 25W(Super) | NVIDIA 블로그 |
| Radxa Dragon Q6A | 최소 18W, USB 3.1 과 PCIe 를 쓰면 24W 이상 권장 | 제품 요약서 |

RPi5 와 Hailo-8L 을 최대로 더하면 18.6W 로 25.5W 안에 들어온다. Jetson 은 25W
모드에 주변 장치를 더하면 25.5W 를 넘을 수 있다. NVIDIA 포럼에서는 `tegrastats` 로
먼저 재 보라고 한다. 15W 모드로 두면 여유가 있다.

세 보드를 최댓값으로 더하면 18.6 + 25.5 + 24 = 68.1W 다. 스위치의 전체 PoE 예산이
이보다 커야 한다. SiFive 는 PoE 를 쓰지 않는다고 보고 뺐다.

## 스위치 고르기

기준은 세 가지다. 선반에 들어가는 크기(폭 212mm 이하), 전체 PoE 예산, 그리고
스크립트로 포트 전원을 켜고 끌 수 있는가.

세 번째는 labgrid 가 무엇을 지원하는지에 달려 있다. labgrid 소스
([b15a677](https://github.com/labgrid-project/labgrid), 2026-12-11)의
`labgrid/driver/power/` 를 보면 PoE 스위치용 백엔드는 둘이다.

| 백엔드 | 방식 | 비고 |
|---|---|---|
| `poe_mib` | SNMP 로 표준 PoE MIB(RFC 3621)의 `pethPsePortAdminEnable` 을 쓴다. OID 는 `1.3.6.1.2.1.105.1.1.1.3.1.<포트>` | Cisco CBS350 에서 시험했다고 적혀 있다. community 가 `private` 로 고정돼 있다 |
| `poe_netgear_plus` | Netgear Plus 스위치의 웹 인터페이스를 HTTP 로 호출 | 지원 모델은 py-netgear-plus 의 목록을 따른다 |

스마트 플러그용으로는 `tapo`(TP-Link Tapo), `shelly_gen1`, `shelly_gen2`, `tplink`
백엔드가 있다. SiFive 를 스마트 플러그로 돌릴 때 이 가운데서 고르면 된다.

폭이 맞는 후보를 찾아봤는데 세 기준을 모두 채우는 것은 없었다.

| 모델 | 크기 (mm) | PoE | 스크립트 제어 |
|---|---|---|---|
| MikroTik CRS112-8P-4S-IN | 200 × 142 × 44 | 8포트, 포트당 450mA, 합계 1.4A | CLI 로 `poe-out=off`, `power-cycle`. SNMP 는 읽기만 문서에 있다 |
| TP-Link SG2210P (v5) | 209 × 126 × 26 | 8포트, 합계 61W | CLI, SNMP. 표준 PoE MIB 지원은 확인하지 못했다 |
| Ubiquiti USW-Ultra-210W | 203 × 76 × 33 | 7포트, 합계 202W | 공식 문서에는 UniFi 컨트롤러뿐이다 |
| Netgear GS308EPP | 158 × 101 × 27 | 8포트, 합계 123W | 웹 화면. `poe_netgear_plus` 지원 목록에 있는지 확인하지 못했다 |

- CRS112 는 포트당 약 22~26W 다(450mA × 48~57V). 기본 어댑터가 28V 라서 802.3af/at
  출력을 내려면 48~57V 전원을 따로 사야 한다. `forced-on` 설정은 패시브 PoE 처럼
  동작하므로 쓰지 않는다.
- SG2210P 는 합계 61W 라 위에서 계산한 68.1W 에 못 미친다.
- Zyxel GS1900-8HP, Netgear GS110TPP 는 폭이 236~250mm 라서 뺐다.

{{< note todo >}}
`poe_mib` 로 실제로 켜고 꺼지는지는 스위치를 받아서 아래 명령으로 확인해야 한다.
사기 전에는 알 수 없었다.
{{< /note >}}

```bash
# 3번 포트의 PoE 를 끈다 (2 = 끔, 1 = 켬)
snmpset -v2c -c private <스위치 IP> 1.3.6.1.2.1.105.1.1.1.3.1.3 i 2
snmpget -v2c -c private <스위치 IP> 1.3.6.1.2.1.105.1.1.1.3.1.3
```

`poe_mib` 가 안 되는 스위치라면 labgrid 의 `rest` 나 `simplerest` 백엔드, 또는 CLI 를
감싼 `ExternalPowerDriver` 로 돌아가야 한다. 그러면 발표가 말한 "설정만으로"에서
벗어난다.

## 보드별 배선

USB-UART 어댑터와 보드 사이는 세 가닥이다. 어댑터의 TX 를 보드의 RX 에, 어댑터의
RX 를 보드의 TX 에, GND 를 GND 에 잇는다. 어댑터의 VCC 는 잇지 않는다.

### Raspberry Pi 5

![Raspberry Pi 5](img/06-rpi5.jpg "Raspberry Pi 5. 사진: SimonWaldherr, CC BY 4.0, Wikimedia Commons")

| 항목 | 값 |
|---|---|
| 콘솔 | 보드의 `UART` 라고 적힌 3핀 디버그 커넥터. JST-SH 1.0mm |
| 핀 | 1번 RX(보드로 들어감), 2번 GND, 3번 TX(보드에서 나옴) |
| 전압, 속도 | 3.3V, 115200 8N1 |
| 리눅스 장치 | `/dev/ttyAMA10`. `/dev/serial0` 이 이것을 가리킨다 |
| 전원 | 5V 5A (USB-C). PoE 는 802.3at 를 지원하지만 HAT 이 따로 필요하다 |

출처는 [디버그 커넥터 규격서](https://datasheets.raspberrypi.com/debug/debug-connector-specification.pdf)와
[UART 설정 문서](https://www.raspberrypi.com/documentation/computers/configuration.html#primary-and-secondary-uart)다.

디버그 커넥터는 설정 없이 켜져 있다. 리눅스 콘솔까지 받으려면 `cmdline.txt` 에
`console=serial0,115200` 이 있어야 한다. 블록 터미널로 뽑으려면 JST-SH 3핀 케이블이
하나 필요하다.

40핀 헤더의 GPIO 14/15(8번, 10번 핀)로 콘솔을 받는 방법도 있다. `config.txt` 에
`enable_uart=1` 을 넣으면, 디버그 커넥터에 케이블이 없을 때 콘솔이 이쪽으로 나온다.
HAT 을 올리면 40핀 헤더가 가려지므로 디버그 커넥터 쪽이 낫다.

PoE HAT 은 문제가 둘 있다.

첫째, 공식 PoE+ HAT 은 Pi 3B+ 와 Pi 4 용이다. Pi 5 는 PoE 핀 위치가 이더넷 잭 옆으로
옮겨져서 맞지 않는다. Pi 5 용으로는 Waveshare 의 PoE HAT (F), (G), (H) 가 있다. 모두
802.3af/at 이고 5V 4.5~5A 를 낸다. 이 HAT 들은 GPIO 헤더로 5V 를 넣기 때문에 Pi 가
전원을 3A 짜리로 본다. Waveshare 위키는 EEPROM 설정에 `PSU_MAX_CURRENT=5000` 을
넣으라고 한다.

둘째, PoE HAT 과 Hailo HAT 을 함께 올려서 됐다는 사례를 찾지 못했다. 공식 문서에는
둘을 같이 쓰는 설명이 없다. [라즈베리 파이 포럼](https://forums.raspberrypi.com/viewtopic.php?t=383524)에는
Waveshare PoE HAT 위에 AI HAT+ 를 올렸더니 `lspci` 에 잡히지 않았다는 글이 둘 있다.
같은 글타래에서 됐다고 한 방법은 Waveshare PoE M.2 HAT+ 에 AI Kit 의 Hailo M.2 카드를
옮겨 꽂는 것 하나다.

{{< note todo >}}
내 Hailo 가 M.2 카드를 뗄 수 있는 것인지 확인해야 한다. 뗄 수 없으면 RPi5 는 PoE
대신 USB-C 전원과 스마트 플러그로 가는 쪽을 생각해야 한다.
{{< /note >}}

### Jetson Orin Nano

출처는 [캐리어 보드 규격서 SP-11324-001 v1.3](https://developer.nvidia.com/downloads/assets/embedded/secure/jetson/orin_nano/docs/jetson_orin_nano_devkit_carrier_board_specification_sp.pdf)과
[사용자 가이드](https://docs.nvidia.com/jetson/orin-nano-devkit/user-guide/latest/howto.html)다.

| 항목 | 값 |
|---|---|
| 전원 잭 | 배럴 5.5 × 2.5mm, 센터 플러스. 9~20V, 최대 3.5A. 기본 어댑터는 19V |
| 콘솔 | 12핀 버튼 헤더(J14)의 3번, 4번 핀. GND 는 7, 9, 11번 |
| 전압, 속도 | 3.3V, 115200 |
| 리눅스 장치 | `ttyTCU0` |
| 자동 켜짐 | 기본값. 전원이 들어오면 바로 부팅한다 |
| 복구 모드 | J14 의 9번(GND)과 10번(FC REC)을 단락한 채 전원을 넣는다 |
| 리셋 | J14 의 7번(GND)과 8번을 잠깐 단락 |

J14 핀 배치는 다음과 같다.

| 핀 | 신호 | 핀 | 신호 |
|---|---|---|---|
| 3 | UART2 RXD (디버그) | 4 | UART2 TXD (디버그) |
| 5 | 자동 켜짐 끄기 | 6 | 자동 켜짐 끄기 |
| 7 | GND | 8 | SYS_RESET |
| 9 | GND | 10 | FORCE_RECOVERY |
| 11 | GND | 12 | SLEEP/WAKE (전원 버튼) |

{{< note warn >}}
3번과 4번의 TX/RX 가 문서마다 반대다. 캐리어 보드 규격서는 3번이 RXD, 4번이 TXD 라고
하고, [Board Automation 문서](https://docs.nvidia.com/jetson/archives/r36.5.2/DeveloperGuide/AT/BoardAutomation.html)는
3번이 TXD, 4번이 RXD 라고 한다. 출력이 안 나오면 두 선을 바꿔 본다.
{{< /note >}}

40핀 헤더의 8번, 10번 핀에도 UART 가 있지만 디버그 콘솔이 아니다. UEFI 와 초기 부팅
로그는 J14 로만 나온다. USB-C 포트도 시리얼 장치로 잡히지만 커널이 뜬 뒤에만 나온다.

전원이 들어오면 바로 켜지는 것이 기본값이라 PoE 포트를 껐다 켜는 것만으로 재부팅이
된다. 5번과 6번에 점퍼를 꽂으면 이 동작이 꺼지므로 꽂지 않는다.

PoE 는 캐리어 보드가 직접 받지 못한다. 802.3at 스플리터로 12V 를 뽑아 배럴 잭에
넣는다. 12V 는 9~20V 범위 안이다. 802.3at 스플리터는 25.5W 가 한계라 12V 에서 약 2A
다. UCTRONICS UC-3AT-NX 는 19V 1.3A 에 5.5 × 2.5mm 플러그인데 Xavier NX 용으로 파는
제품이고 Orin Nano 에서 쓴 사례는 확인하지 못했다.

복구 모드로 넣으려면 9번과 10번을 단락해야 한다. 사람 없이 하려면 이 두 핀에 릴레이가
따로 필요하다. 처음에는 손으로 한다. 호스트에서 `lsusb` 에 `0955:7523`(8GB 모듈)이나
`0955:7623`(4GB)이 보이면 들어간 것이다.

네트워크 부팅은 UEFI 의 PXE 로 한다. Jetson Linux 36.x 문서에 isc-dhcp, tftpd-hpa,
NFS 로 PXE 서버를 꾸미는 절차가 있다
([Flashing Support](https://docs.nvidia.com/jetson/archives/r36.4/DeveloperGuide/SD/FlashingSupport.html)).

### Radxa

{{< note todo >}}
이 절은 보드를 Radxa Dragon Q6A 로 놓고 썼다. 모델이 다르면 값이 전부 달라진다.
{{< /note >}}

출처는 [제품 문서](https://docs.radxa.com/en/dragon/q6a)와
[UART 디버그 문서](https://docs.radxa.com/en/dragon/q6a/system-config/uart-debug)다.

| 항목 | 값 |
|---|---|
| 크기 | 85 × 56mm |
| 전원 | 12V 전용. USB-C(PD 또는 12V 고정), 3핀 전원 헤더, PoE HAT 가운데 하나 |
| 필요 전력 | 최소 18W (12V 1.5A). USB 3.1 과 PCIe 를 쓰면 24W (12V 2A) 이상 |
| 콘솔 | 40핀 헤더 8번(TX), 10번(RX), 6번(GND) |
| 전압, 속도 | 3.3V, 115200 8N1 |
| 부팅 펌웨어 | 온보드 32MB SPI NOR |
| EDL | EDL 버튼을 누른 채 전원을 넣고 뗀다. USB 3.1 Type-A 포트를 A-A 케이블로 호스트에 연결하면 `05c6:9008` 로 잡힌다. 도구는 `edl-ng` |

Qualcomm 계열은 UART 가 1.8V 일 수 있다고 생각했는데, 제품 요약서에는 GPIO 가 전부
3.3V 라고 적혀 있다. UART 문서 자체에는 전압이 적혀 있지 않다. 연결하기 전에 TX 핀을
멀티미터로 재 본다.

PoE 는 Radxa 의 [25W PoE+ HAT 12V](https://radxa.com/products/accessories/25w-poe-plus-hat-12v)가
호환 목록에 이 보드를 올려 두고 있다. 802.3at 이고 12V 2.1A 를 낸다. 스플리터 대신
이것을 쓰면 배선이 하나 준다.

{{< note todo >}}
12V 를 넣으면 버튼 없이 켜지는지는 문서에 명시가 없다. 안 켜지면 PoE 포트로 껐다
켜는 방식이 통하지 않는다. EDL 진입도 버튼을 손으로 눌러야 하고 원격으로 하는 방법은
문서에서 찾지 못했다.
{{< /note >}}

메인라인 커널에는 `arch/arm64/boot/dts/qcom/qcs6490-radxa-dragon-q6a.dts` 가
v6.19-rc1 에 들어갔다(커밋 ef254b12ec60). 이 디바이스 트리에서 콘솔은 uart5 이고
`ttyMSM0` 으로 나온다. 벤더 이미지의 콘솔 이름은 확인하지 못했다.

### SiFive

모델을 확인한 뒤에 채운다. ATX 전원을 쓰는 모델이면 PoE 를 쓸 수 없고 10인치 선반에도
들어가지 않을 수 있다.

## 시리얼 배선과 장치 이름

USB-UART 어댑터를 네 개 꽂으면 `/dev/ttyUSB0` 부터 `/dev/ttyUSB3` 까지 잡히는데,
번호는 꽂은 순서나 부팅 순서에 따라 바뀐다. 어댑터마다 고정된 이름을 붙인다.

어댑터의 일련번호를 먼저 본다.

```bash
udevadm info -q property -n /dev/ttyUSB0 | grep -E 'ID_SERIAL_SHORT|ID_PATH='
ls -l /dev/serial/by-id/
```

일련번호가 어댑터마다 다르면 그 값으로 udev 규칙을 만든다.

```
# /etc/udev/rules.d/70-board-farm.rules
SUBSYSTEM=="tty", ENV{ID_SERIAL_SHORT}=="<RPi5 어댑터 일련번호>",   SYMLINK+="farm/rpi5"
SUBSYSTEM=="tty", ENV{ID_SERIAL_SHORT}=="<Jetson 어댑터 일련번호>", SYMLINK+="farm/orin"
```

```bash
sudo udevadm control --reload && sudo udevadm trigger
ls -l /dev/farm/
```

일련번호가 전부 같게 나오는 어댑터라면 `ID_PATH` 로 허브의 포트 위치에 묶는다. 이때는
어댑터를 허브의 다른 포트로 옮기면 이름이 바뀐다.

labgrid 는 udev 규칙 없이도 `USBSerialPort` 의 `match` 로 같은 일을 한다. 규칙은
`picocom` 이나 `tio` 로 직접 붙을 때를 위한 것이다.

배선할 때는 선마다 양 끝에 같은 라벨을 붙이고, 전원을 넣기 전에 TX 와 RX 가 엇갈려
있는지, VCC 가 비어 있는지 본다.

## 호스트

호스트는 스위치와 같은 망에 있고 TFTP 와 NFS 를 서비스한다. 아래 설정은 Raspberry Pi
문서의 [네트워크 부팅 튜토리얼](https://www.raspberrypi.com/documentation/computers/remote-access.html#network-boot-your-raspberry-pi)에서
가져왔다. 주소는 튜토리얼의 예시(`10.42.0.0/24`, 서버 `10.42.0.211`)다.

```bash
sudo apt install dnsmasq nfs-kernel-server tcpdump
sudo mkdir -p /tftpboot /nfs/rpi5
```

dnsmasq 는 proxy DHCP 로 띄운다. 주소는 기존 공유기가 주고, dnsmasq 는 부팅 정보만
덧붙인다. `dhcp-range` 의 주소는 그 망의 브로드캐스트 주소다.

```
# /etc/dnsmasq.d/board-farm.conf
port=0
dhcp-range=10.42.0.255,proxy
log-dhcp
enable-tftp
tftp-root=/tftpboot
pxe-service=0,"Raspberry Pi Boot"
```

```
# /etc/exports
/nfs/rpi5 *(rw,sync,no_subtree_check,no_root_squash)
/tftpboot *(rw,sync,no_subtree_check,no_root_squash)
```

```bash
sudo systemctl restart dnsmasq
sudo exportfs -ra
```

## RPi5 네트워크 부팅

네트워크 부팅은 EEPROM 의 부트로더가 한다. 보드에 있는 유선 이더넷만 된다. 튜토리얼은
Pi 4 기준으로 쓰여 있고 Pi 5 절이 따로 없다.

1. SD 카드로 한 번 부팅해서 부트로더 설정을 바꾼다.

   ```bash
   sudo rpi-eeprom-config --edit
   ```

   ```
   BOOT_UART=1
   BOOT_ORDER=0xf21
   ```

   `BOOT_ORDER` 는 오른쪽 자리부터 읽는다. `1` 은 SD 카드, `2` 는 네트워크, `f` 는
   처음부터 다시다. `0xf21` 은 SD 카드를 먼저 보고, 없으면 네트워크로 간다.
   `BOOT_UART=1` 은 부트로더가 하는 일을 디버그 UART 로 찍게 한다. 기본 설정에
   `NET_INSTALL_AT_POWER_ON=1` 이 있으면 지운다.

2. 일련번호를 적어 둔다. 부트로더는 TFTP 에서 일련번호 이름의 폴더를 먼저 찾는다.

   ```bash
   grep Serial /proc/cpuinfo | cut -d ' ' -f 2 | cut -c 9-16
   vcgencmd bootloader_config
   ```

3. 호스트에서 부트 파티션과 루트 파일시스템을 놓는다.

   ```bash
   sudo mkdir /tftpboot/<일련번호>
   sudo cp -r <SD 카드의 부트 파티션>/* /tftpboot/<일련번호>/
   sudo rsync -xa <SD 카드의 루트 파티션>/ /nfs/rpi5/
   ```

4. `/tftpboot/<일련번호>/cmdline.txt` 의 `root=` 부터 뒤를 바꾼다. `init=` 이 있으면
   지운다.

   ```
   console=serial0,115200 root=/dev/nfs nfsroot=10.42.0.211:/nfs/rpi5,vers=3 rw ip=dhcp rootwait
   ```

5. `/nfs/rpi5/etc/fstab` 에서 SD 카드 항목을 지우고 부트 폴더를 NFS 로 건다.

   ```
   10.42.0.211:/tftpboot/<일련번호> /boot/firmware nfs defaults,vers=3 0 0
   ```

6. SD 카드를 빼고 전원을 넣는다. 시리얼로 부트로더 로그를, 호스트에서 요청을 본다.

   ```bash
   sudo tcpdump -i <인터페이스> port 67 or port 69
   journalctl -fu dnsmasq
   ```

{{< note todo >}}
Pi 5 가 TFTP 로 어떤 파일을 어떤 순서로 요청하는지는 문서에 목록이 없다. `tcpdump`
로 잡아서 적어 둘 것. 튜토리얼은 부팅이 안 되면 스위치의 STP 를 꺼 보라고 한다.
{{< /note >}}

이것이 되면 커널을 바꾸는 일은 `/tftpboot/<일련번호>/` 의 커널 이미지와 디바이스
트리를 바꿔 놓고 PoE 포트를 껐다 켜는 것이 된다.

## labgrid 설정

RPi5 는 부트로더가 곧바로 네트워크 부팅을 하므로 U-Boot 단계가 없다. 전원을 넣고
로그인 프롬프트를 기다리는 `ShellStrategy` 로 충분하다. 아래는 labgrid 문서의 예시를
이 구성에 맞춘 것이고 아직 돌려 보지 않았다.

```yaml
# environment.yaml
targets:
  rpi5:
    resources:
      USBSerialPort:
        match:
          ID_SERIAL_SHORT: '<RPi5 어댑터 일련번호>'
        speed: 115200
      NetworkPowerPort:
        model: 'poe_mib'
        host: '<스위치 IP>'
        index: 3            # RPi5 가 꽂힌 스위치 포트
    drivers:
      NetworkPowerDriver:
        delay: 5.0          # 끄고 켜는 사이의 초
      SerialDriver: {}
      ShellDriver:
        prompt: 'root@[\w-]+:[^ ]+ '
        login_prompt: ' login: '
        username: 'root'
      ShellStrategy: {}
```

```python
# test_boot.py
def test_boot(target):
    strategy = target.get_driver("ShellStrategy")
    strategy.transition("shell")          # 전원을 껐다 켜고 로그인까지 기다린다
    shell = target.get_driver("ShellDriver")
    stdout, _, rc = shell.run("uname -r")
    assert rc == 0
```

```bash
python3 -m venv ~/labgrid-venv && . ~/labgrid-venv/bin/activate
pip install labgrid
pytest --lg-env environment.yaml test_boot.py
```

U-Boot 로 부팅하는 보드는 `UBootDriver` 와 `UBootStrategy` 를 쓴다. `UBootDriver` 의
`boot_commands` 에 `net: 'run netboot'` 같은 명령을 적어 두면 시리얼로 부트로더를
멈추고 그 명령을 넣어 준다. SiFive 가 여기에 해당할 것이다.

SiFive 를 스마트 플러그로 돌린다면 `NetworkPowerPort` 의 `model` 만 바뀐다.

```yaml
      NetworkPowerPort:
        model: 'shelly_gen2'
        host: 'http://<플러그 IP>'
        index: 0
```

## 조립 순서

RPi5 한 대로 끝까지 가 본 뒤에 나머지를 붙인다.

1. 랙을 조립하고 선반 위치를 정한다. 스위치와 호스트를 올린다.
2. 호스트에 우분투를 깔고 스위치 관리 화면에 들어가 본다. SNMP 를 켠다.
3. `snmpset` 으로 빈 포트의 PoE 가 켜지고 꺼지는지 본다.
4. RPi5 를 USB-C 전원으로 켜고 디버그 커넥터에 USB-UART 를 연결해 콘솔이 나오는지 본다.
5. udev 규칙으로 이름을 고정한다.
6. RPi5 의 EEPROM 을 바꾸고 SD 카드 없이 네트워크로 부팅시킨다.
7. PoE HAT 을 달고 USB-C 전원을 뺀다. 스위치 포트를 껐다 켜서 재부팅되는지 본다.
8. labgrid 의 `test_boot` 가 통과하는지 본다.
9. 듀폰 선으로 임시 연결한 곳을 페룰과 블록 터미널로 바꾸고 라벨을 붙인다.
10. 다음 보드로 넘어간다.

## 구매 목록

랙 다음에 살 것들이다. 위에서 확인한 것을 반영해 처음 목록에서 몇 가지가 바뀌었다.

| 순위 | 품목 | 수량 | 비고 |
|---|---|---|---|
| 1 | 미니 PC (N100급, RAM 16GB) | 1 | |
| 2 | 관리형 PoE+ 스위치 | 1 | 폭 212mm 이하, PoE 예산 68W 이상, 포트 전원을 스크립트로 제어 |
| 2 | 짧은 랜 케이블 (0.25~0.5m) | 6 | |
| 3 | USB-UART 어댑터 (3.3V, 터미널 타입) | 4 | 일련번호가 서로 다른 것 |
| 3 | JST-SH 1.0mm 3핀 케이블 | 1 | RPi5 디버그 커넥터용 |
| 3 | 유전원 USB 허브 (7포트 이상) | 1 | |
| 4 | RPi5 용 PoE HAT | 1 | Hailo 와 같이 쓸 수 있는지 확인한 뒤 |
| 4 | 802.3at PoE 스플리터, 12V 출력, 5.5 × 2.5mm | 1 | Jetson 용 |
| 4 | Radxa 25W PoE+ HAT 12V | 1 | 스플리터로 대신할 수 있다 |
| 4 | 스마트 플러그 | 1 | SiFive 용. labgrid 백엔드가 있는 것 |
| 5 | 추가 선반, 멀티탭, 벨크로 타이, 라벨 | 필요할 때 | |
| 6 | 키스톤 패널, 페룰 압착기 세트, SD-mux, HDMI 캡처 | 나중에 | |

돈을 아끼려면 2순위를 일반 기가비트 스위치와 스마트 플러그 4개로 바꾸고 4순위의 PoE
부품을 빼는 방법이 있다. 이 경우에도 labgrid 설정은 `model` 만 다르다.

## 주의할 점

- 시리얼용 RJ45 와 PoE 랜 포트를 색과 라벨로 구분한다. 패시브 PoE 장비는 UART 를
  망가뜨릴 수 있다.
- 보드의 UART 는 TTL 레벨이다. RS-232 콘솔 서버에 바로 연결하면 안 된다.
- UART 전압을 연결하기 전에 잰다. 위 세 보드는 문서상 3.3V 다.
- Jetson 과 Qualcomm 보드는 메인라인 커널 지원이 제한적이다. 벤더 커널과 메인라인
  가운데 무엇을 돌릴지 보드별로 정해야 한다.
- SNMP community 가 `private` 로 고정이므로 스위치의 관리 포트를 바깥 망에 내놓지
  않는다.

## 아직 정하지 못한 것

- Radxa 보드와 SiFive 보드의 정확한 모델명
- RPi5 에서 PoE 와 Hailo 를 함께 쓰는 방법
- PoE 스위치 모델
- 미니 PC 를 새로 살지
- CI 시스템. GitLab CI, GitHub Actions 셀프호스트 러너 등
