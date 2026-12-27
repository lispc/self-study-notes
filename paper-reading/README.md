# 论文阅读

> 面向已读完仓库对应前置章节的自学者。定位：**不做论文的翻译或替代**，只做"读之前先拿到地图"——把一篇论文的论证链条拆成若干步，指明每一步用到哪个概念、这个概念在仓库哪一本哪一章有推导、哪些地方是论文自己的新东西（仓库里没有，也不必自己补）。
>
> 约定：每篇按"问题 → 关键想法 → 论证链 → 结论 → 前置清单"组织；概念第一次出现给仓库内链接；不复制论文的完整推导，只标出"这一步需要什么"。读法上建议先看本目录的摘要，再对照原文逐节读，卡住时点链接补前置。

---

## 目录

1. [Chandrasekaran：从零锥出发的代数量子引力](docs/01-null-cone-quantum-gravity.md)（arXiv:2611.34924，2026）——零锥上解约束 → 约化相空间只剩边界与角点 → 高斯态给类型 I 代数 → 每个中间态求和绝对收敛 → 有限维 Hilbert 空间与离散面积谱 → Bekenstein–Hawking 熵与 $\log$ 修正 → 半经典 Einstein 方程。
2. [Alpöge：黎曼猜想与 GRH 证明路线拆解](docs/02-alpoge-rh-grh-proof-atlas.md)（2026）——按 [riemann-proof-atlas](https://goldengrape.github.io/riemann-proof-atlas/) 拆解五站主线：零点与 Hadamard/解析入口 → 惰性素数余项与双截点 $m\asymp\sqrt{x}$ → Theta 提升跷跷板与二次扭转零密度 → CM 导数整除、Hermitian 格与定理 A/B/C → 主不等式 (M) 消去共有主项 $h$ 并由 Landau 正性与函数方程导出 RH 与 Dirichlet GRH。
3. [OpenAI：综合算术上同调与强 BSD 猜想证明路线拆解](docs/03-openai-synthetic-arithmetic-cohomology-bsd.md)（2026）——拆解 Family 387 八篇预印本六站主线：Artin 全纯与正插值 → 综合算术上同调 $R\Gamma_{\mathrm{arith}}(\mathfrak{Z}_I, D)$ 与算术 Riemann–Roch → Laurent 展开导出比较 Galois/Selmer 复形 → 环面扩张统一周期/高度/Selmer 基并证 $\mathbb{Q}$ 上强 BSD → 乘积公式消去同源轨道常数与 $O(X^{1/2+\varepsilon})$ 定出正号完成数域强 BSD → Artin 扭转与等变 BSD 秩猜想。

## 与各书的接口

- **广义相对论**：[5s 一阶引力](../general-relativity/docs/05s-first-order-gravity.md)、[7 因果结构](../general-relativity/docs/07-causal-structure.md)、[8 零超曲面几何](../general-relativity/docs/08-null-hypersurface-geometry.md)、[10 带边界的作用量](../general-relativity/docs/10-boundary-terms-action.md)、[12 协变相空间与守恒荷](../general-relativity/docs/12-covariant-phase-space.md)是论文 §3 的全部几何语言。
- **量子场论**：[第 4 阶段 07s 相空间路径积分与算符排序](../qft-sm/docs/stage-04-qft-core/07s-phase-space-path-integral-and-ordering.md)是 §4 与 App C 的算符语言；[第 9 阶段四篇](../qft-sm/README.md)是论文的直接伴读（弯曲时空 QFT、算子代数、JT 引力、零锥正则引力）。
- **理论力学**：[第 9–10 章](../classical-mechanics/docs/09-hamilton-equations-poisson-brackets.md)（辛形式与括号）、[第 12 章](../classical-mechanics/docs/12-constraints-dirac-theory.md)（约束与约化相空间）。
- **量子力学**：[03s2 相空间量子力学](../quantum-mechanics/docs/03s2-phase-space-quantum-mechanics.md)（Weyl 排序、Wigner 函数）、[14s 量子信息](../quantum-mechanics/docs/14s-quantum-information.md)（迹距离与保真度）、[09s2 二次量子化的严格版本](../quantum-mechanics/docs/09s2-second-quantization-rigor.md)（C*-代数与 GNS 的入口）。
- **数学五书（第 2、3 篇前置）**：
  - 第 2 篇：[抽象代数](../abstract-algebra/README.md)（群环域与 Galois 理论）、[拓扑学](../topology/README.md)、[分析与偏微分方程](../analysis-pde/README.md)（02 谱与有效秩、03 Hilbert–Schmidt 核、04 三线定理/Jensen/Mellin）、[代数几何](../algebraic-geometry/README.md)（02 椭圆曲线、02s CM 复乘与形式群）、[数论与自守形式](../number-theory/README.md)（02 函数方程、02s PNT 与 Landau 正性、03s Möbius 与零密度、04s Minkowski 格与行列式账本、05s Galois 上同调/Selmer/Euler 系统、07 模形式与 Hecke 算子、07s 酉群对偶对与 Theta 提升跷跷板）。
  - 第 3 篇：[抽象代数](../abstract-algebra/README.md)（05 Galois 理论、06 群表示、07 模/张量/范畴）、[拓扑学](../topology/README.md)（03 同调与上同调）、[分析与偏微分方程](../analysis-pde/README.md)（04 复分析整函数工具）、[代数几何](../algebraic-geometry/README.md)（02 椭圆曲线与阿贝尔簇、03 概形、04–05 Hasse–Weil Zeta 与 Weil 猜想、06 平展上同调、07–08 动机与 Beilinson、09 复流形与层上同调）、[数论与自守形式](../number-theory/README.md)（04 Dedekind $\zeta$、05 Artin $L$-函数、05s Galois 上同调与 Selmer、06 adèle 与乘积公式、07 模性、10 强 BSD、11 Bloch–Kato、17 局部域与分歧、22 椭圆曲线进阶算术、23 $p$-进 $L$-函数与岩泽主猜想）。
