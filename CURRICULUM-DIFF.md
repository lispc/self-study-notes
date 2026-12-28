# 数学与物理讲义对照评估：与典型研究生教材的 Diff

> **快照日期**：2026-12-28  
> **盘点范围**：数学线 5 本（70 篇）+ 物理线 8 本（161 篇），共 13 本核心数理讲义（不含计算机线[数字电路设计](digital-design/README.md)与[论文阅读](paper-reading/README.md)专栏）。  
> **评估基准**：典型数学系与物理系研究生核心课教材（如 Dummit–Foote / Lang / Atiyah–Macdonald / Hatcher / Bott–Tu / Folland / Evans / Hartshorne / Vakil / Neukirch / Iwaniec–Kowalski / Goldstein / Jackson / Wald / Sakurai / Weinberg / Kardar / Peskin / Altland–Simons / Polchinski 等）。

---

## 1. 一句话总览

- **数学线（5 本，70 篇）是“目标驱动的高密度尖塔”**：为了直通 John Baez *Post-Millennium Problems 1–3*、魔群月光、弦论/扭量与最新前沿论文，[数论](number-theory/README.md)与[代数几何](algebraic-geometry/README.md)的顶层高度已达博士高年级讨论班水平，而[抽象代数](abstract-algebra/README.md)、[拓扑学](topology/README.md)、尤其是[分析与偏微分方程](analysis-pde/README.md)刻意保持为“按需架桥”的精简底座。
- **物理线（8 本，161 篇）是“朗道十卷级底座 + 21 世纪前沿双轨全书”**：四大力学、广义相对论、量子场论、凝聚态与弦/扭量理论主干覆盖度极高（约 85% 以上），整体气质偏理论物理、数学物理与电子结构计算，留白集中在天体宇宙学、流体/连续介质、原子分子光学（AMO）与实验唯象学。

### 全局速览表

| 分类 | 书名 | 篇数 | 主要对标研究生教材 | 相对标准教材的整体画像 |
| :---: | :--- | :---: | :--- | :--- |
| 数学 | [数论与自守形式](number-theory/README.md) | 33 | Neukirch / Iwaniec–Kowalski / Diamond–Shurman / Silverman | 最丰满；单书涵盖解析、代数、自守、算术几何、H10 与模型论 |
| 数学 | [代数几何](algebraic-geometry/README.md) | 15 | Hartshorne / Vakil / Griffiths–Harris | 两头极高、中间跳步；直通 Weil/平展/动机/标准猜想/$\mathbb{A}^1$-同伦与六函子 |
| 数学 | [拓扑学](topology/README.md) | 10 | Munkres / Hatcher / Bott–Tu / Milnor–Stasheff | 低维流形与规范场几何极其豪华；传统代数拓扑计算机器偏轻 |
| 数学 | [抽象代数](abstract-algebra/README.md) | 8 | Dummit–Foote / Lang / Atiyah–Macdonald | 紧扣主干 + 魔群月光专题；缺同调代数、交换代数深化与半单李代数 |
| 数学 | [分析与偏微分方程](analysis-pde/README.md) | 4 | Folland / Rudin / Brezis / Evans | 当前最骨感；定向服务解析数论，尚缺 Banach 泛函、分布与 PDE 本体 |
| 物理 | [理论力学](classical-mechanics/README.md) | 13 | Goldstein / Arnold / 朗道卷一 | 均衡完整，多 Dirac 约束与 KAM；缺连续介质/流体与经典孤子 |
| 物理 | [电动力学](electrodynamics/README.md) | 13 | Jackson / 朗道卷二、八 | 高斯制主线清晰直通相对论与 QFT；缺波导、衍射、色散与等离子体 |
| 物理 | [广义相对论](general-relativity/README.md) | 15 | Wald / Carroll / MTW | 极偏黑洞/零超曲面/量子引力相空间；缺 Kerr、引力波与宇宙学 |
| 物理 | [量子力学](quantum-mechanics/README.md) | 28 | Sakurai / Weinberg / Nielsen–Chuang | 全库最扎实标杆书，几乎无短板；仅缺开放系统与量子光学/AMO |
| 物理 | [热力学与统计物理](thermal-physics/README.md) | 23 | Pathria / Kardar / Callen / 朗道卷五 | 覆盖极全，多 ETH/信息热力学；缺场论 $\epsilon$-展开 RG 与随机动力学深水区 |
| 物理 | [量子场论与标准模型](qft-sm/README.md) | 29 | Peskin / Schwartz / Weinberg | 现代前沿视野极佳（构造 QFT/振幅/代数量子引力）；缺 EFT/DIS/有限温 |
| 物理 | [凝聚态物理](condensed-matter/README.md) | 30 | Ashcroft–Mermin / Altland–Simons / Fradkin / Martin | 罕见的“拓扑凝聚态 + 量子化学/多体计算”双轨大全；缺无序/软凝聚态/Keldysh |
| 物理 | [弦论、共形场论与扭量几何](string-twistor/README.md) | 10 | Polchinski / BBS / Mason–Skinner | CFT/月光 VOA + 扭量 + 弦/膜并置；缺世界面硬算、超引力显式解与全息定量计算 |

---

## 2. 数学线五本书逐本对照（70 篇）

### 2.1 [数论与自守形式](number-theory/README.md)（33 篇）

*对标教材*：Neukirch《Algebraic Number Theory》、Iwaniec & Kowalski《Analytic Number Theory》、Diamond & Shurman《A First Course in Modular Forms》、Silverman《AEC / ATAEC》、Hindry & Silverman《Diophantine Geometry》。

**多了什么（远超任何一本单一教材）**：

- 一套书打通“菱形六篇”全学科干线：解析与加性（筛法、大筛法、Bombieri–Vinogradov、陈氏定理、圆法、Siegel 零点与 Linnik）、代数数论与局部/全局类域论、二次型与 Hasse–Minkowski、丢番图逼近与超越数论、模形式/Maass 波形/迹公式/Theta 提升跷跷板、椭圆曲线算术进阶、BSD、岩泽主猜想、Langlands 互反律与 Bloch–Kato / Tamagawa 数猜想。
- 收录了一般研究生数论主线极少并置的现代专题：Serre 模性猜想与 Taylor–Wiles 补丁法（[07s2](number-theory/docs/07s2-mod-p-galois-representations-serre-conjecture.md)）、魔群月光模函数与格 Theta 级数（[07s3](number-theory/docs/07s3-modular-functions-hauptmoduln-lattice-theta-series.md)）、Brauer–Manin 障碍与 Chabauty–Coleman（[24](number-theory/docs/24-diophantine-geometry-brauer-manin-chabauty.md)）、希尔伯特第十问题含 2024–2025 数域整数环无条件突破（[25](number-theory/docs/25-hilbert-tenth-problem-diophantine-decidability.md)）、模型论量词消去、o-极小性与 Pila–Wilkie / André–Oort（[25s](number-theory/docs/25s-model-theory-tame-geometry-diophantine.md)）。

**少了什么**：

- **现代 $p$-进算术几何重装备**：完整的 $p$-进 Hodge 理论（Fontaine 周期环 $B_{\mathrm{dR}}, B_{\mathrm{cris}}, B_{\mathrm{st}}$，目前[第 11 章](number-theory/docs/11-bloch-kato-tamagawa-number-conjecture.md)仅有极简导览）与刚性解析几何 / 完备空间（Perfectoid Spaces，Scholze 体系）。
- **高秩自守形式深层机器**：Shimura 簇的系统构造、一般约化群上的 Arthur–Selberg 迹公式，以及一般数域 $\mathbb{A}_K$ 上的完整 Tate 论文与分歧局部 $\varepsilon$-因子。
- **特色延伸专题**：半整权模形式 / Jacobi 形式 / 模拟模形式（月光专题中预留的空位）、加性组合（Green–Tao 定理、Gowers 范数与离散调和分析）、以及计算数论与算法（LLL 格基约化、AKS 素性检验、数域筛法）。

---

### 2.2 [代数几何](algebraic-geometry/README.md)（15 篇）

*对标教材*：Hartshorne《Algebraic Geometry》、Vakil《The Rising Sea》、Griffiths & Harris《Principles of Algebraic Geometry》。

**多了什么**：

- 跳过传统教材中长达数百页的初等概形工程训练，直接攀至博士讨论班前沿：Weil 猜想与 $\ell$-进平展上同调（[05](algebraic-geometry/docs/05-weil-conjectures.md)–[06](algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)）、Grothendieck 纯动机与 Beilinson 猜想（[07](algebraic-geometry/docs/07-grothendieck-motives.md)–[08](algebraic-geometry/docs/08-motivic-cohomology-beilinson-conjectures.md)）、Calabi–Yau 与镜像对称（[11](algebraic-geometry/docs/11-calabi-yau-manifolds-mirror-symmetry.md)）、Hodge/Tate/Grothendieck 标准猜想及其推出 Weil 猜想的概念证明（[12](algebraic-geometry/docs/12-hodge-tate-standard-conjectures.md)）、Tannakian 范畴与动机伽罗瓦群（[13](algebraic-geometry/docs/13-tannakian-categories-motivic-galois-group.md)）、Voevodsky 混合动机 $\mathrm{DM}(k)$、$\mathbb{A}^1$-同伦论、Milnor/范数剩余同构定理与稳定 $(\infty,1)$-范畴/六函子形式体系（[14](algebraic-geometry/docs/14-voevodsky-a1-homotopy-six-functors.md)）。

**少了什么**：

- **Hartshorne 第 II–III 章的概形工程学**：拟凝聚层 $\widetilde{M}$、态射性质工具箱（分离性、正常性 proper、平坦性 flat、光滑性 smooth、正规性）、Weil/Cartier 除子与线丛丰沛性（射影嵌入判据）、层上同调的严格派生计算（Serre 消失定理、Grothendieck–Serre 对偶、代数曲线 Riemann–Roch 的完整代数证明）。
- **双有理几何与相交理论本体**：爆破（Blow-up）、代数曲面分类（Enriques–Kodaira）、奇点解消（Hironaka）与极小模型纲领（MMP）、Fulton《Intersection Theory》（代数 Chern 类、超额相交、Grothendieck–Riemann–Roch）以及曲线模空间 $\mathcal{M}_g$ 与几何不变量理论（GIT）。

---

### 2.3 [拓扑学](topology/README.md)（10 篇）

*对标教材*：Munkres《Topology》、Hatcher《Algebraic Topology》、Bott & Tu《Differential Forms in Algebraic Topology》、Lee《Introduction to Smooth Manifolds》、Milnor & Stasheff《Characteristic Classes》。

**多了什么**：

- 常规研一拓扑课难以企及的整条“规范场几何 + 低维流形”高阶线：主丛、Ehresmann 联络、Chern–Weil 理论与 Atiyah–Singer 指标定理（[05](topology/docs/05-fiber-bundles-connections-gauge.md)–[06](topology/docs/06-characteristic-classes-chern-weil.md)）、单值化与 Teichmüller 空间（[08](topology/docs/08-uniformization-hyperbolic-surfaces-teichmuller.md)）、Thurston 几何化与 Hamilton–Perelman Ricci 流（[09](topology/docs/09-three-manifolds-geometrization-ricci-flow.md)）、怪异 $\mathbb{R}^4$、Donaldson 瞬子与 Seiberg–Witten 方程（[10](topology/docs/10-four-manifolds-exotic-r4-donaldson-seiberg-witten.md)）。

**少了什么**：

- **经典代数拓扑的计算引擎**：CW 复形、Mayer–Vietoris 正合列、切除定理、万有系数定理、Künneth 公式的系统计算训练；高阶同伦群 $\pi_n(X)$、纤维化长正合列、Hurewicz/Whitehead 定理、Eilenberg–MacLane 空间 $K(G, n)$ 与谱序列（Serre / Leray）。
- **微分拓扑核心课**：横截性（Transversality）、Sard 定理、管状邻域、Whitney 嵌入、Morse 理论以及 de Rham 定理的完整证明。
- **纽结与三维代数不变量**：Alexander/Jones 多项式、Khovanov 同调与 Heegaard Floer 同调。

---

### 2.4 [抽象代数](abstract-algebra/README.md)（8 篇）

*对标教材*：Dummit & Foote《Abstract Algebra》、Lang《Algebra》、Atiyah & Macdonald《Introduction to Commutative Algebra》、Weibel《An Introduction to Homological Algebra》。

**多了什么**：

- 常规研一抽象代数很少深入讲的绝对伽罗瓦群（投射极限，[05](abstract-algebra/docs/05-galois-theory.md)）、Yoneda 与范畴直觉（[07](abstract-algebra/docs/07-modules-tensors-categories.md)），以及完整一章有限单群分类、Golay 码、Leech 格与魔群月光（[08](abstract-algebra/docs/08-finite-simple-groups-sporadic-monster.md)）。

**少了什么**：

- **同调代数本体**：投射/内射/平坦模、$\operatorname{Ext}$ 与 $\operatorname{Tor}$、蛇引理、导出函子、导出范畴与谱序列（目前全库高阶章节高频使用，但基础推导分散在各书直觉里）。
- **交换代数核心**：局部化、准素分解、Krull 维数理论、Noether 正规化、整扩张（Going-Up/Going-Down）、正则局部环与完备化。
- **非交换代数与李代数**：Artin–Wedderburn 定理、Jacobson 根、中心单代数与 Brauer 群系统理论，以及半单李代数结构、根系分类与最高权表示论（目前散落在物理线与弦论书中，数学线尚无独立章）。

---

### 2.5 [分析与偏微分方程](analysis-pde/README.md)（4 篇）

*对标教材*：Folland《Real Analysis》、Rudin《Real and Complex Analysis》、Brezis《Functional Analysis, Sobolev Spaces and PDEs》、Evans《Partial Differential Equations》。

**多了什么**：

- 高度定向服务解析数论与自守形式的定制工具：Hilbert–Schmidt 积分核算子与二阶矩有效秩不等式（[02](analysis-pde/docs/02-hilbert-spaces-spectral-theory.md)–[03](analysis-pde/docs/03-integral-kernels-hilbert-schmidt.md)），以及 Pringsheim 正性、Hadamard 三线定理、Jensen/Littlewood 公式与 Mellin 平滑权（[04](analysis-pde/docs/04-advanced-complex-analysis-tools.md)）。

**少了什么（五本数学书中当前缺口最大的一本）**：

- **Banach 空间泛函分析三大定理**：Hahn–Banach 定理、开映射/闭图像定理、一致有界原理（Banach–Steinhaus）、弱拓扑与 Banach–Alaoglu 紧性，以及无界自伴算子的谱定理（目前仅涵盖紧自伴算子）。
- **调和分析与分布理论**：Schwartz 空间、缓增广义函数（分布）、Fourier 变换与 Plancherel 定理、奇异积分（Calderón–Zygmund）与 Littlewood–Paley 分解。
- **偏微分方程（PDE）整个本体**：目前尚为 0 章 PDE——缺 Sobolev 空间 $W^{k,p}$ 与嵌入定理、Lax–Milgram 定理与椭圆正则性、热方程与波动方程、能量估计以及非线性 PDE（Navier–Stokes 与几何流）。

---

### 2.6 数学书库层面的三块留白学科

对照典型数学系研究生课表，除上述五本书内部缺口外，有三门独立大课尚未成书：

1. **微分几何与李群/李代数**：目前零散分布在[广义相对论](general-relativity/README.md)、[理论力学](classical-mechanics/README.md)、[拓扑学](topology/README.md)与[弦论](string-twistor/README.md)中，缺少黎曼几何比较定理、测地线变分、辛几何、半单李群与根系分类的系统数学讲义。
2. **概率论与随机分析**：鞅论、布朗运动、Itô 随机微积分、大偏差原理与随机矩阵理论。
3. **组合数学与计算复杂性理论**：极值与概率组合、图论、NP 完备性、电路下界与交互式证明（对接后续 *Post-Millennium Problems* 的 P vs NP 路线）。

---

## 3. 物理线八本书逐本对照（161 篇）

### 3.1 [理论力学](classical-mechanics/README.md)（13 篇）

*对标教材*：Goldstein《Classical Mechanics》、Arnold《Mathematical Methods of Classical Mechanics》、朗道卷一《力学》。

- **多了什么**：常规本科/研一力学课极少系统讲透的 Dirac 约束理论（[12](classical-mechanics/docs/12-constraints-dirac-theory.md)，直接铺路规范场与 ADM 引力）、可积系统与三体问题（[13](classical-mechanics/docs/13-integrability-and-three-body.md)）、混沌与 KAM 定理（[14](classical-mechanics/docs/14-chaos-and-kam.md)）。
- **少了什么**：连续介质力学（朗道卷六/七：弹性力学、流体力学 Euler 与 Navier–Stokes 方程）以及经典可积场论与孤子（KdV 方程、Lax 对、逆散射法）。

---

### 3.2 [电动力学](electrodynamics/README.md)（13 篇）

*对标教材*：Jackson《Classical Electrodynamics》、朗道卷二《场论》与卷八《连续介质电动力学》。

- **多了什么**：清爽统一的高斯制主线配合 SI 换算附录（[16](electrodynamics/docs/16-units-conversion-appendix.md)），直接无缝对接狭义相对论协变形式（[12](electrodynamics/docs/12-covariant-electrodynamics.md)）与 QFT。
- **少了什么**：Jackson 后半本最硬核的工程与介质光学板块——波导与谐振腔、标量/矢量衍射（Kirchhoff 理论）、色散介质与 Kramers–Kronig 关系、电磁散射（Rayleigh/Thomson/Mie）、同步辐射与切伦科夫辐射、等离子体与磁流体力学（MHD）。

---

### 3.3 [广义相对论](general-relativity/README.md)（15 篇）

*对标教材*：Wald《General Relativity》、Carroll《Spacetime and Geometry》、Misner–Thorne–Wheeler《Gravitation》。

- **多了什么**：常规研一 GR 课几乎不系统讲授的高阶量子引力前置装备全齐——一阶标架/Palatini 引力（[05s](general-relativity/docs/05s-first-order-gravity.md)）、零超曲面几何与特征初值问题（[08](general-relativity/docs/08-null-hypersurface-geometry.md)–[09](general-relativity/docs/09-characteristic-initial-value.md)）、带边界的作用量 GHY 项（[10](general-relativity/docs/10-boundary-terms-action.md)）、ADM 哈密顿约束（[11](general-relativity/docs/11-adm-hamiltonian-constraints.md)）、协变相空间与守恒荷（[12](general-relativity/docs/12-covariant-phase-space.md)）、双零 $2+2$ 分解（[14](general-relativity/docs/14-two-plus-two-double-null.md)）。
- **少了什么（与标准 GR 教材反差最大）**：
  - **Kerr 旋转黑洞与 Kerr–Newman 解**（Penrose 过程、超辐射、能层；目前仅有 Schwarzschild [06](general-relativity/docs/06-schwarzschild.md)）；
  - **线性化引力与引力波**（TT 规范、四极矩辐射公式、双星并合与后牛顿展开）；
  - **现代宇宙学整块**（FRW 度规、Friedmann 方程、大爆炸热史、暴胀与 CMB 涨落，通常占标准 GR 教材 1/4–1/3 篇幅）；
  - **奇点定理（Penrose–Hawking）的完整 Raychaudhuri 推导**与**致密星结构（TOV 方程）**。

---

### 3.4 [量子力学](quantum-mechanics/README.md)（28 篇）

*对标教材*：Sakurai《Modern Quantum Mechanics》、Weinberg《Lectures on Quantum Mechanics》、Nielsen & Chuang《Quantum Computation and Quantum Information》。

- **多了什么（全仓库最扎实标杆书）**：氢原子四重讲法（波动力学 + 矩阵力学 + Dirac 相对论氢原子 + 库仑路径积分，[06](quantum-mechanics/docs/06-hydrogen-and-subshells.md)/[06s](quantum-mechanics/docs/06s-hydrogen-matrix-mechanics.md)/[06s2](quantum-mechanics/docs/06s2-dirac-hydrogen.md)/[06s3](quantum-mechanics/docs/06s3-coulomb-path-integral.md)）、相空间量子力学与 Wigner 函数（[03s2](quantum-mechanics/docs/03s2-phase-space-quantum-mechanics.md)）、显式关联波函数（[07s2](quantum-mechanics/docs/07s2-explicitly-correlated.md)）、二次量子化 C*-代数与 GNS 严格版（[09s2](quantum-mechanics/docs/09s2-second-quantization-rigor.md)）、Kubo 线性响应（[10](quantum-mechanics/docs/10-linear-response-kubo.md)）、Berry 相位（[13](quantum-mechanics/docs/13-adiabatic-berry-phase.md)）、量子信息与量子计算（[14s](quantum-mechanics/docs/14s-quantum-information.md)–[14s2](quantum-mechanics/docs/14s2-quantum-computing.md)）。
- **少了什么**：开放量子系统（Lindblad 主方程、退相干与量子轨迹）以及量子光学与精细原子分子光谱（Jaynes–Cummings 模型、腔 QED、冷原子、多电子原子/分子对称选律）。

---

### 3.5 [热力学与统计物理](thermal-physics/README.md)（23 篇）

*对标教材*：Pathria《Statistical Mechanics》、Kardar《Statistical Physics of Particles & Fields》、Callen《Thermodynamics》、朗道卷五《统计物理学》。

- **多了什么**：现代基础问题与前沿视角极为齐全——公理化热力学（[16](thermal-physics/docs/16-axiomatic-thermodynamics.md)）、本征态热化假说 ETH（[18](thermal-physics/docs/18-origin-of-equilibrium-eth.md)）、不可逆性与时间箭头（[19](thermal-physics/docs/19-irreversibility-arrow-of-time.md)）、信息热力学与 Landauer 原理（[20](thermal-physics/docs/20-information-thermodynamics.md)）。
- **少了什么**：Kardar Vol. 2 级别的定量场论重整化群（动量壳 RG、$\epsilon$-展开、$O(N)$ 模型与 Kosterlitz–Thouless 相变完整推导），以及随机动力学与非平衡统计深水区（Langevin / Fokker–Planck 方程、Jarzynski/Crooks 涨落定理、自旋玻璃与复本法 replica trick、KPZ 普适类）。

---

### 3.6 [量子场论与标准模型](qft-sm/README.md)（29 篇）

*对标教材*：Peskin & Schroeder《An Introduction to Quantum Field Theory》、Schwartz《QFT and the Standard Model》、Weinberg《The Quantum Theory of Fields》Vols. I–III。

- **多了什么**：传统 Peskin 完全不涉及的四大前沿板块——构造性 QFT 与 $\phi^4$ 平凡性（[04-08](qft-sm/docs/stage-04-qft-core/08-constructive-qft-triviality.md)）、格点场论（[04-09](qft-sm/docs/stage-04-qft-core/09-lattice-field-theory.md)）、现代散射振幅与旋量螺旋度 / $\mathcal{N}=4$ SYM（[第 7 阶段](qft-sm/docs/stage-07-amplitudes/01-spinor-helicity-parke-taylor.md)）、弯曲时空 QFT、算子代数、JT 引力与零锥代数量子引力（[第 9 阶段](qft-sm/docs/stage-09-algebraic-quantum-gravity/01-qft-curved-spacetime-semiclassical.md)）。
- **少了什么**：
  - **有效场论（EFT）系统方法**：算符匹配、幂次计数、手征微扰论 $\chi$PT、重夸克有效理论 HQET；
  - **高能 QCD 与对撞机微扰核心**：深度非弹性散射（DIS）、部分子分布函数（PDF）、DGLAP 演化方程、红外/共线发散与 KLN 定理；
  - **非微扰拓扑场论专题**：瞬子、't Hooft–Polyakov 磁单极子、QCD $\theta$-真空与强 CP / 轴子（Axion）；
  - **有限温量子场论**（Matsubara 虚时形式、电弱相变与重子生成）及完整的 **BRST 量子化**。

---

### 3.7 [凝聚态物理](condensed-matter/README.md)（30 篇）

*对标教材*：Ashcroft & Mermin《Solid State Physics》、Altland & Simons《Condensed Matter Field Theory》、Fradkin《Field Theories of Condensed Matter Physics》、Martin《Electronic Structure》、Szabo & Ostlund《Modern Quantum Chemistry》。

- **多了什么（罕见的“双轨制全书”）**：上半本（01–13）覆盖常规固体物理 + 分数量子霍尔与拓扑序（[11s](condensed-matter/docs/11s-fractional-quantum-hall.md)、[12s](condensed-matter/docs/12s-topological-order.md)）+ Luttinger 液体（[20s](condensed-matter/docs/20s-luttinger-liquid.md)）；下半本（14–23）完整配齐从头算量子化学与计算多体物理大全（FCI/ED、MP2/CCSD(T)、DFT、GW/DMFT、CASSCF、DMRG/张量网络、量子嵌入、QMC、半经验与机器学习势）。
- **少了什么**：
  - **无序与局域化**：Anderson 局域化标度理论、弱局域化、多体局域化（MBL）与随机矩阵；
  - **非平衡多体场论**：Keldysh 实时格林函数完整体系、Floquet 拓扑物态与介观输运散粒噪声；
  - **软凝聚态物理**：液晶、高分子、活性物质与拓扑缺陷弹性理论；
  - **非常规超导与量子磁性深水区**：铜基 $d$-波超导、Kitaev 蜂窝自旋液体、Kondo 晶格与重费米子。

---

### 3.8 [弦论、共形场论与扭量几何](string-twistor/README.md)（10 篇）

*对标教材*：Polchinski《String Theory》、Becker–Becker–Schwarz《String Theory and M-Theory》、Huggett & Tod / Mason & Skinner 扭量讲义。

- **多了什么**：把传统弦论课本极少并置的 Penrose 扭量空间、Ward 对应、非线性引力子、扭量弦与天球全息（[03](string-twistor/docs/03-twistor-space-penrose-transform.md)–[05](string-twistor/docs/05-twistor-strings-amplitudes-celestial.md)）和顶点算子代数与魔群月光 Borcherds 证明（[01s](string-twistor/docs/01s-vertex-operator-algebras-monstrous-moonshine.md)）收进同一本书，与数学线严丝合缝。
- **少了什么**：受限于 10 篇精炼体量，尚缺世界面微扰弦的硬计算（$bc/\beta\gamma$ 鬼场 BRST 上同调、Veneziano / Virasoro–Shapiro 振幅显式积分、1-圈模不变配分函数）、10D/11D 超引力显式作用量与黑膜解、以及 AdS/CFT 定量字典（GKPW 公式、Witten 图、Ryu–Takayanagi 全息纠缠熵与黑洞信息悖论岛公式）。

---

### 3.9 物理书库层面的四块宏观留白

对标典型物理系研究生院完整课表，核心理论主干已达约 85% 以上，空白主要在四块偏宏观、现象与应用的领域：

1. **宇宙学与天体物理**：FRW 宇宙学、暴胀、CMB、引力波天文学、恒星演化与致密星。
2. **流体力学、连续介质与非线性物理**：Euler / Navier–Stokes 方程、湍流统计、弹性力学、孤子与斑图形成。
3. **原子分子物理与量子光学（AMO）**：光-物质相互作用、激光、冷原子与光晶格、开放量子系统 Lindblad 理论。
4. **原子核物理与高能对撞机唯象**：核壳层/集体模型、重离子碰撞、对撞机统计与实验方法。

---

## 4. 两线互补格局与后续演进方向

把数学线与物理线的“多与少”叠在一起，可以看到一种非常自然的互补格局：

- **物理线地基极厚、前沿分支完备**，主要缺口是天体/宇宙学与流体/非线性；
- **数学线顶层极高（数论与代数几何已入博士前沿）**，主要缺口是泛函/PDE/概率以及部分经典代数几何/代数拓扑底座。

随着 John Baez *Post-Millennium Problems* 系列继续推进至后半程（对应原千禧年难题中的 **Navier–Stokes**、**Yang–Mills 质量间隙**、**P vs NP** 与 **庞加莱/高维流形拓扑**），以下几个高杠杆补强方向会自然把两线的空白一并填平：

1. **拉起[分析与偏微分方程](analysis-pde/README.md)**：补齐 Banach 泛函三大定理、无界自伴算子谱定理、分布与调和分析、Sobolev 空间与椭圆/发展型非线性 PDE，同时在[理论力学](classical-mechanics/README.md)补上流体力学章，对接 Navier–Stokes 与构造性 Yang–Mills。
2. **补强[广义相对论](general-relativity/README.md)现象学翼**：增补 Kerr 旋转黑洞、线性化引力波与 FRW 现代宇宙学三章，使 GR 书既能通向代数量子引力，又具备完整研究生 GR 教材拼图。
3. **按需增补数学公共基础设施**：在[抽象代数](abstract-algebra/README.md)补同调代数（$\operatorname{Ext}/\operatorname{Tor}$、导出函子）与半单李代数根系，在[拓扑学](topology/README.md)补 CW/Mayer–Vietoris/高阶同伦与谱序列，在[代数几何](algebraic-geometry/README.md)补概形态射性质与除子/Riemann–Roch 代数证明。
