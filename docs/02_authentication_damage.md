# 2. Authentication and damage

Damage patterns test whether mapped reads behave like ancient molecules. The tool summaries below draw directly from the papers and GitHub READMEs checked for these chapters. None of these tools, on its own, can declare a grape sample authentic.

![Hydrolytic deamination of cytosine to uracil, the chemical basis of the C-to-T damage at the ends of ancient DNA fragments.](../figures/verified_20261224/S19_commons_cytosine_deamination_to_uracil.png)

*Hydrolytic deamination of cytosine to uracil, the chemical basis of the C-to-T damage at the ends of ancient DNA fragments.* Yikrazuul. [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:DesaminierungCtoU.png). Licence: Public domain; reproduced unchanged.

## mapDamage and mapDamage2

Ginolhac et al. (2011; doi:10.1093/bioinformatics/btr347; print year 2011, online 9 June 2011) published the original mapDamage paper, “mapDamage: testing for damage patterns in ancient DNA sequences,” verified here from its abstract and title-matched on Crossref and EuropePMC. Jónsson et al. (2013; doi:10.1093/bioinformatics/btt193; abstract re-opened 2026-11-15 CST, with full text previously recorded as PMC3694634) followed with mapDamage 2.0, described as providing “fast approximate Bayesian estimates of ancient DNA damage parameters.” The same abstract states: “Our model enables rescaling base quality scores according to their probability of being damaged.” By contrast, the GitHub README at https://github.com/ginolhac/mapDamage (opened 2026-11-15 CST; 1,995 bytes; sha256 b87e12ee9e574c25b4c696fa3cab31697a43fcbaf3ce4c6531a534bf55aad3e6) mentions “plotting, modeling, and rescaling” only as a pointer to its dedicated documentation page and does not describe a command mode for adjusting base qualities. Quality-score rescaling is therefore cited from the mapDamage 2.0 paper abstract, not from the README.

This repository already includes a thin wrapper, `scripts/run_mapdamage.sh`, built around the command template `mapDamage -i <BAM> -r <REF> -d <OUT> --merge-reference-sequences`. Those angle-bracket tokens are placeholders; the verbatim command on line 6 of `scripts/run_mapdamage.sh` is `mapDamage -i "$BAM" -r "$REF" -d "$OUT" --merge-reference-sequences`. The wrapper is proposed to be kept (see REMOVALS.md), though it is no substitute for reading the mapDamage 2.0 documentation before a production run.

![C-to-T and G-to-A damage curves at read ends under different levels of reference genome divergence.](../figures/verified_20261224/G06_M068_adna_ct_damage_curves_PMC13895151_fig2.png)

*C-to-T and G-to-A damage curves at read ends under different levels of reference genome divergence.* Guinet B, Sharif B, van der Valk T (2026). *mSystems*, Fig. 2. [doi:10.1128/msystems.00951-26](https://doi.org/10.1128/msystems.00951-26) (PMC13895151). Licence: CC BY 4.0; converted from WebP to PNG, content unchanged.

## PMDtools, DamageProfiler and pyDamage

Skoglund et al. (2014; abstract; doi:10.1073/pnas.1318934111) introduced a method that relies on post-mortem damage to separate endogenous ancient DNA from modern contamination, forming the basis of PMDtools (https://github.com/pontussk/PMDtools; README opened, 3,897 bytes). DamageProfiler (Neukamm et al. 2021; doi:10.1093/bioinformatics/btab190; README at https://github.com/Integrative-Transcriptomics/DamageProfiler, 3,850 bytes, opened 2026-11-15 CST) is a damage-pattern calculator also documented in the nf-core/eager README. A third tool, pyDamage (Borry et al. 2021; doi:10.7717/peerj.11845; README opened), estimates damage per contig and is described for metagenomic use. Neither the paper nor the README reviewed here supports teaching pyDamage as a competitive-mapping tool, and it is not a grape-specific authenticator.

![Key steps of three ancient DNA library preparation methods: BEST (double-stranded), ssDNA2.0 (single-stranded) and the Santa Cruz Reaction.](../figures/verified_20261224/S14_library2021_fig1_library_prep_methods.png)

*Key steps of three ancient DNA library preparation methods: BEST (double-stranded), ssDNA2.0 (single-stranded) and the Santa Cruz Reaction.* Kapp JD, Green RE, Shapiro B (2021). *Journal of Heredity* 112, Fig. 1. [doi:10.1093/jhered/esab012](https://doi.org/10.1093/jhered/esab012) (PMC8141684). Licence: CC BY 4.0; cropped from the published figure, content otherwise unchanged.

## Library type and UDG treatment

The Briggs and Rohland abstracts reviewed here support the general point that post-mortem damage is concentrated at molecule ends. In the text read for these chapters, however, those abstracts do not lay out the protocol-specific mapping (5-prime C-to-T and 3-prime G-to-A in double-stranded libraries; C-to-T at both ends in single-stranded libraries; residual damage in the terminal one or two bases under UDG-half treatment), nor does that mapping appear in the existing WORKFLOW.md. Those more specific patterns remain **[待确认]** until a source stating them directly is examined. When the abstract of Rohland et al. (2015; doi:10.1098/rstb.2013.0624) is used to cite UDG-half, the description should stay within that paper’s own wording; this chapter does not invent grape-specific trim lengths. Defaults such as trimming 2 nt from each end after UDG-half remain laboratory decisions unless a directly checked source gives that number for the library type in use (**[待确认]** as a grape default).

## Full UDG and methylation: what Briggs 2010 actually says

In “Removal of deaminated cytosines and detection of in vivo methylation in ancient DNA,” Briggs et al. (2010; full text, PMC2847228; doi:10.1093/nar/gkp1163) show that USER (UDG plus endonuclease VIII) removes uracils from ancient DNA and that “Neandertal DNA retains in vivo patterns of CpG methylation.” That result comes from Neandertal DNA and addresses CpG methylation specifically. None of the sources examined for these chapters extends that residual C-to-T observation to plant CG, CHG, or CHH contexts, so any such plant-context claim remains **[待确认]** until a plant paper is read for it. The existing WORKFLOW sentence on plant CG/CHG/CHH is therefore not repeated here as an established fact.

## Herbarium damage kinetics

Weiß et al. (2016; abstract and full text, PMC4929915; doi:10.1098/rsos.160239), title-matched as “Temporal patterns of damage and decay kinetics of DNA retrieved from plant herbarium specimens,” report a plant-herbarium damage study. A later herbarium-damage paper, Porrelli et al. (2026; doi:10.1093/gigascience/giag026; abstract opened), is titled “Patterns of aDNA damage through time and environments: lessons from herbarium specimens.” Neither is a grape archaeological-pip dataset, though both are relevant to how historical plant DNA degrades.

![Genetic sex determination with DNAharvester: X/autosome (Rx) versus Y/autosome (Ry) read-depth ratios for 11 published human samples covering five karyotypes.](../figures/verified_20261224/dnaharvester2026_fig5_genetic_sex_determination.png)

*Genetic sex determination with DNAharvester: X/autosome (Rx) versus Y/autosome (Ry) read-depth ratios for 11 published human samples covering five karyotypes.* Sharif MB, Kutschera VE, Oskolkov N et al. (2026). DNAharvester: a nextflow pipeline for analysing highly degraded DNA from ancient and historical specimens. *Bioinformatics* 42, Fig. 5. [doi:10.1093/bioinformatics/btag782](https://doi.org/10.1093/bioinformatics/btag782). Licence: CC BY 4.0; reproduced unchanged.

## Claim–source table

| Claim | Source | Quoted sentence or figure/table | What was read |
|---|---|---|---|
| mapDamage tests damage patterns in ancient DNA sequences | doi:10.1093/bioinformatics/btr347 | Title; abstract | EuropePMC abstract + Crossref title, 2026-11-15 CST |
| mapDamage 2.0: approximate Bayesian estimates of aDNA damage parameters; quality-score rescaling from the paper abstract, not the README | doi:10.1093/bioinformatics/btt193 | Abstract: “Our model enables rescaling base quality scores according to their probability of being damaged.” | Abstract re-opened 2026-11-15 CST (EuropePMC); full text previously recorded as PMC3694634. README (1,995 bytes, sha256 b87e12ee…) mentions “rescaling” only as a pointer to the docs page |
| PMDtools / Skoglund 2014: separate endogenous aDNA from modern contamination with post-mortem damage | doi:10.1073/pnas.1318934111 ; https://github.com/pontussk/PMDtools | Abstract; README | Abstract + README (3,897 bytes) |
| DamageProfiler is a damage-pattern calculator also documented in the nf-core/eager README | doi:10.1093/bioinformatics/btab190 ; https://github.com/Integrative-Transcriptomics/DamageProfiler | Paper title / README as opened 2026-11-15 CST (3,850 bytes) | Paper DOI + DamageProfiler README and nf-core/eager README |
| Briggs 2010: USER removes uracils; Neandertal DNA retains in vivo CpG methylation | doi:10.1093/nar/gkp1163 | Sentences quoted above | Full text (PMC2847228) |
| Residual C-to-T after full UDG in plant CG/CHG/CHH contexts | — | — | Not read in a plant source in this update; **[待确认]** |
| Weiß 2016: damage and decay kinetics in plant herbarium DNA | doi:10.1098/rsos.160239 | Title | Abstract + full text (PMC4929915) |