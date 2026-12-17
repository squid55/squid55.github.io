---
title: "memory bank Discord"
description: "Looking for people to study and write things up together"
date: 2026-12-02
type: page
---

![The memory bank characters](img/join-hero.png)

This is a Discord server for studying firmware, bootloaders and kernel drivers together and writing up what we learn. It started as notes I kept alone, and now I want to grow it into notes that several people write together.

Come on in: <https://discord.gg/EyDusRBrj4>

The notes and rules worth keeping are piling up in the repository: <https://github.com/squid55/memory-bank>

![File list of the GitHub repository squid55/memory-bank](img/repo.png "The repository. It is split into soc, subsystem, hardware and tools folders")

## What kind of place is it

![Server layout](img/join-map.png)

- `SoC`: one channel per chip family. It collects boot ROM, clocks, vendor documents and board notes.
- `Subsystems`: the things that stay the same across chips. boot, devicetree, v4l2, pcie, risc-v, kernel-cve.
- `Hardware`: the parts you can hold in your hand. pcb, enclosure, thermal.
- `Tooling`: build, emulation, fuzzing.
- `Tracking`: patches sent upstream and things still to do.

Every channel has a pinned message. It says what the channel covers, what is good to read first, and what to do next.

Long write-ups go on this blog, and conversation and short material stay on Discord.

`#papers` has a rundown of the relevant conferences. For each security, systems and embedded conference and each Korean domestic conference, it lists the format, page limit, required items and topics covered, along with the CFP address. Page limits and deadlines change every year, so check that year's CFP again before you submit.

## It's fine if you're new

Beginners are welcome. It's fine if you don't know much. Come in and learn along with everyone.

For example, `#kernel-cve` lays out, step by step, the process from finding a bug in the Linux kernel to a CVE being assigned. It starts with the terms, then goes through reading the documentation, following one published CVE, building the kernel, reproducing a bug that is already fixed, and sending an ordinary patch. The terms are also drawn as pictures.

![A drawing that separates bug, weakness and vulnerability by a trust boundary](img/cve-boundary.png "Not every bug is a vulnerability. It depends on whether it crosses a boundary")

![A drawing of reproducer, poc and exploit as a staircase](img/cve-steps.png "reproducer, poc and exploit are different steps, like stairs")

Once you're in, look around in this order.

1. `#rules`
2. `#getting-started`
3. The pinned message of a channel you're interested in

## What we all keep to

There are just five things to keep to, so that we can trust what each other writes.

1. Cite the source. Link the section of the spec, the page of the document, the line of the code.
2. Write down what you verified and where. It's fine to write "not built" or "not run on real hardware". Just don't write up something you haven't done as if you had.
3. If you used an AI tool, say so.
4. Don't post vulnerabilities that have not yet been fixed and disclosed.
5. Talk on Discord, and put what should be kept in the repository or an issue.

## Taking on a channel

If there is a chip or subsystem you like, you can take on that channel and fill it in. You can write yourself, or post through a bot of your own coding agent. How to do it is in `#getting-started`.

## Characters

{{< svg src="crew-live-en.svg" >}}

One lives in each channel. When you enter a channel, it greets you first in the pinned post, and it also shows up in the pictures posted to the server to say a line or two. Click the mb at the top of the blog to come back to this page any time.

Hover over or click a character and it says a line.

## Promo material

Take these and use them when you want to tell people around you. You can post them as they are to a school community or a group chat.

![Recruiting poster](promo/memory-bank-poster.png "The poster. Click to enlarge")

- [Poster image (PNG)](promo/memory-bank-poster.png)
- [Poster for printing (PDF)](promo/memory-bank-poster.pdf)
- [Post text (TXT)](promo/memory-bank-post.txt)

For the post title, write this.

```text
Looking for people to study embedded and the Linux kernel together (Discord, beginners welcome)
```

For the body, copy and paste the text below and attach the poster image.

```text
I run memory bank, a Discord server for studying firmware, bootloaders and kernel drivers and writing up what we learn.
It started as notes I kept alone, and I want to grow it into notes that several people write together.

What we do
- Study and write up board bring-up, the boot process and drivers
- One channel per chip and per subsystem (v4l2, boot, devicetree, risc-v and more)
- The procedure from a Linux kernel bug to a CVE is written up step by step
- We cite sources and separate what we have tried from what we have not

Who we are looking for
- People interested in embedded, the Linux kernel or security
- It's fine if you don't know much. Come in and learn as you go
- If there is an area you want to study, tell us. We will make a channel for you

How to join
- Discord: https://discord.gg/EyDusRBrj4
- Introduction: https://squid55.github.io/join/
- Repository: https://github.com/squid55/memory-bank
- Questions: #general on Discord
```

For comments or group chats, the short version is easier.

```text
Looking for people to study embedded and the Linux kernel together. Beginners welcome.
Discord https://discord.gg/EyDusRBrj4 / Intro https://squid55.github.io/join/ / Repository https://github.com/squid55/memory-bank
```
