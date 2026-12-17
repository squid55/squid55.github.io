---
title: "Five camera security topics that start from the EN683"
description: "I looked for gaps in my employer's publicly documented tech stack and tied five papers to experiments that can start on an EN683 board"
date: 2026-10-28T01:55:00+09:00
tags: ["en683", "secure boot", "remote attestation", "fuzzing", "ebpf", "iot security"]
target: "EN683"
cover: "img/en683-overview.jpg"
toc: true
---

After tracing EN683 secure boot through the source, I wanted to know how security is put together across the whole camera product line that uses the same chip. I read the security white papers and support documents my employer has published, and wrote down what is left open after secure boot. For each gap I attached one paper to refer to, and a first experiment that can be tried on an EN683 board. I wrote this while still studying the area, so parts of it may be wrong.

Everything written here about my employer comes from public material. I did not use internal company documents, SDK source or keys in this post.

## What I have already confirmed on the EN683

![EN683 overview image: security engine, ISP and NPU features with a block diagram](img/en683-overview.jpg "EN683 overview material. Source: Eyenix, image published by Boannews")

Starting with what the public overview material says: the CPU is a quad-core 64-bit RISC-V (Rocket), and the NPU does up to 5.4 TOPS with 2MB of SRAM. The security engine entry lists Root of Trust, Secure Boot, AES, ARIA, HASH, PKA, TRNG and mosaic-based privacy protection, and Signed Video is marked TBD. The block diagram shows a Crypto/Secure block, SRAM/OTP/ROM and JTAG as separate blocks.

From what I traced in the SDK source in [Secure Boot on EN683](../../guides/secure-boot-en683/index.md), I repeat only what this post needs.

- The CPU is 64-bit RISC-V (rv64imafdc) with several harts. Hart 3 runs the video core (ISP) firmware.
- Boot goes BootROM → SPL → OpenSBI (M-mode) + U-Boot (S-mode) → kernel. OpenSBI sits inside the U-Boot FIT, so it is verified together with it when SPL verifies the FIT.
- The security module is an EIP-130, and keys and configuration go into OTP.
- The security module has a monotonic counter. I have not verified whether the default configuration uses it for rollback protection. The security module firmware version asset is commented out in the default configuration.
- The NPU runs inference on one frame in about 37 ms ([EN683 NPU real-time detection](../../guides/en683-npu-issue/index.md)).

{{< svg src="boot-chain-en.svg" caption="EN683 boot chain and roots of trust (conceptual diagram)" >}}

In short, the EN683 has the foundation for protecting the boot chain with signature verification. I have not yet seen a mechanism that lets an outside party check the state of the device after boot has finished.

## My employer's tech stack: what the public material confirms

### Camera

- Each chip generation has a hardware security domain. Earlier generations use a security module inside the chip and a secure OS, and the latest generation uses a separate Secure Element certified to FIPS 140-3 Level 3.
- At the factory, an HSM generates keys and certificates for each device and injects them. The company operates the root certificate authority itself.
- Firmware is signed, and the camera verifies the signature at boot and at update time.
- The debug port (JTAG) is locked, and video stored on the SD card is encrypted with AES.
- Only TLS 1.2 and 1.3 are allowed for external communication.
- Starting with recent firmware, the SBOM is published in CycloneDX format.
- It is certified to ETSI EN 303 645 (consumer IoT security) and IEC 62443-4-1 (secure development process).
- There is an app platform for installing and running third-party apps on the camera.

### Cloud

- It runs on AWS.
- The camera opens only one outbound port, 443. Over it the camera uses MQTT over TLS (control messages), WebRTC (DTLS/SRTP, live video) and RTSP wrapped in TLS.
- Connections to cameras behind a firewall go through a TURN relay server, and the web UI is served through a CDN.
- The cloud service is certified to SOC 2 Type 2, ISO 27001 and ISO 27017.

{{< svg src="camera-cloud-en.svg" caption="My employer's camera and cloud architecture (conceptual diagram redrawn from public material)" wide=true >}}

### What I could not confirm from public material

- I could not confirm whether the camera does mutual authentication (mTLS) with its factory certificate when it connects to the cloud.
- I could not confirm whether there is a procedure for the camera to prove its own state to the cloud after boot (remote attestation).
- I could not confirm whether apps on the app platform run inside a container or a sandbox.

## The gaps left after secure boot

Secure boot makes sure that only correctly signed firmware runs. While reading the public material, I wrote down five things that look hard to stop with signatures alone.

1. The cloud cannot tell when a camera has been rolled back to an old, vulnerable version with a valid signature, or when a camera has been tampered with at runtime after boot.
2. The camera exposes hundreds of HTTP-based configuration APIs. Signatures do not stop bugs in the code that handles these APIs.
3. Even a signed app can have vulnerabilities or use more privileges than it needs.
4. The cloud entry point, where a huge number of cameras connect at once, has to filter out forged devices and abnormal traffic.
5. Camera firmware keeps an old kernel and old open source components for a long time. Security patches have to be ported in for the whole support period.

The five topics below follow this order.

{{< svg src="five-gaps-en.svg" caption="Where the five topics sit (conceptual diagram)" wide=true >}}

| Topic | Gap | Reference paper | Can start on the EN683 |
|---|---|---|---|
| A. Remote attestation | 1 | TDSnap | Yes |
| B. API fuzzing | 2 | FuzzDocs | Yes |
| C. App runtime isolation | 3 | BEACON | Kernel config needs checking |
| D. Cloud entry validation | 4 | HardWhale | Server-side experiment |
| E. Patch backporting | 5 | AutoPatch | Yes |

## A. Camera remote attestation

```mermaid
sequenceDiagram
    participant C as Camera (EN683)
    participant V as Verification server
    C->>C: Record image hash at each boot stage
    V->>C: Attestation request (nonce)
    C->>V: Hash list + nonce, signed with device key
    V->>V: Check signature, compare to reference values, check version counter
    V-->>C: Connect to service if healthy, otherwise quarantine
```

The problem is gap 1. The cloud needs a procedure for checking the current state of a camera.

TDSnap (DAC 2026) is a system that saves and restores snapshots of Intel TDX confidential VMs. There are two parts to take from it for this post. First, it proves that a restored VM is in the same state that was originally attested by binding the proof to the measurements (MRTD, RTMR) (snapshot-bound attestation). Second, it blocks rollback attacks that swap in an old snapshot by using a monotonic counter. It is about TDX on servers, but the ingredients (measurement, signature, counter) are all present on a camera too.

A first experiment that can be tried on the EN683 looks like this.

- SPL and U-Boot already compute a hash when they verify the next stage. Instead of discarding these hashes, collect them into a list and pass it all the way to the kernel.
- Sign the hash list and a nonce from the server with the device key and send it over MQTT over TLS. The verification server compares it to reference values.
- Putting the EIP-130 monotonic counter into the attestation report lets the server catch rollback as well. However, once the counter is written to OTP it cannot be undone, so at first I would imitate it with a software counter on a QEMU RISC-V virtual board.

The reference standards are the IETF RATS architecture (RFC 9334) and TCG DICE. I expect the hardest part to be making the measurement and the signature trustworthy on a low-cost camera chip without a TEE.

## B. Camera API fuzzing

The problem is gap 2. Camera APIs are strict about format, so arbitrary values are rejected at the parsing stage and never reach the handler code inside.

FuzzDocs: An Automated Security Evaluation Framework for IoT (IEEE Access 2022) extracts request formats from public API documentation and generates inputs whose format is valid and only the values are broken. It decides whether the device has died from the response (timeout, TCP RST, HTTP 500). It found 35 crashes across 5 home IoT devices. It is a 2022 paper, so it did not use an LLM to interpret the documentation.

A first experiment that can be tried on the EN683 looks like this.

- ONVIF has a machine-readable specification called WSDL. Use it to build the ground-truth format, and compare that with the format an LLM extracts from the human-oriented API documentation.
- On a development board, the UART log and kernel messages are visible. Adding these logs as feedback to the FuzzDocs approach, which looks only at responses, turns it into grey-box fuzzing. Measure how much more it finds.
- APIs with an ordering, such as RTSP sessions, event subscription and firmware upload, have to be tested while tracking state.

It could also help automate the pre-release security testing process (IEC 62443-4-1).

## C. Camera app runtime isolation

The problem is gap 3. Signature verification only looks at install time.

BEACON: Automatic Container Policy Generation using Environment-aware Dynamic Analysis (Computers & Security) actually runs the container, records system call and capability usage with eBPF, and automatically generates seccomp and Linux capability policies from that record. The key point is that it accounts for the fact that the required system calls change with the Docker run options and the workload. eBPF does the collection, and seccomp and capabilities do the actual blocking.

On the EN683, the first step has to be checking the kernel configuration.

- I have not yet verified whether `CONFIG_BPF_SYSCALL`, `CONFIG_KPROBES` and `CONFIG_SECCOMP_FILTER` are enabled in the EN683 kernel. If they are off, the BEACON design cannot be used as is.
- If they are on, record the system calls of one app (RTSP connection, event firing, configuration API call), build a seccomp allowlist, and measure how much video processing performance drops.

A camera chip has far less CPU and memory than a server. I expect this constraint to be the biggest difference when moving a server paper to a camera.

## D. Cloud entry validation

The problem is gap 4. This topic is a server-side experiment more than an EN683 one.

HardWhale: A Hardware-isolated Network Security Enforcement System for Cloud Environments (ICDCS 2024) enforces security policy on a SmartNIC (BlueField-2) instead of in the host OS. The policy survives even if the host OS is compromised, and it filters out forged source information (SID, IP). It did better than the software approach (Cilium) on latency, throughput and CPU usage alike.

The question is whether verifying the attestation reports from A, or filtering out forged devices, can be pushed down to a SmartNIC at the entry point where tens of thousands of cameras connect over MQTT over TLS. It only makes sense once A is working.

## E. Backporting firmware security patches

The problem is gap 5.

AutoPatch: Multi-Agent Framework for Patching Real-World CVEs Generated by Outdated LLMs (arXiv 2505.04195) finds and fixes cases where LLM-generated code contains CVE patterns that were disclosed after the LLM's training cutoff. It picks the most similar CVE from a RAG database using semantic similarity and CodeQL data flow graphs, then gives that CVE as an example and iterates verification and patching. 57 of the 75 CVEs are in the Linux kernel.

The target of this paper is code generated by an LLM in an IDE. Backporting firmware security patches is outside the scope the paper covers, and here I have only written down the possibility.

A first experiment that can be tried on the EN683 looks like this.

- Pick one public CVE that applies to the EN683 kernel version, and first have a person port the upstream kernel fix commit into the EN683 kernel tree.
- Give the same job to an AutoPatch-style setup, and record where it gets stuck: cross-compilation, old kernel APIs, hardware-dependent code.
- See whether feeding in the SBOM (CycloneDX) can automate the step of finding the affected components.

## The order I plan to try them in

I plan to start with A and B. Both can start with only an EN683 development board and QEMU, and both touch directly on the places that look open in my employer's public material. C can only be decided once the kernel configuration check is done. D makes sense after A is working. For E, I think I can start with a small experiment I can do alone.

## Rules to keep

- Do not use the company SDK, keys or internal documents in public experiments or posts without permission. Experiments that will be published are done with QEMU, open source and equipment I bought myself.
- Do not run OTP write commands or secure boot fuse commands. They cannot be undone.
- If I find a vulnerability in a real product, report it first through the manufacturer's public disclosure process.

## References

- S.-J. Kim, S. Shin, M. You. TDSnap: Enabling Secure Function-as-a-Service with Trusted Domain Snapshots. DAC 2026. <https://doi.org/10.1145/3770743.3804055>
- M. You et al. FuzzDocs: An Automated Security Evaluation Framework for IoT. IEEE Access, 2022. <https://doi.org/10.1109/ACCESS.2022.3208146>
- H. Kang et al. BEACON: Automatic Container Policy Generation using Environment-aware Dynamic Analysis. Computers & Security. <https://arxiv.org/abs/2512.00414>
- M. You et al. HardWhale: A Hardware-isolated Network Security Enforcement System for Cloud Environments. ICDCS 2024. <https://doi.org/10.1109/ICDCS60910.2024.00053>
- M. Seo, W. Choi, S. Shin, M. You. AutoPatch: Multi-Agent Framework for Patching Real-World CVEs Generated by Outdated LLMs. arXiv 2505.04195. <https://arxiv.org/abs/2505.04195>
- IETF RFC 9334, Remote ATtestation procedureS (RATS) Architecture.
- My employer's public security white papers (one per camera chip generation), cloud support documents, and public security certification page.

## Annotated papers

These are the copies I highlighted and annotated while reading the papers. Yellow is for key claims and numbers, green for technical terms, pink for limitations and assumptions. Each number has an explanation in the right margin. Explanations that are not in the original are marked (추정), which means "my inference". The annotations are written in Korean.

Both papers are CC BY 4.0 in the original. The highlights, notes, and the summary and glossary at the front are my additions, and I did not change the original content.

{{< pdf src="tdsnap-annotated.pdf" title="TDSnap, annotated" >}}

{{< pdf src="fuzzdocs-annotated.pdf" title="FuzzDocs, annotated" >}}

I cannot redistribute the originals of the remaining three, so these contain only my notes. Open the original next to them and follow along by page number and note number. The originals are at the reference links above.

{{< pdf src="hardwhale-notes.pdf" title="HardWhale notes" >}}

{{< pdf src="beacon-notes.pdf" title="BEACON notes" >}}

{{< pdf src="autopatch-notes.pdf" title="AutoPatch notes" >}}
