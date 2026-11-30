---
title: "Qualcomm QCS6490"
date: 2026-12-01T04:00:00+09:00
tags: ["qualcomm", "qcs6490", "radxa dragon q6a", "v4l2", "iris", "venus", "camss", "linux kernel"]
target: "Radxa Dragon Q6A (QCS6490)"
cover: "img/qcs6490-chip.png"
toc: true
---

Qualcomm QCS6490이 들어간 보드를 주문했다. 이 칩에 들어 있는 비디오 코덱, 카메라 처리, 전원 관리 블록을 리눅스 커널 드라이버로 직접 돌려 보려고 한다. 최종 목표는 그 드라이버에 패치를 보내 리눅스 커널에 기여하는 것이다.

{{< note info >}}
보드는 아직 도착하지 않았다. 이 글은 공식 문서와 커널 소스를 읽은 내용이다. 실기에서 확인한 것은 없다.
{{< /note >}}

## 칩

QCS6490과 QCM6490은 같은 제품 소개서에 함께 나온다. 블록도에서 모뎀 칸에 `Modem (QCM6490)`이라고 적혀 있다. 모뎀은 QCM6490에만 있다.

![QCM6490/QCS6490 블록도](img/qcs6490-block-diagram.png "QCM6490/QCS6490 블록도. 출처: Qualcomm QCS6490/QCM6490 Product Brief (87-28733-1 Rev. B)")

아래는 칩의 실물이다.

![QCS6490 칩의 윗면. Qualcomm 로고와 각인이 보인다](img/qcs6490-package.png "QCS6490 칩의 윗면")

제품 소개서에 적힌 내용이다.

| 항목 | 내용 |
|---|---|
| CPU | Kryo 670. 2.7GHz 1개, 2.4GHz 3개, 1.9GHz 4개 |
| 공정 | 6nm |
| GPU | Adreno 643, 812MHz |
| VPU | Adreno 633 |
| ISP | Qualcomm Spectra 570L |
| DPU | Adreno 1075 |
| AI | 6세대 Qualcomm AI Engine, Hexagon DSP |
| 메모리 | LPDDR5 또는 LPDDR4x |

대상 분야는 운송·물류, 창고, 소매, 제조, 의료, 전자상거래로 적혀 있다.

## 메인라인 커널에 올라온 제품

리눅스 커널의 `arch/arm64/boot/dts/qcom/`에서 이 칩 계열을 쓰는 디바이스 트리를 찾았다. media 트리의 `next`, 2026년 11월 25일 기준이다. 제품 이름은 각 파일의 `model` 문자열을 그대로 옮겼다. 날짜는 파일이 커널에 처음 들어온 달이다.

커널은 이 계열을 `kodiak.dtsi` 하나로 기술한다. 원래 이름은 `sc7280.dtsi`였고 2025년 10월에 kodiak으로 바뀌었다. QCS6490, QCM6490, SC7280, SM7325 보드가 모두 이 파일을 포함한다.

**QCS6490**

| 회사 | 제품 (`model`) | 추가 |
|---|---|---|
| Qualcomm | Robotics RB3gen2 | 2023-11 |
| Radxa | Radxa Dragon Q6A | 2025-09 |
| Thundercomm | Thundercomm RUBIK Pi 3 | 2025-11 |
| Thundercomm | Thundercomm AI Mini PC G1 IoT | 2026-02 |
| Vicharak | Vicharak Axon Mini | 2026-06 |

**QCM6490** (모뎀 포함)

| 회사 | 제품 (`model`) | 추가 |
|---|---|---|
| Fairphone | Fairphone 5 | 2023-09 |
| Qualcomm | QCM6490 IDP | 2023-11 |
| SHIFT | SHIFT SHIFTphone 8 | 2024-05 |
| Particle | Particle Tachyon | 2025-09 |

**SM7325** (스마트폰용)

| 회사 | 제품 (`model`) | 추가 |
|---|---|---|
| Nothing | Nothing Phone (1) | 2024-10 |
| Motorola | Motorola Edge 30 | 2026-04 |
| Xiaomi | Xiaomi 12 Lite 5G | 2026-06 |
| Xiaomi | Xiaomi 11 Lite 5G NE | 2026-07 |

**SC7280** (크롬북용)

| 회사 | 제품 (`model`) | 추가 |
|---|---|---|
| Qualcomm | sc7280 IDP SKU1, SKU2 platform | 2021-03, 2021-08 |
| Qualcomm | sc7280 CRD platform, CRD Pro platform | 2022-03, 2022-12 |
| Google | Google Herobrine | 2022-02 |
| Google | Google Villager (LTE 모델 포함) | 2022-03 |
| Google | Google Evoker (LTE 모델 포함) | 2022-11 |
| Google | Google Zombie (LTE, NVMe 모델 포함) | 2022-12 |

Google 항목은 크롬북 기판의 코드명이다. 어느 제조사의 어떤 상품으로 팔렸는지는 확인하지 못했다.

QCS6490 보드들도 SoC 호환 문자열로는 `qcom,qcm6490`을 쓴다. Dragon Q6A의 `compatible`은 `"radxa,dragon-q6a", "qcom,qcm6490"`이다.

이 목록은 누군가 메인라인에 디바이스 트리를 올린 제품만 보여 준다. 이 칩을 쓰지만 메인라인에 올라오지 않은 제품은 여기에 없다.

삼성 Galaxy A52s 5G가 그런 예다. GSMArena의 사양 페이지는 이 폰의 칩셋을 Qualcomm SM7325 Snapdragon 778G 5G로 적는다. 위 표의 SM7325와 같은 칩이다. 커널에서 이 계열(`kodiak.dtsi`를 포함하는 파일) 가운데 삼성 제품의 디바이스 트리는 없다. 같은 디렉터리에 삼성 제품이 31개 있지만 모두 다른 칩이다.

## 쓰려는 것

칩 안의 블록과 그 드라이버가 목적이다.

| 칩 안의 블록 | 커널 드라이버 | 할 일 |
|---|---|---|
| 비디오 코덱 (VPU와 그 펌웨어) | iris, venus | 디코딩·인코딩을 실제로 돌려 패치를 시험한다 |
| 카메라 인터페이스 (CSI 수신기, ISP 앞단) | camss | 센서를 달아 영상이 들어오는지 확인한다 |
| 그 블록들의 전원·클럭 | 클럭, 전원 도메인, 인터커넥트 드라이버 | 런타임 전원 관리 경로를 시험한다 |

이 블록들은 QEMU에 없다. 지금까지 보낸 패치는 vivid 같은 가상 드라이버가 대상이어서 QEMU로 확인할 수 있었다. iris는 실제 VPU와 펌웨어가 있어야 probe가 된다.

## 보드

Radxa Dragon Q6A 4GB 모델을 2026년 12월 1일에 주문했다.

![Radxa Dragon Q6A의 앞면과 뒷면. 부품과 커넥터 이름이 붙어 있다](img/q6a-board.jpg "Radxa Dragon Q6A의 앞면과 뒷면. 출처: Radxa Dragon Q6A Product Brief, Revision 1.7")

![Radxa Dragon Q6A 시스템 블록도](img/q6a-system-block-diagram.png "Dragon Q6A 시스템 블록도. 출처: Radxa Docs, Dragon Q6A Hardware Information (CC BY 4.0)")

Radxa 문서의 Hardware Information, Power Interface, Boot Options, microSD Card Slot 페이지에서 읽은 것이다.

| 항목 | 내용 |
|---|---|
| 전원 | 12V. USB Type-C(PD 호환, 2A 이상 권장) 또는 3핀 12V 입력 헤더 |
| 부팅 | 기본은 SPI NOR 플래시의 BIOS에서 시작한다. microSD 카드에 시스템이 있으면 거기서 부팅한다 |
| 저장 | microSD 슬롯, eMMC·UFS 모듈 커넥터, M.2 M Key 2230 슬롯, QSPI NOR 플래시 |
| 카메라 | MIPI CSI 4레인 1개, 2레인 2개 |
| 디스플레이 | HDMI, MIPI DSI 4레인 |
| 네트워크 | 기가비트 이더넷, WiFi 6 / BT 5.4 |
| 그 밖 | 40핀 GPIO 헤더, EDL 버튼, PoE 헤더 |

## 커널에서 확인한 것

media 트리(`media-committers`의 `next`)에서 확인했다.

- 보드의 디바이스 트리 `qcs6490-radxa-dragon-q6a.dts`가 들어 있다. 커밋 `ef254b12ec60`, 2025년 9월 29일이다.
- 그 파일에서 `venus` 노드의 `status`가 `okay`다.
- 이 칩의 코덱은 `qcom,sc7280-venus`로 잡힌다. 이 문자열이 venus와 iris 두 드라이버의 지원 목록에 모두 있다.
- venus 쪽 목록에서는 `CONFIG_VIDEO_QCOM_IRIS`가 켜져 있으면 이 항목이 빠진다. 커널 설정에 따라 둘 중 하나가 붙는다.
- iris가 이 칩에서 찾는 펌웨어 파일 이름은 `qcom/vpu/vpu20_p1.mbn`이다.

{{< note todo >}}
확인하지 못한 것: 시리얼 콘솔 핀의 전압, 펌웨어 파일을 구하는 방법, 메인라인 커널을 올리는 절차.
{{< /note >}}

## 참고문서

- [Qualcomm QCS6490 제품 페이지](https://www.qualcomm.com/products/internet-of-things/qcs6490)
- [QCS6490 and QCS5430 Data Sheet (80-23889-1)](https://docs.qualcomm.com/doc/80-23889-1/topic/Introduction.html)
- [GSMArena: Samsung Galaxy A52s 5G 사양](https://m.gsmarena.com/samsung_galaxy_a52s_5g-11039.php)
- [Radxa Dragon Q6A 문서](https://docs.radxa.com/en/dragon/q6a)
- [Radxa Dragon Q6A Hardware Information](https://docs.radxa.com/en/dragon/q6a/hardware-use/hardware-info)
