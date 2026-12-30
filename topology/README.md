# 拓扑学

> 面向具备大学工科数学基础（微积分、线性代数、复变函数）的自学者。全书共 **13 篇**，分三部分展开：第一部分打下点集拓扑、曲面基本群、同调/上同调与 Lefschetz 迹公式的公共底座；第二部分建立纤维丛、主丛联络与 Chern–Weil 示性类，并延伸至高阶同伦群、分类空间 $BG$ 与 Eilenberg–MacLane 空间 $K(G,q)$（支撑[代数几何第四部分](../algebraic-geometry/README.md)、[弦论、共形场论与扭量几何](../string-twistor/README.md)与[凝聚态广义对称性](../condensed-matter/README.md)）；第三部分沿着**低维流形拓扑与几何**一路攀升——从复变多值性与黎曼面单值化，穿过 Thurston 三维几何化与 Ricci 流（庞加莱猜想），直抵四维流形的怪异 $\mathbb{R}^4$、Donaldson/Seiberg–Witten 理论，以及 *Post-Millennium Problem 6* 的四维地理学（Rokhlin、$11/8$ 猜想、Furuta $10/8$）与植物学（Kirby 演算、Fintushel–Stern 纽结手术、Cork 与 Gluck 扭转）。
>
> 参考主线教材：Munkres《Topology》；Hatcher《Algebraic Topology》；Nakahara《Geometry, Topology and Physics》；Milnor & Stasheff《Characteristic Classes》；Miranda《Algebraic Curves and Riemann Surfaces》；Farb & Margalit；Scott《The Geometries of 3-Manifolds》；Morgan & Tian；Scorpan《The Wild World of 4-Manifolds》；Gompf & Stipsicz《4-Manifolds and Kirby Calculus》。

---

## 目录

编号留有空位，便于日后随 *Post-Millennium Problems* 系列持续增补。

### 第一部分：点集拓扑与代数拓扑基础

1. [点集拓扑基础与局部紧致空间](docs/01-point-set-topology.md)：从度量空间到一般拓扑空间、Hausdorff 分离性（对比 Zariski 拓扑）、连通性与紧致性、局部紧致拓扑群与 Haar 测度直觉——为 $\mathbb{R}$、$\mathbb{Q}_p$、阿代尔环 $\mathbb{A}_{\mathbb{Q}}$ 上的分析铺路
2. [曲面、亏格与基本群](docs/02-surfaces-genus-fundamental-group.md)：同伦、基本群 $\pi_1(X,x_0)$ 与覆盖空间、闭可定向曲面分类与亏格 $g$、Euler 示性数 $\chi = 2 - 2g$、复环面 $\mathbb{C}/\Lambda$ 与黎曼面——看懂"高亏格曲线"与"阿贝尔簇"
3. [同调与上同调入门](docs/03-homology-and-cohomology.md)：单纯复形、链复形与 $\partial^2=0$、同调群 $H_k$ 与 Betti 数（手算 $S^1, S^2, T^2, \Sigma_g$）、上同调群 $H^k$ 与反变函子性、杯积与 Poincaré 对偶——为什么 $H^k(X)$ 是"形状 $X$ 的第 $k$ 维部分"
4. [Lefschetz 不动点定理](docs/04-lefschetz-fixed-point-theorem.md)：Lefschetz 数 $L(f)$、Hopf 迹公式的线性代数证明、不动点计数与特例 $L(\mathrm{id})=\chi(X)$、球面与环面算例——把 $f$ 换成 Frobenius 映射 $\mathrm{Frob}_p^n$ 即得 Weil 猜想的拓扑原型

### 第二部分：纤维丛、示性类与同伦论

5. [纤维丛、主丛、联络与规范场几何](docs/05-fiber-bundles-connections-gauge.md)：局部平凡化与过渡函数上循环、Hopf 纤维化、射影线丛 $\mathcal{O}(n)\to\mathbb{CP}^m$（含 $T\mathbb{CP}^1\cong\mathcal{O}(2)$）、主 $G$-丛与 Ehresmann 联络、曲率与 Bianchi 恒等式、Dirac 磁单极子与 BPST 瞬子
6. [示性类：Chern 类、Euler 类与 Chern–Weil 理论](docs/06-characteristic-classes-chern-weil.md)：示性类公理、Chern–Weil 定理完整证明与 Chern–Simons 形式、全 Chern 类/Chern 特征/分裂原理、算出 $c(T\mathbb{CP}^n)=(1+H)^{n+1}$ 与超曲面 $c_1=0$ 预告、Euler 类、Gauss–Bonnet–Chern 与 Atiyah–Singer 指标定理
11. [高阶同伦群、分类空间与 Eilenberg–MacLane 空间 $K(G, q)$](docs/11-higher-homotopy-classifying-spaces-eilenberg-maclane.md)：CW 复形与 $m$-骨架、高阶同伦群 $\pi_n$ 与 Eckmann–Hilton/Hopf 纤维化、分类空间 $BG = K(G,1)$、Eilenberg–MacLane 空间与 Brown 可表性 $[X, K(G,q)] \cong H^q(X, G)$、高阶杯积 $\cup_1$ 与 Pontryagin 平方、Eilenberg–MacLane 定理 $H^4(K(G,2), U(1)) \cong \operatorname{Quad}(G, U(1))$ 与广义上同调谱预告

### 第三部分：低维流形拓扑与几何（2D → 3D → 4D）

7. [覆叠空间、单值性、黎曼面与 Riemann–Hurwitz 公式](docs/07-covering-spaces-monodromy-riemann-surfaces.md)：复变函数多值性的拓扑根源、单值性表示 $\pi_1(B)\to\operatorname{Sym}(\mathcal{F})$、覆叠空间分类与伽罗瓦对偶（$\operatorname{Deck}(\widetilde{X}/X)\cong\pi_1/H$）、层的芽与平展空间、割线缝合黎曼面与 Riemann–Hurwitz 公式完整证明（导出次数-亏格公式）
8. [单值化定理、双曲曲面密铺与 Teichmüller 空间](docs/08-uniformization-hyperbolic-surfaces-teichmuller.md)：Koebe–Poincaré 单值化定理（$\mathbb{CP}^1, \mathbb{C}, \mathbb{H}/\mathbb{D}$）、Gauss–Bonnet 锁死曲率符号与面积 $4\pi(g-1)$、双曲正 $4g$-边形密铺与 Fuchs 群、裤子分解与 Fenchel–Nielsen 坐标（$\dim_{\mathbb{R}}\mathcal{T}_g = 6g - 6$）
9. [三维流形、Thurston 几何化、Mostow 刚性与 Ricci 流](docs/09-three-manifolds-geometrization-ricci-flow.md)：素分解（$S^2$）与 JSJ 分解（不可压缩 $T^2$）、Thurston 八种标准几何、2D vs 3D 四大鸿沟与 Mostow 刚性定理（体积成为拓扑不变量）、Hamilton–Perelman 带手术 Ricci 流（圆球坍缩精确解与 $\mathcal{W}$-熵）证毕庞加莱猜想
10. [四维流形奇异世界：怪异 $\mathbb{R}^4$、Donaldson 理论与 Seiberg–Witten 方程](docs/10-four-manifolds-exotic-r4-donaldson-seiberg-witten.md)：群同构算法不可判定性与 Whitney 技巧在 $2+2=4$ 失效、相交形式 $Q_X$ 与 $E_8$ 矩阵、Freedman 定理（Casson 柄）vs Donaldson 对角化定理（$\mathrm{SU}(2)$ 瞬子 5 维模空间 $\mathcal{M}_1$、Uhlenbeck 紧化与 $\mathbb{CP}^2$ 锥配边）、怪异 $\mathbb{R}^4$ 与四维光滑庞加莱猜想、Seiberg–Witten 阿贝尔磁单极子方程
12. [四维流形地理学：自旋结构、Rokhlin 定理、$11/8$ 猜想与 Furuta $10/8$ 定理](docs/12-four-manifold-geography-rokhlin-11-8-furuta.md)：不定幺模二次型分类与奇偶型、自旋流形（$w_2=0$）与 Rokhlin 定理（Atiyah–Singer 指标与四元数因子证明 $\sigma\equiv 0\pmod{16}$）、$K3$ 曲面手算 $Q_{K3}=-2E_8\oplus 3H$ 与 Matsumoto $11/8$ 猜想（*Post-Millennium Problem 6* 地理学）、$\mathrm{Pin}(2)$-等变 Seiberg–Witten 有限维逼近与 Furuta $10/8$ 定理（含 $10/8+4$ 进展）
13. [四维流形植物学：Kirby 演算、Fintushel–Stern 纽结手术、Cork 与怪异 4-流形](docs/13-four-manifold-botany-kirby-calculus-knot-surgery-corks.md)：四维柄体分解与 Kirby 框化链环（环绕矩阵读出 $Q_M$、柄滑动与吹起/吹下、可数性论证）、Seiberg–Witten 基本类与 Taubes/连通和消失定理、Fintushel–Stern 纽结手术 $\mathcal{SW}_{X_K}=\mathcal{SW}_X\cdot\Delta_K(e^{2[T]})$ 批量造无穷多怪异 $K3$、有理爆破、Cork 软木塞定理与 Gluck 扭转（*Post-Millennium Problem 6* 植物学）

## 与其他书的接口

- 上游预备：[抽象代数](../abstract-algebra/README.md)第 1 章（群、商群）、第 5 章（伽罗瓦理论，对照第 7 章覆叠空间）、第 7 章（模与链复形直觉）与第 9 章（群上同调、Bockstein 与谱序列，直接支撑第 11 章）。
- 下游是[代数几何](../algebraic-geometry/README.md)：第 1 章的 Hausdorff 对比服务于 Zariski 拓扑；第 2、7–8 章的亏格、复环面、黎曼面与单值化服务于代数曲线、椭圆曲线与阿贝尔簇；第 3–4 章的上同调与 Lefschetz 迹公式直接是 Weil 猜想与 $\ell$-进平展上同调的拓扑原型；第 5–6 章支撑第四部分（层上同调、Kähler 与 Calabi–Yau）。
- 下游是[数论与自守形式](../number-theory/README.md)：第 1 章的局部紧致拓扑群与 Haar 测度服务于 $p$-进数、阿代尔环与 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 上的表示；第 8 章的 Fuchs 群与双曲密铺衔接第 7 章模形式与第 21 章双曲谱理论；第 7 章的亏格三分律呼应第 20 章曲线有理点三分律。
- 与物理线交叉：[广义相对论](../general-relativity/docs/04-differential-forms-and-integration.md)（微分形式与 Ricci 曲率）贯穿第 3、5–6、9 章；[量子力学](../quantum-mechanics/docs/02-so3-su2-and-angular-momentum.md)（$\pi_1(\mathrm{SO}(3))=\mathbb{Z}_2$ 与双重覆盖）是第 2、7 章基本群与覆叠空间的物理化身；第 5–6、10 章（纤维丛、$\mathcal{O}(n)$、瞬子模空间、Chern–Weil、指标定理与 Seiberg–Witten）直接与[弦论、共形场论与扭量几何](../string-twistor/README.md)深度咬合；第 11 章（$m$-骨架、$K(G,q)$ 与 $H^4(K(G,2),U(1))$）是[凝聚态第 15–16 章](../condensed-matter/docs/16-generalized-symmetries-statistics-classification.md)（SPT、高阶形式对称性与拓扑激发统计）和[论文阅读第 5 篇](../paper-reading/docs/05-xue-gauge-time-duality-finite-symmetries.md)的直接代数拓扑底座。
