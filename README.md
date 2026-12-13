# 低复杂度结构域与核孔选择性屏障：Görlich FG 水凝胶与 McKnight 可逆 cross-β 组装（诺贝尔生理学或医学奖轨道追踪）

- **日期 Date**：2026-12-13 13:15（Asia/Shanghai）
- **学科 Field**：Physiology or Medicine / 生理学或医学（低复杂度结构域 LCD；核孔复合体 FG-核孔蛋白选择性屏障/选择性相模型；karyopherin/importin 核转运；可逆 cross-β LCD 自组装、RNA 颗粒、神经疾病突变；2025 阿尔伯特·拉斯克基础医学研究奖；迄今未获诺贝尔生理学或医学奖）
- **状态 Status**：Open — formal statement, NOT proved（开放命题占位，未完成证明）
- **许可 License**：Apache-2.0

> 诚实边界：本仓库「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**。云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。本课题为生理医学奖轨道的细胞分子机制档案，`candidateStatement` 为占位 `True`，生物学问题（低复杂度结构域如何在核孔内形成可逆选择性屏障、在胞内形成不稳定组装并在阈值处转向病理聚集）未在此形式化为单一封闭定理，Lean 脚手架仅为仓库一致性保留，云端不编译、不验证。特别说明：低复杂度结构域/核孔屏障方向迄今未获得诺贝尔生理学或医学奖，本仓为生理医学奖轨道记录，而非对未来获奖的预测。

## 一、研究背景

真核蛋白组中约 15–20% 的多肽含「低复杂度结构域」（low-complexity domain, LCD）：由很有限的几种氨基酸重复排列而成，长期被 conventional wisdom 视为无序（intrinsically disordered）、无明确功能的区域。过去十余年两条互补的实验室脉络（2025 年共享阿尔伯特·拉斯克基础医学研究奖）证明，这些「乱序」序列恰恰通过弱而可重复的分子相互作用，承担了两类关键的细胞组织功能：一是在核孔复合体（nuclear pore complex, NPC）内形成可被转运受体选择性穿过的通透屏障；二是在胞内形成不稳定、可逆的交联-β（cross-β）组装，支撑 RNA 颗粒与转录等动态过程，而其失稳阈值被神经退行性疾病突变所利用。

核孔复合体是细胞核与细胞质之间唯一的物质交换通道，由约 30 种核孔蛋白（nucleoporins, Nups）构成；其中一类 FG-Nup 富含苯丙氨酸-甘氨酸重复（FG repeats），衬在中央通道内壁。惰性大分子本应被屏障挡住，而核转运受体（karyopherin/importin/exportin）及其结合的货物复合物却能高速通过。Görlich 提出「选择性相模型」（selective phase model）：FG 重复彼此凝聚交联成筛状水凝胶，对惰性大分子是不良溶剂，对能结合 FG 基序的转运受体却是良溶剂，受体进入时短暂破坏 FG–FG 接触而穿行。

McKnight 则从另一条 RNA 结合蛋白脉络切入：FUS 等 RNA 结合蛋白的 N 端 LCD 含 [G/S]-Y-[G/S]（YG）三肽重复，可在体外形成半固态水凝胶，电镜与 X 射线衍射见淀粉样样 cross-β 纤维，但与致病淀粉样纤维不同，它无需去污剂即可可逆解聚；这类不稳定 cross-β 结构在生理上支撑 RNA 颗粒、RNA 聚合酶 II CTD 与转录激活域的异源相互作用，而单个主链氢键的增减即可在热力学平衡边缘决定组装是稳定可逆还是异常聚集。

## 二、待解命题（生物学开放问题，非可证明定理）

本课题追踪的核心生物学问题：低复杂度结构域的重复组成、阈值长度、芳香残基（FG 的苯丙氨酸 / YG 的酪氨酸）与脯氨酸间隔、翻译后修饰（磷酸化、乙酰化）如何定量决定 cross-β 组装的凝聚强度与可逆性；核孔内 FG 水凝胶的「网格孔径—疏水排斥」如何同时满足惰性大分子排除与转运受体高速穿行；以及生理可逆组装在哪一热力学阈值被致病突变（Charcot-Marie-Tooth、额颞叶痴呆、阿尔茨海默）越过而转为异常稳定聚集。这是分子细胞生物学与生物物理问题，本仓不将其形式化为单一封闭数学定理，仅作轨道档案。

## 三、里程碑事件与证据（据公开与学术来源）

- **1996 Görlich, Henklein, Laskey, Hartmann（EMBO J. 15, 1810–1817）**：在 importin-α 中鉴定出一段 41 个氨基酸的基序，负责结合 importin-β 并介导核转运进入，为后续受体–FG 相互作用研究奠定分子基础。
- **2001 Ribbeck 与 Görlich（EMBO J. 20, 1320–1330）动力学分析**：精确测量核孔通过率，发现核转运受体的通过速率接近中央通道的自由扩散，而同等大小形状的「普通」蛋白（如 GFP）通过很慢，只能由存在通透屏障来解释，由此提出屏障由 FG 低复杂度域多价相互作用形成的「选择性相」构成。
- **2002 Ribbeck 与 Görlich（EMBO J. 21, 2664–2671，「hydrophobic exclusion」）**：证明一根疏水苯环柱可惊人地模拟核孔选择性，核转运受体是最疏水的可溶性蛋白之一；干扰疏水相互作用会使屏障可逆塌陷，支持屏障由富苯丙氨酸重复经弱疏水相互作用相互拉紧而成的筛状结构。
- **2006 Frey, Richter 与 Görlich（Science 314, 815–817）**：酵母核孔蛋白 Nsp1p 的 FG 域可形成三维网状、水凝胶样结构；突变研究表明 FG 基序既结合转运受体、也介导成胶所需的凝聚相互作用。
- **2007 Frey 与 Görlich（Cell 130, 512–523，「饱和 FG 重复水凝胶复现核孔通透特性」）**：体外饱和 FG 水凝胶完全排除 80 kDa 惰性被动扩散标记，却让 185 kDa importin-β–货物复合物以快约 20,000 倍的速度进入，复现了完整核孔的选择性；后续以非洲爪蟾卵提取物重构 NPC、证明 Nup98 的凝聚性 FG 域为屏障所必需，非凝聚 FG 域不能建立屏障，直接支持选择性相模型。
- **2021 Görlich 人工核孔屏障**：由 52 个 12 聚体 GLFG 肽重复构建人工屏障；过程中发现完全省略脯氨酸间隔会形成不可逆的淀粉样样纤维，与 McKnight 平行发现相呼应。
- **2012 Kato, Han, …, McKnight（Cell，b-isox 化学下拉）**：生物素化 5-aryl-isoxazole-3-carboxyamide（b-isox）在细胞裂解液中沉淀出 100 余种含 LCD、多与 RNA 颗粒相关的蛋白；FUS N 端 214 残基 LCD 含 [G/S]-Y-[G/S] 三肽重复，融合荧光蛋白后体外形成半固态水凝胶，可同源/异源（且具 LCD 特异性）捕获其他 LCD 融合蛋白；TEM 与 X 射线衍射显示淀粉样样 cross-β 纤维，但与致病淀粉样不同、可无去污剂可逆解聚。
- **2013 McKnight 组（RNA Pol II CTD）**：未磷酸化的 RNA 聚合酶 II 可被 b-isox 捕获，其 CTD 与「无序」转录激活域 LCD 发生异源相互作用，CTD 磷酸化可在体外破坏该作用；模型转录激活域的成胶能力与其结合 CTD、激活转录的能力紧密相关。
- **2015 SILAC 化学足迹、2017 Murray, …, Tycko, McKnight 固态 NMR**：证明 FUS LCD 的 cross-β 核心在体内外一致；固态 NMR 显示其因缺乏经典淀粉样的核心疏水相互作用而可逆。
- **2022 Qin, Kato, …, McKnight（Science 377(6601), eabn5582）**：Charcot-Marie-Tooth 病、额颞叶痴呆、阿尔茨海默病的错义突变通过增强 LCD 不稳定自关联而致病；脯氨酸残基充当主链氢键的「绝缘」断点以平衡自组装，去掉单个主链氢键可削弱、疾病突变增补单个主链氢键则异常强化自关联，结构处于折叠/未折叠的热力学平衡边缘。
- **2020–2021 Sysoev 等（PNAS）中间纤维头域**：把 LCD 可逆组装框架扩展到神经丝（NFL）、结蛋白（desmin）等含头部 LCD 的中间纤维。
- **2025 阿尔伯特·拉斯克基础医学研究奖**：Görlich 与 McKnight 共享，授奖词为「发现并揭示蛋白质序列中低复杂度结构域的结构与功能，提出细胞内运输与细胞组织的新原理」。

## 四、人物与机构

- **Dirk Görlich（德国哥廷根，马克斯·普朗克多学科科学研究所，前马克斯·普朗克生物物理化学研究所）**：核孔 FG 选择性相/水凝胶屏障理论与重构实验的主导者，1990 年代建立 importin-α/β 核转运受体体系。
- **Steven L. McKnight（美国得克萨斯大学西南医学中心 UT Southwestern，生物化学教授、前系主任）**：LCD 可逆 cross-β 自组装、RNA 颗粒与疾病突变增强自关联研究的主导者；其早期独立贡献包括亮氨酸拉链（leucine zipper，转录因子二聚化结构基序）以及 HIF-2α 与 belzutifan 药物发现（2021 年 FDA 批准用于肾细胞癌，属另一独立成果，不并入本课题主线）。
- **Katharina Ribbeck**：2001/2002 核孔通过率与疏水排除研究的共同一作。
- **Samir Frey**：2006/2007 FG 水凝胶成胶与复现核孔选择性实验的主要一作。
- **Masato Kato、Tian Qin、D. T. Murray、Glen Liszczak、Robert Tycko（固态 NMR）**：McKnight 实验室 LCD cross-β 结构与疾病突变研究的核心合作者。

## 五、认可（非诺贝尔奖）

- 2025 年阿尔伯特·拉斯克基础医学研究奖（Albert Lasker Basic Medical Research Award，Görlich 与 McKnight 共享），被视为「美国诺贝尔奖」，是本方向最明确的公开权威背书。
- LCD 生物学与核孔运输是当代细胞生物学高度引用的基础领域，FG 水凝胶选择性相模型与可逆 cross-β 组装为理解无膜区室、基因调控与神经退行提供了统一框架。
- 截至建仓，低复杂度结构域/核孔屏障方向**从未获得诺贝尔生理学或医学奖**。本仓为生理医学奖轨道记录，不主张其将获奖。

## 六、预期贡献

- 为生理医学奖轨道提供一份可追溯的 LCD/核孔屏障档案：1996 importin-α 基序、2001 通过率动力学、2002 疏水排除、2006 FG 三维网状、2007 FG 水凝胶复现选择性、2012 b-isox/FUS LCD 水凝胶、2013 Pol II CTD 异源作用、2017 固态 NMR 可逆 cross-β、2022 疾病突变增强自关联、2025 Lasker，年份、人物与文献可回溯；
- 展示「无序序列 → 弱多价相互作用 → 可逆选择性屏障/不稳定组装 → 阈值失稳致神经退行」的概念链条，与已覆盖的 cGAS-STING、炎症小体/焦亡、铁死亡、坏死性凋亡、Th17、JAK-STAT、小胶质突触修剪、mitophagy 等课题在对象与机制上互补而不重复；
- 为核转运分选与 LCD 相态调控的定量设计提供事实基线。

## 七、局限与风险

- 「有望获奖」为公开热度与影响力选题判断，不构成获奖预测；LCD/核孔屏障迄今未获诺贝尔生理学或医学奖，本仓仅作生理医学奖轨道记录，须避免任何「预测其将获奖」的表述；
- 本课题属分子细胞生物学与生物物理研究，`candidateStatement` 为占位 `True`、`sorry` 未完成证明，云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build`；
- 核孔屏障存在选择性相、虚拟门（virtual gate）、可逆塌陷、降维等多种竞争模型，学界尚未就单一图景完全定论；FG 水凝胶的化学成胶基础（疏水 vs cross-β）仍有讨论；
- 与已建的「生物分子凝聚体与细胞内液-液相分离」（化学轨道通用 LLPS/无膜细胞器综述）划界：本仓以 2025 Lasker 两位授奖者的核孔 FG 选择性屏障与可逆 cross-β 组装为核心，聚焦运输受体分选与疾病突变阈值，而非泛化的相分离总论；
- 避让：2017 冷冻电镜（结构解析工具奖）、2002 细胞凋亡、2016 自噬、2018 免疫检查点、2020 CRISPR、2023 mRNA 核苷修饰，均已获奖或已覆盖，不重复。

## 八、References（关键资料，可追溯）

1. Lasker Foundation,「LASKER FOUNDATION ANNOUNCES 2025 LASKER AWARD WINNERS」（2025 Albert Lasker Basic Medical Research Award：Görlich 与 McKnight for low-complexity domains）：https://laskerfoundation.org/wp-content/uploads/2025/09/2025-lasker-award-press-release-f.pdf
2. W. G. Kaelin Jr.,「Making sense of low-complexity domains: The 2025 Lasker Basic Science Award」, *PNAS* 122, e2519778122 (2025)（Görlich 2001/2002/2006/2007/2021 与 McKnight 2012/2013/2017/2022 脉络评述）：https://www.pnas.org/doi/full/10.1073/pnas.2519778122
3. Frey S., Görlich D.,「A saturated FG-repeat hydrogel can reproduce the permeability properties of nuclear pore complexes」, *Cell* 130, 512–523 (2007)；Frey S., Richter R. P., Görlich D.,「FG-rich Repeats of nuclear pore proteins form a three-dimensional meshwork with hydrogel-like properties」, *Science* 314, 815–817 (2006)。
4. Ribbeck K., Görlich D.,「The permeability barrier of nuclear pore complexes appears to operate via hydrophobic exclusion」, *EMBO J.* 21, 2664–2671 (2002)；Ribbeck K., Görlich D.,「Kinetic analysis of translocation through nuclear pore complexes」, *EMBO J.* 20, 1320–1330 (2001)。
5. Qin T., Kato M., …, McKnight S. L.,「Mutations linked to neurological disease enhance self-association of low-complexity protein sequences」, *Science* 377(6601), eabn5582 (2022)：https://www.science.org/doi/abs/10.1126/science.abn5582
6. McKnight S. L.,「How do protein domains of low sequence complexity work?」（FG/FUS 水凝胶与 cross-β 可逆性综述）：https://pmc.ncbi.nlm.nih.gov/articles/PMC8675291/
7. Max Planck Institute，核孔运输与 FG 水凝胶屏障研究综述页（Frey & Görlich 2006/2007 文献清单）：https://www.mpg.de/456105/forschungsSchwerpunkt1
8. 诺贝尔基金会生理学或医学奖历届得主名录（核对本方向未获奖）：https://www.nobelprize.org/prizes/medicine/

## 九、仓库结构

```
doubao-nobel-lcd-nuclear-pore-barrier-skill/
├── README.md          # 中文摘要（本文件）
├── README.en.md       # 与中文章节逐条对齐的英文版
├── Topic.lean        # Lean 4 开放命题占位 stub（namespace NobelDaily，sorry 未证）
├── lakefile.toml     # Lake 构建配置，lean_lib 名 NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md      # 0.1.0 初始条目（中英双语）
```

## 许可 / License

Apache-2.0。本仓库为公开的诺奖轨道追踪与学习档案，不代表任何机构立场，亦不构成获奖预测或原创科研成果声明。
