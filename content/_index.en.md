---
title: "memory bank"
description: "Embedded Linux camera firmware and Linux kernel media (V4L2) patches. Notes by Hyeonjun Hong."
---

I'm Hyeonjun Hong. I write camera firmware for embedded Linux and send patches to the Linux
kernel media subsystem (V4L2). This site is where I write down what I did and how I checked it.

## Kernel patches

Each of these went through public review on the linux-media list.

| Patch | What it fixes | Where it is |
|---|---|---|
| [media: Documentation: vivid.rst: Remove stale capture overlay mentions](https://lore.kernel.org/linux-media/20260913202422.1230428-1-hyeonjunhong330@gmail.com/) | The documentation still described a feature that had been removed | mainline, v7.4-rc1 ([`87090658cf2f`](https://git.kernel.org/torvalds/c/87090658cf2f)) |
| [media: vivid: Remove unused overlay format declarations](https://lore.kernel.org/linux-media/20260915094508.1870931-1-hyeonjunhong330@gmail.com/) | Five function declarations with no definition and no user | media tree ([`04da8246365a`](https://gitlab.freedesktop.org/linux-media/media-committers/-/commit/04da8246365a)) |
| [media: vivid: initialize control update work items early](https://lore.kernel.org/linux-media/20260916151401.2536111-1-hyeonjunhong330@gmail.com/) | A WARNING on the probe error path, from cancelling work items that were never initialized | media tree ([`2675858a32b0`](https://gitlab.freedesktop.org/linux-media/media-committers/-/commit/2675858a32b0)), Cc: stable |
| [media: v4l2-ctrls: set handler error if array allocation fails](https://lore.kernel.org/linux-media/20261124121730.1598114-1-hyeonjunhong330@gmail.com/) | A failed allocation in the V4L2 control core left a NULL control behind, and drivers dereferenced it | media tree ([`b4e3c4b6a36f`](https://gitlab.freedesktop.org/linux-media/media-committers/-/commit/b4e3c4b6a36f)) |

One is in mainline. The other three are in `media-committers` `next` and not in mainline yet
(checked 2026-12-18). How they got there:
[three vivid patches](kernel/v4l2/vivid-patches-merged/index.md) and
[the v4l2-ctrls fix](kernel/v4l2/v4l2-ctrls-array-alloc-error/index.md).

Two more patches, for [rcar-isp](https://lore.kernel.org/all/20261202151718.694973-1-hyeonjunhong330@gmail.com/)
and [rppx1](https://lore.kernel.org/all/20261202153137.701735-1-hyeonjunhong330@gmail.com/), are in
review. I was asked for changes twice, and v3 of the rcar-isp one now has a
Reviewed-by on all three patches:
[the first review I got](kernel/v4l2/rcar-isp-first-review/index.md) and
[the second review](kernel/v4l2/rcar-isp-second-review/index.md).
