---
title: Material Intelligence — 14 December 2026
description: >-
  A weekly digest of AI developments for materials science, based only on the
  supplied records.
date: "2026-12-14"
kind: Weekly digest
status: published
topics:
  - Atomistic simulation
sources:
  - title: v3.2.1
    url: "https://github.com/deepmodeling/deepmd-kit/releases/tag/v3.2.1"
    publishedAt: "2026-12-09"
    type: Software release
    access: Abstract only
    evidence: "## Highlights\r\n\r\n### DPA4.5, DPA4C, and Long-Range / Short-Range Physics\r\n\r\n- **DPA4.5 models & JAX support**: Introduces **DPA4.5** presets for `pt_expt` and **JAX** with per-block cutoffs and mixing depth, measured neighborhood density normalization, inversion-equivariant readouts, experimental merge-aware MoE training, compact canonical graph deployment, and JAX training/graph inference including forces, virials, and native-spin magnetic forces ([#6163](https://github.com/deepmodeling/deepmd-kit/pull/6163), [#6173](https://github.com/deepmodeling/deepmd-kit/pull/6173)).\r\n- **DPA4 / DPA4C architecture & performance**: Adds named model presets ([#6009](https://github.com/deepmodeling/deepmd-kit/pull/6009)), fixed radial presets ([#6016](https://github.com/deepmodeling/deepmd-kit/pull/6016)), multi-block attention and compressed deployment for DPA4C ([#6127](https://github.com/deepmodeling/deepmd-kit/pull/6127)), latent-charge long-range modeling (LES/SOG) for DPA4C ([#6116](https://github.com/deepmodeling/deepmd-kit/pull/6116)), and analytical short-range ZBL/NLH bridging with contact-based clamping ([#6045](https://github.com/deepmodeling/deepmd-kit/pull/6045), [#6147](https://github.com/deepmodeling/deepmd-kit/pull/6147)).\r\n- **Faster inference and training**: Delivers substantial DPA4/DPA4C CUDA and LAMMPS inference optimizations ([#6001](https://github.com/deepmodeling/deepmd-kit/pull/6001), [#6110](https://github.com/deepmodeling/deepmd-kit/pull/6110), [#6111](https://github.com/deepmodeling/deepmd-kit/pull/6111), [#6160](https://github.com/deepmodeling/deepmd-kit/pull/6160)), SO(2) workspace reuse ([#6058](https://github.com/deepmodeling/deepmd-kit/pull/6058)), batched foreach EMA updates ([#6129](https://github.com/deepmodeling/deepmd-kit/pull/6129)), and shorter PyTorch CUDA operator compile times ([#6044](https://github.com/deepmodeling/deepmd-kit/pull/6044)).\r\n\r\n### New Modeling, Statistics, and Data Capabilities\r\n\r\n- **New targets & backbones**: Adds PyT"
submissionIds: []
---

> Entirely AI-generated and automatically published after automated validation. Not independently human fact-checked. Automated checks do not establish scientific accuracy.

This edition highlights a deePMD-kit release expanding machine-learning interatomic-potential models and deployment options. The supplied record contains a release excerpt, not independent evidence of scientific performance.

## deePMD-kit 3.2.1 adds DPA4.5 and broadens potential-model capabilities

The deePMD-kit 3.2.1 release introduces DPA4.5 presets and JAX support, including training and graph inference for forces and virials, as well as native-spin magnetic forces. The release also lists DPA4C improvements, long- and short-range physics features, and inference optimizations.

**Why it matters:** These additions could make machine-learning interatomic potentials more adaptable across model setups and simulation workflows, while JAX support and inference optimizations may offer additional implementation choices for researchers.

**Limitations:** This is a software release, not evidence that the models improve predictive accuracy or generalize to particular materials. The supplied excerpt does not provide benchmark results or enough detail to assess the scope and maturity of every listed feature.

[v3.2.1](https://github.com/deepmodeling/deepmd-kit/releases/tag/v3.2.1) — Software release; Abstract only.
