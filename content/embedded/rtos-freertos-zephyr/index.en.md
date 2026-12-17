---
title: "What an RTOS is: FreeRTOS and Zephyr"
description: "Basic RTOS concepts, how the two RTOSes differ, how to run them, and how to contribute"
date: 2026-11-24
tags: [rtos, freertos, zephyr, qemu, contributing]
cover: "img/03-rtos-tasks.jpg"
target: "QEMU (Cortex-M3)"
toc: true
---

I wrote up the basic concepts of an RTOS, then downloaded the FreeRTOS and Zephyr sources and
ran the official examples in QEMU. I did not put anything on a board.

The concept explanations and figures come from the lecture material
[STM32 FreeRTOS basics](https://higenis.notion.site/STM32F407-KIT-RTOS-21a79ff1b1b380f298f6e62ddb515708) (in Korean).
The lecture video is [here](https://www.youtube.com/watch?v=MwR26KT6EzU).
The numbers are values I counted myself in the sources I downloaded in November 2026.

## Why use an RTOS

Typical firmware has a super loop structure. Every function goes inside one loop and runs in
order. Functions that have to run concurrently are written as interrupt service routines.

![Super loop structure](img/02-super-loop.jpg "Super loop. Source: STM32 FreeRTOS basics")

In an RTOS, functions are split into tasks. Tasks run independently of each other, so you can
focus only on implementing what each task does.

![Task structure in an RTOS](img/03-rtos-tasks.jpg "RTOS. Each task has its own loop. Source: STM32 FreeRTOS basics")

In reality only one task runs at a time. Because they are switched quickly, all tasks appear to
run at the same time.

![What the CPU actually does and what the user perceives](img/04-multitask.jpg "Left: what the CPU actually does. Right: what the user sees. Source: STM32 FreeRTOS basics")

## The scheduler and real time

The scheduler is the module that makes several tasks operate concurrently.

![The scheduler connects the CPU to tasks](img/05-scheduler.jpg "Scheduler. Source: STM32 FreeRTOS basics")

| Term | Meaning |
|---|---|
| Context | The minimum data a task needs in order to run. CPU registers, stack pointer |
| Context switching | The process in which the scheduler swaps task contexts according to its policy |
| TCB | A block holding the basic information of a task. It includes the context |

Real time means finishing a job or responding within a target time. In an operating system,
each task is given a priority, and the system guarantees that a higher-priority task runs first.
An operating system that supports this kind of preemptive scheduling is called an RTOS.

![Preemption by priority](img/06-preempt.jpg "A higher-priority task pushes out a lower-priority one. Source: STM32 FreeRTOS basics")

The FreeRTOS book and the Zephyr documentation state the same rule. The scheduler always runs
the highest-priority one among those that can run. FreeRTOS calls this unit a task, and Zephyr
calls it a thread.

## Memory

Ordinary firmware uses one heap and one stack for the whole project.

![Memory layout of ordinary firmware](img/07-memory.jpg "Stack, heap, static area. Source: STM32 FreeRTOS basics")

In an RTOS, a stack and a TCB are allocated separately for each task. In FreeRTOS,
`xTaskCreate()` takes them from the heap and `xTaskCreateStatic()` uses the static area. The
latter is available only when `configSUPPORT_STATIC_ALLOCATION` is set to 1.

![Memory layout of an RTOS](img/08-rtos-memory.jpg "Each task has a stack and a TCB. Source: STM32 FreeRTOS basics")

FreeRTOS lets you pick the heap management scheme from five options, heap_1 through heap_5.

![heap_1](img/09-heap1.jpg "heap_1. It only allocates and never frees. Source: STM32 FreeRTOS basics")

![heap_4](img/10-heap4.jpg "heap_4. It merges adjacent freed blocks. This is the commonly used scheme. Source: STM32 FreeRTOS basics")

## Communication between tasks

Several tasks run concurrently, so there has to be a way to handle resources that only one task
may access at a time. The same mechanisms are also used to pass data between tasks or to
synchronize them.

A semaphore is a variable that holds a value. If the value is nonzero, access is allowed, and
if it is 0, the task waits until the value increases.

![Semaphore](img/11-semaphore.jpg "A counting semaphore with a value of 3. Source: STM32 FreeRTOS basics")

A mutex manages a resource that strictly one task at a time may access. The FreeRTOS book
describes a mutex as a special kind of binary semaphore.

![Mutex](img/12-mutex.jpg "Only the task holding the mutex accesses the resource. Source: STM32 FreeRTOS basics")

A queue stores data first in, first out and passes it between tasks.

![Queue](img/13-queue.jpg "Queue. Source: STM32 FreeRTOS basics")

## FreeRTOS and Zephyr

{{< svg src="stack-en.svg" caption="The scope each project's repository covers" wide=true >}}

The kernels are about the same size. FreeRTOS is 17,023 lines and Zephyr is 16,287 lines. The
difference is outside the kernel. The FreeRTOS repository goes as far as the kernel and the
port layer, and drivers are taken from the chip vendor. The Zephyr repository also contains
drivers and 1,173 board definitions, and the hardware configuration is written in devicetree.

| | FreeRTOS | Zephyr |
|---|---|---|
| Version (when downloaded) | V11.1.0+ | 4.5.99 |
| License | MIT | Apache 2.0 |
| Repository scope | Kernel | Kernel, drivers, subsystems |
| Configuration | `FreeRTOSConfig.h` | Kconfig (`prj.conf`), devicetree |
| Build | Differs per project. The example uses `make` | `west build` |
| Unit of execution | Task `xTaskCreate()` | Thread `k_thread_create()` |
| Maintained by | FreeRTOS Team (AWS employees) | Zephyr Project |

## Zephyr and Nordic

The board list in the Zephyr documentation has 23 boards from Nordic Semiconductor. Nordic also
treats Zephyr as its official path. The Nordic site says the older nRF5 SDK is in maintenance
mode, and recommends the Zephyr-based nRF Connect SDK for new projects.

![nRF52 DK](img/14-nordic-dk.jpg "nRF52 DK. Source: Nordic Semiconductor, nRF52 DK Product Brief 2.1")

The nRF52 DK is one of them. This is what the product brief says.

| Item | Details |
|---|---|
| Use | Bluetooth LE, Bluetooth mesh, ANT, 2.4 GHz |
| SoC | nRF52810, nRF52832 |
| CPU | Arm Cortex-M4, with floating point support |
| Debugger | SEGGER J-Link built into the board |
| Board features | 4 LEDs, 4 buttons, NFC antenna, Arduino Uno Rev. 3 compatible connector |
| Power | USB, external supply, CR2032 battery |

The debugger is on the board, so one USB cable is enough to flash and debug.

Where Nordic differs from other boards is LTE. However, LTE is in the nRF91 series, not the
nRF52. The nRF91 series is a SiP that supports LTE-M and NB-IoT. Four Nordic boards mention LTE
in the Zephyr documentation.

| Board | Description in the Zephyr documentation |
|---|---|
| nRF9160 DK | LTE-M, NB-IoT |
| nRF9151 DK, nRF9161 DK, nRF9131 EK | LTE-M, NB-IoT, GNSS, DECT NR+ |

Of these, this is what the nRF9151 DK [product page](https://www.nordicsemi.com/Products/Development-hardware/nRF9151-DK)
says. The nRF9160 DK product page recommends the nRF9151 DK for new designs.

![nRF9151 DK](img/16-nrf9151-dk.jpg "nRF9151 DK. Source: Nordic Semiconductor")

| Item | Details |
|---|---|
| Use | LTE-M, NB-IoT, GNSS, DECT NR+ |
| SiP | nRF9151. 64 MHz Arm Cortex-M33, 1 MB flash, 256 KB RAM |
| Security | Arm TrustZone, Arm CryptoCell |
| LTE bands | B1-B5, B8, B12, B13, B17-B20, B25, B26, B28, B65, B66, B85 |
| Antennas | Antenna for LTE-M, NB-IoT and DECT NR+ and a GNSS patch antenna on the board |
| SIM | nano (4FF) slot and an MFF2 footprint. Software SIM also supported. A SIM with free data is included |
| Debugger | SEGGER J-Link built into the board |
| Board features | 4 LEDs, 4 buttons, Arduino Uno Rev3 compatible |
| Shipped firmware | Serial LTE Modem application, driven with AT commands |

It looks similar to the nRF52 DK. Both have an Arduino-compatible connector, 4 LEDs and 4
buttons each, and a built-in J-Link. What differs is the radio.

## Running in QEMU

I ran the official example of each, unmodified, on a Cortex-M3 emulator.

For Zephyr it is `samples/synchronization`. Two threads hand the turn to each other with
semaphores.

```bash
west build -b qemu_cortex_m3 samples/synchronization
west build -t run
```

```
*** Booting Zephyr OS build 10574f82fcaf ***
thread_a: Hello World from cpu 0 on qemu_cortex_m3!
thread_b: Hello World from cpu 0 on qemu_cortex_m3!
thread_a: Hello World from cpu 0 on qemu_cortex_m3!
thread_b: Hello World from cpu 0 on qemu_cortex_m3!
```

For FreeRTOS it is the blinky in `Demo/CORTEX_MPS2_QEMU_IAR_GCC`. One task and a software timer
put values into a queue, and another task receives and prints them.

```bash
make PICOLIBC=1 CC=arm-zephyr-eabi-gcc LD=arm-zephyr-eabi-gcc SIZE=arm-zephyr-eabi-size
qemu-system-arm -machine mps2-an385 -cpu cortex-m3 \
    -kernel output/RTOSDemo.out -monitor none -nographic -serial stdio
```

```
Message received from task
Message received from task
Message received from software timer
Message received from task
```

{{< note measured >}}
Both outputs are results of runs I did myself. The compiler I had did not come with newlib-nano,
so I built the FreeRTOS example with the Zephyr SDK compiler and the example Makefile's
`PICOLIBC=1` option. I also had to fetch the trace library submodule (`FreeRTOS-Plus-Trace`)
separately.
{{< /note >}}

The FreeRTOS repository has seven demos for QEMU, including ones for RISC-V. The official
documentation has a guide to the
[RISC-V QEMU sifive_e demo](https://freertos.org/Documentation/02-Kernel/03-Supported-devices/04-Demos/Others/RTOS-RISC-V-FreedomStudio-QMEU).
I did not run this demo.

![The RISC-V QEMU demo page in the FreeRTOS documentation](img/15-freertos-riscv-qemu.jpg "A demo built in SiFive Freedom Studio and run on QEMU's sifive_e model. Source: freertos.org")

## The flow for putting it on hardware

{{< svg src="flow-en.svg" caption="Solid lines are the path I ran, dashed lines are the path for putting it on a board" wide=true >}}

An emulator and a board differ only in where the executable is handed over. The Zephyr
documentation gives `west flash` as the command for flashing a board. Which probe is used
differs from board to board.

## How to contribute

| | Linux kernel | Zephyr | FreeRTOS |
|---|---|---|---|
| Where to send | Mailing list | GitHub pull request | GitHub pull request |
| Sign-off | `Signed-off-by` | `Signed-off-by` (DCO) | A CLA may be requested for large changes |
| Prior discussion | List | List or Discord | Forum, then an issue |
| Merge condition | Applied by a maintainer | CI passes and merge criteria are met | 2 approvals, one from a CODEOWNER |

The Zephyr contribution documentation has a clause saying an AI agent must not add
`Signed-off-by`. It is the same as what the Linux kernel documentation says.

I wrote about my experience on the Linux side in [linux-media kernel patch](../../kernel/v4l2/vivid-patches-merged/index.md).

## Where to look next

Zephyr runs a Discord server. The address given in the contribution documentation is <https://chat.zephyrproject.org>.
Channels are split by subsystem.

![The rules channel of the Zephyr Discord](img/01-zephyr-discord.jpg "Channels such as general, bt, devenv, build-system and west are visible on the left")

- STM32 FreeRTOS basics (Notion, in Korean): <https://higenis.notion.site/STM32F407-KIT-RTOS-21a79ff1b1b380f298f6e62ddb515708>
- Lecture video: <https://www.youtube.com/watch?v=MwR26KT6EzU>
- Baram on YouTube: <https://www.youtube.com/@chcbaram>
- Zephyr documentation: <https://docs.zephyrproject.org/>
- nRF52 DK product brief: <https://nsscprodmedia.blob.core.windows.net/prod/software-and-other-downloads/product-briefs/nrf52-dk-product-brief.pdf>
- nRF9151 DK product page: <https://www.nordicsemi.com/Products/Development-hardware/nRF9151-DK>
- FreeRTOS kernel repository: <https://github.com/FreeRTOS/FreeRTOS-Kernel>
- FreeRTOS book: <https://github.com/FreeRTOS/FreeRTOS-Kernel-Book>
