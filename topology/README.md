# 拓扑学

> 面向具备大学工科数学基础（微积分、线性代数、复变函数）的自学者。第一期轻装上阵，只写 4 章最核心的拓扑直觉与代数拓扑工具，直接支撑[代数几何](../algebraic-geometry/README.md)与[数论与自守形式](../number-theory/README.md)中读懂 John Baez *Post-Millennium Problem 1* 所需的几何画面。后续遇到 *Post-Millennium Problem 3*（Hodge 猜想/复流形）与 *Problem 4*（Poincaré 猜想升级版）时，再沿着留空编号继续增补。
>
> 参考主线教材：Munkres《Topology》；Hatcher《Algebraic Topology》（第 0–3 章）；Fulton《Algebraic Topology: A First Course》。

---

## 目录

编号留有空位，便于日后随 *Post-Millennium Problems* 系列持续增补。

1. [点集拓扑基础与局部紧致空间](docs/01-point-set-topology.md)：从度量空间到一般拓扑空间、Hausdorff 分离性（对比 Zariski 拓扑）、连通性与紧致性、局部紧致拓扑群与 Haar 测度直觉——为 $\mathbb{R}$、$\mathbb{Q}_p$、阿代尔环 $\mathbb{A}_{\mathbb{Q}}$ 上的分析铺路
2. [曲面、亏格与基本群](docs/02-surfaces-genus-fundamental-group.md)：同伦、基本群 $\pi_1(X,x_0)$ 与覆盖空间、闭可定向曲面分类与亏格 $g$、Euler 示性数 $\chi = 2 - 2g$、复环面 $\mathbb{C}/\Lambda$ 与黎曼面——看懂"高亏格曲线"与"阿贝尔簇"
3. [同调与上同调入门](docs/03-homology-and-cohomology.md)：单纯复形、链复形与 $\partial^2=0$、同调群 $H_k$ 与 Betti 数（手算 $S^1, S^2, T^2, \Sigma_g$）、上同调群 $H^k$ 与反变函子性、杯积与 Poincaré 对偶——为什么 $H^k(X)$ 是"形状 $X$ 的第 $k$ 维部分"
4. [Lefschetz 不动点定理](docs/04-lefschetz-fixed-point-theorem.md)：Lefschetz 数 $L(f)$、Hopf 迹公式的线性代数证明、不动点计数与特例 $L(\mathrm{id})=\chi(X)$、球面与环面算例——把 $f$ 换成 Frobenius 映射 $\mathrm{Frob}_p^n$ 即得 Weil 猜想的拓扑原型

## 与其他书的接口

- 上游预备：[抽象代数](../abstract-algebra/README.md)第 1 章（群、商群）与第 7 章（模与链复形直觉）。
- 下游是[代数几何](../algebraic-geometry/README.md)：第 1 章的 Hausdorff 对比服务于 Zariski 拓扑；第 2 章的亏格与复环面服务于代数曲线、椭圆曲线与阿贝尔簇；第 3–4 章的上同调与 Lefschetz 迹公式直接是 Weil 猜想与 $\ell$-进平展上同调的拓扑原型。
- 下游是[数论与自守形式](../number-theory/README.md)：第 1 章的局部紧致拓扑群与 Haar 测度服务于 $p$-进数、阿代尔环与 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 上的表示。
- 与物理线交叉：[广义相对论](../general-relativity/docs/04-differential-forms-and-integration.md)（微分形式与 $\mathrm{d}^2=0$）是第 3 章 de Rham 上同调的微分几何面孔；[量子力学](../quantum-mechanics/docs/02-so3-su2-and-angular-momentum.md)（$\pi_1(\mathrm{SO}(3))=\mathbb{Z}_2$ 与双重覆盖）是第 2 章基本群与覆盖空间的物理化身。
