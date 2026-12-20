---
title: "The second review on my rcar-isp patches"
description: "Three replies to v2, and v3. The example code in one reply had count++ twice"
date: 2026-12-20
tags: [linux-media, rcar-isp, rppx1, patch, review, git-send-email]
cover: "img/a-thread.jpg"
kernel: "media-committers next (62dfd7c0e599)"
toc: true
---

On the morning of December 18 I sent v2 of the rcar-isp patches. That afternoon replies from
Niklas Söderlund arrived on all three patches, and before dawn on the 20th I sent v3. What came
before is in [the first review](../rcar-isp-first-review/index.md).

I found the bug with the help of an LLM (Claude) and prepared v2 and v3 with its help as well.
I have no R-Car board, so I only confirmed it in a user-space model. I said so in the cover
letter.

The figures in this post are labelled in Korean.

## The whole exchange

![The v2 thread and the v3 thread drawn as trees](img/a-thread.jpg "Figure 1. Each v2 patch got one reply. v3 went out as a new thread")

A new version is not attached as a reply to the previous one. It goes out as a new thread, and
the cover letter carries the lore address of the previous version and what changed in each
version.

## What changed in v2

![How the two patches of v1 became the three patches of v2](img/b-patches.jpg "Figure 2. The purple boxes are what Niklas said in the first review")

| Patch | Content |
|---|---|
| 1/3 | Defines three constants for the header size, the pair size and the number of pairs that fit, and uses them in the bounds check |
| 2/3 | New. Changes the 16-byte check in `core.c` to use the same constant |
| 3/3 | The flag is gone. The number of pairs keeps being counted even when the buffer is full, and the count is looked at afterwards to treat it as a failure |

3/3 is the option I had written in my reply on December 3 (keep counting and compare
afterwards), plus Niklas's suggestion to make the callback `void`. I added `Suggested-by`.

## It keeps counting when full

![Pairs after the buffer is full are counted but not written](img/c-count.jpg "Figure 3. With 171 blocks the callback is called 2053 times. Only 2047 pairs are stored and the count becomes 2053")

The write callback does not return a failure. When there is no room it does not write and only
raises the count. The function that prepares the buffer looks at the count after the counting is
done and returns `-ENOMEM`. The 170 call sites in the handlers do not need to change.

## Three replies

| Patch | Time | Reply |
|---|---|---|
| 1/3 | 17:21 | Shorten the comment to `/* Bounds check */` |
| 2/3 | 17:22 | `Reviewed-by` |
| 3/3 | 17:35 | Move the increment before the `if` |

The comment in 1/3 was `/* Bounds check, the pairs follow the header in the buffer. */`.
This is the reply.

> I would drop the second part of the comment and just say, `/* Bounds check */`.
> The extra comment before this change was needed as the "magic" values really should have
> been defines.

With the constants in place the explanation is not needed.

In 3/3 the line `if (desc->count++ >= RISP_IO_PARAMS_MAX_PAIRS)` was the problem.

> Please don't increment count here, it will become very confusing. Move the count before
> the if.

## count++ twice

The reply to 3/3 came with example code.

```c
desc->count++;

if (desc->count++ >= RISP_IO_PARAMS_MAX_PAIRS)
    return;
```

There are two `count++`. Copied as is, it counts one pair twice.

![Checking the example code instead of copying it, drawn in four panels](img/d-twice.jpg "Figure 4. The table at the bottom is the result of running the three versions in a small C program. The sentences in the panels are abbreviated")

I increment only once and changed the condition to `>`. With the increment first, `count`
includes the pair that is about to be written.

```c
desc->count++;
if (desc->count > RISP_IO_PARAMS_MAX_PAIRS)
    return;
```

Running the model again gives the same result as v2. Up to 2047 pairs are stored, and more than
that is `-ENOMEM`.

## v3

I sent v3 at 03:49 on December 20 with the three points applied. The reason for changing the
condition to `>` is in the cover letter.

```text
Changes in v3:
- 1/3: Shorten the comment to "Bounds check" (Niklas).
- 2/3: Add Reviewed-by from Niklas.
- 3/3: Increment the count before the bounds check instead of in the
  condition (Niklas). The check becomes "count > max" as the count now
  includes the pair being written. Same behaviour as v2: 2047 pairs are
  stored, -ENOMEM above that. Model and W=1 build rerun.
```

## For rppx1 I asked Dan

Before starting the helper series I looked at Daniel Scally's series again. There is only the
v1 from November 4, and that thread was discussing a change of structure. On December 18 I asked
Dan whether I should wait for a v2 or base my work on v1. I am waiting for the answer.

## Current status

| Item | Status |
|---|---|
| rcar-isp 1/3 bounds check | Got a `Reviewed-by` on v3 (December 20, 20:59) |
| rcar-isp 2/3 the 16-byte check in `core.c` | Got a `Reviewed-by` on v2 |
| rcar-isp 3/3 fail when the buffer is full | Got a `Reviewed-by` on v3 (December 20, 23:15) |
| rppx1 copy | Withdrawn. I have asked Dan what to base the helper series on |

On the evening of the day I sent v3, Niklas sent a `Reviewed-by` for 1/3 and 3/3. He asked
for no changes. All three patches now have a `Reviewed-by`, and none has been merged yet.

## Links

- rcar-isp v2: <https://lore.kernel.org/all/20261218004914.72493-1-hyeonjunhong330@gmail.com/>
- rcar-isp v3: <https://lore.kernel.org/all/20261219184950.913310-1-hyeonjunhong330@gmail.com/>
- rcar-isp v1: <https://lore.kernel.org/all/20261202151718.694973-1-hyeonjunhong330@gmail.com/>
- rppx1 thread: <https://lore.kernel.org/all/20261202153137.701735-1-hyeonjunhong330@gmail.com/>
