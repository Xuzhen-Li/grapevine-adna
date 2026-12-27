# grapevine-adna

[English](README.md) | 中文

<!-- PROSE:INTRO -->
本仓库整理 *Vitis* 古DNA研究方法，涵盖取样、洁净实验室操作、DNA提取、文库构建、捕获或鸟枪法测序、数据预处理、序列比对、损伤鉴定、污染评估、低覆盖度基因分型、测年，以及结合现代葡萄开展的下游分析。与 [vitis-popgen](https://github.com/Xuzhen-Li/vitis-popgen) 的重叠在计划之内，这里予以保留。
<!-- /PROSE:INTRO -->

仓库不含未发表的基因型或私有采样坐标，也没有演示数据。

![莱比锡马克斯·普朗克演化人类学研究所的洁净室里，研究人员采取措施防止尼安德特人 DNA 样本被污染。](figures/verified_20261224/P_neanderthal_dna_extraction_mpi_eva.jpg)

*莱比锡马克斯·普朗克演化人类学研究所的洁净室里，研究人员采取措施防止尼安德特人 DNA 样本被污染。* 图片：Max Planck Institute for Evolutionary Anthropology（署名：National Human Genome Research Institute），2005 年。[Wikimedia Commons](https://commons.wikimedia.org/wiki/File%3ANeanderthal_DNA_extraction.jpg)。许可：Public domain；原样转载，未改动。

<!-- PROSE:STATUS -->
自 2026-10-21 提交到 `main` 分支起，仓库已有捕获测试脚本（`scripts/`）和分析笔记（`notes/`），详见第 14 节。这些文件只是一套生信流程。它们不代表仓库已经备齐完整的植物专用湿实验方案。
<!-- /PROSE:STATUS -->

## 这不是

- 现代 167K 产品：[grapeancestry](https://github.com/Xuzhen-Li/grapeancestry)
- 芯片设计：[grapevine-chip](https://github.com/Xuzhen-Li/grapevine-chip)
- 质体组装：[grapevine-plastid](https://github.com/Xuzhen-Li/grapevine-plastid)
- 理论汇编：[genomics-theory-book](https://github.com/Xuzhen-Li/genomics-theory-book)
- 现代群体遗传目录（有意重叠）：[vitis-popgen](https://github.com/Xuzhen-Li/vitis-popgen)

<!-- PROSE:CATALOG_NOTE -->
当前目录为第 3.2 版（2026-11-14），体例沿用 vitis-popgen。条目按功能分组，软件只记最新稳定版，未经核对的内容统一标为 [待确认] 并在标记外补充说明，完整流程见 [`docs/WORKFLOW.zh.md`](docs/WORKFLOW.zh.md)。仓库下已有 `scripts/` 和 `notes/` 文件，记录捕获测试的生物信息流程（见第 14 节）。
<!-- /PROSE:CATALOG_NOTE -->

---

## 目录

1. [取样与植物考古材料](#section-1) (10)
2. [洁净实验室与污染控制](#section-2) (8)
3. [提取方案](#section-3) (6)
4. [文库构建](#section-4) (7)
5. [捕获与鸟枪法](#section-5) (8)
6. [测序](#section-6) (1)
7. [预处理](#section-7) (4)
8. [比对](#section-8) (14)
9. [损伤鉴定](#section-9) (8)
10. [污染估计](#section-10) (5)
11. [低覆盖度基因分型与补全](#section-11) (4)
12. [测年](#section-12) (7)
13. [与现代样本的下游群体遗传分析](#section-13) (11)
14. [工作流与流程](#section-14) (4)
15. [植物与葡萄的特殊问题](#section-15) (6)
16. [关键研究、公开数据与模拟](#section-16) (7)
17. [同时收入 vitis-popgen 的工具](#section-17) (18)

本页共 128 条（其中工具 57 条；其余为流程、方案、文献、资源或想法）。表格形式见 [`catalog/CATALOG.tsv`](catalog/CATALOG.tsv)。

<a id="section-1"></a>
## 1. 取样与植物考古材料

<!-- PROSE:SECTION:A01 -->
已发表的葡萄古DNA主要取自种子。一粒葡萄籽包含多种组织：种皮是母本组织，基因型与母株一致，也就是对应栽培品种的克隆；胚是有性繁殖后代；胚乳在被子植物常见情况下为三倍体，含两份母本基因组和一份父本基因组 [待确认]（胚乳发育综述见 Li 和 Berger 2012，doi:10.1111/j.1469-8137.2012.04182.x）。考古葡萄籽提取出的 DNA 究竟主要来自哪一层，目前没有直接验证。胚由 L2 生殖细胞系发育而来 [待确认]，种皮 DNA 是否主要源自 L1 也仍为 [待确认]。遇到周缘嵌合品种时，细胞层特异的体细胞变异不能拿来判定同一克隆（另见 vitis-popgen 中的 L1/L2 条目）。木材、果实残留物和标本馆材料属于次要来源，抑制剂成分与年代各不相同。
<!-- /PROSE:SECTION:A01 -->

![法国 Capbreton 沙丘中的野生葡萄藤，挂着未成熟的绿色果穗。](figures/verified_20261224/P_vitis_sylvestris_capbreton_fruit.jpg)

*法国 Capbreton 沙丘中的野生葡萄藤，挂着未成熟的绿色果穗。* 图片：Tangopaso，2018 年。[Wikimedia Commons](https://commons.wikimedia.org/wiki/File%3AVigne_sauvage_dans_les_dunes_de_Capbreton_%28fruit%29.jpg)。许可：Public domain；原样转载，未改动。

![意大利考古葡萄籽长度随时间变化的 Loess 平滑趋势，标出包括驯化类型出现在内的五个关键节点。](figures/verified_20261224/italypips2025_fig5_pip_length_domestication.png)

*意大利考古葡萄籽长度随时间变化的 Loess 平滑趋势，标出包括驯化类型出现在内的五个关键节点。* Ucchesu M, Ivorra S, Bonhomme V 等（2025），*PLOS ONE* 20，Fig. 5。[doi:10.1371/journal.pone.0321653](https://doi.org/10.1371/journal.pone.0321653)。许可：CC BY 4.0；原样转载，未改动。

本节 10 个条目分为两组互补内容。第一组是核心葡萄种子古DNA研究，包括 Cohen et al. 2023、Inanli et al. 2026、Noraz et al. 2026、Pérez-Jordà et al. 2026、Ramos-Madrigal et al. 2019、Cappellini et al. 2010 的饱水葡萄籽研究，以及 Wales et al. 2016 的葡萄古基因组学测试。第二组梳理材料类型与组织遗传背景，涵盖考古葡萄籽、木材与果实残体及标本馆标本，以及 Le et al. 2026 关于种子组织倍性的研究。

Cohen et al. 2023（[doi:10.1073/pnas.2213563120](https://doi.org/10.1073/pnas.2213563120)）测定了内盖夫高地荒漠葡萄种子的古DNA，揭示出古代晚期的一个酿酒谱系，并同步做了种子碳十四测年。古代读段归档于 ENA PRJNA887039（Ancient Negev grape DNA，共 20 个 run）。文献核查中还引用了 PRJNA887737 和 PRJNA647155 两套现代参考面板。

Inanli et al. 2026（[doi:10.1016/j.jas.2026.106605](https://doi.org/10.1016/j.jas.2026.106605)）对切塔穆拉两口井出土的 80 粒种子整合了古DNA、形态测量和近红外光谱分析。超过四分之一的种子归属同一个延续数世纪的主导无性系，该克隆可能结白果，另有 2 粒符合深色果特征。这里的措辞紧扣摘要，原文并未说大多数种子偏白果。测序数据存放在 ENA PRJEB89110（项目标题与论文一致；DS14）。

Noraz et al. 2026（[doi:10.1038/s41467-026-70166-z](https://doi.org/10.1038/s41467-026-70166-z)）分析了跨越约 4000 年的 49 粒考古葡萄籽，多数出自法国，也包括伊维萨岛及周边地区。无性系连续性的直接证据包括一粒与黑皮诺一致的中世纪样本，以及伊维萨岛一粒与 Folha de Figueira 一致的中世纪样本。数据保存在 ENA PRJEB94459（标题为 ancient grapevine genomes from France and Ibiza；DS14）。论文重心虽在法国，但样本 V156 出自中世纪伊维萨岛（1027-1160 CE）。切勿把整套数据笼统叫作 '49 French pips'。

Pérez-Jordà et al. 2026（[doi:10.1016/j.cub.2026.08.039](https://doi.org/10.1016/j.cub.2026.08.039)）测定了伊比利亚半岛和撒丁岛的 28 粒种子，记录了东方品种引入、与本地野生葡萄杂交，以及赫本和帕萨巴伦西亚的长期无性保存。文献核查期间没能确认该文的 ENA 项目编号。PRJEB104344（'Shotgun sequencing of two Iberian grapevine cultivar founders'）只是候选编号，未作为该论文数据集收录 [待确认] (accession)，不可当作已核实编号使用。

Ramos-Madrigal et al. 2019（[doi:10.1038/s41477-019-0437-5](https://doi.org/10.1038/s41477-019-0437-5)）围绕法国相关考古葡萄籽展开，对 28 粒样本靶向富集了从 18K 葡萄芯片中筛选出的约 1 万个 SNP（10,207 个，出自 Laucou 等 2018），发现一粒中世纪种子与现存萨瓦涅白一致。公开数据位于 PRJNA489970 和 figshare 10.6084/m9.figshare.7610987（DS14）。10,207 这个数字来自 Laucou et al. 2018 以及 Cohen 2023、Noraz 2026 对该设计的转述。Cohen 2023 介绍同一面板时提到使用了 myBaits 方案 v3.0，但这来自 Cohen 2023 的转述，尚未核对 Ramos-Madrigal 2019 原文方法部分（核查时受付费墙限制）[待确认] (in the original Methods)。另外，摘要只写了 28 粒考古葡萄籽。标题和 PRJNA489970 都指向法国，但摘要本身没写明每一粒都产自法国 [待确认]。

Cappellini et al. 2010（饱水葡萄籽研究，[doi:10.1007/s00114-009-0629-3](https://doi.org/10.1007/s00114-009-0629-3)）从饱水葡萄籽中检测了 DNA（5 个 SSR）、蛋白质和碳水化合物。仅靠 5 个 SSR 指认不了具体品种。古DNA里常见的等位脱扣，也很容易把杂合位点误判成纯合。

Wales et al. 2016（[doi:10.1016/j.jas.2016.05.014](https://doi.org/10.1016/j.jas.2016.05.014)）在考古葡萄籽上测试了古基因组学方法。本次文献核对只拿到了标题和 DOI，没读到摘要，能给出的说明有限 [待确认] (abstract)。

考古葡萄籽（pips；资源，相关文献见上，DS14）是已发表葡萄古DNA研究最常用的材料。出土的饱水或干燥种子经分样后用于提取，有时会剖出一部分送做碳十四测年。炭化种子的 DNA 产率通常很低。取样前尽量配合形态测量（Terral 学派方法）。凡写明取样手法的已发表葡萄籽研究，采用的都是整粒研磨或钻孔取样（Cohen 2023；Bolognesi 2025）。回收 DNA 究竟来自种皮、胚还是胚乳，至今没有直接验证，已审阅文献里也没有任何一篇报告过用于区分组织来源的等位基因比例证据（另见本 README 第 1 节及 docs/WORKFLOW.md 决策点 1）。

木材、果实残体与标本馆标本（资源；提取方法见第 3 节）提供次要的分样组织，涵盖饱水木材、果实残体以及标本馆叶片或种子，抑制剂成分与 DNA 损伤差异很大。标本馆标本大多有确切采集年份，可直接当作测年先验。但早年用氯化汞处理过的标本会严重损伤 DNA。

Le et al. 2026（种子组织倍性研究，[doi:10.1111/1755-0998.70210](https://doi.org/10.1111/1755-0998.70210)）比较了标本馆材料中胚和叶片的 DNA，引言概述了种皮（2n，母本）、胚乳（3n）和胚（2n）的倍性。该文研究对象是稻和野生大麦，不是葡萄。这里只借用它的组织遗传学背景。

<a id="section-2"></a>
## 2. 洁净实验室与污染控制

<!-- PROSE:SECTION:A02 -->
扩增前实验必须放在独立洁净空间内完成，严格执行单向工作流，并把空白对照一并上机测序。葡萄酒或葡萄实验室是现代品种 DNA 污染的高危场所。
<!-- /PROSE:SECTION:A02 -->

本节 8 个条目分成两组。第一组按操作顺序列出两项实验室规程，即独立的扩增前古DNA实验室与每批提取和文库空白。第二组收纳 6 篇互补的洁净实验室参考文献，涵盖 Cooper and Poinar 2000 真实性标准、Gilbert et al. 2005 真实性标准批评、Llamas et al. 2017 污染控制、Fulton and Shapiro 2019 与 Knapp et al. 2012 的实验室设计，以及 Korlević et al. 2015 漂白预处理。

独立扩增前古DNA实验室（方案；植物古DNA常规要求汇总于 Latorre et al. 2020，[doi:10.1002/cppb.20121](https://doi.org/10.1002/cppb.20121)）规定提取和建库全部在物理隔离的扩增前空间完成。实验全程配个人防护、漂白或等效清洁与单向动线。规范操作才能让送入的样本产出受控提取物。

提取空白与文库空白（方案；古DNA常规操作）要求每批实验同步带入空白反应，并将空白文库上机测序，直接算出污染指标。葡萄栽培或酿酒机构里到处是现代品种 DNA，混进样本后很像真实的古代匹配。碰到意外的克隆匹配，必须追加污染核查。

有 6 篇核心文献支撑这套洁净实验室规范。Cooper and Poinar 2000（[doi:10.1126/science.289.5482.1139b](https://doi.org/10.1126/science.289.5482.1139b)）确立了古DNA研究的经典真实性标准，Gilbert et al. 2005（[doi:10.1016/j.tree.2005.07.005](https://doi.org/10.1016/j.tree.2005.07.005)）随后对其做了批评和修订。Llamas et al. 2017（[doi:10.1080/20548923.2016.1258824](https://doi.org/10.1080/20548923.2016.1258824)）梳理了从田野到实验台的污染控制，原文虽面向人类古DNA，里面的实验室守则照样能搬到植物样本上。建室与日常管理方面，Fulton and Shapiro 2019（[doi:10.1007/978-1-4939-9176-1_1](https://doi.org/10.1007/978-1-4939-9176-1_1)）详述了如何搭建并运行专门的古DNA洁净实验室，Knapp et al. 2012（[doi:10.1016/j.aanat.2011.03.008](https://doi.org/10.1016/j.aanat.2011.03.008)）给出了实用的空间布局与操作流程。表面去污方面，Korlević et al. 2015（[doi:10.2144/000114320](https://doi.org/10.2144/000114320)）用漂白和预消化压低表面污染。不过这套方法只在骨骼上测试过，搬到植物遗存上还要实测验证。

<a id="section-3"></a>
## 3. 提取方案

<!-- PROSE:SECTION:A03 -->
较古老或考古植物遗存建议以 PTB-DTT 加硅胶结合作为基线，同时拿 2025 年葡萄种子的 S-PDE 方案做平行比较。切忌盲目只压宝一种方法。
<!-- /PROSE:SECTION:A03 -->

本节共 6 个条目，按用途分成三组。针对高抑制剂葡萄籽的备选方案是 Bolognesi et al. 2025 的 S-PDE 方案。硅胶结合与解交联路线提供三套备选，分别是 Dabney 极短片段硅胶结合、Gutaker / Latorre 的 PTB-DTT 植物提取，以及 Wales and Kistler 植物遗存提取。另外两篇互补参考文献是 Wales et al. 2014 植物考古提取与 Rohland et al. 2018 硅胶提取方案。

考古葡萄籽 S-PDE 提取方案（Bolognesi et al. 2025，2025 年方案，[doi:10.1038/s41598-025-21743-7](https://doi.org/10.1038/s41598-025-21743-7)）把针对土壤抑制剂优化的提取步骤与古DNA硅胶结合串联起来，将考古葡萄籽转化为测序文库。在两个考古背景下，S-PDE 的建库成功率高于 CTAB 和 DNeasy，但各组样本量并不均等（图 2 图注显示 CTAB 与 DNeasy 各为 n = 8，S-PDE 为 n = 30）。同批试验的酚氯仿法 8 次提取都没检出 DNA。这与早期在其他实验室跑通的葡萄籽酚氯仿方案并无直接可比性。

Dabney 极短片段硅胶结合方案（2013 年方案，[doi:10.1073/pnas.1314445110](https://doi.org/10.1073/pnas.1314445110)）用专门调配的硅胶结合缓冲液纯化裂解液，把极短片段 DNA 留进提取物里。原文演示的是洞熊线粒体基因组。如今这套结合缓冲液已成植物遗存提取的常规配置。

PTB-DTT 植物提取方案（Gutaker / Latorre，Gutaker 2017，[doi:10.2144/000114517](https://doi.org/10.2144/000114517)；方案汇编见 Latorre et al. 2020，doi:10.1002/cppb.20121）先用 PTB 和 DTT 把标本馆或考古组织中交联锁死的 DNA 放出来，再走硅胶结合得到提取物。Latorre et al. 2020 建议老标本和考古遗存优先走这条路。Marinček et al. 2022（doi:10.1002/aps3.11477）也证实，老标本馆材料上 PTB-DTT 优于常规试剂盒，较新的标本用试剂盒通常就够了。

Wales 与 Kistler 植物遗存提取方案（2019 年《Methods in Molecular Biology》书章，[doi:10.1007/978-1-4939-9176-1_6](https://doi.org/10.1007/978-1-4939-9176-1_6)）详述从植物遗存提取古DNA的流程，涵盖 SDS 与 CTAB 的取舍，并承接了更早的 Kistler 2012 书章（doi:10.1007/978-1-61779-516-9_10）。下文单列的 Wales et al. 2014（doi:10.1371/journal.pone.0086827）报告，在未炭化且主要为干燥状态的植物考古遗存上，SDS 往往优于 CTAB。该研究没有测试炭化材料。

两篇互补文献为上述提取路线提供了背景依据。Wales et al. 2014（[doi:10.1371/journal.pone.0086827](https://doi.org/10.1371/journal.pone.0086827)）在含葡萄籽在内的未炭化植物考古残留上比较了多种提取法，Cohen 等 2023 曾沿用其方法。按 Bolognesi 2025 转述，该文中 SDS/蛋白酶 K/DTT 加酚氯仿的效果更好。但 2014 年测试的材料以干燥样本为主、未经炭化，结论不能直接外推到炭化籽。Rohland et al. 2018（[doi:10.1038/s41596-018-0050-5](https://doi.org/10.1038/s41596-018-0050-5)）给出了针对骨、牙和沉积物的升级版硅胶提取方案，后来许多植物古DNA改良流程都脱胎于此。

<a id="section-4"></a>
## 4. 文库构建

<!-- PROSE:SECTION:A04 -->
建库前要先在双链与单链文库间作出选择，并提前登记 UDG 处理方式（不处理、半处理或全处理）。预期损伤模式取决于这两项选择（见第 9 节）。植物 CG、CHG 和 CHH 位点上甲基化胞嘧啶脱氨生成的胸腺嘧啶（T），就算做全 UDG 处理也去不掉。
<!-- /PROSE:SECTION:A04 -->

![三种古 DNA 建库方法的关键步骤：BEST（双链）、ssDNA2.0（单链）与 Santa Cruz Reaction。](figures/verified_20261224/S14_library2021_fig1_library_prep_methods.png)

*三种古 DNA 建库方法的关键步骤：BEST（双链）、ssDNA2.0（单链）与 Santa Cruz Reaction。* Kapp JD, Green RE, Shapiro B（2021），*Journal of Heredity* 112，Fig. 1。[doi:10.1093/jhered/esab012](https://doi.org/10.1093/jhered/esab012)（PMC8141684）。许可：CC BY 4.0；从已发表原图裁出，其余内容未改动。

本节 7 个条目涵盖五组内容。实操方案分为三组备选：损伤处理有部分 UDG（UDG-half），双链文库有 Meyer and Kircher 方案，单链文库有 Gansauge（ssDNA2 及后续自动化版本）和 Santa Cruz 反应（SCR）。参考文献分两组互补：损伤处理看 Briggs et al. 2010（USER/UDG），文库对比看 Carøe et al. 2018（单管文库）与 Wales et al. 2015（单链与双链比较）。

部分 UDG（UDG-half）处理（方案，Rohland et al. 2015，[doi:10.1098/rstb.2013.0624](https://doi.org/10.1098/rstb.2013.0624)）处理提取物或建库前 DNA 产出 UDG-half DNA，切掉大部分内部尿嘧啶，同时留住末端损伤做真实性鉴定。开工前就得敲定 UDG-half、全 UDG 还是不做 UDG。不做 UDG 能保住最强损伤信号，代价是转换位点更棘手；全 UDG 分型更干净，但损伤证据会变弱。

Meyer 与 Kircher 双链文库（2010 年方案，[doi:10.1101/pdb.prot5448](https://doi.org/10.1101/pdb.prot5448)）把提取物建成经典的平末端双链古DNA文库，支持单端或双端标签。实践时建议配合唯一双端标签（Kircher et al. 2012，doi:10.1093/nar/gkr771）。本仓库现有笔记记录的正是双链文库批次。

Gansauge 单链文库（ssDNA2 及后续自动化版本，2013 / 2017 / 2020 年系列方案，[doi:10.1038/s41596-020-0338-0](https://doi.org/10.1038/s41596-020-0338-0)）把提取物建成单链文库，能回收带单链断裂或末端阻断的分子，内源含量偏低时往往更有优势。该系列涵盖 2013 年 Nature Protocols（doi:10.1038/nprot.2013.038）、2017 年 NAR（doi:10.1093/nar/gkx033）和 2020 年 Nature Protocols（doi:10.1038/s41596-020-0338-0）。

Santa Cruz 反应（SCR，Kapp et al. 2021 方案，[doi:10.1093/jhered/esab012](https://doi.org/10.1093/jhered/esab012)）是速度更快的单链建库法，直接把提取物建成单链文库，在古DNA实验室很常用。检索中可见 2025 年 protocols.io 上的更新。但这里不拿网页更新替代原论文。

另有 3 篇文献补充了损伤处理与建库对比。Briggs et al. 2010（[doi:10.1093/nar/gkp1163](https://doi.org/10.1093/nar/gkp1163)）报道了对古DNA文库做全 UDG 加核酸内切酶 VIII（USER）处理。Carøe et al. 2018（[doi:10.1111/2041-210x.12871](https://doi.org/10.1111/2041-210x.12871)）提出了平末端单管（BEST）双链文库，Cohen 等 2023 的部分文库引用了这一方法。Wales et al. 2015（[doi:10.2144/000114364](https://doi.org/10.2144/000114364)）在古DNA提取物上直接比较了单链与双链建库。

<a id="section-5"></a>
## 5. 捕获与鸟枪法

<!-- PROSE:SECTION:A05 -->
常规做法是先用浅层鸟枪法筛查文库，再通过加深鸟枪法或溶液内靶向捕获拉高覆盖度。已发表的葡萄籽捕获研究靶向的是从 18K 葡萄芯片中选出的约 1 万个 SNP（10,207 个；Laucou 等 2018），并不涵盖全部 18k 位点。细胞器读段在属一级有用，局限见下方质体条目。
<!-- /PROSE:SECTION:A05 -->

![杂交捕获的原理：带标记的探针与目标 DNA 片段结合，随后被捕获并测序。](figures/verified_20261224/S06_capture2021_fig1_hybridisation_capture_schematic.png)

*杂交捕获的原理：带标记的探针与目标 DNA 片段结合，随后被捕获并测序。* Armbrecht L 等（2021），*Scientific Reports* 11，Fig. 1。[doi:10.1038/s41598-021-82578-6](https://doi.org/10.1038/s41598-021-82578-6)（PMC7864908）。许可：CC BY 4.0；从已发表原图裁出，其余内容未改动。

本节 8 个条目分成三组。测序富集策略包含两种备选：myBaits 或同类溶液内靶向富集，以及先浅测筛查再加深鸟枪法测序。细胞器辅助思路包含两项互补构想：用质体、线粒体和 rDNA 做真实性与物种判断，以及统计细胞器与核读段比例。配套的 4 篇捕获文献同样互补，涵盖 Maricic et al. 2010 自制探针捕获、Carpenter et al. 2013 全基因组捕获、Cruz-Dávalos et al. 2017 捕获条件测试和 Laucou et al. 2018 葡萄 10K SNP 面板。

溶液内靶向富集（myBaits 及同类方案，[doi:10.1038/s41477-019-0437-5](https://doi.org/10.1038/s41477-019-0437-5)）用葡萄 SNP 探针集杂交文库，产出富集文库。Ramos-Madrigal 及后续葡萄论文用的都是从 18K 芯片中选出的约 1 万个 SNP（10,207 个位点，出自 Laucou et al. 2018，10.1371/journal.pone.0192540）。切勿把这个捕获面板误叫成 18k 位点面板。本目录暂未固定具体试剂盒版本（[待确认] kit version）。Cohen 2023 报告自己用 myBaits 方案 3.0 版捕获了该位点集，但这仅代表 Cohen 的描述 [待确认] (against Ramos-Madrigal 2019 Methods)，常规使用的试剂盒版本整体仍 [待确认]。

浅层鸟枪法筛查后加深测序（古基因组学常规做法）先浅测文库拿到筛查指标，再挑内源含量可用且损伤真实的文库加深测序。DNA 片段极短时，这条路线最稳妥。遇到捕获探针容易漏掉变异的情况，同样适用。

利用质体、线粒体和 rDNA 辅助真实性鉴定与物种判断（植物古DNA常规做法）是借文库读段统计细胞器覆盖度，辅助真实性评估和属一级物种鉴定。葡萄质体基本为母系遗传，但属内各种之间序列差异很小，还可能发生叶绿体捕获。单靠质体数据做不了属内种或品种鉴定。表面上像异质性的信号，常来自核基因组里的质体或线粒体插入（NUPT、NUMT），以及线粒体基因组里的质体来源片段。细胞器与核读段比例只能当次级指标，用来辅助判断保存状况或真实性，并要做竞争性比对减轻 NUPT/NUMT 混淆（另见 grapevine-plastid）。

细胞器与核读段比值（2026-11-14 CST 方法核查提出的辅助构想）是从 BAM 文件算出质体、线粒体读段与核读段的比值，对照现代葡萄基线评估保存状况与真实性。核基因组里的质体插入（NUPT）会拉偏结果。计算时必须走竞争性比对。

另有 4 篇捕获参考文献支撑上述策略。Maricic et al. 2010（[doi:10.1371/journal.pone.0014004](https://doi.org/10.1371/journal.pone.0014004)）介绍了面向多重古DNA文库的低成本自制捕获探针。Carpenter et al. 2013（[doi:10.1016/j.ajhg.2013.10.002](https://doi.org/10.1016/j.ajhg.2013.10.002)）提出全基因组溶液内捕获（WISC），用来抬高内源含量。Cruz-Dávalos et al. 2017（[doi:10.1111/1755-0998.12595](https://doi.org/10.1111/1755-0998.12595)）测试了温度、探针设置和捕获轮次等溶液内捕获条件。Laucou et al. 2018（[doi:10.1371/journal.pone.0192540](https://doi.org/10.1371/journal.pone.0192540)）发布了古籽捕获沿用的葡萄 10K SNP 集，含 783 个基因型和从 18K 芯片选出的 10,207 个 SNP。

<a id="section-6"></a>
## 6. 测序

<!-- PROSE:SECTION:A06 -->
采用唯一双端标签配合短插入片段双端测序。如实记录实际使用的仪器，切勿虚构默认机型。
<!-- /PROSE:SECTION:A06 -->

本节仅有一项按序执行的测序规范方案：唯一双端标签与短插入片段双端测序。

唯一双端标签与短插入片段双端测序（方案；依据 Kircher et al. 2012，[doi:10.1093/nar/gkr771](https://doi.org/10.1093/nar/gkr771)，结合当前 Illumina 上机实践，不限定具体机型版本）将带标签文库测序为 FASTQ 读段，靠唯一双端标签压低 index hopping 风险。双端 75 bp 或 100 bp 通常已覆盖典型古DNA插入长度。数据拆分应偏保守。实际用了哪台测序仪就写哪台，不要凭空编造推荐机型。

<a id="section-7"></a>
## 7. 预处理

<!-- PROSE:SECTION:A07 -->
对短插入片段做接头修剪与序列合并。葡萄基因组重复序列多且杂合度高，合并后读段的默认最小长度设为 30 bp；25 bp 仅留作敏感性分析。
<!-- /PROSE:SECTION:A07 -->

本节 4 个工具分成两组。接头修剪与读段合并有 AdapterRemoval、Cutadapt 和 leeHom 三套备选；preseq 则互补负责文库复杂度质控。

[AdapterRemoval](https://github.com/MikkelSchubert/adapterremoval)（工具，v3.0.2，2026-08-20 发布，2026-11-14 CST 核自 GitHub `MikkelSchubert/adapterremoval` 与 Bioconda；[doi:10.1186/s13104-016-1900-2](https://doi.org/10.1186/s13104-016-1900-2)）读入双端 FASTQ，修剪接头、合并重叠双端并按最短长度过滤，输出合并后与单端 FASTQ。它是本仓库现有笔记的默认工具，记录的参数为 `--trimqualities --minquality 2 --trimns --minlength 25 --collapse`（dsDNA 批次改用 `--minlength 30`）。上面的 DOI 对应 AdapterRemoval v2（Schubert 2016），但目录跟踪的是最新 3.0.2 版本，从 v2 升到 v3 时务必重新核对参数。初代 AdapterRemoval 论文是 Lindgreen 2012（10.1186/1756-0500-5-337），这里不另起第二条工具记录。

[Cutadapt](https://github.com/marcelm/cutadapt)（工具，Bioconda/PyPI 为 5.2；GitHub 标签停留在旧版 v4.0）是通用接头修剪器，读入 FASTQ 并输出修剪后的 FASTQ。常规去接头没问题。但古DNA流程需要同步合并重叠双端，因此更常选 AdapterRemoval 或 leeHom。

[leeHom](https://github.com/grenaud/leeHom)（工具，v1.2.18，2026-11-14 CST 核自 GitHub `grenaud/leeHom` 与 Bioconda；方法论文 [doi:10.1093/nar/gku699](https://doi.org/10.1093/nar/gku699)）对双端 FASTQ 做贝叶斯接头修剪与合并，输出合并后的 FASTQ。它在部分古DNA流程中用作备选方案。

[preseq](https://github.com/smithlabcode/preseq)（工具，v3.2.0，2026-11-14 CST 核自 GitHub `smithlabcode/preseq` 与 Bioconda）基于 BAM 或读段画出文库复杂度曲线。`nf-core/eager` 靠它评估是否值得加深测序。

<a id="section-8"></a>
## 8. 比对

<!-- PROSE:SECTION:A08 -->
默认比对工具为关闭 seed 的 `bwa aln`。每项参数和出处须分开注明，仓库现有脚本中的参数必须逐字引用。合并后的读段默认用 DeDup 去除重复。Schubert 2012 与古人类常用比对参数的差别见流程页。
<!-- /PROSE:SECTION:A08 -->

![DNAharvester 中不同比对策略在模拟样本上的精确率与召回率。](figures/verified_20261224/dnaharvester2026_fig3_mapping_precision_recall.png)

*DNAharvester 中不同比对策略在模拟样本上的精确率与召回率。* Sharif MB, Kutschera VE, Oskolkov N 等（2026），*Bioinformatics* 42，Fig. 3。[doi:10.1093/bioinformatics/btag782](https://doi.org/10.1093/bioinformatics/btag782)。许可：CC BY 4.0；原样转载，未改动。

本节 14 个条目按七组归类。工具部分占五组：互补的竞争性比对与组成筛查（FastQ Screen、Kraken2、MALT、HOPS）、互补的古代种子图基因组比对（vg Giraffe）、按序执行的比对后过滤与去重（samtools + Picard MarkDuplicates 或 DeDup）、短古DNA比对备选工具（CircularMapper、bowtie2），以及默认短古DNA比对路线（关闭 seed 的 bwa aln）。文献部分占两组，均为互补参考：核心比对基准与参数文献（Oliva et al. 2021 比对基准、Schubert et al. 2012 bwa aln 参数），以及参考偏倚文献（Dolenz et al. 2024、Günther and Nettelblad 2019、Martiniano et al. 2020 图基因组比对）。

[FastQ Screen](https://github.com/StevenWingett/FastQ-Screen)（工具，v0.16.0，2026-11-14 CST 核自 GitHub `StevenWingett/FastQ-Screen` 与 Bioconda）将 FASTQ 读段同时比对到葡萄、人类、微生物及其他植物参考基因组上，输出组成统计表。它专用来揪出拿错样本和外源污染。再往前走一步，可以直接拿多份 *Vitis* 参考基因组或泛基因组图做竞争性比对（项目 20）。

[Kraken2](https://github.com/DerrickWood/kraken2)（工具，v2.17.2，Bioconda 最新稳定版；GitHub 上另有 2026-11-06 的 v2.18.0-RC2 候选版，此处未选作目录版本）读入 FASTQ 或未比对 BAM。它能输出全部或未比对读段的分类报告。

[MALT](https://github.com/husonlab/malt)（工具，v0.5.2，2026-11-14 CST 核自 GitHub `husonlab/malt` 与 Bioconda）是基于比对的宏基因组分箱工具，已集成在 `nf-core/eager` 中。它输入读段和 MALT 数据库，输出 rma 文件与物种表。

[HOPS](https://github.com/rhuebler/HOPS)（工具，v0.35，2026-11-14 CST 核自 GitHub `rhuebler/HOPS` 0.35 发布版，方法核查中亦见 Bioconda 记录；[doi:10.1186/s13059-019-1903-0](https://doi.org/10.1186/s13059-019-1903-0)）整合 MALT 与 MaltExtract，面向读段和 MALT 数据库做带损伤鉴定的微生物筛查，输出物种列表与损伤统计。用于葡萄种子时，它只适合分析微生物和植物病原组成。它不能用来鉴定葡萄内源 DNA 的真实性。

[vg Giraffe](https://github.com/vgteam/vg)（工具，v1.78.0；见 vitis-popgen 第 11 节，亦见 AM17）将古代 FASTQ 读段比对到葡萄泛基因组图，输出 GAM/BAM 与 VCF，便于和线性比对的等位基因平衡作对比（项目 20）。跑考古种子前，先用降采样现代葡萄练手。

[samtools](https://github.com/samtools/samtools) + Picard MarkDuplicates 或 DeDup（工具；2026-11-14 CST 核查版本为 samtools 1.25、Picard 3.5.0、DeDup 0.12.9；[doi:10.1093/gigascience/giab008](https://doi.org/10.1093/gigascience/giab008)）负责比对后的 SAM/BAM 过滤与去重，输出去重 BAM 和 flagstat 报告。对合并后的单端古DNA读段，默认用 DeDup，因为它同时看两端坐标；Picard MarkDuplicates 只看 5 端坐标，容易多删。MarkDuplicates 可以留作对照。若改用默认之外的工具，务必写明原因。

[CircularMapper](https://github.com/apeltzer/CircularMapper)（工具，v1.93.5，2026-11-14 CST 核自 GitHub `apeltzer/CircularMapper` 与 Bioconda）把 FASTQ 读段比对到环状细胞器参考 FASTA（质体、线粒体）并输出 BAM，改善环状首尾处的比对效果。它只是核基因组 `bwa aln` 的补充，无法替代后者。

[bowtie2](https://github.com/BenLangmead/bowtie2)（工具，v2.5.5，2026-11-14 CST 核自 GitHub `BenLangmead/bowtie2` 与 Bioconda）是 `nf-core/eager` 提供的备选局部比对器，读入 FASTQ 和参考基因组并输出 BAM。仓库现有脚本并不默认用它。仅在预先登记了与 `bwa aln` 的对比实验时才启用。

[bwa aln](https://github.com/lh3/bwa)（关闭 seed；工具，v0.7.19，2026-11-14 CST 核自 GitHub `lh3/bwa` 与 Bioconda；[doi:10.1186/1471-2164-13-178](https://doi.org/10.1186/1471-2164-13-178)）是损伤古DNA短读的默认比对器，将合并后的 FASTQ 比对到参考 FASTA 并输出 BAM。每项参数和出处都要分开写清，别把仓库脚本里的值和文献参数混成一团。核对 Schubert et al. 2012（10.1186/1471-2164-13-178）原文可见：Illumina 数据用 `-l 1024` 关闭 seed，且保留默认 `-n` 0.04；文中的 `-l 1024 -i 0 -o 2 -n 0.03` 属于 Helicos 平台设置，不适用于 Illumina。古人类研究常用的 `-n 0.01 -o 2`（常搭配 `-l 16500`）经 Dolenz et al. 2024 引述为出自 Green et al. 2010，原始出处仍 [待确认]。至于参数化 BWA-aln、BWA-mem 和 NovoAlign 在模拟人类读段上的评测，见下方 Oliva et al. 2021。该文并未指定唯一的最佳比对器。

两篇核心比对参考文献为上述参数提供了依据。Oliva et al. 2021（[doi:10.1093/bib/bbab076](https://doi.org/10.1093/bib/bbab076)）在模拟人类读段上评测了 30 种古DNA比对策略：特定参数下的 BWA-aln、BWA-mem 和 NovoAlign 都能做到高精度和低参考偏倚，经过 MAPQ 过滤后表现更好；无偏的 NovoAlign 需要配合 IUPAC 参考基因组。Schubert et al. 2012（[doi:10.1186/1471-2164-13-178](https://doi.org/10.1186/1471-2164-13-178)；与上方 `bwa aln` 条目共用同一 DOI，此处单列作出处说明）给出了 Illumina 数据用 `-l 1024` 关闭 seed 的依据，与文中 Helicos 命令行有所区分。该文证明了什么、没证明什么，见上方 `bwa aln` 条目。

另外 3 篇文献专门讨论参考偏倚。Dolenz et al. 2024（*Unravelling reference bias in ancient DNA datasets*，Crossref 2024-07-01 发布，EuropePMC PMID 38960861，[doi:10.1093/bioinformatics/btae436](https://doi.org/10.1093/bioinformatics/btae436)）评估了不同比对器和 MAPQ 阈值引入的古DNA参考偏倚，测试数据包含植物（玉米）例子，把古籽比对到 PN40024 时很有参考价值。Günther and Nettelblad 2019（[doi:10.1371/journal.pgen.1008302](https://doi.org/10.1371/journal.pgen.1008302)）研究了低覆盖古DNA中的参考偏倚，同样关联古籽向 PN40024 的比对。Martiniano et al. 2020（[doi:10.1186/s13059-020-02160-7](https://doi.org/10.1186/s13059-020-02160-7)）验证了用图基因组比对压低古DNA参考偏倚的效果。

<a id="section-9"></a>
## 9. 损伤鉴定

<!-- PROSE:SECTION:A09 -->
损伤图谱既是真实性鉴定步骤，也决定了分型前怎么处理残留损伤。先按文库类型和 UDG 处理定好预期。双链文库通常在 5 端呈现 C 到 T、3 端呈现 G 到 A 替换，单链文库两端均为 C 到 T，UDG-half 处理后损伤基本留在末端 1 到 2 个碱基。
<!-- /PROSE:SECTION:A09 -->

![胞嘧啶水解脱氨变成尿嘧啶，是古 DNA 片段末端 C→T 损伤的化学基础。](figures/verified_20261224/S19_commons_cytosine_deamination_to_uracil.png)

*胞嘧啶水解脱氨变成尿嘧啶，是古 DNA 片段末端 C→T 损伤的化学基础。* Yikrazuul。[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:DesaminierungCtoU.png)。许可：Public domain；原样转载，未改动。

![古 DNA 读段 5' 端的损伤曲线：随距读段末端距离变化的替换频率。](figures/verified_20261224/G05_M056_adna_5p_damage_profile_PMC13283477_figA2.png)

*古 DNA 读段 5' 端的损伤曲线：随距读段末端距离变化的替换频率。* Kazanskii M, Golikova M, Kasianov A 等（2026），*Biology Methods & Protocols*，Fig. A2。[doi:10.1093/biomethods/bpag028](https://doi.org/10.1093/biomethods/bpag028)（PMC13283477）。许可：CC BY 4.0；由 WebP 转为 PNG，内容未改动。

![用 BWA-aln 比对的古基因组数据中最短读长阈值的评估：猛犸象、玉米、人和马等数据的 AMBER 图，以及模拟数据的错配和片段长度分布。](figures/verified_20261224/refbias2024_fig1_amber_min_read_length.png)

*用 BWA-aln 比对的古基因组数据中最短读长阈值的评估：猛犸象、玉米、人和马等数据的 AMBER 图，以及模拟数据的错配和片段长度分布。* Dolenz S, van der Valk T, Jin C 等（2024），*Bioinformatics* 40，Fig. 1。[doi:10.1093/bioinformatics/btae436](https://doi.org/10.1093/bioinformatics/btae436)。许可：CC BY 4.0；原样转载，未改动。

本节 8 个条目分成四组。损伤图谱计算有 DamageProfiler 和 mapDamage2 两套备选。损伤读段过滤由 PMDtools 与 pyDamage 互补完成。完成图谱评估后，按序用 bamUtil trimBam 和按文库类型及 UDG 设定损伤预期的思路处理读段。最后附 Briggs et al. 2007 与 Sawyer et al. 2012 两篇互补的经典文献。

[DamageProfiler](https://github.com/Integrative-Transcriptomics/DamageProfiler)（工具，v1.1，2026-11-14 CST 核自 GitHub `Integrative-Transcriptomics/DamageProfiler` 与 Bioconda；[doi:10.1093/bioinformatics/btab190](https://doi.org/10.1093/bioinformatics/btab190)）读入 BAM 和参考基因组，输出损伤图与统计表，速度比 mapDamage2 更快，也是 `nf-core/eager` 中的备选方案。最后一个带标签发布版仍停留在 1.1（2020 年）。Bioconda 目前同步的也是这个版本。

[mapDamage2](https://github.com/ginolhac/mapDamage)（工具，v2.2.3，2026-11-14 CST 核自 GitHub `ginolhac/mapDamage` 与 Bioconda，亦见 AM17；[doi:10.1093/bioinformatics/btt193](https://doi.org/10.1093/bioinformatics/btt193)）读入 BAM 与参考基因组，输出碱基错掺图和可选的碱基质量重标定 BAM，是 AM17 和 `scripts/run_mapdamage.sh` 默认的损伤及片段长度分析工具。仓库现有封装跑的是 `mapDamage -i BAM -r REF -d OUT --merge-reference-sequences`。除非重新验证过新参数，别随意换掉这组写法。写方法报告损伤图时，应一并引用初代 mapDamage 论文（Ginolhac et al. 2011，10.1093/bioinformatics/btr347）。`--rescale` 能调低疑似损伤碱基的权重，作为硬切除端点的替代策略，建议先在降采样数据上把两种做法对比一下。

[PMDtools](https://github.com/pontussk/PMDtools)（工具，v0.60，2026-11-14 CST 核自 GitHub `pontussk/PMDtools` 与 Bioconda；Skoglund et al. 2014，[doi:10.1073/pnas.1318934111](https://doi.org/10.1073/pnas.1318934111)）按死后损伤给 BAM 里的每条读段打分并过滤，输出 PMD 过滤后的 BAM 和分值表。它能把内源读段与更像现代的读段分开。

[pyDamage](https://github.com/maxibor/pydamage)（工具，v1.0，2026-11-14 CST 核自 GitHub `maxibor/pydamage` 与 Bioconda/PyPI；[doi:10.7717/peerj.11845](https://doi.org/10.7717/peerj.11845)）从 BAM 按参考条目（per-contig）估算损伤。面对海量参考序列（宏基因组或竞争性比对）时用得上。

[bamUtil trimBam](https://github.com/statgen/bamUtil)（工具，v1.0.15，2026-11-14 CST 核自 GitHub `statgen/bamUtil` 发布版 v1.0.15；方法论文 DOI [待确认]）按文库类型和 UDG 处理方式切掉 BAM 读段两端各 N 个碱基（例如 UDG-half 后每端切 2 nt），产出修剪后的 BAM 再做伪单倍型调用。这是方法核查里指定的默认端点修剪工具。

按文库类型与 UDG 设定损伤预期（2026-11-14 CST 遗传与方法核查整理的实操思路）把损伤图谱直接落成修剪或过滤方案。判读图谱前须先对准预期。双链文库呈 5 端 C 到 T、3 端 G 到 A，单链文库两端均为 C 到 T，UDG-half 后损伤主要留在末端 1 到 2 个碱基。全 UDG 能去掉大部分这类损伤，但植物甲基化胞嘧啶（CG/CHG/CHH）脱氨生成的 T 去不掉。

两篇经典论文奠定了损伤判读的底子。Briggs et al. 2007（[doi:10.1073/pnas.0704665104](https://doi.org/10.1073/pnas.0704665104)）定义了用于古DNA鉴定的末端 C 到 T 替换模式。Sawyer et al. 2012（[doi:10.1371/journal.pone.0034131](https://doi.org/10.1371/journal.pone.0034131)）剖析了损伤比例和片段长度与年代的关系，明确指出死后损伤算不上简单的分子钟。

<a id="section-10"></a>
## 10. 污染估计

<!-- PROSE:SECTION:A10 -->
优先采用适用于植物的污染检查：空白对照测序、物种组成分析，以及对比 PMD 过滤前后的分析结果。AuthentiCT 仅适用于单链文库。hapCon 及其他依赖男性 X 染色体的方法不适用于葡萄。古葡萄籽中异常的杂合度或等位基因比例，也可能源于母本与胚或含胚乳的组织混合，不一定是污染。仅凭等位基因比例既无法区分组织混合与现代污染，也无法判断哪一组分来自母本。区分组织混合与现代污染的主要依据是损伤分层读段与片段长度分布，亲子关系检验只能排除无关的污染源（详见第 13 节的构想与流程页）。
<!-- /PROSE:SECTION:A10 -->

![BADGER 评测：现代人污染比例升高时各亲缘关系推断方法的表现，以及 5% 污染下的混淆矩阵。](figures/verified_20261224/badger2026_fig5_relatedness_contamination.png)

*BADGER 评测：现代人污染比例升高时各亲缘关系推断方法的表现，以及 5% 污染下的混淆矩阵。* Lefeuvre M, Marsolier J, Bon C 等（2026），*Genome Biology* 27，Fig. 5。[doi:10.1186/s13059-026-04016-y](https://doi.org/10.1186/s13059-026-04016-y)。许可：CC BY 4.0；原样转载，未改动。

本节 5 个条目分成两组。第一组是有严格前提的基于模型工具，包括 AuthentiCT、hapCon 和 schmutzi 三项备选（后两者主要是防误用警示）。第二组是互补的植物适用检查手段，包括空白对照加物种组成及杂合度过量核查，以及 PMD 过滤漂移检验。

[AuthentiCT](https://github.com/StephanePeyregne/AuthentiCT)（工具，v1.0.1，2026-11-14 CST 核自 GitHub `StephanePeyregne/AuthentiCT` 2023-03-10 的 v1.0.1 发布版；[doi:10.1186/s13059-020-02123-y](https://doi.org/10.1186/s13059-020-02123-y)）基于 BAM 或损伤模式估算现代污染比例，只要有参考基因组就能跨物种运行，但严格限定单链文库。按官方 README 说明，不得用于 UDG 处理后的数据，也别在 PMD 过滤后跑。该仓库地址（`https://github.com/StephanePeyregne/AuthentiCT`）有效可用，并非 404。本流程默认的双链文库分支切勿调用它。

[hapCon](https://github.com/hringbauer/hapROH)（工具，版本 [待确认]，Huang et al. 2022 论文已核对但软件标签未查；[doi:10.1093/bioinformatics/btac390](https://doi.org/10.1093/bioinformatics/btac390)）借助单倍型调用和参考面板估算人类污染，底层依赖半合子的男性 X 染色体（Huang and Ringbauer 2022）。葡萄没有这种染色体。这个工具无法靠测试适配葡萄，留在这里只为防止误用，道理和 schmutzi 一样。

[schmutzi](https://github.com/grenaud/schmutzi)（工具，v1.5.7，2026-11-14 CST 核自 GitHub `grenaud/schmutzi` 与 Bioconda；[doi:10.1186/s13059-015-0776-0](https://doi.org/10.1186/s13059-015-0776-0)）读入线粒体 BAM 估算污染，本来是为人类线粒体 DNA 写的，不是葡萄核基因组污染工具。若想尝试用到葡萄上必须先做验证。这里单列条目，只为避免直接照搬到葡萄核数据。

空白对照、物种组成与杂合度过量检查（实操思路，无单一软件 DOI）汇总比对 BAM 与测序空白，结合空白对照、竞争性比对、物种组成和杂合度过量给出质控结论。母本组织与胚混合同样会把等位比例拉离 0.5，很容易被误判成污染。碰到异常的等位比例或杂合度时，要把组织混合和现代 DNA 污染当成竞争假说同时排查。单看等位比例分不开这两者。进一步检验方案见第 13 节预注册的双基因型混合检验。

PMD 过滤漂移检验（实操构想，基于本目录已收录的 [PMDtools](https://github.com/pontussk/PMDtools)，[doi:10.1073/pnas.1318934111](https://doi.org/10.1073/pnas.1318934111)）拿同一份 BAM，分别用 PMDtools 过滤后读段和全部读段跑一遍 PCA 投射与 f4 统计，比对两组结果的落点。一旦位置明显漂移，就高度怀疑混入了现代葡萄 DNA 污染。这套检查适用于植物，而 hapCon 用不上。

<a id="section-11"></a>
## 11. 低覆盖度基因分型与补全

<!-- PROSE:SECTION:A11 -->
低覆盖度样本先走基因型似然或伪单倍型调用。伪单倍型调用是在每个位点随机抽一条读段，对等位基因本身无偏，但会丢掉个体内部的杂合信息，因此不能直接拿去算杂合度。低覆盖度下按多数原则判定杂合位点会引入偏倚，应改用随机抽样或基因型似然。这一点在高度杂合的葡萄里比人类数据影响更重。只有在降采样现代样本上完成预注册准确性测试后，才可用 GLIMPSE2 做基因型填充。单链文库跑 pileupCaller 时须加上 `--singleStrandMode` 参数。
<!-- /PROSE:SECTION:A11 -->

![两种基因型推断方法对古基因组填充的影响：现代基因组的主成分分析及七个古代个体的投影，区分一致的填充结果与 ATLAS、bcftools 不一致的结果。](figures/verified_20261224/imputation2024_fig2_pca_genotype_callers.png)

*两种基因型推断方法对古基因组填充的影响：现代基因组的主成分分析及七个古代个体的投影，区分一致的填充结果与 ATLAS、bcftools 不一致的结果。* Garrido Marques A, Rubinacci S, Malaspinas AS 等（2024），*Scientific Reports* 14，Fig. 2。[doi:10.1038/s41598-024-56584-3](https://doi.org/10.1038/s41598-024-56584-3)。许可：CC BY 4.0；原样转载，未改动。

本节 4 个工具分成两组。第一组是须经现代样本降采样验证后再用的补全备选（GLIMPSE2）。第二组是低覆盖度调用的三套备选（ANGSD 单倍型调用与基因型似然、ATLAS、sequenceTools pileupCaller）。

[GLIMPSE2](https://github.com/odelaneau/GLIMPSE)（工具，v2.0.0，2026-11-14 CST 核自 GitHub `odelaneau/GLIMPSE` 最新稳定标签 v2.0.0；[doi:10.1038/s41588-023-01438-3](https://doi.org/10.1038/s41588-023-01438-3)）结合现代单倍型参考面板，对低覆盖度 BAM 或基因型似然做填充并输出补全后的 VCF。用于古代葡萄前，先用降采样现代葡萄测准精度（AM17，项目 20）。GitHub 上的 v2.0.1 标为预发布版（2026-11-14 CST 核查），虽 Bioconda 的 `glimpse-bio` 里可能仍挂着 2.0.1，本目录按不收 RC 和 beta 版的原则锁定 2.0.0。

[ANGSD](https://github.com/ANGSD/angsd) 单倍型调用与基因型似然（工具，v0.940；见 vitis-popgen 第 2 节；[doi:10.1186/s12859-014-0356-4](https://doi.org/10.1186/s12859-014-0356-4)）是极低覆盖度下更推荐的似然路线，读入 BAM 和位点列表，输出随机单倍型调用或基因型似然用于群体结构分析，避免硬叫二倍体基因型。未做 UDG 处理的数据建议只保留颠换位点。葡萄杂合度高，简单按多数原则叫出的基因型噪声太大。

[ATLAS](https://bitbucket.org/wegmannlab/atlas)（工具，Bioconda `atlas` 2.0.4；仓库链接与上游确切标签 [待确认]）是考虑损伤模型的古DNA检测工具，从 BAM 输出基因型似然或 VCF。本次核查未在 GitHub 上定位到预期的 Wegmann 课题组源码库。钉死版本前先核实 Bitbucket 来源。

[sequenceTools pileupCaller](https://github.com/stschiff/sequenceTools)（工具，v1.6.0.0，对应 GitHub 2026-01-28 发布版，2026-11-14 CST 核自 GitHub `stschiff/sequenceTools` 与 Bioconda）从 BAM 和 SNP 列表直接做伪单倍型调用，输出 EIGENSTRAT 或单倍型 VCF，常用来把古DNA投到现代 SNP 面板上。单链文库务必加 `--singleStrandMode`（自 v1.4.0 起支持）。未做 UDG 处理的数据要剔除转换位点或采取其他损伤校正措施，同时保证位点清单与现代面板完全对齐。

<a id="section-12"></a>
## 12. 测年

<!-- PROSE:SECTION:A12 -->
优先对同一粒种子或同背景配对种子做放射性碳十四测年，有条件时结合标本馆采集年份。分子末端定年应只用颠换位点或 UDG 数据。末端定年给出的是种子的死亡年代，克隆基因型的起源往往早得多。若古葡萄籽与现存栽培品种属于同一克隆，分子末端定年基本不提供有效时间信息。
<!-- /PROSE:SECTION:A12 -->

本节 7 个条目分为两组。第一组是分子末端定年备选（优先用颠换位点），涵盖 BEAST 2、LSD2、TreeTime 以及区分种子死亡年代与克隆起源的建模思路。第二组是互补的碳十四测年与校正工具，包括单粒或配对种子的 AMS 碳十四测年、Bchron 与 rcarbon。

[BEAST 2](https://www.beast2.org/)（工具，v2.7.8；见 vitis-popgen 第 3 节）读入多序列比对与末端日期，推断古代葡萄序列的定年树。数据应限制在颠换位点或 UDG 处理序列，并跑末端日期随机化检验。标明采集年份的标本馆标本比测年粗略的种子更稳妥。末端日期只代表种子死亡时间，对应克隆基因型可能早已存续数百年。古籽若与现存品种同属一个克隆，末端定年几乎没信息量，只适合相隔有性繁殖世代的样本。

[LSD2](https://github.com/tothuhien/lsd2)（工具，v2.4.1，2026-11-14 CST 核自 GitHub `tothuhien/lsd2` 与 Bioconda）对带日期末端的进化树做最小二乘定年，输出定年树。约束条件与 BEAST 2 相同。优先用颠换位点或 UDG 数据，区分种子死亡年代与可能早了数百年的克隆起源，仅用于相隔有性世代的样本，别拿同克隆古籽硬跑。

[TreeTime](https://github.com/neherlab/treetime)（工具，v0.12.1，2026-11-14 CST 核自 GitHub `neherlab/treetime` 与 Bioconda）输入进化树与末端日期做快速时间树放置。它只作合理性核查，不当作葡萄驯化时钟。与 BEAST 2、LSD2 一样，优先采用颠换位点或 UDG 数据，区分种子死亡时间与古老克隆基因型，只对相隔有性世代的样本做末端定年。

区分种子死亡年代与克隆起源（2026-11-14 CST 方法与遗传学核查整理的建模思路）要求将 AMS 测年结果和分子比对转化为区分两种时间尺度的模型设定。碳十四或末端定年测到的是种子死亡年代。克隆基因型往往更早就已存在。只要古籽和现存品种属于同一克隆，分子分支长度几乎为零，末端定年也就毫无信息量。

对同一粒种子或配对种子做 AMS 放射性碳十四测年（方案；Cohen et al. 2023 [doi:10.1073/pnas.2213563120](https://doi.org/10.1073/pnas.2213563120) 与 Inanli et al. 2026 等均已应用）是在材料允许时直接测定同一粒样本，否则测定同一考古背景中紧密伴生的种子，获得直接碳十四年代。Cohen et al. 2023 正是结合古DNA与碳十四的葡萄案例。所选校正曲线（IntCal）须写入实验报告。

[Bchron](https://cran.r-project.org/package=Bchron)（工具，v4.7.8，2026-11-14 CST 核自 CRAN `Bchron`）用于在 R 中完成贝叶斯碳十四校正和年代学建模。它把原始碳十四测定值转为校正年代。

[rcarbon](https://cran.r-project.org/package=rcarbon)（工具，v1.5.2，2026-11-14 CST 核自 CRAN `rcarbon`）读入测年结果，执行碳十四校正、累积概率分布（SPD）与年代汇总，输出校正分布。OxCal 在考古界同样常用。它属于厂商闭源软件，本次构建未核对版本 [待确认]。

<a id="section-13"></a>
## 13. 与现代样本的下游群体遗传分析

<!-- PROSE:SECTION:A13 -->
把古代样本投射到去克隆后的现代样本 PCA 空间，计算 f 统计量，并检验它与现存品种的身份关系。同一克隆与一级亲缘的结论必须分开表述，因为二者都建立在尚未直接验证的组织来源假设之上。与 vitis-popgen 的重叠在预期之内。低覆盖度亲缘分析要选经过校准的工具，切勿直接套用 KING 的硬判定阈值。同一考古单元出土的种子可能互为同胞，必须先查亲缘。本节预注册的混合检验用于区分单一基因型与混合状态；若存在胚乳，则需改用两参数模型；仅凭等位基因比例既分不开组织混合与现代污染，也判不出母本组分。
<!-- /PROSE:SECTION:A13 -->

![ABBA–BABA（D 统计量）背后的群体谱系与一次渗入事件。](figures/verified_20261224/S12_dstat2015_fig1a_abba_baba_genealogy.png)

*ABBA–BABA（D 统计量）背后的群体谱系与一次渗入事件。* Martin SH, Davey JW, Jiggins CD（2015），*Molecular Biology and Evolution* 32，Fig. 1A。[doi:10.1093/molbev/msu269](https://doi.org/10.1093/molbev/msu269)（PMC4271521）。许可：CC BY 4.0；从已发表原图裁出，其余内容未改动。

本节 11 个条目分成四组。跨时代克隆匹配包含五项互补条目：与现存品种的身份判定、READv2、KIN（KINgaroo）、BREADR，以及预注册的种子组织混合等位比例检验。向现代样本投射按序包含四项：ADMIXTOOLS 2（f 统计量与 qpAdm）、古代品种上的 hapROH、smartpca lsqproject，以及把现代样本放在同等口径下处理。低覆盖度 ROH 与杂合度备选工具为 ROHan。考古单元内亲缘检查包含一项互补思路：排查同单元出土种子的同胞关系。

与现存品种的身份判定（构想；实证见 Ramos-Madrigal 2019 [doi:10.1038/s41477-019-0437-5](https://doi.org/10.1038/s41477-019-0437-5)、Noraz 2026、Pérez-Jordà 2026）比对古代与现代基因型并辅以污染核查，判断古籽与现存品种究竟是同一克隆、一级亲缘，还是仅同属一个大群体。只有 DNA 主要来自母本种皮时，同一克隆才成立。若主要来自胚，对应母本品种的预期结果应是亲子关系。写结果时务必把同一克隆与一级亲缘分开汇报，并选用在同深度降采样现代样本对上校准过的低覆盖亲缘工具（READv2、KIN、BREADR），别用笼统的 'kinship or IBS' 阈值，也别套用 KING 硬调用门槛。古籽一旦与现存品种同属一个克隆，分子末端定年就没有信息量。

[READv2](https://github.com/GuntherLab/READv2)（工具，v2.1.1，2026-11-14 CST 核自 GitHub `GuntherLab/READv2` 发布版 2.1.1；[doi:10.1186/s13059-024-03350-3](https://doi.org/10.1186/s13059-024-03350-3)）基于伪单倍型 PLINK 或 EIGENSTRAT 数据的两两错配率推断亲缘关系，最远可到三级。该工具按人类数据开发，用到葡萄上必须拿降采样到同等深度的现代克隆对和亲缘对校准。Noraz 等 2026（doi:10.1038/s41467-026-70166-z）曾借助 VIVC 为葡萄克隆做过校准，这一点已在 2026-11-14 的文献复审中对照原文确认。这是当前主线版本，初代 READ 论文（10.1371/journal.pone.0195491）不另作工具条目。

[KIN (KINgaroo)](https://github.com/DivyaratanPopli/Kinship_Inference)（工具，v3.1.4，2026-11-14 CST 核自 GitHub `DivyaratanPopli/Kinship_Inference` 发布版 v3.1.4；[doi:10.1186/s13059-023-02847-7](https://doi.org/10.1186/s13059-023-02847-7)）通过 KINgaroo 读入 BAM，利用隐马尔可夫模型识别 IBD 片段并判定亲缘等级，在人类测试中覆盖度可低至约 0.05 倍，同时可选污染校正和 ROH 模型。套用到葡萄前同样需要校准。

[BREADR](https://cran.r-project.org/package=BREADR)（工具，v1.1.0，2026-11-14 CST 核自 CRAN `BREADR` 1.1.0；[doi:10.32614/CRAN.package.BREADR](https://doi.org/10.32614/CRAN.package.BREADR)）面向极低覆盖度伪单倍型 EIGENSTRAT 数据，输出 identical/twins、一级、二级或无关的后验概率。完成校准后，identical 类可直接用于克隆匹配。

预注册的种子组织混合等位比例检验（构想，2026-11-14 CST 目录修订；输入高深度 BAM 或 VCF，输出混合模型拟合、等位比例直方图和辅助三等位计数）适用于拿到高深度古籽数据的情形，分析对象为在至少一个推断基因型上呈杂合的位点。种皮加胚的混合由两个二倍体基因型组成，设母本（种皮）DNA 占比为 m，次要等位的预期比例会随 m 连续变化：母本 AA、胚 AB 位点的 B 比例约等于 (1−m)/2，母本 AB、胚 AA 位点约等于 m/2，二者皆杂合的位点仍靠近 0.5。单一的 0.5 峰符合单个二倍体基因型，偏离 0.5 的额外分量则指向混合。1/3（或 2/3）峰只是纯胚乳的特例，比如母本 AA 配上父本贡献的 B（胚乳 AAB）。若同时混有胚乳 DNA，卵细胞和极核同出一枚大孢子，同一花粉粒的两个精子基因型也相同，整粒籽在单倍型上仍由母本和父本来源单倍型混合构成，但单个参数 m 不再等于种皮占比，须升级为两参数的三单倍型模型。单靠等位比例既判不出哪个成分来自母本，也分不开组织混合和现代污染，因为两者在数据上都表现为基因型混合。三等位位点只当辅助指标。要区分组织混合与现代污染，主要靠两条证据：（i）按损伤分层，检验只留带末端 C→T 的读段时次要基因型是否仍在；（ii）比较片段长度分布。亲子检验只起辅助作用，能排掉无关现代污染，但挡不住来自亲缘品种的污染，且亲子约束必须涵盖自交（父本就是母本）。

这项检验的预注册阈值仍为 [待确认]。所有门槛必须在碰古样本前锁定，本目录不编造数字。具体设计（全部数值门槛 [待确认]）如下：主分析限定颠换位点，用似然比检验配合参数自助法，比较单一基因型模型、无约束混合模型以及带亲子约束的混合模型（亲子约束须包含父本即母本的自交情形；若跑贝叶斯版本，只作敏感性分析）。第二层区分组织混合与现代污染时，仍以损伤分层或 PMD 读段及片段长度分布为主，谨记亲缘品种造成的现代污染同样可能通过亲子似然比检验。看古数据之前，必须先跑完阴性对照（现代样本降采样并加损伤）和阳性对照（模拟亲子对混合、自交情景、胚乳情景，以及无关污染和亲缘品种污染），把门槛锁死。本次复查过的所有已发表葡萄籽古DNA研究都没有报告过这项检验。背景文献见 Li 和 Berger 2012（10.1111/j.1469-8137.2012.04182.x）胚乳发育综述，文中两份母本加一份父本的胚乳比例此处按被子植物常见情况陈述 [待确认]；Le 等 2026（10.1111/1755-0998.70210）仅把种子组织倍性当作稻和大麦研究的背景提及。

[ADMIXTOOLS 2](https://github.com/uqrmaie1/admixtools) f 统计量与 qpAdm（工具，v2.0.1；见 vitis-popgen 第 6 节；[doi:10.7554/elife.85492](https://doi.org/10.7554/elife.85492)）在预先登记群体划分后，基于基因型区块联合古代和现代群体计算 f3、f4 与 qpAdm 混合模型。这里与 vitis-popgen 的重叠是有意保留的。

古代品种上的 [hapROH](https://github.com/hringbauer/hapROH)（工具，GitHub/PyPI 最新为 0.70，Bioconda 滞后在 0.64；见 vitis-popgen 第 8 节；[doi:10.1038/s41467-021-25289-w](https://doi.org/10.1038/s41467-021-25289-w)）依托现代单倍型参考面板，从低覆盖度单倍型调用中检测 ROH。该软件按人类 1240k 和千人基因组面板开发测试，原始发行版仅适配人类。想用到 *Vitis* 上，必须先建好 *Vitis* 定相单倍型面板并在降采样到目标深度的现代葡萄上验证通过，未经验证的结果严禁汇报。克隆繁殖不会产生 ROH。ROH 只反映所测基因型在有性起源那一代的近交水平，实战中优先选跨物种通用的 ROHan，深度够高时直接用 `bcftools roh`。

[smartpca](https://github.com/DReichLab/EIG) `lsqproject`（工具；EIGENSOFT，版本说明同 vitis-popgen 第 2 节）将古代基因型投射到去克隆后的现代葡萄 EIGENSTRAT PCA 空间，不让古代样本左右主成分坐标轴。缺失率和碱基损伤仍会拉偏投射落点。出图时务必一并报告覆盖度以及转换/颠换过滤口径。

按同等口径处理现代样本（2026-11-14 CST 方法核查整理的实操思路）要求在跑 PCA 投射或 f 统计之前，先把现代样本 BAM 或 VCF 转成严格匹配的基因型矩阵：用同一套 SNP 集做伪单倍型化，走相同的颠换过滤，必要时降采样到古样本深度。这样才能避免把技术差异误读成群体分化。

[ROHan](https://github.com/grenaud/ROHan)（工具，v1.0.7，2026-11-14 CST 核自 GitHub `grenaud/ROHan` 发布版 v1.0.7；[doi:10.1534/genetics.119.302057](https://doi.org/10.1534/genetics.119.302057)）直接从单个 BAM 联合估算杂合度与 ROH 片段，支持损伤校正且不依赖人类单倍型面板，可作 hapROH 的物种通用替代。原文摘要给出的可用覆盖度下限为现代样本 5−6 倍、中等损伤古代样本 7−8 倍。ROH 只反映有性起源时的近交，不代表无性系历史。

同一考古单元种子的同胞检查（2026-11-14 CST 遗传学核查整理的思路）利用同位置出土葡萄籽的低覆盖基因型算出亲缘表，再输出修剪或建模后的样本集。同一层位或同一串里的种子都可能是同胞。估算等位频率、做 PCA 或算 f 统计之前，必须先排查亲缘，逻辑与现代样本一致。

<a id="section-14"></a>
## 14. 工作流与流程

<!-- PROSE:SECTION:A14 -->
`nf-core/eager` 2.5.3 是默认的社区流程（AM17），对应的 Nextflow 版本上限为 22.10.6。本仓库已于 2026-10-21 收录捕获相关脚本。
<!-- /PROSE:SECTION:A14 -->

本节 4 条流程分成两组。社区通用流程有 EAGER 旧版 Java 流程、PALEOMIX 和 `nf-core/eager` 三套备选。仓库本地部分由现有捕获脚本和笔记互补构成。

EAGER（旧版 Java 流程，Peltzer et al. 2016，[doi:10.1186/s13059-016-0918-z](https://doi.org/10.1186/s13059-016-0918-z)）将 FASTQ 处理为 BAM 和质控结果。它只留着用来读懂老论文。新项目直接上 `nf-core/eager`。

[PALEOMIX](https://github.com/MikkelSchubert/paleomix)（流程，v1.4.1，2026-11-14 CST 核自 GitHub `MikkelSchubert/paleomix`；Schubert et al. 2014 Nature Protocols，[doi:10.1038/nprot.2014.063](https://doi.org/10.1038/nprot.2014.063)）是另一套古DNA备选流程。它读入 FASTQ 和参考基因组，串联比对、过滤与下游系统发育准备，输出 BAM 和系统发育输入文件。

[nf-core/eager](https://nf-co.re/eager)（流程，v2.5.3，2025-03-18 发布；v3.0 Augsburg 截至 2026-11-14 CST 仍是未发布的开放里程碑；[doi:10.7717/peerj.10947](https://doi.org/10.7717/peerj.10947)）是 AM17 指定的默认端到端古DNA流程，读入 FASTQ 与参考基因组，串联 AdapterRemoval、`bwa aln`、DamageProfiler 或 mapDamage、DeDup 或 MarkDuplicates、Qualimap、preseq 以及可选的 PMDtools、Kraken2/MALT，输出 BAM、损伤图与 MultiQC 报告。由于 2.5.3 基于 DSL1，必须卡在 Nextflow >=20.07.1 且 <=22.10.6 之间。跑葡萄数据时，记得关掉或忽略其中的人类 ANGSD X 染色体污染模块。

[现有捕获脚本与笔记](https://github.com/Xuzhen-Li/grapevine-adna/tree/main/scripts)（流程；GitHub `Xuzhen-Li/grapevine-adna` `main` 分支提交 `fe75e89e`，2026-10-21 22:19 CST，2026-11-14 只读审计）保留了早期捕获测试的分析笔记与 mapDamage 封装，以双端 FASTQ 和 `VS1.final.fa`（笔记中的占位路径）为输入，串联 AdapterRemoval、`bwa aln`、`samtools` q30、Picard MarkDuplicates、Qualimap 和 mapDamage，产出单样本 BAM、损伤结果与 `stats.all.tsv`。仓库里现存文件为 `scripts/run_mapdamage.sh`，以及 `notes/cap_test.md`、`check_pcrbias.md`、`mergeBAM.md`。其余三个早期的捕获生成与比对统计脚本已移除，记录在 `REMOVALS.md` 中。

<a id="section-15"></a>
## 15. 植物与葡萄的特殊问题

<!-- PROSE:SECTION:A15 -->
葡萄古DNA面临几类棘手问题：抑制剂和多酚、缺少哺乳动物式的 X 染色体污染估算指标、性别决定区只是 2 号染色体上的一小段（没有异形性染色体）、PN40024 参考基因组偏差，以及跨越数世纪的无性系身份判定。质体序列虽呈母系遗传，在葡萄属内分辨率却偏低。核基因组里的 NUPT 和 NUMT 插入片段还会伪装成异质性。
<!-- /PROSE:SECTION:A15 -->

![植物古 DNA 研究流程：样本记录、去污染、提取、单链建库、比对、损伤认证与宏基因组评估。](figures/verified_20261224/S05_paleogenomics2019_fig3_plant_adna_workflow.png)

*植物古 DNA 研究流程：样本记录、去污染、提取、单链建库、比对、损伤认证与宏基因组评估。* Pont C, Wagner S, Kremer A, Orlando L, Plomion C, Salse J（2019），*Genome Biology* 20，Fig. 3。[doi:10.1186/s13059-019-1627-1](https://doi.org/10.1186/s13059-019-1627-1)（PMC6369560）。许可：CC BY 4.0；从已发表原图裁出，其余内容未改动。

本节全部 6 个条目同属一组互补内容。它们涵盖葡萄专有分析注意点，以及 Latorre et al. 2020、Ramos-Madrigal et al. 2026、Kistler et al. 2020、Gutaker and Burbano 2017 和 Meiri 2024 五篇植物及果树古基因组学文献。

葡萄专有分析问题（综合 DS14、项目 20 及本次审计整理的清单）把植物和葡萄的常见坑集中列清：组织中富含抑制剂与多酚；没有哺乳动物那种靠 X 染色体剂量估算污染的手段，包括 hapCon 在内的人类 X 染色体模块一概不能照搬；性别决定区仅占 2 号染色体一小段，没有异形性染色体，且栽培品种大多为两性花；质体呈母系遗传但在葡萄属内分辨率低，还常受核基因组内质体/线粒体插入（NUPT、NUMT）干扰；此外还有 PN40024 参考偏差与跨世纪无性系身份问题。质体组装另见 `grapevine-plastid`，性别决定区基因型见 `vitis-open-directions` 条目 22。

Latorre et al. 2020（[doi:10.1002/cppb.20121](https://doi.org/10.1002/cppb.20121)）提供了一套端到端植物古DNA操作指南。内容覆盖提取、建库和生信分析全流程。

Ramos-Madrigal et al. 2026（植物古基因组学短综述，期刊年份 2026，DOI 后缀为 2025，[doi:10.1016/j.pbi.2025.102856](https://doi.org/10.1016/j.pbi.2025.102856)）总结了植物古基因组学转向全基因组数据后的进展，覆盖驯化观念演进、植物与微生物共演化、沉积物 DNA，以及遗失多样性在作物改良里的潜力。此处表述紧扣摘要（EuropePMC PMID 41610813）。摘要没提多酚、PCR 抑制剂、单链文库、真实性鉴定或葡萄单宁，除非通读过全文 [待确认]，引这些具体话题请直接引用 Gansauge 单链文库系列以及 Bolognesi 2025 或 Wales 2014。

另外 3 篇综述从不同角度补齐了植物与果树古基因组学背景。Kistler et al. 2020（[doi:10.1146/annurev-arplant-081519-035837](https://doi.org/10.1146/annurev-arplant-081519-035837)）全面综述了考古、标本馆和沉积物中的植物古DNA研究。Gutaker and Burbano 2017（[doi:10.1016/j.pbi.2017.01.002](https://doi.org/10.1016/j.pbi.2017.01.002)）是一篇面向进化基因组学的植物古DNA短综述。Meiri 2024（[doi:10.1016/j.tig.2024.02.003](https://doi.org/10.1016/j.tig.2024.02.003)）专门梳理了包括葡萄在内的果树作物古基因组学进展。

<a id="section-16"></a>
## 16. 关键研究、公开数据与模拟

<!-- PROSE:SECTION:A16 -->
这里集中列出 DS14 已收录的公开葡萄古DNA数据集，以及用于测试流程的模拟读段生成器。本仓库不含任何未发表的基因型数据。
<!-- /PROSE:SECTION:A16 -->

![Svante Pääbo，古 DNA 研究的代表人物。](figures/verified_20261224/P_svante_paabo_plos.jpg)

*Svante Pääbo，古 DNA 研究的代表人物。* 图片：PLoS。[Wikimedia Commons](https://commons.wikimedia.org/wiki/File%3APlos_paabo.jpg)。许可：CC BY 3.0；原样转载，未改动。

本节 7 个条目分成三组互补内容。公开葡萄古DNA数据集包含 DS14 考古葡萄籽测序集、Cohen 2023 古代葡萄籽读段与 Inanli 2026 读段。古DNA读段模拟器收录 gargammel 和 ngsngs。相关古代植物研究补充了 Mascher et al. 2016（古代大麦）与 Kistler et al. 2017（DNA 降解模型）。

[DS14 考古葡萄籽测序数据](https://www.ebi.ac.uk/ena/browser/view/PRJNA489970)（资源，2026-11-14 登记于 `vitis-open-directions` 的 DS14 README，数据量同日核自 ENA，提供 ENA FASTQ；[doi:10.1038/s41477-019-0437-5](https://doi.org/10.1038/s41477-019-0437-5)）汇总了 PRJNA489970（法国捕获）、PRJEB89110（切塔穆拉）、PRJEB94459（法国 4000 年）和 PRJNA999173（佩尔托萨洞，关联论文 [待确认]）。里面没有任何未发表基因型。配套的 figshare 10.6084/m9.figshare.7610987 许可协议仍 [待确认]。

[Cohen 2023 古代葡萄籽读段](https://www.ebi.ac.uk/ena/browser/view/PRJNA887039)（资源；ENA 编号，非 DOI，2026-11-14 CST 核查）指向 ENA PRJNA887039，项目标题为 Ancient Negev grape DNA（共 20 个 run）。文献核查中同步记录的现代面板为 PRJNA887737 和 PRJNA647155。

[Inanli 2026 读段](https://www.ebi.ac.uk/ena/browser/view/PRJEB89110)（资源；ENA 编号，非 DOI，2026-11-14 CST 核查）指向 ENA PRJEB89110。该项目标题与 Inanli 等 2026 论文一致，首次公开于 2026-05-31。

[gargammel](https://github.com/grenaud/gargammel)（工具，v1.2.0，2026-11-14 CST 核自 GitHub `grenaud/gargammel` 与 Bioconda）依据参考基因组与设定参数模拟带损伤、片段长度分布和污染的古DNA FASTQ 读段，用于流程基准测试。采信项目 20 的补全阈值前，先拿它跑一遍模拟。

[ngsngs](https://github.com/rbaumannhansen/ngsngs)（工具，v0.9.2，2026-11-14 CST 核自 GitHub 与 Bioconda `ngsngs`）是灵活的 NGS 读段模拟器，依据参考基因组和特征文件生成带类古DNA属性的 FASTQ。往预注册里填参数前，先对照手册核实。

两篇古代植物相关论文可作方法参照。Mascher et al. 2016（[doi:10.1038/ng.3611](https://doi.org/10.1038/ng.3611)）展示了古代大麦籽粒全基因组测序的典型范例。Kistler et al. 2017（[doi:10.1093/nar/gkx361](https://doi.org/10.1093/nar/gkx361)）基于 185 个古基因组数据集拟合了 DNA 降解模型，但样本以哺乳动物骨骼为主，植物种子的降解规律未必一致。

<a id="section-17"></a>
## 17. 同时收入 vitis-popgen 的工具

<!-- PROSE:SECTION:A17 -->
这些工具有意同时收录在两个目录里，细节和版本完全一致。本列表只作交叉对照，不构成独立检测流程。与 vitis-popgen 共享的低覆盖度亲缘及 ROH 工具（READv2、KIN、BREADR、ROHan）已在第 13 节列出，此处不再重复。
<!-- /PROSE:SECTION:A17 -->

本节 18 个共享工具按 `vitis-popgen` 的 16 个分组排布。前六组覆盖基础处理与身份核查：BAM 处理（互补：samtools）、现代数据定相与补全（按序：GLIMPSE2）、读段质控（互补：fastp）、结构分析前的样本身份检查（互补：KING）、BAM 整理与比对后处理（互补：Picard），以及 VCF 质控与操作（互补：bcftools）。后十组覆盖群体结构、谱系与群体历史：全局祖源（备选：ADMIXTURE）、低覆盖度基因型似然方法（备选：ANGSD、PCAngsd）、PCA（备选：EIGENSOFT smartpca）、贝叶斯或定年进化树（备选：BEAST 2）、先 tsinfer 后 tsdate（按序：tsinfer）、SMC 类群体历史（备选：SMC++）、f 统计量与混合图（备选：ADMIXTOOLS 2、Dsuite）、常规 ROH 检测（备选：bcftools roh）、低覆盖度 ROH 检测（备选：hapROH），以及亲缘、IBD 与克隆性（互补：ngsRelate）。

[samtools](https://github.com/samtools/samtools)（工具，v1.25，2026-11-14 CST 核自 GitHub `samtools/samtools` 与 Bioconda；[doi:10.1093/gigascience/giab008](https://doi.org/10.1093/gigascience/giab008)）面向 SAM/BAM/CRAM 执行排序、建索引、标记重复、过滤并输出 BAM/CRAM 及比对统计。它与 bcftools、htslib 同属 1.25 系列。samtools 不是比对器，应归入 BAM 处理，别划到比对类别下。

[GLIMPSE2](https://github.com/odelaneau/GLIMPSE)（工具，v2.0.0，2026-11-14 CST 核自 GitHub `odelaneau/GLIMPSE` 最新稳定标签 v2.0.0；[doi:10.1038/s41588-023-01438-3](https://doi.org/10.1038/s41588-023-01438-3)）借单倍型参考面板补全低覆盖度 BAM 或基因型似然，输出补全后的 VCF。用于古DNA前，先用降采样现代葡萄测准精度（AM17，项目 20）。GitHub 上的 v2.0.1 为预发布版（2026-11-14 CST 核查），虽 Bioconda `glimpse-bio` 里可能仍列 2.0.1，目录按不收 RC 和 beta 标签的规范钉在 2.0.0。

[fastp](https://github.com/OpenGene/fastp)（工具，v1.4.0，GitHub `OpenGene/fastp` 2026-10-07 发布，2026-11-14 CST 核自 GitHub 与 Bioconda；亦见 `vitis-open-directions` AM02）对 FASTQ 修剪接头和低质量碱基。它同步写出修剪后 FASTQ 与 HTML/JSON 质控报告。

[KING](https://www.kingrelatedness.com/)（工具，v2.3.2，2026-11-14 CST 核自 Bioconda `king`；Manichaikul et al. 2010，[doi:10.1093/bioinformatics/btq559](https://doi.org/10.1093/bioinformatics/btq559)）输入硬调用的二倍体基因型（BED）计算亲缘表，用来区分克隆/重复与一级亲缘。阈值沿用 KING 手册（`https://www.kingrelatedness.com/manual.shtml`）：亲缘系数高于 0.354 归为重复/克隆组（每组只留一个样本），0.177-0.354 归为一级亲缘（只登记，不当作同一基因型删掉；AM26 以 0.177 作一级亲缘下限）。它不是低覆盖古籽的默认方法。低覆盖或古样本应改用 ngsRelate、READv2、KIN 或 BREADR，一级亲缘的具体处理方式因分析而异，见 `docs/WORKFLOW.md`。

[Picard](https://github.com/broadinstitute/picard)（工具，v3.5.0，GitHub `broadinstitute/picard` 2026-07-31 发布，按 CST 折算为 2026-08-01 02:56 CST，2026-11-14 CST 核自 GitHub 与 Bioconda）处理 BAM/SAM，完成 MarkDuplicates、读组修改、CleanSam 等整理并输出 BAM 与指标文件。Picard 只作用于 BAM，不处理 VCF。针对合并后的古DNA读段，默认去重工具仍是 DeDup（见第 8 节）。

[bcftools](https://github.com/samtools/bcftools)（工具，v1.25，2026-11-14 CST 核自 GitHub `samtools/bcftools` 与 Bioconda；[doi:10.1093/gigascience/giab008](https://doi.org/10.1093/gigascience/giab008)）读入 VCF/BCF 或 BAM，执行过滤、规范化、注释、统计及 ROH 检测（见第 8 节）。输出为 VCF/BCF 和统计表。

[ADMIXTURE](https://dalexander.github.io/admixture/)（工具，v1.3.0，2026-11-14 CST 核自 Bioconda `admixture`；[doi:10.1101/gr.094052.109](https://doi.org/10.1101/gr.094052.109)）基于经 LD 修剪的 SNP（BED）用最大似然估算祖源 Q 和 P 矩阵，是 AM13 的默认工具。分析前必须先去克隆，每组克隆或重复只留一个样本。一级亲缘别当作同一基因型直接删掉，跑 ADMIXTURE 时改用无亲缘子集或补充敏感性分析（见 `docs/WORKFLOW.md`）。K 值用交叉验证选定，再用 evalAdmix 检查拟合好坏。

[ANGSD](https://github.com/ANGSD/angsd)（工具，v0.940，2026-11-14 CST 核自 GitHub `ANGSD/angsd` 与 Bioconda；[doi:10.1186/s12859-014-0356-4](https://doi.org/10.1186/s12859-014-0356-4)）直接由 BAM 和参考基因组算出基因型似然、等位基因频率（MAF）、SFS、关联统计和单倍型调用。它是古DNA与低覆盖度现代数据的主力工具。不过它自带的人类 X 染色体污染模块用不到葡萄上。

[PCAngsd](https://github.com/Rosemeis/pcangsd)（工具，GitHub `Rosemeis/pcangsd` 2026-10-23 最新标签为 1.37.0，Bioconda/PyPI 滞后在 1.36.4；[doi:10.1534/genetics.118.301336](https://doi.org/10.1534/genetics.118.301336)）读入 ANGSD 风格的基因型似然，估算主成分和类混合结构。低覆盖度样本同样适用。

[smartpca (EIGENSOFT)](https://github.com/DReichLab/EIG)（工具，Bioconda `eigensoft` 9.0.0；`DReichLab/EIG` GitHub 标签为 v8.0.0 [待确认] (numbering)；[doi:10.1371/journal.pgen.0020190](https://doi.org/10.1371/journal.pgen.0020190)）基于 EIGENSTRAT 运行带收缩和 `lsqproject` 的 PCA，输出特征向量与投射主成分，常用来把古DNA投射到现代 PCA 空间。Bioconda 与 GitHub 编号不一致，务必钉死二进制版本。

[BEAST 2](https://www.beast2.org/)（工具，v2.7.8，2026-11-14 CST 核自 GitHub `CompEvol/beast2` 与 Bioconda）读入序列比对与先验，在具备时间校准时构建贝叶斯树并做末端定年。做古DNA末端定年时，优先用颠换位点或 UDG 数据。末端日期等于种子死亡时间，对应克隆基因型可能早已存续数百年。古籽若与现存品种属于同一克隆，分子末端定年几乎没有信息量，仅应针对相隔有性繁殖世代的样本使用。

[tsinfer](https://github.com/tskit-dev/tsinfer)（工具，v0.5.1，2026-11-14 CST 核自 conda-forge `tsinfer`，亦见 AM14；[doi:10.1038/s41588-019-0483-y](https://doi.org/10.1038/s41588-019-0483-y)）从已定相的大样本基因型推断树序列（ARG 近似），下游配对 tsdate。运行前须先去克隆并处理近亲关系（AM14，项目 10）。

[SMC++](https://github.com/popgenmethods/smcpp)（工具，v1.15.2，2026-11-14 CST 核自 GitHub `popgenmethods/smcpp` 与 Bioconda；[doi:10.1038/ng.3748](https://doi.org/10.1038/ng.3748)）从大量未定相基因组的 VCF 和群体标签推断有效种群大小（Ne）轨迹。每组克隆或重复样本须缩减至一个。若要估计近期 Ne，还须剔除或显式建模一级亲缘（见 `docs/WORKFLOW.md`）。

[ADMIXTOOLS 2](https://github.com/uqrmaie1/admixtools)（工具，v2.0.1，2026-11-14 CST 核自 GitHub `uqrmaie1/admixtools` v2.0.1，亦见 AM13；Maier et al. 2023 eLife，[doi:10.7554/elife.85492](https://doi.org/10.7554/elife.85492)）在 R 中基于基因型或 f2 区块计算 f2、f3、f4、qpAdm 和 qpGraph，并配套区组刀切检验。它是 AM13 的默认备选工具。

[Dsuite](https://github.com/millanek/Dsuite)（工具，版本 [待确认] (no tagged release)，本次核查中 GitHub `millanek/Dsuite` 无发布标签且无 Bioconda 包，与 AM13 一致；2021 年论文 [doi:10.1111/1755-0998.13265](https://doi.org/10.1111/1755-0998.13265)）读入 VCF 以及进化树或三元组文件，快速输出带区组刀切检验的 D、f4 比值和 f-branch 表。如 AM13 所述，其软件版本仍 [待确认]。

[bcftools roh](https://github.com/samtools/bcftools)（工具，v1.25，与第 1 节所列 bcftools 1.25 一致，也是 AM12 默认 ROH 工具；ROH 方法论文 Narasimhan et al. 2016，[doi:10.1093/bioinformatics/btw044](https://doi.org/10.1093/bioinformatics/btw044)，软件包仍适用 DOI 10.1093/gigascience/giab008）结合 VCF 与群体等位基因频率文件，用隐马尔可夫模型输出 ROH 表。AM12 采用去克隆后按群体估算的频率。这里不沿用默认频率文件。

[hapROH](https://github.com/hringbauer/hapROH)（工具，GitHub/PyPI 为 0.70，Bioconda 滞后在 0.64；[doi:10.1038/s41467-021-25289-w](https://doi.org/10.1038/s41467-021-25289-w)）输入伪单倍型或低覆盖度基因型及单倍型参考面板，输出 ROH 与近交估计。该工具在人类 1240k 和千人基因组面板上开发测试，默认仅适配人类。用到 *Vitis* 前必须自建 *Vitis* 定相单倍型面板并在降采样到目标深度的现代葡萄上验证，未验证结果不得报告。ROH 体现的是所测基因型在有性起源时的近交程度，无法用来反推数世纪的无性系历史。优先改用物种通用的 ROHan，深度充足时用 `bcftools roh`。

[ngsRelate](https://github.com/ANGSD/NgsRelate)（工具，v2.3.1，2026-11-14 CST 核自 GitHub `ANGSD/NgsRelate` 与 Bioconda；[doi:10.1093/gigascience/giz034](https://doi.org/10.1093/gigascience/giz034)）直接基于 ANGSD 基因型似然推断个体亲缘关系。它很适合低覆盖度数据。


## 2026-11-15 追加的教学章节

以上各行对应仓库现有首页（提交 `b6e4302e`，2026-11-15 17:29 CST）。本节只做追加，不替换首页。上方原有各行均保持原样。

本次更新在现有 `README.md`、`README.zh.md` 与 `catalog/CATALOG.tsv` 末尾追加内容并添入教学文件，未改动现有的 `scripts/02_map_adna.sh` 和 `scripts/03_dedup.sh`。README 和目录里的原有各行也悉数保持原样。

### 对现有首页行的勘误（只做指针；现有各行不改）

下面两条原有首页表述在教学上已由对应章节与目录勘误行取代。原有正文行本身保持不动。

- 现有第 286 行（`schmutzi`：「为人类设计的线粒体污染估计。不是葡萄核基因组污染工具。」）：见 [docs/03_contamination.md](docs/03_contamination.md) 与目录 E001 行。官方 schmutzi README 的 Nuclear 一节写明，在所列前提下可将 contDeam 用于核数据（风险自负），核样本则推荐使用 DICE。
- 现有第 264 行（`pyDamage`：「适合参考很多的情况（宏基因组或竞争性比对）」）：见 [docs/02_authentication_damage.md](docs/02_authentication_damage.md) 与目录 E004 行。按 contig 估计损伤的官方说明面向宏基因组，不应将其写成竞争性比对工具。

现有 hapCon 备注（第 285 行）与目录 hapCon 行（CATALOG 第 40 行）中写有 'Keep the entry as a warning, like schmutzi.'。这一类比已由扩充后的 E001 勘误覆盖，原有行本身不做改动。

### 校验清单

仓库内的校验清单为 `SHA256SUMS.v2`，登记原有短清单之后新增或扩充的全部教学文件。

### 新增或修订的教学文件

- `CHANGELOG.md`：这些教学文件的公开修订摘要
- `SHA256SUMS.v2`：后续新增或追加文件的哈希值（本次更新唯一的额外清单）
- `DOI_CHECKS.tsv`、`DOI_CHECKS.NOTES.md`
- `SOURCES_READ.tsv`
- `REMOVALS.md`、`REMOVALS.zh.md`：已从仓库移除的捕获测试脚本记录
- `docs/01_published_grape_adna.md` 及 `.zh.md`
- `docs/02_authentication_damage.md` 及 `.zh.md`
- `docs/03_contamination.md` 及 `.zh.md`
- `docs/04_capture_shotgun_lowcov.md` 及 `.zh.md`
- `figures/F1_damage_patterns_by_library.svg`、`figures/F2_adna_decision_route.svg`
- `scripts/02_map_adna.v2.sh`、`scripts/03_dedup.v2.sh`：新文件名下的帮助 / `--dry-run` 封装
- `scripts/figures/copy_adna_schematics.py`：只复制上述两张 SVG，不生成图

仓库内的 `scripts/README.md` 说明仍保留的玩具流程与封装，因此它的 `Tested?` 表格只列出 `02_map_adna.sh` 和 `03_dedup.sh`，不含 `02_map_adna.v2.sh` 或 `03_dedup.v2.sh`。这两个 `.v2.sh` 封装只是帮助 / `--dry-run` 文档，不替代现有脚本。它们列在本节和 [CHANGELOG.md](CHANGELOG.md) 中。

这些教学文件的修订记录见 [CHANGELOG.md](CHANGELOG.md)。
