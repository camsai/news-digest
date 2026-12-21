---
title: "Material Intelligence: 21 December 2026"
description: An entirely AI-generated weekly digest of AI for materials science.
date: "2026-12-21"
kind: Weekly digest
status: published
topics:
  - Autonomous laboratories
  - Materials discovery
  - Atomistic simulation
  - Data and software
sources:
  - title: "Qusager, An Agentic Workflow for Coupled Heat and Charge Transport"
    url: "https://arxiv.org/abs/2612.29606v1"
    publishedAt: "2026-12-17"
    type: Preprint
    access: Abstract only
    evidence: >-
      AI agents are beginning to run transport experiments and interpret their
      results. Yet the conclusions drawn by language models can vary between
      runs and are difficult to reconstruct. These experiments have also
      measured mostly electrical properties, which often cannot distinguish
      mechanisms that produce similar resistivity. Distinguishing them requires
      the thermal and thermoelectric response interpreted through one physical
      model that accounts for every measured coefficient. Here we present
      Qusager, a workflow for coupled heat and charge transport in which AI
      agents coordinate first-principles calculations, literature mining,
      experimental measurements and analysis, while deterministic code fits the
      data and classifies each candidate mechanism by a fixed rule. We applied
      Qusager to CeCd$_3$P$_3$, a layered compound with conflicting reports of
      its transport. The workflow placed the crystal near the metal-insulator
      threshold and provisionally supported ionized-impurity and polar-optical
      scattering. It left a field-induced drop in the thermal conductivity
      unexplained, rather than forcing it onto a magnetic mechanism, and
      proposed an experiment to identify its origin. In a blinded benchmark of
      17 synthetic transport cases, language models working alone, taken
      together, made false claims of support in every type of case, whereas
      Qusager made them only when the underlying physics lay outside its
      candidate models. Across repeated analyses, Qusager reproduced 93% of its
      classifications, compared with 54-66% for the two standalone language
      models tested. These results show how physical constraints and predefined
      criteria can reduce false claims and improve the reproducibility of
      AI-assisted experimental inference.
  - title: >-
      2D-S$^{2}$CG: Structure- and Symmetry-Constrained Two-Dimensional Crystal
      Generation for Quantum Materials Design
    url: "https://arxiv.org/abs/2612.26931v1"
    publishedAt: "2026-12-16"
    type: Preprint
    access: Abstract only
    evidence: >-
      Structural motifs and crystalline symmetry play a central role in
      determining electronic properties of quantum materials, yet systematically
      realizing prescribed motifs with compatible symmetries in experimentally
      viable two-dimensional (2D) crystals remains challenging. In this
      connection, we discuss our Structural and Symmetry-constrained
      Two-Dimensional Crystal Generation (2D-S$^{2}$CG) framework, which is a
      diffusion-based scheme that generates 2D crystals while simultaneously
      enforcing layer-group symmetries and prescribed structural motifs. We
      apply 2D-S$^{2}$CG to the CuO$_2$ plane, Lieb lattice, and kagome lattice
      motifs, identifying over 1,000 structurally valid, unique, and stable
      candidates through a seven-stage prescreening. Following structural
      relaxation using machine-learning interatomic potentials, subsequent
      density functional theory relaxation confirms 70 structures that preserve
      or even enhance their layer-group symmetry. Band-structure calculations
      for selected candidates from each motif recover the characteristic
      expected electronic features associated with the prescribed lattices,
      while also revealing additional emergent features in some cases,
      demonstrating the feasibility of symmetry-preserving motif realization in
      2D materials. 2D-S$^{2}$CG provides a foundation for future engineering of
      motif-derived electronic structures, including heterostructures based on
      the stacking and twisting of 2D layers.
  - title: >-
      PhononAgent: Efficient and Autonomous Phonon Calculations via Fine-Tuning
      of Machine-Learned Force Fields
    url: "https://arxiv.org/abs/2612.30066v1"
    publishedAt: "2026-12-18"
    type: Preprint
    access: Abstract only
    evidence: >-
      Computational studies of phonon-related properties face two major
      challenges: the high computational cost of accounting for anharmonicity
      even in simple bulk crystals, and the expertise required to obtain
      physically relevant configurations and reference labels in structurally
      complex systems. Here, we introduce PhononAgent, a framework that combines
      few-shot fine-tuning of machine-learned force fields (MLFFs) with a large
      language model (LLM)-based agent. PhononAgent employs fine-tuned MLFFs for
      force constant evaluation while autonomously orchestrating and adapting
      phonon calculation workflows without substantial expert intervention. We
      first benchmark PhononAgent on bulk AgI for anharmonic properties,
      including lattice thermal conductivity, anharmonic phonon dispersions, and
      mode Grueneisen parameters. Few-shot fine-tuning reduces phonon-frequency
      errors to the order of $10^{-2}$ THz and thermal-conductivity errors to
      around 1%, while achieving an approximately $10^{2}$-fold speedup over
      conventional density functional theory (DFT)-based workflows. The agent
      further diagnoses increased prediction errors under compression and
      adaptively revises its sampling strategy. To assess operational autonomy
      in structurally complex systems, we further investigate a silicon
      supercell containing vacancies and reconstructions and a MoSe$_2$/WS$_2$
      heterobilayer. PhononAgent accurately reproduces the phonon spectra in
      both systems and autonomously addresses system-specific computational
      challenges, including construction of a dynamically stable Si supercell
      and resolution of unphysical interlayer separation during molecular
      dynamics (MD) sampling of MoSe$_2$/WS$_2$. These results demonstrate that
      combining few-shot MLFF fine-tuning with an LLM-based agent can alleviate
      both computational and operational barriers to phonon calculations.
  - title: >-
      Machine learning interatomic potentials for electrochemistry: Merging
      GRACE with ACKS2 charge equilibration
    url: "https://arxiv.org/abs/2612.30432v1"
    publishedAt: "2026-12-18"
    type: Preprint
    access: Abstract only
    evidence: >-
      Simulating electrified systems on the required length and time scales to
      match experimental observations is a central challenge in atomistic
      modeling. Machine learning potentials are in principle able to reach these
      time scales; however, they typically fail to include the required physics
      in the form of charge transfer, long-range interactions, and different
      electrochemical potentials. In this work, we connect the graph atomic
      cluster expansion (GRACE) machine learning interatomic potential scheme
      with atom-condensed Kohn--Sham density functional theory approximated to
      second order (ACKS2), an advanced charge equilibration scheme. We train
      the model on density functional theory (DFT) calculations with fixed
      atom-centered external potentials, which can probe the electronic response
      of both metals and insulators. We show that the model is able to
      appropriately differentiate between metallic and dielectric response.
      Finally, we apply this model to two systems, electrified copper--water
      interfaces and solvated iron ions in water. In molecular dynamics
      simulations of a water film between two copper electrodes held at a fixed
      voltage, the model reproduces the characteristic response of the water in
      contact with the electrodes, which turns its hydrogen atoms toward the
      negative electrode and chemisorbs on the positive one. Moreover, since the
      model takes oxidation states as input, it provides separate diabatic
      potential energy surfaces for $\mathrm{Fe}^{2+}$ and $\mathrm{Fe}^{3+}$,
      which allows us to calculate the reorganization energy of the
      $\mathrm{Fe}^{2+}$/$\mathrm{Fe}^{3+}$ self-exchange reaction.
  - title: >-
      A machine-learned potential for charged defects in chalcogenide
      semiconductors
    url: "https://arxiv.org/abs/2612.29862v1"
    publishedAt: "2026-12-18"
    type: Preprint
    access: Abstract only
    evidence: >-
      Charged point defects control doping and carrier recombination in
      chalcogenide solar absorbers, but density functional theory (DFT)
      calculations of their many charge states and configurations are expensive.
      Here, we present DefectNet, a charge-aware machine-learned interatomic
      potential fine-tuned from the TECE foundation model on a DFT library of
      7,184 bulk structures of II-VI, I-III-VI$_2$, and I$_2$-II-IV-VI$_4$
      chalcogenide semiconductors, and a total of 15,853 defect charge states.
      One set of weights takes the total charge through a charge embedding and a
      charge-equilibration head, and the level of theory through six output
      heads. Starting from rattled structures, DefectNet relaxations reproduce
      the defect formation energies and charge transition levels of the PBEsol
      generalized gradient approximation (GGA) with root-mean-square errors of
      0.34 eV and 0.22 eV and vacancy migration energy barriers with an error of
      0.08 eV. The same model yields configuration-coordinate diagrams and
      charge-resolved phonons of a Bi defect complex in CdSe$_{0.06}$Te$_{0.94}$
      and screens 76 defect types involving 101,580 relaxations across
      CdSe$_x$Te$_{1-x}$ and Cd$_{1-y}$Zn$_y$Te alloys. DefectNet could be used
      to reduce the number of DFT calculations by screening all candidate
      defects first, followed by targeted DFT and targeted experiments on the
      dopants, alloy compositions, and annealing conditions that it selects.
  - title: >-
      Resolving Grain-Boundary Migration Kinetics in Nanocrystalline Metals
      through Machine Learning
    url: "https://arxiv.org/abs/2612.26868v1"
    publishedAt: "2026-12-16"
    type: Preprint
    access: Abstract only
    evidence: >-
      Grain-boundary (GB) migration during deformation is typically inferred
      from changes in average grain size, which obscure the kinetics of
      individual GBs. Here, we introduce a machine-learning-assisted framework
      integrating GB segmentation, temporal tracking, and image registration to
      quantify GB migration directly from in situ transmission electron
      microscopy (TEM) videos. Analysis of over 5,500 GB tracks in
      nanocrystalline Ni and Al films reveals that, during loading transients,
      GB migration velocities in Ni decrease with decreasing strain rate and
      increase upon reloading, whereas those in Al remain comparatively
      constant. GBs in the coarser-grained Al film exhibit higher migration
      velocities, despite the generally expected reduction in GB-mediated
      plasticity with increasing grain size. Although migration velocity
      correlates weakly with local GB curvature and segment length within
      individual specimens, analysis of triple-junction motion suggests that the
      enhanced migration activity at larger grain sizes could result from
      reduced geometrical constraints imposed by the surrounding GB network. By
      extending conventional GB migration analysis from selected boundaries to
      large populations of individual GBs, the present methodology provides an
      experimental basis for identifying the factors governing GB migration
      kinetics and developing physically based models of deformation-induced
      microstructural evolution.
  - title: >-
      ReFract: Projection-aware diffusion model with Radon-domain attention for
      noise-robust electron backscatter diffraction pattern restoration and
      crystallographic indexing
    url: "https://arxiv.org/abs/2612.30273v1"
    publishedAt: "2026-12-18"
    type: Preprint
    access: Abstract only
    evidence: >-
      Electron backscatter diffraction (EBSD) is a widely used technique for
      measuring the crystal orientation and microstructure of crystalline
      materials, recording a diffraction image, the Kikuchi pattern, at every
      scan point. Under insufficient beam current, short exposure time, or
      elevated camera gain, noise obscures the Kikuchi bands and degrades
      indexing, the step that assigns an orientation from band geometry.
      Restoration must therefore preserve band geometry, not pixel fidelity
      alone, because indexers read that geometry in the Hough or Radon domain,
      where each line-like band becomes a single localized peak. This study
      proposes Radon-enhanced feature refinement with attention in cross-domain
      transform (ReFract), a conditional diffusion framework that couples
      image-space denoising with Radon-domain structural priors through an
      attention module. Pure nickel and Ti-6Al-4V alloy EBSD datasets were
      evaluated under both in-distribution and out-of-distribution acquisition
      conditions against convolutional, transformer, and diffusion baselines.
      ReFract achieves competitive peak signal-to-noise ratio (PSNR) and
      structural similarity (SSIM), and the most favorable downstream indexing
      metrics for both materials. On the out-of-distribution Ti-6Al-4V scan, it
      raises the indexing success rate from 73.4% for the defective input to
      96.1% and reduces the mean misorientation from 33.6 to 1.10 degrees. The
      best baseline reaches 94.9% and 1.76 degrees. Qualitatively, it yields
      cleaner Kikuchi bands and better-preserved band intersections, and the
      resulting inverse pole figure orientation maps are more spatially
      coherent. These results indicate that projection-guided diffusion improves
      EBSD restoration when downstream crystallographic fidelity matters as much
      as visual quality.
  - title: >-
      2DTo3D: An Automated Machine-Learning Workflow for Exploring
      Compression-Induced Transformations of Layered Materials
    url: "https://arxiv.org/abs/2612.26576v1"
    publishedAt: "2026-12-16"
    type: Preprint
    access: Abstract only
    evidence: >-
      The exploration of structural transformations from layered 2D materials
      into 3D networks offers opportunities for discovering new materials and
      identifying potential synthesis pathways. However, investigating these
      transformations often requires extensive manual structure preparation and
      computationally demanding atomistic simulations. Here, we present 2DTo3D,
      an open-source Python package that automates this process using universal
      machine-learning interatomic potentials, enabling structural exploration
      at a lower computational cost than conventional first-principles
      approaches. The package integrates structure manipulation, atomistic
      simulations, and crystallographic analysis, including automated comparison
      with structures in the Materials Project database. Validation across
      diverse 2D precursors demonstrated the recovery of known 3D covalent and
      layered phases, as well as the generation of unmatched candidates,
      including systems resembling previously proposed carbon allotropes. The
      results also highlight the influence of stacking arrangements and in-plane
      strain on the resulting candidates, showing that the workflow does not
      impose the formation of 3D covalent networks and accommodates different
      structural outcomes, including the preservation of layered phases.
      Overall, 2DTo3D provides a flexible and computationally efficient tool for
      exploring compression-induced transformations, identifying potential 2D
      precursors, and generating candidate 3D lattices for further
      investigation.
submissionIds: []
---

> Entirely AI-generated and automatically published after automated validation. Not independently human fact-checked. Automated checks do not establish scientific accuracy.

This week’s selection spans crystal generation, atomistic modeling, experimental image analysis and AI-assisted research workflows. All cited studies are preprints, and the supplied evidence consists of abstracts rather than full papers.

## Featured: A physics-constrained agent workflow tackles transport measurements

Qusager coordinates calculations, literature mining, experiments and analysis, while deterministic code fits transport data and classifies mechanisms against fixed criteria. Applied to CeCd3P3, it provisionally supported two scattering mechanisms but left a field-induced thermal-conductivity drop unexplained.

**Why it matters:** The workflow illustrates how physical models and explicit decision rules might make AI-assisted experimental inference more reproducible. Across repeated analyses, it reproduced 93% of classifications, versus 54–66% for two standalone language models.

**Limitations:** The abstract describes a blinded benchmark of 17 synthetic cases and one material application, not general proof of autonomous experimental discovery. The workflow could still make false support claims when the underlying physics fell outside its candidate models; the unexplained conductivity change needs further investigation.

[Qusager, An Agentic Workflow for Coupled Heat and Charge Transport](https://arxiv.org/abs/2612.29606v1) — Preprint; Abstract only.

## Symmetry-constrained generation proposes 2D crystals

A diffusion framework called 2D-S2CG generates two-dimensional crystal candidates with prescribed structural motifs and layer-group symmetries. After screening and machine-learning-potential relaxation, density functional theory relaxation confirmed 70 structures that preserved or enhanced their symmetry.

**Why it matters:** Constraining generation around motifs such as kagome and Lieb lattices could focus computational searches for materials with targeted electronic features.

**Limitations:** These are computational candidates, not synthesized materials. The reported electronic features were calculated for selected candidates, and experimental viability remains unverified in the supplied abstract.

[2D-S$^\{2\}$CG: Structure- and Symmetry-Constrained Two-Dimensional Crystal Generation for Quantum Materials Design](https://arxiv.org/abs/2612.26931v1) — Preprint; Abstract only.

## PhononAgent adapts machine-learned force fields for phonon calculations

PhononAgent combines few-shot force-field fine-tuning with a language-model agent that orchestrates phonon workflows. In bulk silver iodide, the authors report thermal-conductivity errors around 1% and roughly 100-fold speedup relative to conventional density-functional-theory workflows.

**Why it matters:** Reducing both calculation cost and workflow-management effort could make vibrational and thermal-property simulations more accessible, including for structurally complex systems.

**Limitations:** The headline accuracy and speed figures are specific to the reported silver iodide benchmark. The abstract also describes silicon and heterobilayer examples, but does not establish reliability across all materials or conditions.

[PhononAgent: Efficient and Autonomous Phonon Calculations via Fine-Tuning of Machine-Learned Force Fields](https://arxiv.org/abs/2612.30066v1) — Preprint; Abstract only.

## Charge-aware potential models electrified interfaces

Researchers combined the GRACE machine-learning interatomic potential with ACKS2 charge equilibration, training on density-functional-theory calculations that probe electronic response. In simulated copper–water interfaces, the model reproduced characteristic water orientations at charged electrodes.

**Why it matters:** Including charge response and long-range effects could extend machine-learned atomistic simulations to electrochemical interfaces that are difficult for conventional short-range potentials to represent.

**Limitations:** The reported interface behavior is a simulation result, not a new experimental measurement. The model also takes iron oxidation states as input; its performance across other electrochemical systems remains to be established.

[Machine learning interatomic potentials for electrochemistry: Merging GRACE with ACKS2 charge equilibration](https://arxiv.org/abs/2612.30432v1) — Preprint; Abstract only.

## DefectNet screens charged defects in solar-absorber materials

DefectNet is a charge-aware potential fine-tuned on a density-functional-theory library of chalcogenide structures and defect charge states. The authors report formation-energy and charge-transition-level errors of 0.34 and 0.22 eV, respectively, against PBEsol references, and use the model to screen 76 defect types.

**Why it matters:** Faster screening could help prioritize costly first-principles calculations and experiments on defects that affect doping and recombination in solar absorbers.

**Limitations:** The reported accuracy is relative to a particular density-functional approximation, not direct experimental defect energies. Screening predictions require targeted higher-level calculations and experimental validation.

[A machine-learned potential for charged defects in chalcogenide semiconductors](https://arxiv.org/abs/2612.29862v1) — Preprint; Abstract only.

## Machine learning tracks thousands of migrating grain boundaries

A machine-learning-assisted imaging workflow segments and tracks grain boundaries in in situ electron-microscopy videos. Analysis of more than 5,500 tracks in nanocrystalline nickel and aluminum films found different responses to loading transients and higher migration velocities in the coarser-grained aluminum film.

**Why it matters:** Tracking boundary populations rather than relying only on average grain size can provide experimental data for models of deformation-driven microstructural evolution.

**Limitations:** The suggested role of reduced geometric constraints is an interpretation supported by triple-junction analysis, not a confirmed universal mechanism. The reported observations concern the studied nickel and aluminum films.

[Resolving Grain-Boundary Migration Kinetics in Nanocrystalline Metals through Machine Learning](https://arxiv.org/abs/2612.26868v1) — Preprint; Abstract only.

## Diffusion restoration improves diffraction indexing in a reported test

ReFract uses a conditional diffusion model with Radon-domain structural priors to restore noisy electron backscatter diffraction patterns. On an out-of-distribution titanium-alloy scan, the reported indexing success rate rose from 73.4% on the defective input to 96.1%; the best tested baseline reached 94.9%.

**Why it matters:** Improving downstream crystal-orientation indexing, rather than image appearance alone, could help recover useful microstructural information from noisy measurements.

**Limitations:** The results cover nickel and Ti-6Al-4V datasets under the acquisition conditions described in the abstract. Generalization to other materials and noise sources is not established.

[ReFract: Projection-aware diffusion model with Radon-domain attention for noise-robust electron backscatter diffraction pattern restoration and crystallographic indexing](https://arxiv.org/abs/2612.30273v1) — Preprint; Abstract only.

## 2DTo3D automates exploration of compressed layered materials

The open-source 2DTo3D Python package combines structure preparation, simulations using universal machine-learning interatomic potentials, and crystallographic analysis. The authors report recovering known phases and generating unmatched candidates from layered precursors.

**Why it matters:** Automating this workflow could make it easier to explore how stacking, strain and compression affect possible transformations from layered structures to three-dimensional networks.

**Limitations:** Generated candidates and proposed transformation paths are computational results, not evidence that the materials can be synthesized. Their reliability depends on the interatomic potentials and requires further validation.

[2DTo3D: An Automated Machine-Learning Workflow for Exploring Compression-Induced Transformations of Layered Materials](https://arxiv.org/abs/2612.26576v1) — Preprint; Abstract only.
