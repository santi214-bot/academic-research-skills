# Introduction (MDPI-style, revised with FVB/NJcl novelty)

## English Version

Infertility is a major challenge in reproductive biology and medicine, and its causes span multiple biological layers, including gametogenesis, fertilization, early embryonic development, and maternal support during gestation. Although a broad range of infertility-associated phenotypes has been described in mouse genetics, many studies remain limited to phenotype-level association and do not fully resolve how parental genotypes jointly determine reproductive outcomes. This gap is especially important when a gene has pleiotropic functions and may affect both paternal and maternal contributions to successful pregnancy.

ATP-binding cassette transporter A1 (ABCA1; historically ABC1) is a key regulator of cellular lipid efflux and membrane lipid homeostasis. Prior work has linked ABCA1 dysfunction to altered cholesterol handling, membrane biology, inflammatory phenotypes, and severe systemic abnormalities in mice. In reproduction-related contexts, these functions are biologically relevant because membrane organization, lipid signaling, and intercellular communication are required at multiple checkpoints, from gamete maturation and fertilization to implantation and fetal development. Therefore, ABCA1 deficiency is mechanistically plausible as a contributor to infertility-related phenotypes, rather than merely a coincidental finding.

Previous mouse studies in backgrounds such as DBA/1J and C57BL/6J have already shown that Abca1 deficiency is associated with impaired reproductive outcomes. However, those studies generally assessed only partial mating combinations, leaving a design-level limitation in the literature: parental genotype effects could not be systematically decomposed within a single framework. Thus, while Abca1-associated infertility is already supported, the specific contribution of sire genotype, dam genotype, and their combined effects on birth outcomes remains insufficiently quantified.

The novelty of the present thesis in the FVB/NJcl background lies exactly at this unresolved point. The contribution is not merely another confirmation that Abca1 deficiency causes infertility-like phenotypes. Instead, the key innovation is the implementation of a complete mating-pattern dataset in FVB/NJcl, covering full parental genotype combinations and enabling direct comparison across all crossing types. This complete design allows explicit testing of whether birth outcomes are differentially determined by paternal genotype, maternal genotype, or their joint interaction.

Methodologically, the complete-cross structure further enables regression-based analyses of birth outcomes. This is critical because it moves inference beyond descriptive pairwise mating comparisons and permits quantitative estimation of parent-specific effects, combined effects, and uncertainty. In this sense, the FVB/NJcl dataset transforms a known biological association into a testable statistical model of parental-genotype influence on reproductive outcomes. This shift—from confirming phenotype presence to identifying effect structure—is the central scientific contribution of this study.

Accordingly, this work frames Abca1-related infertility as a parental-genotype effect-allocation problem under a complete mating matrix. Using FVB/NJcl mice, we evaluate birth-related outcomes across full parental genotype combinations and apply regression-based models to assess the relative and joint effects of sire and dam genotypes. Through this strategy, the study aims to provide a more rigorous mechanistic interpretation of Abca1-associated reproductive failure and a stronger inferential basis for subsequent molecular follow-up investigations.

---

## 中文對照版

不孕不育是生殖生物學與生殖醫學的重要問題，其成因涉及多個生物層級，包括配子發生、受精、早期胚胎發育與妊娠期母體支持機制。雖然小鼠遺傳研究已描述許多與不孕相關的表型，但不少研究仍停留在「表型是否存在」的關聯層次，尚未完整回答父母雙方基因型如何共同決定生殖結果。當某一基因具有多效性、可能同時影響父方與母方對妊娠成功的貢獻時，這個缺口尤其關鍵。

ATP-binding cassette transporter A1（ABCA1；早期文獻亦稱 ABC1）是調控細胞脂質外排與膜脂質恆定的重要分子。既有研究已指出 ABCA1 功能異常與膽固醇處理失衡、膜生物學改變、發炎表型以及小鼠全身性異常有關。在生殖相關脈絡中，這些功能具高度生物學合理性，因為從配子成熟、受精到著床與胎兒發育等多個檢查點，都高度依賴膜結構、脂質訊號與細胞間溝通。因此，ABCA1 缺失作為不孕相關表型的機制候選，具有明確理論基礎，而非僅是偶然共現。

既有在 DBA/1J、C57BL/6J 等品系上的研究，已顯示 Abca1 缺失與生殖結果受損有關。然而，這些研究多僅涵蓋「部分交配組合」，因此在研究設計層面留下明顯限制：父方與母方基因型效應無法在同一框架下被系統拆解與比較。也就是說，Abca1 缺失導致不孕這件事本身已被支持，但出生結果變異究竟來自父方基因型、母方基因型，或其聯合作用，仍缺乏充分定量證據。

本研究在 FVB/NJcl 品系中的新意，正是在這個未解問題上。新意不在於再次觀察到 Abca1 缺失造成不孕樣表型，而在於建立完整交配模式資料，涵蓋父母基因型的全組合並可進行系統比較。透過完整交配矩陣，本研究可直接檢驗出生結果是否受父方或母方基因型差異性影響，並評估兩者交互作用是否比單方效應更能解釋生殖失敗。

在方法層面，完整交配設計進一步使回歸模型分析成為可能。這一點的關鍵意義在於：研究可從傳統兩兩描述性比較，推進到可量化估計父方效應、母方效應、聯合效應及其不確定性的推論框架。換言之，FVB/NJcl 資料的核心價值是把「既有已知關聯」轉化為可檢驗的「父母基因型—出生結果」統計模型。這種從「確認表型存在」走向「釐清效應結構」的轉換，即為本研究的主要學術貢獻。

因此，本研究將 Abca1 相關不孕問題定位為完整交配矩陣下的父母基因型效應分配問題。透過 FVB/NJcl 小鼠之完整父母基因型組合與回歸分析，本研究評估出生相關結果中父方與母方基因型的相對與聯合效應。藉由此一設計，本研究期望更精確地闡明 Abca1 相關生殖失敗的機制詮釋，並為後續分子層級追蹤研究提供更堅實的推論基礎。
