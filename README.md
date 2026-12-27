# grapevine-adna

English | [中文](README.zh.md)

<!-- PROSE:INTRO -->
This repository is a methods catalogue for *Vitis* ancient DNA, covering sampling, clean-room practice, extraction, library preparation, capture or shotgun sequencing, preprocessing, mapping, damage authentication, contamination, low-coverage genotyping, dating, and downstream analyses alongside modern grapes. Overlap with [vitis-popgen](https://github.com/Xuzhen-Li/vitis-popgen) is expected and retained.
<!-- /PROSE:INTRO -->

It contains no unpublished genotypes, private site coordinates, or demo data.

![Researchers in a clean room at the Max Planck Institute for Evolutionary Anthropology in Leipzig, taking precautions to avoid contaminating Neanderthal DNA samples.](figures/verified_20261224/P_neanderthal_dna_extraction_mpi_eva.jpg)

*Researchers in a clean room at the Max Planck Institute for Evolutionary Anthropology in Leipzig, taking precautions to avoid contaminating Neanderthal DNA samples.* Photo: Max Planck Institute for Evolutionary Anthropology (credit: National Human Genome Research Institute), 2005. [Wikimedia Commons](https://commons.wikimedia.org/wiki/File%3ANeanderthal_DNA_extraction.jpg). Licence: Public domain; reproduced unchanged.

<!-- PROSE:STATUS -->
Capture scripts under `scripts/` and notes under `notes/` have been on `main` since the 2026-10-21 commit (see section 14). Those files provide a bioinformatics workflow for a capture test, not a full plant-specific wet-lab protocol.
<!-- /PROSE:STATUS -->

## Out of scope

- The modern 167K product: [grapeancestry](https://github.com/Xuzhen-Li/grapeancestry)
- Chip design: [grapevine-chip](https://github.com/Xuzhen-Li/grapevine-chip)
- Plastid assembly: [grapevine-plastid](https://github.com/Xuzhen-Li/grapevine-plastid)
- Theory dossiers: [genomics-theory-book](https://github.com/Xuzhen-Li/genomics-theory-book)
- Modern population-genetics catalogue (overlaps on purpose): [vitis-popgen](https://github.com/Xuzhen-Li/vitis-popgen)

<!-- PROSE:CATALOG_NOTE -->
Catalogue v3.2 (2026-11-14) follows the same conventions as vitis-popgen: entries are grouped into clusters, tools track only the newest stable release, unchecked items carry a [待确认] tag with qualifiers written after the tag, and the workflow sits in [`docs/WORKFLOW.md`](docs/WORKFLOW.md). This repository already includes files under `scripts/` and `notes/` covering a bioinformatics workflow for a capture test (see section 14).
<!-- /PROSE:CATALOG_NOTE -->

---

## Contents

1. [Sampling and archaeobotanical material](#section-1) (10)
2. [Clean-room and contamination control](#section-2) (8)
3. [Extraction protocols](#section-3) (6)
4. [Library preparation](#section-4) (7)
5. [Capture versus shotgun](#section-5) (8)
6. [Sequencing](#section-6) (1)
7. [Preprocessing](#section-7) (4)
8. [Mapping](#section-8) (14)
9. [Damage authentication](#section-9) (8)
10. [Contamination estimation](#section-10) (5)
11. [Low-coverage genotyping and imputation](#section-11) (4)
12. [Dating](#section-12) (7)
13. [Downstream popgen with modern samples](#section-13) (11)
14. [Workflows and pipelines](#section-14) (4)
15. [Plant- and grape-specific issues](#section-15) (6)
16. [Key studies, public data and simulation](#section-16) (7)
17. [Shared tools also catalogued in vitis-popgen](#section-17) (18)

This page lists 128 entries (57 tools; the rest are workflows, protocols, papers, resources, or ideas). The tabular form is [`catalog/CATALOG.tsv`](catalog/CATALOG.tsv).

<a id="section-1"></a>
## 1. Sampling and archaeobotanical material

<!-- PROSE:SECTION:A01 -->
Published grape aDNA derives primarily from seeds. Each seed is a composite of tissues: the maternal seed coat shares the mother plant's genotype (and thus the cultivar clone), the embryo is sexual progeny, and the endosperm is triploid with two maternal genomes and one paternal genome in the common angiosperm case [待确认] (see Li and Berger 2012, doi:10.1111/j.1469-8137.2012.04182.x, for a general review of endosperm development). Which tissue supplies most of the DNA recovered from archaeological pips has not been directly verified. The embryo originates from the L2 (germ) layer [待确认], while whether seed-coat DNA is predominantly L1-derived remains [待确认]. Layer-specific somatic variants in chimeric cultivars therefore cannot be used as diagnostic sites for a same-clone call (see also the L1/L2 entry in vitis-popgen). Wood, residues, and herbarium specimens provide secondary sources with distinct inhibitor profiles and ages.
<!-- /PROSE:SECTION:A01 -->

![A wild grapevine in the dunes of Capbreton, France, with unripe green fruit clusters.](figures/verified_20261224/P_vitis_sylvestris_capbreton_fruit.jpg)

*A wild grapevine in the dunes of Capbreton, France, with unripe green fruit clusters.* Photo: Tangopaso, 2018. [Wikimedia Commons](https://commons.wikimedia.org/wiki/File%3AVigne_sauvage_dans_les_dunes_de_Capbreton_%28fruit%29.jpg). Licence: Public domain; reproduced unchanged.

![Loess-smoothed trend of archaeological grape pip length through time in Italy, with five key points including the emergence of domesticated forms.](figures/verified_20261224/italypips2025_fig5_pip_length_domestication.png)

*Loess-smoothed trend of archaeological grape pip length through time in Italy, with five key points including the emergence of domesticated forms.* Ucchesu M, Ivorra S, Bonhomme V et al. (2025). Tracing the emergence of domesticated grapevine in Italy. *PLOS ONE* 20, Fig. 5. [doi:10.1371/journal.pone.0321653](https://doi.org/10.1371/journal.pone.0321653). Licence: CC BY 4.0; reproduced unchanged.

Entries in this section fall into two complementary clusters: key grape seed studies (Cohen et al. 2023, Inanli et al. 2026, Noraz et al. 2026, Pérez-Jordà et al. 2026, Ramos-Madrigal et al. 2019, Cappellini et al. 2010 on waterlogged grape seeds, and Wales et al. 2016 on grape paleogenomics) and material types (archaeological grape seeds or pips, wood, fruit residues and herbarium sheets, and Le et al. 2026 on seed tissue ploidy).

Cohen et al. 2023 (paper, [doi:10.1073/pnas.2213563120](https://doi.org/10.1073/pnas.2213563120)) recovered ancient DNA from Negev Highlands desert grape pips belonging to a Late Antiquity wine lineage, pairing genetic analysis with radiocarbon dating of the seeds. Ancient reads are archived under ENA PRJNA887039 (Ancient Negev grape DNA, 20 runs), with modern panels PRJNA887737 and PRJNA647155 cited in the literature review.

Inanli et al. 2026 (paper, [doi:10.1016/j.jas.2026.106605](https://doi.org/10.1016/j.jas.2026.106605)) combined aDNA, morphometrics, and NIR spectroscopy on 80 seeds from two wells at Cetamura del Chianti. Over a quarter belong to one clone kept for centuries, likely white-berried, while two pips were consistent with dark berries; this wording follows the abstract, which does not state that most seeds were white-berry like. Sequencing data are deposited under ENA PRJEB89110 (title matches the paper; DS14).

Noraz et al. 2026 (paper, [doi:10.1038/s41467-026-70166-z](https://doi.org/10.1038/s41467-026-70166-z)) analysed 49 archaeological pips spanning about 4000 years, mostly from France plus Ibiza and nearby areas, documenting clonal continuity that includes a medieval match to Pinot Noir and a medieval Ibiza match to Folha de Figueira. Data are deposited under ENA PRJEB94459, titled ancient grapevine genomes from France and Ibiza (DS14). Although the paper focuses primarily on France, sample V156 comes from medieval Ibiza (1027-1160 CE), so the set should not be called '49 French pips'.

Pérez-Jordà et al. 2026 (paper, [doi:10.1016/j.cub.2026.08.039](https://doi.org/10.1016/j.cub.2026.08.039)) analysed 28 seeds from Iberia and Sardinia, documenting eastern introductions, local wild hybridisation, and long clonal persistence of Heben and Pasa Valenciana. No ENA accession was confirmed for this paper in the literature review; PRJEB104344 ('Shotgun sequencing of two Iberian grapevine cultivar founders') is a candidate only, is not recorded here as the paper's dataset [待确认] (accession), and must not be treated as verified.

Ramos-Madrigal et al. 2019 (paper, [doi:10.1038/s41477-019-0437-5](https://doi.org/10.1038/s41477-019-0437-5)) examined 28 archaeological grape seeds associated with France, target-enriched around roughly 10,000 SNPs (10,207) selected from the 18K grape array (Laucou et al. 2018), recovering a medieval seed that matched living Savagnin Blanc. Data are archived under PRJNA489970 and figshare 10.6084/m9.figshare.7610987 (DS14). The 10,207 SNP count comes from Laucou et al. 2018 and from descriptions of this design in Cohen 2023 and Noraz 2026. Capture with myBaits is reported as myBaits protocol v3.0 in Cohen 2023's account of the same panel, not directly from the Ramos-Madrigal 2019 Methods (paywalled in the literature review) [待确认] (in the original Methods). The abstract specifies 28 archaeological grape seeds; while the title and PRJNA489970 point to France, the abstract itself does not state that every seed is French [待确认].

Cappellini et al. 2010 (paper on waterlogged grape seeds, [doi:10.1007/s00114-009-0629-3](https://doi.org/10.1007/s00114-009-0629-3)) investigated DNA (five SSRs), proteins, and carbohydrates from waterlogged grape seeds. Five SSRs cannot identify a cultivar, and apparent homozygosity may reflect allelic dropout.

Wales et al. 2016 (paper on grape paleogenomics, [doi:10.1016/j.jas.2016.05.014](https://doi.org/10.1016/j.jas.2016.05.014)) tested palaeogenomic methods on archaeological grape seeds. Because the literature review retrieved the title and DOI without the abstract, the summary here remains limited [待确认] (abstract).

Archaeological grape seeds (pips; resource, literature above and DS14) are the preferred source material in published grape aDNA studies. Excavated waterlogged or desiccated pips are subsampled for extraction, sometimes with a split reserved for radiocarbon dating. Charred seeds usually yield little DNA; pair sampling with morphometrics (Terral school) when possible. Published grape pip studies that detail sampling used whole-seed grinding or drilling (Cohen 2023; Bolognesi 2025). The tissue origin of the recovered DNA (seed coat, embryo, or endosperm) has not been directly verified, and no published grape pip study reviewed here reported allele-ratio evidence for the contributing tissue (see section 1 of this README and decision point 1 in docs/WORKFLOW.md).

Wood, fruit residues, and herbarium sheets (resource; extraction methods in section 3) supply secondary subsampled tissues from waterlogged wood, fruit remains, and historical herbarium leaves or pips, each with distinct inhibitor and damage profiles. Herbarium sheets often carry a known collection year that provides a dating prior, though mercuric chloride treatments damage DNA.

Le et al. 2026 (paper on seed tissue ploidy, [doi:10.1111/1755-0998.70210](https://doi.org/10.1111/1755-0998.70210)) compared embryo and leaf DNA from herbarium specimens, with an introduction summarising seed-coat (2n, maternal), endosperm (3n), and embryo (2n) ploidy. The work studies rice and wild barley, not grape, and is cited strictly for this general tissue genetics.

<a id="section-2"></a>
## 2. Clean-room and contamination control

<!-- PROSE:SECTION:A02 -->
Work in a dedicated pre-PCR space with a unidirectional workflow and sequenced negative controls. A wine or grape laboratory carries a high contamination risk from modern cultivar DNA.
<!-- /PROSE:SECTION:A02 -->

This section groups eight entries into two clusters: ordered laboratory practice (dedicated pre-PCR aDNA laboratory, followed by extraction and library blanks) and six complementary lab-practice references (Cooper and Poinar 2000 on authenticity criteria, Gilbert et al. 2005 on authenticity critique, Llamas et al. 2017 on contamination control, Fulton and Shapiro 2019 and Knapp et al. 2012 on lab setup, and Korlević et al. 2015 on bleach pretreatment).

Dedicated pre-PCR aDNA laboratory (protocol; standard aDNA practice summarised for plant aDNA in Latorre et al. 2020, [doi:10.1002/cppb.20121](https://doi.org/10.1002/cppb.20121)) requires running all extraction and library setup inside a physically separated pre-amplification space, using PPE, bleach or equivalent cleaning, and a unidirectional workflow so that incoming samples yield controlled extracts.

Extraction and library blanks (protocol; standard aDNA practice) carry blank reactions through every batch and sequence the resulting blank libraries to obtain contamination metrics. Because modern cultivar DNA in a grape-wine laboratory or viticulture institute can mimic a genuine ancient match, treat any unexpected clone match with extra contamination checks.

Six core references (all papers) define these clean-room standards. Cooper and Poinar 2000 ([doi:10.1126/science.289.5482.1139b](https://doi.org/10.1126/science.289.5482.1139b)) laid out the classic authenticity criteria for aDNA work, which Gilbert et al. 2005 ([doi:10.1016/j.tree.2005.07.005](https://doi.org/10.1016/j.tree.2005.07.005)) critiqued and refined. Llamas et al. 2017 ([doi:10.1080/20548923.2016.1258824](https://doi.org/10.1080/20548923.2016.1258824)) covers field-to-lab contamination control; written for human aDNA, its laboratory rules still transfer to plant material. For facility design and daily operation, Fulton and Shapiro 2019 ([doi:10.1007/978-1-4939-9176-1_1](https://doi.org/10.1007/978-1-4939-9176-1_1)) details how to set up and run a dedicated aDNA clean laboratory, and Knapp et al. 2012 ([doi:10.1016/j.aanat.2011.03.008](https://doi.org/10.1016/j.aanat.2011.03.008)) outlines practical laboratory design and workflow. On surface decontamination, Korlević et al. 2015 ([doi:10.2144/000114320](https://doi.org/10.2144/000114320)) describes bleach and pre-digestion pretreatment to reduce surface contamination; because it was tested on bone, plant use needs direct testing.

<a id="section-3"></a>
## 3. Extraction protocols

<!-- PROSE:SECTION:A03 -->
PTB-DTT plus silica extraction is the baseline for aged or archaeological plant remains; benchmark it against the 2025 grape-pip S-PDE protocol instead of adopting a single method uncritically.
<!-- /PROSE:SECTION:A03 -->

Extraction entries divide into three clusters: inhibitor-rich grape pips (alternatives: S-PDE extraction on archaeological grape pips by Bolognesi et al. 2025), silica and cross-link methods (alternatives: Dabney silica binding for ultra-short DNA, PTB-DTT plant extraction by Gutaker and Latorre, and Wales and Kistler on plant-remains extraction), and two complementary extraction references (Wales et al. 2014 on archaeobotanical extraction and Rohland et al. 2018 on silica extraction).

S-PDE extraction on archaeological grape pips (Bolognesi et al. 2025, 2025 protocol, [doi:10.1038/s41598-025-21743-7](https://doi.org/10.1038/s41598-025-21743-7)) pairs soil-optimised extraction with aDNA silica binding to convert archaeological grape pips into sequencing libraries. Across two archaeological contexts, S-PDE yielded a higher library-success rate than CTAB or DNeasy, subject to unequal sample sizes (n = 8 each for CTAB and DNeasy versus n = 30 for S-PDE in the Fig. 2 legend). The fourth method, phenol-chloroform, produced no detectable DNA in any of eight extracts in their hands, so the trial was not a direct comparison with earlier phenol-chloroform grape-pip protocols that worked elsewhere.

Dabney silica binding for ultra-short DNA (2013 protocol, [doi:10.1073/pnas.1314445110](https://doi.org/10.1073/pnas.1314445110)) applies a silica binding buffer tuned to retain very short fragments when purifying lysates into short-fragment DNA extracts. The paper demonstrates the protocol on a cave bear mitogenome, while the binding buffer itself has become standard across ancient plant remains.

PTB-DTT plant extraction (Gutaker et al. 2017, protocol, [doi:10.2144/000114517](https://doi.org/10.2144/000114517); protocol compilation in Latorre et al. 2020, doi:10.1002/cppb.20121) uses PTB and DTT to release DNA from cross-links in herbarium or archaeological tissue before silica binding. Latorre et al. 2020 recommend this approach for old herbarium specimens and archaeological remains, and Marinček et al. 2022 (doi:10.1002/aps3.11477) found PTB-DTT performed better than a standard kit on old herbarium specimens while a kit can suffice for young sheets.

Wales and Kistler plant-remains extraction (2019 Methods in Molecular Biology chapter, protocol, [doi:10.1007/978-1-4939-9176-1_6](https://doi.org/10.1007/978-1-4939-9176-1_6)) covers extracting ancient DNA from plant remains into purified extracts, including SDS versus CTAB trade-offs and updating the earlier Kistler 2012 chapter (doi:10.1007/978-1-61779-516-9_10). A separate entry below covers Wales et al. 2014 (doi:10.1371/journal.pone.0086827), where SDS often outperformed CTAB on non-charred (mainly desiccated) archaeobotanical remains with no charred material tested.

Two complementary extraction papers back these protocols. Wales et al. 2014 ([doi:10.1371/journal.pone.0086827](https://doi.org/10.1371/journal.pone.0086827)) benchmarked extraction methods on non-carbonised archaeobotanical remains including grape seeds, a workflow adopted by Cohen et al. 2023; Bolognesi 2025 recounts that an SDS / proteinase K / DTT plus phenol-chloroform protocol outperformed alternatives in that earlier work, though the 2014 material was primarily desiccated and not charred, so results do not automatically transfer to charred pips. Rohland et al. 2018 ([doi:10.1038/s41596-018-0050-5](https://doi.org/10.1038/s41596-018-0050-5)) presents an updated silica extraction protocol for bones, teeth, and sediments that underlies many later plant adaptations.

<a id="section-4"></a>
## 4. Library preparation

<!-- PROSE:SECTION:A04 -->
Select a double-stranded or single-stranded library protocol and register the UDG treatment (none, half, or full) in advance, as expected damage profiles depend on this choice (see section 9). Full UDG treatment does not remove thymines resulting from the deamination of methylated plant cytosines in CG, CHG, or CHH contexts.
<!-- /PROSE:SECTION:A04 -->

![Key steps of three ancient DNA library preparation methods: BEST (double-stranded), ssDNA2.0 (single-stranded) and the Santa Cruz Reaction.](figures/verified_20261224/S14_library2021_fig1_library_prep_methods.png)

*Key steps of three ancient DNA library preparation methods: BEST (double-stranded), ssDNA2.0 (single-stranded) and the Santa Cruz Reaction.* Kapp JD, Green RE, Shapiro B (2021). *Journal of Heredity* 112, Fig. 1. [doi:10.1093/jhered/esab012](https://doi.org/10.1093/jhered/esab012) (PMC8141684). Licence: CC BY 4.0; cropped from the published figure, content otherwise unchanged.

This section spans five clusters: damage treatment (alternatives: partial UDG or UDG-half), double-stranded libraries (alternatives: Meyer and Kircher double-stranded library), single-stranded libraries (alternatives: Gansauge single-stranded library ssDNA2 and later automated versions, Santa Cruz reaction), key damage-treatment references (complementary: Briggs et al. 2010 USER/UDG), and key library references (complementary: Carøe et al. 2018 single-tube library, Wales et al. 2015 ss versus ds libraries).

Partial UDG (UDG-half) treatment (Rohland et al. 2015, protocol, [doi:10.1098/rstb.2013.0624](https://doi.org/10.1098/rstb.2013.0624)) treats extracts or pre-library DNA to yield UDG-half DNA, removing most internal uracils while leaving terminal damage intact for authentication. Choose UDG-half, full UDG, or no UDG in advance: omitting UDG keeps more damage for authentication but complicates transition sites, whereas full UDG is cleaner for genotyping at the cost of weaker damage evidence.

Meyer and Kircher double-stranded library (2010 protocol, [doi:10.1101/pdb.prot5448](https://doi.org/10.1101/pdb.prot5448)) converts extracts into classic blunt-end dsDNA libraries with single or dual indexing. Pair it with unique dual indexes (Kircher et al. 2012, doi:10.1093/nar/gkr771); the existing repository notes describe a dsDNA batch.

Gansauge single-stranded library (ssDNA2 and later automated versions, protocol across 2013, 2017, and 2020 papers, [doi:10.1038/s41596-020-0338-0](https://doi.org/10.1038/s41596-020-0338-0)) converts extracts into ssDNA libraries, recovering molecules with single-strand breaks or blocked ends and often performing better when endogenous content is low. The method spans the 2013 Nature Protocols paper (doi:10.1038/nprot.2013.038), the 2017 NAR paper (doi:10.1093/nar/gkx033), and the 2020 Nature Protocols update (doi:10.1038/s41596-020-0338-0).

Santa Cruz reaction (SCR, Kapp et al. 2021, protocol, [doi:10.1093/jhered/esab012](https://doi.org/10.1093/jhered/esab012)) is a faster ssDNA library method from DNA extracts used widely across aDNA labs. A 2025 protocols.io update appeared in search results but is not treated here as a substitute for the paper.

Three reference papers complete this section. Briggs et al. 2010 ([doi:10.1093/nar/gkp1163](https://doi.org/10.1093/nar/gkp1163)) describes full UDG plus endonuclease VIII (USER) treatment of aDNA libraries. Carøe et al. 2018 ([doi:10.1111/2041-210x.12871](https://doi.org/10.1111/2041-210x.12871)) introduced the blunt-end single-tube (BEST) double-stranded library, cited by Cohen et al. 2023 for part of their libraries. Wales et al. 2015 ([doi:10.2144/000114364](https://doi.org/10.2144/000114364)) compared single-stranded and double-stranded library preparation directly on aDNA extracts.

<a id="section-5"></a>
## 5. Capture versus shotgun

<!-- PROSE:SECTION:A05 -->
Shallow shotgun sequencing screens a library first; deeper shotgun sequencing or in-solution capture can then increase coverage. Published grape-pip capture targeted roughly 10,000 SNPs (10,207) selected from the 18K grape array (Laucou et al. 2018), not the full 18k site set. Organelle reads can inform genus-level assignment, subject to the caveats noted in the plastid entry.
<!-- /PROSE:SECTION:A05 -->

![Principle of hybridisation capture: labelled probes bind target DNA fragments, which are then pulled down and sequenced.](figures/verified_20261224/S06_capture2021_fig1_hybridisation_capture_schematic.png)

*Principle of hybridisation capture: labelled probes bind target DNA fragments, which are then pulled down and sequenced.* Armbrecht L et al. (2021). *Scientific Reports* 11, Fig. 1. [doi:10.1038/s41598-021-82578-6](https://doi.org/10.1038/s41598-021-82578-6) (PMC7864908). Licence: CC BY 4.0; cropped from the published figure, content otherwise unchanged.

Eight entries fall into three clusters: competing enrichment strategies (alternatives: in-solution target enrichment via myBaits or similar, and shallow shotgun screening then deeper shotgun), complementary organelle diagnostics (plastid, mitochondrion and rDNA as authentication and species ID; organelle-to-nuclear read ratio), and four complementary capture references (Maricic et al. 2010 homemade capture, Carpenter et al. 2013 whole-genome capture, Cruz-Dávalos et al. 2017 capture conditions, and Laucou et al. 2018 10K grape SNP panel).

In-solution target enrichment (myBaits / similar, protocol, [doi:10.1038/s41477-019-0437-5](https://doi.org/10.1038/s41477-019-0437-5)) hybridises sequencing libraries against a grape SNP bait set to produce enriched libraries. Ramos-Madrigal et al. 2019 and later grape studies targeted about 10,000 SNPs (10,207 sites selected from the 18K grape array of Laucou et al. 2018, 10.1371/journal.pone.0192540); do not call this capture panel an 18k-site panel. The kit version is not pinned here ([待确认] kit version). Cohen 2023 reports capturing this set with myBaits protocol version 3.0, which reflects Cohen's description [待确认] (against Ramos-Madrigal 2019 Methods), and the kit version in general remains [待确认].

Shallow shotgun screening then deeper shotgun (idea; standard palaeogenomics practice) starts with shallow sequencing of libraries to generate screening metrics, then sequences deeper only those libraries with usable endogenous content and authentic damage. This works well when fragments are very short or when a bait design would miss variation.

Plastid, mitochondrion, and rDNA as authentication and species ID (idea; standard plant aDNA practice) uses library reads to measure organelle coverage and support authentication and genus-level species ID. Although *Vitis* plastids are essentially maternally inherited, sequence differences among *Vitis* species are small and chloroplast capture can occur, so plastid data are not enough for within-genus species or cultivar identification. Heteroplasmy-like patterns often come from nuclear plastid or mitochondrial insertions (NUPT, NUMT) and from plastid-derived tracts in the mitochondrial genome. Use organelle-to-nuclear read ratios only as a secondary preservation or authenticity indicator, and compete-map to limit NUPT/NUMT confusion (see also grapevine-plastid).

Organelle-to-nuclear read ratio (idea) compares plastid and mitochondrial read counts against nuclear counts from a BAM file, benchmarked to a modern grape baseline as a secondary preservation or authenticity indicator. Because nuclear plastid insertions (NUPT) interfere with these ratios, apply competitive mapping.

Four capture references (all papers) support these workflows. Maricic et al. 2010 ([doi:10.1371/journal.pone.0014004](https://doi.org/10.1371/journal.pone.0014004)) describes low-cost homemade capture baits for multiplexed aDNA libraries, and Carpenter et al. 2013 ([doi:10.1016/j.ajhg.2013.10.002](https://doi.org/10.1016/j.ajhg.2013.10.002)) introduced whole-genome in-solution capture (WISC) to raise endogenous content. Cruz-Dávalos et al. 2017 ([doi:10.1111/1755-0998.12595](https://doi.org/10.1111/1755-0998.12595)) tested in-solution capture conditions across temperature, bait setup, and capture rounds. Laucou et al. 2018 ([doi:10.1371/journal.pone.0192540](https://doi.org/10.1371/journal.pone.0192540)) published the 10K grape SNP set (783 genotypes, 10,207 SNPs from an 18K array) used for pip capture.

<a id="section-6"></a>
## 6. Sequencing

<!-- PROSE:SECTION:A06 -->
Use unique dual indexes with short-insert paired-end sequencing. Record the instrument actually used; do not invent a default machine.
<!-- /PROSE:SECTION:A06 -->

This section contains a single ordered sequencing-practice protocol: unique dual indexing and short-insert PE sequencing.

Unique dual indexing and short-insert PE sequencing (protocol; Kircher et al. 2012, [doi:10.1093/nar/gkr771](https://doi.org/10.1093/nar/gkr771), plus current Illumina practice, with instrument versions unpinned) turns indexed libraries into FASTQ reads while limiting index hopping. Paired-end 75 or 100 bp reads usually cover typical aDNA insert lengths. Demultiplex conservatively, and record the exact instrument model used without inventing a preferred machine.

<a id="section-7"></a>
## 7. Preprocessing

<!-- PROSE:SECTION:A07 -->
Trim adapters and merge (collapse) overlapping short inserts. Because the grape genome is repetitive and highly heterozygous, the default minimum collapsed length is 30 bp; 25 bp is reserved strictly for sensitivity analyses.
<!-- /PROSE:SECTION:A07 -->

Four tools split into two clusters: adapter trimming and collapsing (alternatives: AdapterRemoval, Cutadapt, leeHom) and complexity and QC (complementary: preseq).

[AdapterRemoval](https://github.com/MikkelSchubert/adapterremoval) (tool, v3.0.2, released 2026-08-20, checked on GitHub `MikkelSchubert/adapterremoval` and Bioconda on 2026-11-14 CST; [doi:10.1186/s13104-016-1900-2](https://doi.org/10.1186/s13104-016-1900-2)) takes paired FASTQ files, trims adapters, collapses overlapping pairs, and filters by minimum length to write collapsed and singleton FASTQ outputs. It is the default in the existing repository notes, which run `--trimqualities --minquality 2 --trimns --minlength 25 --collapse` (and `--minlength 30` for the dsDNA batch). The linked DOI covers AdapterRemoval v2 (Schubert 2016) while the catalogue tracks the newest 3.0.2 line, so re-check flags when moving from v2 to v3. The first AdapterRemoval paper (Lindgreen 2012, 10.1186/1756-0500-5-337) is not listed as a second tool entry.

[Cutadapt](https://github.com/marcelm/cutadapt) (tool, v5.2 on Bioconda/PyPI; GitHub tags are stale at v4.0) trims adapters from FASTQ inputs into trimmed FASTQ outputs. It is usable for general trimming, though aDNA pipelines more often choose AdapterRemoval or leeHom for native read-pair collapsing.

[leeHom](https://github.com/grenaud/leeHom) (tool, v1.2.18, GitHub `grenaud/leeHom` and Bioconda, 2026-11-14 CST; method paper [doi:10.1093/nar/gku699](https://doi.org/10.1093/nar/gku699)) runs Bayesian adapter trimming and merging on paired FASTQ files to produce merged FASTQ output, offering an alternative used in some aDNA pipelines.

[preseq](https://github.com/smithlabcode/preseq) (tool, v3.2.0, GitHub `smithlabcode/preseq` and Bioconda, 2026-11-14 CST) generates library-complexity curves from BAM files or reads and is used inside `nf-core/eager` to decide whether deeper sequencing is worthwhile.

<a id="section-8"></a>
## 8. Mapping

<!-- PROSE:SECTION:A08 -->
Default alignment uses `bwa aln` with the seed disabled. Document each parameter and its source separately, and quote existing repository scripts verbatim. For collapsed reads, DeDup is the default duplicate marker. See the workflow for the distinction between Schubert 2012 and ancient-human mapping parameters.
<!-- /PROSE:SECTION:A08 -->

![Precision and recall of different mapping strategies in DNAharvester on simulated samples.](figures/verified_20261224/dnaharvester2026_fig3_mapping_precision_recall.png)

*Precision and recall of different mapping strategies in DNAharvester on simulated samples.* Sharif MB, Kutschera VE, Oskolkov N et al. (2026). DNAharvester: a nextflow pipeline for analysing highly degraded DNA from ancient and historical specimens. *Bioinformatics* 42, Fig. 3. [doi:10.1093/bioinformatics/btag782](https://doi.org/10.1093/bioinformatics/btag782). Licence: CC BY 4.0; reproduced unchanged.

Fourteen entries here span seven clusters. Tool clusters cover competitive mapping and composition (complementary: FastQ Screen, Kraken2, MALT, HOPS), graph mapping for ancient seeds (complementary: vg Giraffe), post-mapping filters (in order: samtools + Picard MarkDuplicates or DeDup), short aDNA alignment alternatives (CircularMapper, bowtie2), and the default short aDNA alignment route (bwa aln with disabled seeding). Literature clusters cover key mapping references (complementary: Oliva et al. 2021 mapping benchmark, Schubert et al. 2012 bwa aln parameters) and reference bias (complementary: Dolenz et al. 2024, Günther and Nettelblad 2019, Martiniano et al. 2020 graph mapping).

[FastQ Screen](https://github.com/StevenWingett/FastQ-Screen) (tool, v0.16.0, GitHub `StevenWingett/FastQ-Screen` and Bioconda, 2026-11-14 CST) screens FASTQ reads against multiple references (grape, human, microbes, and other plants) to write composition tables that catch swaps and contamination. Competitive mapping against several *Vitis* references or a graph is the natural next step (project 20).

[Kraken2](https://github.com/DerrickWood/kraken2) (tool, v2.17.2, latest stable on Bioconda; GitHub also carries v2.18.0-RC2 from 2026-11-06, not used as the catalogue version) estimates taxonomic composition from FASTQ files or unmapped BAMs and outputs a taxonomic report.

[MALT](https://github.com/husonlab/malt) (tool, v0.5.2, GitHub `husonlab/malt` and Bioconda, 2026-11-14 CST) performs alignment-based metagenomic binning inside `nf-core/eager`, taking reads and a MALT database to output rma files and taxon tables.

[HOPS](https://github.com/rhuebler/HOPS) (tool, v0.35, GitHub `rhuebler/HOPS` release 0.35 checked 2026-11-14 CST, with Bioconda reported in the methods review; [doi:10.1186/s13059-019-1903-0](https://doi.org/10.1186/s13059-019-1903-0)) combines MALT and MaltExtract for damage-aware screening of microbes from reads and a MALT database, producing a taxon list and damage statistics. On grape pips, use it for microbial or pathogen composition, not for authenticating endogenous grape DNA.

[vg Giraffe](https://github.com/vgteam/vg) (tool, v1.78.0; see vitis-popgen section 11 and AM17) maps FASTQ reads to a *Vitis* pangenome graph to generate GAM/BAM and VCF outputs, allowing allele-balance comparisons against linear mapping (project 20). Test the setup on downsampled modern grapes before ancient seeds.

[samtools](https://github.com/samtools/samtools) + Picard MarkDuplicates or DeDup (tool; recorded versions samtools 1.25, Picard 3.5.0, DeDup 0.12.9, checked 2026-11-14 CST; [doi:10.1093/gigascience/giab008](https://doi.org/10.1093/gigascience/giab008)) handles post-mapping SAM/BAM filtering and deduplication, outputting deduplicated BAMs and flagstat summaries. For collapsed single-end aDNA reads, DeDup is the default duplicate marker because it uses both endpoints, whereas Picard MarkDuplicates checks only the 5-prime coordinate and can over-remove reads. Keep MarkDuplicates as a comparison, and state the reason whenever the other tool is used.

[CircularMapper](https://github.com/apeltzer/CircularMapper) (tool, v1.93.5, GitHub `apeltzer/CircularMapper` and Bioconda, 2026-11-14 CST) maps FASTQ reads against circular organelle FASTA references (plastid, mitochondrion) into BAM files. It complements nuclear `bwa aln` alignment and does not replace it.

[bowtie2](https://github.com/BenLangmead/bowtie2) (tool, v2.5.5, GitHub `BenLangmead/bowtie2` and Bioconda, 2026-11-14 CST) is an alternative local aligner offered by `nf-core/eager`, mapping FASTQ reads against a reference to output BAM files. It is not the default in the existing repository scripts; use it only if a comparison against `bwa aln` is pre-registered.

[bwa aln (disabled seeding)](https://github.com/lh3/bwa) (tool, v0.7.19, GitHub `lh3/bwa` and Bioconda, 2026-11-14 CST; [doi:10.1186/1471-2164-13-178](https://doi.org/10.1186/1471-2164-13-178)) is the default short-read aligner for damaged aDNA, aligning collapsed FASTQ reads to a reference FASTA to write BAM files. Document each parameter and its source separately without mixing script values and literature values. Checked against Schubert et al. 2012 (10.1186/1471-2164-13-178), `-l 1024` disables the seed on Illumina data while keeping the default `-n` 0.04; the Helicos setting in that paper is `-l 1024 -i 0 -o 2 -n 0.03`, not the Illumina setting. The combination `-n 0.01 -o 2` is common in ancient human studies (often paired with `-l 16500`) and is cited by Dolenz et al. 2024 as coming from Green et al. 2010, though the original source remains [待确认]. For a benchmark of parameterised BWA-aln, BWA-mem, and NovoAlign on simulated human reads, see Oliva et al. 2021 below, which does not establish a single preferred aligner.

Two mapping reference papers support these settings. Oliva et al. 2021 ([doi:10.1093/bib/bbab076](https://doi.org/10.1093/bib/bbab076)) benchmarked 30 aDNA mapping strategies on simulated human reads, finding that specific BWA-aln, BWA-mem, and NovoAlign settings delivered high precision and low reference bias, especially after MAPQ filtering, while unbiased NovoAlign required an IUPAC reference. Schubert et al. 2012 ([doi:10.1186/1471-2164-13-178](https://doi.org/10.1186/1471-2164-13-178); restated here as a source note for the DOI already carried on the `bwa aln` entry) is the source for disabling seeding with `-l 1024` on Illumina data, as distinct from its Helicos command line (see the `bwa aln` entry for what the paper did and did not show).

Three papers focus on reference bias. Dolenz et al. 2024 (*Unravelling reference bias in ancient DNA datasets*, Crossref issued 2024-07-01, EuropePMC PMID 38960861, [doi:10.1093/bioinformatics/btae436](https://doi.org/10.1093/bioinformatics/btae436)) assesses reference bias in ancient DNA datasets across mappers and MAPQ thresholds using test sets that include plant (maize) examples, useful when mapping pips to PN40024. Günther and Nettelblad 2019 ([doi:10.1371/journal.pgen.1008302](https://doi.org/10.1371/journal.pgen.1008302)) examines reference bias in low-coverage aDNA, likewise relevant when mapping pips to PN40024. Martiniano et al. 2020 ([doi:10.1186/s13059-020-02160-7](https://doi.org/10.1186/s13059-020-02160-7)) tests graph-genome mapping to reduce reference bias in aDNA.

<a id="section-9"></a>
## 9. Damage authentication

<!-- PROSE:SECTION:A09 -->
Damage profiles authenticate ancient DNA and determine how residual damage is handled prior to genotyping. Establish the expected pattern from the library type and UDG treatment first: double-stranded libraries typically exhibit C-to-T substitutions at the 5-prime end and G-to-A at the 3-prime end, single-stranded libraries exhibit C-to-T at both ends, and UDG-half treatment typically leaves residual damage in the terminal one or two bases.
<!-- /PROSE:SECTION:A09 -->

![Hydrolytic deamination of cytosine to uracil, the chemical basis of the C-to-T damage at the ends of ancient DNA fragments.](figures/verified_20261224/S19_commons_cytosine_deamination_to_uracil.png)

*Hydrolytic deamination of cytosine to uracil, the chemical basis of the C-to-T damage at the ends of ancient DNA fragments.* Yikrazuul. [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:DesaminierungCtoU.png). Licence: Public domain; reproduced unchanged.

![Damage profile at the 5' ends of ancient DNA reads: frequency of substitutions by distance from the read end.](figures/verified_20261224/G05_M056_adna_5p_damage_profile_PMC13283477_figA2.png)

*Damage profile at the 5' ends of ancient DNA reads: frequency of substitutions by distance from the read end.* Kazanskii M, Golikova M, Kasianov A et al. (2026). *Biology Methods & Protocols*, Fig. A2. [doi:10.1093/biomethods/bpag028](https://doi.org/10.1093/biomethods/bpag028) (PMC13283477). Licence: CC BY 4.0; converted from WebP to PNG, content unchanged.

![Assessing minimum read-length thresholds in ancient genomic datasets aligned with BWA-aln: AMBER plots for mammoth, maize, human and horse, with mismatch and fragment-length distributions for simulated data.](figures/verified_20261224/refbias2024_fig1_amber_min_read_length.png)

*Assessing minimum read-length thresholds in ancient genomic datasets aligned with BWA-aln: AMBER plots for mammoth, maize, human and horse, with mismatch and fragment-length distributions for simulated data.* Dolenz S, van der Valk T, Jin C et al. (2024). Unravelling reference bias in ancient DNA datasets. *Bioinformatics* 40, Fig. 1. [doi:10.1093/bioinformatics/btae436](https://doi.org/10.1093/bioinformatics/btae436). Licence: CC BY 4.0; reproduced unchanged.

Eight entries here span four clusters: damage profiles (alternatives: DamageProfiler, mapDamage2), damage-read filters (complementary: PMDtools, pyDamage), damage-read handling in order after profiling (bamUtil trimBam, damage pattern by library type and UDG), and two complementary damage-profile references (Briggs et al. 2007 on damage patterns, Sawyer et al. 2012 on damage versus age).

[DamageProfiler](https://github.com/Integrative-Transcriptomics/DamageProfiler) (tool, v1.1, GitHub `Integrative-Transcriptomics/DamageProfiler` and Bioconda, 2026-11-14 CST; [doi:10.1093/bioinformatics/btab190](https://doi.org/10.1093/bioinformatics/btab190)) computes damage plots and tables from a BAM and reference faster than mapDamage2 and is the alternative used in `nf-core/eager`. The last tagged release remains 1.1 (2020), which is still the current Bioconda package.

[mapDamage2](https://github.com/ginolhac/mapDamage) (tool, v2.2.3, GitHub `ginolhac/mapDamage` and Bioconda, 2026-11-14 CST; also AM17; [doi:10.1093/bioinformatics/btt193](https://doi.org/10.1093/bioinformatics/btt193)) generates misincorporation plots and optional rescaled BAMs from a BAM and reference, and is the default damage and fragmentation profiler in AM17 and in `scripts/run_mapdamage.sh`. The existing wrapper runs `mapDamage -i BAM -r REF -d OUT --merge-reference-sequences`; keep that invocation unless a newer flag set is re-validated. Cite it alongside the original mapDamage paper (Ginolhac et al. 2011, 10.1093/bioinformatics/btr347) when reporting damage plots. Because `--rescale` can downweight likely damaged bases as an alternative to hard trimming, compare both options on downsampled data.

[PMDtools](https://github.com/pontussk/PMDtools) (tool, v0.60, GitHub `pontussk/PMDtools` and Bioconda, 2026-11-14 CST; Skoglund et al. 2014, [doi:10.1073/pnas.1318934111](https://doi.org/10.1073/pnas.1318934111)) scores and filters BAM reads by post-mortem damage, outputting a PMD-filtered BAM and read scores to separate endogenous molecules from modern-like reads.

[pyDamage](https://github.com/maxibor/pydamage) (tool, v1.0, GitHub `maxibor/pydamage` and Bioconda/PyPI, 2026-11-14 CST; [doi:10.7717/peerj.11845](https://doi.org/10.7717/peerj.11845)) estimates per-contig damage from a BAM, useful when many references are involved (metagenomes or competitive mapping).

[bamUtil trimBam](https://github.com/statgen/bamUtil) (tool, v1.0.15, GitHub `statgen/bamUtil` release v1.0.15 checked 2026-11-14 CST; method DOI [待确认]) trims N bases from each read end in a BAM according to library type and UDG treatment (for example, 2 nt per end after UDG-half) to produce a trimmed BAM before pseudo-haploid calling. It is the default terminal-trim tool named in the methods review.

Damage pattern by library type and UDG (idea) translates observed damage profiles into a concrete trim or filter plan before interpreting mapDamage plots: double-stranded libraries show C-to-T at the 5-prime end and G-to-A at the 3-prime end; single-stranded libraries show C-to-T at both ends; UDG-half leaves residual damage mostly in the last 1-2 terminal bases; and full UDG removes most of that signal while leaving T from deamination of methylated plant cytosines in CG, CHG, and CHH contexts.

Two classic papers define damage interpretation. Briggs et al. 2007 ([doi:10.1073/pnas.0704665104](https://doi.org/10.1073/pnas.0704665104)) defined the terminal C-to-T substitution pattern used for authentication, and Sawyer et al. 2012 ([doi:10.1371/journal.pone.0034131](https://doi.org/10.1371/journal.pone.0034131)) examined damage and fragment length versus age, showing that post-mortem damage is not a simple molecular clock.

<a id="section-10"></a>
## 10. Contamination estimation

<!-- PROSE:SECTION:A10 -->
Prioritise plant-appropriate contamination checks: sequenced blanks, taxonomic composition, and comparison of results before and after PMD filtering. AuthentiCT applies solely to single-stranded libraries, while hapCon and other male-X methods do not apply to grape. Unusual heterozygosity or allele ratios in a pip can also stem from a maternal-plus-embryo or endosperm-containing tissue mixture, not contamination alone. Allele ratios alone cannot distinguish a tissue mixture from present-day contamination, nor can they identify which component is maternal. The primary evidence separating tissue mixing from modern contamination comes from damage-stratified reads and fragment-length distributions; a parent-offspring test can only exclude an unrelated source (see the section 13 concept and the workflow).
<!-- /PROSE:SECTION:A10 -->

![BADGER benchmark: performance of relatedness methods as modern human contamination rises, with confusion matrices at 5% contamination.](figures/verified_20261224/badger2026_fig5_relatedness_contamination.png)

*BADGER benchmark: performance of relatedness methods as modern human contamination rises, with confusion matrices at 5% contamination.* Lefeuvre M, Marsolier J, Bon C et al. (2026). Evaluating the performance of ancient DNA genetic relatedness estimation methods using high-fidelity pedigree simulations. *Genome Biology* 27, Fig. 5. [doi:10.1186/s13059-026-04016-y](https://doi.org/10.1186/s13059-026-04016-y). Licence: CC BY 4.0; reproduced unchanged.

Five entries split into two clusters: model-based tools with caveats (alternatives: AuthentiCT, hapCon, schmutzi) and plant-appropriate checks (complementary: blanks, species composition and excess heterozygosity; PMD-filter drift check).

[AuthentiCT](https://github.com/StephanePeyregne/AuthentiCT) (tool, v1.0.1, GitHub `StephanePeyregne/AuthentiCT` tag and release v1.0.1 from 2023-03-10 checked 2026-11-14 CST; [doi:10.1186/s13059-020-02123-y](https://doi.org/10.1186/s13059-020-02123-y)) estimates present-day contamination fraction from BAM files or damage patterns in any species with a reference, restricted strictly to single-stranded libraries. Per the official README, do not run it on UDG-treated data or after PMD filtering, and do not apply it to the default double-stranded branch of this workflow; the GitHub repository (`https://github.com/StephanePeyregne/AuthentiCT`) is live, not a 404.

[hapCon](https://github.com/hringbauer/hapROH) (tool, version [待确认], Huang et al. 2022 paper verified and software tag not checked; [doi:10.1093/bioinformatics/btac390](https://doi.org/10.1093/bioinformatics/btac390)) estimates human contamination from haploid calls and a reference panel using a hemizygous male X chromosome (Huang and Ringbauer 2022). Because grape lacks such a chromosome, hapCon cannot be tested into applicability and stays here strictly as a warning against misuse, like schmutzi.

[schmutzi](https://github.com/grenaud/schmutzi) (tool, v1.5.7, GitHub `grenaud/schmutzi` and Bioconda, 2026-11-14 CST; [doi:10.1186/s13059-015-0776-0](https://doi.org/10.1186/s13059-015-0776-0)) estimates mitochondrial contamination from mtDNA BAMs and was written for human mtDNA, not as a grape nuclear contamination tool. Grape use would require validation; this entry is retained to prevent uncritical reuse on nuclear grape data.

Blanks, species composition, and excess heterozygosity (idea; methods practice with no single software DOI) combine BAM alignments and sequenced blanks to inform QC decisions through blank checks, competitive mapping, species composition, and excess heterozygosity. Because a maternal-plus-embryo tissue mixture can also shift allele ratios away from 0.5 and mimic contamination, treat tissue mixing and present-day DNA contamination as competing explanations whenever allele ratios or heterozygosity look unusual; allele ratios alone cannot separate the two (see the pre-registered two-genotype mixture test in section 13).

PMD-filter drift check (idea, using [PMDtools](https://github.com/pontussk/PMDtools), [doi:10.1073/pnas.1318934111](https://doi.org/10.1073/pnas.1318934111)) compares PCA projections and f4 statistics from a BAM before and after PMDtools filtering. A clear shift indicates modern grape DNA contamination, giving a practical plant check where hapCon does not apply.

<a id="section-11"></a>
## 11. Low-coverage genotyping and imputation

<!-- PROSE:SECTION:A11 -->
Begin with genotype likelihoods or pseudo-haploid calls. A pseudo-haploid call randomly samples one read per site; while unbiased toward either allele, it discards within-individual heterozygosity and must not be used as a direct heterozygosity estimate. At low coverage, majority-rule calling at heterozygous sites introduces bias; rely on random read draws or genotype likelihoods instead, which is especially critical in highly heterozygous grape compared with human data. Apply GLIMPSE2 only after a pre-registered accuracy benchmark on modern samples downsampled to ancient depths. For single-stranded libraries, run pileupCaller with `--singleStrandMode`.
<!-- /PROSE:SECTION:A11 -->

![Effect of two genotype callers on imputation of ancient genomes: PCA of present-day genomes with projections of seven ancient individuals, separating concordant imputations from ATLAS- and bcftools-discordant ones.](figures/verified_20261224/imputation2024_fig2_pca_genotype_callers.png)

*Effect of two genotype callers on imputation of ancient genomes: PCA of present-day genomes with projections of seven ancient individuals, separating concordant imputations from ATLAS- and bcftools-discordant ones.* Garrido Marques A, Rubinacci S, Malaspinas AS et al. (2024). Assessing the impact of post-mortem damage and contamination on imputation performance in ancient DNA. *Scientific Reports* 14, Fig. 2. [doi:10.1038/s41598-024-56584-3](https://doi.org/10.1038/s41598-024-56584-3). Licence: CC BY 4.0; reproduced unchanged.

Four tools fall into two clusters: imputation after a modern-downsample test (alternatives: GLIMPSE2) and low-coverage calling (alternatives: ANGSD haploid calls and genotype likelihoods, ATLAS, sequenceTools pileupCaller).

[GLIMPSE2](https://github.com/odelaneau/GLIMPSE) (tool, v2.0.0, GitHub `odelaneau/GLIMPSE` latest stable tag v2.0.0 checked 2026-11-14 CST; [doi:10.1038/s41588-023-01438-3](https://doi.org/10.1038/s41588-023-01438-3)) imputes low-coverage BAMs or genotype likelihoods against a modern haplotype panel to output an imputed VCF. Apply it to ancient grape genomes only after measuring accuracy on modern grapes downsampled to the same ancient depths (AM17, project 20). GitHub v2.0.1 is marked pre-release (checked 2026-11-14 CST) and excluded from the catalogue version even though Bioconda `glimpse-bio` may list 2.0.1, consistent with pinning only stable releases.

[ANGSD](https://github.com/ANGSD/angsd) haploid calls and genotype likelihoods (tool, v0.940; see vitis-popgen section 2; [doi:10.1186/s12859-014-0356-4](https://doi.org/10.1186/s12859-014-0356-4)) is the preferred likelihood route from a BAM and sites list, outputting random haploid draws or genotype likelihoods for population structure without forcing diploid GT calls at very low coverage. For no-UDG data, consider transversion-only analyses, as high grapevine heterozygosity makes naive majority-call genotypes noisy.

[ATLAS](https://bitbucket.org/wegmannlab/atlas) (tool, Bioconda `atlas` v2.0.4; URL and exact upstream tag [待确认]) is a damage-aware aDNA caller that produces genotype likelihoods or VCFs from BAM inputs. Confirm the Bitbucket source before pinning, as the expected Wegmann-lab repository did not resolve on GitHub during this check.

[sequenceTools pileupCaller](https://github.com/stschiff/sequenceTools) (tool, v1.6.0.0, GitHub `stschiff/sequenceTools` release 2026-01-28 and Bioconda, checked 2026-11-14 CST) generates pseudo-haploid calls in EIGENSTRAT or haploid VCF format from a BAM and SNP list to place ancient samples onto modern SNP panels. Pass `--singleStrandMode` (available since v1.4.0) for single-stranded libraries, drop transitions or otherwise account for damage in no-UDG data, and keep the SNP list matched to the modern panel.

<a id="section-12"></a>
## 12. Dating

<!-- PROSE:SECTION:A12 -->
Prioritise radiocarbon dating on the same seed or a paired seed, alongside herbarium collection dates. Molecular tip-dating should rely on transversions or UDG-treated data. A tip date reflects the seed's death date, whereas the clonal genotype itself may be older; if an ancient pip belongs to the same clone as a living cultivar, molecular tip-dating carries virtually no temporal signal.
<!-- /PROSE:SECTION:A12 -->

Seven entries divide into two clusters: molecular tip dating using transversions (alternatives: BEAST 2, LSD2, TreeTime, and separating seed death date from clone origin) and radiocarbon dating and calibration (complementary: AMS radiocarbon on the same seed or a paired seed, Bchron, rcarbon).

[BEAST 2](https://www.beast2.org/) (tool, v2.7.8; see vitis-popgen section 3) runs Bayesian tip-dating from alignments and tip dates to infer dated trees. Restrict inputs to transversions or UDG-treated data, run date-randomisation tests, and treat herbarium sheets with documented collection years as safer tips than poorly dated seeds. Because tip dates equal the seed's death date while the clonal genotype may have existed for centuries, molecular tip-dating carries essentially no signal when an ancient pip matches a living clone; apply it only to samples separated by sexual generations.

[LSD2](https://github.com/tothuhien/lsd2) (tool, v2.4.1, GitHub `tothuhien/lsd2` and Bioconda, 2026-11-14 CST) performs least-squares dating on a phylogenetic tree with dated tips to output a dated tree. The same constraints hold: prefer transversions or UDG-treated data, separate seed death date from potentially centuries-older clone age, and restrict tip-dating to samples separated by sexual generations where the ancient pip is not a living cultivar clone.

[TreeTime](https://github.com/neherlab/treetime) (tool, v0.12.1, GitHub `neherlab/treetime` and Bioconda, 2026-11-14 CST) runs fast time-tree placement from a tree and tip dates, useful mainly as a sanity check, not as a grape domestication clock. As with BEAST 2 and LSD2, prefer transversions or UDG-treated data, recognise that tip dates mark seed death while clonal genotypes can predate the seed by centuries, and apply tip-dating only across sexually separated samples.

Separate seed death date from clone origin (idea) translates AMS dates and optional molecular alignments into model settings that keep the two timescales distinct. A radiocarbon or tip date records the seed's death date while the clonal genotype may be older, leaving tip-dating uninformative whenever an ancient pip shares a clone with a living cultivar because the molecular branch length is essentially zero.

AMS radiocarbon on the same seed or a paired seed (protocol, used in Cohen et al. 2023, [doi:10.1073/pnas.2213563120](https://doi.org/10.1073/pnas.2213563120), and Inanli et al. 2026 among others) dates either the same biological specimen when tissue permits or a tightly associated seed from the same context to produce a direct radiocarbon date. Record the calibration curve choice (IntCal) in the laboratory report.

[Bchron](https://cran.r-project.org/package=Bchron) (tool, v4.7.8, CRAN `Bchron`, 2026-11-14 CST) provides Bayesian radiocarbon calibration and chronology modelling in R, converting radiocarbon determinations into calibrated dates.

[rcarbon](https://cran.r-project.org/package=rcarbon) (tool, v1.5.2, CRAN `rcarbon`, 2026-11-14 CST) runs radiocarbon calibration, summed probability distributions (SPD), and demographic-sum analyses from raw dates to calibrated distributions. OxCal is widely used in parallel, though it is a vendor application whose version was not checked in this build [待确认].

<a id="section-13"></a>
## 13. Downstream popgen with modern samples

<!-- PROSE:SECTION:A13 -->
Project samples onto a clone-pruned modern PCA, compute f-statistics, and test identity against living cultivars. Report same-clone and first-degree conclusions separately, as both rely on an unverified tissue-origin assumption. Overlap with vitis-popgen is expected. Apply low-coverage kinship tools following calibration instead of KING hard-call thresholds. Seeds from the same archaeological unit may be siblings and should be screened first. The pre-registered mixture test in this section distinguishes a single genotype from a mixture; if endosperm is present, a two-parameter model is required, and allele ratios alone cannot separate tissue mixing from modern contamination or identify the maternal component.
<!-- /PROSE:SECTION:A13 -->

![Population genealogy behind the ABBA–BABA (D) statistic and an introgression event.](figures/verified_20261224/S12_dstat2015_fig1a_abba_baba_genealogy.png)

*Population genealogy behind the ABBA–BABA (D) statistic and an introgression event.* Martin SH, Davey JW, Jiggins CD (2015). *Molecular Biology and Evolution* 32, Fig. 1A. [doi:10.1093/molbev/msu269](https://doi.org/10.1093/molbev/msu269) (PMC4271521). Licence: CC BY 4.0; cropped from the published figure, content otherwise unchanged.

Eleven entries fall into four clusters: clone matching through time (complementary: identity to living cultivars, READv2, KIN/KINgaroo, BREADR, and the pre-registered allele-ratio test for seed-tissue mixture), projecting onto moderns in order (ADMIXTOOLS 2 f-statistics and qpAdm, hapROH on ancient cultivars, smartpca lsqproject, and processing modern samples on the same footing), low-coverage ROH and heterozygosity (alternatives: ROHan), and within-unit relatedness (complementary: sibling check among seeds from the same archaeological unit).

Identity to living cultivars (idea; reported in Ramos-Madrigal 2019, [doi:10.1038/s41477-019-0437-5](https://doi.org/10.1038/s41477-019-0437-5), Noraz 2026, and Pérez-Jordà 2026) evaluates ancient and modern genotypes to distinguish whether an ancient pip matches a living clone, is a first-degree relative of one, or belongs only to the same broader group, paired with contamination checks. Same-clone language is straightforward only if recovered DNA represents mainly maternal seed-coat tissue; if embryo DNA dominates, the expected match to the mother cultivar is parent-offspring. Keep same-clone and first-degree conclusions distinct in writing, use calibrated low-coverage kinship tools (READv2, KIN, BREADR, calibrated on modern pairs downsampled to matching depth) instead of generic 'kinship or IBS' cutoffs or KING hard-call thresholds, and remember that molecular tip-dating carries no signal if the pip matches a living clone.

[READv2](https://github.com/GuntherLab/READv2) (tool, v2.1.1, GitHub `GuntherLab/READv2` release 2.1.1 checked 2026-11-14 CST; [doi:10.1186/s13059-024-03350-3](https://doi.org/10.1186/s13059-024-03350-3)) infers relatedness up to third degree from pairwise mismatch rates on pseudo-haploid PLINK or EIGENSTRAT inputs. Developed on human data, it requires calibration on modern grape clone and relative pairs downsampled to matching depth; Noraz et al. 2026 (doi:10.1038/s41467-026-70166-z) recalibrated it for grape clones against VIVC, as verified in the 2026-11-14 literature re-review. This is the current READ lineage, so the original READ paper (10.1371/journal.pone.0195491) is not a separate tool entry.

[KIN (KINgaroo)](https://github.com/DivyaratanPopli/Kinship_Inference) (tool, v3.1.4, GitHub `DivyaratanPopli/Kinship_Inference` release v3.1.4 checked 2026-11-14 CST; [doi:10.1186/s13059-023-02847-7](https://doi.org/10.1186/s13059-023-02847-7)) uses an HMM over IBD segments from BAM inputs via KINgaroo to assign relatedness classes and IBD segments down to about 0.05x in human tests, with optional contamination correction and an ROH model; grape use requires calibration.

[BREADR](https://cran.r-project.org/package=BREADR) (tool, v1.1.0, CRAN `BREADR` 1.1.0 checked 2026-11-14 CST; [doi:10.32614/CRAN.package.BREADR](https://doi.org/10.32614/CRAN.package.BREADR)) computes posterior probabilities for identical/twins, first-degree, second-degree, or unrelated classes from ultra-low-coverage pseudo-haploid EIGENSTRAT inputs. After calibration, the identical class supports clone matching between ancient pips and living cultivars.

Pre-registered allele-ratio test for seed-tissue mixture (idea; inputs high-depth BAM or VCF, outputting a mixture-model fit, allele-ratio histogram, and auxiliary triallelic count) applies when a high-depth ancient pip is available, examining sites heterozygous in at least one inferred genotype. A seed-coat plus embryo mixture combines two diploid genotypes with maternal DNA fraction m (seed-coat contribution), shifting expected minor-allele fractions continuously with m: a maternal AA / embryo AB site yields a B fraction near (1-m)/2, a maternal AB / embryo AA site yields about m/2, and sites heterozygous in both stay near 0.5. A single peak at 0.5 fits one diploid genotype while extra components away from 0.5 indicate a mixture; a 1/3 (or 2/3) peak is strictly the pure-endosperm special case at sites such as maternal AA plus paternal B (endosperm AAB). When endosperm DNA is also present, the seed remains a mix of maternal and paternal-derived haplotypes (the egg and polar nuclei derive from the same megaspore, and the two sperm of one pollen grain share a genotype), yet a single m no longer equals the seed-coat fraction and a two-parameter, three-haplotype model is needed. Allele ratios alone cannot identify which component is maternal or separate a tissue mixture from present-day contamination, as both are genotype mixtures, and triallelic sites are an auxiliary indicator only. Separating tissue mixing from modern contamination rests primarily on (i) damage-stratified analysis checking whether the minor genotype persists among reads carrying terminal C-to-T substitutions and (ii) fragment-length distributions; a parent-offspring check is supporting only because it can exclude an unrelated modern contaminant but cannot exclude contamination from a related living cultivar, and the constraint itself must include selfing (father identical to mother).

Pre-registration thresholds for this mixture test remain [待确认] and must be locked before any ancient sample is analysed, with no numerical thresholds invented or published here. Restrict the primary design (all numerical thresholds left [待确认]) to transversion sites, comparing a single-genotype model, an unconstrained mixture model, and a parent-offspring-constrained mixture model (including selfing, where the father is the same plant as the mother) via a likelihood-ratio test with parametric bootstrap (treating any Bayesian version strictly as a sensitivity analysis). Base the second-tier call between tissue mixture and modern contamination mainly on PMD- or damage-stratified reads and fragment-length distributions, bearing in mind that related-cultivar contamination can still pass a parent-offspring likelihood-ratio test. Before examining ancient data, complete simulated negative controls (modern samples downsampled with added damage) and positive controls (in silico mixtures of parent-offspring pairs, selfing, endosperm scenarios, and both unrelated and related-cultivar contamination) and lock all thresholds. None of the published grape pip studies reviewed here reported this test. General background comes from Li and Berger 2012 (10.1111/j.1469-8137.2012.04182.x) on endosperm development, stating the two-maternal, one-paternal genome ratio as the common angiosperm case [待确认], and from Le et al. 2026 (10.1111/1755-0998.70210), which notes seed-tissue ploidy only as background in rice and barley.

[ADMIXTOOLS 2](https://github.com/uqrmaie1/admixtools) f-statistics and qpAdm (tool, v2.0.1; see vitis-popgen section 6; [doi:10.7554/elife.85492](https://doi.org/10.7554/elife.85492)) computes f3, f4, and qpAdm admixture models from genotype blocks across ancient and modern groups after pre-registering group definitions; overlap with vitis-popgen is intentional.

[hapROH](https://github.com/hringbauer/hapROH) on ancient cultivars (tool, v0.70 on GitHub/PyPI, Bioconda lagged at 0.64; see vitis-popgen section 8; [doi:10.1038/s41467-021-25289-w](https://doi.org/10.1038/s41467-021-25289-w)) calls runs of homozygosity (ROH) from haploid calls and a phased modern reference panel. Designed and tested on human 1240k and 1000 Genomes panels, it is human-specific as distributed: apply it to *Vitis* only after building a *Vitis* phased haplotype panel and validating on downsampled modern grapes, without reporting unvalidated output. ROH tracks inbreeding at the sexual origin of a genotype, not centuries of clonal propagation; prefer species-general ROHan, or `bcftools roh` when depth permits.

[smartpca](https://github.com/DReichLab/EIG) `lsqproject` (tool; EIGENSOFT, see vitis-popgen section 2 with the same version caveat) projects ancient genotypes onto a modern, clone-pruned grape EIGENSTRAT PCA without letting ancient samples define the axes. Because missingness and damage can still shift projections, report coverage and transition/transversion filtering choices.

Process modern samples on the same footing (idea) converts modern BAM or VCF datasets into a matched genotype matrix on the exact same SNP set, with identical pseudo-haploidisation, identical transversion filtering, and downsampling to ancient depth when needed before PCA projection or f-statistics so technical differences are not misread as population structure.

[ROHan](https://github.com/grenaud/ROHan) (tool, v1.0.7, GitHub `grenaud/ROHan` release v1.0.7 checked 2026-11-14 CST; [doi:10.1534/genetics.119.302057](https://doi.org/10.1534/genetics.119.302057)) jointly estimates heterozygosity and ROH tracts from a single BAM with optional damage correction and no human haplotype panel, offering a species-general alternative to hapROH. The paper reports usable performance down to 5-6x on modern samples and 7-8x on ancient samples with moderate DNA damage; as with hapROH, ROH reflects inbreeding at sexual origin, not clonal history.

Sibling check among seeds from the same unit (idea) takes low-coverage genotypes from co-located pips to produce a relatedness table and a pruned or modelled sample set, because seeds from the same layer or bunch may be full or half siblings and must be handled before allele-frequency, PCA, or f-statistic analyses just as in modern workflows.

<a id="section-14"></a>
## 14. Workflows and pipelines

<!-- PROSE:SECTION:A14 -->
`nf-core/eager` 2.5.3 is the default community workflow (AM17), subject to a Nextflow 22.10.6 version ceiling. This repository already includes capture scripts added on 2026-10-21.
<!-- /PROSE:SECTION:A14 -->

Four workflows split into two clusters: community workflows (alternatives: EAGER legacy Java pipeline, PALEOMIX, nf-core/eager) and repository-local workflows (complementary: existing capture scripts and notes).

EAGER (legacy Java pipeline, workflow, Peltzer et al. 2016, [doi:10.1186/s13059-016-0918-z](https://doi.org/10.1186/s13059-016-0918-z)) maps FASTQ reads into BAM and QC outputs; keep it only to interpret older papers, as `nf-core/eager` supersedes it for new runs.

[PALEOMIX](https://github.com/MikkelSchubert/paleomix) (workflow, v1.4.1, GitHub `MikkelSchubert/paleomix`, 2026-11-14 CST; Schubert et al. 2014 Nature Protocols, [doi:10.1038/nprot.2014.063](https://doi.org/10.1038/nprot.2014.063)) is an alternative pipeline taking FASTQ files and a reference through aDNA mapping, filtering, and downstream phylogenetic steps to output BAMs and phylogenetic inputs.

[nf-core/eager](https://nf-co.re/eager) (workflow, v2.5.3 released 2025-03-18; v3.0 Augsburg remains an open unreleased milestone as of 2026-11-14 CST; [doi:10.7717/peerj.10947](https://doi.org/10.7717/peerj.10947)) is the default end-to-end aDNA pipeline in AM17, converting FASTQ and reference inputs into BAMs, damage profiles, and MultiQC reports via AdapterRemoval, `bwa aln`, DamageProfiler or mapDamage, DeDup or MarkDuplicates, Qualimap, preseq, optional PMDtools, and Kraken2/MALT. Because v2.5.3 is DSL1, it requires Nextflow >=20.07.1 and <=22.10.6; turn off or ignore human ANGSD X-chromosome contamination modules for grape.

[Existing capture scripts and notes](https://github.com/Xuzhen-Li/grapevine-adna/tree/main/scripts) (workflow; GitHub `Xuzhen-Li/grapevine-adna` `main` commit `fe75e89e`, 2026-10-21 22:19 CST, read-only audit 2026-11-14) retain notes and a mapDamage wrapper from an earlier capture test running AdapterRemoval, `bwa aln`, `samtools` q30, Picard MarkDuplicates, Qualimap, and mapDamage on paired FASTQ files and `VS1.final.fa` (placeholder path in the notes) to produce per-sample BAMs, damage profiles, and `stats.all.tsv`. Files remaining in the tree are `scripts/run_mapdamage.sh`, `notes/cap_test.md`, `notes/check_pcrbias.md`, and `notes/mergeBAM.md`; three older capture-generator and mapping-stat scripts have been removed and logged in `REMOVALS.md`.

<a id="section-15"></a>
## 15. Plant- and grape-specific issues

<!-- PROSE:SECTION:A15 -->
Grape aDNA faces inhibitors and polyphenols, the absence of a mammalian X-chromosome contamination estimator, a small sex-determining region on chromosome 2 instead of heteromorphic sex chromosomes, PN40024 reference bias, and clonal identity spanning centuries. Plastid sequences are maternal but offer low resolution within *Vitis*, while NUPT and NUMT insertions can mimic heteroplasmy.
<!-- /PROSE:SECTION:A15 -->

![Workflow of a plant ancient DNA study: sample recording, decontamination, extraction, single-stranded library preparation, mapping, damage authentication and metagenomic assessment.](figures/verified_20261224/S05_paleogenomics2019_fig3_plant_adna_workflow.png)

*Workflow of a plant ancient DNA study: sample recording, decontamination, extraction, single-stranded library preparation, mapping, damage authentication and metagenomic assessment.* Pont C, Wagner S, Kremer A, Orlando L, Plomion C, Salse J (2019). *Genome Biology* 20, Fig. 3. [doi:10.1186/s13059-019-1627-1](https://doi.org/10.1186/s13059-019-1627-1) (PMC6369560). Licence: CC BY 4.0; cropped from the published figure, content otherwise unchanged.

All six entries sit in one complementary cluster covering reviews and plant-specific issues: grape-specific analytical issues, Latorre et al. 2020 plant aDNA protocols, Ramos-Madrigal et al. 2026 plant palaeogenomics review, Kistler et al. 2020 plant aDNA review, Gutaker and Burbano 2017 plant aDNA, and Meiri 2024 fruit paleogenomics.

Grape-specific analytical issues (idea; synthesis of DS14, project 20, and this audit) collect the main biological and analytical caveats for ancient grapevine: inhibitors and polyphenols, no mammalian X-chromosome dosage method for contamination (human X-chromosome modules including hapCon do not transfer), a small sex-determining region on chromosome 2 instead of heteromorphic sex chromosomes with most cultivars hermaphroditic, maternal plastid sequences with low resolution within *Vitis* and NUPT/NUMT confounding, PN40024 reference bias, and clonal identity across centuries. See also `grapevine-plastid` for plastid assembly and `vitis-open-directions` item 22 for sex-determining-region genotypes.

Latorre et al. 2020 (paper, plant aDNA protocols, [doi:10.1002/cppb.20121](https://doi.org/10.1002/cppb.20121)) provides an end-to-end plant aDNA isolation, library preparation, and bioinformatics protocol.

Ramos-Madrigal et al. 2026 (paper, plant palaeogenomics review, journal year 2026 with a 2025 DOI suffix, [doi:10.1016/j.pbi.2025.102856](https://doi.org/10.1016/j.pbi.2025.102856)) offers a short review covering the shift to genome-wide data, changing views of domestication, plant-microbe coevolution, sedimentary DNA, and lost diversity for crop improvement. This wording follows the abstract (EuropePMC PMID 41610813), which does not mention polyphenols, PCR inhibitors, single-stranded libraries, authentication, or grape tannins; cite those topics from the Gansauge ss-library series and from Bolognesi 2025 or Wales 2014 unless the full text has been read [待确认].

Three further reviews (all papers) cover broader plant and fruit palaeogenomics. Kistler et al. 2020 ([doi:10.1146/annurev-arplant-081519-035837](https://doi.org/10.1146/annurev-arplant-081519-035837)) reviews plant aDNA across archaeology, herbaria, and sediments, Gutaker and Burbano 2017 ([doi:10.1016/j.pbi.2017.01.002](https://doi.org/10.1016/j.pbi.2017.01.002)) gives a concise review of plant aDNA for evolutionary genomics, and Meiri 2024 ([doi:10.1016/j.tig.2024.02.003](https://doi.org/10.1016/j.tig.2024.02.003)) reviews fruit-crop palaeogenomics including grape.

<a id="section-16"></a>
## 16. Key studies, public data and simulation

<!-- PROSE:SECTION:A16 -->
Published grape aDNA datasets already listed in DS14, along with simulation tools for pipeline benchmarking. Contains no unpublished genotypes.
<!-- /PROSE:SECTION:A16 -->

![Svante Pääbo, a leading researcher in ancient DNA.](figures/verified_20261224/P_svante_paabo_plos.jpg)

*Svante Pääbo, a leading researcher in ancient DNA.* Photo: PLoS. [Wikimedia Commons](https://commons.wikimedia.org/wiki/File%3APlos_paabo.jpg). Licence: CC BY 3.0; reproduced unchanged.

Seven entries group into three complementary clusters: public grape aDNA datasets (DS14 archaeological grape seed sequencing, Cohen 2023 ancient pip reads, Inanli 2026 reads), simulation of aDNA reads (gargammel, ngsngs), and related ancient-plant studies (Mascher et al. 2016 ancient barley, Kistler et al. 2017 DNA decay model).

[DS14 archaeological grape seed sequencing](https://www.ebi.ac.uk/ena/browser/view/PRJNA489970) (resource, ENA FASTQ datasets listed 2026-11-14 in `vitis-open-directions` DS14 README with sizes checked on ENA on 2026-11-14; [doi:10.1038/s41477-019-0437-5](https://doi.org/10.1038/s41477-019-0437-5)) aggregates PRJNA489970 (French capture), PRJEB89110 (Cetamura), PRJEB94459 (France 4000 years), and PRJNA999173 (Grotte di Pertosa, linked paper [待确认]). No unpublished genotypes are included; the licence on figshare 10.6084/m9.figshare.7610987 remains [待确认].

[Cohen 2023 ancient pip reads](https://www.ebi.ac.uk/ena/browser/view/PRJNA887039) (resource; ENA accession, not a DOI) points to ENA PRJNA887039, titled Ancient Negev grape DNA (20 runs), with modern panels PRJNA887737 and PRJNA647155 recorded in the literature review.

[Inanli 2026 reads](https://www.ebi.ac.uk/ena/browser/view/PRJEB89110) (resource; ENA accession, not a DOI) points to ENA PRJEB89110, whose title matches Inanli et al. 2026 (first public 2026-05-31).

[gargammel](https://github.com/grenaud/gargammel) (tool, v1.2.0, GitHub `grenaud/gargammel` and Bioconda, 2026-11-14 CST) simulates aDNA FASTQ reads with damage, fragment-length profiles, and contamination from a reference and parameter set for pipeline benchmarking; run it before trusting project-20 imputation thresholds.

[ngsngs](https://github.com/rbaumannhansen/ngsngs) (tool, v0.9.2, GitHub and Bioconda `ngsngs`, 2026-11-14 CST) is a flexible NGS read simulator that generates FASTQ reads from a reference and error/damage profile with aDNA-like features; verify its aDNA parameters against the manual before locking numbers into a preregistration.

Two related ancient-plant papers provide comparative context. Mascher et al. 2016 ([doi:10.1038/ng.3611](https://doi.org/10.1038/ng.3611)) demonstrated whole-genome sequencing of ancient barley grains, and Kistler et al. 2017 ([doi:10.1093/nar/gkx361](https://doi.org/10.1093/nar/gkx361)) fitted a DNA decay model across 185 palaeogenomic datasets dominated by mammal bone, so plant seed decay behaviour may differ.

<a id="section-17"></a>
## 17. Shared tools also catalogued in vitis-popgen

<!-- PROSE:SECTION:A17 -->
These tools are intentionally shared across both catalogues with identical details and versions; use this list as a cross-reference, not as a separate variant-calling pipeline. The low-coverage kinship and ROH tools shared with vitis-popgen (READv2, KIN, BREADR, ROHan) appear in section 13 and are not duplicated here.
<!-- /PROSE:SECTION:A17 -->

Eighteen shared tools span 16 clusters mirroring `vitis-popgen`. Preprocessing, BAM/VCF handling, and identity clusters cover BAM processing (complementary: samtools), phasing and imputation of modern data (in order: GLIMPSE2), read QC (complementary: fastp), sample identity before structure (complementary: KING), BAM hygiene and post-mapping (complementary: Picard), and VCF QC and manipulation (complementary: bcftools). Structure, genealogy, and demography clusters cover global ancestry (alternatives: ADMIXTURE), low-coverage genotype-likelihood methods (alternatives: ANGSD, PCAngsd), PCA (alternatives: smartpca in EIGENSOFT), Bayesian or dated trees (alternatives: BEAST 2), tsinfer then tsdate (in order: tsinfer), SMC-style histories (alternatives: SMC++), f-statistics and graphs (alternatives: ADMIXTOOLS 2, Dsuite), ROH callers (alternatives: bcftools roh), low-coverage ROH callers (alternatives: hapROH), and kinship, IBD, and clonality (complementary: ngsRelate).

[samtools](https://github.com/samtools/samtools) (tool, v1.25, GitHub `samtools/samtools` and Bioconda, 2026-11-14 CST; [doi:10.1093/gigascience/giab008](https://doi.org/10.1093/gigascience/giab008)) sorts, indexes, marks duplicates, filters, and reports alignment statistics on SAM/BAM/CRAM inputs to write BAM/CRAM files and stats. It shares the 1.25 release line with bcftools and htslib and belongs under BAM processing, not Mapping, as it is not an aligner.

[GLIMPSE2](https://github.com/odelaneau/GLIMPSE) (tool, v2.0.0, GitHub `odelaneau/GLIMPSE` latest stable tag v2.0.0 checked 2026-11-14 CST; [doi:10.1038/s41588-023-01438-3](https://doi.org/10.1038/s41588-023-01438-3)) imputes low-coverage BAMs or genotype likelihoods from a haplotype reference panel into an imputed VCF. For aDNA, benchmark accuracy on modern grapes downsampled to ancient depths first (AM17, project 20). GitHub v2.0.1 is a pre-release (checked 2026-11-14 CST) and is not used as the catalogue version even though Bioconda `glimpse-bio` may still list 2.0.1, pinning the stable 2.0.0 tag consistently with excluding RC and beta builds.

[fastp](https://github.com/OpenGene/fastp) (tool, v1.4.0, GitHub `OpenGene/fastp` release 2026-10-07 and Bioconda, checked 2026-11-14 CST; also in `vitis-open-directions` AM02) trims adapters and low-quality bases from FASTQ inputs to produce trimmed FASTQ files and HTML/JSON QC reports.

[KING](https://www.kingrelatedness.com/) (tool, v2.3.2, Bioconda `king`, 2026-11-14 CST; Manichaikul et al. 2010, [doi:10.1093/bioinformatics/btq559](https://doi.org/10.1093/bioinformatics/btq559)) infers kinship tables from hard-called diploid BED genotypes to separate clones or duplicates from first-degree relatives. Following the KING manual (`https://www.kingrelatedness.com/manual.shtml`), kinship above 0.354 marks the duplicate/MZ class (reduced to one sample per group) and 0.177-0.354 marks first-degree relatives (registered, not dropped as the same genotype; AM26 used 0.177 as the first-degree lower cutoff). KING is not the default for low-coverage ancient pips; use ngsRelate, READv2, KIN, or BREADR for low-coverage or ancient material, and consult `docs/WORKFLOW.md` for analysis-specific handling of first-degree relatives.

[Picard](https://github.com/broadinstitute/picard) (tool, v3.5.0, GitHub `broadinstitute/picard` release 2026-07-31, CST-relative 2026-08-01 02:56 CST, and Bioconda, 2026-11-14 CST) runs MarkDuplicates, read-group edits, CleanSam, and BAM hygiene on BAM/SAM inputs to output cleaned BAMs and metrics. Picard operates on BAM files, not VCFs, and for collapsed aDNA reads DeDup remains the default duplicate marker (see section 8).

[bcftools](https://github.com/samtools/bcftools) (tool, v1.25, GitHub `samtools/bcftools` and Bioconda, 2026-11-14 CST; [doi:10.1093/gigascience/giab008](https://doi.org/10.1093/gigascience/giab008)) filters, normalises, annotates, computes statistics, and calls ROH (see section 8) from VCF/BCF or BAM inputs into VCF/BCF files and summary tables.

[ADMIXTURE](https://dalexander.github.io/admixture/) (tool, v1.3.0, Bioconda `admixture`, 2026-11-14 CST; [doi:10.1101/gr.094052.109](https://doi.org/10.1101/gr.094052.109)) estimates maximum-likelihood ancestry Q and P matrices from BED files of LD-pruned SNPs and is the default in AM13. Clone-prune first to one sample per clone or duplicate group; do not drop first-degree relatives as identical genotypes, instead running an unrelated subset or reporting a sensitivity analysis (see `docs/WORKFLOW.md`). Select K by cross-validation and inspect model fit with evalAdmix.

[ANGSD](https://github.com/ANGSD/angsd) (tool, v0.940, GitHub `ANGSD/angsd` and Bioconda, 2026-11-14 CST; [doi:10.1186/s12859-014-0356-4](https://doi.org/10.1186/s12859-014-0356-4)) computes genotype likelihoods, SFS, MAF, association statistics, and haploid calls directly from BAM files and a reference. Central for aDNA and low-coverage modern data, its human X-chromosome contamination utilities do not transfer to grape.

[PCAngsd](https://github.com/Rosemeis/pcangsd) (tool, v1.37.0, GitHub `Rosemeis/pcangsd` 2026-10-23; Bioconda/PyPI lagged at 1.36.4; [doi:10.1534/genetics.118.301336](https://doi.org/10.1534/genetics.118.301336)) estimates principal components and admixture-style structure from ANGSD-style genotype likelihoods, including at low coverage.

[smartpca (EIGENSOFT)](https://github.com/DReichLab/EIG) (tool, Bioconda `eigensoft` 9.0.0; `DReichLab/EIG` GitHub tag v8.0.0 [待确认] (numbering); [doi:10.1371/journal.pgen.0020190](https://doi.org/10.1371/journal.pgen.0020190)) runs PCA with shrinkage and `lsqproject` on EIGENSTRAT inputs to output eigenvectors and projected PCs, the standard method for projecting aDNA onto a modern PCA. Pin the exact binary because Bioconda and GitHub version numbers disagree.

[BEAST 2](https://www.beast2.org/) (tool, v2.7.8, GitHub `CompEvol/beast2` and Bioconda, 2026-11-14 CST) infers Bayesian trees and dated phylogenies from alignments and priors when time calibrations exist. For aDNA tip-dating, restrict to transversions or UDG-treated data, keep in mind that tip dates record seed death while clonal genotypes may predate them by centuries, and apply tip-dating only to samples separated by sexual generations where the ancient pip is not the same clone as a living cultivar.

[tsinfer](https://github.com/tskit-dev/tsinfer) (tool, v0.5.1, conda-forge `tsinfer`, 2026-11-14 CST; also AM14; [doi:10.1038/s41588-019-0483-y](https://doi.org/10.1038/s41588-019-0483-y)) infers a tree sequence (ARG approximation) from large phased genotype sets, paired with tsdate after clone-pruning and resolving close kinship (AM14, project 10).

[SMC++](https://github.com/popgenmethods/smcpp) (tool, v1.15.2, GitHub `popgenmethods/smcpp` and Bioconda, 2026-11-14 CST; [doi:10.1038/ng.3748](https://doi.org/10.1038/ng.3748)) infers effective population size (Ne) trajectories from unphased VCFs and population labels across many genomes. Reduce clones and duplicates to one sample per group, and remove or model first-degree relatives when estimating recent Ne (see `docs/WORKFLOW.md`).

[ADMIXTOOLS 2](https://github.com/uqrmaie1/admixtools) (tool, v2.0.1, GitHub `uqrmaie1/admixtools` v2.0.1, 2026-11-14 CST; also AM13; Maier et al. 2023 eLife, [doi:10.7554/elife.85492](https://doi.org/10.7554/elife.85492)) computes f2, f3, f4, qpAdm, and qpGraph in R with block jackknife from genotype or f2 blocks and is the default alternative in AM13.

[Dsuite](https://github.com/millanek/Dsuite) (tool, version [待确认] (no tagged release) on GitHub `millanek/Dsuite`, with no Bioconda package in this check, matching AM13; 2021 paper [doi:10.1111/1755-0998.13265](https://doi.org/10.1111/1755-0998.13265)) computes fast D, f4-ratio, and f-branch tables with block jackknife from a VCF and tree or trio file; version remains [待确认], as in AM13.

[bcftools roh](https://github.com/samtools/bcftools) (tool, v1.25, same bcftools 1.25 as section 1; default ROH tool in AM12; ROH method paper Narasimhan et al. 2016, [doi:10.1093/bioinformatics/btw044](https://doi.org/10.1093/bioinformatics/btw044), with package DOI 10.1093/gigascience/giab008 still applicable) infers HMM runs of homozygosity tables from a VCF and a population allele-frequency file. AM12 builds the AF file from population allele frequencies after clone removal instead of a default AF file.

[hapROH](https://github.com/hringbauer/hapROH) (tool, v0.70 on GitHub/PyPI, Bioconda 0.64; [doi:10.1038/s41467-021-25289-w](https://doi.org/10.1038/s41467-021-25289-w)) estimates ROH and inbreeding from pseudo-haploid or low-coverage genotypes and a haplotype reference panel. Designed and tested on human 1240k and 1000 Genomes panels, it is human-specific as distributed: use it on *Vitis* only after building a *Vitis* phased haplotype panel and validating on modern grapes downsampled to the target depth, without reporting unvalidated output. ROH reflects inbreeding at the sexual origin of the sampled genotype, not centuries of clonal propagation; prefer species-general ROHan, or `bcftools roh` when depth is sufficient.

[ngsRelate](https://github.com/ANGSD/NgsRelate) (tool, v2.3.1, GitHub `ANGSD/NgsRelate` and Bioconda, 2026-11-14 CST; [doi:10.1093/gigascience/giz034](https://doi.org/10.1093/gigascience/giz034)) estimates pairwise relatedness directly from ANGSD genotype likelihoods, including on low-coverage data.


## Teaching chapters added on 2026-11-15

The lines above correspond to the existing repository homepage (commit `b6e4302e`, 2026-11-15 17:29 CST). This section is appended and does not replace that homepage; every line above remained unchanged in that update.

That update appended material to `README.md`, `README.zh.md`, and `catalog/CATALOG.tsv` and added new teaching files without modifying `scripts/02_map_adna.sh` or `scripts/03_dedup.sh`, leaving every prior line in the README files and catalogue untouched.

### Errata for existing homepage lines (pointers only; existing lines unchanged)

Two existing homepage claims are superseded for teaching by the chapters and catalogue errata listed below, while the original lines themselves remain unedited.

- Existing L286 (`schmutzi`: “Mitochondrial contamination estimator written for humans. Not a grape nuclear contamination tool.”): see [docs/03_contamination.md](docs/03_contamination.md) and catalogue row E001. The official schmutzi README Nuclear section states that contDeam can be run on nuclear data at the user's own risk under stated conditions, and recommends DICE for nuclear samples.
- Existing L264 (`pyDamage`: “useful when many references are involved (metagenomes or competitive mapping)”): see [docs/02_authentication_damage.md](docs/02_authentication_damage.md) and catalogue row E004. Per-contig damage estimation is documented for metagenomic data and is not taught as a competitive-mapping tool.

The existing hapCon note (L285) and catalogue hapCon row (CATALOG L40) state “Keep the entry as a warning, like schmutzi.” That comparison is addressed by the extended E001 note while leaving those existing lines unedited.

### Manifests

The checksum manifest in this tree is `SHA256SUMS.v2`, covering teaching files added or extended after the original short list.

### New or revised teaching files

- `CHANGELOG.md`: public summary of the teaching-file revisions
- `SHA256SUMS.v2`: hashes for the files added or appended later (the current extra manifest)
- `DOI_CHECKS.tsv`, `DOI_CHECKS.NOTES.md`
- `SOURCES_READ.tsv`
- `REMOVALS.md`, `REMOVALS.zh.md`: record of capture-test scripts removed from the tree
- `docs/01_published_grape_adna.md` and `.zh.md`
- `docs/02_authentication_damage.md` and `.zh.md`
- `docs/03_contamination.md` and `.zh.md`
- `docs/04_capture_shotgun_lowcov.md` and `.zh.md`
- `figures/F1_damage_patterns_by_library.svg`, `figures/F2_adna_decision_route.svg`
- `scripts/02_map_adna.v2.sh`, `scripts/03_dedup.v2.sh`: help / `--dry-run` wrappers under new filenames
- `scripts/figures/copy_adna_schematics.py`: copies the two SVG files and does not generate the drawings

The `scripts/README.md` file in this tree describes the remaining toy chain and wrappers. Its “Tested?” table therefore still lists `02_map_adna.sh` and `03_dedup.sh` without listing `02_map_adna.v2.sh` or `03_dedup.v2.sh`. Those `.v2.sh` wrappers are help / `--dry-run` documentation only and do not replace the existing scripts; they are recorded in this section and in [CHANGELOG.md](CHANGELOG.md).

See [CHANGELOG.md](CHANGELOG.md) for the revision history of these teaching files.
