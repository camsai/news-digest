---
title: Material Intelligence
description: >-
  A weekly digest of AI-enabled materials discovery, simulation and laboratory
  automation.
date: "2026-11-30"
kind: Weekly digest
status: published
topics:
  - Materials discovery
  - Atomistic simulation
  - Autonomous laboratories
sources:
  - title: >-
      Agentic Deep Elastic Strain Engineering of Semiconductor Electronic
      Properties
    url: "https://arxiv.org/abs/2611.35316v1"
    publishedAt: "2026-11-25"
    type: Preprint
    access: Abstract only
    evidence: >-
      Deep elastic strain engineering (ESE) seeks the strain tensor that reaches
      a target electronic property at the least elastic energy. Machine-learning
      surrogates made this six-dimensional search tractable, but each campaign
      still needs an expert to pose the constrained problem and check the
      answer. We delegate that step to large-language-model (LLM) agents. A
      designer agent converts a one-sentence target into a constrained inverse
      problem and solves it through first-principles active learning on a
      valley-resolved, symmetry-equivariant surrogate. An independent verifier
      agent re-checks each candidate with valley-sampled hybrid-functional
      (HSE06) band edges and elastic stability. On pre-registered held-out tasks
      for Si and diamond, 8 of 10 agent runs and 8 of 9 runs of a scripted,
      LLM-free version of the same toolkit returned verified designs, whereas
      constrained Bayesian optimization, lacking a higher-fidelity check, never
      met the diamond 2 eV target at full HSE06. The verified states include a
      multiaxial diamond state that reaches 2 eV at about half the elastic
      energy of $\langle 110 \rangle$ uniaxial tension, and a phonon-stable
      direct-gap Si state that needs 35-40% less energy than the published
      triaxial route evaluated at the same level of theory. Because the LLM-free
      version matched the agent's success count, reliability in these runs came
      from the toolkit and the verification loop; the LLM's contribution was to
      turn a one-sentence goal into a correct constrained problem. Pairing a
      language model that formalizes the problem with deterministic search tools
      and an independent higher-fidelity verifier offers a template for
      verifiable autonomous inverse design beyond strain engineering.
  - title: "PerovAgent: Autonomous Ligand Design for Halide Perovskite Nanocrystals"
    url: "https://arxiv.org/abs/2611.33913v1"
    publishedAt: "2026-11-25"
    type: Preprint
    access: Abstract only
    evidence: >-
      Designing surface-capping ligands for high-performance halide perovskite
      nanocrystals requires navigating a vast molecular space while discovering
      design rules that govern ligand-surface interactions. Here, we introduce
      PerovAgent, an autonomous multi-agent framework that combines large
      language model (LLM)-driven scientific reasoning with computational tools
      for atomistic model construction, machine-learned interatomic potential
      evaluation, and statistical validation. Across ten independent campaigns
      on CsPbBr3 surfaces, PerovAgent adaptively explored and refined diverse
      ligand chemistries while progressively improving the binding-energy
      objective. Beyond optimization, the framework converts recurring chemical
      observations into explicit design principles that can be statistically
      evaluated. Of 35 formulated principles, 19 were prospectively supported,
      of which seven also passed the confound audit, highlighting the need to
      systematically validate plausible LLM-generated hypotheses during
      autonomous discovery. A recurrent alkynyl-phosphonate principle was
      further examined using density functional theory, which reproduced the
      predicted energetic preference. These results demonstrate an autonomous
      discovery framework that not only searches molecular space and optimizes
      the scalar objective but also transforms its search trajectory into
      systematically testable design principles. The framework can also be
      extended to more complex ligands, including zwitterionic, multidentate,
      and polymerizable ligands, to explore a wider range of ligand-surface
      interactions and uncover new design principles for halide perovskite
      nanocrystals.
  - title: >-
      Towards Experimentally Realizable Superconductors with Disorder-Aware
      Guided Diffusion
    url: "https://arxiv.org/abs/2611.36615v1"
    publishedAt: "2026-11-26"
    type: Preprint
    access: Abstract only
    evidence: >-
      To address the disconnect between computational predictions and
      experimental realization in AI-driven superconductor discovery pipelines,
      we fine-tune a diffusion foundation model on 7,183 metallic compounds with
      DFT-computed superconducting critical temperature ($T_c$) and predicted
      substitutional disorder probability, and employ classifier-free guidance
      to jointly steer generation toward ordered higher-$T_c$ superconductors.
      Relative to an unguided baseline, our joint guidance triples the fraction
      of unique generated structures predicted to be ordered and nearly triples
      their median predicted $T_c$. Structures generated from this model are
      then passed through a multi-stage screening pipeline that uses
      machine-learning models to assess disorder probability, novelty,
      thermodynamic and dynamical stability, and $T_c$. By comparing sets of
      guided, unguided and elementally substituted structures passed through the
      same pipeline, we find that joint guidance more than doubles the fraction
      of stable candidates predicted to superconduct above 5 K relative to
      unguided generation and nearly triples it relative to elemental
      substitution. Guidance, however, lowers the fraction of candidates that
      are thermodynamically stable. Substitution, in contrast, generates far
      more novel candidates and therefore yields at least as many stable,
      high-$T_c$ candidates.
  - title: >-
      Agentic Inference of Adsorbate Configurations on Catalyst Surfaces from
      Vibrational Spectra
    url: "https://arxiv.org/abs/2611.36367v1"
    publishedAt: "2026-11-26"
    type: Preprint
    access: Abstract only
    evidence: >-
      Identifying adsorbate configurations on catalyst surfaces from vibrational
      spectra is essential for understanding catalytic reaction mechanisms, yet
      remains challenging because multiple species and binding environments can
      produce overlapping spectral features. Here, we introduce
      Spectroscopy-Informed Reasoning for Electrocatalytic Networks (SIREN), a
      large language model-based agent framework that iteratively infers
      adsorbate configurations through structural proposals, vibrational
      calculations and feedback-guided refinement. SIREN employs a machine
      learning force field to calculate vibrational fingerprints of proposed
      adsorbate configurations and uses spectral discrepancies to guide
      subsequent modifications to adsorbate identities, binding sites and
      spatial arrangements. Across computational benchmarks on four catalyst
      surfaces, SIREN achieved higher spectral recovery rates than Bayesian
      optimization alone. Applications to experimental high-resolution electron
      energy loss spectra of Rh (111) and potential-dependent surface-enhanced
      Raman spectra of oxide-derived Cu further demonstrated its ability to
      generate chemically interpretable surface state hypotheses. For CO2
      electroreduction, the inferred intermediates were compared with reported
      product Faradaic efficiencies to explore possible reaction pathways. These
      results establish SIREN as a framework for translating vibrational
      spectral evidence into explicit atomistic hypotheses and supporting
      mechanistic interpretation of catalytic reactions.
  - title: >-
      Foundation interatomic potentials capture structural disorder in metallic
      glasses
    url: "https://arxiv.org/abs/2611.34156v1"
    publishedAt: "2026-11-25"
    type: Preprint
    access: Abstract only
    evidence: >-
      Foundation machine-learning interatomic potentials transfer well across
      chemical and structural space, yet their reliability for highly disordered
      metallic states is less established. Metallic glasses are a demanding
      benchmark: they have traditionally been modeled with Embedded Atom Method
      (EAM) potentials fitted to specific compositions, while ab initio
      molecular dynamics remains too expensive at the required sizes and
      timescales. Using the prototypical Cu-Zr-Al glass, we show that foundation
      potentials capture structural disorder, reproducing the structure,
      quenching dynamics, and elastic, mechanical and thermal properties of the
      amorphous state at near first-principles accuracy. We benchmark MACE
      foundation models against a classical EAM potential along molecular
      dynamics quenches, validating against density functional theory and
      experiment, first at Cu46Zr46Al8 and then across the good glass-forming
      region of the ternary. We further test two specialization routes:
      fine-tuning on glass structures generated with Lennard-Jones surrogate
      models, and on automatically generated small periodic cells (ASSYST).
      Models pre-trained on databases that include non-equilibrium liquid and
      amorphous configurations, such as OMAT, are accurate and transferable
      across composition out of the box, clearly outperforming the
      composition-specific EAM potential. Fine-tuning on target glass structures
      brings only modest gains, while specialization on small crystalline cells
      degrades the description of disorder. The readiness of foundation
      potentials for disordered metals is therefore set mainly by the diversity
      of their pre-training data rather than by system-specific fine-tuning,
      shifting the modeling effort from bespoke dataset generation to
      pre-training coverage and careful validation of the resulting dynamics.
  - title: "GeoSaddle: Geometry-Guided Saddle Networks for Periodic Ion Migration"
    url: "https://arxiv.org/abs/2611.37630v1"
    publishedAt: "2026-11-27"
    type: Preprint
    access: Abstract only
    evidence: >-
      Ion migration mechanisms govern ionic conductivity in solid electrolytes
      and battery electrodes, yet nudged elastic band (NEB) calculations require
      prescribed endpoints and an initial path, precluding the discovery of
      multi-step and concerted mechanisms with unknown intermediates. Here, we
      present GeoSaddle, which uses periodic geometric accessibility and channel
      directions to initialize local saddle searches on a potential energy
      surface (PES). Verified saddle-minimum connections supply relaxed product
      states for subsequent searches, and periodic occupancy matching assembles
      events into migration networks beyond a single endpoint pair. Using a
      foundation potential (FP), GeoSaddle required 12.7% of the model
      evaluations of an ellipsoidal PES-grid control on ten long, curved events.
      On 100 LiTraj paths, GeoSaddle recovered 92 paths with a 38.9% lower mean
      path root-mean-square deviation than bond-valence site energy guesses
      (0.120 vs. 0.196 $\mathring{\mathrm{A}}$) and 28% fewer subsequent FP NEB
      steps. GeoSaddle also reconstructed periodic vacancy, split-interstitial
      and knock-out relays in LiTi$_2$(PO$_4$)$_3$,
      Li$_{1+x}$Al$_x$Ti$_{2-x}$(PO$_4$)$_3$ (LATP) and Li$_4$P$_2$S$_6$, with
      quenched ab initio molecular dynamics states in LATP matching GeoSaddle
      network branches. In Li$_{10}$GeP$_2$S$_{12}$, three-Li and four-Li
      periodic relays preserved connectivity under full-ion density functional
      theory refinement, with peaks of 0.346 and 0.116 eV above their shared
      initial state. In pyrochlore Li$_{2-x}$La$_{(1+x)/3}$Nb$_2$O$_6$F,
      sublattice exploration resolved a six-step, three-Li relay with a 0.218 eV
      full-ion FP NEB peak and isolated the barrier reduction from local
      fluoride relaxation. Requiring only energies and forces, open-source
      GeoSaddle provides a general route from a host structure to verified,
      periodic migration networks.
  - title: >-
      Coarse-to-Fine MOF Generation with Periodic U-DiT and Verifier-Guided
      Linker Editing
    url: "https://arxiv.org/abs/2611.35743v1"
    publishedAt: "2026-11-26"
    type: Preprint
    access: Abstract only
    evidence: >-
      Controlling the pore-limiting diameter (PLD) of metal-organic frameworks
      (MOFs) requires connecting continuous pore geometry to discrete chemical
      assembly. We introduce CoFi-MOF, a coarse-to-fine framework that combines
      PLD-conditioned periodic diffusion, learned topology-aware structural
      realization, geometric verification and local linker editing. A Periodic
      U-DiT generates pore fields in a signed-distance-field latent space. A
      learned Constructor proposes building-block assignments, which are
      assembled and ranked by measured PLD. Multi-Edit-Former then proposes
      topology-preserving linker modifications, with reassembly and measurement
      determining the final structure. Under a fixed-upstream protocol with 25
      measured realizations per attempt, CoFi-MOF achieves 86.20% Hit@0.5 across
      PLD targets of 3-7 angstroms, compared with at most 76.00% for the
      evaluated neural pipelines. CoFi-MOF concentrates chemically distinct
      candidates around each requested aperture, supplying measured shortlists
      for downstream physical validation and experimental selection. We also
      expand PORMAKE's carboxylate-based linker library and introduce
      MOF-Edit-DB, a resource of 138,771 framework records with 108,145 matched
      parent-edit comparisons. Together, these contributions support
      target-directed exploration of small-aperture MOFs and learning from
      measured structural edits.
  - title: A common control and data layer for automated electron microscopy
    url: "https://arxiv.org/abs/2611.36623v1"
    publishedAt: "2026-11-26"
    type: Preprint
    access: Abstract only
    evidence: >-
      Self-driving laboratories can now synthesize materials faster than they
      can be characterized. Transmission electron microscopy is one of the most
      informative characterization techniques, but remains among the hardest to
      automate. Each vendor exposes its own scripting interface, protection of
      the instrument is rebuilt for every new script or agent, and the
      conditions of each measurement are usually reconstructed after the
      experiment. Here we present NIMBUS, an open platform that controls JEOL
      and Thermo Fisher Scientific microscopes through a single generalized API,
      using only a small server on the microscope computer. Before an experiment
      starts, NIMBUS checks that the instrument provides the capabilities it
      needs, and that instrument-specific guardrails protect the microscope
      during unattended operation. In the experiments undertaken using the
      NIMBUS platform, each acquisition is written directly to a
      community-standard NXem record. These records include an explicit list of
      what the instrument could not report. The same code runs a correlated
      imaging, X-ray spectroscopy and diffraction workflow on microscopes from
      two different vendors, and drives an unattended electron tomography
      acquisition. NIMBUS provides a common foundation for automated electron
      microscopy in which every measurement leaves an interpretable record and a
      unified basis on which agentic control can be built.
submissionIds: []
---

> Entirely AI-generated and automatically published after automated validation. Not independently human fact-checked. Automated checks do not establish scientific accuracy.

This edition highlights eight arXiv preprints on agentic design, generative screening, interatomic potentials, migration pathways, spectroscopy and automated microscopy. Reported candidate properties and performance gains are computational predictions unless noted; none of these records establishes peer-reviewed status. The microscopy platform reports instrument demonstrations, not a materials-discovery result.

## Featured: Agents turn strain-engineering goals into verified semiconductor designs

An arXiv preprint describes an LLM designer that translates a one-sentence target into a constrained elastic-strain search, paired with a separate verifier using higher-fidelity HSE06 calculations and stability checks. In held-out tasks, 8 of 10 agent runs produced verified designs; a scripted LLM-free version also succeeded in 8 of 9 runs. The authors report candidate strained states for silicon and diamond.

**Why it matters:** Separating goal formalization, deterministic search and independent verification offers a potentially more reliable route from a design brief to testable materials predictions. The matched success of the scripted version suggests the verification and search workflow, rather than LLM reasoning alone, drove reliability in these trials.

**Limitations:** This is a preprint available here as an abstract, and the reported designs are computational rather than experimentally realized. Results cover a small set of held-out tasks in silicon and diamond; they do not establish broad agent reliability.

[Agentic Deep Elastic Strain Engineering of Semiconductor Electronic Properties](https://arxiv.org/abs/2611.35316v1) — Preprint; Abstract only.

## PerovAgent searches ligand designs and tests the rules it proposes

This arXiv preprint presents a multi-agent framework that searches ligand chemistries for CsPbBr3 nanocrystal surfaces using atomistic construction and machine-learned potential evaluations. Across ten computational campaigns, it reports improved binding-energy objectives. Of 35 proposed design principles, 19 were supported prospectively and seven also passed a confound audit; density-functional calculations supported one alkynyl-phosphonate prediction.

**Why it matters:** The framework attempts to turn optimization trajectories into explicit, testable chemical hypotheses, rather than reporting only a best-scoring candidate. The confound audit underscores why automated hypothesis generation needs independent statistical checks.

**Limitations:** The evidence is from a preprint abstract and computational campaigns; the reported ligand preferences are not experimental validation of nanocrystal performance. Most proposed principles did not pass both prospective support and the confound audit.

[PerovAgent: Autonomous Ligand Design for Halide Perovskite Nanocrystals](https://arxiv.org/abs/2611.33913v1) — Preprint; Abstract only.

## Disorder-aware diffusion steers predicted superconductor candidates

An arXiv preprint fine-tunes a diffusion foundation model on 7,183 metallic compounds with computed superconducting critical temperatures and predicted substitutional disorder. Joint guidance increased the fraction of generated structures predicted to be ordered and raised median predicted Tc versus an unguided baseline. A common screening pipeline found more predicted stable candidates above 5 K, but joint guidance also reduced the fraction predicted thermodynamically stable.

**Why it matters:** Accounting for disorder during generation addresses a practical gap between idealized computational candidates and materials that might be synthesizable. The comparison with unguided generation and elemental substitution makes the stability-versus-property tradeoff visible.

**Limitations:** These are model-generated candidates screened with computational predictions, not experimentally confirmed superconductors. Guidance reduced predicted thermodynamic stability, and the preprint abstract does not establish that the generated structures can be synthesized.

[Towards Experimentally Realizable Superconductors with Disorder-Aware Guided Diffusion](https://arxiv.org/abs/2611.36615v1) — Preprint; Abstract only.

## SIREN infers catalyst-surface hypotheses from vibrational spectra

This arXiv preprint describes an agent that proposes adsorbate configurations, calculates vibrational fingerprints with a machine-learning force field and revises proposals based on spectral mismatch. It reports higher spectral recovery than Bayesian optimization on computational benchmarks across four catalyst surfaces, and applies the method to experimental spectra from Rh(111) and oxide-derived Cu to generate surface-state hypotheses.

**Why it matters:** Connecting spectra to explicit atomistic proposals could help researchers interpret overlapping signals and prioritize mechanistic experiments. Iterative comparison with calculated fingerprints makes the hypotheses traceable to spectral evidence.

**Limitations:** The work is a preprint, and the applications to experimental spectra generate hypotheses rather than directly verifying adsorbate structures or reaction pathways. The abstract does not provide enough detail to assess performance across broader catalysts or spectra.

[Agentic Inference of Adsorbate Configurations on Catalyst Surfaces from Vibrational Spectra](https://arxiv.org/abs/2611.36367v1) — Preprint; Abstract only.

## Foundation potentials show promise for disordered metallic glasses

An arXiv preprint benchmarks MACE foundation potentials on Cu-Zr-Al metallic-glass simulations against density-functional calculations and experiment. It reports that models pretrained on data including non-equilibrium liquid and amorphous structures transfer across compositions, while fine-tuning on glass structures gives modest gains and specialization on small crystalline cells can worsen disorder predictions.

**Why it matters:** If confirmed across broader glass systems, transferable potentials could reduce the need for composition-specific fitting and make larger or longer simulations more practical. The results point to pretraining-data coverage as a key factor in modeling disordered states.

**Limitations:** The claims are from a preprint abstract and a prototypical ternary system; near-first-principles accuracy is not established for metallic glasses generally. Molecular-dynamics results depend on the potential and validation conditions.

[Foundation interatomic potentials capture structural disorder in metallic glasses](https://arxiv.org/abs/2611.34156v1) — Preprint; Abstract only.

## GeoSaddle builds periodic ion-migration networks

This arXiv preprint introduces a geometry-guided method that searches for saddle points and connects verified saddle-minimum events into periodic migration networks. With a foundation potential, it reports recovering 92 of 100 LiTraj paths and reducing subsequent NEB steps, then demonstrates candidate multi-ion relays across several battery and electrolyte materials, including paths refined with density-functional calculations.

**Why it matters:** Finding connected, multi-step pathways could expose migration mechanisms that endpoint-driven NEB searches miss and help prioritize transport hypotheses for further study. The reported refinement provides a higher-fidelity check on selected predicted pathways.

**Limitations:** This is a preprint; the reported pathways and barriers are primarily computational predictions, not direct measurements of ionic transport. Performance depends on the foundation potential and the tested structures, and the abstract does not establish generality across materials.

[GeoSaddle: Geometry-Guided Saddle Networks for Periodic Ion Migration](https://arxiv.org/abs/2611.37630v1) — Preprint; Abstract only.

## CoFi-MOF generates and edits frameworks toward target pore sizes

An arXiv preprint presents a coarse-to-fine MOF-generation workflow combining periodic diffusion, structural assembly, measured pore-limiting diameters and verifier-guided linker edits. Under its stated evaluation protocol, it reports 86.20% Hit@0.5 across pore-size targets of 3–7 angstroms, along with a database of 138,771 framework records and matched parent-edit comparisons.

**Why it matters:** Linking continuous pore targets to chemically editable framework structures could make computational searches more controllable and provide measured candidate shortlists for downstream validation. The edit database may also support future learning about structure-property changes.

**Limitations:** The work is a preprint, and the reported hit rate measures geometric target matching rather than experimentally validated synthesis, stability or adsorption performance. The abstract describes a fixed evaluation protocol, so results may not transfer to other targets or workflows.

[Coarse-to-Fine MOF Generation with Periodic U-DiT and Verifier-Guided Linker Editing](https://arxiv.org/abs/2611.35743v1) — Preprint; Abstract only.

## NIMBUS standardizes automated electron microscopy control and records

An arXiv preprint introduces an open platform with a generalized API for JEOL and Thermo Fisher electron microscopes, instrument-specific guardrails and acquisition records in the NXem format. The authors report a correlated imaging, spectroscopy and diffraction workflow across two vendors and an unattended tomography acquisition; the platform is presented as groundwork for future agentic control.

**Why it matters:** Consistent control and richer records could make microscopy easier to integrate with self-driving materials workflows and improve the reproducibility of automated characterization. Explicitly recording unavailable instrument data can also clarify limits of each measurement.

**Limitations:** This is a preprint describing platform demonstrations, not evidence that AI agents independently discover materials or that microscopy automation improves discovery outcomes. Demonstrations span two vendors, and broader compatibility and unattended-operation reliability remain to be established.

[A common control and data layer for automated electron microscopy](https://arxiv.org/abs/2611.36623v1) — Preprint; Abstract only.
