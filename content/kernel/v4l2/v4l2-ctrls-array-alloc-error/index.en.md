---
title: "v4l2-ctrls: a failed allocation that leaves a NULL control behind"
description: "A one-line fix in the V4L2 core, found with fault injection. My fourth patch"
date: 2026-11-24
tags: [linux-media, v4l2-ctrls, vivid, patch, fault-injection, kasan]
cover: "img/01-faddr2line.jpg"
kernel: "media-committers next (b7ac871daee9)"
toc: true
---

I ran an experiment that fails memory allocations one at a time while loading the vivid module, and
the kernel crashed. The cause was not in vivid but in the V4L2 control core, and the fix is one
line. I sent it on November 24.

The earlier three patches are in
[Three vivid patches accepted](../vivid-patches-merged/index.md).

## The broken promise

A V4L2 driver creates dozens of controls and does not check for an error after each call. A function
that fails returns NULL and records the error in `hdl->error`, and the driver looks at `hdl->error`
once at the end.

`v4l2_ctrl_new()` has three allocations, and only the middle one does not record the error.

| Allocation | On failure |
|---|---|
| The control itself | `handler_set_err(hdl, -ENOMEM)` |
| Array data `ctrl->p_array` | only `return NULL` |
| Handler registration `handler_new_ref()` | records the error inside the function |

```mermaid
flowchart TD
    A["p_array allocation fails"] --> B["v4l2_ctrl_new() returns NULL<br/>hdl->error stays 0"]
    B --> C["dev->pixel_array = NULL"]
    C --> D["vivid_create_controls()<br/>returns success because hdl->error is 0"]
    D --> E["vivid_update_format_cap()<br/>v4l2_ctrl_modify_dimensions(NULL)"]
    E --> F["v4l2_ctrl_lock() reads address 0x20 and oopses"]
    A -. "after the fix" .-> G["hdl->error = -ENOMEM"]
    G --> H["probe fails with -ENOMEM"]
```

## From the crash to the source line

```
KASAN: null-ptr-deref in range [0x0000000000000020-0x0000000000000027]
RIP: 0010:vivid_update_format_cap+0xc83/0x1b30 [vivid]
vivid_probe+0x37de/0x90b0 [vivid]
```

![faddr2line output](img/01-faddr2line.jpg "The two addresses turned into source lines with faddr2line. The crash is at v4l2-ctrls.h:594")

Line 594 is `mutex_lock(ctrl->handler->lock)`. `pahole` shows the `handler` field at offset 32,
which is 0x20. That matches the range KASAN reported, so `ctrl` itself was NULL.

![struct v4l2_ctrl seen with pahole](img/02-pahole-v4l2-ctrl.jpg "handler sits at offset 32 and is 8 bytes")

## What I learned while experimenting

- The ordinal of the allocation is not a usable coordinate. The first few hundred allocations are
  used by the 9p code that reads the `.ko` file, and that count changes from run to run. The call
  stack at the point of failure has to be recorded.
- Even when the module load succeeds (`rc=0`), probe may have failed. vivid is a platform driver, so
  it has to be judged by `failed with error` in the kernel log.
- It crashed twice on my study branch, and I confirmed it crashes again on the latest `next`, where
  the patch would be sent.

## Checking for duplicates

On lore I searched by diff content, not by subject. The last patch that adds `handler_set_err` to
this file is from 2024, and results 9 to 11 are the original commits that introduced this bug.

![lore search results](img/03-lore-dfb-handler-set-err.jpg "A search that names the file with dfn: and the added line with dfb:")

## The fix and the check

```diff
 		if (!ctrl->p_array) {
 			kvfree(ctrl);
+			handler_set_err(hdl, -ENOMEM);
 			return NULL;
```

| | Before the fix | After the fix |
|---|---|---|
| `p_array` allocation of `pixel_array` fails | oops (reproduced three times) | probe fails with `-12` |
| The whole experiment | stops at the oops | runs to the end, all 6 `p_array` failures give `-12` |

## Sending it

- `Fixes:` is `fb582cba4492`. That is the commit that first added the two lines
  `kvfree(ctrl); return NULL;`. `5f2c5c69a61d` only widened the target from dynamic arrays to all
  arrays.
- I did not add `Assisted-by:`. It was removed from the documentation by commit `1e035297ffda` on
  October 13. Instead, below the `---` I wrote that the bug was found with fault injection and that
  I had help from an LLM. I worked out the root-cause analysis and the changelog wording together
  with Claude.
- By `threat-model.rst` this is an ordinary bug. It needs fault injection and a module load to
  happen, so I sent it to linux-media and not to security@.

![git send-email result](img/05-send-email-result.jpg "Result: 250. To is Mauro Carvalho Chehab and Hans Verkuil")

The thread is on [lore](https://lore.kernel.org/linux-media/20261124121730.1598114-1-hyeonjunhong330@gmail.com/).

## What is left

- `vivid_create_controls()` checks `hdl_sdr_cap->error` twice and does not check `hdl_fb` or
  `hdl_sdtv_cap`. I have not verified whether that is a typo or intended.
- I have also not yet looked at the WARNING from `kernel/jump_label.c:829` during module load.
