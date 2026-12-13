# Low-Complexity Domains and the Nuclear Pore Selective Barrier:
Gorlich FG Hydrogel and McKnight Reversible Cross-beta Assembly
(Nobel Prize in Physiology or Medicine Track Dossier)

- **Date**: 2026-12-13 13:15 (Asia/Shanghai)
- **Field**: Physiology or Medicine (low-complexity domains, LCDs; nuclear pore
  complex FG-nucleoporin selective barrier / selective-phase model;
  karyopherin/importin nuclear transport; reversible cross-beta LCD assembly,
  RNA granules, disease-linked mutations; 2025 Albert Lasker Basic Medical
  Research Award; never awarded the Nobel Prize in Physiology or Medicine)
- **Status**: Open — formal statement, NOT proved (open-problem placeholder,
  proof not completed)
- **License**: Apache-2.0

> Honesty boundary: this repository's "likely laureate" label is a topic
> judgment based on public heat and influence; it **is not an award prediction
> and does not represent original research**. The cloud runtime has no Lean
> toolchain and no Mathlib cache, so `lake build` is not guaranteed to pass,
> and `sorry` does not mean a completed proof. This is a Physiology-or-Medicine
> track molecular-biology dossier; `candidateStatement` is the placeholder
> `True`, and the biological problem (how low-complexity domains form a
> reversible selective barrier inside the nuclear pore, form labile intracellular
> assemblies, and tip at a threshold into pathological aggregation) is not
> formalized here as a single closed theorem. The Lean scaffold is kept for
> repository consistency only and is not compiled or verified in the cloud.
> Note: the LCD/nuclear-pore-barrier direction has never received the Nobel
> Prize in Physiology or Medicine; this repository is a track record, not a
> prediction of future award.

## 1. Research Background

About 15-20% of the eukaryotic proteome carries "low-complexity domains"
(LCDs): polypeptides built from a very limited amino-acid repertoire that were
long regarded as intrinsically disordered and functionally irrelevant. Over
the past decade-plus two complementary laboratory lines (sharing the 2025
Albert Lasker Basic Medical Research Award) showed that these "disordered"
sequences, through weak but repeatable molecular interactions, carry two key
cellular organizational functions: first, forming, inside the nuclear pore
complex (NPC), a permeability barrier that transport receptors selectively
traverse; second, forming labile, reversible cross-beta assemblies in the
cytoplasm that support RNA granules and transcription, whose instability
threshold is exploited by neurodegenerative mutations.

The NPC is the sole exchange channel between nucleus and cytoplasm and is
built from about 30 nucleoporins (Nups); one class, the FG-Nups, is rich in
phenylalanine-glycine repeats (FG repeats) lining the central channel. Inert
macromolecules should be excluded by the barrier, whereas nuclear transport
receptors (karyopherins/importins/exportins) and their cargo complexes cross
at high speed. Gorlich proposed the "selective phase model": cohesive FG
repeats cross-link into a sieve-like hydrogel that is a poor solvent for
inert macromolecules but a good solvent for transport receptors that bind FG
motifs; a receptor entering transiently disrupts FG-FG contacts to traverse.

McKnight approached from the RNA-binding-protein side: the N-terminal LCD of
FUS and related proteins carries [G/S]-Y-[G/S] (YG) tripeptide repeats and
forms semisolid hydrogels in vitro with amyloid-like cross-beta fibers visible
by EM and X-ray diffraction, but unlike pathogenic amyloid it disassembles
reversibly without detergent. Such labile cross-beta structures physiologically
support RNA granules and heterotypic interactions between the RNA polymerase II
CTD and transactivation-domain LCDs, and the addition or removal of a single
backbone hydrogen bond at the thermodynamic balance edge decides whether the
assembly stays reversibly dynamic or abnormally aggregates.

## 2. Open Problem (biological, not a provable theorem)

The core biological problem tracked here: how repeat composition, threshold
length, aromatic residues (Phe in FG / Tyr in YG), proline spacers, and
post-translational modifications (phosphorylation, acetylation) quantitatively
set the cohesion strength and reversibility of cross-beta assembly; how the
FG hydrogel mesh size and hydrophobic exclusion inside the NPC simultaneously
exclude inert macromolecules and permit rapid receptor transit; and at which
thermodynamic threshold physiological reversible assembly is crossed by
disease mutations (Charcot-Marie-Tooth disease, frontotemporal dementia,
Alzheimer's disease) into abnormally stable aggregation. This is a molecular-
cell-biology and biophysics problem; the repository does not formalize it as a
single closed mathematical theorem and serves only as a track dossier.

## 3. Milestones and Evidence (from public and scholarly sources)

- **1996 Gorlich, Henklein, Laskey, Hartmann (EMBO J. 15, 1810-1817)**:
  identified a 41-residue motif in importin-alpha that binds importin-beta and
  mediates nuclear import, laying the molecular basis for later receptor-FG
  interaction studies.
- **2001 Ribbeck and Gorlich (EMBO J. 20, 1320-1330) kinetic analysis**:
  precisely measured NPC passage rates, finding transport receptors pass near
  free diffusion while similarly sized/shaped "normal" proteins (e.g., GFP)
  pass slowly, which can only be explained by a permeability barrier; proposed
  the barrier as a "selective phase" from multivalent FG low-complexity
  interactions.
- **2002 Ribbeck and Gorlich (EMBO J. 21, 2664-2671, "hydrophobic exclusion")**:
  showed a hydrophobic phenyl column mimics NPC selectivity remarkably well;
  nuclear transport receptors are among the most hydrophobic soluble proteins;
  disrupting hydrophobic interactions reversibly collapses the barrier,
  supporting a sieve tightened by weak hydrophobic contacts among Phe-rich
  repeats.
- **2006 Frey, Richter and Gorlich (Science 314, 815-817)**: the FG domain of
  yeast nucleoporin Nsp1p forms a three-dimensional meshwork with hydrogel-like
  properties; mutagenesis showed FG motifs both bind transport receptors and
  mediate the cohesive interactions needed for gel formation.
- **2007 Frey and Gorlich (Cell 130, 512-523, saturated FG-repeat hydrogel
  reproduces NPC permeability)**: an in vitro saturated FG hydrogel fully
  excludes an 80 kDa inert passive marker yet lets a 185 kDa importin-beta-cargo
  complex enter about 20,000-fold faster, reproducing intact-pore selectivity;
  later NPC reconstitution from Xenopus egg extracts showed the cohesive Nup98
  FG domain is required for the barrier, while non-cohesive FG domains fail to
  establish it, directly supporting the selective-phase model.
- **2021 Gorlich artificial NPC barrier**: built an artificial barrier from
  52 repeats of a 12-mer GLFG peptide; found that fully omitting proline
  spacers yields irreversible amyloid-like fibers, paralleling McKnight.
- **2012 Kato, Han, ..., McKnight (Cell, b-isox chemical pulldown)**: biotinylated
  5-aryl-isoxazole-3-carboxyamide (b-isox) precipitated 100+ LCD-containing,
  RNA-granule-associated proteins from cell extract; the 214-residue FUS N-term
  LCD with [G/S]-Y-[G/S] repeats forms semisolid hydrogels when fused to
  fluorescent protein and homotypically/heterotypically (LCD-specifically)
  traps other LCD fusions; TEM and X-ray diffraction show amyloid-like cross-beta
  fibers that, unlike pathogenic amyloid, disassemble reversibly without
  detergent.
- **2013 McKnight lab (RNA Pol II CTD)**: unphosphorylated RNA polymerase II is
  captured by b-isox; its CTD makes heterotypic interactions with "unstructured"
  transactivation-domain LCDs, disrupted in vitro by CTD phosphorylation; a model
  transactivation domain's gel-forming ability correlates tightly with CTD
  binding and transcription activation.
- **2015 SILAC chemical footprinting; 2017 Murray, ..., Tycko, McKnight
  solid-state NMR**: showed the FUS LCD cross-beta core is the same in vivo and
  in vitro; solid-state NMR showed it is reversible because it lacks the core
  hydrophobic interactions of classic amyloid.
- **2022 Qin, Kato, ..., McKnight (Science 377(6601), eabn5582)**: missense
  mutations in Charcot-Marie-Tooth disease, frontotemporal dementia and
  Alzheimer's disease cause disease by enhancing labile LCD self-association;
  proline residues act as backbone-hydrogen-bond "insulating" breakpoints that
  balance self-assembly; removing a single backbone H-bond weakens while disease
  mutations adding a single backbone H-bond abnormally strengthen self-association;
  the structure sits at the folded/unfolded thermodynamic balance edge.
- **2020-2021 Sysoev et al. (PNAS) intermediate-filament head domains**: extended
  the reversible LCD assembly framework to neurofilament (NFL) and desmin, which
  carry head-domain LCDs.
- **2025 Albert Lasker Basic Medical Research Award**: shared by Gorlich and
  McKnight, "for discoveries that exposed the structures and functions of
  low-complexity domains within protein sequences, revealing new principles of
  intracellular transport and cellular organization."

## 4. People and Institutions

- **Dirk Gorlich (Max Planck Institute for Multidisciplinary Sciences,
  Goettingen, Germany; formerly MPI for Biophysical Chemistry)**: leading the
  nuclear-pore FG selective-phase/hydrogel barrier theory and reconstitution;
  established the importin-alpha/beta nuclear-receptor system in the 1990s.
- **Steven L. McKnight (UT Southwestern Medical Center, Dallas; Professor and
  former Chair of Biochemistry)**: leading the reversible cross-beta LCD
  self-assembly, RNA-granule and disease-mutation-enhanced self-association work;
  his earlier independent contributions include the leucine zipper (a
  transcription-factor dimerization motif) and the HIF-2a / belzutifan drug
  discovery (FDA-approved 2021 for renal cell carcinoma, a separate achievement
  not merged into this dossier's main line).
- **Katharina Ribbeck**: co-author of the 2001/2002 passage-rate and
  hydrophobic-exclusion studies.
- **Samir Frey**: lead author of the 2006/2007 FG gelation and NPC-selectivity
  reconstitution experiments.
- **Masato Kato, Tian Qin, D. T. Murray, Glen Liszczak, Robert Tycko (solid-state
  NMR)**: core collaborators on McKnight's LCD cross-beta structure and disease-
  mutation studies.

## 5. Recognition (not the Nobel Prize)

- The 2025 Albert Lasker Basic Medical Research Award (Gorlich and McKnight
  shared), regarded as "America's Nobel," is the clearest public authoritative
  endorsement of this direction.
- LCD biology and nuclear-pore transport are highly cited foundational areas of
  contemporary cell biology; the FG-hydrogel selective-phase model and reversible
  cross-beta assembly offer a unified framework for membrane-less compartments,
  gene regulation and neurodegeneration.
- As of this repository, the low-complexity-domain / nuclear-pore-barrier
  direction **has never received the Nobel Prize in Physiology or Medicine**.
  This is a track record, not a claim that it will win.

## 6. Expected Contribution

- Provide a traceable Physiology-or-Medicine-track dossier on LCDs and the
  nuclear-pore barrier: 1996 importin-alpha motif, 2001 passage kinetics, 2002
  hydrophobic exclusion, 2006 FG three-dimensional meshwork, 2007 FG hydrogel
  reproducing selectivity, 2012 b-isox/FUS LCD hydrogel, 2013 Pol II CTD
  heterotypic interaction, 2017 solid-state NMR reversible cross-beta, 2022
  disease-mutation-enhanced self-association, 2025 Lasker; years, people and
  literature are traceable;
- Show the conceptual chain "disordered sequence -> weak multivalent interaction
  -> reversible selective barrier / labile assembly -> threshold loss of balance
  causing neurodegeneration," complementary (not duplicative) of covered
  cGAS-STING, inflammasome/pyroptosis, ferroptosis, necroptosis, Th17,
  JAK-STAT, microglial synaptic pruning and mitophagy;
- Provide a factual baseline for quantitative design of nuclear-transport
  sorting and LCD state control.

## 7. Limitations and Risks

- The "likely laureate" label is a public-heat/influence topic judgment, not an
  award prediction; LCD/nuclear-pore barrier has not won the Nobel Prize in
  Physiology or Medicine, and this repository only records the track and must
  avoid any claim that it will win;
- This is molecular-cell-biology/biophysics research; `candidateStatement` is the
  placeholder `True` and `sorry` is unproved; the cloud has no Lean toolchain and
  Mathlib cache, so `lake build` is not guaranteed;
- Several competing models of the NPC barrier coexist (selective phase, virtual
  gate, reversible collapse, reduction of dimensionality); the field has not
  settled on a single picture, and the chemical basis of FG gelation (hydrophobic
  vs cross-beta) remains under discussion;
- Delimitation from the already built "biomolecular condensates and intracellular
  liquid-liquid phase separation" (Chemistry track, generic LLPS/membraneless-
  organelle review): this repository centers on the two 2025 Lasker laureates'
  nuclear-pore FG selective barrier and reversible cross-beta assembly, focusing
  on receptor sorting and the disease-mutation threshold, rather than a general
  phase-separation overview;
- Avoids already-awarded/covered: 2017 cryo-EM (structure-determination tool),
  2002 apoptosis, 2016 autophagy, 2018 immune checkpoint, 2020 CRISPR, 2023 mRNA
  nucleoside modification.

## 8. References (traceable)

1. Lasker Foundation, "LASKER FOUNDATION ANNOUNCES 2025 LASKER AWARD WINNERS"
   (2025 Albert Lasker Basic Medical Research Award: Gorlich and McKnight for
   low-complexity domains):
   https://laskerfoundation.org/wp-content/uploads/2025/09/2025-lasker-award-press-release-f.pdf
2. W. G. Kaelin Jr., "Making sense of low-complexity domains: The 2025 Lasker
   Basic Science Award," *PNAS* 122, e2519778122 (2025) (Gorlich 2001/2002/
   2006/2007/2021 and McKnight 2012/2013/2017/2022 review):
   https://www.pnas.org/doi/full/10.1073/pnas.2519778122
3. Frey S., Gorlich D., "A saturated FG-repeat hydrogel can reproduce the
   permeability properties of nuclear pore complexes," *Cell* 130, 512-523
   (2007); Frey S., Richter R. P., Gorlich D., "FG-rich Repeats of nuclear pore
   proteins form a three-dimensional meshwork with hydrogel-like properties,"
   *Science* 314, 815-817 (2006).
4. Ribbeck K., Gorlich D., "The permeability barrier of nuclear pore complexes
   appears to operate via hydrophobic exclusion," *EMBO J.* 21, 2664-2671 (2002);
   Ribbeck K., Gorlich D., "Kinetic analysis of translocation through nuclear
   pore complexes," *EMBO J.* 20, 1320-1330 (2001).
5. Qin T., Kato M., ..., McKnight S. L., "Mutations linked to neurological
   disease enhance self-association of low-complexity protein sequences,"
   *Science* 377(6601), eabn5582 (2022):
   https://www.science.org/doi/abs/10.1126/science.abn5582
6. McKnight S. L., "How do protein domains of low sequence complexity work?"
   (FG/FUS hydrogels and cross-beta reversibility review):
   https://pmc.ncbi.nlm.nih.gov/articles/PMC8675291/
7. Max Planck Institute, nuclear-pore transport and FG hydrogel barrier review
   page (Frey & Gorlich 2006/2007 reference list):
   https://www.mpg.de/456105/forschungsSchwerpunkt1
8. Nobel Foundation, Physiology or Medicine laureates list (verify the direction
   has not won): https://www.nobelprize.org/prizes/medicine/

## 9. Repository Structure

```
doubao-nobel-lcd-nuclear-pore-barrier-skill/
├── README.md          # Chinese summary (this set's Chinese file)
├── README.en.md       # English version aligned section by section
├── Topic.lean        # Lean 4 open-problem stub (namespace NobelDaily, sorry)
├── lakefile.toml     # Lake build config, lean_lib name NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # ignore /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md      # 0.1.0 initial entry (bilingual)
```

## License

Apache-2.0. This repository is a public Nobel-track tracing and learning
archive; it does not represent any institution's position and does not constitute
an award prediction or a claim of original research.
