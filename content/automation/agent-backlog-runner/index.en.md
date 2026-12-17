---
title: "Business Process Automation"
description: "One queue file, one runner script, one verification gate. The design of the automation I built to keep three work tasks moving without a session, and the first day's results"
date: 2026-11-23T01:35:00+09:00
tags: ["bpa", "ai", "agent", "automation", "claude code", "systemd", "work"]
toc: true
---

I had handed three jobs for my employer to AI agents. One builds materials and lead lists for overseas sales, one builds inbound materials so that the company's products show up in search and in AI answers, and one builds a completeness checklist for the company's own products using competitors' public materials as the baseline. I ran each in its own terminal session, but they stopped when the session closed, and the next task only continued when I typed "continue" every time.

This post describes the structure I built to keep those three running without a session. The agent writes programs, and those programs call the agent again. The company name, lead data and product figures are not in this post.

## Starting point: what I saw in a CTF solve script

Layer7 CTF 2026 had a web challenge called Pipecake. It used a design flaw in a Nix-based CI platform where every runner container shares a writable `/nix` volume. One participant shared a solve script and a write-up on Discord, and what was interesting was less the challenge itself than the fact that the script was written to run automatically from start to finish. That participant said they had other plans that day and solved it by running the automation bot through remote control from a phone.

There were six things worth taking from the script.

- Split the stages into functions and store intermediate state such as accounts and tokens in `state.json`. On a rerun, values that already exist are skipped.
- A `--watch` flag skips setup and resumes only the retrieval stage. This was how they recovered in two minutes when the organizers reset the instance.
- Leave each stage's outputs in folders from `stage1/` to `stage5/`, and back every claim in the write-up with those files.
- Hard-code constraints such as request interval, run creation limits and timeouts into the code.
- After seeing a bad wrapper planted by another user halt the whole platform, they added a verification gate that installs their own wrapper only when `--version` works correctly.
- The moment the flag is captured, push it to their own repository and poll only that one file. Do not wait for the whole queue.

The same participant added that solving with direct intervention is better than automation in terms of speed and solving ability, and that was worth remembering too. It is the reason the structure below does not automate deciding what to do next.

## Overall structure

{{< svg src="architecture-en.svg" caption="Three queues, one runner, timers and an INBOX watcher. No action goes outside" wide=true >}}

Each workspace has a `BACKLOG.md` and a `LOG.md`. Each time a timer calls it, the runner `tick.sh` picks the first unchecked item from the queue and has `claude -p` carry it out, then runs the verification gate and updates the state file and the notification. Values that the company has to confirm go into the `INBOX/` folder as files, and a path unit detects them and runs the three workspaces once each.

| Workspace | What it does | Timer |
|---|---|---|
| outbound | Overseas sales lead collectors, email draft renderer, landing pages and spec sheets | Every 2 hours from 08 to 22, at :00 |
| inbound | Static product site generator, mock AI due-diligence check, articles and scripts | Same interval, at :40 |
| completeness | Parsers for competitors' public manuals, checklist generator, static audit of the company's own code | Same interval, at :20 |

Every program in the three workspaces was written by the agent inside a session. The outbound side has nineteen collectors and merge, render and tracking tools, about 3,600 lines. The inbound side has six site generators, validators and checkers, about 1,100 lines, and these build a 252-page static site. The completeness side has seven parsers for manuals, newsletters, release notes and support documents plus checklist generators, about 580 lines, and produces 38 documents. The runner itself is 345 lines of shell and Python combined.

## Queue syntax

The queue is a Markdown checklist. I chose what is easy for a person to read and edit.

```markdown
- [ ] C2. Collect public datasheets for access control terminals and alarm panels → reinforce docs/19
- [ ] R4. every:7d last:2026-11-22 Detect changes in the code repo, rerun the static audit if any
- [ ] D1. blocked: 5 documents blocked for bots. Analyze once the user downloads them in a browser and puts them in INBOX
```

There are three rules. If an item starts with `blocked:`, it is skipped. If it has `every:Nd last:date`, it is a recurring item, and only the `last:` date is updated instead of checking it off. Everything else becomes `[x]` when done. The parser `queue.py` reads these three lines and returns the one item to run now, or exits with code 1 if there is none.

```python
def due(item, today):
    if item["every"] is None:
        return not item["done"]
    if item["done"]:
        return False
    if not item["last"]:
        return True
    return (today - date.fromisoformat(item["last"])).days >= item["every"]
```

At the head of the queue there is a rules paragraph. Do not send email. Do not store personal names or personal email addresses. For external collection, check robots.txt and stay at or below one request per second. The code repo is read-only. This paragraph goes to the agent together with the prompt on every tick.

## The flow of one tick

{{< svg src="tick-pipeline-en.svg" caption="The flow of one tick.sh run. If the queue is empty, the model is not called" >}}

```bash
exec 9>"$ROOT/state/$WS.lock"; flock -n 9 || exit 0        # no duplicate runs in the same workspace
next="$(python3 -I queue.py "$WSPATH/BACKLOG.md" --next)" || next=""
[ -z "$next" ] && [ "$inbox_new" = 0 ] && exit 0            # nothing to do: 0 tokens

cp BACKLOG.md LOG.md "$RUN/"; touch "$RUN/start"             # reference point for rollback
timeout 50m claude -p "$PROMPT" --permission-mode auto \
  --max-budget-usd 5 --output-format json < /dev/null > "$RUN/result.json"

python3 -I guard.py "$WS" "$WSPATH" --before "$RUN/BACKLOG.md" --since "$RUN/start" \
  || { cp "$RUN/BACKLOG.md" "$WSPATH/BACKLOG.md"; echo "- $(date '+%F %H:%M') guard 실패" >> LOG.md; }
```

What came from the CTF script is visible as is. `state/<workspace>.json` is the state file, and `runs/<workspace>-<time>/` is the per-stage output folder. It keeps the copies of BACKLOG and LOG from just before the tick started, the full model response, standard error and the gate result. The per-tick cost cap and time cap are constraints hard-coded into the code, and `flock` guards against the timer and the INBOX trigger overlapping.

The prompt is five sentences. Check INBOX first. Do only the one item for this tick. Write one line to LOG when done. No sending and no storing personal information. Do not ask the user; write assumptions to LOG and proceed. If it cannot do the item, it is told to put `blocked: reason` in front of it.

## Verification gate

This is the part that corresponds to the `--version` check in the CTF script. After the agent finishes, `guard.py` looks at four things.

| Check | What it checks | On failure |
|---|---|---|
| G1 | Whether the BACKLOG format is valid, whether the number of completed items has not gone down, whether no `blocked:` was lifted without INBOX being processed | Rollback |
| G2 | Whether the files changed in this tick contain no personal email, mobile phone number, or key or token patterns | Rollback |
| G3 | Whether the Python and shell contain no sending code such as `smtplib` or `sendmail` | Rollback |
| G4 | Whether LOG.md gained lines | Rollback |

On failure, only BACKLOG is rolled back to the pre-tick copy, the outputs are left in place, and the reason is written to LOG. The next tick picks up the same item again. The outputs are not deleted because what the gate caught may be a pattern false positive, and I want a person to look and decide.

## Timers and INBOX

These are systemd user units. One service template is used as three instances, and only the minute offset is set differently through a drop-in.

```ini
# ~/.config/systemd/user/wisecon-tick@.service
[Service]
Type=oneshot
ExecStart=%h/wisecon/automation/tick.sh %i
TimeoutStartSec=3600

# ~/.config/systemd/user/wisecon-tick@completeness.timer.d/schedule.conf
[Timer]
OnCalendar=
OnCalendar=*-*-* 08..22/2:20
```

INBOX is a path unit. When a file arrives in the folder, the three workspaces are run in turn 60 seconds later. Processed files are moved to `processed/`, and that move wakes the path unit again, but the second tick ends immediately because there is no new file. I turned on `loginctl enable-linger` so that it runs without a login session.

The notification is one line to a Discord webhook. If the environment variable file is empty, nothing is sent. It contains the cost, the number of turns, and the last line newly written to LOG.

## First day's results

{{< note measured >}}
Six ticks ran from 08:20 to 14:20 on 2026-11-22. All of them passed the verification gate and nothing was sent or deployed. 11.22 USD in total, 1 to 4 minutes per tick.
{{< /note >}}

| Time | Workspace | What it did | Cost |
|---|---|---|---|
| 08:20 | completeness | Analyzed an 82-page intercom manual, added two sections to the touchpoint document, created 8 new design principles | 1.77 |
| 08:40 | inbound | Checked internal links across 40 guide pages, added an auto-linking rule and a check to the generator | 0.99 |
| 10:20 | completeness | Collected 12 public PDFs on access control and alarm panels, reinforced the touchpoint document | 2.26 |
| 10:40 | inbound | Generated 6 pages of requirement comparison tables for parking guidance and thermal imaging | 2.21 |
| 12:20 | completeness | Added verification methods to 143 checklist items, regenerated the documents | 1.76 |
| 14:20 | completeness | Classified 106 unmet items into P0 to P3, cross-checked against the roadmap | 2.23 |

From 16:20 on the queue was empty, so the ticks ended without calling the model. Outbound was empty all day because its recurring items were not yet due.

One thing stood out in the comparison tables from the 10:40 tick. Of 89 requirements, only 1 could be confirmed from the company's public facts, and the other 88 were left as `[회사 확인]` ("company to confirm") placeholders. That number showed the boundary between what automation can do and what the company has to decide.

## What I did not automate

- Sending email and messages, deploying the site, distributing press releases, registering in directories, and modifying and pushing the code repo. A person does all of these. Gate G3 blocks the agent from even writing sending code.
- Deciding the next work when the queue is empty. I left this as writing three or four lines into BACKLOG from my phone once a week.
- Values the company has to confirm. `blocked:` items are not touched until something arrives in INBOX.

Anthropic's Building effective agents article separates the two this way: wiring LLMs together through fixed code paths is a workflow, and an LLM deciding its own process is an agent. This structure is a workflow on the outside and an agent on the inside. The timers, the lock, queue selection, the gate and the rollback are all done by shell and Python in a fixed way, and the model decides only how to finish one item.

## Why I did not use cloud scheduling

Claude Code has routines that run on cron in the cloud. They run even when the laptop is off, but the workspace has to be pushed to a GitHub repository, and the lead lists and API keys go up with it. The step that makes PDFs with headless Chrome cannot run there either. I judged that only something like the monthly inbound re-measurement, which has no lead data, is worth moving there, and went with local timers for now.

There is also the approach of blocking exit with a Stop hook inside one session to keep it running. It takes only one place in the settings, but it has the same limit of ending when the session closes, so I saw it only as a stopgap before moving to timers.

## References

Official documentation and repositories.

- [Claude Code headless (print) mode](https://code.claude.com/docs/en/headless): `-p`, `--output-format json`, `--bare`. This is the interface the runner uses.
- [Claude Code hooks](https://code.claude.com/docs/en/hooks): the `Stop` hook and the `stop_hook_active` flag. The alternative of a loop inside a session.
- [Claude Agent SDK (Python)](https://github.com/anthropics/claude-agent-sdk-python): use this to do the same thing from Python instead of shell. `query()` wraps the CLI over stdio.
- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents): the distinction between workflows and agents.
- [systemd.timer](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html), [systemd.path](https://www.freedesktop.org/software/systemd/man/latest/systemd.path.html): `OnCalendar` and `PathChanged` for user units.

Other projects built on the same idea. The name comes from the Ralph Wiggum loop, named by Geoffrey Huntley, which feeds the same prompt in repeatedly until the work is done. Some of them have few stars, so read the code before running them.

- [Th0rgal/open-ralph-wiggum](https://github.com/Th0rgal/open-ralph-wiggum): wraps several agents, including Claude Code, Codex and Copilot CLI, in a repeat loop.
- [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code): runs repeatedly up to safety limits while tracking progress.
- [flowglad/ralph](https://github.com/flowglad/ralph): picks tasks from an implementation plan and repeats implement, verify, commit. Supports a Docker sandbox.

The difference between the runner in this post and those projects is that the unit of repetition is one queue item rather than re-feeding a prompt, and that the checkbox and the gate, not the model, decide whether the work is done. I do not know yet which is better. Six ticks on the first day are too few to judge.
