# 3. 污染检查（以及为什么 hapCon 不是葡萄方案）

在葡萄研究实验室里，现代葡萄 DNA 和人类 DNA 同样构成污染隐患。本章涉及的工具均直接核对过原论文或官方 README。其中不少工具原本只针对人类数据编写。它们不能当作葡萄方法来直接复用。

![莱比锡马克斯·普朗克演化人类学研究所的洁净室里，研究人员采取措施防止尼安德特人 DNA 样本被污染。](../figures/verified_20261224/P_neanderthal_dna_extraction_mpi_eva.jpg)

*莱比锡马克斯·普朗克演化人类学研究所的洁净室里，研究人员采取措施防止尼安德特人 DNA 样本被污染。* 图片：Max Planck Institute for Evolutionary Anthropology（署名：National Human Genome Research Institute），2005 年。[Wikimedia Commons](https://commons.wikimedia.org/wiki/File%3ANeanderthal_DNA_extraction.jpg)。许可：Public domain；原样转载，未改动。

## hapCon 仅适用于现代男性人类 X 染色体

Huang 和 Ringbauer（2022，全文，PMC9344841；doi:10.1093/bioinformatics/btac390）将 hapCon 定位为专门估计现代男性人类古 DNA 污染的新方法（原文：“a new method to estimate contamination in aDNA for male modern humans.”）。该方法依托男性单倍体 X 染色体，使用 Li&Stephens 单倍型拷贝模型，将错配建模为错误或污染（原文：“utilizes a Li&Stephens haplotype copying model for haploid X chromosomes, with mismatches modeled as errors or contamination.”）。hapROH/hapCon 的官方 GitHub README（https://github.com/hringbauer/hapROH，2,332 字节，2026-11-15 CST 查阅）同样写明了适用对象：“hapCon is an extension of hapROH for estimating contamination rate for male aDNA samples.” 在本章核对过的文献与文档里，找不到对应的葡萄 X 染色体设计。本目录收录该工具只为防止误用。我们不编造葡萄版 hapCon 方案。

同系列工具 hapROH（Ringbauer 等 2021，全文，PMC8440622）依托单倍型参考面板，从低覆盖度数据中估计纯合连续区，其设计与测试全部基于人类数据。这里不把它当作现成的葡萄克隆历史工具。

## AuthentiCT：仅限单链文库，不适用于 UDG 处理或损伤过滤后的数据

Peyrégne 和 Peter（2020，摘要；doi:10.1186/s13059-020-02123-y）开发了 AuthentiCT，专门用于估计单链文库古 DNA 数据中的现代 DNA 污染比例（原文：“to estimate the proportion of present-day DNA contamination in ancient DNA datasets generated from single-stranded DNA libraries”）。它的推断完全依据死后损伤模式（原文：“based solely on the patterns of post-mortem damage”），最少从 10,000 条已比对序列就能获得检测效力（原文：“from as few as 10,000 mapped sequences”）。单看序列量要求，门槛并不高。

但它的建库和前处理限制很严。官方仓库 README（https://github.com/StephanePeyregne/AuthentiCT，6,021 字节）对此写得非常直白：“AuthentiCT only applies to sequences generated from single-stranded libraries and is not tailored for the more complex deamination patterns of sequences generated from double-stranded libraries. Also, it cannot estimate contamination from samples treated with Uracil-DNA Glycosylase (UDG) or other enzymes that alter the deamination patterns. For the same reason, it is not possible to estimate contamination in a filtered dataset of only deaminated sequences.” 具体到实验与分析上，双链文库的脱氨模式更为复杂，该工具并未针对其适配；经尿嘧啶-DNA 糖基化酶（Uracil-DNA Glycosylase，UDG）或其他改变脱氨模式的酶处理过的样本，不能拿它来估计污染；出于同样原因，已经过滤到只剩已脱氨序列的数据集也没法继续测算污染。同一份 README 还说明，该方法假定污染物本身没有发生脱氨（原文：“assumes that the contaminant is not deaminated.”）。

## schmutzi：在明确前提下可用于核基因组，风险自负

schmutzi（Renaud 等 2015，doi:10.1186/s13059-015-0776-0）是一套古 DNA 污染估计工具集。我们于 2026-11-15 CST 独立重新抓取了官方 README（https://raw.githubusercontent.com/grenaud/schmutzi/master/README.md，38,285 字节，sha256 e85cb02b3697c85f716ecc823079a86b1671bd7972356d7a84bcf0e072d28f62）。这份文档对核基因组的态度并不一刀切。按照 README 的说法，contDeam 的默认做法适用于核基因组与线粒体在内的各类古 DNA（原文：“is useful for all types of ancient DNA (nuclear and mitonchondrial)” [sic]）。不过到了 Nuclear 一节，作者把话说得很清楚：核样本优先推荐 DICE，schmutzi 面对核数据时能做的只是凭脱氨模式估计污染率（原文：“I recommend DICE (http://grenaud.github.io/dice) for nuclear samples. The only thing schmutzi can do for nuclear data is to estimate contamination rates using deamination patterns.”）。

作者随后在 Nuclear 一节明确提醒风险自负（原文：“use this at your own risk”），并列出了违背就会导致估计失真的前提：分子数至少达到 500M（“at least 500M”）、内源脱氨比例高于 5%（“upwards of 5%”）、污染物片段几乎没有或完全没有脱氨，以及 5′ 端与 3′ 端脱氨率相互独立。若污染物本身也发生脱氨，模型就会低估污染率（原文：“If you have a contaminant that is deaminated this will lead to an underestimate.”）。线粒体（mt）数据至少还能借助 mtCont 交叉验证，核基因组数据则做不到（原文：“we can at least cross-validate the contamination estimate using ‘mtCont’ but not for nuclear data.”）。FAQ 里还有两条细节要留意。软件自带的默认候选污染库面向人类，原文称其为全球抽样的 197 条人类线粒体基因组（“a very small putative contaminant database of 197 human mitogenomes using a worldwide sampling”）。另外，USER/UDG 处理也可以解释数据中看不到脱氨模式的情况。

基于上述文档边界，本章不再把“不是葡萄核基因组污染工具”（“not a grape nuclear contamination tool”）当作硬性范围限制来写。至于葡萄核文库实际上能否满足那几项条件，本次并未测试 **[待确认]**。在目录文件 catalog/CATALOG.tsv 里，现有 b6e4302e 表的 A10 行仍然保留着“不是葡萄核基因组污染工具”（“not a grape nuclear contamination tool”）的旧表述。本次更新不修改该原行。我们在表尾另行追加了一条勘误行，用来记录上述 README Nuclear 一节的原文内容。

![BADGER 评测：随测序深度增加，五种古 DNA 亲缘关系推断方法的混淆矩阵与 1−UOC 综合表现。](../figures/verified_20261224/badger2026_fig3_relatedness_benchmark_depth.png)

*BADGER 评测：随测序深度增加，五种古 DNA 亲缘关系推断方法的混淆矩阵与 1−UOC 综合表现。* Lefeuvre M, Marsolier J, Bon C 等（2026），*Genome Biology* 27，Fig. 3。[doi:10.1186/s13059-026-04016-y](https://doi.org/10.1186/s13059-026-04016-y)。许可：CC BY 4.0；原样转载，未改动。

![BADGER 评测：现代人污染比例升高时各亲缘关系推断方法的表现，以及 5% 污染下的混淆矩阵。](../figures/verified_20261224/badger2026_fig5_relatedness_contamination.png)

*BADGER 评测：现代人污染比例升高时各亲缘关系推断方法的表现，以及 5% 污染下的混淆矩阵。* Lefeuvre M, Marsolier J, Bon C 等（2026），*Genome Biology* 27，Fig. 5。[doi:10.1186/s13059-026-04016-y](https://doi.org/10.1186/s13059-026-04016-y)。许可：CC BY 4.0；原样转载，未改动。

## 适用于植物数据的检查手段及其边界

目录里已有的 PMDtools 思路在植物古 DNA 上依然可用：分别在 PMD 过滤前后计算 PCA 或 *f* 统计量（*f*-statistics），一旦结果出现明显位移，就把这当作存在现代样读段的警告信号。这套做法只做定性排查。我们没有在其中硬设任何自造的数值阈值。

提取与文库空白应当一并处理并测序。引用实验方法文献时需核对原始定位：Latorre 等（2020，摘要；doi:10.1002/cppb.20121）是一篇植物古 DNA 的提取、建库与生物信息学方案，不能错用标题将其引作泛泛的“专用 PCR 前实验室”（“dedicated pre-PCR lab”）论文。另外，将葡萄酿酒实验室视为现代葡萄 DNA 污染风险源，出自现有 WORKFLOW 中的实操提醒，在上面这几篇论文里找不到对应原句。这一条仅作实验室操作备注保留，不代表已发表的污染比率。

## 论断与出处对照表

下表与英文版逐条对应。完整英文原表见 [03_contamination.md](03_contamination.md)。

| 论断 | 出处 | 引文或图表依据 | 已核对材料 |
|---|---|---|---|
| hapCon 利用单倍体 X 染色体估计现代男性人类污染率 | doi:10.1093/bioinformatics/btac390 | 上文引用的摘要与结果原句 | 全文（PMC9344841） |
| README：hapCon 用于估计男性古 DNA 样本的污染率 | https://github.com/hringbauer/hapROH | 上文引用的 README 原句 | README（2,332 字节） |
| 基于 hapCon 的葡萄分析方案 | — | — | 已核对来源中无此内容；**不作主张** |
| AuthentiCT 仅凭损伤模式估计单链文库古 DNA 中的现代污染，最少只需 10,000 条已比对序列 | doi:10.1186/s13059-020-02123-y | 上文引用的摘要原句 | 摘要 |
| AuthentiCT 仅适用于单链文库，不适用于 UDG 处理样本或仅保留脱氨序列的过滤数据集，且假定污染物未脱氨 | https://github.com/StephanePeyregne/AuthentiCT | 上文引用的 README 原句 | README（6,021 字节） |
| Latorre 等（2020）为植物古 DNA 提取、建库与生物信息学方案 | doi:10.1002/cppb.20121 | 标题；摘要 | 摘要 |
| schmutzi 的 contDeam 在满足 README Nuclear 一节前提下可用于核基因组与线粒体古 DNA（风险自负）；核样本推荐 DICE；默认候选污染库为 197 条人类线粒体基因组 | doi:10.1186/s13059-015-0776-0；官方 README（https://raw.githubusercontent.com/grenaud/schmutzi/master/README.md） | 上文引用的原句，含 “nuclear and mitonchondrial” [sic] 与 “use this at your own risk” | 2026-11-15 CST 重新抓取的 README（38,285 字节，sha256 e85cb02b3697c85f716ecc823079a86b1671bd7972356d7a84bcf0e072d28f62）；EuropePMC 摘要 |
| 葡萄核文库是否满足 README 前提（分子数、内源脱氨率、污染物脱氨情况、5′/3′ 端独立性） | — | — | 本次更新未测试；**[待确认]** |