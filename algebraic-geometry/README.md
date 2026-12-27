# 代数几何

> 面向已读[抽象代数](../abstract-algebra/README.md)与[拓扑学](../topology/README.md)核心章节（或具备等效直觉）的自学者。本书是理解 John Baez *Post-Millennium Problem 1*（以及后续 *Problem 2* BSD 猜想、*Problem 3* Hodge 猜想与动机）的几何主战场。主线观点：**用多项式方程定义的"形状"既可以用复拓扑和上同调去看它的维数骨架 $H^k(X)$，也可以放进 $\mathbb{Z}$ 上有限型概形去数它在每个有限域 $\mathbb{F}_{p^n}$ 里的点数，最终由 $\ell$-进平展上同调和 Grothendieck 动机把这两张面孔统一起来**。
>
> 参考主线教材：Shafarevich《Basic Algebraic Geometry》；Silverman《The Arithmetic of Elliptic Curves》（第 2 章）；Eisenbud & Harris《The Geometry of Schemes》（第 3 章）；Milne《Lectures on Étale Cohomology》与《Motives — Grothendieck's Dream》（第 5–7 章）。

---

## 目录

编号留有空位，便于日后随 *Post-Millennium Problems* 系列持续增补。

### 第一部分：经典代数簇

1. [仿射簇与射影簇](docs/01-affine-and-projective-varieties.md)：多项式方程组与仿射代数集、Zariski 拓扑与坐标环、Hilbert 零点定理、射影空间 $\mathbb{P}^n$ 与无穷远点、Jacobian 光滑性判据——拆解"smooth projective variety over $\mathbb{Q}$"
2. [代数曲线、椭圆曲线与阿贝尔簇](docs/02-curves-elliptic-curves-abelian-varieties.md)：次数-亏格公式、椭圆曲线的弦切群律与复环面 $E(\mathbb{C})\cong \mathbb{C}/\Lambda$、阿贝尔簇与高维复环面、Jacobian 簇 $\operatorname{Jac}(C)$——读懂"高亏格曲线与阿贝尔簇"
   - 2s. [复乘（CM）椭圆曲线、形式群与 Chowla–Selberg 周期](docs/02s-cm-elliptic-curves-formal-groups.md)：自同态环与复乘（$\mathbb{Z}[i]$、$\mathbb{Z}[\omega]$）、惰性素数超奇异约化 $a_p=0$、形式群与 $p$-进对数分母估值、$j(\tau)$ 整性与 $q\frac{\mathrm{d}}{\mathrm{d}q}$ 导数、Epstein $\zeta$ / Kronecker 极限与 Chowla–Selberg 周期

### 第二部分：概形与算术 Zeta 函数

3. [概形与点函子入门](docs/03-schemes-and-functor-of-points.md)：仿射概形 $\operatorname{Spec} R$、$\operatorname{Spec}\mathbb{Z}$ 作为"点"与整数作为其上的函数、圆 $x^2+y^2=1$ 的素数、$\mathbb{Z}$ 上有限型概形与点函子 $R \mapsto X(R)$
4. [有限域点计数与 Hasse–Weil Zeta 函数](docs/04-point-counting-hasse-weil-zeta.md)：局部 Zeta 函数与闭点欧拉乘积的等价性、Serre/Hasse–Weil $\zeta_X(s)$ 公式、亲手算通四个实例（点 $\operatorname{Spec}\mathbb{Z}$、$\mathbb{A}^1$ 与 $\mathbb{P}^1$、圆 $x^2+y^2=1$、椭圆曲线 $E$）

### 第三部分：Weil 猜想、上同调与动机

5. [Weil 猜想：从有限域到全局临界线](docs/05-weil-conjectures.md)：有理性、函数方程、有限域上的黎曼猜想与 Betti 数比较；关键桥梁——为何局部 $\lvert\alpha\rvert = p^{k/2}$ 推出全局 $L(H^k(X),s)$ 的临界线是 $\mathrm{Re}(s)=(k+1)/2$，以及 $\zeta_X(s)$ 零点/极点分布
6. [Weil 上同调与 $\ell$-进平展上同调导览](docs/06-weil-cohomology-and-etale-cohomology.md)：为何有限域上需要新的上同调、Weil 上同调公理与 Lefschetz 迹公式、平展态射与 $H^k_{\text{ét}}(X_{\overline{\mathbb{Q}}},\mathbb{Q}_\ell)$、椭圆曲线 Tate 模 $T_\ell(E)$ 实例、绝对伽罗瓦群作用与 $L(H^k(X),s)$
7. [Grothendieck 动机（Motives）入门](docs/07-grothendieck-motives.md)：多重上同调之谜、代数闭链与投影算子、把 $\mathbb{P}^1$ 拆成 $1 \oplus \mathbb{L}$、纯动机的权重与 $H^k(X)=\bigoplus M_i$、$L$-函数乘法性、度数平移为何把 $L$-函数换成倒数
8. [代数闭链、动机上同调与 Beilinson 猜想](docs/08-motivic-cohomology-beilinson-conjectures.md)：Chow 群与代数 $K$-群、动机上同调 $H^i_{\mathcal{M}}(X,\mathbb{Q}(n))$、Betti–de Rham 比较与 Deligne 周期、Beilinson 调节子、Tate 扭转归约至 $s=0$ 与 Beilinson 猜想——衔接 BSD 与 *Post-Millennium Problem 2*（Bloch–Kato 猜想）

## 与其他书的接口

- 上游是[抽象代数](../abstract-algebra/README.md)（第 2、4、5、7 章）、[拓扑学](../topology/README.md)（第 1–4 章）与[分析与偏微分方程](../analysis-pde/README.md)。
- 与[数论与自守形式](../number-theory/README.md)紧密咬合：本书第 2s 章的复乘椭圆曲线与 Chowla–Selberg 周期对接数论第 04s、05s、07s 章及[论文阅读第 2 篇](../paper-reading/docs/02-alpoge-rh-grh-proof-atlas.md)；第 4 章的圆 Zeta 函数 $\zeta_C(s)=\zeta(s-1)/L(s,\chi_4)$ 对接数论第 3 章 Dirichlet $L$-函数；第 4 章的 $L(E,s)$ 对接数论第 7 章模形式与模性定理；第 6–7 章的 $L(H^k(X),s)$ 与 $L(M,s)$ 直接在数论第 9 章与尖点自守表示的 $L(s-k/2,\pi)$ 合龙；第 8 章的动机上同调、Deligne 周期与 Beilinson 猜想直接对接数论第 10–11 章（BSD 与 Bloch–Kato 猜想）。
