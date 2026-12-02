---
title: "memory bank 디스코드"
description: "같이 공부하고 정리할 사람을 찾아요"
date: 2026-12-02
type: page
---

![memory bank 캐릭터들](img/join-hero.png)

펌웨어, 부트로더, 커널 드라이버를 같이 공부하고 정리하는 디스코드 서버예요. 혼자 쓰던 노트에서 시작했는데, 이제는 여럿이 같이 쓰는 노트로 키워 보려고 해요.

편하게 들어오세요: <https://discord.gg/EyDusRBrj4>

남겨 둘 노트와 규칙은 저장소에 쌓고 있어요: <https://github.com/squid55/memory-bank>

![GitHub 저장소 squid55/memory-bank 의 파일 목록](img/repo.png "저장소. soc, subsystem, hardware, tools 폴더로 나뉘어 있어요")

## 어떤 곳인가요

![서버 구성](img/join-map.png)

- `SoC`: 칩 계열마다 채널이 하나씩 있어요. 부트 ROM, 클럭, 벤더 문서, 보드 메모를 모아요.
- `Subsystems`: 칩이 달라도 똑같은 것들이에요. boot, devicetree, v4l2, pcie, risc-v, kernel-cve.
- `Hardware`: 손에 잡히는 부분이에요. pcb, enclosure, thermal.
- `Tooling`: 빌드, 에뮬레이션, 퍼징.
- `Tracking`: upstream에 보낸 패치와 앞으로 할 일.

채널마다 고정 메시지가 있어요. 그 채널에서 다루는 범위, 먼저 읽으면 좋은 것, 다음에 할 일이 적혀 있어요.

긴 글은 이 블로그에 쓰고, 이야기와 짧은 자료는 디스코드에 둬요.

`#papers`에는 관련 학회를 정리해 두었어요. 보안, 시스템, 임베디드 학회와 국내 학술대회마다 양식, 쪽수, 꼭 넣어야 하는 것, 다루는 주제를 CFP 주소와 함께 적었어요. 쪽수와 마감은 해마다 바뀌니 투고 전에 그해 CFP를 다시 확인하세요.

## 처음이어도 괜찮아요

입문자도 환영해요. 잘 몰라도 괜찮아요. 들어와서 같이 배워 가면 돼요.

예를 들어 `#kernel-cve`에는 리눅스 커널에서 버그를 찾은 뒤 CVE가 붙기까지의 과정을 단계별로 적어 두었어요. 용어부터 시작해서 문서 읽기, 공개된 CVE 하나 따라가 보기, 커널 빌드, 이미 고쳐진 버그 재현, 일반 패치 보내기 순서예요. 용어는 그림으로도 그려 두었어요.

![bug, weakness, vulnerability 를 trust boundary 로 가르는 그림](img/cve-boundary.png "버그가 다 취약점은 아니에요. 경계를 넘느냐로 갈려요")

![reproducer, poc, exploit 을 계단으로 그린 그림](img/cve-steps.png "reproducer, poc, exploit 은 계단처럼 단계가 달라요")

들어오면 이 순서로 둘러보세요.

1. `#rules`
2. `#getting-started`
3. 관심 있는 채널의 고정 메시지

## 같이 지키는 것

서로의 글을 믿고 읽을 수 있게 다섯 가지만 지켜요.

1. 출처를 적어요. 스펙의 절, 문서의 쪽, 코드의 줄을 링크해요.
2. 무엇을 어디서 확인했는지 적어요. "빌드 안 함", "실기에서 안 돌림"이라고 써도 괜찮아요. 해 보지 않은 것을 해 본 것처럼만 쓰지 않으면 돼요.
3. AI 도구를 썼으면 썼다고 적어요.
4. 아직 고쳐져서 공개되지 않은 취약점은 올리지 않아요.
5. 이야기는 디스코드에서 하고, 남겨 둘 것은 저장소나 이슈에 적어요.

## 채널 하나 맡아 보기

마음에 드는 칩이나 서브시스템이 있으면 그 채널을 맡아서 채워 볼 수 있어요. 직접 써도 되고, 자기 코딩 에이전트의 봇으로 글을 올려도 돼요. 방법은 `#getting-started`에 있어요.

## 캐릭터

{{< svg src="crew-live.svg" >}}

채널마다 한 명씩 살아요. 채널에 들어가면 고정 글에서 먼저 반겨 주고, 서버에 올리는 그림에도 나와서 한마디씩 해요. 블로그 맨 위의 mb를 누르면 언제든 이 페이지로 올 수 있어요.

| 이름 | 사는 곳 | 한마디 |
|---|---|---|
| mb | `#rules` | 서버의 얼굴이에요. 규칙부터 읽으라고 해요. |
| seed | `#getting-started` | 막 싹이 텄어요. 처음 온 사람을 맞아요. |
| chat | `#general` | 무슨 얘기든 들어 줘요. |
| bell | `#newsfeed` | 새 소식이 오면 울려요. |
| cap | `#papers` | 학사모를 쓰고 CFP 마감을 챙겨요. |
| link | `#links` | 링크 하나에 이유 한 줄을 붙여요. |
| nvidia | `#nvidia` | 가죽 자켓을 절대 벗지 않아요. |
| rockchip | `#rockchip` | 바위처럼 단단해요. 작은 보드마다 나타나요. |
| qualcomm | `#qualcomm` | 작은 뿔에 불씨가 조금, 그리고 커다란 Q. |
| eyenix | `#eyenix` | 눈이 하나고 깜빡이지 않아요. |
| exynos | `#exynos` | 머리가 별에 가 있어요. |
| nxp | `#nxp` | 주로 자동차 안에서 발견돼요. |
| ambarella | `#ambarella` | 메인라인은 이제 시작인데 우산은 챙겨요. |
| novatek | `#novatek` | 메인라인이 아직 없어도 웃어요. |
| nordic | `#nordic` | MCU라서 리눅스 대신 Zephyr를 돌려요. |
| boot | `#boot` | 누구보다 먼저 일어나요. 누구를 믿을지도 정해요. |
| tree | `#devicetree` | 어느 노드가 어디에 왜 있는지 알아요. |
| cam | `#v4l2` | 센서에서 유저 공간까지 한 프레임씩 봐요. |
| slot | `#pcie` | 꽂았는데 안 잡히는 것들을 걱정해요. |
| five | `#risc-v` | M 모드부터 차근차근 올라가요. |
| bug | `#kernel-cve` | 버그가 CVE가 되는 길을 알아요. |
| board | `#pcb` | 회로도와 전원 트리를 품고 있어요. |
| box | `#enclosure` | 손에 잡히는 부분을 맡아요. |
| therm | `#thermal` | 타기 전에 속도를 줄여요. 늘 땀을 흘려요. |
| gear | `#build-system` | 두 번 빌드해도 똑같이 나오게 돌아요. |
| ghost | `#emulation` | 실제로는 없는 하드웨어예요. |
| fuzz | `#fuzzing` | 아무 바이트나 먹고 버그 리포트를 뱉어요. |
| patch | `#patches` | 작게, 시험해서, 한 번에 하나만 붙여요. |
| todo | `#todo` | 한 번에 한 칸씩 지워요. |

## 홍보 자료

주변에 알리고 싶을 때 가져다 쓰세요. 학교 커뮤니티나 단톡방에 그대로 올려도 돼요.

![모집 포스터](promo/memory-bank-poster.png "포스터. 누르면 크게 보여요")

- [포스터 이미지 (PNG)](promo/memory-bank-poster.png)
- [포스터 인쇄용 (PDF)](promo/memory-bank-poster.pdf)
- [게시글 문구 (TXT)](promo/memory-bank-post.txt)

게시글 제목은 이렇게 쓰면 돼요.

```text
임베디드·리눅스 커널 같이 공부할 사람 찾습니다 (디스코드, 입문자 환영)
```

본문은 아래를 복사해서 붙이고 포스터 이미지를 첨부하세요.

```text
펌웨어, 부트로더, 커널 드라이버를 공부하고 정리하는 디스코드 서버 memory bank를 운영하고 있습니다.
혼자 쓰던 노트로 시작했는데, 여럿이 같이 쓰는 노트로 키워 보려고 합니다.

이런 걸 합니다
- 보드 브링업, 부팅 과정, 드라이버를 공부하고 정리
- 칩마다, 서브시스템마다 채널이 하나씩 있음 (v4l2, boot, devicetree, risc-v 등)
- 리눅스 커널 버그가 CVE가 되기까지의 절차를 단계별로 정리해 둠
- 출처를 적고, 해 본 것과 안 해 본 것을 구분해서 씀

이런 분이면 좋습니다
- 임베디드, 리눅스 커널, 보안에 관심 있는 분
- 몰라도 괜찮습니다. 들어와서 배워 가며 하면 됩니다
- 공부하고 싶은 영역이 있으면 말해 주세요. 채널을 만들어 드립니다

들어오는 법
- 디스코드: https://discord.gg/EyDusRBrj4
- 소개 글: https://squid55.github.io/join/
- 저장소: https://github.com/squid55/memory-bank
- 문의: 디스코드 #general
```

댓글이나 단톡방에는 짧은 버전이 편해요.

```text
임베디드·리눅스 커널 같이 공부할 사람 찾습니다. 입문자도 환영합니다.
디스코드 https://discord.gg/EyDusRBrj4 / 소개 https://squid55.github.io/join/ / 저장소 https://github.com/squid55/memory-bank
```
