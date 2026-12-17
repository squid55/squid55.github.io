---
title: "EN683 NPU real-time detection: problems and how to fix them"
description: "Why detection stayed at 1.5 fps with the live input path blocked, and the procedure to fix it"
date: 2026-10-20T23:00:00+09:00
tags: ["EN683", "NPU", "ip camera"]
pdf: "en683-npu-issue-20261020.pdf"
---

The PDF below is written in Korean.

The EN683 NPU runs inference on one frame in about 37 ms, but the proper paths for feeding it camera video (UYV, VCAP) were all blocked, so it stayed at 1.5 fps on a snapshot workaround. This document lays out the hypothesis for the cause (the buffer for the NPU is turned off in the ISP settings) and the procedure to check it.
