# 3. Contamination checks (and why hapCon is not a grape recipe)

In a viticulture laboratory, modern grape DNA poses a contamination risk alongside human DNA. Each tool covered in this chapter was verified directly against its published paper or repository README, because several of these methods were written for human data and must not be reused as grape methods.

![Researchers in a clean room at the Max Planck Institute for Evolutionary Anthropology in Leipzig, taking precautions to avoid contaminating Neanderthal DNA samples.](../figures/verified_20261224/P_neanderthal_dna_extraction_mpi_eva.jpg)

*Researchers in a clean room at the Max Planck Institute for Evolutionary Anthropology in Leipzig, taking precautions to avoid contaminating Neanderthal DNA samples.* Photo: Max Planck Institute for Evolutionary Anthropology (credit: National Human Genome Research Institute), 2005. [Wikimedia Commons](https://commons.wikimedia.org/wiki/File%3ANeanderthal_DNA_extraction.jpg). Licence: Public domain; reproduced unchanged.

## hapCon is for male modern-human X chromosomes

Huang and Ringbauer (2022; full text, PMC9344841; doi:10.1093/bioinformatics/btac390) present hapCon as “a new method to estimate contamination in aDNA for male modern humans.” The method “utilizes a Li&Stephens haplotype copying model for haploid X chromosomes, with mismatches modeled as errors or contamination.” The hapROH/hapCon GitHub README (https://github.com/hringbauer/hapROH, 2,332 bytes, accessed 2026-11-15 CST) states the same scope: “hapCon is an extension of hapROH for estimating contamination rate for male aDNA samples.” None of the sources consulted here provide a grape X-chromosome equivalent of that design. hapCon is listed in this catalogue strictly to prevent misuse, and we do not invent a grape hapCon recipe.

The underlying tool, hapROH (Ringbauer et al. 2021; full text, PMC8440622), estimates runs of homozygosity from low-coverage data using a haplotype reference panel and was designed and tested on human data. It is not presented here as a ready-to-use grape clonal-history tool.

## AuthentiCT: single-stranded libraries, not UDG-treated or damage-filtered data

Peyrégne and Peter (2020; abstract; doi:10.1186/s13059-020-02123-y) introduce AuthentiCT “to estimate the proportion of present-day DNA contamination in ancient DNA datasets generated from single-stranded DNA libraries.” Inference proceeds “based solely on the patterns of post-mortem damage,” retaining power “from as few as 10,000 mapped sequences.”

The repository README (https://github.com/StephanePeyregne/AuthentiCT, 6,021 bytes) sets strict limits on library type, enzymatic treatment, and read filtering, stating verbatim: “AuthentiCT only applies to sequences generated from single-stranded libraries and is not tailored for the more complex deamination patterns of sequences generated from double-stranded libraries. Also, it cannot estimate contamination from samples treated with Uracil-DNA Glycosylase (UDG) or other enzymes that alter the deamination patterns. For the same reason, it is not possible to estimate contamination in a filtered dataset of only deaminated sequences.” The same documentation specifies that the method “assumes that the contaminant is not deaminated.”

## schmutzi: nuclear use is possible, at your own risk, under stated conditions

schmutzi (Renaud et al. 2015; doi:10.1186/s13059-015-0776-0) is a contamination toolkit whose official README was independently re-fetched on 2026-11-15 CST (https://raw.githubusercontent.com/grenaud/schmutzi/master/README.md, 38,285 bytes, sha256 e85cb02b3697c85f716ecc823079a86b1671bd7972356d7a84bcf0e072d28f62). The README states that contDeam’s default approach “is useful for all types of ancient DNA (nuclear and mitonchondrial)” [sic]. In the Nuclear section, however, the author writes: “I recommend DICE (http://grenaud.github.io/dice) for nuclear samples. The only thing schmutzi can do for nuclear data is to estimate contamination rates using deamination patterns.”

That section adds the warning “use this at your own risk” and lists conditions whose violation leads to wrong estimates: “at least 500M” molecules, endogenous deamination “upwards of 5%”, little or no deamination of the contaminant fragments, and independence of 5′ and 3′ deamination rates. As the README cautions, “If you have a contaminant that is deaminated this will lead to an underestimate.” For mitochondrial (mt) DNA, “we can at least cross-validate the contamination estimate using ‘mtCont’ but not for nuclear data.” In the README FAQ, the default putative-contaminant database is described as “a very small putative contaminant database of 197 human mitogenomes using a worldwide sampling,” making that bundled library human-oriented; the FAQ also states that USER/UDG treatment can explain a lack of deamination patterns.

Given these documented conditions, this chapter does not teach “not a grape nuclear contamination tool” as a hard scope limit; whether grape nuclear libraries meet those requirements has not been tested here **[待确认]**. In catalog/CATALOG.tsv, the existing schmutzi entry (the A10 row in the existing b6e4302e table) still carries the older “not a grape nuclear contamination tool” wording and is not edited in this update. An appended erratum row records the README Nuclear wording above.

![BADGER benchmark: confusion matrices and 1−UOC performance of five ancient DNA relatedness methods across increasing sequencing depth.](../figures/verified_20261224/badger2026_fig3_relatedness_benchmark_depth.png)

*BADGER benchmark: confusion matrices and 1−UOC performance of five ancient DNA relatedness methods across increasing sequencing depth.* Lefeuvre M, Marsolier J, Bon C et al. (2026). Evaluating the performance of ancient DNA genetic relatedness estimation methods using high-fidelity pedigree simulations. *Genome Biology* 27, Fig. 3. [doi:10.1186/s13059-026-04016-y](https://doi.org/10.1186/s13059-026-04016-y). Licence: CC BY 4.0; reproduced unchanged.

![BADGER benchmark: performance of relatedness methods as modern human contamination rises, with confusion matrices at 5% contamination.](../figures/verified_20261224/badger2026_fig5_relatedness_contamination.png)

*BADGER benchmark: performance of relatedness methods as modern human contamination rises, with confusion matrices at 5% contamination.* Lefeuvre M, Marsolier J, Bon C et al. (2026). Evaluating the performance of ancient DNA genetic relatedness estimation methods using high-fidelity pedigree simulations. *Genome Biology* 27, Fig. 5. [doi:10.1186/s13059-026-04016-y](https://doi.org/10.1186/s13059-026-04016-y). Licence: CC BY 4.0; reproduced unchanged.

## Checks that do apply to plants, with limits

The PMDtools strategy already in the catalogue applies directly to plants: compare PCA or *f*-statistics before and after PMD filtering, and treat a clear shift as a warning of modern-like reads. This comparison provides a qualitative check with no invented numerical threshold.

Extraction and library blanks should be processed and sequenced. When citing wet-lab methods, keep the scope of Latorre et al. (2020; abstract; doi:10.1002/cppb.20121) accurate: it is a plant aDNA isolation, library, and bioinformatics protocol, and must not be miscited under a wrong title as a generic “dedicated pre-PCR lab” paper. Separately, treating a grape-wine laboratory as a modern-grape DNA risk is a practical caution carried over from the existing WORKFLOW and was not drawn from the papers above; it stays a laboratory practice note and does not represent a published rate.

## Claim–source table

| Claim | Source | Quoted sentence or figure/table | What was read |
|---|---|---|---|
| hapCon estimates contamination for male modern humans using haploid X chromosomes | doi:10.1093/bioinformatics/btac390 | Abstract / results sentences quoted above | Full text (PMC9344841) |
| README: hapCon estimates contamination for male aDNA samples | https://github.com/hringbauer/hapROH | README sentence quoted above | README (2,332 bytes) |
| A grape recipe based on hapCon | — | — | Not in the opened sources; **not claimed** |
| AuthentiCT: present-day contamination in ss-library aDNA from damage patterns; as few as 10,000 mapped sequences | doi:10.1186/s13059-020-02123-y | Abstract sentences quoted above | Abstract |
| AuthentiCT only for ss libraries; not for UDG-treated samples or deaminated-only filtered datasets; assumes contaminant is not deaminated | https://github.com/StephanePeyregne/AuthentiCT | README sentences quoted above | README (6,021 bytes) |
| Latorre et al. 2020 is a plant aDNA isolation, library and bioinformatics protocol | doi:10.1002/cppb.20121 | Title; abstract | Abstract |
| schmutzi contDeam can be used on nuclear as well as mitochondrial aDNA, at the user’s own risk, under the README Nuclear conditions; DICE is recommended for nuclear samples; the default candidate library is 197 human mitogenomes | doi:10.1186/s13059-015-0776-0 ; official README | Sentences quoted above, including “nuclear and mitonchondrial” [sic] and “use this at your own risk” | README re-fetched 2026-11-15 CST (38,285 bytes, sha256 e85cb02b…); EuropePMC abstract |
| Whether grape nuclear libraries meet the README conditions (molecule count, endogenous deamination, contaminant deamination, 5′/3′ independence) | — | — | Not tested in this update; **[待确认]** |