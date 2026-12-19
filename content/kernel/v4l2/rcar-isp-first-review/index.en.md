---
title: "The first review on my rcar-isp patches"
description: "Two patch submissions, and the twelve mails exchanged with the maintainer over five hours"
date: 2026-12-03
tags: [linux-media, rcar-isp, rppx1, patch, review, git-send-email]
cover: "img/a-thread.jpg"
kernel: "media-committers next (62dfd7c0e599)"
toc: true
---

At midnight on December 3 I sent two patch submissions to linux-media. An hour later replies
started arriving from Niklas Söderlund, who wrote the driver, and over five hours I received
seven mails and sent five. After that I have to spend my time on solving my own problems. This is the first time I have been asked for changes and had to
prepare a v2. I was at it for a long time and it was hard.

I found both bugs with the help of an LLM (Claude). I have no R-Car board, so I only
confirmed them in a user-space model, and I said so in the patches. The earlier patches are in
[the three vivid patches](../vivid-patches-merged/index.md) and
[v4l2-ctrls](../v4l2-ctrls-array-alloc-error/index.md).

![Retronix Sparrow Hawk board](img/f-sparrow-hawk.jpg "A Retronix Sparrow Hawk, built on the R-Car V4H (R8A779G0). It is an SoC that rcar-isp supports. It is not my board. Photo: Zephyr project documentation, boards/retronix/sparrowhawk_rcar_v4h (Apache-2.0)")

## The whole exchange

![The exchanged mails drawn as a tree](img/a-thread.jpg "Figure 1. The mails in the two threads. Pink is what I sent, purple is Niklas's replies")

Each reply goes to the specific mail it answers. Two patch submissions means two threads, and the
recipients differ slightly too.

## What I sent ①: the 8-byte header

rcar-isp fills a 16384-byte buffer with pairs of register address and value. The first 8 bytes
are a header. The bounds check does its calculation without subtracting the header, so one pair
is written outside the buffer.

![The buffer layout and the bounds check](img/b-buffer.jpg "Figure 2. Before the fix, the 2048th pair passes. With the header subtracted, 2047 pairs is correct")

## Nice catch

![Niklas's reply: Nice catch](img/02-nice-catch.jpg "The reply that arrived at 01:26. Only the body is cropped from the Gmail screen. The original is in the rcar-isp thread on lore")

He acknowledged the bug, and asked me to replace the bare number `8` with a named constant.
I replied that I would do that in v2.

## How to send a reply

When reading a mail, look at the number of `>` marks.

| Mark | Meaning |
|---|---|
| `>` | My text, quoted by the other person |
| `> >` | The other person's earlier text that was quoted inside it |
| No mark | What was newly written this time |

I sent the replies with `git send-email`, the same as the patches. Giving `--in-reply-to` the
Message-ID of the other person's mail attaches the reply directly under that mail.

![git send-email result](img/03-send-email-result.jpg "The result of sending the first reply. In-Reply-To points at Niklas's mail and Result is 250")

## 16 or 8

![Niklas's reply: d00h, it should be / 16](img/04-d00h.jpg "01:43. A reply telling me to change the / 8 in the constant he had suggested to / 16. It ends with a ;-)")

`d00h` is "doh", an exclamation at one's own slip, and `;-)` is a wink. It was funny that the
mail asking me to turn a number into a constant got the number wrong and came with an emoticon.

![The d00h exchange drawn in four panels](img/e-d00h.jpg "Figure 3. Four mails from 01:26 to 02:12. The speech bubbles are abbreviated")

From the code, one pair looked like 8 bytes to me. Each pair writes two `u32`, and
`vsp1_vspx.c` sets the transfer size to `pairs * 2 + 2` words. I wrote down these two points and
asked which was right. This is the answer that came back.

> Good catch, and really shows why it should have been a defined. A data pair is two
> 32-bit words, so 8 bytes. Disregard my correction of to / 16.

It was settled at 8. One check that counts a pair as 16 bytes remains in `core.c`, and I will
fix it together in v2.

## The error that disappears

When the buffer fills up, the write callback returns `-ENOMEM`, but the code that receives that
value does not check it.

![The path where the error is not passed on](img/c-lost-error.jpg "Figure 4. The block handler does not look at the return value, so the caller gets 0")

Patch 2/2 recorded this in a flag and treated it as a failure. The first reply said the
opposite: he did not like the flag, and it was not needed because the error is already passed
up. I replied again with the three lines of handler code and the model result (a return value
of 0 even with 700 blocks put in).

![Niklas's reply: You are correct, my bad](img/05-you-are-correct.jpg "02:06. The reply acknowledging that the return value is discarded")

How to fix it has not been decided yet. Niklas said he would think about it.

## What I sent ②: can it be fixed in the helper

rppx1 validates a buffer shared with user space in place and then reads it again. The contents
can change after validation. The three other drivers that use the same helper make a copy and
work on that, so I changed rppx1 to do the same.

![Niklas's reply: can it be fixed in the helper](img/01-helper-question.jpg "01:12. The first reply to arrive")

![Fixing each driver compared with fixing the shared helper](img/d-two-fixes.jpg "Figure 5. Left is the patch I sent, right is the structure Niklas asked about")

I replied suggesting that this patch be taken now as a minimal fix, and that the helper side be
done after Daniel Scally's series goes in. This is the reply that came three minutes later.

![Niklas's reply: why not base it on Dan's series](img/06-base-on-dan.jpg "01:57. A reply telling me not to wait and to make that series a dependency")

I agreed to do that. I am withdrawing this patch and redoing it as a series that moves the copy
into the helper. I wrote that I have exams and will start in two weeks.

## Current status

| Item | Status |
|---|---|
| rcar-isp 1/2 bounds check | Acknowledged. In v2 I replace the numbers with three constants |
| rcar-isp 2/2 error propagation | The problem is acknowledged. How to fix it is undecided |
| The 16-byte check in `core.c` | A patch added in v2 |
| rppx1 copy | Withdrawn. To be redone as a helper series |

Nothing has been merged yet.

v2 and what came after are continued in [the second review](../rcar-isp-second-review/index.md).

## Links

- rcar-isp thread: <https://lore.kernel.org/all/20261202151718.694973-1-hyeonjunhong330@gmail.com/>
- rppx1 thread: <https://lore.kernel.org/all/20261202153137.701735-1-hyeonjunhong330@gmail.com/>
