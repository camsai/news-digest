---
title: "Material Intelligence: AI for Materials Science"
description: >-
  An entirely AI-generated weekly digest of research at the intersection of
  artificial intelligence and materials science.
date: "2026-12-07"
kind: Weekly digest
status: published
topics:
  - Materials discovery
  - Atomistic simulation
  - Data and software
sources:
  - title: "SiliCatrix: Closed-Loop Structure Discovery and Agent-Guided Doping Design"
    url: "https://arxiv.org/abs/2612.07165v1"
    publishedAt: "2026-12-04"
    type: Preprint
    access: Abstract only
    evidence: >-
      Generative models expand the structural space accessible to materials
      discovery, while exploration of unfamiliar configurations requires energy
      evaluation models to improve as new data become available. Here we present
      SiliCatrix, a closed-loop computational framework integrating conditional
      crystal generation, machine-learning force-field relaxation, density
      functional theory (DFT) feedback, and a scientific agent to connect phase
      discovery in calcium silicates and calcium aluminosilicates with targeted
      doping design. During iteration, first-principles feedback updates the
      generative distribution and refines the force field; after exploration,
      formation energies are collected to construct a unified final reference
      convex hull. Ten rounds of exploration in Ca-Si-O enrich low-energy
      candidates at later stages, improve the DFT screening hit rate, and extend
      sampling into oxygen-deficient compositions and local environments
      sparsely represented in the reference data. Extension to quaternary
      Ca-Al-Si-O identifies five generated structures on the joint
      first-principles convex hull, while cumulative fine-tuning reduces the
      energy and force root-mean-square errors on a fixed evaluation set by
      39.5% and 24.6%, respectively. The agent further orchestrates reusable
      atomistic computational skills to screen eight dopant species across five
      cement clinker hosts, revealing host-dependent exchange energies, site
      preferences, and local structural accommodation.
  - title: >-
      LoopMOF: Looped Diffusion for All-Atom Generation of Metal-Organic
      Frameworks
    url: "https://arxiv.org/abs/2612.06822v1"
    publishedAt: "2026-12-04"
    type: Preprint
    access: Abstract only
    evidence: >-
      Generative models could accelerate the discovery of metal-organic
      frameworks (MOFs), but generating a MOF atom by atom requires many coupled
      bonding decisions to agree, and errors compound in unit cells of hundreds
      of atoms. We introduce LoopMOF, a two-stage all-atom model in which a
      small causal transformer writes the composition and cell and a looped
      diffusion model places the atoms. Within each sampling step, a weight-tied
      network loops four times over the atoms and an explicit bond graph. Each
      loop revises the bonds proposed by the previous one before the sampler
      commits them. We use this model to build the LoopMOF database of 300,000
      distinct unconditionally generated structures of up to 500 atoms, each
      with its relaxed structure and computed properties. After relaxation,
      73.4% of these structures pass 15 MOFChecker validity checks, 50.3% also
      keep their bond graph (strict validity) and 37.0% are chemically
      plausible. Strict validity remains 47.4% in cells of more than 150 atoms.
      LoopMOF also rediscovers three QMOF structures that were held out from
      training and correspond to experimentally synthesised frameworks in the
      Cambridge Structural Database, demonstrating the model can generate real
      materials rather than merely imagined ones. The LoopMOF database offers a
      new pool of reasonable candidate materials, both for screening and for
      training the next generation of generative models.
  - title: >-
      Framework Charges Inform Deep Learning of Metal-Organic Framework
      Hydrophobicity through the Pore Electrostatic Potential
    url: "https://arxiv.org/abs/2612.07458v1"
    publishedAt: "2026-12-04"
    type: Preprint
    access: Abstract only
    evidence: >-
      Hydrophobicity determines whether metal-organic frameworks (MOFs) suit gas
      separation under humid conditions or water harvesting. It is commonly
      characterized by the Henry's constant of water ($K_\mathrm{H}$), simulated
      for each structure. Machine learning is faster, but most models omit the
      framework-water electrostatics. We report the Charge-aware Multi-modal
      neural Network (CMoNet), which receives the partial atomic charges as atom
      features of a crystal graph and as the electrostatic potential and field
      on a grid in the pores, and classifies a MOF from its predicted $\log_{10}
      K_\mathrm{H}$. On 2,674 experimental MOFs without open metal sites, in
      five-fold cross-validation with duplicate structures grouped, CMoNet
      reached an area under the receiver operating characteristic curve
      (ROC-AUC) of 0.88, compared with 0.84 for PMTransformer and CGCNN, 0.75
      for MOFormer, and 0.79 for a descriptor-based random forest. The charges
      helped through the grid: adding the electrostatic grid to the crystal
      graph raised the ROC-AUC by 0.02 to 0.03, a grid marking only the
      accessible points lowered it, and the charges in the graph added 0.01
      without the grid and nothing with it. As a prescreening filter taking
      approximately 1 s per structure, CMoNet discarded a fifth of the
      candidates while keeping 94% of the hydrophobic MOFs, and approximately
      half while keeping 90% of the hydrophilic MOFs. On MOFs first deposited
      after 2018, every model was 0.08 to 0.15 lower in ROC-AUC than on held-out
      older MOFs. Without grouping, test MOFs with duplicates in training
      reached the ROC-AUC obtained from the duplicate labels alone, so
      duplicates need to be grouped before splitting.
  - title: >-
      Fine-tuning universal machine-learning interatomic potentials for
      adsorption isotherms
    url: "https://arxiv.org/abs/2612.05566v1"
    publishedAt: "2026-12-03"
    type: Preprint
    access: Abstract only
    evidence: >-
      Metal-organic frameworks (MOFs) offer chemically tuneable pores for gas
      adsorption, and Mg-MOF-74 stands out for one of the highest
      room-temperature CO$_2$ uptakes in the literature. Grand-canonical Monte
      Carlo simulations are an established method for obtaining adsorption
      properties of MOFs and recently, machine-learning interatomic potentials
      (MLIPs) have been aiming to bring first-principles energetics to these
      simulations at a fraction of the cost. Universal MLIPs are trained on
      broad, diverse chemistry and their pretrained weights already encode
      transferable physics, but none is specialised to a given system.
      Fine-tuning pretrained models is a proven machine learning practice for
      improving accuracy in a specific domain with less data and compute when
      compared with training from scratch. In this work, we fine-tune the
      foundational models UMA-S and UMA-M on a Density Functional Theory (DFT)
      dataset for CO$_2$ in Mg-MOF-74 and evaluate their energies, forces and
      adsorption predictions. Fine-tuning substantially reduces
      interaction-energy and adsorbate-force errors for both models, improves
      agreement with experimental uptake, and brings the predicted heat of
      adsorption closer to experiment. Both models capture Mg-MOF-74's signature
      open metal sites which are the driver behind its exemplary low-pressure
      uptake. To assess the amount of reference data needed to achieve these
      improvements, we fine-tune UMA-S on nested subsets of different sizes
      spanning a range of CO$_2$ loadings. These subsets recover much of the
      improvement in adsorption predictions using fewer trajectories than the
      full dataset. The proposed methodology once again demonstrates the
      efficacy of targeted fine tuning and can be extended to more such
      host-guest pairs.
  - title: >-
      Anharmonic Lattice Free Energies of Molecular Crystals from Normalizing
      Flows and Fine-Tuned Machine Learning Interatomic Potentials
    url: "https://arxiv.org/abs/2612.05888v1"
    publishedAt: "2026-12-03"
    type: Preprint
    access: Abstract only
    evidence: >-
      Predicting thermodynamic stability of molecular crystals requires accurate
      free energy calculations where both the energetic and entropic
      contributions are estimated from first-principles-derived anharmonic
      potential energy surfaces. Traditionally, thermodynamic integration-based
      approaches are used for free energy estimation, but the need for multiple
      intermediate states to achieve sufficient configurational overlap between
      consecutive states under free energy perturbation makes these approaches
      computationally expensive, even for simulations using (fine-tuned)
      foundation machine learning interatomic potentials. In this work, we apply
      normalizing flows in combination with fine-tuned machine learning
      interatomic potentials to estimate first-principles-quality anharmonic
      free energy in a computationally efficient single-shot manner. We use
      fine-tuned MACE-MP0-b3 foundation models at the vdW-DF2 level to sample
      potential energy surfaces via classical NVT simulations, thereby including
      anharmonic energetic contributions. Samples from molecular dynamics were
      then used to train normalizing-flow models to obtain anharmonic entropic
      contributions. Anharmonic lattice free energies calculated using this
      approach are compared with the harmonic approximation, which acts as a
      baseline reference here. Across X23, anharmonic lattice free-energy
      corrections have a mean absolute magnitude of 0.85 kJ/mol, exceed 1 kJ/mol
      for approximately 40% of the systems, and are predominantly associated
      with configurational entropic contributions (approximately 1.00 kJ/mol of
      mean absolute magnitude), rather than energetic contributions
      (approximately 0.27 kJ/mol). These corrections are comparable to the
      free-energy differences separating competing molecular crystal polymorphs,
      highlighting the importance of accounting for anharmonicity when
      predicting their relative thermodynamic stability.
  - title: >-
      Charge and spin inconsistencies limit size extrapolation in
      machine-learned potentials
    url: "https://arxiv.org/abs/2612.07113v1"
    publishedAt: "2026-12-04"
    type: Preprint
    access: Abstract only
    evidence: >-
      Machine-learned interatomic potentials promise electronic-structure
      accuracy at scales inaccessible to conventional quantum mechanics. Yet
      adding distant neutral molecules can alter the predicted cost of removing
      a single electron, even when those molecules should remain neutral. Using
      the exact dissociation limit, we identify size-consistency violations
      across nine public potentials: errors reach several eV for pairs and
      hundreds of eV for 64 fragments relative to each model's own integer-state
      energies, despite approximately 0.1 eV molecular ionization-energy
      accuracy. Copying global charge labels produces linearly growing errors,
      whereas spuriously stabilizing fractional charges produces errors that
      saturate; both are quantitatively predictable from isolated molecules and
      linked to the underestimated energy-slope discontinuity at integer charge.
      Related inconsistencies distort intermolecular forces, structural
      relaxation, radical dissociation and solvated phenol ionization, while
      learned self-consistent defect models return states that never minimize
      their own grand potential. These findings define physical consistency
      tests and architectural design requirements beyond accuracy benchmarks.
  - title: >-
      Symmetry-Constrained Machine Learning for Identifying Short-Range
      Correlations from Three-Dimensional Difference Pair Distribution Functions
      (3D-$Δ$PDFs)
    url: "https://arxiv.org/abs/2612.04650v1"
    publishedAt: "2026-12-02"
    type: Preprint
    access: Abstract only
    evidence: >-
      The three-dimensional difference pair distribution function (3D-$Δ$PDF)
      provides direct real-space access to short-range correlations in
      crystalline materials and is a powerful probe of structural inhomogeneity.
      Although 3D-$Δ$PDF maps can often be interpreted intuitively and used to
      guide the development of appropriate disorder models without
      computationally expensive modeling, a detailed visual analysis is hindered
      by the difficulty of interpreting high-dimensional data, the loss of phase
      information in the measured scattering data, and the uncertainty of
      embedded local disorder orientations. To address these challenges, we have
      developed a symmetry-constrained machine learning architecture to identify
      short-range structural distortion modes from experimental 3D-$Δ$PDF maps.
      Convolutional neural networks were trained exclusively on maps generated
      using a physics-based forward model, and the label space comprised the
      complete set of isotropy subgroups of a high-symmetry parent space group.
      This has been implemented in the software package MAPsymm, which has been
      tested on the results of synchrotron x-ray diffraction from disordered
      materials. In both test cases the top-ranked prediction by all members of
      the model ensemble agreed with structural models proposed by experts
      through conventional analysis, and the lower-ranked candidates are
      group-theoretically adjacent to them.
  - title: >-
      Mapping Cellulose in the Plant Cell Wall by Self-Supervised Denoising of
      Low-Dose 4D-STEM Data
    url: "https://arxiv.org/abs/2612.07499v1"
    publishedAt: "2026-12-04"
    type: Preprint
    access: Abstract only
    evidence: >-
      Composite materials play a crucial role in everyday life, from advanced
      carbon-fiber materials to naturally grown wood. Many of them are built
      from crystalline fibers embedded in a continuous matrix, and their
      properties depend on how the fibers are organized at the nanoscale.
      Four-dimensional scanning transmission electron microscopy (4D-STEM) is
      well suited to study this organization, but many such materials are highly
      beam sensitive, and the dose they tolerate allows at best a single
      measurement, with signals close to the noise level. To address this
      problem, we adopted a self-supervised denoising network with hidden
      patches, which avoids several requirements of other methods: a second
      exposure, similar neighboring scan positions, or uncorrelated detector
      counts. We apply it to a scan series of a plant cell wall, combined with
      multislice simulations, and show that the boundary between two layers of
      differently oriented cellulose microfibrils, and the region where they
      overlap, can be resolved from single diffraction patterns. More broadly,
      the approach opens the door to studying materials that tolerate only
      extremely low doses at the level of single diffraction patterns.
submissionIds: []
---

> Entirely AI-generated and automatically published after automated validation. Not independently human fact-checked. Automated checks do not establish scientific accuracy.

This week’s preprints span computational crystal discovery, molecular simulation and AI-assisted analysis of experimental measurements. The results include predictions and benchmark comparisons, not evidence that newly generated materials have been synthesized. All selections are based on supplied abstracts rather than full papers.

## Featured: Crystal generation closes the computational loop for cement-related materials

The SiliCatrix preprint combines crystal generation, machine-learning force-field relaxation and density functional theory feedback for calcium silicates and calcium aluminosilicates. The authors report five generated structures on a joint first-principles convex hull and use an agent to screen dopants across five cement clinker hosts.

**Why it matters:** The workflow links exploration of new structures with targeted dopant calculations, while using first-principles feedback to improve both the generator and force field.

**Limitations:** This is an abstract-only, unreviewed preprint. The reported structures and doping preferences are computational predictions, not experimentally synthesized or validated materials.

[SiliCatrix: Closed-Loop Structure Discovery and Agent-Guided Doping Design](https://arxiv.org/abs/2612.07165v1) — Preprint; Abstract only.

## LoopMOF generates a large pool of candidate frameworks

The LoopMOF preprint describes an all-atom generative model and a database of 300,000 distinct generated metal-organic frameworks with relaxed structures and computed properties. After relaxation, 73.4% pass 15 validity checks, 50.3% also retain their bond graph, and 37.0% are assessed as chemically plausible.

**Why it matters:** Explicitly revising proposed bonds during generation may help address the coupled bonding decisions needed to create large framework structures. The candidate database could support further screening.

**Limitations:** The validity measures are computational screens, not synthesis results. The model also reproduced three held-out, previously synthesized structures, but that does not establish that its new candidates can be made. The work is an unreviewed preprint available here only as an abstract.

[LoopMOF: Looped Diffusion for All-Atom Generation of Metal-Organic Frameworks](https://arxiv.org/abs/2612.06822v1) — Preprint; Abstract only.

## Charge-aware model screens frameworks for water affinity

A preprint reports that CMoNet, which combines a crystal graph with pore electrostatic information, achieved an ROC-AUC of 0.88 in grouped five-fold cross-validation on 2,674 experimental metal-organic frameworks. Adding an electrostatic grid improved the score by 0.02 to 0.03.

**Why it matters:** Fast prescreening for hydrophobicity could narrow the set of frameworks requiring more expensive water-adsorption calculations for applications such as humid gas separation.

**Limitations:** The target is based on simulated water Henry constants, and the dataset excludes frameworks with open metal sites. Performance fell on newer structures; the authors also show that duplicate structures can inflate evaluation scores. The preprint is unreviewed and only its abstract was supplied.

[Framework Charges Inform Deep Learning of Metal-Organic Framework Hydrophobicity through the Pore Electrostatic Potential](https://arxiv.org/abs/2612.07458v1) — Preprint; Abstract only.

## Fine-tuned potentials improve CO2 adsorption predictions

Researchers fine-tuned two universal machine-learning interatomic potentials on density functional theory data for CO2 in Mg-MOF-74. The preprint reports lower interaction-energy and force errors, better agreement with experimental uptake and a predicted heat of adsorption closer to experiment.

**Why it matters:** The result suggests that targeted fine-tuning can make a general-purpose potential more useful for adsorption simulations without requiring all of the available reference trajectories.

**Limitations:** The evidence concerns one host-guest system, so transfer to other frameworks and gases remains to be demonstrated. This is an unreviewed preprint assessed from its abstract.

[Fine-tuning universal machine-learning interatomic potentials for adsorption isotherms](https://arxiv.org/abs/2612.05566v1) — Preprint; Abstract only.

## Normalizing flows estimate anharmonic crystal free energies

A preprint combines normalizing flows with fine-tuned MACE interatomic potentials to estimate anharmonic lattice free energies of molecular crystals. Across the X23 benchmark, the mean absolute anharmonic correction is reported as 0.85 kJ/mol, with configurational entropy contributing more than energy on average.

**Why it matters:** Corrections of this scale can be comparable to the free-energy differences between competing crystal polymorphs, making them relevant to stability rankings.

**Limitations:** The abstract describes a computational comparison with a harmonic baseline, not experimental confirmation of polymorph rankings. The work is an unreviewed preprint, and the supplied record does not provide the full methodological details.

[Anharmonic Lattice Free Energies of Molecular Crystals from Normalizing Flows and Fine-Tuned Machine Learning Interatomic Potentials](https://arxiv.org/abs/2612.05888v1) — Preprint; Abstract only.

## Charge and spin tests expose potential size-consistency failures

An unreviewed preprint reports size-consistency violations across nine public machine-learned potentials: adding distant fragments can change predicted ionization costs, with errors reaching hundreds of electronvolts for 64 fragments relative to each model’s own integer-state energies.

**Why it matters:** The findings identify a physical-consistency check that ordinary small-molecule accuracy benchmarks can miss, with implications for simulations involving charged or radical systems.

**Limitations:** The reported errors concern the tested potentials and dissociation-limit settings; they should not be assumed to apply equally to every model or materials simulation. Only the abstract was supplied.

[Charge and spin inconsistencies limit size extrapolation in machine-learned potentials](https://arxiv.org/abs/2612.07113v1) — Preprint; Abstract only.

## Symmetry-constrained learning helps interpret diffraction maps

The MAPsymm preprint describes neural networks trained on physics-generated maps to identify short-range distortion modes in experimental three-dimensional difference pair distribution functions. In two synchrotron diffraction test cases, every ensemble member’s top prediction agreed with expert-proposed structural models.

**Why it matters:** A symmetry-constrained model could help researchers navigate high-dimensional diffraction data and prioritize plausible disorder models for closer analysis.

**Limitations:** Agreement is reported for two experimental test cases, not a broad demonstration of generalization. The networks were trained on simulated maps, and the supplied evidence is an abstract from an unreviewed preprint.

[Symmetry-Constrained Machine Learning for Identifying Short-Range Correlations from Three-Dimensional Difference Pair Distribution Functions (3D-$Δ$PDFs)](https://arxiv.org/abs/2612.04650v1) — Preprint; Abstract only.

## Self-supervised denoising resolves cellulose orientations at low dose

A preprint applies a self-supervised denoising network to low-dose 4D-STEM measurements of a plant cell wall. Combined with multislice simulations, the analysis resolves a boundary between differently oriented cellulose microfibril layers and their overlap from single diffraction patterns.

**Why it matters:** Extracting structural information from a single low-dose exposure could help characterize beam-sensitive composite materials without requiring repeated measurements.

**Limitations:** The reported experimental application is a plant cell-wall scan series; performance across other beam-sensitive materials is not established by the supplied abstract. The work is an unreviewed preprint.

[Mapping Cellulose in the Plant Cell Wall by Self-Supervised Denoising of Low-Dose 4D-STEM Data](https://arxiv.org/abs/2612.07499v1) — Preprint; Abstract only.
