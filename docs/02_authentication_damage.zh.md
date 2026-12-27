# 2. 损伤鉴定

损伤模式用于检验比对上的读段是否像古代 DNA 分子。下文介绍的工具均来自本组教学章节实际查阅过的论文与 GitHub README。没有哪款工具能单独判定葡萄样本真实。

![胞嘧啶水解脱氨变成尿嘧啶，是古 DNA 片段末端 C→T 损伤的化学基础。](../figures/verified_20261224/S19_commons_cytosine_deamination_to_uracil.png)

*胞嘧啶水解脱氨变成尿嘧啶，是古 DNA 片段末端 C→T 损伤的化学基础。* Yikrazuul。[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:DesaminierungCtoU.png)。许可：Public domain；原样转载，未改动。

## mapDamage 与 mapDamage2

mapDamage 最早见于 Ginolhac 等（2011，doi:10.1093/bioinformatics/btr347；印刷刊期 2011 年，在线发表于 2011 年 6 月 9 日）的原始论文 “mapDamage: testing for damage patterns in ancient DNA sequences”，此处查阅了论文摘要，并在 Crossref 与 EuropePMC 上完成了题名核对。随后，Jónsson 等（2013，doi:10.1093/bioinformatics/btt193；2026-11-15 CST 重开摘要，全文此前记录为 PMC3694634）发布 mapDamage 2.0，提供古代 DNA 损伤参数的快速近似贝叶斯估计（“fast approximate Bayesian estimates of ancient DNA damage parameters”）。同一摘要写道：“Our model enables rescaling base quality scores according to their probability of being damaged.” 该模型可按受损概率重标定碱基质量。不过，2026-11-15 CST 打开的 GitHub README（https://github.com/ginolhac/mapDamage，1,995 字节，sha256 b87e12ee9e574c25b4c696fa3cab31697a43fcbaf3ce4c6531a534bf55aad3e6）只在指向专门文档页时提及 “plotting, modeling, and rescaling”，本身并未描述能够调整碱基质量的命令模式。因此，碱基质量值重标定应引自 mapDamage 2.0 论文摘要，不引自该 README。

本仓库已经带有一个薄封装脚本 `scripts/run_mapdamage.sh`，其命令模板形式为 `mapDamage -i <BAM> -r <REF> -d <OUT> --merge-reference-sequences`。这里的尖括号内容只作占位符。该脚本第 6 行的实际逐字命令是 `mapDamage -i "$BAM" -r "$REF" -d "$OUT" --merge-reference-sequences`。目前建议保留这个封装（见 REMOVALS.md），但正式运行前仍需细读 mapDamage 2.0 文档，不能用它直接代替文档。

![不同参考基因组差异程度下，读段末端的 C→T 与 G→A 损伤曲线。](../figures/verified_20261224/G06_M068_adna_ct_damage_curves_PMC13895151_fig2.png)

*不同参考基因组差异程度下，读段末端的 C→T 与 G→A 损伤曲线。* Guinet B, Sharif B, van der Valk T（2026），*mSystems*，Fig. 2。[doi:10.1128/msystems.00951-26](https://doi.org/10.1128/msystems.00951-26)（PMC13895151）。许可：CC BY 4.0；由 WebP 转为 PNG，内容未改动。

## PMDtools、DamageProfiler 与 pyDamage

Skoglund 等（2014，摘要；doi:10.1073/pnas.1318934111）提出利用死后损伤将内源古代 DNA 与现代污染区分开的方法，这也是 PMDtools 的方法学基础（https://github.com/pontussk/PMDtools；已打开 README，3,897 字节）。DamageProfiler（Neukamm 等 2021，doi:10.1093/bioinformatics/btab190；README 位于 https://github.com/Integrative-Transcriptomics/DamageProfiler，3,850 字节，2026-11-15 CST 已打开）是一款损伤模式计算工具，也收录在 nf-core/eager 的 README 文档中。pyDamage（Borry 等 2021，doi:10.7717/peerj.11845；已打开 README）则按 contig 估计损伤，在论文和 README 中定位于宏基因组场景。已查阅的论文与 README 都不支持将它当成竞争性比对工具来讲解。它也不是葡萄专用的鉴定工具。

![三种古 DNA 建库方法的关键步骤：BEST（双链）、ssDNA2.0（单链）与 Santa Cruz Reaction。](../figures/verified_20261224/S14_library2021_fig1_library_prep_methods.png)

*三种古 DNA 建库方法的关键步骤：BEST（双链）、ssDNA2.0（单链）与 Santa Cruz Reaction。* Kapp JD, Green RE, Shapiro B（2021），*Journal of Heredity* 112，Fig. 1。[doi:10.1093/jhered/esab012](https://doi.org/10.1093/jhered/esab012)（PMC8141684）。许可：CC BY 4.0；从已发表原图裁出，其余内容未改动。

## 文库类型与 UDG 处理

本次查阅的 Briggs 与 Rohland 摘要能支持一条基本判断：死后损伤主要集中在 DNA 分子末端。至于按文库类型细分的损伤特征，例如双链文库呈现 5 端 C-to-T 与 3 端 G-to-A、单链文库两端均呈现 C-to-T、半 UDG 处理后末端一两个碱基残留损伤，在本组教学章节打开的文本里并未展开，现有 WORKFLOW.md 中也没有写明这一对应关系。因此，这些细分对应模式仍标为 **[待确认]**，待直接查阅明确给出相关表述的文献后再补实。若依据摘要引用 Rohland 等（2015，doi:10.1098/rstb.2013.0624）讨论半 UDG，表述应严格贴合该文原话。本章不编造葡萄专用的修剪长度。像半 UDG 处理后两端各修剪 2 nt 这类常见做法，除非有直接读过的文献针对相应文库类型给出了具体数字，否则仍属于实验室自行决定的操作参数（作为葡萄默认值标为 **[待确认]**）。

## 全 UDG 与甲基化：Briggs 2010 到底说了什么

Briggs 等（2010，全文，PMC2847228；doi:10.1093/nar/gkp1163）在 “Removal of deaminated cytosines and detection of in vivo methylation in ancient DNA”（去除古代 DNA 中的脱氨胞嘧啶并检测体内甲基化）一文中证明，USER（UDG 加内切酶 VIII）可去除古代 DNA 中的尿嘧啶，原文同时指出：“Neandertal DNA retains in vivo patterns of CpG methylation.” 这项发现出自尼安德特人 DNA。结论也只涉及 CpG 甲基化。本组教学章节打开的文献里，没有任何来源把这种残余 C-to-T 现象推广到植物的 CG、CHG 或 CHH 上下文。因此，任何涉及植物上下文的此类说法均标为 **[待确认]**，需等真正读到相关植物文献后再作定论。现有 WORKFLOW 中关于植物 CG/CHG/CHH 的那句话，本章不作为已核实事实沿用。

## 标本馆样本的损伤动力学

Weiß 等（2016，摘要与全文，PMC4929915；doi:10.1098/rsos.160239）是一项植物标本馆损伤研究，已核对题名为 “Temporal patterns of damage and decay kinetics of DNA retrieved from plant herbarium specimens”。后续相关工作包括 Porrelli 等（2026，已打开摘要；doi:10.1093/gigascience/giag026），题为 “Patterns of aDNA damage through time and environments: lessons from herbarium specimens”。两者均非考古葡萄种子数据集。不过，它们都与历史植物 DNA 的降解规律有关。

![用 DNAharvester 做遗传学性别判定：11 个已发表人类样本（涵盖五种核型）的 X/常染色体（Rx）与 Y/常染色体（Ry）读段深度比。](../figures/verified_20261224/dnaharvester2026_fig5_genetic_sex_determination.png)

*用 DNAharvester 做遗传学性别判定：11 个已发表人类样本（涵盖五种核型）的 X/常染色体（Rx）与 Y/常染色体（Ry）读段深度比。* Sharif MB, Kutschera VE, Oskolkov N 等（2026），*Bioinformatics* 42，Fig. 5。[doi:10.1093/bioinformatics/btag782](https://doi.org/10.1093/bioinformatics/btag782)。许可：CC BY 4.0；原样转载，未改动。

## 论断与出处对照表

英文原版对照表见 [02_authentication_damage.md](02_authentication_damage.md)。

| 论断 | 出处 | 引述原句或图表 | 实际查阅范围 |
|---|---|---|---|
| mapDamage 用于检测古代 DNA 序列中的损伤模式 | doi:10.1093/bioinformatics/btr347 | 题名；摘要 | EuropePMC 摘要与 Crossref 题名，2026-11-15 CST |
| mapDamage 2.0：古代 DNA 损伤参数的近似贝叶斯估计；碱基质量重标定引自论文摘要，不引自 README | doi:10.1093/bioinformatics/btt193 | 摘要：“Our model enables rescaling base quality scores according to their probability of being damaged.” | 2026-11-15 CST 重开摘要（EuropePMC）；全文此前记录为 PMC3694634。README（1,995 字节，sha256 b87e12ee9e574c25b4c696fa3cab31697a43fcbaf3ce4c6531a534bf55aad3e6）仅在指向文档页时提及“rescaling” |
| PMDtools / Skoglund 2014：利用死后损伤区分内源古代 DNA 与现代污染 | doi:10.1073/pnas.1318934111 ; https://github.com/pontussk/PMDtools | 摘要；README | 摘要与 README（3,897 字节） |
| DamageProfiler 是一种损伤模式计算工具，同时见于 nf-core/eager README | doi:10.1093/bioinformatics/btab190 ; https://github.com/Integrative-Transcriptomics/DamageProfiler | 论文题名；2026-11-15 CST 打开的 README（3,850 字节） | 论文 DOI、DamageProfiler README 及 nf-core/eager README |
| Briggs 2010：USER 去除尿嘧啶；尼安德特人 DNA 保留体内 CpG 甲基化模式 | doi:10.1093/nar/gkp1163 | 见上文引述原句 | 全文（PMC2847228） |
| 植物 CG/CHG/CHH 上下文经全 UDG 处理后的残余 C-to-T 损伤 | — | — | 本次更新未读到植物原始文献；**[待确认]** |
| Weiß 2016：植物标本馆 DNA 的损伤模式与降解动力学 | doi:10.1098/rsos.160239 | 题名 | 摘要与全文（PMC4929915） |