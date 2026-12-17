---
title: "Looking into boot with ftrace"
description: "Tracing initcalls and module loading by changing only the kernel command line. I practiced on virtme-ng first, without a board"
date: 2026-09-30
tags: [ftrace, kprobe, virtme-ng, boot, debugging]
kernel: "7.3.0-rc1 (media-committers), 6.8 (host)"
toc: true
---

dmesg alone does not show what the kernel did internally while booting. Which initialization
function took a long time and which module came up when are not in the log. Turning ftrace on
from boot time makes that visible.

Before touching a board directly, I set up an environment so the same exercise can be done on
a PC. I boot the kernel with virtme-ng, and I also added a script that picks the slow initcalls
out of the resulting log.

## Tracing enabled from the command line

To see the boot process, the tracer has to be on before the kernel comes up. This is specified on the kernel command line.

| Parameter | Meaning |
|---|---|
| `trace_event=initcall:*` | Record initcall start and finish |
| `trace_event=module:module_load` | Record module loading |
| `trace_event=sched:sched_process_exec` | Programs that were executed |
| `trace_event=syscalls:sys_enter_openat` | Files that were opened |
| `ftrace=function` | Function tracer from early boot |
| `ftrace=function_graph` + `ftrace_graph_filter=<function>` | Call graph, limited to a target |
| `trace_buf_size=8M` | Ring buffer size per CPU |
| `tp_printk` | Also print the trace to the kernel log |

If `trace_buf_size` is not increased, the default buffer is small and the records from early boot get overwritten by later ones.

On a Raspberry Pi, edit `/boot/firmware/cmdline.txt`. This file must be a single line, with one
space between options. If a line break gets in, everything after it is ignored.

## Practicing on virtme-ng first

A board is not required. A kernel tree that has already been built can be booted as is. Here I used
the media-committers tree of linux-media (7.3.0-rc1, commit `391e6244`).

```bash
vng --run ~/linux-media/media-committers \
    --rwdir=$HOME/kea-debug-practice/out \
    --append 'trace_event=initcall:*,module:module_load trace_buf_size=8M' \
    --exec 'cp /sys/kernel/tracing/trace $HOME/kea-debug-practice/out/vng-initcall.log'
```

`--rwdir` takes the form `--rwdir=path` or `--rwdir=guestpath=hostpath`. At first I wrote
`path:path` and got `invalid --rwdir parameter`.

When running non-interactively with `--exec`, if there is no tty the warning below appears and the output is lost.

```
WARNING: stdin/stdout/stderr not accessible via /proc/self/fd,
falling back to limited redirection (stderr may be lost).
```

Wrapping it as `script -q -c '<vng command>' /dev/null` fixes this. Running it inside tmux also works.

{{< note measured >}}
Booting this way captured 1398 lines of trace and 688 initcalls.
{{< /note >}}

## Picking out slow initcalls

The difference between the timestamps of `initcall_start` and `initcall_finish` is the execution time of that function.
Instead of scanning the log by eye, I wrote a script that pairs them up and calculates it.

```
initcall 688개, 합계 16727.0 ms

 순위     소요(ms)      끝난 시각(s)  함수
  1  15608.941     16.606694  virtio_pci_driver_init
  2    398.772      0.798171  acpi_init
  3    143.389     16.758518  virtio_console_init
  4    142.904     17.031419  param_sysfs_builtin_init
  5     94.432      0.958351  svm_init
```

First place is 15.6 seconds. It is the process of attaching virtio devices on QEMU, so the value
is likely to be different on a real board. I have not yet verified why it took this long.

Level transitions are recorded as well. They appeared 10 times, in the order `console` → `early` → `pure` → `core` → `postcore`.
Initcalls run in level order, so this is useful for seeing which stage the time piled up in.

## The userspace side

What runs after boot finishes and which files it opens can be seen the same way. It works with
what is already there, without modifying the kernel.

- Programs that were executed: the `sched:sched_process_exec` tracepoint
- Files that were opened: attach a kprobe to `vfs_open`

```bash
echo 'p:vfsopen vfs_open' > /sys/kernel/tracing/kprobe_events
echo 1 > /sys/kernel/tracing/events/kprobes/vfsopen/enable
echo 1 > /sys/kernel/tracing/events/sched/sched_process_exec/enable
```

To do this at boot time, put `trace_event=sched:sched_process_exec,syscalls:sys_enter_openat`
on the command line. It is useful for chasing a case where loading fails because a library path is wrong.

{{< note todo >}}
The kprobe scripts need root, so I have not run them yet. The script that puts
cmdline into a Raspberry Pi has not been verified on a Pi either.
{{< /note >}}

## Checking the environment

Before the exercise, check that the relevant options are enabled in the kernel. On both the 6.8 kernel of Ubuntu 22.04 and
media-committers 7.3.0-rc1, all of the following were `y`.

```
CONFIG_FTRACE, CONFIG_FUNCTION_TRACER, CONFIG_FUNCTION_GRAPH_TRACER,
CONFIG_FTRACE_SYSCALLS, CONFIG_KPROBE_EVENTS, CONFIG_UPROBE_EVENTS
```

If tracefs is not mounted, mount it first.

```bash
sudo mount -t tracefs nodev /sys/kernel/tracing
```

## Scripts

The scripts used here are in a repository. It contains the environment check, the virtme-ng run, the initcall analysis,
the strace · gdb · uprobe · kprobe exercises, and the Raspberry Pi cmdline editing.

<https://github.com/squid55/linux-boot-debug-practice>

```bash
git clone https://github.com/squid55/linux-boot-debug-practice
cd linux-boot-debug-practice
./00-setup/check-env.sh
KDIR=~/linux ./01-boot-ftrace/run-vng.sh initcall
```

## References

I chose the exercise topics by following along with the public videos below. In the videos, boot-time ftrace is turned on
by editing cmdline on a Raspberry Pi 5, and a kernel patch is used for userspace tracing.
Here I changed that to getting the same information from existing tracepoints and kprobes, without a patch.

- Austin Kim, KEA (part1) Boot-time ftrace setup and practice: <https://www.youtube.com/watch?v=C79JWmxnWHo>
- Austin Kim, KEA (part2) userspace behavior debugging practice: <https://www.youtube.com/watch?v=U5_5nR8OqME>

Read the kernel documentation alongside.

- `Documentation/trace/ftrace.rst`
- `Documentation/trace/kprobetrace.rst`
- `Documentation/admin-guide/kernel-parameters.txt`
