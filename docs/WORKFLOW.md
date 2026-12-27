# Workflow - grapevine-adna

This page lays out the decision tree taking an archaeological or herbarium specimen to a genotype ready to enter vitis-popgen. It supplements the existing scripts on `main` without overwriting them.

![Workflow of a plant ancient DNA study: sample recording, decontamination, extraction, single-stranded library preparation, mapping, damage authentication and metagenomic assessment.](../figures/verified_20261224/S05_paleogenomics2019_fig3_plant_adna_workflow.png)

*Workflow of a plant ancient DNA study: sample recording, decontamination, extraction, single-stranded library preparation, mapping, damage authentication and metagenomic assessment.* Pont C, Wagner S, Kremer A, Orlando L, Plomion C, Salse J (2019). *Genome Biology* 20, Fig. 3. [doi:10.1186/s13059-019-1627-1](https://doi.org/10.1186/s13059-019-1627-1) (PMC6369560). Licence: CC BY 4.0; cropped from the published figure, content otherwise unchanged.

## Default route

```mermaid
flowchart TD
  A[Seed, wood or herbarium: permits and photos] --> B[Split tissue for AMS if possible]
  B --> C[Dedicated pre-PCR lab, extraction and library blanks]
  C --> D[Extract: PTB-DTT + silica, or S-PDE for inhibitor-rich pips]
  D --> E{Endogenous DNA likely very low?}
  E -->|yes| F[Single-stranded library: Gansauge or SCR]
  E -->|no| G[Double-stranded Meyer-Kircher library]
  F --> H[Choose UDG: none / half / full]
  G --> H
  H --> I[Unique dual indexes, shallow PE sequencing]
  I --> J[AdapterRemoval collapse, min length 30]
  J --> K[bwa aln -l 1024; -n and -o as pre-registered]
  K --> L[DeDup on collapsed reads, MAPQ 25 or 30]
  L --> M[mapDamage2 or DamageProfiler]
  M --> O{Authentic damage and usable endogenous content?}
  O -->|no| P[Stop or redesign baits / re-extract]
  O -->|yes, deeper data needed| Q[Deeper shotgun or capture, then remap and dedup]
  O -->|yes, this depth is enough| R[Competitive mapping, composition, blanks]
  Q --> R
  R --> S[Contamination: AuthentiCT if ss; PMD-filter drift]
  S --> N[Damage handling by library type and UDG]
  N --> T[ANGSD or pileupCaller; ss mode if ss library]
  T --> U[Optional GLIMPSE2 after downsample test]
  U --> V[Project to modern PCA, f-statistics, clone or kinship matching]
```

## Decision points

<!-- PROSE:WORKFLOW_DECISIONS -->
1. Prioritise seeds whenever available, recording archaeological context, permits, and whether a sister seed or a split pip was dated. Any downstream interpretation should note explicitly that the tissue origin of DNA recovered from published archaeological pips has not been directly verified. A seed combines maternal seed-coat tissue (sharing the mother plant's genotype and hence the cultivar clone), a sexual embryo, and a triploid endosperm containing two maternal genomes and one paternal genome in the common angiosperm case [待确认] (see Li and Berger 2012, doi:10.1111/j.1469-8137.2012.04182.x, for a general review of endosperm development). Calling an ancient pip the same clone as a living cultivar is straightforward only when recovered DNA derives predominantly from maternal tissue; if embryo DNA predominates, the expected relationship is parent-offspring. The embryo develops from the L2 layer [待确认], and whether seed-coat DNA is predominantly L1-derived remains [待确认]; accordingly, layer-specific somatic variants in chimeric cultivars must not be used as diagnostic sites for a same-clone call. Where high-depth data are available, pre-register a mixture test. A mixture of seed coat and embryo involves two diploid genotypes with maternal fraction m, so expected minor-allele fractions vary continuously with m and a 1/3 peak arises only in the special case of pure endosperm. When endosperm DNA is also present, the seed still contains maternal and paternally derived haplotypes, yet a single parameter m no longer represents the seed-coat fraction and a two-parameter, three-haplotype model is needed. Triallelic sites offer only auxiliary evidence, and allele ratios alone can neither identify which component is maternal nor distinguish a tissue mixture from present-day contamination. Separating these alternatives relies primarily on damage-stratified analysis (testing whether the minor genotype persists in reads carrying terminal C-to-T substitutions) together with fragment-length distributions. A parent-offspring check can exclude only an unrelated modern contaminant; it cannot rule out contamination from a related living cultivar, and the constraint must accommodate selfing (where the pollen parent is the same plant as the seed parent). For the pre-registered mixture design, leave all numerical thresholds [待确认] and do not invent values here. Restrict the primary analysis to transversion sites, and use a likelihood-ratio test with parametric bootstrap to compare a single-genotype model, an unconstrained mixture, and a parent-offspring-constrained mixture (including selfing). Rely on damage-stratified or PMD reads alongside fragment lengths as the main evidence separating tissue mixture from contamination, and complete simulated negative and positive controls (including selfing and related-cultivar contamination scenarios) so that all thresholds are locked before inspecting any ancient data.
2. In a viticulture institute, treat modern grape DNA as the primary contamination hazard in addition to human DNA. Because seeds from the same archaeological unit, or even the same bunch, may be full or half siblings, assess relatedness and prune or model it prior to estimating allele frequencies, PCA, or f-statistics, following the modern-sample workflow.
3. Evaluate extraction methods in a pilot comparison of PTB-DTT against the 2025 S-PDE grape-pip protocol; do not standardise from a single paper.
4. Use single-stranded libraries (Gansauge ssDNA methods) when endogenous DNA content is low, and do not cite the Ramos-Madrigal 2026 review to justify this choice unless its full text has been verified [待确认].
5. Default alignment uses bwa aln, which this catalogue retains for short, damaged reads; Oliva et al. 2021 benchmarked parameterised BWA-aln, BWA-mem, and NovoAlign on simulated human reads without identifying a single preferred aligner. Record alignment parameters and their sources separately, copying existing repository scripts verbatim and avoiding any mixing of repository defaults with literature settings. In Schubert et al. 2012, `-l 1024` disables seeding on Illumina data while retaining the default `-n` of 0.04, whereas `-l 1024 -i 0 -o 2 -n 0.03` is the Helicos configuration in Schubert 2012, not the Illumina setting. The `-n 0.01 -o 2` combination is widespread in ancient human studies (often paired with `-l 16500`) and is cited by Dolenz et al. 2024 as originating from Green et al. 2010, though the original source remains [待确认]. Set the default minimum collapsed read length to 30 bp, reserving 25 bp solely for sensitivity analyses. For collapsed single-end reads, mark duplicates with DeDup because it evaluates both read endpoints, whereas Picard MarkDuplicates checks only the 5-prime coordinate and can over-remove reads. Report the MAPQ cutoff (25 or 30).
6. Once damage profiling is complete, mitigate residual damage before genotyping according to library type and UDG treatment. This applies equally to screening data and deeper shotgun or capture data, and deeper sequencing must be re-mapped and deduplicated prior to damage mitigation and genotyping. Double-stranded libraries typically show C-to-T substitutions at the 5-prime end and G-to-A at the 3-prime end, single-stranded libraries show C-to-T at both ends, and UDG-half treatment typically leaves residual damage in the terminal one or two bases. Standard mitigation options include trimming terminal bases with trimBam (2 nt from each end for UDG-half libraries, and more for non-UDG libraries), restricting downstream calls to transversions, rescaling base qualities with mapDamage2, or filtering reads with PMDtools. For single-stranded libraries, run pileupCaller with `--singleStrandMode`. Because full UDG treatment does not remove thymines arising from deamination of methylated cytosines in plant CG, CHG, or CHH contexts, residual C-to-T transitions at these sites still require caution.
7. Disable or ignore human X-chromosome contamination modules in nf-core/eager, including hapCon, which requires a male X chromosome and is inapplicable to grape. For nf-core/eager itself, version 2.5.3 is the latest release (3.0 has not been released), and Nextflow must be <=22.10.6. AuthentiCT applies solely to single-stranded libraries and must not be run on UDG-treated or PMD-filtered data. As a plant-applicable contamination check, compare sample positions in PCA or f-statistics before and after PMD filtering, and sequence the blanks.
8. Genotype imputation is permitted only after a pre-registered accuracy benchmark on modern grapes downsampled to ancient depths (AM17, project 20). At low coverage, prefer random read draws or genotype likelihoods over majority calls. Because pseudo-haploid calls discard within-individual heterozygosity, they must not be used as a direct heterozygosity estimate.
9. Treat any match to a living cultivar as a hypothesis, and explicitly distinguish a same-clone match from a first-degree relationship when reporting results. Both interpretations depend on the unverified tissue-origin assumption noted in point 1, while modern contamination remains an alternative explanation; supporting any match therefore requires blanks, damage, and independent evidence. If an ancient pip belongs to the same clone as a living cultivar, molecular tip-dating captures virtually no branch length, because tip dates reflect the seed's death date, which may postdate the clone's origin by centuries. For kinship inference, rely on low-coverage tools (READv2, KIN, BREADR, or ngsRelate) calibrated on modern clone and relative pairs downsampled to matching depth, avoiding KING hard-call cutoffs. Both hapROH and hapCon are human-specific tools and must not be presented as clonal-history methods or ready-to-use grape tools.
<!-- /PROSE:WORKFLOW_DECISIONS -->

Existing repository scripts already implement a mapping and damage-profiling batch for a capture test, and this catalogue leaves them unmodified. Whenever a published parameter string is compared with those scripts, quote the script values verbatim.

Versions of the named tools are recorded in the main catalogue, checked on 2026-11-14, Asia/Shanghai (CST, UTC+8).