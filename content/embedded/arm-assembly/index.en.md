---
title: "ARM assembly"
description: "Where reading assembly is needed, and two short loops ported to C and inline assembly to compare what the compiler produces"
date: 2026-11-02T17:00:00+09:00
tags: ["arm", "assembly", "inline assembly", "gcc", "volatile"]
target: "ARM (built for ARMv4T)"
toc: true
codecolor: true
---

## Where it comes up in practice

These days I get a lot of help from AI agents when reading code. Still, just as knowing a little about a car's engine and internals lets you say more precisely what is wrong, I thought that knowing even a little about how code runs underneath might let me ask the AI faster and more precisely too. So this is not about writing assembly myself. I put it together to read what the code is ultimately trying to do.
Firmware is mostly written in C, and writing assembly by hand from scratch is rare. Even so, in product development there are cases that only get solved by reading assembly. As far as I have looked into it, these are the places.

| Situation | Why assembly is needed |
|---|---|
| The product died in the field | All that is left is register values such as PC, LR and SP, and a stack dump. You cannot attach a debugger to a production unit, so you match these values against `objdump -d` output to find which instruction it died on |
| Bringing up a new chip for the first time (bring-up) | Right after reset there is no stack and no DRAM, so C cannot run. The vector table, stack, clocks, DRAM initialization, and turning on the caches and MMU are done in assembly |
| The C code is right but the behavior differs | The optimizer removed a loop, `volatile` is missing, or a memory barrier is missing on multicore. The cause only shows in the compiled result |
| Code that has to finish in time | In short, frequently run sections such as motor control interrupts, signal processing and memory copies, the instruction count is the time |
| Certification and security | Aviation and automotive safety standards sometimes require verification down to the object code the compiler produced. Secure boot, secure monitor calls and firmware vulnerability analysis are also machine-code-level work |

```mermaid
flowchart LR
    A["Crash in the field"] --> B["Register dump<br/>PC, LR, SP"]
    B --> C["Find the PC address<br/>in objdump -d"]
    C --> D["Check that instruction<br/>and the source line"]
    D --> E["Narrow down the cause"]
```

I have been told that the first two are the ones people run into most often. Being able to match a crash dump against the disassembly helps narrow down the cause.

## Instructions that cannot be written in C

Some instructions cannot be produced with C syntax. In those places you put a few lines of assembly directly inside a C function. This is inline assembly.

| What you want to do | ARM instruction | Why C cannot express it |
|---|---|---|
| Read the status register (CPSR) | `mrs` | C has no variable that corresponds to CPSR |
| Disable and enable interrupts | `cpsid i` / `cpsie i` | A dedicated instruction that changes the CPU mode bits |
| Sleep until an interrupt arrives | `wfi` | There is no corresponding C operation |
| Guarantee memory ordering | `dmb` / `dsb` / `isb` | `volatile` only restrains the compiler and does not stop the CPU from reordering |
| Atomic increment | `ldrex` / `strex` | The hardware checks that nothing intervened between the read and the write |

CMSIS functions such as `__disable_irq()`, `__WFI()` and `__DMB()` turn out, when opened, to be one line of inline assembly like these.

Even if I do not write it myself, I want to look at assembly to know what the C I wrote ends up meaning, its intent. The compiler does not carry C code over line by line. Depending on the optimization options it removes loops or changes computations. Below I checked this directly with two short loops.

## Example 1: LED counter

Suppose an 8-bit LED register sits at 0x30002000, and the ninth bit (bit 8) must be 1 for the output to be enabled. The following ARM assembly shows a binary counter on these LEDs.

```arm
        mov   r0, 0x30000000
        mov   r1, #0x000F0000
        mov   r2, #0xFF
LOOP:
        mvn   r3, r2
        orr   r4, r3, #0x100
        str   r4, [r0, #0x2000]
DELAY:
        subs  r1, r1, #0x01
        bne   DELAY
        mov   r1, #0x000F0000
        subs  r2, r2, #0x01
        bne   LOOP
```

```mermaid
flowchart TD
    S["r0 = 0x30000000<br/>r1 = 0xF0000<br/>r2 = 0xFF"] --> L["LOOP<br/>r4 = ~r2 | 0x100<br/>write to LED"]
    L --> D["DELAY<br/>r1 = r1 - 1"]
    D -- "r1 ≠ 0" --> D
    D -- "r1 = 0" --> N["r1 = 0xF0000<br/>r2 = r2 - 1"]
    N -- "r2 ≠ 0" --> L
    N -- "r2 = 0" --> E["End"]
```

| Instruction | What it does |
|---|---|
| `mov r0, 0x30000000` | Base address. The LED register is 0x2000 away from here, at 0x30002000 |
| `mov r1, #0x000F0000` | Initial value of the delay counter (983,040) |
| `mov r2, #0xFF` | Counter for the value to output. Counts down by 1 from 255 |
| `mvn r3, r2` | r3 = ~r2. Inverts every bit |
| `orr r4, r3, #0x100` | Sets the ninth bit (bit 8). The output enable bit |
| `str r4, [r0, #0x2000]` | Writes to 0x30002000. The LEDs change at this moment |
| `subs r1, r1, #1` / `bne DELAY` | Loops until r1 reaches 0. A delay that does nothing but spend time |
| `mov r1, #0x000F0000` | Refills the counter for the next delay |
| `subs r2, r2, #1` / `bne LOOP` | Decrements r2 and goes back to the top if it is not 0 |

r2 starts at 0xFF because there are 8 LED bits. While r2 goes down through 0xFF, 0xFE, …, 0x01, the low 8 bits inverted by `mvn` go up through 0x00, 0x01, …, 0xFE. The LEDs show a binary counter going up one at a time from 0. When r2 reaches 0, `bne LOOP` falls through, so 0xFF is never output.

0xFF is a constant that fits directly inside an ARM instruction (an 8-bit value rotated by an even amount), so `mov` is enough and `ldr r2, =0xFF` is not needed. 0x30000000 and 0x000F0000 can use `mov` for the same reason.

{{< svg src="bits-en.svg" caption="Bit layout of the value written to the LED register" >}}

### What this code is for

The code shows the binary numbers 0 through 254 in turn on 8 LEDs, pausing briefly after each number with a delay loop. For the human eye to see it there has to be time between writes, and that time is made without a timer, by having the CPU spin an empty loop.

### It does not assemble as written

I assembled this code with GNU as (arm-none-eabi, GCC 12.2.0).

```text
led.s:11: Error: bad immediate value for offset (8192)
```

`str r4, [r0, #0x2000]` is the line that fails. The `str` offset in ARM mode only holds 12 bits (±4095), and 0x2000 is 8192. Switching to Thumb mode stops on the same line with `offset out of range`. To use it for real, the address has to be combined beforehand.

```arm
        ldr   r0, =0x30002000      @ load the address from the literal pool
        ...
        str   r4, [r0]
```

GNU as did accept the missing `#` in things like `mov r0, 0x30000000`.

## Porting to C

Mapping the instructions one to one gives this.

```c
#include <stdint.h>

#define LED (*(volatile uint32_t *)0x30002000)

void led(void)
{
    uint32_t r1 = 0x000F0000;
    uint32_t r2 = 0xFF;

    do {
        LED = ~r2 | 0x100;          /* mvn r3, r2 / orr r4, r3, #0x100 / str */
        do {
            r1--;                   /* subs r1, r1, #1 */
        } while (r1 != 0);          /* bne DELAY */
        r1 = 0x000F0000;
        r2--;                       /* subs r2, r2, #1 */
    } while (r2 != 0);              /* bne LOOP */
}
```

`subs` + `bne` means "decrement, then check for 0", so it is `do … while` and not `while`. The LED register has to be declared `volatile` so that the compiler does not remove or merge the writes.

## Compiling with -O2 makes the delay disappear

This is the result of compiling the C code above with `arm-none-eabi-gcc -marm -mcpu=arm7tdmi -O2`.

```arm
00000000 <led>:
   0:	mvn	r3, #255	; 0xff
   4:	ldr	r2, [pc, #16]	; 1c <led+0x1c>
   8:	str	r3, [r2]
   c:	add	r3, r3, #1
  10:	cmn	r3, #1
  14:	bne	8 <led+0x8>
  18:	bx	lr
  1c:	.word	0x30002000
```

Two things are visible.

First, the delay loop is gone entirely. r1 is a local variable that is not used anywhere, so the compiler concludes that the result is the same with the loop removed. All 255 writes to the LEDs happen, but with no pause between them.

Second, `orr #0x100` is gone too. r2 is at most 0xFF, so `~r2` is always 0xFFFFFF00 or more, and bit 8 is already 1. `| 0x100` does not change the result. Instead of decrementing r2 and inverting it, the compiler turned this into code that starts at 0xFFFFFF00, counts up by 1, and stops when it reaches 0xFFFFFFFF. In the original assembly too, `orr` does nothing in practice. My guess is that the line was put in to make sure bit 8 is set.

To keep the delay, make the counter `volatile`.

```c
void led(void)
{
    for (uint32_t r2 = 0xFF; r2 != 0; r2--) {
        LED = ~r2 | 0x100;
        for (volatile uint32_t r1 = 0x000F0000; r1 != 0; r1--)
            ;
    }
}
```

```arm
  18:	ldr	r3, [sp, #4]
  1c:	cmp	r3, #0
  20:	beq	3c <led+0x3c>
  24:	ldr	r3, [sp, #4]
  28:	sub	r3, r3, #1
  2c:	str	r3, [sp, #4]
  30:	ldr	r3, [sp, #4]
  34:	cmp	r3, #0
  38:	bne	24 <led+0x24>
```

The loop stays, but a `volatile` variable has to be read from and written to memory (the stack) every time, so one pass becomes 6 instructions. The hand-written assembly is 2: `subs` + `bne`. Even for the same 0xF0000 iterations the time taken is different. The length of a delay made this way changes with the compiler options and the CPU clock.

## Putting it in as inline assembly

The same loop placed inside a C function with GCC extended asm looks like this.

```c
void led(void)
{
    uint32_t base = 0x30002000, cnt = 0x000F0000, val = 0xFF, tmp;

    __asm__ volatile(
        "1:  mvn   %[tmp], %[val]          \n"
        "    orr   %[tmp], %[tmp], #0x100  \n"
        "    str   %[tmp], [%[base]]       \n"
        "2:  subs  %[cnt], %[cnt], #1      \n"
        "    bne   2b                      \n"
        "    mov   %[cnt], #0x000F0000     \n"
        "    subs  %[val], %[val], #1      \n"
        "    bne   1b                      \n"
        : [cnt] "+r"(cnt), [val] "+r"(val), [tmp] "=&r"(tmp)
        : [base] "r"(base)
        : "cc", "memory");
}
```

- The four fields separated by colons are, in order, the instruction string, the output operands, the input operands, and what gets changed (clobbers).
- `"+r"` is a register that is read and written. `"=&r"` is an output that is overwritten before the inputs have all been read, which means it must not be given the same register as an input.
- `subs` changes the flags, so `"cc"` is listed, and the code writes to the LED register, so `"memory"` is listed.
- Labels use numeric labels such as `1:` / `1b`. If the function is inlined in several places, named labels would be duplicated.
- Without `volatile`, nobody uses the output values, so the whole asm statement can be removed.

Even when compiled with -O2, the instructions inside the asm stay as they are. Only the register numbers were chosen by the compiler.

```arm
   0:	mov	r3, #983040	; 0xf0000
   4:	mov	r2, #255	; 0xff
   8:	ldr	r1, [pc, #32]	; 30 <led+0x30>
   c:	mvn	r0, r2
  10:	orr	r0, r0, #256	; 0x100
  14:	str	r0, [r1]
  18:	subs	r3, r3, #1
  1c:	bne	18 <led+0x18>
  20:	mov	r3, #983040	; 0xf0000
  24:	subs	r2, r2, #1
  28:	bne	c <led+0xc>
  2c:	bx	lr
```

## Checking by running it

{{< note measured >}}
I ran each version in ARM mode on the CPU emulator Unicorn 2.1.4 and recorded every value written to 0x30002000. I have no board, so I did not see the LEDs actually light up.
{{< /note >}}

| Version | Writes | First value | Last value | One delay pass |
|---|---|---|---|---|
| Assembly (only the address fixed) | 255 | 0xFFFFFF00 | 0xFFFFFFFE | 2 instructions |
| C, -O0 | 255 | 0xFFFFFF00 | 0xFFFFFFFE | 6 instructions |
| C, -O2 | 255 | 0xFFFFFF00 | 0xFFFFFFFE | none |
| C, -O2, `volatile` counter | 255 | 0xFFFFFF00 | 0xFFFFFFFE | 6 instructions |
| Inline asm, -O2 | 255 | 0xFFFFFF00 | 0xFFFFFFFE | 2 instructions |

{{< svg src="delay-en.svg" caption="Number of instructions executed between the second and third LED writes on Unicorn" >}}

All five versions wrote the same values to the LEDs. The low 8 bits go up as 00000000, 00000001, 00000010, … 11111110. The only difference is the time between writes. For the same behavior, the number of instructions executed between writes ranged from 4 to about 5.9 million, and the -O0 and `volatile` versions were about 3 times the hand-written assembly. "One delay pass" is the instruction count of the inner loop in the disassembly.

## Example 2: adding 64 words

This time it is a loop that reads values from memory. It starts with the array address already in r0.

```arm
        mov   r3, r0
        mov   r0, #0
        mov   r1, #64
Loop:
        ldr   r2, [r3], #4
        add   r0, r0, r2
        subs  r1, r1, #1
        bne   Loop
```

| Instruction | What it does |
|---|---|
| `mov r3, r0` | Moves the array address to r3. r0 is reused to hold the sum |
| `mov r0, #0` | Sum = 0 |
| `mov r1, #64` | Iteration count 64 |
| `ldr r2, [r3], #4` | Reads the 4 bytes r3 points to into r2, then adds 4 to r3 |
| `add r0, r0, r2` | Adds it to the sum |
| `subs r1, r1, #1` / `bne Loop` | Exits after 64 iterations |

The loop runs 64 times and reads 4 bytes each time, so it processes 64 × 4 = 256 bytes.

{{< svg src="postindex-en.svg" caption="Post-index addressing: the pointer moves after the read" >}}

### What this code is for

It is a function that computes the sum of 64 32-bit values. The reason r0 is moved to r3 at the start is the ARM procedure call standard (AAPCS). The first argument comes in through r0, and the return value also goes out through r0. So the incoming address is moved to another register and r0 is used to hold the sum. The value left in r0 when the loop ends is the function's return value as is.

`[r3], #4` is post-index addressing: "read, then increase r3 by 4". It is the same as `*p++` in C. `[r3, #4]!`, with the offset inside the brackets, is the opposite: "add 4 first, then read from that address" (pre-index), which in C is close to `*++p`.

### Porting to C

```c
#include <stdint.h>

uint32_t sum(const uint32_t *p)
{
    uint32_t total = 0;          /* mov r0, #0  */
    uint32_t n = 64;             /* mov r1, #64 */

    do {
        total += *p++;           /* ldr r2, [r3], #4 / add r0, r0, r2 */
    } while (--n != 0);          /* subs r1, r1, #1 / bne Loop */

    return total;                /* r0 */
}
```

Compiled with -O2, this comes out almost the same as the hand-written code.

```arm
00000000 <sum>:
   0:	mov	r3, r0
   4:	mov	r0, #0
   8:	add	r1, r3, #256	; 0x100
   c:	ldr	r2, [r3], #4
  10:	cmp	r1, r3
  14:	add	r0, r0, r2
  18:	bne	c <sum+0xc>
  1c:	bx	lr
```

`mov r3, r0` and the post-index `ldr` appear unchanged. The difference is the counter. The compiler does not count r1 down from 64. It puts the end address r3 + 256 in r1 and stops when r3 reaches it. The number of bytes to process, 256, is visible directly in the instruction.

Writing the same thing as `for (int i = 0; i < 64; i++) total += p[i];` gave `ldr r1, [r3, #4]!` at -O2, the pre-index form. Depending on how the C is written, the same loop gets a different addressing mode.

Targeting a Cortex-A9 with NEON and passing `-O3 -mfpu=neon` makes the loop disappear altogether. It turns into 16 `vld1.32` loads of 16 bytes each and the vector add `vadd.i32`.

```arm
  10:	vld1.32	{d16-d17}, [r3]!
  14:	vld1.32	{d18-d19}, [r3]
  1c:	vadd.i32	q8, q8, q9
  ...
  bc:	vpadd.i32	d7, d7, d7
  c0:	vmov	r0, s14
  c4:	bx	lr
```

### Checking by running it

{{< note measured >}}
I passed the address of an array filled with 1 through 64 in r0 and ran it on Unicorn. I counted the reads of the array region and the instructions executed. I did not run the NEON version.
{{< /note >}}

| Version | Return value r0 | Array reads | Bytes read | Instructions executed |
|---|---|---|---|---|
| Assembly | 2080 | 64 | 256 | 260 |
| C (`*p++`), -O0 | 2080 | 64 | 256 | 845 |
| C (`*p++`), -O2 | 2080 | 64 | 256 | 260 |
| C (`p[i]`), -O2 | 2080 | 64 | 256 | 261 |

The sum of 1 through 64 is 64 × 65 / 2 = 2080, so all four versions added correctly. -O2 executed the same number of instructions as the hand-written assembly, and -O0 executed more than 3 times as many because it reads and writes the local variables on the stack every time.

## Build environment

arm-none-eabi-gcc 12.2.0 (bundled with Xilinx Vitis 2023.2). Where not stated otherwise the options were `-marm -mcpu=arm7tdmi`, and the NEON example was compiled with `-marm -mcpu=cortex-a9 -mfpu=neon -mfloat-abi=hard -O3`. Execution was on the CPU emulator Unicorn 2.1.4.
