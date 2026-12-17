---
title: "Three vivid patches accepted: what the maintainer changed, and what is not in mainline yet"
description: "From the accepted notification to checking the trees. The two lines the maintainer changed, and the two patches that are not in mainline yet"
date: 2026-11-14
tags: [linux-media, vivid, patch, patchwork, stable]
cover: "img/01-patchwork-list.jpg"
kernel: "7.4-rc1 (mainline), media-committers next"
toc: true
---

All three patches I sent to linux-media in September are now in the tree. On November 13 I got two
notification mails from patchwork. At 7 in the evening the state went from New to Under Review, and
at 11 at night from Under Review to Accepted.

That was two months after I sent them. For those two months the patchwork state stayed at New, and
when it did change, both steps happened within four hours.

## What I had sent

| Sent | Subject | What it is |
|---|---|---|
| 9/14 | media: Documentation: vivid.rst: Remove stale capture overlay mentions | The documentation said the driver supports a feature that had already been removed |
| 9/15 | media: vivid: Remove unused overlay format declarations | Five function declarations with no definition and no registration |
| 9/17 | media: vivid: initialize control update work items early | A bug where the failure path cancelled uninitialized work and triggered a WARNING |

The first two are cleanups and the third is an actual bug fix. I wrote up the process in
[Finding a bug while learning modules](../../guides/kernel-guide-04/index.md) and
[Until the first patch was merged](../../guides/kernel-guide-05/index.md).

![The change in the third patch](img/04-patch-diff.jpg "The diff of the third patch as kept on patchwork. Moving the two INIT_WORK lines to right after the struct allocation is the whole change")

Only two lines changed. Finding them took far longer than fixing them.

## Checking the state

The patchwork API is open, so the state can be read without waiting for mail.

```bash
curl -s "https://patchwork.linuxtv.org/api/patches/?project=linux-media&submitter=<email address>" \
  | python3 -c 'import sys,json
for p in sorted(json.load(sys.stdin), key=lambda x: x["date"]):
    print(p["id"], p["date"][:10], p["state"], p["name"][:60])'
```

```
159301 2026-09-13 accepted  media: Documentation: vivid.rst: Remove stale capture...
159898 2026-09-15 accepted  media: vivid: Remove unused overlay format declarations
160231 2026-09-16 accepted  media: vivid: initialize control update work items early
```

![patchwork list](img/01-patchwork-list.jpg "The patchwork list filtered by submitter. All three are Accepted and the delegate is hverkuil")

On the web, filtering with `?submitter=<number>&state=*` shows only my patches on one screen.

Accepted means the maintainer applied the patch to their own tree. It does not mean the patch
reached Linus's tree. To know whether it actually went in, it is more reliable to look in the tree.

```bash
git fetch origin
git log --oneline --grep="initialize control update work items early" origin/next
```

All three were in `next` of `media-committers`. Opening a commit shows me as the author and
Hans Verkuil as the committer.

```
Author:    Hyeonjun Hong <...@gmail.com>
Committer: Hans Verkuil
```

## What the maintainer changed

Putting the message I sent next to the message that went into the tree, two places differ.

### Cc: stable was added

The third patch had `Cc: stable@vger.kernel.org` added. That is a line I left out on purpose. My
reasoning when I sent it was this. The work was never queued, so `cancel_work_sync()` has nothing to
cancel, and `__flush_work()` prints the warning and simply returns. There is no memory corruption
and no use-after-free, and the actual damage is the warning output and a tainted kernel. Measured
against the "real bug that bothers people" criterion in `stable-kernel-rules.rst`, I judged it weak.

Hans judged it worth tagging, so this fix will also be backported to stable kernels. There was a
counterargument: on a system with `panic_on_warn` set a WARNING is a panic, and CI treats a WARNING
as a failure. That side won.

Even if I decide to leave the tag out, the maintainer can add it. I came to think that writing my
reasoning in the message and leaving the decision to the maintainer is better than omitting a tag
and having the backport not happen.

### Assisted-by disappeared

I sent all three patches with `Assisted-by: LLM`. In the tree, the first one still has it and the
second and third do not. The same person handled them differently in the same period.

![The commit message I sent](img/03-commit-message.jpg "The original text of the third patch as archived on patchwork. Assisted-by: LLM is under Fixes, and there is no Cc: stable")

I did not ask why, so I don't know. There was no reply explaining why the trailer was removed.

## On the way to mainline

Being in the media tree and being in Linus's tree are different things. When I checked, only one of
the three was in mainline.

```bash
# Look up the hash on the GitHub mirror. git.kernel.org blocks automated lookups with 403
gh api repos/torvalds/linux/commits/<hash> --jq '.commit.author.date'
```

| Patch | media next | Mainline |
|---|---|---|
| Documentation fix | [`87090658cf2f`](https://git.kernel.org/torvalds/c/87090658cf2f) | yes |
| Declaration removal | [`04da8246365a`](https://gitlab.freedesktop.org/linux-media/media-committers/-/commit/04da8246365a) | no |
| WARNING fix | [`2675858a32b0`](https://gitlab.freedesktop.org/linux-media/media-committers/-/commit/2675858a32b0) | no |

The release a commit went into shows up in the tags.

```bash
git remote add torvalds https://github.com/torvalds/linux.git
git fetch torvalds --tags
git tag --contains 87090658cf2f | grep -E '^v[0-9]' | sort -V | head -1
```

```
v7.4-rc1
```

The first patch made the 7.4 merge window. The other two missed it and are waiting for the next
window. The three patches were sent within three days of each other, and still they split.

![Mainline commit page](img/02-mainline-commit.jpg "The commit page on git.kernel.org. The author is the sender and the committer is the maintainer, recorded separately")

This was also the first time I saw author and committer recorded separately. When a maintainer
applies a patch sent by mail to their own tree, the author stays as is and the person who applied it
becomes the committer.

## How long it has taken so far

| Date | Event |
|---|---|
| 9/14 to 9/17 | Three patches sent |
| 11/13 19:04 | New → Under Review |
| 11/13 23:02 | Under Review → Accepted |
| v7.4-rc1 | First patch in mainline |

Two months with no contact at all, then two steps finished within four hours. I thought about
sending a ping in between but did not, and in the end I did not need to.

![lore thread](img/05-lore-no-followups.jpg "The thread view on lore. Thread overview shows no followups")

On lore, the thread of the third patch is `[no followups]`. It was applied without a single reply.
I had expected the flow of getting review comments and sending a v2, but this time there was none.
