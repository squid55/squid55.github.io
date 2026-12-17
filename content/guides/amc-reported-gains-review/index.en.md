---
title: "How deep learning modulation classification papers report performance"
description: "A draft that surveys the evaluation practice of 60 papers and adds an experiment with mismatched training and test conditions"
date: 2026-11-28T17:30:00+09:00
tags: ["modulation classification", "deep learning", "literature survey", "wireless"]
pdf: "amc-reported-gains-20261128.pdf"
---

The PDF below is written in Korean.

I surveyed 60 papers that classify modulation schemes with deep learning (2018 to 2025, the most cited), using the same set of items for each. I looked at what the proposed network was compared against, whether it was tested under conditions it was not trained on, and whether repeated runs were reported. This is a draft that has not been peer reviewed.

The survey results are as follows. 31 papers (52%) compared only against other neural networks. Papers that compared against expert-feature or likelihood-based baselines were 14 of the 30 from 2018 to 2021, but 5 of the 30 from 2022 to 2025. 11 papers (18%) tested under conditions not seen in training, and 2 of them included a classical baseline in that test. 2 papers reported the number of repeated training runs.

The experiment trains and tests one CNN and two cumulant-based classifiers crosswise under phase offset and frequency offset conditions. The ranking flipped in both directions. For the CNN trained without offsets, adding a phase offset drops the mean accuracy from 0.93 to 0.44, while the cumulant classifiers are unchanged. Under frequency offset it is the reverse: the cumulant classifiers drop to 0.53 to 0.55, and the CNN trained with phase offset holds 0.89.

The limitations are large. The papers were coded by a language model (Claude), and no human coded them again. The sample is the most cited papers, so it does not represent the field as a whole. The experiment assumes symbol-rate samples, perfect timing and known SNR, which differs from a real receive environment, and the per-modulation curves, the confusion matrices and the offset-magnitude curves are results from a single seed. The details and the list of 60 papers are in the PDF.
