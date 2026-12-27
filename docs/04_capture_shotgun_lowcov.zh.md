# 4. 捕获还是鸟枪法，以及低覆盖度分型

古 DNA 文库通过第一轮真实性核查之后，紧接着要面对两个实际决策：一是继续加深鸟枪法测序还是转做靶向捕获，二是在低覆盖度下怎样做基因型分型与补全，以及哪些做法应该避开。本章列出的所有命令都直接取自核查时打开过的论文或软件 README。这些都不是我们跑过的葡萄默认值。

## 已核查葡萄古 DNA 文献中的捕获与鸟枪法

Ramos-Madrigal 等（2019，摘要）和 Cohen 等（2023，全文）在考古葡萄种子上都采用了“target-enriched genome-wide sequencing”（靶向富集的全基因组测序）。现有目录已记录针对葡萄 SNP 面板的液相捕获。实际探针数量不能靠猜，必须看原文方法。在 2026-11-15 CST 重新打开的 Cohen 等（2023）全文中（PMC10151551，121,375 字节，sha256 92a5f83fb2bfe4e1c17175ca745f7ad2d0464c4172ebff2eff46f5de4f2f6805），作者写明样本 A31–A37 的文库“were enriched for a set of 10,207 SNPs according to Ramos-Madrigal et al. ( 22 ) and Laucou et al. ( 28 ).”。因此，10,207 这一数字只取自 Cohen 等（2023）。由于 2026-11-15 CST 当天没有重新打开 Ramos-Madrigal 等（2019）和 Laucou 等（2018）的全文，两篇原文是否直接印出了这个数字仍标 **[待确认]**。Noraz 等（2026，2026-11-15 CST 重开全文，PMC13013926）里也没有出现 10,207 这一数字。现有目录中原本把 10,207 归为 Ramos-Madrigal 或 Laucou 原文事实、或同时把 Noraz 列为该数出处的条目本次不作改动，只在目录末尾追加勘误行，按 Cohen 原文措辞留档。

Noraz 等（2026，全文）报告了 49 粒考古葡萄种子的“genome-wide ancient DNA data”（全基因组古代 DNA 数据），但其中哪些文库做了捕获、哪些走了鸟枪法，必须核对论文的 Methods，不能单凭摘要下判断（若只依据摘要作此区分，标 **[待确认]**）。从通用富集方法看，Carpenter 等（2013，摘要；doi:10.1016/j.ajhg.2013.10.002）的《Pulling out the 1%: Whole-Genome Capture for the Targeted Enrichment of Ancient DNA Sequencing Libraries》讨论的是全基因组捕获方法，所用数据集偏向人类。这篇文献只作捕获方法引用。它不涉及葡萄探针设计。

结合上述文献，现有 WORKFLOW 采用两步分流：先做浅层鸟枪法测序或小规模筛查，测出内源 DNA 比例和末端损伤；确认文库可用后，再决定加深测序还是做靶向捕获，随后重新比对、去重并进入分型。在我们打开的所有文献中，没有任何一篇给出葡萄种子“必须”转做捕获的统一数值门槛（**[待确认]**）。这一步目前没有公开硬指标。另有两篇植物古 DNA 文献落在测序路线选择的上游：Wales 等（2012，摘要；doi:10.1371/journal.pone.0045644）报道了“a cost-effective assay to prescreen ancient plant remains destined for shotgun sequencing.”（面向鸟枪法测序的低成本古代植物遗存预筛查方法），解决的是植物材料预筛查，不含葡萄捕获设计；Bolognesi 等（2025，全文）研究如何在建库和测序前尽可能提高考古葡萄种子的可处理古 DNA 回收量，这类提取端优化无法替代筛查之后在捕获与鸟枪法之间的取舍。

![杂交捕获的原理：带标记的探针与目标 DNA 片段结合，随后被捕获并测序。](../figures/verified_20261224/S06_capture2021_fig1_hybridisation_capture_schematic.png)

*杂交捕获的原理：带标记的探针与目标 DNA 片段结合，随后被捕获并测序。* Armbrecht L 等（2021），*Scientific Reports* 11，Fig. 1。[doi:10.1038/s41598-021-82578-6](https://doi.org/10.1038/s41598-021-82578-6)（PMC7864908）。许可：CC BY 4.0；从已发表原图裁出，其余内容未改动。

## 比对与长度过滤提醒（WORKFLOW 中已有记录）

现有 WORKFLOW 在 Illumina 数据上使用 `bwa aln -l 1024` 关闭种子搜索，出处是 Schubert 等（2012；2026-11-15 CST 打开全文，PMC3468387，152,427 字节，sha256 2fc0c97a91215a7488720f247b5fbf86ba42812417770f2ca603617764f77585；doi:10.1186/1471-2164-13-178）。该文原话为：“For both Illumina and Helicos sequencing data, the seed was disabled in the optimized set of mapping parameters (−l 1024).” 同一篇论文谈到 BWA 时也明确写出：“These thresholds may be manipulated using the -n option, with a default value of 0.04.” 像 `-n 0.01 -o 2` 这样的参数组合，WORKFLOW 中仍归入人类古 DNA 领域的通行做法，Green 等（2010）的原始出处标为 **[待确认]**，它并不属于 Schubert 等写明的默认值。本章不把这些参数混成新的“葡萄默认值”。

长度过滤参数同样要区分课题组历史脚本与软件自身默认值。REMOVALS.md 记录了两份已经移除的旧脚本：原先的捕获生成脚本使用 `-l 1024 -n 0.01` 和 AdapterRemoval `--minlength 25`，原先的双链 DNA（dsDNA）预处理脚本使用 `-l 1000`，并在第 12 行写了 `--minlength 30`。现有 WORKFLOW 给 AdapterRemoval 设定的默认值是 `--minlength 30`。不过我们在 2026-11-15 CST 打开软件官方文档确认，AdapterRemoval 自身的长度默认值其实是 15：v2.3.4 手册（`AdapterRemoval.1`）在 `--minlength` 下写着“Defaults to 15.”，3.0.2 在线手册（https://adapterremoval.readthedocs.io/en/v3.0.2/manpage.html）在 `--min-length` 下也是同一句“Defaults to 15.”。以上数值都不在这里当作新标准。

## 低覆盖度基因型分型

在低覆盖度数据上，现有目录首选的依然是基于似然的 ANGSD（Korneliussen, Albrechtsen and Nielsen 2014，doi:10.1186/s12859-014-0356-4；README 见 https://github.com/ANGSD/angsd，已打开，1,271 字节）。覆盖度很低时不要强行做二倍体硬分型。用 sequenceTools 的 `pileupCaller`（README 已打开）做伪单倍体随机抽取会丢掉个体内杂合信息，不能直接拿来估计杂合度。这两点都属于本仓库的教学判断，并未写在已打开的 ANGSD 或 sequenceTools 摘要或 README 原文里。遇到单链文库时，现有 WORKFLOW 指向 `pileupCaller --singleStrandMode`；已打开的 sequenceTools README 将 `--singleStrandMode` 标为实验性功能，并说明其用于合并后的读段，正式运行前应再次核对该 README。

![两种基因型推断方法对古基因组填充的影响：现代基因组的主成分分析及七个古代个体的投影，区分一致的填充结果与 ATLAS、bcftools 不一致的结果。](../figures/verified_20261224/imputation2024_fig2_pca_genotype_callers.png)

*两种基因型推断方法对古基因组填充的影响：现代基因组的主成分分析及七个古代个体的投影，区分一致的填充结果与 ATLAS、bcftools 不一致的结果。* Garrido Marques A, Rubinacci S, Malaspinas AS 等（2024），*Scientific Reports* 14，Fig. 2。[doi:10.1038/s41598-024-56584-3](https://doi.org/10.1038/s41598-024-56584-3)。许可：CC BY 4.0；原样转载，未改动。

## 基因型补全尚未在葡萄上就绪

Rubinacci 等（2023，全文，PMC10335927；doi:10.1038/s41588-023-01438-3）在论文中将 GLIMPSE2 描述为对“low-coverage sequencing data from 150,119 UK Biobank genomes.”进行基因型补全。这是一套人类数据集。GLIMPSE 的 README（https://github.com/odelaneau/GLIMPSE，4,057 字节）记录的是基于单倍型参考面板的低覆盖度补全流程。现有 WORKFLOW 已经作出硬性限制：必须在现代葡萄样本上下采样至古代深度、完成预先登记的准确率测试（AM17，项目 20）之后，才允许对葡萄开展补全。在真正开跑测试之前，预登记方案还必须锁死深度网格、按 MAF 分档的 *r*² 以及通过线，且参考面板必须排除测试个体的克隆和一级亲属（这是本仓库的设计要求，作为书面方案仍标 **[待确认]**）。本章既不编造一套葡萄 GLIMPSE2 参数，也不把英国生物银行的准确率指标套用到葡萄上。

![KIN 在不同测序覆盖度下对 IBD 估计的评测，按亲缘关系类型展示（误差线为 1 个标准差）。](../figures/verified_20261224/kin2023_fig4_ibd_accuracy_by_coverage.png)

*KIN 在不同测序覆盖度下对 IBD 估计的评测，按亲缘关系类型展示（误差线为 1 个标准差）。* Popli D, Peyrégne S, Peter BM（2023），*Genome Biology* 24，Fig. 4。[doi:10.1186/s13059-023-02847-7](https://doi.org/10.1186/s13059-023-02847-7)。许可：CC BY 4.0；原样转载，未改动。

![BADGER 评测：随测序深度增加，五种古 DNA 亲缘关系推断方法的混淆矩阵与 1−UOC 综合表现。](../figures/verified_20261224/badger2026_fig3_relatedness_benchmark_depth.png)

*BADGER 评测：随测序深度增加，五种古 DNA 亲缘关系推断方法的混淆矩阵与 1−UOC 综合表现。* Lefeuvre M, Marsolier J, Bon C 等（2026），*Genome Biology* 27，Fig. 3。[doi:10.1186/s13059-026-04016-y](https://doi.org/10.1186/s13059-026-04016-y)。许可：CC BY 4.0；原样转载，未改动。

## 亲缘关系推断工具需要葡萄专属校准

READv2（doi:10.1186/s13059-024-03350-3；README 已打开）和 KIN（doi:10.1186/s13059-023-02847-7；README 已打开）都用于从低覆盖度数据推断个体间的亲缘关系。但它们在葡萄上不能直接照搬。Noraz 等（2026，2026-11-15 CST 重开全文，PMC13013926）在 Methods 里介绍完 READv2 的 P0 计算步骤后明确提示：“This procedure was, however, originally developed for human data and may, thus, not immediately apply to species with high heterozygosity and mixed sexual and clonal reproduction systems, such as grapevine.” 这句警示针对的是该文中使用的 READv2，不是 KIN 的 README 原句。

核对 KIN 仓库的 README（2026-11-15 CST 重新抓取自 https://raw.githubusercontent.com/DivyaratanPopli/Kinship_Inference/master/README.md，8,590 字节，sha256 d8fb5c88f50e0ae5cd7528621e6db2b530b0f44233ab6ea58d6e887eb4ee488c）时要注意两处细节。参数 `-N` 写在“Running KINgaroo”标题下，没有放在“Running KIN”节里，原文为：“N: Total number of chromosome pairs. Default=22”。文档没有写明 22 是人类常染色体数。同一节还注明输入 BAM 文件的染色体为“chromosomes (represented by 1,2,..,X,Y)”，而葡萄参考基因组组装通常采用 chr01 这类命名；点出这一命名差异属于本仓库的避坑提醒，并不在 KIN 的 README 原文之中。

把 KINgaroo 参数调成 `-N 19`，依据的是 Canaguier 等（2017；2026-11-15 CST 打开全文，PMC5612791，86,734 字节，sha256 69beb1622f4a32a070df0b4798752d6856c9d28fa46c00e74d2d9573c7bccca4；doi:10.1016/j.gdata.2017.09.002；出版年份 2017）的《A new version of the grapevine reference genome assembly (12X.v2) and of its annotation (VCost.v3)》。作者在文中写明：“The v2 chromosome assembly therefore consists of 19 chromosome sequences (chr01 to chr19) and one chromosome random pseudo-molecule (chr00).” 将 KINgaroo 设为 `-N 19` 以对应这 19 条组装染色体，是本仓库根据该句作出的判断；KIN 的 README 里既未提及葡萄，也没有把 19 写成 Vitis 的工具默认值（**[待确认]**）。另外，Jaillon 等（2007）的摘要（doi:10.1038/nature06148；2026-11-15 CST 通过 EuropePMC core 打开）并未给出染色体数目。因此没有采用该文作为 19 的出处。

Noraz 等（2026）已经发表了一套葡萄 READv2 校准方案：P0 = 0.238，仅适用于 *V. vinifera* subsp. *vinifera* / ACG 材料，*sylvestris* 另设阈值；假阳性率为 0.4%，克隆识别结果为 99.3% / 94.6%，其中“identical”类别由伪单倍化重复样本构造。这套校准本身是否下采样到了古 DNA 深度目前仍标 **[待确认]**（尚未打开 supplementary figure 17 / data 26）。READv2 默认的中位数归一化假定大多数样本对彼此无关。克隆比例高的样本集很容易违背这一前提。因此，固定 P0 并按群体分开分析会更稳妥（这是受该文启发形成的本仓库判断）。

如果要在葡萄上运行 KIN 或重新校准 READv2，最低限度的验证设计必须包含现代克隆对与亲属对，将其下采样到匹配深度，套用预登记的通过规则，同时记录种子组织来源。种皮还是胚会影响“完全相同”的判定。这条组织来源提醒已见于 WORKFLOW，但对 *Vitis* 仍标 **[待确认]**（对应英文中的“genetically identical”判定）。在古代测序深度下，基于现代 SNP 建立的 KING 硬分型门槛不能直接拿来替代。

## 论断与出处对照表

下表汇总了本章各项论断与核查记录。英文原版对照表见 [04_capture_shotgun_lowcov.md](04_capture_shotgun_lowcov.md)。

| 论断 | 出处 | 引文或图表位置 | 实际核查内容 |
|---|---|---|---|
| Ramos-Madrigal 2019 与 Cohen 2023 均对考古葡萄种子采用了靶向富集的全基因组测序 | doi:10.1038/s41477-019-0437-5 ; doi:10.1073/pnas.2213563120 | 第 1 章所引摘要原句 | 摘要；全文（PMC10151551） |
| Cohen 2023 的 Methods 写明 10,207 个 SNP 捕获面板，并在文中归源至 Ramos-Madrigal 等与 Laucou 等；Noraz 2026 中未见该数 | doi:10.1073/pnas.2213563120 (PMC10151551) | “enriched for a set of 10,207 SNPs according to Ramos-Madrigal et al. ( 22 ) and Laucou et al. ( 28 ).” | 2026-11-15 CST 重开 Cohen 2023 全文（121,375 字节，sha256 92a5f83f…）。Ramos-Madrigal / Laucou 原文措辞 **[待确认]**。Noraz 2026 全文中无“10,207” |
| Noraz 2026 报告了 49 粒种子的全基因组古 DNA；捕获与鸟枪法细节不能仅凭摘要断定 | doi:10.1038/s41467-026-70166-z | 摘要原语“genome-wide ancient DNA data” | 已重开全文；若仅依据摘要作 Methods 区分则标 **[待确认]** |
| Wales 2012：面向鸟枪法测序的古代植物遗存预筛查方法 | doi:10.1371/journal.pone.0045644 | 标题 | 摘要 |
| Schubert 2012：使用 −l 1024 关闭种子搜索；BWA -n 默认值为 0.04 | doi:10.1186/1471-2164-13-178 | 上文所引原句 | 2026-11-15 CST 打开全文（PMC3468387） |
| AdapterRemoval 默认长度阈值为 15；v2.3.4 选项名为 --minlength，3.0.2 手册为 --min-length | AdapterRemoval v2.3.4 手册；https://adapterremoval.readthedocs.io/en/v3.0.2/manpage.html | “Reads shorter than this length are discarded following trimming. Defaults to 15.” | 2026-11-15 CST 打开 v2.3.4 `AdapterRemoval.1`（19,302 字节，sha256 b40e886f…）与 3.0.2 手册（73,940 字节，sha256 72a82265…） |
| 原双链 DNA 预处理脚本（已移除，见 REMOVALS.md）第 12 行使用 --minlength 30（即 WORKFLOW 默认值）；原捕获生成脚本使用 --minlength 25 | 清单脚本，commit b6e4302e | REMOVALS.md 所引脚本行 | 逐文件通读仓库克隆清单 |
| GLIMPSE2 对 150,119 个英国生物银行基因组（人类）进行低覆盖度补全 | doi:10.1038/s41588-023-01438-3 | 标题 / 摘要 | 全文（PMC10335927）+ README（4,057 字节） |
| 现成的葡萄 GLIMPSE2 参数方案，或将英国生物银行准确率照搬为葡萄准确率 | — | — | **不作主张（Not claimed）** |
| 极低覆盖度下不要强行做二倍体硬分型；伪单倍体抽样不能用作杂合度估计 | — | — | 本仓库的教学判断，不是已打开的 ANGSD 或 sequenceTools 摘要或 README 原句 |
| KINgaroo 参数 N：“Total number of chromosome pairs. Default=22” | KIN / KINgaroo README | “Running KINgaroo”节下原文 | 2026-11-15 CST 重取 README（8,590 字节，sha256 d8fb5c88…） |
| 12X.v2 组装包含 19 条染色体序列（chr01 至 chr19）及 1 条 chr00 | Canaguier et al. 2017, doi:10.1016/j.gdata.2017.09.002 | 上文所引原句 | 2026-11-15 CST 打开全文（PMC5612791） |
| 在葡萄上将 KINgaroo 设为 -N 19 | Canaguier 2017 + KINgaroo README | 本仓库判断，不是 KIN README 原句 | 作为 Vitis 工具默认值仍标 **[待确认]** |
| Noraz 2026 在葡萄背景下指出 READv2 流程“originally developed for human data” | doi:10.1038/s41467-026-70166-z | 上文所引 Methods 原句 | 2026-11-15 CST 重开全文（PMC13013926） |
| Noraz 2026 葡萄 READv2 校准：P0 = 0.238（仅 ACG / vinifera），sylvestris 另设阈值，FPR 0.4%，克隆识别 99.3%/94.6%；identical 类由伪单倍化重复构造 | doi:10.1038/s41467-026-70166-z | 全文（PMC13013926） | 全文；该校准是否下采样至古代深度仍标 [待确认] |