# 数理逻辑与公理集合论

> 面向具备大学工科数学基础（微积分、线性代数、复变函数）并已接触基础点集拓扑与抽象代数的自学者。本书是数学线的第六本书，与[数论第 25 章（希尔伯特第十问题）](../number-theory/docs/25-hilbert-tenth-problem-diophantine-decidability.md)和[数论第 25s 章（模型论与温顺几何）](../number-theory/docs/25s-model-theory-tame-geometry-diophantine.md)共同构成逻辑、可计算性与集合论基础板块。主线目标：**从公理集合论 ZFC 与选择公理光谱出发，沿着“哥德尔可构造宇宙 $L$ / $\mathrm{HOD}$ → Cohen 力迫法 → 超滤、初等嵌入与大基数天梯 → 无限博弈与决定性公理（$\mathrm{AD}$） → 平稳塔、弱扩张模型、$\mathrm{HOD}$ 二分与 $\mathbb{P}_{\max}$”一路走通现代集合论的核心机器，读懂关于连续统假设、选择公理地位、大基数边界与典范内模型的前沿讨论**。
>
> 参考主线教材：Kunen《Set Theory》；Jech《Set Theory》（3rd Millennium Edition）；Kanamori《The Higher Infinite》；Moschovakis《Descriptive Set Theory》；Larson《The Stationary Tower》；Woodin / Steel / Koellner 讲义。

---

## 目录

编号留有空位，便于日后随数理逻辑、证明论与 *Post-Millennium Problems* 系列持续增补。

### 第一部分：公理集合论、内模型与力迫法

1. [公理集合论 ZFC、序数、基数与选择公理光谱](docs/01-zfc-ordinals-cardinals-choice.md)：ZF 公理与累积层次 $V_\alpha$、序数与超限递归、基数算术与共尾性（正则基数 vs 奇异基数）、闭无界集（club）与平稳集（Fodor 压低引理）；选择公理 AC 与弱选择光谱（$\mathrm{AC}_\omega$、依赖选择 $\mathrm{DC}$ 与 Baire 纲定理、布尔素理想定理）；AC 造出的经典病态（Vitali 不可测集、Bernstein 集、Hamel 基与不连续 Cauchy 函数）；连续统假设三种表述（$\mathrm{CH}_1, \mathrm{CH}_2, \mathrm{CH}_3$）在 ZF 下的分裂
2. [哥德尔可构造宇宙 $L$、$\mathrm{HOD}$ 与相对一致性](docs/02-constructible-universe-l-and-hod.md)：相对化、绝对性（$\Delta_0$ 公式）、Lévy 反映原理与 Mostowski 塌缩引理；哥德尔可构造宇宙 $L$ 的逐层定义构造、凝聚引理与 $L \models \mathrm{ZFC}+\mathrm{GCH}$、$L$ 在集合力迫下的不变性；遗传序数可定义宇宙 $\mathrm{HOD}$ 的构造与 $\mathrm{HOD} \models \mathrm{ZFC}$、为何 $\mathrm{HOD}$ 可能算错奇异基数后继 $(\lambda^+)^{\mathrm{HOD}}$
3. [力迫法（Forcing）：脱殊扩张、CH 独立性与二阶算术保守性](docs/03-forcing-independence-conservativity.md)：偏序集、稠密集与脱殊滤子、名称与脱殊扩张 $M[G]$、力迫定理（可定义性与真值引理）；可数链条件（c.c.c.）保基数与 Cohen 力迫证 $\neg\mathrm{CH}$；$\kappa$-闭力迫不添新有界序列、可数闭坍缩力迫 $\mathrm{Coll}(\omega_1, \omega_2)$ 与 **ZFC 对二阶算术的保守性**（$\mathrm{ZFC}\vdash\varphi \implies \mathrm{ZF}+\mathrm{DC}\vdash\varphi$）；弱齐性力迫与核心包含关系 $\mathrm{HOD}^{M[G]} \subseteq M$

### 第二部分：大基数、决定性与现代内模型前沿

4. [超滤、初等嵌入与大基数天梯](docs/04-ultrafilters-elementary-embeddings-large-cardinals.md)：滤子、非主超滤与无限 Ramsey 定理；超幂嵌入 $j\colon V \to M \cong \mathrm{Ult}(V, U)$、Łoś 定理与临界点 $\operatorname{crit}(j)$；可测基数、Scott 定理（$V = L \implies$ 无可测基数）与**$\mu$-完备超滤禁止 $\mu \hookrightarrow \mathcal{P}(\lambda)$ 单射**的优雅论证；沿天梯向上——强基数、Woodin 基数、超紧基数（$\mathcal{P}_\kappa(\lambda)$ 正规细超滤）与可扩张基数；Kunen 不一致性定理（ZFC 排斥 $j\colon V\to V$）与无选择大基数光谱（Reinhardt、原伯克利与伯克利基数）
5. [无限博弈、决定性公理（AD）与描述集合论](docs/05-infinite-games-determinacy-descriptive-set-theory.md)：Gale–Stewart 无限博弈与 Borel 决定性（Martin 定理）、$\mathrm{AD}$ 与实数决定性 $\mathrm{AD}_{\mathbb{R}}$；$\mathrm{AD} \implies \neg\mathrm{AC}$ 与三大正则性（完美集性质、Baire 性质、全集 Lebesgue 可测与 Cauchy 函数自动连续性）；$\mathrm{AD}$ 下 $\omega_1$ 可测（Solovay 定理）而 $\omega$ 上无非主超滤；连续统在阿列夫序列中的失踪与不可比性、满射序数 $\Theta$、Wadge 层级与 Solovay 序列；$L(\mathbb{R})$ 决定性模型与大基数等一致性
6. [现代内模型前沿导览：平稳塔、弱扩张模型、HOD 二分与 $\mathbb{P}_{\max}$](docs/06-inner-model-program-stationary-tower-pmax-hod.md)：可数平稳塔力迫 $\mathbb{P}_{\lt\delta}$ 与脱殊超幂嵌入 $j_G\colon V \to M_G$；弱扩张模型（weak extender model）与跨超紧门槛的大基数转移构想；HOD 二分定理（接近支 $(\lambda^+)^{\mathrm{HOD}} = \lambda^+$ vs 远离支正则基数可测）与 HOD 猜想三版本；Woodin 的 $\mathbb{P}_{\max}$ 力迫、公理 $(*)$ 与 $L(\mathbb{R})$ 的双向分岔（向内 $\mathrm{HOD}^{L(\mathbb{R})}\models \mathrm{GCH}$ vs 向外 $2^{\aleph_0}=\aleph_2$）；终极 $L$ 纲领、脱殊不变典范性与多宇宙观前沿展望

---

## 与其他书的接口

- 与[数论与自守形式](../number-theory/README.md)第 25 章（[希尔伯特第十问题与可计算性](../number-theory/docs/25-hilbert-tenth-problem-diophantine-decidability.md)）和第 25s 章（[模型论、量词消去与 o-极小性](../number-theory/docs/25s-model-theory-tame-geometry-diophantine.md)）互为姊妹篇：本书第 4 章的超滤/超幂与 Łoś 定理和第 25s 章的 Ax–Kochen–Ershov 迁移原理共享同一套模型论引擎，第 2–3 章的绝对性与二阶算术保守性呼应第 25 章的哥德尔算术化。
- 与[拓扑学](../topology/README.md)（第 1 章点集拓扑）和[分析与偏微分方程](../analysis-pde/README.md)（第 1 章测度与 Lebesgue 积分）：本书第 1、5 章深入剖析了 Baire 纲定理（等价于 $\mathrm{DC}$）、Vitali 不可测集、Baire 性质、康托完美集与自动连续性在有选择与无选择宇宙中的命运。
- 与[抽象代数](../abstract-algebra/README.md)（第 2、7 章）：本书第 1、4 章涉及的布尔素理想定理（等价于超滤引理与一阶紧致性）和向量空间 Hamel 基的存在性（等价于完整 $\mathrm{AC}$）直接对应抽象代数的公理基础。
