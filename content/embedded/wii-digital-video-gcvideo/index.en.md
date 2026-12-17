---
title: "Bypassing the Wii's video encoder: GCVideo and BitBuilt's digital video mod"
description: "A mod that picks up the GPU's digital video with an FPGA ahead of the analog encoder and sends it out over HDMI"
date: 2026-11-26
tags: [fpga, video pipeline, reverse engineering, wii, gcvideo, bitbuilt]
cover: "img/01-shank-first-post.jpg"
target: "Wii"
toc: true
---

I was lying down, browsing BitBuilt on my phone as a break, when I came across an
interesting mod. BitBuilt is a community of people who turn home consoles into
palm-sized handhelds.

The mod intercepts the digital video signal produced by the Wii's GPU with an FPGA
before it enters the analog video encoder, and outputs it straight to HDMI. In short, it
removes an unnecessary conversion stage from the video pipeline.

I have not done this myself. I read the forum posts and the repository documentation and
wrote up what I found.

## Why the encoder was a problem

In the days of the Wii and the GameCube, most TVs were analog CRTs. So the signal flow
looked like this.

```text
GPU (digital pixels) → video encoder (DAC) → composite/component (analog)
        → modern TV / LCD (digitized again by an ADC) → screen
```

By today's standards the signal goes around a full loop: digital → analog → digital.
There are three losses along the way.

| Problem | Cause |
|---|---|
| Lower image quality | Noise and blur from passing through the DAC and ADC, color bleed in composite |
| Input lag | Frame delay while the TV samples and deinterlaces the analog signal |
| Waste in a handheld | The LCD is digital too, yet a conversion chip, power and board area are spent |

A stage that was strictly necessary at the time became dead weight once every screen
turned digital.

## The original: GCVideo for the GameCube

The starting point is [GCVideo](https://github.com/ikorb/gcvideo), an open source project by Ingo Korb (nickname Unseen).

According to the repository description, GCVideo is an FPGA board and VHDL project that
converts the signals of the GameCube's digital video port into standard video signals,
without the dedicated chip found in the official component cable. There is a version
that outputs DVI and a version that outputs component/RGB.

The GameCube had its digital port exposed on the outside, so it was relatively easy to
get at.

## BitBuilt's measurements: the same bus is inside the Wii

The Wii has no digital port. So on the BitBuilt forum there was an effort to probe the
signals around the video encoder chip (AVE) directly with an oscilloscope. The process
is recorded in the worklog
[Analyzing the Wii's Video Encoder](https://bitbuilt.net/forums/threads/analyzing-the-wiis-video-encoder.206/).
All of the posts summarized below were posted on a single day, April 7, 2016.

### Not wanting to take no for an answer

According to the opening of the post, at the time it was thought that a GameCube video
encoder would be hard to get working on the Wii. The moderator Shank said he does not
much like accepting "it can't be done" as an answer, and measured 16 vias on the board
one by one with an oscilloscope. At the very top of the post he wrote in large type that
the information is unconfirmed and that anyone who tries it does so at their own risk.

![Shank's first post. A photo of the board with 16 numbered vias, and the measurements](img/01-shank-first-post.jpg "Source: BitBuilt forum, Shank (#1)")

The measurements show digital data at 0V to 1.8V on several vias, and 54MHz on via 9.
Shank's conclusion is that, as with the GameCube encoder, there are 8 digital video
lines and a 54MHz clock. The post ends by saying that he is not calling it a fish, but
it smells fishy.

### It was already known

Noah wrote of his anticipation, saying that if he had been asked a year earlier whether
a credit-card-sized Wii would ever appear, he would have said absolutely not. The
administrator Aurelio replied that this was something the person who made GCVideo had
already confirmed. The difference is that the Wii's encoder uses 1.8V logic and the
GameCube uses 3.3V logic.

![Replies from Noah and Aurelio](img/02-noah-aurelio.jpg "Source: BitBuilt forum, Noah (#2) · Aurelio (#3)")

The relevant passage of the GCVideo documentation that Aurelio then quoted says the
following. Measurements on a Wii board suggest that there is an internal video data bus
using the same signals as the GameCube's digital video port, and since the Wii uses 1.8V
signals rather than 3.3V, the hardware may need to be modified.

Shank's reply went like this. He was glad the theory was right, but disappointed,
because he thought he had found something new and had not. He also wrote that every time
he brought this up, he was told that it works completely differently and to stop asking.
The last line says he sees a bright future for digital output on the Wii.

![Shank's reply saying the theory was right](img/03-shank-reply.jpg "Source: BitBuilt forum, Shank (#4)")

### The first attempt gave a garbled black-and-white picture

The same day, JacksonS used this information to connect a GameCube encoder to a Wii and
got a garbled black-and-white picture. He chose the positions of the data pins by
guessing, and said he had to connect the Wii's 54MHz signal to the encoder's 27MHz pin.
He also tried with the chip that goes into the component cable, but got no output.

The problem Aurelio pointed out is that the Wii's GPU outputs 1.8V logic signals. He
said every I/O pin needs a level shifter that works up to 54MHz.

![JacksonS's first attempt and Aurelio's answer](img/04-jacksons-attempt.jpg "Source: BitBuilt forum, JacksonS (#8) · Aurelio (#9). The photo of the garbled picture no longer loads")

### Summary

- Like the GameCube encoder, there are 8 digital video lines and a 54MHz clock.
- The logic voltage differs. The GameCube is 3.3V, the Wii is 1.8V.
- There is no external connector, so the wires have to be soldered directly to vias on the board.

## The results: HDMI boards for the Wii

### fujiflex

[fujiflex](https://github.com/mackieks/fujiflex) is a GCVideo board that goes inside a
Wii. The specifications given in the repository documentation are as follows.

- 28×30mm 2-layer flex PCB, about 10 dollars in parts
- Takes 3.3V and 1.8V supplies, and generates 1.2V from 1.8V
- Power consumption 225mW
- Soldered directly to the digital A/V vias of a 4-layer Wii motherboard
- Runs a GCVideo bitstream written to SPI flash. An SPI programmer such as the CH341A and flashrom can be used

### Short Stack

[Short Stack](https://github.com/loopj/short-stack) is a very small Wii built by
stacking a trimmed Wii motherboard with custom boards. The repository presents it as the
smallest Wii that keeps the real proportions. It takes power over USB-C, and outputs
video and audio over GCVideo-based HDMI. It uses fujiflex for the digital A/V output.

## Closing

If the screen is digital, there is no reason to go through analog in between. Removing
one conversion stage improves image quality, lag and power together.

## References

- GCVideo (Ingo Korb): <https://github.com/ikorb/gcvideo>
- GCVideo Wii installation documentation: <https://github.com/ikorb/gcvideo/blob/main/HDL/gcvideo_dvi/README-Wii.md>
- BitBuilt worklog, Analyzing the Wii's Video Encoder: <https://bitbuilt.net/forums/threads/analyzing-the-wiis-video-encoder.206/>
- fujiflex: <https://github.com/mackieks/fujiflex>
- Short Stack: <https://github.com/loopj/short-stack>
- The Definitive Wii Trimming Guide: <https://bitbuilt.net/forums/threads/the-definitive-wii-trimming-guide.198/>
