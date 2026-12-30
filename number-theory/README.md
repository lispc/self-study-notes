# 数论与自守形式

> 面向具备微积分、线性代数、复变函数基础，并配合阅读[抽象代数](../abstract-algebra/README.md)、[拓扑学](../topology/README.md)、[分析与偏微分方程](../analysis-pde/README.md)与[代数几何](../algebraic-geometry/README.md)的自学者。全书共 **37 篇**，采用**“菱形六篇结构”**：从共同起点（$\zeta$ 函数与经典 $L$-函数）出发，向四条并行学科干线（解析与加性 / 代数与类域论 / 二次型、丢番图几何与可判定性 / 模形式、谱论与自守表示）展开，最终在顶层汇流至 **BSD、岩泽主猜想、朗兰兹互反律（*Post-Millennium Problem 1*）与 Bloch–Kato / Tamagawa 数猜想（*Post-Millennium Problem 2*）**。
>
> 注：为保持全仓库 60 余处跨书链接不断裂，已有笔记（`01`–`14` 与 `02s`–`07s`）保持原文件名不动；同一章的第二篇补充用 `NNs2`（如 `07s2`），目录顺序按知识体系重新编排。
>
> 参考主线教材：
> - 解析与加性：Davenport《Multiplicative Number Theory》；Iwaniec & Kowalski《Analytic Number Theory》；Vaughan《The Hardy–Littlewood Method》；Nathanson《Additive Number Theory》
> - 代数与类域论：Neukirch《Algebraic Number Theory》；Serre《Local Fields》；Cassels & Fröhlich《Algebraic Number Theory》；Cox《Primes of the Form $x^2+ny^2$》
> - 二次型、丢番图几何与可判定性：Serre《A Course in Arithmetic》；Baker《Transcendental Number Theory》；Hindry & Silverman《Diophantine Geometry》；Poonen《Rational Points on Varieties》；Matiyasevich《Hilbert's Tenth Problem》
> - 模形式、谱论与自守表示：Diamond & Shurman《A First Course in Modular Forms》；Iwaniec《Spectral Methods of Automorphic Forms》；Bump《Automorphic Forms and Representations》；Cogdell & Gelbart
> - 算术几何、特殊值与岩泽理论：Silverman《AEC》&《ATAEC》；Washington《Introduction to Cyclotomic Fields》；Rubin《Euler Systems》；Greenberg《Iwasawa Theory for Elliptic Curves》

---

## 按目标选读路线

不必从头硬啃全部 37 篇——按目标选一条最短通路即可：

| 学习目标 | 推荐阅读路径 |
| --- | --- |
| **解析数论与加性数论（陈氏定理 + 圆法 + Linnik）** | `01 → 02 → 02s → 03 → 03s → 12 → 13 → 14 → 15 → 16` |
| **代数数论与类域论（标准研究生主线）** | `01 → 03 → 04 → 04s → 17 → 06 → 05 → 05s → 18` |
| **二次型、丢番图几何、希尔伯特第十问题与模型论** | `03s → 04 → 17 → 18 → 19 → 20 → 24 → 25 → 25s`（配合 `10, 22`） |
| **模性、Serre 猜想与费马大定理** | `05 → 05s → 07 → 17 → 22 → 07s2`（配合 `18, 23`） |
| **魔群月光（模形式一侧）** | `07 → 19 → 07s3`（配合抽象代数 `08`、弦论 `01s`） |
| **Langlands 互反律、局部/函数域与 GRH（*Post-Millennium Problem 1*）** | `01 → 02 → 03 → 04 → 05 → 06 → 07 → 21 → 08 → 08s → 08s2 → 26 → 27 → 09`（配合代数几何 `04–07, 15`） |
| **BSD、岩泽理论与 Bloch–Kato（*Post-Millennium Problem 2*）** | `04 → 05s → 06 → 07 → 17 → 18 → 22 → 10 → 23 → 11`（配合代数几何 `02, 08`） |
| **Alpöge 2026 RH/GRH 证明路线** | `01 → 02 → 02s → 03 → 03s → 04 → 04s → 05s → 07 → 07s → 08`（见[论文阅读第 2 篇](../paper-reading/docs/02-alpoge-rh-grh-proof-atlas.md)） |

---

## 目录

### 第一篇：共同起点——$\zeta$ 函数与经典 $L$-函数

1. [黎曼 $\zeta$ 函数与欧拉乘积](docs/01-riemann-zeta-euler-product.md)：$\mathrm{Re}(s)\gt 1$ 的收敛性与全纯性、欧拉乘积证明与推论、对数导数与 von Mangoldt 函数、素数定理显式公式直觉
2. [解析延拓、完备化与函数方程](docs/02-analytic-continuation-functional-equation.md)：$\Gamma$ 函数与 Mellin 变换、Poisson 求和推出 Jacobi $\theta$ 函数变换律、完备化 $\Lambda(s)=\pi^{-s/2}\Gamma(s/2)\zeta(s)$ 与 $\Lambda(s)=\Lambda(1-s)$ 完整推导、平凡零点与经典黎曼猜想（RH）
   - 2s. [经典素数定理：Perron 公式、无零点区域与 Landau 正性定理](docs/02s-pnt-perron-zero-free-landau.md)：Dirichlet 级数收敛轴、Landau 正性定理、截断 Perron 公式与围道移线、$3+4\cos\theta+\cos 2\theta$ 经典无零点区域、显式公式与固定模等差数列素数定理
3. [Dirichlet 特征与 Dirichlet $L$-函数](docs/03-dirichlet-characters-and-l-functions.md)：模 $q$ 乘法群特征与本原特征、$L(s,\chi)$ 与欧拉乘积、算例 $L(1,\chi_4)=\pi/4$、完备化与对偶特征 $\Lambda(s,\chi)=\varepsilon(\chi)\Lambda(1-s,\bar\chi)$、广义黎曼猜想（GRH）

### 第二篇：解析数论与加性数论（素数分布、筛法与圆法）

   - 3s. [Möbius 反演、二次互反律与二次扭转零密度](docs/03s-mobius-reciprocity-zero-density.md)：Möbius 反演、Gauss 二次互反律、高斯和与 Pólya–Vinogradov 界、Dirichlet 多项式均方、Möbius 平滑逆因子（mollifier）、二次扭转零密度与反抵消机制
12. [筛法入门：Mertens 定理、线性筛与奇偶障碍](docs/12-sieve-theory-linear-sieve-parity.md)：Mertens 三定理完整推导、Eratosthenes–Legendre 筛的误差崩溃、Brun/截断筛权、Buchstab 恒等式与 Jurkat–Richert 线性筛（闭式解 $F(s)=2e^\gamma/s$ 与 $f(s)=2e^\gamma\ln(s-1)/s$）、Selberg 奇偶障碍与为什么“1+1”卡死在 $s\le 2$
13. [大筛法、Vaughan 恒等式与 Bombieri–Vinogradov 定理](docs/13-large-sieve-vaughan-bombieri-vinogradov.md)：分布水平 $\theta$、Hilbert 空间对偶推出加法与乘法大筛法不等式、Vaughan 恒等式（Type I / Type II 拆解）、Bombieri–Vinogradov 定理（$\theta=1/2$）主线、潘承洞均值定理与双线性卷积版本
14. [陈氏定理（1+2）：陈氏转换与现代精简证明](docs/14-chen-theorem-switching-principle.md)：哥德巴赫奇异级数 $\mathfrak{S}(N)$、Richert 加权筛不等式、陈氏转换 $\mathcal{A}=\{N-p\}\leftrightarrow\mathcal{B}=\{N-p_1p_2p_3\}$、三项积分精确数值决战（对照 Ross 1975 / Nathanson 第 10 章），以及奇偶障碍与 Elliott–Halberstam 猜想
15. [指数和与 Hardy–Littlewood 圆法](docs/15-exponential-sums-circle-method.md)：正交性与主弧/劣弧划分（对比三元可行与二元卡死）、Weyl 差分法、van der Corput A/B 过程、Kloosterman 和与 Weil 界、Waring 问题（奇异积分与奇异级数）与 Vinogradov 三素数定理（Vaughan 劣弧收官）
16. [Siegel 零点、Brauer–Siegel 定理与 Linnik 素数定理](docs/16-siegel-zeros-brauer-siegel-linnik.md)：复特征与实特征无零点区域分叉、Landau 排斥定理、Siegel 定理（Estermann 精简版与非有效性）、Siegel–Walfisz 定理、虚二次域类数下界与 Brauer–Siegel（附 Goldfeld–Gross–Zagier 有效化）、Deuring–Heilbronn 排斥现象与 Linnik 最小素数定理 $p(q,a)\ll q^L$

### 第三篇：代数数论与类域论

4. [代数数域与 Dedekind $\zeta$ 函数](docs/04-number-fields-and-dedekind-zeta.md)：代数整数环与理想唯一分解、素数分裂行为、理想范数与 $\zeta_K(s)$、二次域分解（以 $\zeta_{\mathbb{Q}(i)}(s)=\zeta(s)L(s,\chi_4)$ 验证）、扩张黎曼猜想（ERH）
   - 4s. [Minkowski 几何数论、Hermitian 格与行列式账本](docs/04s-minkowski-hermitian-lattices-determinant-ledger.md)：Chebyshev 整除性账本、数域 Minkowski 空间与乘积公式、格余体积与 Hadamard 不等式、局部换基指数预算、Hermitian 格与消去共有主项 $h$ 的账本机制
17. [代数数论深化：Dedekind 整环、分歧理论、局部域与单位定理](docs/17-dedekind-domains-ramification-local-fields.md)：Dedekind 整环三公理与 Dedekind–Kummer 定理（算例 $\mathbb{Q}(\sqrt[3]{2})$）、对偶格/不同理想 $\mathfrak{D}_{K/\mathbb{Q}}$ 与判别式定理、Hensel 引理完整证明（$\sqrt{-1}\in\mathbb{Q}_5$ 展开）、高阶分歧群过滤（局部伽罗瓦群恒可解）、Minkowski 类群有限性（手算 $h(-5)=2, h(-23)=3$）与 Dirichlet 单位定理完整证明
6. [$p$-进数、阿代尔环与 Tate 论文直觉](docs/06-p-adic-numbers-adeles-tate-thesis.md)：Ostrowski 定理、$\mathbb{Q}_p$ 与 $\mathbb{Z}_p$ 的超度量几何、阿代尔环 $\mathbb{A}_{\mathbb{Q}}$ 与伊代尔群 $\mathbb{A}_{\mathbb{Q}}^\times$、Tate 论文——用 $\mathrm{GL}_1(\mathbb{A}_{\mathbb{Q}})$ 上的傅里叶分析统一函数方程
5. [伽罗瓦表示与 Artin $L$-函数](docs/05-galois-representations-artin-l-functions.md)：分解群与 Frobenius 共轭类、有限维复伽罗瓦表示、Artin 局部因子 $\det(1-\rho(\mathrm{Frob}_p)p^{-s})^{-1}$、正则表示分解 Dedekind $\zeta_K$、Artin 猜想与 $\ell$-进伽罗瓦表示
   - 5s. [Galois 上同调、Selmer 群与 Euler 系统入门](docs/05s-galois-cohomology-selmer-euler-systems.md)：1-上循环与 $H^1(G,M)$、Kummer 理论与局部限制、Selmer 群线性模型、Deligne 模形式 Galois 表示与模 $\lambda$ 同余、Euler 系统与 Hecke $L$-值下界（同时铺路 BSD / Problem 2）
18. [局部与全局类域论及 Chebotarev 密度定理](docs/18-class-field-theory-chebotarev.md)：局部 Artin 互反映射、Brauer 群不变同构与 Tate 杯积、Lubin–Tate 形式群显式构造；全局伊代尔互反律、射线类群与 Hilbert 类域（验算 $H_{\mathbb{Q}(\sqrt{-5})}=\mathbb{Q}(\sqrt{-5},i)$）、Kronecker–Weber 定理、$\mathrm{GL}_1$ 朗兰兹互反律；Chebotarev 密度定理两步证明骨架与 $S_3$ 算例 $\mathbb{Q}(\sqrt[3]{2},\omega)$

### 第四篇：二次型、丢番图几何与可判定性

19. [二次型与局部-全局原理：Hilbert 符号与 Hasse–Minkowski 定理](docs/19-quadratic-forms-hasse-minkowski.md)：二次空间与 $\mathbb{Q}_p^\times/(\mathbb{Q}_p^\times)^2$ 群结构、Hilbert 符号显式公式与乘积公式（等价于 Gauss 二次互反律及两补充律）、Hasse–Minkowski 定理分维证明（$n=2,3,4,\ge 5$ 与显式正反算例）、Hasse 不变量分类、Siegel–Weil 质量公式与 Selmer 三次曲线对照
20. [丢番图逼近、超越数论与高亏格曲线](docs/20-diophantine-approximation-transcendence.md)：Dirichlet 逼近定理、连分数与 Hurwitz 界、Lagrange 周期定理与 Pell 方程（算例 $\sqrt{7}$）、Liouville 定理与 Roth 定理（$2+\varepsilon$ 与 Thue 方程）、Hermite $e$ 超越性完整证明、Lindemann–Weierstrass 与 $\pi$、Gelfond–Schneider 与 Baker 对数线性形式有效下界、Schmidt 子空间定理与曲线有理点三分律（$g=0,1,\ge 2$ 与 Faltings 定理）
24. [丢番图几何进阶：Brauer–Manin 障碍、Chabauty–Coleman 与 $abc$ 猜想](docs/24-diophantine-geometry-brauer-manin-chabauty.md)：ABHN 正合列与 Brauer–Manin 配对（完整手算 Iskovskikh 曲面反例）、Colliot-Thélène 猜想与超越 Brauer–Manin；Chabauty–Coleman 显式求有理点（$r\lt g$、Coleman 积分、Strassmann 定理与上界 $\#C(\mathbb{Q})\le \#C(\mathbb{F}_p)+2g-2$）及 Kim 非阿贝尔 / 二次 Chabauty（$X_s^+(13)$）；$S$-单位方程与 Siegel 整数点定理、$abc$ 猜想、Mason–Stothers 定理完整证明与 Vojta 字典
25. [希尔伯特第十问题与丢番图可判定性](docs/25-hilbert-tenth-problem-diophantine-decidability.md)：Lagrange 四平方和归约与 Gödel $\beta$-函数、MRDP 定理（丢番图集 = 递归可枚举集）与参数化 Pell 方程 $x^2-(a^2-1)y^2=1$ 编码指数增长；从 $\mathbb{C},\mathbb{R},\mathbb{Q}_p$ 到数域整数环 $\mathcal{O}_K$ 的椭圆曲线秩稳定性（Mazur–Rubin 与 2024–2025 年 Koymans–Pagano、Alpöge–Bhargava–Ho–Shnidman 无条件突破）；有理数域 $\mathbb{Q}$ 上的 Mazur 拓扑猜想与 Koenigsmann 定理（四元数代数与 Hilbert 符号全称定义 $\mathbb{Z}$）
   - 25s. [模型论、温顺几何与丢番图应用](docs/25s-model-theory-tame-geometry-diophantine.md)：一阶语言、可定义集与“量词 = 几何投影”；Presburger 与 Peano 算术的温顺/狂野分界；三大温顺数域量词消去（$\mathbb{C}$ / Chevalley、Lefschetz 原理与 Ax–Grothendieck 定理；$\mathbb{R}$ / Tarski–Seidenberg；$\mathbb{Q}_p$ / Macintyre 与 Ax–Kochen–Ershov 迁移原理及 Artin 猜想与 Terjanian 反例）；o-极小性与胞腔分解（$\mathbb{R}_{\mathrm{an}},\mathbb{R}_{\exp},\mathbb{R}_{\mathrm{an},\exp}$、Wilkie 定理、全域 $\sin$ 致狂野、Tarski 指数问题与 Macintyre–Wilkie–Schanuel 桥）；Pila–Wilkie 计数定理（Bombieri–Pila 行列式法 + Yomdin–Gromov 重参数化）与 Pila–Zannier 策略攻克 Manin–Mumford 与 André–Oort（通往 Zilber–Pink 与 Hrushovski 稳定性几何）

### 第五篇：模形式、谱理论与自守表示

7. [模形式、Hecke 算子与椭圆曲线的模性](docs/07-modular-forms-and-modularity.md)：上半平面与同余子群 $\Gamma_0(N)$、权 $k$ 尖点形式（Ramanujan $\Delta$ 范例）、Hecke 算子与 $L(s,f)$ 的函数方程、椭圆曲线模性定理与费马大定理纲要、对称幂 $L$-函数 $L(s,\operatorname{Sym}^m E)$
21. [Maass 波形、双曲谱理论与迹公式](docs/21-maass-forms-spectral-theory-trace-formula.md)：双曲度规与基本域面积 $\pi/3$、双曲拉普拉斯算子 $\Delta$、Maass 尖点波形与 $K_{ir}$ 展开、Selberg $\lambda_1\ge 1/4$ 猜想、非全纯 Eisenstein 级数与 Roelcke–Selberg 谱分解、Selberg 迹公式与 Weyl 定律、Kuznetsov 迹公式（对偶 Kloosterman 和）、凸界与次凸界（Weyl / Burgess / 放大法）
   - 7s. [酉群对偶对、Poincaré 级数与 Theta 提升跷跷板](docs/07s-unitary-dual-pairs-theta-lifts-seesaw.md)：保型矩阵群与 Sylvester 惯性定律、$\mathrm{U}(n)$ 与 $\mathrm{U}(p,q)$、Poincaré 级数展开法、Howe 对偶对与 Weil 表示、Theta 提升与 Kudla 跷跷板恒等式
   - 7s2. [模 $p$ 伽罗瓦表示、Serre 模性猜想与 Taylor–Wiles 方法](docs/07s2-mod-p-galois-representations-serre-conjecture.md)：模形式与椭圆曲线的模 $p$ 表示、奇性与 Brauer–Nesbitt、Ramanujan $691$ 同余与 $\Delta\equiv f_{11}\pmod{11}$、Serre 猜想弱/强形式（Artin 导子水平与权配方）、Tate 曲线判别法与 Ribet 降水平（重算 Frey 曲线 $(N,k)=(2,2)$）、Mazur 形变环与 $R=\mathbb{T}$、Taylor–Wiles 补丁法中奇性的作用、Khare–Wintenberger 换素数归纳
   - 7s3. [模函数、Hauptmodul 与格的 Theta 级数](docs/07s3-modular-functions-hauptmoduln-lattice-theta-series.md)：McKay 观察 $196884=1+196883$、价公式证明 $j\colon X(1)\cong\mathbb{P}^1$ 与规范 Hauptmodul $J=j-744$、$\Gamma_0(N)$ 亏格公式与 $\eta$ 商 Hauptmodul（$T_{2B}=\eta(\tau)^{24}/\eta(2\tau)^{24}+24$）、Fricke 对合与 $\Gamma_0(p)^+$、Riemann–Hurwitz 加类数重算 Ogg 的十五个超奇异素数（$X_0(37)^+=$ `37a1`）、Faber 多项式与复制公式 $2T_2J=J^2-393768$、Rademacher 公式与 $e^{4\pi\sqrt n}$ 增长、偶幺模格 Theta 级数的模性（$\Theta_{E_8}=E_4$、Milnor 等谱环面、Niemeier 格）、$\Theta_\Lambda=E_4^3-720\Delta$ 与 $\Theta_\Lambda/\Delta=j-720$、Conway–Norton 月光猜想的模形式陈述
8. [$\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 的尖点自守表示与自守 $L$-函数](docs/08-cuspidal-automorphic-representations.md)：从 $n=1,2$ 推广到 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$、尖点条件的精确含义与作用、幺正归一化、Flath 受限张量积分解与 Satake 参数、自守 $L$-函数 $L(s,\pi)$、完备化 $\Lambda(s,\pi)$、对偶表示 $\tilde{\pi}$ 与 Godement–Jacquet 函数方程
   - 8s. [局部朗兰兹对应、Weil–Deligne 表示、Arthur 参数与 $\lambda=1/4$ Maass 波形](docs/08s-local-langlands-weil-deligne-arthur.md)：局部 Weil 群 $W_F$ 与 Grothendieck $\ell$-进单值定理、Weil–Deligne 表示 $(r,N)$（算通 Tate 曲线 Steinberg 表示）、$\mathrm{GL}_n(F)$ 光滑容许表示与 Bernstein–Zelevinsky 片段分类、局部朗兰兹对应（LLC）与阿基米德位 $W_{\mathbb{R}}/W_{\mathbb{C}}$、Ramanujan 缓增性与 Arthur 参数（$\mathrm{SL}_2(\mathbb{C})$ 因子刻画非缓增谱）、Sato–Tate 分布律，以及 $\lambda=1/4$ Maass 尖点波形与偶二维 Artin 表示的代数性猜想
   - 8s2. [全局 Langlands 群、$L$-群与函子性、Rankin–Selberg、逆定理与广义 Sato–Tate 定理](docs/08s2-langlands-group-rankin-selberg-converse-sato-tate.md)：复对偶群 $\widehat{G}$ 与 $L$-群 ${}^LG = \widehat{G}\rtimes G_F$、基变换/自守诱导/对称幂函子提升与广义 Ramanujan 推导、Arthur 全局 Langlands 群 $L_F$ 与等重和 Tannakian 视角、Whittaker 模型与 Rankin–Selberg $L$-函数极点判据及强重数一、Hecke/Weil 与 Cogdell–Piatetski-Shapiro $\mathrm{GL}_n$ 逆定理、以及从对称幂无零点推出的广义 Sato–Tate 等分布（含 $\mathrm{SU}(2)^k$ 联合半圆律与 $\nu^{-it}$ 范数扭转障碍）

### 第六篇：算术几何、特殊值与现代大猜想（全书汇流）

22. [椭圆曲线算术进阶：同源、Weil 配对、约化类型与局部高度](docs/22-elliptic-curves-arithmetic-advanced.md)：同源与对偶同源、$\operatorname{End}_{\bar K}(E)$ 三分律、同源保 $L$-函数；Weil 配对五大性质与两大推论（$\det\rho_{E,\ell}=\chi_{\mathrm{cyc}}$ 与 3 行证完 Hasse 界 $\lvert a_p\rvert\le 2\sqrt{p}$）；形式群过滤、Lutz–Nagell 与好约化单射（手算 `11a3` 挠群）、Néron 模型/Kodaira 纤维与 Tate 算法（`11a1` vs `11a3`）；Néron–Tate 典范高度与局部高度分解
10. [解析类数公式、Mordell–Weil 定理与 BSD 猜想](docs/10-elliptic-curves-bsd-conjecture.md)：0 维原型 Dirichlet 解析类数公式、Mordell–Weil 定理（Kummer + Selmer + Néron–Tate 高度递降）、Shafarevich–Tate 群 $\text{Ш}(E/\mathbb{Q})$ 与 Hasse 原理障碍、BSD 秩公式与首项系数公式逐项拆解（含 `11a3` 逐项验算）
23. [$p$-进 $L$-函数与岩泽理论（Iwasawa Main Conjecture）](docs/23-p-adic-l-functions-iwasawa-theory.md)：Kummer 同余与 Kubota–Leopoldt $p$-进 $L$-函数（含 $p$-进测度）、岩泽代数 $\Lambda=\mathbb{Z}_p[[T]]$ 与 Weierstrass 预备定理、岩泽类数公式 $e_n=\mu p^n+\lambda n+\nu$、Iwasawa 主猜想（Mazur–Wiles / Rubin）与 Herbrand–Ribet 定理（$p=691\mid B_{12}$）、椭圆曲线岩泽主猜想（Kato + Skinner–Urban）与 Mazur 控制定理
9. [朗兰兹互反律、大黎曼猜想与函子性](docs/09-langlands-reciprocity-and-grh.md)：完整陈述 *Post-Millennium Problem 1*、拆解 $L(M,s)=L(s-k/2,\pi)$ 中的 $-k/2$ 偏移、逐条推演五大推论（$L(H^k)$ 临界线、$\zeta_X$ 半整数零点与整数极点、任意亏格曲线与阿贝尔簇模性、Artin 猜想、动机来源的朗兰兹函子性），以及全系列经典特例总表
11. [Bloch–Kato 猜想与 Tamagawa 数猜想](docs/11-bloch-kato-tamagawa-number-conjecture.md)：从 Beilinson 到 Bloch–Kato、极简 $p$-进 Hodge 理论与晶体局部条件 $H^1_f(\mathbb{Q}_p,V_p)$、广义 $\text{Ш}(M)$ 与 Tamagawa 数 $\operatorname{Tam}(M)=1$、完整陈述 Kings Conjectures 1.2.3 & 1.2.4（*Post-Millennium Problem 2*）及大一统验算总表
26. [$p$-进 Hodge 理论、Fontaine–Mazur 猜想与权重-单值性猜想](docs/26-p-adic-hodge-fontaine-mazur-weight-monodromy.md)：Tate 的 $\mathbb{C}_p(k)$ 上同调与 Hodge–Tate 分解、Fontaine 四大周期环（$B_{\mathrm{HT}}, B_{\mathrm{dR}}, B_{\mathrm{cris}}, B_{\mathrm{st}}$ 与 $p$-进 $2\pi i$ 元素 $t=\log([\varepsilon])$）、晶体 $\subset$ 半稳定 $\subset$ de Rham $\subset$ Hodge–Tate 层级与 Berger $p$-进单值定理、Fontaine–Mazur 猜想及阿贝尔簇权重 $\{0,1\}$ 刻画、Deligne 权重-单值性猜想（Jacobson–Morozov 单值过滤）与 Scholze Perfectoid 空间倾倒等价突破
27. [函数域朗兰兹、Drinfeld 模与 Shtuka 入门](docs/27-function-field-langlands-drinfeld-shtukas.md)：数域与函数域罗塞塔石碑（全局 $\mathrm{Frob}_q$ 与二维曲面 $C\times_{\mathbb{F}_q}C$）、秩 $r$ Drinfeld 模（Carlitz 模与显式类域论、Drinfeld 1974 证 $\mathrm{GL}_2$ 朗兰兹）、Shtuka（带零/极双腿的向量丛 Frobenius 修改、秩 1 退化为 Lang 同源）、Drinfeld–L. Lafforgue 迹公式合龙证毕 $\mathrm{GL}_r$ 朗兰兹与广义 Ramanujan、V. Lafforgue 多腿 $G$-Shtuka 与游览算子，以及 Fargues–Fontaine 曲线、混合特征局部 Shtuka 与“数域 Shtuka”梦境

---

## 与其他书的接口

- 上游是[抽象代数](../abstract-algebra/README.md)（第 4–6 章：有限域、伽罗瓦群、群表示与对偶表示）、[拓扑学](../topology/README.md)（第 1 章：局部紧致群与 Haar 测度）、[分析与偏微分方程](../analysis-pde/README.md)（第 2–4 章：Hilbert 空间谱理论、Hilbert–Schmidt 核、三线定理、Jensen 公式与 Mellin 变换）以及[代数几何](../algebraic-geometry/README.md)（第 2、2s、4–8 章：椭圆曲线、CM 形式群与 Chowla–Selberg 周期、Hasse–Weil $\zeta_X(s)$、Weil 猜想、$\ell$-进上同调、Grothendieck 动机与 Beilinson 猜想）。
- 第 3 章的 $L(s,\chi_4)$ 直接对应代数几何第 4 章的圆 Zeta 函数 $\zeta_C(s)=\zeta(s-1)/L(s,\chi_4)$；第 7、22 章对应代数几何第 2、4 章的 $E$ 与 $L(E,s)$；第 15 章的 Kloosterman–Weil 界衔接代数几何第 5 章的 Weil 猜想并与第 21 章 Kuznetsov 迹公式闭环；第 18 章的 Lubin–Tate 形式群呼应代数几何第 2s 章。
- 第 02s、03s、04s、05s、07s 五篇补充章与代数几何第 02s 章共同组成[论文阅读第 2 篇](../paper-reading/docs/02-alpoge-rh-grh-proof-atlas.md)（Alpöge 2026 RH/GRH 证明路线）的完整工具箱；第 8、8s、8s2、9、26、27 章配合[代数几何第 15 章](../algebraic-geometry/docs/15-etale-fundamental-group-anabelian-p-curvature.md)（平展基本群、远阿贝尔截面猜想与 $p$-曲率）构成完整朗兰兹纲领与 *Post-Millennium Problem 1* 的纵深板块；第 10、11、22、23、26 章配合[代数几何第 8 章](../algebraic-geometry/docs/08-motivic-cohomology-beilinson-conjectures.md)收束 *Post-Millennium Problem 2*（BSD、岩泽主猜想与 Bloch–Kato / Tamagawa 数猜想）。第 07s3 章（模函数、Hauptmodul 与格的 Theta 级数）与[抽象代数第 8 章](../abstract-algebra/docs/08-finite-simple-groups-sporadic-monster.md)（有限单群、Leech 格与魔群）、[弦论第 1s 章](../string-twistor/docs/01s-vertex-operator-algebras-monstrous-moonshine.md)（顶点算子代数与月光猜想的证明）共同组成魔群月光专题。第 20、24、25s 章衔接[论文阅读第 4 篇](../paper-reading/docs/04-openai-arithmetic-tensor-geometry.md)（OpenAI 算术张量几何与丢番图大猜想系列导读）；第 25、25s 章与新书[数理逻辑与公理集合论](../logic-set-theory/README.md)（ZFC、力迫法、超滤/超幂与大基数、决定性公理）互为姊妹接口。
