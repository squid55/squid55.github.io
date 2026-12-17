---
title: "Keeping AI slop out, and how to run a project repository"
date: 2026-12-01T01:25:00+09:00
tags: ["open source", "github", "ai", "agents", "contribution rules", "u-boot", "t2 sde", "project management"]
cover: "img/cover.jpg"
toc: true
---

Before the story from the side that receives slop, I start with the mistakes I made on the sending side. After that come a talk about what it takes to trust and ship code written by AI, and the way three real projects handle AI and outside contributions. The last part lays out how a project should be set up if AI agents and people both take part in it.

## First, the mistakes I made mailing U-Boot

U-Boot is an open source bootloader that initializes hardware on embedded devices and boots the operating system kernel. Development happens on a mailing list.

![U-Boot logo and summary table. Developer DENX Software Engineering, initial release October 15, 1999, license GPL-2.0-or-later](img/u-boot-wikipedia.png "Das U-Boot. Source: Wikipedia, en.wikipedia.org/wiki/Das_U-Boot. The logo is CC BY-SA 4.0")

On November 26 and 27, 2026, I sent three bug reports to U-Boot maintainers. I had found the candidates with AI and reproduced them on a sandbox build. All three got the same answer: read the documentation first, AI use is not encouraged, and a human has to confirm that the problem is real and can actually be hit.

### What I got wrong

| What I did | What the U-Boot documentation says |
|---|---|
| I sent private mail to the maintainers first | `doc/develop/security.rst`: the first point of contact is the public mailing list. Include the maintainer and Tom Rini. The project cannot enter into non-disclosure agreements |
| I attached the patches as files | `sending_patches.rst`: send plain text only, with no attachments. Use `b4` or `git send-email` |
| I sent three reports within two days | `process.rst`: it is better to test one more day and send late than to rush out a half-baked patch and waste the review effort of several people |
| I did not search the list before sending | This is not a rule written down in the documentation. But the result was as follows |

I searched the list only after sending.

- The EFI PE loader issue was already covered by a series (v3, 11 patches) that someone else had posted three weeks earlier.
- The btrfs issue was the same as one that someone else had reported publicly in August.
- Two GPT-related reports I had prepared to send also overlapped with patches already on the list.
- There was only one report for which I found no prior report.

There were also mistakes outside the documentation.

- I carried over the Linux kernel's procedure as is. The kernel takes security issues at a private address first. U-Boot does not. I asked AI about the procedure and did not check its answer against the U-Boot documentation.
- I wrote "security issue" in the subject only because the crash reproduced. I had not first filled in where the attacker starts and what boundary they cross.
- Every reproduction was on a sandbox build. I did not confirm anything on a real board.
- For one report I applied for a CVE number before getting the maintainer's answer. U-Boot neither assigns nor requires CVEs, and has written down that they can complicate the process and delay handling.

### What the EFI PE loader issue was

Of the three, I write up the EFI PE loader issue, the one that overlapped with an existing series, with pictures. That series is titled efi_loader: check PE images before using them.

U-Boot can act as UEFI. The code that then reads a `.efi` file, such as an EFI boot loader, and loads it into memory is the EFI loader.

![UEFI Boot. Four boxes in order: UEFI, EFI Boot Loader, Kernel, Operating System](img/uefi-boot-process.png "UEFI boot sequence. The first box reads and runs the file of the second box. Image: Amila Ruwan 20, CC BY-SA 4.0, Wikimedia Commons")

A `.efi` file is in PE format. The header holds a row of numbers giving sizes and positions, and the loader allocates memory and copies according to those numbers. The numbers are values written by whoever made the file.

![PE file structure. The DOS header, COFF header, Optional header, data directories and section headers are separated by color](img/pe-structure.png "Structure of a 32-bit PE file. SizeOfOptionalHeader and NumberOfSections are in the light green area, and the section's VirtualAddress and VirtualSize are in the magenta area at the bottom. Image: ByteBiter, CC BY 4.0, Wikimedia Commons")

I made two images.

One is the header copy. The loader sized the buffer from a value in the section headers and computed the length of the header copy from a value in the COFF header. It did not compare the two values against each other. Given a file that declares a small buffer and a large header, the copy runs past the buffer.

![Writing too much into buffer A overwrites the adjacent B](img/buffer-overflow.png "Buffer overflow. Writing 9 characters into the 8-slot A changes the adjacent B. Image: Wikimedia Commons, CC BY-SA 2.0")

The other is where a section's address and size are added. Both are 32-bit values, so when the sum goes out of range it wraps around to a small number. The check that the address plus the size is within the limit then passes.

![3-bit numbers placed on a circle. After 111 comes 000](img/integer-wrap.png "Integer overflow. With 3 bits, 000 comes after 111. 32 bits is the same circle. Image: wieschoo.com, CC BY-SA 3.0, Wikimedia Commons")

On a sandbox build with secure boot enabled, an unsigned but well-formed app was rejected, and the two crafted images crashed after the message saying they were not authenticated. After applying the existing series, both were rejected with a message.

```
header copy:   efi_image_parse: Invalid PE headers
section wrap:  Section 1 virtual address overflow
```

It was AI that first pointed at the two spots. What I did was build the images from those candidates, set up a secure boot environment and reproduce, confirm with gdb that the overflowing bytes matched the file contents, and test the fix. I did not verify whether it goes as far as code execution.

### After that

I sent corrections and apologies to all three threads. The EFI loader maintainer asked me to check whether the existing series blocks my images. I applied the series on top of main, ran it on sandbox, confirmed that both crafted images were rejected and that a signed, well-formed app still ran, and replied with that. My patch was not needed. The maintainer said the report helped show that the problem is real, and asked whether he could credit me as reporter when the series goes in.

In the end what was useful was not the patch. It was the reproduction images and the confirmation that someone else's fix blocks them.

### What to fix

1. When submission comes up, read that project's documentation first. For U-Boot that is `security.rst`, `sending_patches.rst` and `process.rst`. Do not carry over another project's conventions.
2. Search the mailing list before sending, by the same file and the same function name.
3. Send to the public list. Include the maintainers that `scripts/get_maintainer.pl` reports.
4. Send patches inline in the mail body with `git send-email` or `b4`. Run the build, the tests and `checkpatch` before sending.
5. Send one at a time. Send the next one after seeing the answer.
6. If I cannot fill in the attack model, I do not call it a security issue and send it as an ordinary bug fix.
7. Write down separately what I actually ran and what I only read in the code. If it was only on sandbox, say so.
8. Apply for a CVE after the patch is on the list, with that link as the basis.
9. If I used AI, disclose it. When questions come, the one who answers is me.

All nine of these are resolutions written in prose. In the terms of the talk below, they sit in the weakest layer. So I plan to move some of them into scripts: a send script that stops if there is no record of a list search, stops if `checkpatch` does not pass, checks the recipient list against the output of `get_maintainer.pl`, and shows the recipients on screen before actually sending.

Had I been on the receiving side, these three mails would have looked like slop. I had not read the documentation, I had not looked for what already existed, and they arrived all at once. What follows is the story as seen from the other side.

## The talk: All Code Is Slop (Except Mine)

This is a talk by Lauren Tan. It was posted on AI Engineer on November 14, 2026, and runs 17 minutes 31 seconds. I did not transcribe the video myself. I read the write-up posted by the event.

![Opening frame of the talk video. The slide says all code is slop, with the speaker's name and affiliation below](img/talk-title.jpg "Talk video at 0:26. Source: Lauren Tan, All Code Is Slop (Except Mine), AI Engineer Code Summit, youtube.com/watch?v=O_zcc6Xl12g")

The slides are frames taken from the video at the given times.

The title is a joke. It means that calling other people's code slop is easy, and the hard one is the 3,000th pull request you shipped yourself. The speaker shipped 3,000 pull requests to production in a month, many of them landing while she slept. She says it took six months to get used to that pace. Once agents write faster than people can read, the problem changes from how to read all of it to how to keep quality without reading it.

![Bar chart of pull requests per month. From 68 in March to 3,127 in October](img/talk-3000-prs.jpg "i shipped 3,000 PRs to prod last month. It grew from 68 in March to 3,127 in October. Video 0:47. Source: Lauren Tan, All Code Is Slop (Except Mine), AI Engineer Code Summit")

### The inverted trust pyramid

This is a picture of where to spend engineering time, ordered from the widest layer to the narrowest.

![An upside-down triangle. From the top: codebase, static analysis, verification, prose, human review. On the left, a cost arrow pointing down](img/talk-pyramid.jpg "the poteto pyramid. Cost grows toward the bottom. The prose layer lists rules, skills, AGENTS.md. Video 15:13. Source: Lauren Tan, All Code Is Slop (Except Mine), AI Engineer Code Summit")

| Layer | Contents | Character |
|---|---|---|
| 1 | Code structure and APIs | Once decided in code, it keeps applying. It can remove the problematic option altogether |
| 2 | Lint, type checking, compiler, tests | Catches the mistakes the code still allows |
| 3 | Runtime verification, formal verification | Confirms that important properties hold and that behavior matches the request |
| 4 | Rules written in prose | The smallest layer. Used only for decisions that need judgment |
| 5 | Human review | The tip of the pyramid. The most expensive |

When the same comment keeps coming up in review, she says there are two places to fix it. Either change the API so that the mistake is hard to write, or add a check that catches it and says what to fix.

### The repository is the agent's example

One of the largest inputs an agent sees is the repository itself. Leave one workaround in place and the next agent takes it as the convention. The speaker compares this to gardening.

Timers come up as the case. An agent papered over a timing problem with a timer and put a comment next to it explaining why that timer was justified. As such examples piled up, timers came to look like the convention. Across the whole app, rapidly creating and destroying timers triggered garbage collection, and users felt stutter.

So that team banned 99% of comments. The reasons given: comments go stale, people skip them, and even a well-written warning does not stop the next change. The guidance went into lint diagnostic messages. The agent meets the message at the very moment it breaks the rule.

![dune: a framework for agents. A picture adding one folder per feature, strict import bans, no comments in code to app framework](img/talk-dune.jpg "Three things decided by structure. One folder per feature, strict import bans, no comments in code. Video 5:03. Source: Lauren Tan, All Code Is Slop (Except Mine), AI Engineer Code Summit")

![stop agents from writing unsolicited markdown](img/talk-markdown.jpg "Stop agents from writing markdown nobody asked for. Video 7:04. Source: Lauren Tan, All Code Is Slop (Except Mine), AI Engineer Code Summit")

### The cost of verification

The agent runs the app itself and tries the feature. A feature map is a list of features from the user's point of view, and it lets the person making the request and the agent use the same words. As another engineer's case, a figure is given: 70% of a day's tokens go to verification and 20 to 30% to writing.

![runtime verification. A feature map on the left, CLI commands on the right, agent checks its own work below](img/talk-runtime-verification.jpg "Runtime verification. The feature map ties together which features exist, how the user reaches them, and what proves the behavior. The CLI drives the real app and leaves screenshots. Video 10:41. Source: Lauren Tan, All Code Is Slop (Except Mine), AI Engineer Code Summit")

The address at the bottom of the slide is the speaker's plugin repository. Its README says this.

> there's a growing sense that ai writes too much slop code. i agree. i don't want to ship like a team of twenty slop artists. throughput without quality is not a goal i aspire to. if you want to go fast, go deep first.

![The pstack folder and README of the cursor/plugins repository](img/pstack-repo.png "pstack. As seen on December 1, 2026. Source: github.com/cursor/plugins/tree/main/pstack")

### The order

There is an order given to teams that want to automate everything.

1. When an agent repeats a mistake, start with a lint rule that stops new occurrences.
2. Clean up the old examples the next agent could copy.
3. Give the agent a way to check the resulting behavior.
4. Go to mass automation after this inner loop turns. If the loop of fixing and checking keeps producing wrong changes, then the more copies you add, the more tokens it costs to fix them.

### The numbers, and what to discount

For the team as a whole, she says they shipped 11,000 pull requests to production in a month, about 227 people contributed at least one in October, and the revert rate settled at about 0.5%. The write-up added the caveat itself. This figure counts only reverts. Bugs fixed in a following pull request are not included. All the numbers are the speaker's own figures for her own team.

![Bar chart of the team's merges per month. From 809 in June to 10,926 in October](img/talk-11k-prs.jpg "grok bot team merged 11k PRs in oct. 809 in June, 10,926 in October. Video 13:32. Source: Lauren Tan, All Code Is Slop (Except Mine), AI Engineer Code Summit")

The case is a desktop app built with Electron. They release about once a day, and when a release comes out an agent handles the app like a user, looks for bugs, and merges fixes automatically. Some of this cannot be carried over as is to the kernel and firmware I work on.

| The talk's approach | In kernel and firmware |
|---|---|
| Ban 99% of comments | Does not fit. Locking rules, invariants and hardware quirks are recorded in comments |
| Run the app to check | Sanitizer logs, reproducer output and a before/after comparison of the fix take that place |
| Auto-merge the bugs found | Does not fit. It goes in only with human review and sign-off |
| 11,000 a month | Does not fit. The bottleneck is the speed at which the receiving side reviews |

I took the pyramid and the order to apply regardless of field. What changes is how far things go in automatically.

## The receiving side: what I saw in the T2 SDE repository

![Front page of the T2 SDE repository. Folder list and recent commits](img/t2-repo.png "The rxrbln/t2sde repository. As seen on December 1, 2026. Source: github.com/rxrbln/t2sde")

- 99,514 commits, 51 contributors, 207 open issues, 10 open pull requests.
- The top commit was `linux: up-next-spacemit-k3 patches`, from 4 hours earlier.
- `.github/` contains only `FUNDING.yml`. There is no issue template, no pull request template, and no `CONTRIBUTING.md`.
- The README is a cheat sheet for developers. Updating the source tree, building a package, where the error logs are, creating a package, and the commit procedure are written out with commands. When submitting a new package it says to include the build cache with `t2 ci --cache <package>`. This is so that reviewers can see the dependency information.
- It says the main repository is SVN and Git is a mirror for convenience.

### AGENTS.md

There is an `AGENTS.md` at the top level of the repository. It is 272 lines and titled Notes for AI Agents Working in This Tree. It says to read the README first, and states that this file covers the pitfalls that the README alone does not reveal.

![The first part of AGENTS.md. Core rule: real fixes only](img/t2-agents-md.png "AGENTS.md. As seen on December 1, 2026. Source: github.com/rxrbln/t2sde/blob/main/AGENTS.md")

The first section is titled Core rule: real fixes only. It says a fix has to work in a real cross-compile, and something that merely looks plausible is not enough. The things it says not to do are these.

1. Making an error go away by turning off a check without understanding it
2. Working around a dependency that really is missing by hard-coding flags or paths
3. Saying something is fixed without a test build. A fix not confirmed by a build gets `, untested` appended to the commit subject.

After that it gets specific. There follow a list of the most frequently repeated mistakes, rules for comments and patch names, commit rules, an incident where builds failed en masse because the disk was full, and common causes to check before digging into a new failure. The commit rule is a one-line subject starting with `<pkg>: ` and no trailers. There is also a line saying not to discard commits without approval.

The last section is Workflow that worked well. It says to read the error text from the actual `.err` log and not from the summary screen, to group packages that fail in the same shape before fixing them one by one, and what to tell each agent when running several in parallel.

What I thought after reading it is that this file is not a list of prohibitions but a record of failures. Every item has a case attached where something actually went wrong.

### Issues and labels

![Label list. Six bounty labels and nine GitHub default labels](img/t2-labels.png "15 labels. Source: github.com/rxrbln/t2sde/labels")

There are 15 labels. The nine GitHub default labels plus six bounty labels (from XS at 10 euros to XXL at 200 euros or more) are all there is.

![List of issues opened by the project leader himself. 109 results](img/t2-maintainer-issues.png "109 open issues opened by the leader himself. Source: github.com/rxrbln/t2sde/issues")

Of the 207 open issues, 109 were opened by the leader himself. They have titles like X.org drivers to add or write and Some pkgs have outdated patches not applying. Issues are used not only as a bug intake but as a to-do list. Looking at recently updated issues, most have no label.

### Bounties and people

At the end of the README there is a bounty scheme. Resolving an issue that the leader has given a bounty label pays money. The conditions are that the code is clean, the build is reproducible, and it works. And it says this.

> The bounties are meant to give back to the community, inspire next generation open source developers and not to feed automated LLM "AI" clankers. Therefore only real humans are eligible.

The same repository has a rules file for AI agents, and only people can receive bounties. Use as a tool and eligibility for reward are decided separately.

The amounts in the README (S 10 euros, M 25 euros, L 50 euros, XL 100 euros) differ from the amounts on the labels (S 20 euros, M 40 euros, L 60 euros, XL 120 euros). I have not verified which one is current.

### Where conversation happens

The Discord icon on t2linux.com leads not to an invite link but to a Patreon post. I did not open that post. The other channels visible on the site are GitHub issues, one email address, and YouTube.

## The rules of two other places

### The Linux kernel

There are `Documentation/process/coding-assistants.rst` and `generated-content.rst`.

- AI agents must not add Signed-off-by. Only a human can legally certify the DCO. The person submitting reviews all the AI-generated code and takes responsibility for the whole contribution.
- The procedure for finding and fixing bugs with AI is written as numbered steps. First read the whole process documentation. For a non-trivial bug, write a reproducer and confirm it is real. It says unconfirmed reports may be ignored. Write the fix, build and confirm the fix works, and state what was not done.
- `generated-content.rst` starts with the reason. Tools can increase the volume of contributions, while reviewer and maintainer time is a scarce resource. So it helps to know which part of a contribution came from a human and which part from a tool.
- Spelling correction, autocompletion, renaming and formatting are out of scope. If a meaningful amount came from a tool, it is in scope. Writing the change description with AI and translating from another language are also given as examples. When in doubt, it says to choose the transparent side.

### shirudo

- Every contribution must be tied to a GitHub account that represents a person. AI tools may be used, but the individual is responsible exactly as if they had written it themselves without one.
- The DCO is mandatory.
- If you are new, it recommends proposing in a short issue before the first pull request. It states that review takes effort and that maintainers have no obligation to respond to issues, pull requests or discussions.
- It says up front that this project has a high barrier to entry, so it will not be a good fit if you are new to open source or eBPF.

## What the three have in common

| | T2 SDE | Kernel | shirudo |
|---|---|---|---|
| AI use | Allowed. There is a rules file for agents | Allowed. A procedure is laid down | Allowed |
| Responsibility | Bounties for people only | Sign-off by people only | Human accounts only |
| Verification | Mark as `untested` if not built | Reproducer and build confirmation | |
| Reviewer time | Submit the cache along with it | Stated to be a scarce resource | Stated that there is no obligation to respond |

None of them bans it. All three ask for the same three things: that there is a person who takes responsibility, that there is evidence it was actually run, and that reviewer time is spared.

## What a project with both AI agents and people should have

Here I write down how it should be set up if I were to run one. I have not done this. I go from the widest layer in the order of the talk's pyramid. The criterion is that whatever gets filtered at a lower layer stops being the job of the layer above.

### Layer 1: structure

- Build and test run with one command. People and agents use the same command.
- Split things so that the directory name alone tells you which code belongs where.
- Do not leave workarounds and unused code around. Everything in the repository becomes an example.
- For an interface that is easy to misuse, fix the interface, do not warn about it in documentation.

### Layer 2: checks done by machines

Move here what used to be asked for in prose.

| What you want followed | In place of writing it down |
|---|---|
| A human DCO sign-off on commits | CI fails if any commit lacks a sign-off |
| Commit subject format | Put a format check script in CI |
| It builds and the tests pass | CI. Protect the branch so that nothing merges without passing |
| Code format, banned patterns | Formatter and lint. Write in the diagnostic message what to use in its place |
| Version, environment and reproduction steps in bug reports | Required fields in the issue form. It does not submit if they are empty |
| How it was verified, in pull requests | A pull request template, and a check for whether that field is empty |

When the same comment has to be made twice in review, turn it into a check. Make this an operating rule.

### Layer 3: evidence it was actually run

- Keep in the repository a way for agents to check results on their own: tests, reproduction scripts, how to run it in an emulator.
- Pull requests carry the commands that were run and their output. For a bug fix, show both that the problem reproduced before the fix and that it is gone after.
- Mark what was not verified. T2 appends `, untested` to the commit subject. Use the same method.
- Have people write separately what they learned by reading the code and what they confirmed by running it.

### Layer 4: rules written in prose

Write down only what cannot be made into a check and needs judgment. Keep it short.

| File | What it holds |
|---|---|
| `README.md` | What this is, and the build and test commands |
| `CONTRIBUTING.md` | The contribution path, that contributions are accepted only from human accounts, that AI use must be disclosed, that direction should be asked in an issue before a large change, that answers may be slow |
| `AGENTS.md` | The mistakes agents have actually repeated in this repository and how to check for them. Build it up with cases, as T2 does. Also write down what I got wrong while using agents |
| `SECURITY.md` | The private path for reporting vulnerabilities |
| `MAINTAINERS` or `CODEOWNERS` | Who looks after which part |
| `LICENSE` | The license |

If the same item keeps growing in `AGENTS.md`, that is the signal to send it down to layer 2.

### Layer 5: human review

- Look only at what has passed CI. People do not look at what should have been filtered at a lower layer.
- What people look at is whether the direction is right, whether the design is right, and what checks cannot catch.
- The submitter must be able to answer review questions. If they cannot explain their own change, it is not accepted.
- People do the merging. There is no auto-merge.
- Write down whose approval gets something in.

### Where people and agents stand

| | People | Agents |
|---|---|---|
| Writing code | Yes | Yes |
| Running verification | Yes | Yes. They leave the results as evidence |
| Proposing issues, discussing direction | Yes | A person checks the content and posts it under their own name |
| Sign-off | Yes | No |
| Answering review questions | Yes | A person answers |
| Merging | Yes | No |
| Bounties | Receive them | Do not receive them |

Contributions are tied to human accounts. What an agent wrote is also the contribution of the person who posted it.

### Issues

- Have people search existing issues before opening one. Link duplicates to the original and close them.
- Keep labels few: type, status, good for newcomers.
- Close bugs whose reproduction steps are not filled in, after a set deadline.
- Write my own to-dos as issues too. This is the approach I saw in T2. It shows from outside what is needed, and anyone may pick one up.
- When closing, leave a one-line reason.
- Do not take security issues as public issues.

### Discord

- Use it only as a place to talk. Code is accepted only through the repository.
- Whatever is decided on Discord gets written down again in an issue or pull request. Chat scrolls away. Agents cannot read the chat either. The record stays in the repository.
- Start with few channels: announcements, general, development, help.
- Put the invite link in the README.
- Announce new issues and pull requests in one channel.
- Do not take bugs over chat. Point people to issues.

### Incoming volume

The team in the talk ships 11,000 pull requests a month. When an open source repository is run by one person or a few, the bottleneck is the receiving side. This is the situation behind the kernel documentation calling reviewer time a scarce resource. So have each pull request do only one thing, have first-time contributors ask in an issue first, and do not write down a response time you cannot promise.

### Money

If taking sponsorship, link it through `FUNDING.yml`. If offering bounties, pay them only to people.

## On one page

- Use the wide layers first. Structure, machine checks, evidence of running, prose, human review
- If the same comment is made twice, turn it into a check
- Everything left in the repository becomes an example
- Human accounts, human sign-off, human merges
- Allow AI and require disclosure
- Without evidence it was run, do not accept it
- Conversation on Discord, records and code in the repository

## References

- [Das U-Boot (Wikipedia)](https://en.wikipedia.org/wiki/Das_U-Boot)
- [U-Boot: Handling of security vulnerabilities](https://docs.u-boot-project.org/en/latest/develop/security.html)
- [U-Boot: Sending patches](https://docs.u-boot-project.org/en/latest/develop/sending_patches.html)
- [U-Boot: Development Process](https://docs.u-boot-project.org/en/latest/develop/process.html)
- [All Code Is Slop (Except Mine), Lauren Tan (AI Engineer write-up)](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine)
- [All Code Is Slop (Except Mine) video](https://www.youtube.com/watch?v=O_zcc6Xl12g)
- [cursor/plugins: pstack](https://github.com/cursor/plugins/tree/main/pstack)
- [rxrbln/t2sde](https://github.com/rxrbln/t2sde)
- [t2sde: AGENTS.md](https://github.com/rxrbln/t2sde/blob/main/AGENTS.md)
- [t2sde: labels](https://github.com/rxrbln/t2sde/labels)
- [t2sde: open issues opened by the leader](https://github.com/rxrbln/t2sde/issues?q=is%3Aopen+is%3Aissue+author%3Arxrbln)
- [T2 SDE Linux Project](https://www.t2linux.com/)
- [Linux kernel: AI Coding Assistants](https://docs.kernel.org/process/coding-assistants.html)
- [Linux kernel: Kernel Guidelines for Tool-Generated Content](https://docs.kernel.org/process/generated-content.html)
- [shirudo: CONTRIBUTING.md](https://github.com/shirudo-dev/shirudo/blob/main/CONTRIBUTING.md)
