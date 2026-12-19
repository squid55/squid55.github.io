---
title: "rcar-isp 패치에 온 첫 리뷰"
description: "패치 두 건을 보내고 다섯 시간 동안 관리자와 주고받은 메일 열두 통"
date: 2026-12-03
tags: [linux-media, rcar-isp, rppx1, 패치, 리뷰, git-send-email]
cover: "img/a-thread.jpg"
kernel: "media-committers next (62dfd7c0e599)"
toc: true
---

12월 3일 0시에 패치 두 건을 linux-media 에 보냈다. 한 시간 뒤부터 드라이버를 쓴
Niklas Söderlund 의 답장이 오기 시작했고, 다섯 시간 동안 일곱 통을 받고 다섯 통을 보냈다. 그 뒤로는 자체적인 문제를 해결하는 데 시간을 써야 한다.
수정 요청을 받고 v2 를 준비하는 것은 이번이 처음이다. 오랫동안 붙잡고 있어서 힘들었다.

두 버그는 LLM(Claude)의 도움으로 찾았다. R-Car 보드가 없어 사용자 공간 모형에서만
확인했고, 패치에도 그렇게 적었다. 앞의 패치들은
[vivid 세 건](../vivid-patches-merged/index.md) 과
[v4l2-ctrls](../v4l2-ctrls-array-alloc-error/index.md) 에 있다.

![Retronix Sparrow Hawk 보드](img/f-sparrow-hawk.jpg "R-Car V4H(R8A779G0)를 쓴 Retronix Sparrow Hawk. rcar-isp 가 지원하는 SoC 다. 내 보드가 아니다. 사진: Zephyr 프로젝트 문서 boards/retronix/sparrowhawk_rcar_v4h (Apache-2.0)")

## 전체 흐름

![주고받은 메일을 나무 모양으로 그린 그림](img/a-thread.jpg "그림 1. 두 스레드에 달린 메일. 분홍이 내가 보낸 것, 보라가 Niklas 의 답이다")

답장은 받은 메일마다 따로 보낸다. 패치가 둘이면 스레드도 둘이고, 받는 사람도 조금 다르다.

## 보낸 것 ①: 헤더 8바이트

rcar-isp 는 레지스터 주소와 값의 쌍을 16384바이트 버퍼에 채운다. 맨 앞 8바이트는 헤더다.
경계 검사가 헤더를 빼지 않고 계산해서 한 쌍이 버퍼 밖에 써진다.

![버퍼 구조와 경계 검사를 그린 그림](img/b-buffer.jpg "그림 2. 고치기 전에는 2048번째 쌍이 통과한다. 헤더를 빼면 2047쌍이 맞다")

## Nice catch

![Niklas 의 답장: Nice catch](img/02-nice-catch.jpg "01:26 에 온 답장. Gmail 화면에서 본문만 잘랐다. 원문은 lore 의 rcar-isp 스레드에 있다")

버그는 인정했고, 숫자 `8` 을 그대로 쓰지 말고 이름 있는 상수로 바꿔 달라는 요청이다.
v2 에서 그렇게 하겠다고 답했다.

## 답장을 보내는 법

메일을 읽을 때는 `>` 의 개수를 본다.

| 표시 | 뜻 |
|---|---|
| `>` | 상대가 인용한 내 글 |
| `> >` | 그 안에 인용돼 있던 상대의 이전 글 |
| 기호 없음 | 이번에 새로 쓴 말 |

답장도 패치처럼 `git send-email` 로 보냈다. `--in-reply-to` 에 상대 메일의 Message-ID 를
주면 그 메일 바로 밑에 달린다.

![git send-email 결과](img/03-send-email-result.jpg "첫 답장을 보낸 결과. In-Reply-To 가 Niklas 의 메일을 가리키고 Result 는 250 이다")

## 16 이냐 8 이냐

![Niklas 의 답장: d00h, / 16 이어야 한다](img/04-d00h.jpg "01:43. 자기가 제안한 상수의 / 8 을 / 16 으로 고치라는 답장. 끝에 ;-) 가 붙어 있다")

`d00h` 는 doh, 「아이고」쯤 되는 감탄사이고 `;-)` 는 윙크다. 숫자를 상수로 바꾸라던
메일에서 숫자를 틀리고 이모티콘을 붙여 보낸 것이 웃겼다.

![d00h 메일이 오간 과정을 네 칸으로 그린 그림](img/e-d00h.jpg "그림 3. 01:26 부터 02:12 까지 네 통. 말풍선은 줄여 쓴 것이다")

코드로는 한 쌍이 8바이트로 보였다. 쌍마다 `u32` 두 개를 쓰고, `vsp1_vspx.c` 는 전송 크기를
`pairs * 2 + 2` 워드로 잡는다. 이 두 가지를 적고 어느 쪽이 맞는지 물었다. 답은 이렇게 왔다.

> Good catch, and really shows why it should have been a defined. A data pair is two
> 32-bit words, so 8 bytes. Disregard my correction of to / 16.

8 로 확정됐다. `core.c` 에는 한 쌍을 16바이트로 세는 검사가 하나 남아 있어 v2 에서 같이 고친다.

## 사라지는 오류

버퍼가 차면 쓰기 콜백이 `-ENOMEM` 을 돌려주는데, 그 값을 받는 쪽이 확인하지 않는다.

![오류가 전달되지 않는 경로를 그린 그림](img/c-lost-error.jpg "그림 4. 블록 핸들러가 반환값을 보지 않아 호출한 쪽은 0 을 받는다")

2/2 패치는 이것을 플래그로 기록해 실패로 처리했다. 첫 답장은 반대였다. 플래그가 싫고,
오류는 이미 위로 전달되니 필요 없다는 것이다. 핸들러 코드 세 줄과 모형 결과
(700블록을 넣어도 반환값 0)를 붙여 다시 답했다.

![Niklas 의 답장: You are correct, my bad](img/05-you-are-correct.jpg "02:06. 반환값이 버려진다는 것을 인정한 답장")

어떻게 고칠지는 아직 정해지지 않았다. Niklas 가 생각해 보겠다고 했다.

## 보낸 것 ②: 헬퍼에서 고칠 수 없나

rppx1 은 사용자 공간과 공유하는 버퍼를 그 자리에서 검증하고 다시 읽는다. 검증한 뒤에
내용이 바뀔 수 있다. 같은 헬퍼를 쓰는 다른 드라이버 셋은 사본을 만들어 쓰고 있어서,
rppx1 도 그렇게 하도록 고쳤다.

![Niklas 의 답장: 헬퍼에서 고칠 수 없나](img/01-helper-question.jpg "01:12. 가장 먼저 온 답장")

![드라이버마다 고치는 것과 공용 헬퍼에서 고치는 것을 비교한 그림](img/d-two-fixes.jpg "그림 5. 왼쪽이 보낸 패치, 오른쪽이 Niklas 가 물어본 구조")

지금은 이 패치를 최소 수정으로 받고 헬퍼 쪽은 Daniel Scally 의 시리즈가 들어간 뒤에
하자고 답했다. 3분 뒤에 온 답이다.

![Niklas 의 답장: Dan 의 시리즈 위에 올리면 되지 않나](img/06-base-on-dan.jpg "01:57. 기다리지 말고 그 시리즈를 의존성으로 걸라는 답장")

그렇게 하기로 했다. 이 패치는 철회하고, 복사를 헬퍼 안으로 옮기는 시리즈로 다시 만든다.
시험이 있어 2주 뒤에 시작한다고 적었다.

## 지금 상태

| 건 | 상태 |
|---|---|
| rcar-isp 1/2 경계 검사 | 인정받음. v2 에서 상수 셋으로 바꾼다 |
| rcar-isp 2/2 오류 전파 | 문제는 인정받음. 고치는 방식 미정 |
| `core.c` 의 16바이트 검사 | v2 에 패치 추가 |
| rppx1 사본 | 철회. 헬퍼 시리즈로 다시 만든다 |

아직 아무것도 머지되지 않았다.

v2 와 그 뒤는 [두 번째 리뷰](../rcar-isp-second-review/index.md) 에 이어서 적었다.

## 링크

- rcar-isp 스레드: <https://lore.kernel.org/all/20261202151718.694973-1-hyeonjunhong330@gmail.com/>
- rppx1 스레드: <https://lore.kernel.org/all/20261202153137.701735-1-hyeonjunhong330@gmail.com/>
