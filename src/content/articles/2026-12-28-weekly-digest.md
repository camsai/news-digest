---
title: Material Intelligence
description: >-
  An AI-generated weekly digest of AI for materials science, dated December 28,
  2026.
date: "2026-12-28"
kind: Weekly digest
status: published
topics:
  - Materials discovery
  - Atomistic simulation
  - Autonomous laboratories
  - Data and software
sources:
  - title: >-
      DiffraCSP: Asynchronous Dual-Stream Flows for Crystal Generation and
      Diffraction Inversion
    url: "https://arxiv.org/abs/2612.41067v1"
    publishedAt: "2026-12-24"
    type: Preprint
    access: Abstract only
    evidence: >-
      De novo crystal generation asks which structures could form, yet materials
      discovery often demands knowing which structure actually formed. We
      present DiffraCSP, a continuous-flow framework that unifies de novo
      generation with diffraction-based structure determination. Its dual-stream
      Transformer reconstructs 3D crystal structures directly from full 1D
      powder X-ray diffraction (PXRD) profiles and compositional constraints,
      without prior indexing or space-group assignment. On PXRD-Bench profiles
      with known element counts and unseen structural prototypes, DiffraCSP
      recovers 51.46% of structures within 20 candidates, compared with 11.12%
      for a composition-only model and 35.89% for the strongest PXRD baseline.
      Without PXRD, the same model generates 1,000 crystals de novo on MP-20 in
      6.4 seconds, with 42.68% satisfying all three criteria of stability,
      uniqueness, and novelty. DiffraCSP thus bridges predictive and
      experimental materials discovery by proposing novel structures before
      synthesis and revealing unknown structures after synthesis.
  - title: >-
      Phase Diagram Construction Using Universal Machine Learning Interatomic
      Potentials
    url: "https://arxiv.org/abs/2612.38088v1"
    publishedAt: "2026-12-23"
    type: Preprint
    access: Abstract only
    evidence: >-
      Constructing atomistic phase diagrams traditionally requires running
      extensive density functional theory (DFT) calculations to train custom
      interatomic potentials for a given material of interest, which is a
      time-consuming and computationally intensive bottleneck. Universal machine
      learning interatomic potentials (uMLIPs) enable phase diagram construction
      across a broad range of materials without the need to acquire DFT data.
      Here, we evaluate four uMLIPs by computing the Al--Ge and Al--Si binary
      phase diagrams alongside the Al--Ge--Si ternary eutectic valley using
      thermodynamic integration. All four potentials reproduce the overall
      features of both phase diagrams. PBE-trained potentials underestimate the
      melting points of Al, Ge and Si and the binary eutectic temperatures.
      Direct DFT calculations on configurations from the simulations show that
      most of the Ge and Si error comes from PBE itself, with a smaller but
      non-negligible contribution from the potentials. Switching the training
      functional to r$^{2}$SCAN substantially reduces the errors for Ge and Si
      and brings the binary eutectic temperatures close to experiment, partly
      through cancellation of errors. Furthermore, uMLIPs qualitatively capture
      the trend describing the effect of increasing the Si concentration on the
      ternary eutectic valley. Because of the combined errors of the reference
      functional, the training-set coverage and the fit quality of the
      potential, the accuracy of a uMLIP-computed phase diagram cannot be
      inferred from static benchmarks such as energy and force errors. Phase
      diagrams therefore provide a demanding, engineering-relevant thermodynamic
      benchmark that is useful for the development of uMLIPs.
  - title: >-
      Discovering Hidden Nanoscale Features with Agent-Reviewed Active Learning
      Across Heterogeneous Parameter Spaces in Autonomous Microscopy
    url: "https://arxiv.org/abs/2612.38313v1"
    publishedAt: "2026-12-23"
    type: Preprint
    access: Abstract only
    evidence: >-
      Active learning in autonomous experiments usually relies on a fixed
      parameter space and model, limiting discovery when important factors lie
      outside that space. In particular, it is often difficult to incorporate
      different parameters into a single space or to fuse heterogeneous
      parameter spaces. To address this limitation, we develop a multimodal
      learning framework that incorporates multiple heterogeneous parameter
      spaces into one active-learning loop, in which an LLM reviewer, with
      optional human input, identifies which parameter space is most informative
      and changes the model in use accordingly. In an autonomous conductive
      atomic force microscopy experiment, we integrate structure-based deep
      kernel learning with coordinate-based Gaussian process regression in the
      presence of a controlled hidden feature that alters the spectroscopic
      response without appearing in the structural image. The two models have
      complementary strengths: structure-based learning captures variations that
      correlate with surface structure, whereas coordinate-based learning is
      better at identifying the spatially localized hidden feature, which is
      unrelated to surface structure. Our results indicate that LLM-reviewed
      active learning combines these strengths in real time, sampling the hidden
      feature as well as the structure-relevant regions. The LLM reviewer
      switches between models as evidence accumulates, shifting toward the model
      that can discover more, and it records a hypothesis with every decision,
      so its reasoning can be inspected after the experiment, which is important
      for mechanistic understanding in self-driving laboratories. By hosting
      multiple models over different parameter spaces, with an LLM reviewer and
      human experts steering the strategy, this framework offers a general route
      to autonomous experiments that are not limited by the parameter space and
      model chosen at the outset.
  - title: Toward autonomous curation of large-scale thermoelectric plot data
    url: "https://arxiv.org/abs/2612.39387v1"
    publishedAt: "2026-12-23"
    type: Preprint
    access: Abstract only
    evidence: >-
      Reliable machine learning and data-driven discovery of thermoelectric
      materials need large amounts of experimental data. In thermoelectrics,
      much of this data is locked in plots in papers, and digitizing them by
      hand is prone to error and cannot keep pace with the growing literature.
      Here we show for the first time, using 50 literature-style figures redrawn
      from real experimental data, that language models can extract
      thermoelectric plot data with high accuracy. Closed models are more
      accurate than open models when queried directly, but the gap largely
      disappears when the models are equipped with basic coding capabilities to
      read and measure the images. The best closed and open models accurately
      extract more than 98% of the symbols with few made-up values, and their
      performance carries over to six original, unpublished figures. To keep
      autonomous extraction checkable, we also propose the PixTrace provenance
      protocol, in which the agent records where in the image each value was
      read, together with the locations of supporting evidence. On the test
      figures, keeping this additional provenance record does not negatively
      impact the agent's extraction accuracy. Together, these results show that
      accurate, checkable and affordable plot extraction at large scale is
      possible today. Linked to the corresponding sample information in the text
      of each paper, the extracted plot data provides a key missing piece of a
      comprehensive experimental thermoelectric database that can accelerate the
      design of thermoelectric materials.
  - title: >-
      Spectra-Expert: A Literature-Derived Structured FTIR Knowledge Base for
      Materials Science Built with Large Language Models
    url: "https://arxiv.org/abs/2612.41290v1"
    publishedAt: "2026-12-24"
    type: Preprint
    access: Abstract only
    evidence: >-
      Fourier-transform infrared (FTIR) spectroscopy is widely used for
      materials characterization, yet interpreting absorption bands often
      requires consulting dispersed scientific literature. The variability and
      ambiguity of reported spectral assignments further challenge this task.
      Here, we introduce Spectra-Expert, a large-language-model-based framework
      that transforms literature-reported FTIR knowledge into structured,
      traceable information. The document inventory comprised 7,907 open-access
      PDFs focused primarily on carbon-based nanomaterials, yielding 1,044,201
      unique paragraphs. After candidate preparation and range filtering, four
      LLM judges unanimously classified 64,280 of 81,472 properties (78.90%) as
      supported by the source text, yielding 65,595 numerical FTIR observations.
      For graphene oxide, 61.8% of sources near 1620 cm$^{-1}$ report C=C
      assignments, compared with 6.6% reporting adsorbed or absorbed water,
      while 35.3% of sources near 1220 cm$^{-1}$ report explicit epoxide
      assignments and none contain retained assignments explicitly referring to
      sulfates or organosulfates. An accompanying public web interface, together
      with the open-source code and dataset, allows researchers to compare
      experimental spectra with literature-derived assignments and retrieve
      supporting references. Rather than providing definitive peak
      identifications, Spectra-Expert provides a scalable foundation for
      evidence-based spectral interpretation and the critical assessment of
      spectroscopic knowledge in materials science.
  - title: >-
      MicroSegAPT: multiscale, multitask atom-wise segmentation of precipitates,
      chemical order, and solute clusters in atom probe tomography
    url: "https://arxiv.org/abs/2612.37851v1"
    publishedAt: "2026-12-22"
    type: Preprint
    access: Abstract only
    evidence: >-
      Identifying precipitates, chemically ordered regions and solute clusters
      in atom probe tomography typically requires manual ranging and analysis
      parameters tailored to the alloy. We present MicroSegAPT, a multiscale
      neural network that uses reconstructed ion positions and the calibrated
      mass spectrum to locate and segment these microstructural features. It
      assigns both solute and matrix-forming ions to precipitates without a
      range file or a predefined solute list. On a development benchmark of 13
      simulated specimens, the reference model gave higher $F_1$ scores than
      three conventional methods on every specimen. Mean $F_1$ was 0.876 for
      two-phase and 0.783 for three-phase simulations. The model recovered Ni
      nearly as well as Al and Ti in two-phase specimens. In three-phase
      specimens, recovery was lower for $γ^{\prime\prime}$ after simulated field
      evaporation. It also outperformed the tested methods for ordering and
      clustering on separate benchmarks. In experimental Al-, Ni- and Co-based
      alloys, the predicted regions showed the expected solute partitioning. In
      ten Ni-alloy reconstructions from nine acquisitions with precipitates,
      Dice coefficients of 0.83--0.91 measured agreement with iso-concentration
      analysis.
  - title: >-
      Discovery of Novel Second-Order Nonlinear Optical Materials via Ensemble
      Graph Neural Networks and First-Principles Calculations
    url: "https://arxiv.org/abs/2612.41232v1"
    publishedAt: "2026-12-24"
    type: Preprint
    access: Abstract only
    evidence: >-
      Functional second-order nonlinear optical (NLO) crystals require a
      delicate balance of multiple, often competing properties. While a large
      second-harmonic generation (SHG) coefficient and a wide band gap are
      fundamental requirements, practical NLO performance also depends
      critically on refractive index, birefringence and phase-matchability, as
      well as thermal stability. Achieving an optimal combination of these
      interdependent properties remains a significant challenge, further
      compounded by the computational cost of evaluating them from first
      principles. An eleven-member ensemble of Atomistic Line Graph Neural
      Network (ALIGNN) models, trained to predict the Kurtz-Perry (KP)
      coefficient, is used to screen the Alexandria database, and every
      prediction carries a confidence measure from the spread of the ensemble.
      The 67,619 stable non-centrosymmetric structures were divided into
      non-cubic and cubic subsets, and three ranks of Pareto fronts of predicted
      coefficient against band gap were built over the full and the
      high-confidence set of each. Crystal structures that overlap between the
      ensemble's training set and the fronts are reproduced to the ensemble's
      reported accuracy. Experimentally measured NLO crystals recovered by the
      fronts, including CdGeAs2, LiB3O5 and Ga4PbS7, are predicted close to
      their measured coefficients, and for materials whose SHG response had been
      computed before, such as LiHgPS4, Mg(AlTe2)2 and the nitride NaNbN2, the
      calculations add the HSE06 band gaps and birefringences that decide their
      usefulness. First-principles calculations confirm 23 front members never
      studied for SHG as promising infrared and ultraviolet NLO materials, among
      them the nitride Na2HfWN4 (HSE06 gap 3.79 eV, 0.76 x AgGaS2), Be(GaS2)2
      (3.00 eV, 1.17 x AgGaS2), the tellurides In2HgTe4 and Cd(Ga3Te5)2 (1.39
      and 1.31 eV, 11.9 and 8.6 x AgGaS2) and the oxyfluoride Na3NbOF6 (6.07 eV,
      1.2 x KDP).
  - title: >-
      Diversity-Aware Genetic Sampling with Machine Learned Interatomic
      Potential Aided Generative Low-Energy Structure Search of Chemically
      Disordered Alloy
    url: "https://arxiv.org/abs/2612.40392v1"
    publishedAt: "2026-12-24"
    type: Preprint
    access: Abstract only
    evidence: >-
      The vast configurational space of high-entropy alloys makes it difficult
      to identify energetically favorable atomic arrangements and determine how
      local chemical ordering affects alloy stability. Machine-learned
      interatomic potentials (MLIPs) reduce the cost of evaluating
      configurational energies relative to first-principles calculations, but
      efficient sampling remains essential. We combine a tabulated Gaussian
      approximation potential (tabGAP) with a diversity-aware Genetic
      Algorithm-Based Atomistic Sampling Protocol (GAASP) to explore the
      potential energy landscape of the refractory MoNbTaVW high-entropy alloy.
      Within a prescribed energy window, GAASP ranks configurations by novelty
      to promote diversity while maintaining selection pressure toward lower
      energies. Under equal computational budgets, diversity-aware GAASP reaches
      low-energy configurations faster and identifies more symmetry-inequivalent
      low-energy structures than either energy-only GAASP or random sampling. We
      also examine how the sampling strategy affects the performance of
      variational autoencoders (VAEs) trained on the resulting datasets. Direct
      relaxation with tabGAP confirms that the VAE trained on diversity-aware
      GAASP data generates more previously unseen low-energy configurations at
      the prescribed composition than VAEs trained on the other datasets. These
      configurations expand coverage of previously identified low-energy
      regions, although none falls below the minimum energy found during
      evolutionary sampling. These results show that diversity-aware sampling
      improves both the efficiency of low-energy structure searches and the
      utility of the resulting datasets for generative modeling of chemically
      disordered alloys.
submissionIds: []
---

> Entirely AI-generated and automatically published after automated validation. Not independently human fact-checked. Automated checks do not establish scientific accuracy.

This week’s selection spans crystal generation, atomistic simulation, autonomous microscopy and materials data extraction. All eight stories are preprints assessed from abstracts only; computational predictions should not be confused with experimental discoveries.

## Featured: Diffraction-guided model proposes and reconstructs crystals

DiffraCSP combines crystal generation with structure reconstruction from powder X-ray diffraction profiles and composition. On a benchmark with known element counts and unseen structural prototypes, it recovered 51.46% of structures within 20 candidates, versus 35.89% for the strongest diffraction baseline.

**Why it matters:** A shared model for proposing structures and interpreting diffraction could help connect computational discovery with the identification of synthesized materials.

**Limitations:** The reported figures are benchmark results, not proof of new experimental discoveries. The abstract does not establish performance on noisy measurements from unknown samples.

[DiffraCSP: Asynchronous Dual-Stream Flows for Crystal Generation and Diffraction Inversion](https://arxiv.org/abs/2612.41067v1) — Preprint; Abstract only.

## Phase diagrams expose limits of universal interatomic potentials

Four universal machine-learning interatomic potentials reproduced the overall features of Al–Ge and Al–Si phase diagrams in simulations. Potentials trained on PBE underestimated melting and eutectic temperatures; switching the training functional to r²SCAN substantially reduced some errors.

**Why it matters:** Phase diagrams offer a demanding thermodynamic test of potentials intended for engineering applications, beyond static energy and force benchmarks.

**Limitations:** The study covers specific aluminum-based systems. Improved agreement partly reflects error cancellation, and simulation accuracy remains dependent on the reference functional, training coverage and fit.

[Phase Diagram Construction Using Universal Machine Learning Interatomic Potentials](https://arxiv.org/abs/2612.38088v1) — Preprint; Abstract only.

## An LLM reviewer steers autonomous microscopy

In a conductive atomic force microscopy experiment, an active-learning system used an LLM reviewer to switch between structure-based and coordinate-based models. The system sampled both structure-relevant regions and a controlled hidden feature that affected spectroscopy but was absent from the structural image.

**Why it matters:** Switching between complementary representations could help autonomous experiments investigate features that a single initial model might overlook.

**Limitations:** The hidden feature was controlled, and the abstract describes one experimental setting. Broader reliability and the quality of the reviewer’s recorded hypotheses remain to be established.

[Discovering Hidden Nanoscale Features with Agent-Reviewed Active Learning Across Heterogeneous Parameter Spaces in Autonomous Microscopy](https://arxiv.org/abs/2612.38313v1) — Preprint; Abstract only.

## Thermoelectric plots become a target for traceable AI extraction

Researchers tested language-model agents on 50 literature-style figures redrawn from experimental thermoelectric data. The best open and closed models extracted more than 98% of symbols accurately, and results carried over to six original unpublished figures. A proposed provenance protocol records where values and supporting evidence were read.

**Why it matters:** Extracting checkable measurements from plots could make more experimental data available for thermoelectric materials modeling.

**Limitations:** Most test figures were redrawn rather than taken directly from published papers, and only six original figures were tested. Linking extracted values to sample information remains a further step.

[Toward autonomous curation of large-scale thermoelectric plot data](https://arxiv.org/abs/2612.39387v1) — Preprint; Abstract only.

## Literature-derived FTIR knowledge base preserves competing assignments

Spectra-Expert uses language models to structure Fourier-transform infrared spectroscopy information from open-access papers, primarily on carbon-based nanomaterials. The authors report 65,595 numerical observations after filtering and source-support classification, with a public interface, code and dataset.

**Why it matters:** A searchable collection with supporting references could help researchers compare spectral interpretations rather than relying on a single reported peak assignment.

**Limitations:** LLM judges assessed source support, not necessarily scientific correctness. The collection is focused primarily on carbon nanomaterials and does not provide definitive peak identifications.

[Spectra-Expert: A Literature-Derived Structured FTIR Knowledge Base for Materials Science Built with Large Language Models](https://arxiv.org/abs/2612.41290v1) — Preprint; Abstract only.

## Neural segmentation maps features in atom probe tomography

MicroSegAPT identifies precipitates, chemical order and solute clusters from reconstructed ion positions and calibrated mass spectra. On 13 simulated development specimens it exceeded three conventional methods in F1 score on every specimen; in experimental nickel-alloy reconstructions, Dice agreement with iso-concentration analysis ranged from 0.83 to 0.91.

**Why it matters:** Reducing dependence on manual ranging and alloy-specific analysis parameters could make microstructural characterization more consistent and scalable.

**Limitations:** Experimental Dice scores measure agreement with another analysis method, not necessarily ground truth. Recovery was lower for one precipitate phase after simulated field evaporation.

[MicroSegAPT: multiscale, multitask atom-wise segmentation of precipitates, chemical order, and solute clusters in atom probe tomography](https://arxiv.org/abs/2612.37851v1) — Preprint; Abstract only.

## Graph networks screen for nonlinear optical crystals

An ensemble of eleven graph neural networks screened stable non-centrosymmetric structures for second-order nonlinear optical response. The authors report that first-principles calculations identified 23 previously unstudied front members as promising candidates, including materials for infrared and ultraviolet applications.

**Why it matters:** Combining predictive screening with first-principles calculations can narrow a large crystal database to candidates worth further investigation across competing optical properties.

**Limitations:** The new candidates are computational predictions, not experimentally validated materials. Practical performance also depends on properties and synthesis constraints beyond the initial screening target.

[Discovery of Novel Second-Order Nonlinear Optical Materials via Ensemble Graph Neural Networks and First-Principles Calculations](https://arxiv.org/abs/2612.41232v1) — Preprint; Abstract only.

## Diversity-aware search finds more low-energy alloy configurations

For the MoNbTaVW high-entropy alloy, researchers combined a machine-learned interatomic potential with a genetic search that rewards structural novelty within an energy window. At equal computational budgets, it found low-energy configurations faster and more symmetry-inequivalent structures than energy-only search or random sampling.

**Why it matters:** More diverse low-energy training data may improve generative models of chemically disordered alloys, where the space of possible atomic arrangements is enormous.

**Limitations:** The study covers one prescribed alloy composition. Its generative model produced additional low-energy configurations, but none below the minimum found during evolutionary sampling.

[Diversity-Aware Genetic Sampling with Machine Learned Interatomic Potential Aided Generative Low-Energy Structure Search of Chemically Disordered Alloy](https://arxiv.org/abs/2612.40392v1) — Preprint; Abstract only.
