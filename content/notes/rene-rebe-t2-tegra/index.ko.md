---
title: "René Rebe, T2 SDE, 그리고 Tegra"
description: "메인라인이 돌보지 않는 기계에 리눅스를 올리는 개발자의 방송을 보고 찾아본 것들"
date: 2026-12-01T01:00:00+09:00
tags: ["t2 sde", "linux", "kernel", "itanium", "tegra", "risc-v", "리버스 엔지니어링"]
cover: "img/cover.jpg"
toc: true
---

11월 30일 밤에 유튜브에서 리눅스 커널 작업을 생방송하는 채널을 보았다. 화면에 나오는 것들을 하나씩 찾아보면서 적어 둔 것을 정리한다.

## René Rebe

채널 이름은 Code Therapy w/ René Rebe 이다.

- 독일 베를린의 ExactCODE 라는 회사의 대표다. 회사 소개에는 오픈소스 쪽에서 십 년쯤 일하고 기여한 뒤 회사를 세웠다고 적혀 있다. ExactScan, OCRKit 같은 스캔·문서 처리 소프트웨어를 만든다.
- T2 SDE 라는 리눅스 배포판의 주 개발자이자 프로젝트 리더다.
- 회사 소개에 따르면 2015년에 TWAIN Working Group 이사회에 들어갔고, 독일 Linux Magazin 등에 글을 쓴다.

채널이 하나 더 있다. Bits inside by René Rebe 이고 구독자가 7만 2천쯤, 영상이 천 개쯤이다. 인기순으로 정렬하면 맨 앞이 Without AI: Linux kernel developer writes USB driver in just 3h for Apple Xserve front-panel! 이다. 2년 전 영상이고 조회수가 294만이다. 그 뒤로는 노트북을 분해하거나 옛 기기를 열어 보는 영상이 이어진다.

![Bits inside by René Rebe 채널의 동영상 탭. 인기순 첫 줄](img/channel-bits-inside.png "Bits inside by René Rebe 채널, 인기순. 2026년 12월 1일에 본 화면. 한글 제목은 유튜브의 자동 번역이다. 출처: youtube.com/@renerebe")

이 채널에는 9년 전 영상도 있다. Linux kernel driver development: fixing Microsoft Surface Pro Realtek headphone out 은 25분 31초짜리이고, 썸네일이 오실로스코프에 사인파가 떠 있는 화면이다.

![오실로스코프 화면에 사인파가 떠 있다. 측정값에 Frequency 494Hz 가 보인다](img/surface-pro-audio.jpg "Linux kernel driver development: fixing Microsoft Surface Pro Realtek headphone out 의 썸네일. 출처: Bits inside by René Rebe, youtube.com/watch?v=a1YkPtfC4LI")

Code Therapy 채널의 최근 방송 목록을 보면 거의 매일 방송한다. 긴 것은 6시간, 8시간짜리다.

![채널의 라이브 탭. 최근 일주일의 방송 아홉 개](img/channel-live-list.png "채널의 라이브 탭. 2026년 11월 30일에 본 화면. 한글 제목은 유튜브의 자동 번역이다. 출처: Code Therapy w/ René Rebe")

## T2 SDE

T2 SDE 는 2004년에 ROCK Linux 에서 갈라져 나왔다. ROCK Linux 는 1996년에 시작해 2010년에 중단됐다.

지원하는 CPU 종류가 많다. 2024년의 24.5 릴리스 소식에는 CPU 아키텍처 25가지를 다루고 Itanium(IA-64) 지원을 되살렸다고 나온다.

방송 중에 T2 의 디스코드가 잠깐 나왔는데, CPU 아키텍처별 채널이 alpha, arm, hppa, ia64, m68k, mips-sgi, ppc-aim-ps3, superh, sparc-sun, riscv, x86 으로 나뉘어 있었다.

## 방송에서 본 것

### 벤더 커널을 메인라인으로 옮기기

그날 방송 제목은 LIVE Linux kernel work on Framework RISCV64 and ARM64 laptop modules! 였다. Framework 노트북에 끼우는 메인보드 모듈 두 가지가 대상이다. 하나는 SpacemiT K3 칩의 RISC-V 보드(FML13V05), 다른 하나는 CIX P1 칩의 ARM 보드(Orion O6)다.

새 칩은 제조사가 특정 커널 버전 위에 자기 드라이버를 얹은 트리로 먼저 나온다. 그 드라이버들을 최신 메인라인 커널로 옮기는 작업이었다. 터미널에서 Claude Code 를 돌리고 있었고, tmux 창 여러 개에 세션이 떠 있었다.

![두 보드의 벤더 커널 규모를 비교한 표와 그 아래 입력 중인 지시](img/stream-vendor-table.png "두 보드의 벤더 트리 규모. 2026년 11월 30일 방송 화면. 출처: Code Therapy w/ René Rebe, https://www.youtube.com/watch?v=Vgv9SJCj8LU")

화면의 표를 옮기면 이렇다.

| | K3 / FML13V05 (riscv64) | CIX P1 / Orion O6 (arm64) |
|---|---|---|
| 커밋 | 1190 | 104 |
| 추가된 줄 | 208만 | 28만 6천 |
| 다른 보드의 DTS 등을 뺀 뒤 | 약 12만 2천 줄, 491 파일 | 약 13만 2천 줄, 751 파일 |
| 디스플레이 | 3만 1천 | 2만 8천 |
| 비디오 디코더, 카메라 | 4만 | 3만 1천 |
| 오디오 | 1900 | 8500 |
| PCIe, PHY, USB | 6천 | 1만 1천 |

표 아래에는 두 보드 모두 디스플레이와 비디오·카메라가 가장 큰 작업이고, 줄 수는 크기를 재는 것이지 난이도가 아니라는 설명이 붙어 있었다. 메인라인 7.3에 이미 들어 있는 것도 적혀 있었다. K3 는 클록, pinctrl, GPIO, I2C, SD/eMMC, 이더넷 같은 기본이 있고, CIX 는 펌웨어가 SCMI 로 클록과 전원을 맡아서 커널 쪽 일이 줄어든다고 한다.

입력 중이던 지시는 우분투 트리와 벤더 트리에만 있는 RISC-V 드라이버를 Linus 업스트림 v7.3 기반의 새 브랜치로 합치고, 가볍게 컴파일해 보면서 API 변경을 고치는 커밋을 만들라는 내용이었다.

### 패치가 더는 맞지 않을 때

조금 뒤에는 T2 의 빌드 시스템이 커널 패키지를 빌드하다 멈춘 화면이 나왔다. T2 는 커널 소스에 자기들이 관리하는 패치를 차례로 덧입힌다. 그중 하나가 실패했다.

![커널 소스에 패치를 차례로 적용하다가 하나가 실패한 터미널 화면](img/stream-patch-fail.png "T2 빌드에서 패치 적용 실패. 2026년 11월 30일 방송 화면. 출처: Code Therapy w/ René Rebe")

```
Applying .../hotfix-mips64-xtalk-bridge-gio.patch
patching file arch/mips/sgi-ip30/ip30-xtalk.c
Hunk #1 FAILED at 212.
1 out of 2 hunks FAILED -- saving rejects to file arch/mips/sgi-ip30/ip30-xtalk.c.rej
```

패치는 대상 파일의 특정 위치를 바꾸라는 지시라서, 그 부분이 새 커널에서 달라지면 자리를 찾지 못한다. 화면에 지나간 패치 이름은 `hotfix-longhaul-enable`, `hotfix-mgag200-bigendian`, `hotfix-mips64-ip30-console-devio`, `hotfix-mips64-ip32-r10k` 같은 것들이었다. ip30 과 ip32 는 커널의 `arch/mips/sgi-ip30`, `arch/mips/sgi-ip32` 에 해당한다.

### 그 밖의 창

다른 창에는 전혀 다른 작업이 떠 있었다. 하나는 Transmeta CPU(TM5800, TM8000)에서 RISC-V 벡터 확장을 다루는 작업의 결과 보고였다. 폴더 이름이 `effasm/rv32` 였고, 결과를 `qemu-system-riscv32` 와 대조했다는 줄이 있었다. 이 작업이 정확히 무엇인지는 화면만으로는 알지 못했다.

![Transmeta 작업의 결과 보고와 원소당 molecule 수를 비교한 표](img/stream-transmeta.png "Transmeta 관련 작업의 결과 보고. 2026년 11월 30일 방송 화면. 출처: Code Therapy w/ René Rebe")

## 세 부류의 기계

방송과 지난 영상 목록을 보면서, 이 사람이 다루는 기계를 세 부류로 나눠 보았다.

| 부류 | 예 | 메인라인에서의 상태 |
|---|---|---|
| 아직 덜 들어간 새 기계 | Framework 의 RISC-V, ARM 보드 | 기본 드라이버만 있다 |
| 들어 있지만 쓰는 사람이 드문 옛 기계 | SGI 의 MIPS 기계, 빅엔디안 기계 | 코드는 있다 |
| 빠진 기계 | Itanium | 6.7에서 삭제됐다 |

첫째는 위에서 본 벤더 트리 옮기기다.

둘째는 영상 제목에 드러난다. Watch Linux Kernel Dev Fix Low-level GPU Big-Endian Driver Bugs, … AGAIN! 과 The Linux Kernel Experience: Broken. AGAIN! 이다. 고친 것이 다시 깨진다는 뜻으로 읽었다. T2 가 들고 다니는 `hotfix-mgag200-bigendian` 같은 패치도 같은 종류다.

셋째가 Itanium 이다. 리눅스 6.7에서 IA-64 지원이 빠졌다. 삭제된 코드는 6만 5천여 줄이고, 6.6이 마지막으로 지원한 버전이다. 보도에는 유지할 사람과 하드웨어로 시험할 사람이 없다는 것이 이유로 나온다. T2 는 24.5에서 Itanium 지원을 되살렸다고 했고, 방송 화면에도 `v6.17-…-ia64` 같은 브랜치 이름과 rx2660 에서 7.1.6을 시험한다는 문장이 지나갔다. 메인라인 밖에서 패치로 유지하고 있다는 것까지는 알겠는데, 그 패치를 누가 어떻게 관리하는지는 확인하지 못했다.

## Tegra

4일 전 방송의 제목이 엔비디아 Tegra 를 리버스 엔지니어링하겠다는 내용이어서 Tegra 가 무엇인지 찾아보았다.

### 무엇인가

Tegra 는 엔비디아가 모바일 기기용으로 만든 SoC 제품군이다. 첫 칩인 Tegra APX 2500 이 2008년에 발표됐고, 처음 탑재된 제품은 2009년의 마이크로소프트 Zune HD 다.

2015년에 Tegra X1 이 나왔고, 닌텐도 스위치가 X1 의 커스텀 변형(T210)을 쓴다. Jetson 은 로봇이나 드론 같은 AI 용도의 보드에 붙인 이름이다. 그 뒤의 X2, Xavier, Orin 은 주로 개발 보드와 자동차에 들어갔다.

### Tegra 2

![기판 위의 Tegra 2 칩. 가운데 다이에 NVIDIA, T20-H-A2 라고 찍혀 있다](img/tegra2-xoom.jpg "모토로라 Xoom 메인보드의 Tegra 2 (T20-H-A2). 사진: Raimond Spekking, CC BY-SA 4.0, Wikimedia Commons")

| 항목 | 내용 |
|---|---|
| CPU | ARM Cortex-A9 듀얼코어, 최대 1GHz |
| NEON | 없다. Tegra 2 의 Cortex-A9 구현에는 ARM 의 SIMD 확장이 빠져 있다 |
| GPU | ULP GeForce. 픽셀 파이프라인 4개, 버텍스 파이프라인 4개 |
| 메모리 | 32비트 메모리 컨트롤러. LPDDR2-600 또는 DDR2-667 |
| 그래픽 API | OpenGL ES 2.0 |
| 캐시 | 코어당 L1 32KB/32KB, 공유 L2 1MB |

{{< svg src="tegra2-soc.svg" caption="Tegra 2 의 구성. 위 표의 내용만 그린 개념도다. 영상 처리부나 입출력 블록은 확인하지 못해 그리지 않았다" >}}

탑재 제품으로는 모토로라 Xoom, 삼성 갤럭시 탭 10.1v, Asus Eee Pad Transformer 가 있다.

### grate

구형 Tegra 의 그래픽을 오픈소스로 다시 구현하는 프로젝트가 있다. 이름은 grate 이고 Tegra 의 철자를 섞은 것이다. Tegra 2, 3, 4 의 2D·3D 엔진을 리버스 엔지니어링하는 도구 모음이라고 소개한다. `xf86-video-opentegra` 라는 X.Org 드라이버가 있고, Mesa 에 넣으려는 병합 요청은 아직 병합되지 않은 상태로 나온다.

### 방송 화면

11월 25일 방송에서는 Tegra 2 의 셰이더를 다루고 있었다.

![Tegra 2 셰이더 컴파일러 작업 중 Claude Code 가 선택지를 묻는 화면](img/stream-tegra2-shader.png "Tegra 2 셰이더 작업. 2026년 11월 25일 방송 화면. 출처: Code Therapy w/ René Rebe")

화면에서 읽을 수 있는 것은 이렇다.

- `xf86-video-opentegra` 소스 안의 셰이더 파일을 보고 있다.
- libcgc 디스어셈블러의 ALU 디코딩을, 실제 하드웨어에서 검증된 인코딩과 맞춰 보는 중이다.
- 프로그램에 MFU, TEX, ALU 라는 단계가 나온다.
- 한 가지 가설이 기존 프로그램 두 개와 맞지 않아서, 엔비디아의 참조 컴파일러를 아직 내려받을 수 있는지 확인했다. 내려받은 것은 Tegra20 용 리눅스 패키지(r16.5)다.
- 아래의 질문은, 레지스터 4개짜리 row 하나를 넘는 셰이더를 컴파일러가 어떻게 다룰지 묻는다. 추천으로 표시된 선택지는 지금은 row 하나만 지원하고 넘으면 오류를 내는 것이고, 다른 선택지는 관찰된 패턴대로 추정해서 구현하되 하드웨어에서 시험하기 전까지는 미검증으로 두는 것이다.

MFU, TEX, ALU 가 각각 무엇을 하는지, row 가 정확히 무엇인지는 찾아보지 못했다.

## 참고문서

- [Code Therapy w/ René Rebe, 2026년 11월 30일 방송](https://www.youtube.com/watch?v=Vgv9SJCj8LU)
- [Bits inside by René Rebe](https://www.youtube.com/@renerebe/videos)
- [Linux kernel driver development: fixing Microsoft Surface Pro Realtek headphone out](https://www.youtube.com/watch?v=a1YkPtfC4LI)
- [ExactCODE 회사 소개](https://exactcode.com/about/)
- [T2 SDE Linux Project](https://www.t2linux.com/about.html)
- [T2 SDE (Wikipedia)](https://en.wikipedia.org/wiki/T2_SDE)
- [T2 Linux 24.5 Released (Slashdot)](https://news.slashdot.org/story/24/04/29/2325210/t2-linux-245-released)
- [Intel Itanium IA-64 Support Removed With The Linux 6.7 Kernel (Phoronix)](https://phoronix.com/news/Intel-IA-64-Removed-Linux-6.7)
- [Tegra (Wikipedia)](https://en.wikipedia.org/wiki/Tegra)
- [NVIDIA's Tegra 2 Take Two: The GeForce ULV GPU (AnandTech)](https://www.anandtech.com/show/4098/nvidias-tegra-2-take-two-more-architectural-details-and-design-wins/3)
- [Motorola Xoom - nvidia Tegra 2 T20-H-A2 on main board (Wikimedia Commons)](https://commons.wikimedia.org/wiki/File:Motorola_Xoom_-_nvidia_Tegra_2_T20-H-A2_on_main_board-0121.jpg)
- [grate-driver](https://gitlab.com/grate-driver)
- [grate (NLnet)](https://nlnet.nl/project/Grate/)
