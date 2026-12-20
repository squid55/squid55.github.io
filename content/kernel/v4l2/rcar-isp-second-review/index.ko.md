---
title: "rcar-isp 패치 두 번째 리뷰"
description: "v2 에 온 답장 세 통과 v3. 답장의 예시 코드에는 count++ 가 두 번 있었다"
date: 2026-12-20
tags: [linux-media, rcar-isp, rppx1, 패치, 리뷰, git-send-email]
cover: "img/a-thread.jpg"
kernel: "media-committers next (62dfd7c0e599)"
toc: true
---

12월 18일 아침에 rcar-isp 패치의 v2 를 보냈다. 그날 오후에 Niklas Söderlund 의 답이 세 패치
모두에 왔고, 20일 새벽에 v3 를 보냈다. 앞의 이야기는
[첫 리뷰](../rcar-isp-first-review/index.md) 에 있다.

버그는 LLM(Claude)의 도움으로 찾았고 v2 와 v3 도 그 도움으로 준비했다. R-Car 보드가 없어
사용자 공간 모형에서만 확인했다. 커버 레터에 그렇게 적었다.

## 전체 흐름

![v2 스레드와 v3 스레드를 나무 모양으로 그린 그림](img/a-thread.jpg "그림 1. v2 에는 패치마다 답이 하나씩 달렸다. v3 는 새 스레드로 보냈다")

새 버전은 앞 버전의 답장으로 달지 않는다. 새 스레드로 보내고, 커버 레터에 앞 버전의 lore
주소와 버전마다 바뀐 점을 적는다.

## v2 에서 바꾼 것

![v1 의 패치 둘이 v2 의 패치 셋이 된 과정을 그린 그림](img/b-patches.jpg "그림 2. 보라색 칸은 첫 리뷰에서 Niklas 가 한 말이다")

| 패치 | 내용 |
|---|---|
| 1/3 | 헤더 크기, 쌍 크기, 들어가는 쌍의 수를 상수 셋으로 정의하고 경계 검사에 쓴다 |
| 2/3 | 새로 넣었다. `core.c` 의 16바이트 검사를 같은 상수로 바꾼다 |
| 3/3 | 플래그를 뺐다. 버퍼가 차도 쌍의 수를 계속 세고, 나중에 그 수를 보고 실패로 처리한다 |

3/3 은 12월 3일에 내가 답장에 적은 안(수를 계속 세고 나중에 비교한다)에, 콜백을 `void` 로
바꾸자는 Niklas 의 말을 더한 것이다. `Suggested-by` 를 붙였다.

## 차도 계속 센다

![버퍼가 찬 뒤의 쌍은 쓰지 않고 수만 세는 것을 그린 그림](img/c-count.jpg "그림 3. 블록 171개를 넣으면 콜백이 2053번 불린다. 2047쌍만 저장되고 수는 2053 이 된다")

쓰기 콜백은 실패를 돌려주지 않는다. 자리가 없으면 쓰지 않고 수만 올린다. 버퍼를 준비하는
함수가 세기가 끝난 뒤에 그 수를 보고 `-ENOMEM` 을 돌려준다. 핸들러 170곳은 고치지 않아도 된다.

## 답장 세 통

| 패치 | 시각 | 답 |
|---|---|---|
| 1/3 | 17:21 | 주석을 `/* Bounds check */` 로 줄여 달라 |
| 2/3 | 17:22 | `Reviewed-by` |
| 3/3 | 17:35 | 증가를 `if` 앞으로 빼 달라 |

1/3 의 주석은 `/* Bounds check, the pairs follow the header in the buffer. */` 였다.
답은 이렇다.

> I would drop the second part of the comment and just say, `/* Bounds check */`.
> The extra comment before this change was needed as the "magic" values really should have
> been defines.

상수가 생겼으니 설명이 필요 없다는 것이다.

3/3 에서는 `if (desc->count++ >= RISP_IO_PARAMS_MAX_PAIRS)` 한 줄이 걸렸다.

> Please don't increment count here, it will become very confusing. Move the count before
> the if.

## count++ 가 두 번

3/3 의 답장에는 예시 코드가 붙어 있었다.

```c
desc->count++;

if (desc->count++ >= RISP_IO_PARAMS_MAX_PAIRS)
    return;
```

`count++` 가 두 번 있다. 그대로 옮기면 쌍 하나를 두 번 센다.

![예시 코드를 그대로 옮기지 않고 확인한 과정을 네 칸으로 그린 그림](img/d-twice.jpg "그림 4. 아래 표는 세 가지 코드를 작은 C 프로그램으로 돌린 결과다. 칸 안의 말은 줄여 쓴 것이다")

증가는 한 번만 하고 조건을 `>` 로 바꿨다. 증가를 먼저 하면 `count` 가 지금 쓰려는 쌍까지
포함한 수가 되기 때문이다.

```c
desc->count++;
if (desc->count > RISP_IO_PARAMS_MAX_PAIRS)
    return;
```

모형을 다시 돌린 결과는 v2 와 같다. 2047쌍까지 저장되고 그보다 많으면 `-ENOMEM` 이다.

## v3

세 가지를 반영해 12월 20일 03:49 에 v3 를 보냈다. 조건을 `>` 로 바꾼 이유는 커버 레터에 적었다.

```text
Changes in v3:
- 1/3: Shorten the comment to "Bounds check" (Niklas).
- 2/3: Add Reviewed-by from Niklas.
- 3/3: Increment the count before the bounds check instead of in the
  condition (Niklas). The check becomes "count > max" as the count now
  includes the pair being written. Same behaviour as v2: 2047 pairs are
  stored, -ENOMEM above that. Model and W=1 build rerun.
```

## rppx1 은 Dan 에게 물었다

헬퍼 시리즈를 시작하기 전에 Daniel Scally 의 시리즈를 다시 봤다. 11월 4일에 나온 v1 뿐이고,
그 스레드에서 구조를 바꾸는 얘기가 오가고 있었다. v2 를 기다릴지 v1 위에 올릴지 12월 18일에
Dan 에게 물었다. 답을 기다리고 있다.

## 지금 상태

| 건 | 상태 |
|---|---|
| rcar-isp 1/3 경계 검사 | v3 에 `Reviewed-by` 를 받았다 (12월 20일 20:59) |
| rcar-isp 2/3 `core.c` 의 16바이트 검사 | v2 에 `Reviewed-by` 를 받았다 |
| rcar-isp 3/3 버퍼가 차면 실패 | v3 에 `Reviewed-by` 를 받았다 (12월 20일 23:15) |
| rppx1 사본 | 철회. 헬퍼 시리즈의 기준을 Dan 에게 물어 놓았다 |

v3 를 보낸 날 저녁에 Niklas 가 1/3 과 3/3 에 `Reviewed-by` 를 보냈다. 고쳐 달라는 말은 없었다.
세 패치 모두 `Reviewed-by` 를 받았고, 아직 머지되지는 않았다.

## 링크

- rcar-isp v2: <https://lore.kernel.org/all/20261218004914.72493-1-hyeonjunhong330@gmail.com/>
- rcar-isp v3: <https://lore.kernel.org/all/20261219184950.913310-1-hyeonjunhong330@gmail.com/>
- rcar-isp v1: <https://lore.kernel.org/all/20261202151718.694973-1-hyeonjunhong330@gmail.com/>
- rppx1 스레드: <https://lore.kernel.org/all/20261202153137.701735-1-hyeonjunhong330@gmail.com/>
