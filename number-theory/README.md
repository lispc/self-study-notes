# 数论与自守形式

> 面向具备微积分、线性代数、复变函数基础，并配合阅读[抽象代数](../abstract-algebra/README.md)、[拓扑学](../topology/README.md)与[代数几何](../algebraic-geometry/README.md)的自学者。本书一路走过经典解析数论的 $\zeta$ 与 $L$-函数家族，经由 $p$-进数、阿代尔环与模形式，最终收束于 **$\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 的幺正尖点自守表示、朗兰兹互反律与大黎曼猜想**——即 John Baez *Post-Millennium Problem 1* 的完整数学陈述与五大推论。
>
> 参考主线教材：Iwaniec & Kowalski《Analytic Number Theory》；Neukirch《Algebraic Number Theory》；Diamond & Shurman《A First Course in Modular Forms》；Cogdell《L-functions and Functoriality》与 Gelbart《Automorphic Forms on Adele Groups》（第 6–9 章）。

---

## 目录

编号留有空位，便于日后随 *Post-Millennium Problems* 系列持续增补。

### 第一部分：经典解析数论与 $L$-函数家族

1. [黎曼 $\zeta$ 函数与欧拉乘积](docs/01-riemann-zeta-euler-product.md)：$\mathrm{Re}(s)\gt 1$ 的收敛性与全纯性、欧拉乘积证明与推论、对数导数与 von Mangoldt 函数、素数定理显式公式直觉
2. [解析延拓、完备化与函数方程](docs/02-analytic-continuation-functional-equation.md)：$\Gamma$ 函数与 Mellin 变换、Poisson 求和推出 Jacobi $\theta$ 函数变换律、完备化 $\Lambda(s)=\pi^{-s/2}\Gamma(s/2)\zeta(s)$ 与 $\Lambda(s)=\Lambda(1-s)$ 完整推导、平凡零点与经典黎曼猜想（RH）
   - 2s. [经典素数定理：Perron 公式、无零点区域与 Landau 正性定理](docs/02s-pnt-perron-zero-free-landau.md)：Dirichlet 级数收敛轴、Landau 正性定理、截断 Perron 公式与围道移线、$3+4\cos\theta+\cos 2\theta$ 经典无零点区域、显式公式与固定模等差数列素数定理
3. [Dirichlet 特征与 Dirichlet $L$-函数](docs/03-dirichlet-characters-and-l-functions.md)：模 $q$ 乘法群特征与本原特征、$L(s,\chi)$ 与欧拉乘积、算例 $L(1,\chi_4)=\pi/4$、完备化与对偶特征 $\Lambda(s,\chi)=\varepsilon(\chi)\Lambda(1-s,\bar\chi)$、广义黎曼猜想（GRH）
   - 3s. [Möbius 反演、二次互反律与二次扭转零密度](docs/03s-mobius-reciprocity-zero-density.md)：Möbius 反演、Gauss 二次互反律、高斯和与 Pólya–Vinogradov 界、Dirichlet 多项式均方、Möbius 平滑逆因子（mollifier）、二次扭转零密度与反抵消机制
4. [代数数域与 Dedekind $\zeta$ 函数](docs/04-number-fields-and-dedekind-zeta.md)：代数整数环与理想唯一分解、素数分裂行为、理想范数与 $\zeta_K(s)$、二次域分解（以 $\zeta_{\mathbb{Q}(i)}(s)=\zeta(s)L(s,\chi_4)$ 验证）、扩张黎曼猜想（ERH）
   - 4s. [Minkowski 几何数论、Hermitian 格与行列式账本](docs/04s-minkowski-hermitian-lattices-determinant-ledger.md)：Chebyshev 整除性账本、数域 Minkowski 空间与乘积公式、格余体积与 Hadamard 不等式、局部换基指数预算、Hermitian 格与消去共有主项 $h$ 的账本机制
5. [伽罗瓦表示与 Artin $L$-函数](docs/05-galois-representations-artin-l-functions.md)：分解群与 Frobenius 共轭类、有限维复伽罗瓦表示、Artin 局部因子 $\det(1-\rho(\mathrm{Frob}_p)p^{-s})^{-1}$、正则表示分解 Dedekind $\zeta_K$、Artin 猜想与 $\ell$-进伽罗瓦表示
   - 5s. [Galois 上同调、Selmer 群与 Euler 系统入门](docs/05s-galois-cohomology-selmer-euler-systems.md)：1-上循环与 $H^1(G,M)$、Kummer 理论与局部限制、Selmer 群线性模型、Deligne 模形式 Galois 表示与模 $\lambda$ 同余、Euler 系统与 Hecke $L$-值下界（同时铺路 BSD / Problem 2）

### 第二部分：局部-全局桥梁与模形式

6. [$p$-进数、阿代尔环与 Tate 论文直觉](docs/06-p-adic-numbers-adeles-tate-thesis.md)：Ostrowski 定理、$\mathbb{Q}_p$ 与 $\mathbb{Z}_p$ 的超度量几何、阿代尔环 $\mathbb{A}_{\mathbb{Q}}$ 与伊代尔群 $\mathbb{A}_{\mathbb{Q}}^\times$、Tate 论文——用 $\mathrm{GL}_1(\mathbb{A}_{\mathbb{Q}})$ 上的傅里叶分析统一函数方程
7. [模形式、Hecke 算子与椭圆曲线的模性](docs/07-modular-forms-and-modularity.md)：上半平面与同余子群 $\Gamma_0(N)$、权 $k$ 尖点形式（Ramanujan $\Delta$ 范例）、Hecke 算子与 $L(s,f)$ 的函数方程、椭圆曲线模性定理与费马大定理纲要、对称幂 $L$-函数 $L(s,\operatorname{Sym}^m E)$
   - 7s. [酉群对偶对、Poincaré 级数与 Theta 提升跷跷板](docs/07s-unitary-dual-pairs-theta-lifts-seesaw.md)：保型矩阵群与 Sylvester 惯性定律、$\mathrm{U}(n)$ 与 $\mathrm{U}(p,q)$、Poincaré 级数展开法、Howe 对偶对与 Weil 表示、Theta 提升与 Kudla 跷跷板恒等式

### 第三部分：自守表示与朗兰兹纲领

8. [$\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 的尖点自守表示与自守 $L$-函数](docs/08-cuspidal-automorphic-representations.md)：从 $n=1,2$ 推广到 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$、尖点条件的精确含义与作用、幺正归一化、Flath 受限张量积分解与 Satake 参数、自守 $L$-函数 $L(s,\pi)$、完备化 $\Lambda(s,\pi)$、对偶表示 $\tilde{\pi}$ 与 Godement–Jacquet 函数方程
9. [朗兰兹互反律、大黎曼猜想与函子性](docs/09-langlands-reciprocity-and-grh.md)：完整陈述 *Post-Millennium Problem 1*、拆解 $L(M,s)=L(s-k/2,\pi)$ 中的 $-k/2$ 偏移、逐条推演五大推论（$L(H^k)$ 临界线、$\zeta_X$ 半整数零点与整数极点、任意亏格曲线与阿贝尔簇模性、Artin 猜想、动机来源的朗兰兹函子性），以及全系列经典特例总表

### 第四部分：特殊值、BSD 与 Bloch–Kato 猜想

10. [解析类数公式、Mordell–Weil 定理与 BSD 猜想](docs/10-elliptic-curves-bsd-conjecture.md)：0 维原型 Dirichlet 解析类数公式、Mordell–Weil 定理（Kummer + Selmer + Néron–Tate 高度递降）、Shafarevich–Tate 群 $\text{Ш}(E/\mathbb{Q})$ 与 Hasse 原理障碍、BSD 秩公式与首项系数公式逐项拆解
11. [Bloch–Kato 猜想与 Tamagawa 数猜想](docs/11-bloch-kato-tamagawa-number-conjecture.md)：从 Beilinson 到 Bloch–Kato、极简 $p$-进 Hodge 理论与晶体局部条件 $H^1_f(\mathbb{Q}_p,V_p)$、广义 $\text{Ш}(M)$ 与 Tamagawa 数 $\operatorname{Tam}(M)=1$、完整陈述 Kings Conjectures 1.2.3 & 1.2.4（*Post-Millennium Problem 2*）及大一统验算总表

## 与其他书的接口

- 上游是[抽象代数](../abstract-algebra/README.md)（第 4–6 章：有限域、伽罗瓦群、群表示与对偶表示）、[拓扑学](../topology/README.md)（第 1 章：局部紧致群与 Haar 测度）、[分析与偏微分方程](../analysis-pde/README.md)（第 2–4 章：Hilbert–Schmidt 核、谱理论、三线定理、Jensen 公式与 Mellin 变换）以及[代数几何](../algebraic-geometry/README.md)（第 2、2s、4–7 章：椭圆曲线、CM 形式群与 Chowla–Selberg 周期、Hasse–Weil $\zeta_X(s)$、Weil 猜想、$\ell$-进上同调与 Grothendieck 动机）。
- 第 3 章的 $L(s,\chi_4)$ 直接对应代数几何第 4 章的圆 Zeta 函数 $\zeta_C(s)=\zeta(s-1)/L(s,\chi_4)$；第 7 章的椭圆曲线模性直接对应代数几何第 2、4 章的 $E$ 与 $L(E,s)$；第 02s、03s、04s、05s、07s 五篇补充章与代数几何第 02s 章共同组成[论文阅读第 2 篇](../paper-reading/docs/02-alpoge-rh-grh-proof-atlas.md)（Alpöge 2026 RH/GRH 证明路线）的完整工具箱；第 9 章收束 *Post-Millennium Problem 1* 主线；第 10–11 章配合[代数几何第 8 章](../algebraic-geometry/docs/08-motivic-cohomology-beilinson-conjectures.md)收束 *Post-Millennium Problem 2*（BSD 与 Bloch–Kato / Tamagawa 数猜想）。
