# 抽象代数

> 面向具备大学工科数学基础（微积分、线性代数、复变函数）的自学者。本书是整个`数学`分类的共同上游，也是[代数几何](../algebraic-geometry/README.md)与[数论与自守形式](../number-theory/README.md)的公共代数底座。主线观点：**抽象代数不是为了把简单事情写抽象，而是为了把"对称性"（群）、"多项式与数域的算术"（环与域）以及"对象之间的映射结构"（模与范畴）提炼成可跨领域复用的机器**。第一至三部分含同调代数与群上同调，支撑朗兰兹互反律、拓扑物态 SPT 与广义对称性分类；第 8 章为魔群月光专题的群论一侧。
>
> 参考主线教材：Dummit & Foote《Abstract Algebra》；Artin《Algebra》；Serre《Linear Representations of Finite Groups》（第 6 章）；Weibel《An Introduction to Homological Algebra》与 Brown《Cohomology of Groups》（第 9 章）。

---

## 目录

编号留有空位，便于日后随 *Post-Millennium Problems* 系列持续增补。

### 第一部分：群、环、域

1. [群、商群与群作用](docs/01-groups-quotients-actions.md)：群公理与对称性视角、$\mathbb{Z}/n\mathbb{Z}$ 与 $(\mathbb{Z}/p\mathbb{Z})^\times$、$S_n$ 与 $\mathrm{GL}_n(F)$、Lagrange 定理、正规子群与第一同构定理、群作用与轨道-稳定化子定理
2. [交换环、理想与素理想](docs/02-rings-ideals-primes.md)：交换含幺环、整环与域、理想与商环、素理想与极大理想、UFD/PID、中国剩余定理——以 $\mathbb{Z}[x,y]/(x^2+y^2-1)$ 首次解释"圆 $x^2+y^2=1$ 的素数"
3. [域扩张与代数数](docs/03-fields-extensions-algebraic-numbers.md)：特征与素域、扩张次数与塔律、代数元与极小多项式、分裂域、可分与正规扩张、代数数域与代数闭包 $\overline{\mathbb{Q}}$
4. [有限域 $\mathbb{F}_{p^n}$ 与 Frobenius 自同构](docs/04-finite-fields.md)：素数幂阶、存在唯一性证明、乘法群循环性、$\mathrm{Frob}_p\colon x \mapsto x^p$ 生成 $\operatorname{Gal}(\mathbb{F}_{p^n}/\mathbb{F}_p) \cong \mathbb{Z}/n\mathbb{Z}$、不动点刻画 $\mathbb{F}_{p^n}$

### 第二部分：伽罗瓦理论与表示

5. [伽罗瓦理论与绝对伽罗瓦群](docs/05-galois-theory.md)：伽罗瓦扩张与基本定理、三个经典算例（$\mathbb{Q}(\sqrt{2},\sqrt{3})$、$\mathbb{Q}(\sqrt[3]{2},\omega)$、分圆域 $\mathbb{Q}(\zeta_n)$）、不可根式解纲要、投射极限与绝对伽罗瓦群 $G_{\mathbb{Q}} = \operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q})$
6. [群表示论基础：特征标与对偶表示](docs/06-group-representations.md)：线性表示与不可约分解、Maschke 定理与 Schur 引理、特征标正交关系、直和/张量积/对称幂/外幂、对偶（反步）表示 $\tilde{\rho}$、$S_3$ 与 $\mathbb{Z}/n\mathbb{Z}$ 完整算例、到拓扑群幺正表示的过渡

### 第三部分：结构、范畴与同调代数

7. [模、张量积与范畴直觉](docs/07-modules-tensors-categories.md)：环上的模、自由模与挠模、张量积与基扩张、正合列与链复形预告、范畴/函子/自然变换与 Yoneda 引理直觉——为"点函子" $R \mapsto X(R)$ 与动机铺路
9. [同调代数、群上同调与谱序列入门](docs/09-homological-algebra-group-cohomology-spectral-sequences.md)：蛇引理与长正合列、投射消解与 $\operatorname{Ext}/\operatorname{Tor}$、群上同调 $H^n(G,M)$ 与 Bar 消解（手算 $\mathbb{Z}_m$、$H^2$ 射影表示与中心扩张、$H^3$ 与 type-III 3-上循环）、万有系数定理、Künneth 公式、Bockstein 同态 $\beta_n$、滤过与谱序列（子商 $E_\infty \cong I/N$）

### 第四部分：有限单群与月光专题

8. [有限单群分类与散在群：从 Golay 码、Leech 格到魔群](docs/08-finite-simple-groups-sporadic-monster.md)：单群与 Jordan–Hölder 定理、Sylow 定理排除小阶单群、有限单群分类定理（$\mathrm{PSL}_2(\mathbb{F}_q)$ 的阶与 26 个散在群）、模 23 二次剩余码构造扩展 Golay 码 $[24,12,8]$ 与 Steiner 系统 $S(5,8,24)$、Mathieu 群 $M_{24}$、Leech 格的 196560 个最小向量与 Conway 群、魔群的阶与最小表示 196883、幸福家族与贱民、McKay–Thompson 级数 $T_{2\mathrm{B}}$ 与 $\Gamma_0(2)$ 的 Hauptmodul

## 与其他书的接口

- 下游是[代数几何](../algebraic-geometry/README.md)：第 2 章（素理想与圆的坐标环）对接概形与 $\operatorname{Spec} R$；第 4 章（有限域与 Frobenius）对接 Hasse–Weil Zeta 函数与 Weil 猜想；第 7 章（函子与 Yoneda 直觉）对接点函子与 Grothendieck 动机。
- 下游是[数论与自守形式](../number-theory/README.md)：第 5 章（绝对伽罗瓦群）与第 6 章（群表示、特征标、对称幂、对偶表示）直接支撑 Dirichlet 特征、Artin $L$-函数以及 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 的尖点自守表示。
- 与[拓扑学](../topology/README.md)：第 7 章的链复形与正合列直觉支撑同调/上同调；第 9 章的群上同调、Bockstein 与谱序列直接对接[拓扑学第 11 章](../topology/docs/11-higher-homotopy-classifying-spaces-eilenberg-maclane.md)的分类空间 $BG=K(G,1)$ 与 $K(G,q)$ 上同调；第 1 章的群作用呼应覆盖空间与基本群。
- 与物理线[凝聚态物理入门导论](../condensed-matter/README.md)：第 9 章的高阶群上同调 $H^n(G,U(1))$、射影表示、Bockstein 同态与滤过子商直接支撑[凝聚态第 15–16 章](../condensed-matter/docs/15-spt-group-cohomology-lattice-anomalies.md)（SPT 群上同调、Else–Nayak 指标与广义对称性分类）及[论文阅读第 5 篇](../paper-reading/docs/05-xue-gauge-time-duality-finite-symmetries.md)。
- 魔群月光专题：第 8 章（有限单群、Golay 码、Leech 格、魔群与 McKay–Thompson 级数）与[数论第 07s3 篇](../number-theory/docs/07s3-modular-functions-hauptmoduln-lattice-theta-series.md)（模函数、Hauptmodul、格 Theta 级数）、[弦论第 01s 篇](../string-twistor/docs/01s-vertex-operator-algebras-monstrous-moonshine.md)（顶点算子代数、月光模 $V^\natural$ 与 Borcherds 证明）共同组成三章专题。
- 与物理线[量子力学书](../quantum-mechanics/README.md)：第 02 篇（SO(3)/SU(2) 与角动量）是第 6 章表示论在连续李群上的物理原型。
