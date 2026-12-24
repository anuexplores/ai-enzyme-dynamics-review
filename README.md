# Enzyme Dynamics Software Atlas

Companion resource to the review **“AI and Machine Learning Tools for Investigating Enzyme
Dynamics: Software Workflows for Binding, Allostery, and Cryptic Pocket Discovery.”**

Every method and package discussed in the review, in one place: what each one gives you, when it
appeared, and where to get it. **The whole catalogue is reproduced below**, so you can read it
here without running anything.

| | |
|---|---|
| Learned methods, 2015–2026 | **60** |
| Simulation and analysis packages | **70** |
| Project links, checked December 2026 | **53** |

**Interactive version:** `docs/index.html` — a self-contained searchable page with topic filters
and a year histogram. Open it in any browser, or publish it with GitHub Pages
(Settings → Pages → Deploy from branch → `main` / `/docs`) once this repository is public.

**Reusable data:** `data/ml-methods.json` · `.csv` and `data/software.json` · `.csv` — the same
catalogues as plain files, so they can be used without scraping the page.

---

## Learned methods

Grouped by the question each method addresses, then by date. The last column states the
capability the method adds, rather than describing its architecture.

| Topic | Methods |
|---|---|
| Metastable states, kinetics and pathways | 15 |
| Conformational ensembles | 17 |
| Dynamics predicted from sequence | 3 |
| Cryptic pockets and binding sites | 6 |
| Allosteric sites | 6 |
| Binding with conformational change | 9 |
| Specificity and kinetic parameters | 4 |

### Metastable states, kinetics and pathways (15)

| Method | First published | What it gives you |
|---|---|---|
| **VAMPnets** | Dec 2017 | kinetic model, no hand-picked features |
| **RAVE** | May 2018 | learns the coordinate while biasing |
| **TAE / VDE** | Jun 2018 | capture slow motions that TICA misses |
| **SRVs** | Jun 2019 | nonlinear slow modes, no preset states |
| **DeepDriveMD** | Nov 2019 | choose where to simulate next |
| **Deep-TICA** | Oct 2021 | use learned slow modes as biasing CVs |
| **GraphVAMPNet** | Apr 2022 | kinetic model from the graph |
| **mlcolvar** | Jul 2023 | one library for learned CVs |
| **ITO** | Dec 2023 | dynamics at several time resolutions |
| **Timewarp** | Dec 2023 | MD steps far longer than an integrator |
| **Committor** | Jun 2024 | characterise the transition-state ensemble |
| **SPIB-MetaD** | Jul 2024 | compute residence times from a learned coordinate |
| **MDGen** | Dec 2024 | generate trajectories, not snapshots |
| **Generative MD** | Apr 2026 | bridge fs to ns time steps |
| **DeepPath** | May 2026 | transition paths with physics labels |

### Conformational ensembles (17)

| Method | First published | What it gives you |
|---|---|---|
| **Boltzmann gen.** | Sep 2019 | draw independent equilibrium samples with exact weights |
| **AlphaFold2** | Jul 2021 | a reliable structure to start from |
| **MSA subsample** | Mar 2022 | obtain alternative functional states from AlphaFold2 |
| **idpGAN** | Feb 2023 | ensembles for disordered regions |
| **AF2-RAVE** | May 2023 | rank AF2 states by Boltzmann weight |
| **AF2 enzymes** | Jun 2023 | map enzyme conformational heterogeneity for design |
| **AF-Cluster** | Nov 2023 | states by clustering the alignment |
| **DiG** | May 2024 | sample the equilibrium distribution |
| **Str2Str** | May 2024 | zero-shot sampling, no MD training data |
| **AlphaFlow** | Jul 2024 | AlphaFold2 as an ensemble generator |
| **ConfDiff** | Jul 2024 | force guidance keeps states physical |
| **Cfold** | Aug 2024 | predict alternative folded conformations |
| **ESM3** | Jan 2025 | sequence, structure and function |
| **AFsample2** | Mar 2025 | ensembles by perturbing AF2 |
| **BioEmu** | Jul 2025 | equilibrium populations at scale |
| **Mac-Diff** | Feb 2026 | generate ensembles for proteins unseen in training |
| **IDPFold2** | Dec 2026 | predict ensembles for multidomain proteins and complexes |

### Dynamics predicted from sequence (3)

| Method | First published | What it gives you |
|---|---|---|
| **SeqDance** | Jan 2026 | language models trained on dynamic properties |
| **Dyna-1** | Aug 2026 | microsecond-to-millisecond motion, from sequence |
| **ESMDynamic** | Aug 2026 | dynamic contact maps from sequence |

### Cryptic pockets and binding sites (6)

| Method | First published | What it gives you |
|---|---|---|
| **CryptoSite** | Feb 2016 | flag residues where pockets may open |
| **DeepSite** | May 2017 | locate ligand sites from structure |
| **P2Rank** | Aug 2018 | rank binding sites at scale |
| **DeepPocket** | Aug 2021 | segment the shape of a detected pocket |
| **AF2 pockets** | Mar 2023 | open cryptic pockets without running simulation |
| **PocketMiner** | Mar 2023 | cryptic pockets from one structure |

### Allosteric sites (6)

| Method | First published | What it gives you |
|---|---|---|
| **AlloPred** | Oct 2015 | rank pockets likely to be allosteric |
| **PASSer** | Feb 2021 | screen candidate allosteric pockets |
| **PASSer2.0** | Jul 2022 | automated allosteric-site ranking |
| **DeepAllo** | May 2025 | allosteric sites from a sequence model |
| **Allosteric pLM** | May 2026 | rank allosteric sites with an energy-landscape reading |
| **MMAllo** | Aug 2026 | allosteric sites and their mutations |

### Binding with conformational change (9)

| Method | First published | What it gives you |
|---|---|---|
| **EquiBind** | Jul 2022 | one-shot pose prediction |
| **DiffDock** | May 2023 | blind docking as a diffusion process |
| **DynamicBind** | Feb 2024 | pocket rearranges around the ligand |
| **NeuralPLexer** | Feb 2024 | state-specific complexes |
| **AlphaFold3** | May 2024 | co-folds ligands, cofactors, ions |
| **Umol** | May 2024 | flexible complexes from sequence alone |
| **Boltz-1/Chai-1** | Nov 2024 | co-fold proteins with ligands under a permissive licence |
| **Boltz-2** | Jun 2025 | structure together with binding affinity |
| **PLACER** | Nov 2025 | active-site ensembles with ligands |

### Specificity and kinetic parameters (4)

| Method | First published | What it gives you |
|---|---|---|
| **UniKP** | Dec 2023 | *k*<sub>cat</sub> and *K*<sub>M</sub> from sequence |
| **CatPred** | Feb 2025 | *k*<sub>cat</sub>, *K*<sub>M</sub>, *K*<sub>i</sub> with uncertainty |
| **CataPro** | Mar 2025 | *k*<sub>cat</sub> for enzyme engineering |
| **EZSpecificity** | Oct 2025 | match enzymes to their substrates |

---

## Simulation and analysis software

The physics-based infrastructure the learned methods are trained, validated and deployed on,
grouped by function. This is Table S1 of the Supporting Information. A dash means the method is
implemented inside the packages listed above it rather than distributed separately.

### MD engines (8)

| Software or method | Year | Resource |
|---|---|---|
| AMBER | 1981 | [ambermd.org](https://ambermd.org) |
| CHARMM | 1983 | [academiccharmm.org](https://academiccharmm.org) |
| GROMACS | 1995 | [www.gromacs.org](https://www.gromacs.org) |
| LAMMPS | 1995 | [www.lammps.org](https://www.lammps.org) |
| NAMD | 1999 | [www.ks.uiuc.edu/Research/namd](https://www.ks.uiuc.edu/Research/namd/) |
| Desmond | 2006 | [www.deshawresearch.com/resources.html](https://www.deshawresearch.com/resources.html) |
| OpenMM | 2009 | [openmm.org](https://openmm.org) |
| ACEMD | 2009 | [www.acellera.com/acemd](https://www.acellera.com/acemd/) |

### Specialised hardware (2)

| Software or method | Year | Resource |
|---|---|---|
| Folding@home | 2000 | [foldingathome.org](https://foldingathome.org) |
| Anton | 2010 | — |

### Protein force fields (6)

| Software or method | Year | Resource |
|---|---|---|
| OPLS | 1988 | — |
| Cornell (ff94) | 1995 | [ambermd.org](https://ambermd.org) |
| CHARMM22/CMAP | 1998 | [mackerell.umaryland.edu/charmm_ff.shtml](http://mackerell.umaryland.edu/charmm_ff.shtml) |
| ff99SB | 2006 | [ambermd.org](https://ambermd.org) |
| ff14SB | 2015 | [ambermd.org](https://ambermd.org) |
| CHARMM36m | 2017 | [mackerell.umaryland.edu/charmm_ff.shtml](http://mackerell.umaryland.edu/charmm_ff.shtml) |

### Water, ligands, metals and set-up (6)

| Software or method | Year | Resource |
|---|---|---|
| TIP3P / TIP4P | 1983 | — |
| GAFF | 2004 | [ambermd.org/antechamber/gaff.html](https://ambermd.org/antechamber/gaff.html) |
| CHARMM-GUI | 2008 | [www.charmm-gui.org](https://www.charmm-gui.org) |
| CGenFF | 2010 | [cgenff.com](https://cgenff.com) |
| ffTK | 2013 | [www.ks.uiuc.edu/Research/vmd/plugins/fftk](https://www.ks.uiuc.edu/Research/vmd/plugins/fftk/) |
| MCPB.py | 2016 | [ambermd.org/AmberTools.php](https://ambermd.org/AmberTools.php) |

### Core algorithms (5)

| Software or method | Year | Resource |
|---|---|---|
| SHAKE | 1977 | — |
| Berendsen coupling | 1984 | — |
| Particle mesh Ewald | 1993 | — |
| LINCS | 1997 | — |
| Velocity rescaling | 2007 | — |

### Enhanced sampling (10)

| Software or method | Year | Resource |
|---|---|---|
| Umbrella sampling | 1977 | — |
| WHAM | 1992 | [membrane.urmc.rochester.edu/?page_id=126](http://membrane.urmc.rochester.edu/?page_id=126) |
| Replica exchange MD | 1999 | — |
| Adaptive biasing force | 2001 | [colvars.github.io](https://colvars.github.io) |
| Metadynamics | 2002 | [www.plumed.org](https://www.plumed.org) |
| Well-tempered MetaD | 2008 | [www.plumed.org](https://www.plumed.org) |
| PLUMED | 2009 | [www.plumed.org](https://www.plumed.org) |
| Colvars | 2013 | [colvars.github.io](https://colvars.github.io) |
| VES | 2014 | [www.plumed.org](https://www.plumed.org) |
| SWISH | 2016 | — |

### Path sampling and kinetics (12)

| Software or method | Year | Resource |
|---|---|---|
| Weighted ensemble | 1996 | [westpa.github.io/westpa](https://westpa.github.io/westpa/) |
| Transition path sampling | 2002 | [openpathsampling.org](http://openpathsampling.org) |
| Milestoning | 2004 | — |
| Markov state models | 2004 | — |
| Transition path theory | 2009 | — |
| PyEMMA | 2015 | [github.com/markovmodel/PyEMMA](https://github.com/markovmodel/PyEMMA) |
| WESTPA | 2015 | [westpa.github.io/westpa](https://westpa.github.io/westpa/) |
| MSMBuilder | 2017 | [github.com/msmbuilder/msmbuilder](https://github.com/msmbuilder/msmbuilder) |
| Enspara | 2019 | [enspara.readthedocs.io](https://enspara.readthedocs.io) |
| OpenPathSampling | 2019 | [openpathsampling.org](http://openpathsampling.org) |
| Deeptime | 2022 | [deeptime-ml.github.io](https://deeptime-ml.github.io) |
| SEEKR2 | 2022 | [github.com/seekrcentral/seekr2](https://github.com/seekrcentral/seekr2) |

### Trajectory analysis and visualisation (5)

| Software or method | Year | Resource |
|---|---|---|
| VMD | 1996 | [www.ks.uiuc.edu/Research/vmd](https://www.ks.uiuc.edu/Research/vmd/) |
| UCSF Chimera | 2004 | [www.cgl.ucsf.edu/chimera](https://www.cgl.ucsf.edu/chimera/) |
| MDAnalysis | 2011 | [www.mdanalysis.org](https://www.mdanalysis.org) |
| cpptraj | 2013 | [github.com/Amber-MD/cpptraj](https://github.com/Amber-MD/cpptraj) |
| MDTraj | 2015 | [www.mdtraj.org](https://www.mdtraj.org) |

### Pocket and tunnel detection (7)

| Software or method | Year | Resource |
|---|---|---|
| SASA | 1971 | — |
| LIGSITE | 1997 | — |
| CAVER | 2006 | [caver.cz](https://caver.cz) |
| CASTp | 2006 | [sts.bioe.uic.edu/castp](http://sts.bioe.uic.edu/castp/) |
| fpocket | 2009 | [github.com/Discngine/fpocket](https://github.com/Discngine/fpocket) |
| MDpocket | 2011 | [github.com/Discngine/fpocket](https://github.com/Discngine/fpocket) |
| POVME | 2011 | [durrantlab.pitt.edu/povme2](https://durrantlab.pitt.edu/povme2/) |

### Networks and allostery (6)

| Software or method | Year | Resource |
|---|---|---|
| Elastic network, GNM | 1996 | [www.bahargroup.org/prody](http://www.bahargroup.org/prody/) |
| ProDy | 2011 | [www.bahargroup.org/prody](http://www.bahargroup.org/prody/) |
| NetworkView | 2012 | [www.ks.uiuc.edu/Research/vmd/plugins/networkview](https://www.ks.uiuc.edu/Research/vmd/plugins/networkview/) |
| AlloSigMA | 2017 | [allosigma.bii.a-star.edu.sg](https://allosigma.bii.a-star.edu.sg) |
| Ohm | 2020 | — |
| dynetan | 2020 | [github.com/melomcr/dynetan](https://github.com/melomcr/dynetan) |

### Docking (3)

| Software or method | Year | Resource |
|---|---|---|
| DOCK | 1982 | [dock.compbio.ucsf.edu](https://dock.compbio.ucsf.edu) |
| AutoDock | 1998 | [autodock.scripps.edu](https://autodock.scripps.edu) |
| AutoDock Vina | 2010 | [vina.scripps.edu](https://vina.scripps.edu) |

---

## Dates and links

Dates are the **first publication recorded by the publisher**, taken from DOI metadata. Where a
method appeared online before its journal issue, the online date is used, so a few entries sit
earlier here than the year printed in a citation. Conference papers are dated to the meeting and
preprints to the posting date.

Project links were checked in **December 2026**. Entries with no maintained resource show a dash
rather than a broken link. Links rot — please open an issue if you find one that has moved.

## Contributing

Corrections and additions are welcome, particularly new methods and moved project pages. Edit the
relevant file in `data/` and open a pull request; the page and this README are generated from
those two files.

## Citing

If this atlas is useful in your work, please cite the review itself. A `CITATION.cff` will be
added once the article has a DOI.

## Licence

Code and page markup: MIT (see `LICENSE`). Catalogue data in `data/`:
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — reuse freely with attribution.
