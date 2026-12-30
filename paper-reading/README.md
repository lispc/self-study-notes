# 论文阅读

> 面向已读完仓库对应前置章节的自学者。定位：**不做论文的翻译或替代**，只做"读之前先拿到地图"——把一篇论文的论证链条拆成若干步，指明每一步用到哪个概念、这个概念在仓库哪一本哪一章有推导、哪些地方是论文自己的新东西（仓库里没有，也不必自己补）。
>
> 约定：每篇按"问题 → 关键想法 → 论证链 → 结论 → 前置清单"组织；概念第一次出现给仓库内链接；不复制论文的完整推导，只标出"这一步需要什么"。读法上建议先看本目录的摘要，再对照原文逐节读，卡住时点链接补前置。

---

## 物理

### 第 1 篇 · [Chandrasekaran：从零锥出发的代数量子引力](docs/01-null-cone-quantum-gravity.md)

- **原文**：arXiv:2611.34924（2026）
- **主线**：零锥上解约束 → 约化相空间只剩边界与角点 → 高斯态给类型 I 代数 → 每个中间态求和绝对收敛 → 有限维 Hilbert 空间与离散面积谱 → Bekenstein–Hawking 熵与 $\log$ 修正 → 半经典 Einstein 方程。
- **核心前置**：
    - 广义相对论：[5s 一阶引力](../general-relativity/docs/05s-first-order-gravity.md)、[7 因果结构](../general-relativity/docs/07-causal-structure.md)、[8 零超曲面几何](../general-relativity/docs/08-null-hypersurface-geometry.md)、[10 带边界的作用量](../general-relativity/docs/10-boundary-terms-action.md)、[12 协变相空间与守恒荷](../general-relativity/docs/12-covariant-phase-space.md)（论文 §3 的全部几何语言）
    - 量子场论：[第 4 阶段 07s 相空间路径积分与算符排序](../qft-sm/docs/stage-04-qft-core/07s-phase-space-path-integral-and-ordering.md)（§4 与 App C 的算符语言）
    - 量子引力与代数量子引力：[3 弯曲时空 QFT](../quantum-gravity/docs/03-qft-curved-spacetime-semiclassical.md)、[4 算子代数](../quantum-gravity/docs/04-operator-algebras-in-qft.md)、[5 JT 引力](../quantum-gravity/docs/05-jt-gravity-gravitational-clock.md)、[6 零锥正则引力](../quantum-gravity/docs/06-null-canonical-gravity-black-hole-entropy.md)（论文的直接伴读）
    - 理论力学：[9 Hamilton 方程与 Poisson 括号](../classical-mechanics/docs/09-hamilton-equations-poisson-brackets.md)（辛形式与括号）、[12 约束与 Dirac 理论](../classical-mechanics/docs/12-constraints-dirac-theory.md)（约化相空间）
    - 量子力学：[03s2 相空间量子力学](../quantum-mechanics/docs/03s2-phase-space-quantum-mechanics.md)（Weyl 排序、Wigner 函数）、[09s2 二次量子化的严格版本](../quantum-mechanics/docs/09s2-second-quantization-rigor.md)（C*-代数与 GNS）、[14s 量子信息](../quantum-mechanics/docs/14s-quantum-information.md)（迹距离与保真度）

### 第 5 篇 · [Hanyu Xue：规范-时间对偶与有限对称性的格点分类](docs/05-xue-gauge-time-duality-finite-symmetries.md)

- **原文**：Hanyu Xue, *Gauge-Time Duality and the Classification of Finite Symmetries*（[arXiv:2607.06279](https://arxiv.org/abs/2607.06279)，2026 年 12 月版，61 页）
- **主线**：对称跃迁代数与抽象输运代数（$H^{d+2}(K(G,q),\mathbb{R}/\mathbb{Z})$）→ 规范-时间对偶（$\mathcal{A}_U'=\mathcal{A}_T$ 且反线性同构）→ 胞腔骨架上的 QCA 守恒流（$H^2(G,Q_1)$ 与高维 $H^{d+1-m}(K(G,q),Q_m)$）→ 相容截断 patch 与余链辅助空间显式构造 FDQC → 任意维数有限阿贝尔 $(q-1)$-form 对称性的 sFDQC 滤过分类主定理 → 1D 交错区间 $W_2$、Bockstein 统计与 3D 分支膜障碍。
- **核心前置**：
    - 凝聚态物理：[12s 拓扑序](../condensed-matter/docs/12s-topological-order.md)、[14 FDQC、QCA 与 GNVW 指标](../condensed-matter/docs/14-fdqc-qca-gnvw-index.md)、[15 SPT 群上同调、Else–Nayak 指标与格点反常](../condensed-matter/docs/15-spt-group-cohomology-lattice-anomalies.md)、[16 广义对称性、拓扑激发统计公理与格点对称性分类](../condensed-matter/docs/16-generalized-symmetries-statistics-classification.md)
    - 抽象代数：[7 模、张量积与范畴](../abstract-algebra/docs/07-modules-tensors-categories.md)、[9 同调代数、群上同调与谱序列入门](../abstract-algebra/docs/09-homological-algebra-group-cohomology-spectral-sequences.md)
    - 拓扑学：[3 同调与上同调入门](../topology/docs/03-homology-and-cohomology.md)、[11 高阶同伦群、分类空间与 Eilenberg–MacLane 空间](../topology/docs/11-higher-homotopy-classifying-spaces-eilenberg-maclane.md)
    - 量子场论：[第四部分 3s QCD 手征破缺与禁闭](../qft-sm/docs/stage-06-standard-model/03s-chiral-symmetry-breaking-confinement-hadrons.md)、[5 反常相消](../qft-sm/docs/stage-06-standard-model/05-anomalies-ckm-neutrinos-bsm.md)

---

## 数学

### 第 2 篇 · [Alpöge：黎曼猜想与 GRH 证明路线拆解](docs/02-alpoge-rh-grh-proof-atlas.md)

- **原文**：Alpöge（2026），对照 [riemann-proof-atlas](https://goldengrape.github.io/riemann-proof-atlas/) 86 节点知识图谱
- **主线**：零点与 Hadamard/解析入口 → 惰性素数余项与双截点 $m\asymp\sqrt{x}$ → Theta 提升跷跷板与二次扭转零密度 → CM 导数整除、Hermitian 格与定理 A/B/C → 主不等式 (M) 消去共有主项 $h$，由 Landau 正性与函数方程导出 RH 与 Dirichlet GRH。
- **核心前置**：
    - 数论与自守形式：[1 $\zeta$ 与欧拉乘积](../number-theory/docs/01-riemann-zeta-euler-product.md)、[2 函数方程](../number-theory/docs/02-analytic-continuation-functional-equation.md)、[2s 素数定理与 Landau 正性](../number-theory/docs/02s-pnt-perron-zero-free-landau.md)、[3 Dirichlet $L$-函数](../number-theory/docs/03-dirichlet-characters-and-l-functions.md)、[3s Möbius 反演与零密度](../number-theory/docs/03s-mobius-reciprocity-zero-density.md)、[4 Dedekind $\zeta$](../number-theory/docs/04-number-fields-and-dedekind-zeta.md)、[4s Minkowski 格与行列式账本](../number-theory/docs/04s-minkowski-hermitian-lattices-determinant-ledger.md)、[5s Galois 上同调与 Selmer](../number-theory/docs/05s-galois-cohomology-selmer-euler-systems.md)、[7 模形式与 Hecke 算子](../number-theory/docs/07-modular-forms-and-modularity.md)、[7s 酉群对偶对与 Theta 提升跷跷板](../number-theory/docs/07s-unitary-dual-pairs-theta-lifts-seesaw.md)、[8 尖点自守表示](../number-theory/docs/08-cuspidal-automorphic-representations.md)
    - 代数几何：[2 椭圆曲线与阿贝尔簇](../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md)、[2s CM 椭圆曲线与形式群](../algebraic-geometry/docs/02s-cm-elliptic-curves-formal-groups.md)、[4 Hasse–Weil Zeta](../algebraic-geometry/docs/04-point-counting-hasse-weil-zeta.md)、[6 平展上同调](../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)
    - 分析与偏微分方程：[2 Hilbert 空间与谱理论](../analysis-pde/docs/02-hilbert-spaces-spectral-theory.md)、[3 Hilbert–Schmidt 核](../analysis-pde/docs/03-integral-kernels-hilbert-schmidt.md)、[4 三线定理、Jensen 公式与 Mellin 变换](../analysis-pde/docs/04-advanced-complex-analysis-tools.md)
    - 抽象代数与拓扑学：[代数 5 Galois 理论](../abstract-algebra/docs/05-galois-theory.md)、[代数 6 群表示](../abstract-algebra/docs/06-group-representations.md)、[拓扑 1 点集拓扑](../topology/docs/01-point-set-topology.md)

### 第 3 篇 · [OpenAI：综合算术上同调与强 BSD 猜想证明路线拆解](docs/03-openai-synthetic-arithmetic-cohomology-bsd.md)

- **原文**：OpenAI Math Family 387 八篇预印本（2026 年 12 月），衔接 Family 386 的 BSD 秩与 $\text{Ш}$ 有限性结果
- **主线**：Artin 全纯与正插值 → 综合算术上同调 $R\Gamma_{\mathrm{arith}}(\mathfrak{Z}_I, D)$ 与算术 Riemann–Roch → Laurent 展开导出比较 Galois/Selmer 复形 → 环面扩张统一周期/高度/Selmer 基并证 $\mathbb{Q}$ 上强 BSD → 乘积公式消去同源轨道常数、$O(X^{1/2+\varepsilon})$ 定出正号，完成数域强 BSD → Artin 扭转与等变 BSD 秩猜想。
- **核心前置**：
    - 数论与自守形式：[4 Dedekind $\zeta$](../number-theory/docs/04-number-fields-and-dedekind-zeta.md)、[5 Artin $L$-函数](../number-theory/docs/05-galois-representations-artin-l-functions.md)、[5s Galois 上同调与 Selmer](../number-theory/docs/05s-galois-cohomology-selmer-euler-systems.md)、[6 阿代尔与乘积公式](../number-theory/docs/06-p-adic-numbers-adeles-tate-thesis.md)、[7 模性](../number-theory/docs/07-modular-forms-and-modularity.md)、[10 BSD 猜想](../number-theory/docs/10-elliptic-curves-bsd-conjecture.md)、[11 Bloch–Kato](../number-theory/docs/11-bloch-kato-tamagawa-number-conjecture.md)、[17 局部域与分歧](../number-theory/docs/17-dedekind-domains-ramification-local-fields.md)、[22 椭圆曲线算术进阶](../number-theory/docs/22-elliptic-curves-arithmetic-advanced.md)、[23 $p$-进 $L$-函数与岩泽主猜想](../number-theory/docs/23-p-adic-l-functions-iwasawa-theory.md)
    - 代数几何：[2 椭圆曲线与阿贝尔簇](../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md)、[3 概形](../algebraic-geometry/docs/03-schemes-and-functor-of-points.md)、[4 Hasse–Weil Zeta](../algebraic-geometry/docs/04-point-counting-hasse-weil-zeta.md)、[5 Weil 猜想](../algebraic-geometry/docs/05-weil-conjectures.md)、[6 平展上同调](../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)、[7 动机](../algebraic-geometry/docs/07-grothendieck-motives.md)、[8 动机上同调与 Beilinson 猜想](../algebraic-geometry/docs/08-motivic-cohomology-beilinson-conjectures.md)、[9 复流形与层上同调](../algebraic-geometry/docs/09-complex-manifolds-sheaves-cohomology.md)
    - 分析与偏微分方程：[4 复分析整函数工具](../analysis-pde/docs/04-advanced-complex-analysis-tools.md)
    - 抽象代数与拓扑学：[代数 5 Galois 理论](../abstract-algebra/docs/05-galois-theory.md)、[代数 6 群表示](../abstract-algebra/docs/06-group-representations.md)、[代数 7 模、张量与范畴](../abstract-algebra/docs/07-modules-tensors-categories.md)、[拓扑 3 同调与上同调](../topology/docs/03-homology-and-cohomology.md)

### 第 4 篇 · [OpenAI：算术张量几何与丢番图大猜想证明路线拆解](docs/04-openai-arithmetic-tensor-geometry.md)

- **原文**：OpenAI Math 2026 年 12 月 11–14 日预印本系列（Family 382 超越与周期、Family 383 核心丢番图猜想、Family 385 Beal 与 powerful 整数；源起 11 月 24 日张量渐近谱欧氏几何）
- **主线**：张量平面放置与凸包半周长代价（单位正三角形 $3n/2 - o(n)$ 容量下界）→ 数域阿代尔比较定理与 Hodge 滤过跨嵌入算术搬运 → 12 月 14 日升级为 $\overline{\mathbb{Q}}$ 上同时阿代尔比较、频率区间窗口测量与去次数误差的 $\mathbb{P}^1$ 绝对谱高度不等式 → 三大应用战线：Schanuel 猜想与 Tarski 实指数可判定性（Family 382）、有效截断 Vojta / 有效 $abc$ / 强 Bombieri–Lang / 有效混合 Shimura Zilber–Pink（Family 383）、Beal 猜想与费马大定理新证明 / 带号有理 Catalan / Erdős–Mollin–Walsh 猜想（Family 385）。
- **核心前置**：
    - 数论与自守形式：[4 代数数域](../number-theory/docs/04-number-fields-and-dedekind-zeta.md)、[4s Minkowski 几何数论](../number-theory/docs/04s-minkowski-hermitian-lattices-determinant-ledger.md)、[6 $p$-进数与乘积公式](../number-theory/docs/06-p-adic-numbers-adeles-tate-thesis.md)、[7 模形式与费马大定理](../number-theory/docs/07-modular-forms-and-modularity.md)、[17 分歧、不同理想与局部域](../number-theory/docs/17-dedekind-domains-ramification-local-fields.md)、[20 丢番图逼近与超越数论](../number-theory/docs/20-diophantine-approximation-transcendence.md)、[22 椭圆曲线高度](../number-theory/docs/22-elliptic-curves-arithmetic-advanced.md)、[24 $abc$ 猜想、Vojta 字典与丢番图几何](../number-theory/docs/24-diophantine-geometry-brauer-manin-chabauty.md)、[25s 模型论、o-极小性与 Pila–Wilkie](../number-theory/docs/25s-model-theory-tame-geometry-diophantine.md)
    - 代数几何：[1 仿射与射影簇](../algebraic-geometry/docs/01-affine-and-projective-varieties.md)、[2 曲线与阿贝尔簇](../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md)、[6 平展上同调](../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)、[7 Grothendieck 动机](../algebraic-geometry/docs/07-grothendieck-motives.md)、[9 复流形与层上同调](../algebraic-geometry/docs/09-complex-manifolds-sheaves-cohomology.md)、[10 Kähler 几何与 Hodge 理论](../algebraic-geometry/docs/10-kahler-geometry-hodge-theory.md)
    - 抽象代数与分析：[代数 2 交换环与理想](../abstract-algebra/docs/02-rings-ideals-primes.md)、[代数 3 域扩张与代数数](../abstract-algebra/docs/03-fields-extensions-algebraic-numbers.md)、[代数 5 Galois 理论](../abstract-algebra/docs/05-galois-theory.md)、[代数 7 模、张量积与范畴](../abstract-algebra/docs/07-modules-tensors-categories.md)、[分析 1 测度与 $L^p$](../analysis-pde/docs/01-measure-lebesgue-lp.md)、[分析 4 Mellin 变换与复分析工具](../analysis-pde/docs/04-advanced-complex-analysis-tools.md)
