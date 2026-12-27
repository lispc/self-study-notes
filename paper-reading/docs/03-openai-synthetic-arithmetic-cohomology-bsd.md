# 综合算术上同调与强 BSD 猜想证明路线拆解：OpenAI (2026) 八篇系列导读

> **路线图位置**：论文阅读 · 第 3 篇（对应 OpenAI Math 2026 年 12 月 25 日发布 Family 387 八篇预印本，衔接 12 月 19 日 Family 386 的 BSD 秩与 $\text{Ш}$ 有限性结果）
> **前置知识**：数论与自守形式 [第 4 章](../../number-theory/docs/04-number-fields-and-dedekind-zeta.md)、[第 5 章](../../number-theory/docs/05-galois-representations-artin-l-functions.md)、[第 5s 章](../../number-theory/docs/05s-galois-cohomology-selmer-euler-systems.md)、[第 6 章](../../number-theory/docs/06-p-adic-numbers-adeles-tate-thesis.md)、[第 7 章](../../number-theory/docs/07-modular-forms-and-modularity.md)、[第 10 章](../../number-theory/docs/10-elliptic-curves-bsd-conjecture.md)、[第 11 章](../../number-theory/docs/11-bloch-kato-tamagawa-number-conjecture.md)、[第 17 章](../../number-theory/docs/17-dedekind-domains-ramification-local-fields.md)、[第 22 章](../../number-theory/docs/22-elliptic-curves-arithmetic-advanced.md)、[第 23 章](../../number-theory/docs/23-p-adic-l-functions-iwasawa-theory.md)；代数几何 [第 2 章](../../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md)、[第 3 章](../../algebraic-geometry/docs/03-schemes-and-functor-of-points.md)、[第 4 章](../../algebraic-geometry/docs/04-point-counting-hasse-weil-zeta.md)、[第 5 章](../../algebraic-geometry/docs/05-weil-conjectures.md)、[第 6 章](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)、[第 7 章](../../algebraic-geometry/docs/07-grothendieck-motives.md)、[第 8 章](../../algebraic-geometry/docs/08-motivic-cohomology-beilinson-conjectures.md)、[第 9 章](../../algebraic-geometry/docs/09-complex-manifolds-sheaves-cohomology.md)；抽象代数 [第 5 章](../../abstract-algebra/docs/05-galois-theory.md)、[第 6 章](../../abstract-algebra/docs/06-group-representations.md)、[第 7 章](../../abstract-algebra/docs/07-modules-tensors-categories.md)；拓扑学 [第 3 章](../../topology/docs/03-homology-and-cohomology.md)；分析与 PDE [第 4 章](../../analysis-pde/docs/04-advanced-complex-analysis-tools.md)。
> **学习目标**：能讲清为何传统 Euler 系统路线卡在秩 $r \ge 2$ 以及“$\overline{\operatorname{Spec}\mathbb{Z}} \times_{\mathbb{F}_1} \overline{\operatorname{Spec}\mathbb{Z}}$ 不存在”的历史困境；掌握综合算术上同调的多轴系统 $\mathfrak{Z}_I$、算术扭转 $D$、单轴长度与宽度的定义及双轴算术 Riemann–Roch 公式；能沿着“Artin 正插值 → 综合算术上同调 I–IV → $\mathbb{Q}$ 与一般数域强 BSD → 等变 BSD”复述整套八篇预印本的逻辑拼图；能清晰区分“经典算术几何底座”与“该系列的新构造”。

---

## 1. 一句话总结

**这套八篇预印本绕开了 Euler 系统的秩瓶颈和“先造出 $\mathbb{F}_1$ 上算术曲面”的历史难题，直接构造出模拟 $(\overline{\operatorname{Spec}\mathbb{Z}})^{\times_{\mathbb{F}_1} \lvert I\rvert}$ 的函子化复形 $R\Gamma_{\mathrm{arith}}(\mathfrak{Z}_I, D)$（综合算术上同调）并证明其算术 Riemann–Roch 公式；随后围绕同一个依赖复变量 $s$ 的综合算术复形族，在代数侧通过 Laurent 展开接通 Galois 上同调、整 Selmer 复形、实周期 $\Omega$ 与 Néron–Tate 调节子 $R_A$ 得到“算术体积”，在解析侧用增删素点极点对应增删 Euler 因子算出 $\log\lvert L(A/K, s)\rvert$，再借助跨素点 Lie 坐标全局同构的乘积公式消去同源轨道残留常数、借助 Frobenius 迹平滑和的平方根抵消界锁定 $s \gt 1$ 实轴正性，从而给出数域上全体阿贝尔簇强 BSD 猜想与等变 BSD 秩猜想的完整证明框架。**

---

## 2. 背景声明与核心问题

### 2.1 客观背景说明

2026 年 12 月 25 日，OpenAI 在公开仓库 `openai/math` 中发布了编号为 Family 387 的八篇系列预印本，总题为 *The Birch and Swinnerton-Dyer conjecture for abelian varieties over number fields*。该系列紧承一周前（2026 年 12 月 19 日，Family 386）发布的关于 $\mathbb{Q}$ 上椭圆曲线 BSD 秩猜想与数域上阿贝尔簇 Tate–Shafarevich 群 $\text{Ш}$ 有限性的结果，进一步把结论推进到任意数域上所有阿贝尔簇的强 BSD 精确首项系数公式以及等变 BSD 秩猜想。

需要客观说明的是，OpenAI 在仓库说明中明确将这些文稿定位为**原始研究数据（raw research data）**，而非已经过传统学术同行评议与编辑打磨的定稿论文。本导读不作结论背书，也不复制论文中的长篇技术推导，而是抽取这套体系的核心数学语言——尤其是“综合算术上同调（synthetic arithmetic cohomology）”——并按仓库知识地图将其论证链条拆解出来，供读者研读原文时按图索骥。

### 2.2 问题：强 BSD 猜想卡在哪里？

设 $K$ 是数域，$A/K$ 是阿贝尔簇，$A^\vee/K$ 是其对偶阿贝尔簇，记 Mordell–Weil 秩为 $r = \operatorname{rank} A(K)$。按该系列采用的不含 $\Gamma$ 因子、保留全部有限素点 Euler 因子的 Tate 约定（见[数论第 10 章](../../number-theory/docs/10-elliptic-curves-bsd-conjecture.md)与[第 11 章](../../number-theory/docs/11-bloch-kato-tamagawa-number-conjecture.md)），Hasse–Weil $L$-函数在绝对收敛半平面 $\mathrm{Re}(s) \gt 3/2$ 上定义为

$$L(A/K, s) = \prod_{v \nmid \infty} \det\!\left(1 - q_v^{-s} F_v \;\middle\vert\; H^1_{\mathrm{\acute{e}t}}(A_{\overline{K}}, \mathbb{Q}_\ell)^{I_v}\right)^{-1},$$

其中 $q_v$ 为剩域大小，$I_v$ 为惯性群，$F_v$ 为几何 Frobenius，$\ell \nmid q_v$。令 $z = s - 1$，强 BSD 猜想预言 $L(A/K, s)$ 可延拓到 $s = 1$ 且

$$L(A/K, 1 + z) \sim \mathcal{B}(A/K)\, z^r \qquad (z \to 0),$$

其中精确首项系数（算术常数）为

$$\mathcal{B}(A/K) = \frac{\Omega(A)\, R_A\, \#\text{Ш}(A/K)}{\#A(K)_{\mathrm{tors}}\cdot \#A^\vee(K)_{\mathrm{tors}}} \prod_v c_v(A).$$

这里 $\Omega(A)$ 是全部实/复阿基米德分量的 Néron 体积，$R_A$ 是对偶高度配对在模挠整基上的绝对行列式（调节子，秩 $0$ 时约定为 $1$），$c_v(A)$ 是有限素点 $v$ 处的 Tamagawa 数。

历史上，强 BSD 猜想长期被三大痛点卡死：

**1. 秩瓶颈**：过去四十年的主流路线依赖 Heegner 点、Euler 系统与岩泽主猜想（见[数论第 5s 章](../../number-theory/docs/05s-galois-cohomology-selmer-euler-systems.md)与[第 23 章](../../number-theory/docs/23-p-adic-l-functions-iwasawa-theory.md)），在解析秩 $r \le 1$ 取得了辉煌成果（Gross–Zagier、Kolyvagin、Kato、Skinner–Urban），却长期无法跨越 $r \ge 2$ 的障碍。

**2. 一般数域上的解析延拓缺失**：在 $\mathbb{Q}$ 上，模性定理（见[数论第 7 章](../../number-theory/docs/07-modular-forms-and-modularity.md)）保证椭圆曲线 $L(E, s)$ 为整函数；但对一般数域上的任意阿贝尔簇 $A/K$，甚至连把 Euler 乘积解析延拓到 $s = 1$ 本身都是悬而未决的难题。

**3. 精确首项系数对单个 Euler 因子极其敏感**：仅知道零点阶（秩）远不足以控制 $\mathcal{B}(A/K)$。以 $\mathbb{Q}$ 上椭圆曲线 $E$ 在一个好约化素数 $p$ 处为例，若在 Euler 乘积中漏掉该素数的局部因子，零点阶 $r$ 丝毫不变，但首项系数会被乘以

$$1 - \frac{a_p}{p} + \frac{1}{p} = \frac{\#E(\mathbb{F}_p)}{p}, \qquad a_p = p + 1 - \#E(\mathbb{F}_p).$$

因此，任何想直接击穿强 BSD 的工具，必须同时对**局部有限素点处的精细整性信息**与**阿基米德周期/调节子**有精确的定量账本。

---

## 3. 核心想法：综合算术上同调是什么？

### 3.1 从曲线乘积曲面到“不存在的算术曲面”

在函数域几何中（见[代数几何第 4 章](../../algebraic-geometry/docs/04-point-counting-hasse-weil-zeta.md)与[第 5 章](../../algebraic-geometry/docs/05-weil-conjectures.md)），有限域 $k$ 上光滑射影曲线 $C$ 的种种深刻算术性质，都得益于我们可以把 $C$ 和自身做乘积，得到一张**二维曲面** $S = C \times_k C$，在曲面上做相交理论与层上同调。

在数域算术中，把 $\operatorname{Spec}\mathbb{Z}$ 补上无穷远素点记作 $\overline{\operatorname{Spec}\mathbb{Z}}$（Deninger 与 Arakelov 几何的类比）。几十年来，算术几何学家一直梦想存在一张类似的“算术曲面”

$$\overline{\operatorname{Spec}\mathbb{Z}} \times_{\mathbb{F}_1} \overline{\operatorname{Spec}\mathbb{Z}},$$

但“一元域” $\mathbb{F}_1$ 上的真正几何纤维积至今无人能建出来。

“综合（synthetic）”的核心哲学就是：**不去硬造这张不存在的曲面，而是直接思考假如它存在、投影到单条 $\operatorname{Spec}\mathbb{Z}$ 上会给出什么代数数据，然后直接把这套代数数据造出来。**

这一哲学在曲线玩具模型 $S = C \times C$ 上非常直观。设 $f_1, f_2 \colon C \to C$ 的图 $\Gamma_1, \Gamma_2$ 横截相交，将图写成 $(f_i(y), y)$ 并投影到第二因子。对第一因子上非常丰沛的线丛 $L$ 做截面求值，在第二因子上得到向量丛映射

$$H^0(C, L) \otimes \mathcal{O}_C \longrightarrow f_1^* L \oplus f_2^* L.$$

在 $f_1(y) \ne f_2(y)$ 的纤维上可以独立指定两个值；而在交点 $y_0$（满足 $f_1(y_0) = f_2(y_0)$）处两个求值被迫一致，余核长度恰为 $1$。因此该余核的总长度就等于曲面上的相交数 $\Gamma_1 \cdot \Gamma_2$。在算术侧，“两条图相交”就对应着两个求值在模素数 $p$ 意义下发生同余！

若改用全局截面复形的欧拉示性数 $\chi(D) = \chi(S, \mathcal{O}_S(D))$，则由 Koszul 分解得到 Serre 相交公式：

$$\Gamma_1 \cdot \Gamma_2 = \chi(D) - \chi(D - \Gamma_1) - \chi(D - \Gamma_2) + \chi(D - \Gamma_1 - \Gamma_2).$$

在算相交数（12 月 19 日的“综合算术相交理论”，用于证 BSD 秩）时，可以把除子 $D$ 取到非常丰沛，让四个欧拉示性数全退化成 $H^0$ 维数。**但要证强 BSD 的精确首项系数，这一招立刻失效**：我们必须知道哪些局部展开能来自带**指定极点界**的整体截面，而这一障碍恰恰住在**第一上同调 $H^1$** 里——不能把 $D$ 拧大来消去 $H^1$，因为一拧大就改变了原问题。因此，必须把相交理论升级成对除子 $D$ 函子化的完整上同调复形——这就是 **Synthetic arithmetic cohomology（综合算术上同调）**。

### 3.2 多轴系统 $\mathfrak{Z}_I$、算术扭转 $D$ 与单轴“长度”的定义

对照曲线的 $n$ 重乘积 $C^I$ 上的 $R\Gamma(C^I, \mathcal{O}_{C^I}(D))$，作者给出一套直接定义在算术上的类比物（见 SAC-I）：

**1. 多轴系统 $\mathfrak{Z}_I$**：取一个有限非空全序指标集 $I$，每个元素代表函数的一个“变量”或一条“算术坐标轴”。用一套图卡与限制映射的系统 $\mathfrak{Z}_I$ 替代那张假想中的 $\lvert I\rvert$ 重乘积 $(\overline{\operatorname{Spec}\mathbb{Z}})^{\times_{\mathbb{F}_1} \lvert I\rvert}$。

**2. 算术扭转（arithmetic twist）$D$**：在曲线曲面 $C \times C$ 上，典型的除子形如

$$D = a(\{x\} \times C) + b(C \times \{y\}) - e\Delta,$$

表示沿两条纤维分别允许不超过 $a, b$ 阶的极点，沿对角线 $\Delta$ 强制至少 $e$ 阶为零。算术上的对应物是一对数据 $D = \bigl((B_i)_{i\in I},\, (p_{ij})_{i \lt j}\bigr)$：每个单轴（顶点）$i \in I$ 挂一个极点界 $B_i$；每对轴（边）$i \lt j$ 挂一个沿对角线平移的有符号重数 $p_{ij}$（取负值 $-p$ 就强制 $p \ge 0$ 阶消没）。这等价于一张顶点标极点界、边标对角重数的带权完全图。

**3. 函子化复形与上同调**：当逐分量满足 $D \le D'$（例如加大某条轴的极点界）时，存在函子态射

$$R\Gamma_{\mathrm{arith}}(\mathfrak{Z}_I, D) \longrightarrow R\Gamma_{\mathrm{arith}}(\mathfrak{Z}_I, D') \qquad (D \le D').$$

其上同调记作 $H^j_{\mathrm{arith}}(\mathfrak{Z}_I, D) = H^j\bigl(R\Gamma_{\mathrm{arith}}(\mathfrak{Z}_I, D)\bigr)$，特别把 $H^0_{\mathrm{arith}}$ 称为**综合算术截面** $\Gamma_{\mathrm{arith}}(\mathfrak{Z}_I, D)$。这些对象落在某个 $\mathbb{Q}$-线性阿贝尔张量范畴 $\mathcal{C}$ 中（见[抽象代数第 7 章](../../abstract-algebra/docs/07-modules-tensors-categories.md)与[拓扑学第 3 章](../../topology/docs/03-homology-and-cohomology.md)），仅在 $0 \le j \le \lvert I\rvert$ 范围内非零。欧拉示性数用实值加性**长度（length）** $\ell$ 替代整数维数：

$$\chi(D) = \sum_{j=0}^{\lvert I\rvert} (-1)^j \ell H^j_{\mathrm{arith}}(D).$$

**4. 单轴长度的直观例子（与 Connes–Consani 理论的本质区别）**：在单轴（$\lvert I\rvert = 1$）上取 Arakelov 除子 $B = A[\infty] - s[\ell]$，其中 $\ell$ 为素数，$A \in \mathbb{R}$，$s \ge 0$。在尺度 $N$ 下，同时满足阿基米德界 $\lvert n\rvert \le e^{NA}$ 与 $\ell$-进界 $\lvert n\rvert_\ell \le e^{-Ns}$（即 $\ell^r \mid n$，$r = \lceil Ns / \log \ell\rceil$）的整数个数为 $1 + 2\lfloor e^{NA}/\ell^r\rfloor$。取归一化对数极限，就得到单轴综合算术截面的长度：

$$\ell\Gamma_{\mathrm{arith}}(B) = \lim_{N \to \infty} \frac{1}{N}\log\!\left(1 + 2\left\lfloor \frac{e^{NA}}{\ell^{\lceil Ns/\log \ell\rceil}} \right\rfloor\right) = \max(A - s, 0).$$

这里 $A - s$ 称为 $B$ 的**宽度（width）**。对照 Connes–Consani 在绝对代数中用 $\Gamma$-空间定义的绝对上同调：当 $B = 0$ 时，Connes–Consani 得到维数 $1$（因为 $1$ 能生成 $\{-1, 0, 1\}$）；而综合算术上同调里每个尺度 $N$ 的计数恒为 $3$，归一化对数极限严格为 $0$。这种“渐近体积/熵”式的长度归一化，正是后续能够把 $H^1$ 长度直接对接到 Artin 零点平方和与 $\log\lvert L(A,s)\rvert$ 的关键。

### 3.3 综合算术 Riemann–Roch 公式与零点反推

先看曲线玩具模型：设 $C$ 的亏格为 $g$，在 $C \times C$ 上取 $D = a(\{x\}\times C) + b(C\times\{y\}) - \Delta$。把 $\mathcal{O}(D)$ 沿对角线 $\Delta$ 做短正合列限制，由曲线上的 Riemann–Roch 定理直接算得

$$\chi(C \times C, \mathcal{O}(D)) = (a + 1 - g)(b + 1 - g) - (a + b + 1 - g) = (a - g)(b - g) - g.$$

若把 $\Delta$ 替换为双次数同样为 $(1,1)$ 的“竖纤维 + 横纤维” $V + H$，则欧拉示性数变成 $(a-g)(b-g)$——两者正好相差 $g$！如果用 $\alpha$ 遍历 $C$ 的 zeta 函数分子的 $2g$ 个零点（计重数），就能把这个亏格差写成极其富有启发性的形式：

$$\chi(C \times C, \mathcal{O}(D)) = (a - g)(b - g) - \frac{1}{2}\sum_\alpha 1.$$

现在看算术双轴（$\lvert I\rvert = 2$）的情形。在两轴的实坐标 $(t_1, t_2)$ 上，沿着对角线的平移直线 $t_1 - t_2 = t$ 施加光滑、非负、紧支的消没重数函数 $p(t)$，记扭转为 $D = (a[\infty], b[\infty]; -p)$，并定义 $p$ 的 Laplace–Fourier 变换

$$P(s) = \int_{\mathbb{R}} p(t) e^{st}\,dt.$$

由于沿平移 $t$ 的两个单位消没在两轴上相差因子 $e^t$，第一轴与第二轴被扣除的总消没量分别是 $P(0) = \int p(t)\,dt$ 与 $P(1) = \int e^t p(t)\,dt$。SAC-I 的核心定理（**双轴综合算术 Riemann–Roch**）断言：

$$\chi(D) = \bigl(a - P(0)\bigr)\bigl(b - P(1)\bigr) - \frac{1}{2}\sum_\rho \lvert P(\rho)\rvert^2,$$

其中 $\rho$ 遍历 Riemann $\zeta(s)$ 的全部非平凡零点（计重数；在有限 Galois 扩张层上，则推广为遍历各不可约 Artin $L$-函数的非平凡零点）。修正项 $\frac{1}{2}\sum_\rho \lvert P(\rho)\rvert^2$ 称为对角线重数的**能量（energy）**——曲线模型中每个零点的权重 $1$，在算术模型中精准变成了 $\lvert P(\rho)\rvert^2$！

这一公式立刻附带一个漂亮的**零点探测器**：只需取 $a = P(0)$ 让乘积项归零，此时对任意 $b$ 都有 $H^0_{\mathrm{arith}}(D) = H^2_{\mathrm{arith}}(D) = 0$，于是全部零点能量完全落在第一上同调中：

$$\ell H^1_{\mathrm{arith}}(D) = \frac{1}{2}\sum_\rho \lvert P(\rho)\rvert^2.$$

更妙的是，在不知道零点位置的前提下，只需把 $p(t)$ 换成双平移组合 $p_u(t) = p(t) + e^{-u/2} p(t - u)$ 并相应调整 $a$，在临界线点 $\rho = 1/2 + i\gamma$ 处 $\lvert P(\rho)\rvert^2$ 就会被乘上调制因子 $4\cos^2(\gamma u / 2)$（见文末自检题 3）。在有限 Galois 层上遍历一系列预先写死的测试除子，所得 $H^1$ 长度序列就能完整反推出每个完备不可约 Artin $L$-函数的全部零点与重数。

至于**多轴情形（$\lvert I\rvert \ge 3$）**：构造一张对称矩阵，对角线上放各轴调整后的极点宽度，非对角线 $(i,j)$ 处放配对能量的平方根。只要所有正能量边组成的图是一个森林（无圈），该对称矩阵的行列式就恰好等于多轴欧拉示性数 $\chi(D)$。

### 3.4 核心战略图：同一复形族的双侧对数行列式

将上述构造用于强 BSD 时，作者针对阿贝尔簇（先是 $\mathbb{Q}$ 上椭圆曲线 $E$，再推广到数域 $K$ 上任意阿贝尔簇 $A$），利用**改变除子 $D$ 在 $H^1_{\mathrm{arith}}$ 上诱导的态射**作为微分，拼出了一族依赖复参数 $s$ 的**综合算术复形**。整套证明的顶层策略可以凝练为从两条完全不同的道路去计算同一个复形族的对数行列式：

| 对比维度 | 代数侧（SAC-II & SAC-III） | 解析侧（SAC-IV & 数域强 BSD 主论文） |
| :--- | :--- | :--- |
| 核心操作 | 局部 Laurent 展开 + 环面扩张积分 | 指定局部极点条件（删增 Euler 因子） |
| 捕获对象 | Galois 上同调、整 Selmer 复形、$\Omega(A)$、$R_A$、$\text{Ш}$ | 绝对收敛区的 $\log\lvert L(A/K, s)\rvert$ 与解析延拓 |
| 中心值（$s \to 1$）产出 | 算术体积 $\log \mathcal{B}(A/K)$ | $r \log\lvert s - 1\rvert + \log\lvert L^*(A/K)\rvert$ |
| 锁定精确等式 | 跨素点 Lie 坐标全局同构 + 乘积公式消去残留常数 | Frobenius 迹平滑和界 $O(X^{1/2+\varepsilon})$ 定出正号 |

---

## 4. 八篇论文的论证链全景拆解

### 4.1 Family 387 八篇预印本总览

| 序号 | 英文短名（均系 2026-12-25 版） | 核心产出 | 主要上游 | 仓库对应前置章 |
| :---: | :--- | :--- | :--- | :--- |
| 1 | *Artin holomorphy and positive interpolation* | 有限像 Artin 全纯与 RH；正插值定理 | 经典显式公式 | [数论 05](../../number-theory/docs/05-galois-representations-artin-l-functions.md)、[分析 04](../../analysis-pde/docs/04-advanced-complex-analysis-tools.md) |
| 2 | *Synthetic arithmetic cohomology I* | 构造 $R\Gamma_{\mathrm{arith}}(\mathfrak{Z}_I, D)$ 与算术 Riemann–Roch | 论文 1 | [抽代 07](../../abstract-algebra/docs/07-modules-tensors-categories.md)、[拓扑 03](../../topology/docs/03-homology-and-cohomology.md)、[代几 04](../../algebraic-geometry/docs/04-point-counting-hasse-weil-zeta.md) |
| 3 | *Synthetic arithmetic cohomology II* | Laurent 展开比较 Galois 上同调与 Selmer 复形 | 论文 2、$\text{Ш}$ 有限性 | [数论 05s](../../number-theory/docs/05s-galois-cohomology-selmer-euler-systems.md)、[数论 22](../../number-theory/docs/22-elliptic-curves-arithmetic-advanced.md) |
| 4 | *Synthetic arithmetic cohomology III* | 周期/高度统一矩阵；几何同源 BSD 体积比公式 | 论文 3 | [数论 10](../../number-theory/docs/10-elliptic-curves-bsd-conjecture.md)、[代几 02](../../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md)、[代几 09](../../algebraic-geometry/docs/09-complex-manifolds-sheaves-cohomology.md) |
| 5 | *Strong BSD for elliptic curves over $\mathbb{Q}$* | $\mathbb{Q}$ 上全体椭圆曲线强 BSD；$L(E,m)$ 代数无关性 | 论文 4、低余秩 BSD | [数论 07](../../number-theory/docs/07-modular-forms-and-modularity.md)、[数论 10](../../number-theory/docs/10-elliptic-curves-bsd-conjecture.md) |
| 6 | *Synthetic arithmetic cohomology IV* | 一般 $A/K$ 延拓、秩与 $\lvert L^*(A/K)\rvert = \mathcal{B}(A/K)$ | 论文 4、乘积公式 | [数论 06](../../number-theory/docs/06-p-adic-numbers-adeles-tate-thesis.md)、[数论 17](../../number-theory/docs/17-dedekind-domains-ramification-local-fields.md)、[代几 06](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md) |
| 7 | *BSD for abelian varieties over number fields* | 实轴 $s \gt 1$ 单值全纯与 $L^*(A/K) \gt 0$，完成强 BSD | 论文 6 | [数论 10](../../number-theory/docs/10-elliptic-curves-bsd-conjecture.md)、[数论 11](../../number-theory/docs/11-bloch-kato-tamagawa-number-conjecture.md) |
| 8 | *Artin twists and equivariant BSD* | 扭转秩猜想、$\text{Ш}$ 群实现、Kato 主猜想（$p\ne 2$） | 论文 7 | [抽代 06](../../abstract-algebra/docs/06-group-representations.md)、[数论 23](../../number-theory/docs/23-p-adic-l-functions-iwasawa-theory.md) |

### 4.2 逐站拆解论证链（六站主线）

#### 第 1 站：Artin 全纯性与正插值（论文 1）

对有限 Galois 扩张 $K/\mathbb{Q}$（群 $G$），经典的 Artin 分解给出

$$\zeta_K(s) = \prod_{\rho \in \widehat{G}} L_{\mathbb{Q}}(s, \rho)^{d_\rho}, \qquad d_\rho = \dim \rho,$$

其中 $\widehat{G}$ 遍历 $G$ 的不可约复表示（见[抽象代数第 6 章](../../abstract-algebra/docs/06-group-representations.md)与[数论第 5 章](../../number-theory/docs/05-galois-representations-artin-l-functions.md)）。单一的 Dedekind zeta 零点只给出各因子阶数的一个关系，甚至一个因子的极点可能被其他因子的零点掩盖。

论文 1 首先给出任意数域上有限像 Galois 表示 $V$（记 $a = \dim V^{G_F}$）的 Artin 全纯猜想与 RH 的另一条证明：$\bigl[s(s-1)\bigr]^a \Lambda_F(s, V)$ 为整函数，在 $0, 1$ 非零，且所有零点位于 $\mathrm{Re}(s) = 1/2$ 上。

但对后续系列真正不可或缺的是论文 1 的**正插值定理（positive interpolation）**：给定实值紧支光滑函数 $h \in C_c^\infty(\mathbb{R} \times G)$ 与一条闭半直线 $I$，可构造支撑在 $I \times G$ 上的**非负**光滑函数 $P$（且 $P$ 及其各阶导数的指数衰减率均可任意指定），使得对 $G$ 的每个不可约表示及其完备 Artin $L$-函数的每个 $m$ 重零点，$P$ 与 $h$ 的对应 Fourier 矩阵直到 $m - 1$ 阶导数完全一致。

- **前置依赖**：Fourier/Mellin 变换、Artin $L$-函数显式公式、复分析整函数工具（[分析第 4 章](../../analysis-pde/docs/04-advanced-complex-analysis-tools.md)）。
- **新东西**：非负 + 单侧半直线支撑 + 任意高阶指数衰减 + 同步匹配全部不可约 Artin 零点重数，这正是 SAC-I 构造对角扭转并严格证明算术 Riemann–Roch 的分析发动机。

#### 第 2 站：综合算术上同调与 Riemann–Roch（论文 2 / SAC-I）

论文 2 把第 3 节详细拆解的多轴系统 $\mathfrak{Z}_I$、算术扭转 $D$、长度 $\ell$ 以及复形 $R\Gamma_{\mathrm{arith}}(\mathfrak{Z}_I, D)$ 严格构造出来，并证明双轴与森林型多轴的算术 Riemann–Roch 定理。它为后续所有篇章提供两项基础设施：一是函子化的上同调复形与欧拉示性数公式，二是随除子 $D$ 变化而在 $H^1_{\mathrm{arith}}$ 上诱导的态射（用于组装依赖 $s$ 的复形微分）。

- **前置依赖**：阿贝尔张量范畴（[抽象代数第 7 章](../../abstract-algebra/docs/07-modules-tensors-categories.md)）、上同调代数（[拓扑学第 3 章](../../topology/docs/03-homology-and-cohomology.md)）、曲线上 Serre 相交理论与 Riemann–Roch。
- **新东西**：整套 $R\Gamma_{\mathrm{arith}}(\mathfrak{Z}_I, D)$、归一化对数长度 $\ell$ 以及无预先零点知识的 $H^1$ 零点探测序列。

#### 第 3 站：与 Galois 上同调及整 Selmer 复形的比较（论文 3 / SAC-II）

论文 3 是把“综合算术上同调”从解析零点工具真正变身为**算术 BSD 工具**的关键转折点。设 $k$ 为数域，$S$ 为包含 $2$、$\infty$ 及 $k$ 中分歧素点的有限素点集，$M$ 为阶仅含 $S$ 中素数的有限连续 $G_{k,S}$-模（例如取 $M = A[p^m]$，此时把 $p$ 与坏约化素点并入 $S$）。经典的紧支 Galois 上链复形定义为局部化映射的同伦纤维：

$$C_c(k, S; M) = \operatorname{fib}\!\left[C^\bullet(G_{k,S}, M) \longrightarrow \bigoplus_{w \mid S} C^\bullet(G_{k_w}, M)\right].$$

SAC-II 的核心发现是：**在双变量综合算术截面复形上做局部 Laurent 展开（使用辅助有限系数与每个系数素数对应的一层有限分圆扩张），在图表导出范畴的意义下恰好同构还原出从整体到局部的 Galois 局部化映射！**

而阿贝尔簇 $A/k$ 的 $p^m$-Selmer 群（见[数论第 5s 章](../../number-theory/docs/05s-galois-cohomology-selmer-euler-systems.md)与[第 22 章](../../number-theory/docs/22-elliptic-curves-arithmetic-advanced.md)），要求 $H^1(k, A[p^m])$ 中的类在每个素点 $w$ 处都落在局部 Kummer 映射

$$A(k_w) / p^m A(k_w) \longrightarrow H^1(k_w, A[p^m])$$

的像中。为了把这一条件写进综合算术上同调，作者巧妙地把 $A[p^m]$ 嵌入一个**更大的局部 Galois 模**中，使得**恰好只有落在 Kummer 像中的类在换系数后变为零**！于是抽象的 Selmer 局部条件瞬间翻译成了一个纯粹可计算的“Laurent 展开换系数后成为上边缘”的条件。

作为副产品，SAC-II 还得到两个漂亮结果：一是**有限证书判定**——检查一组给定点 $P_1, \dots, P_r \in A(k)$ 是否张成 $A(k) \otimes_{\mathbb{Z}} \mathbb{Q}$，只需在相邻两层 $p^m$ 处比较 Selmer 群模去这些点的 Kummer 类之后的商群阶是否相等（由 $\text{Ш}$ 有限性保证真张成集迟早通过检验）；二是局部行列式的**乘积公式**，其缺损恰好等于对应锥上同调长度的交错和。

- **前置依赖**：连续 Galois 上同调、Kummer 序列、Selmer 群、$\text{Ш}$ 有限性（Family 386）。
- **新东西**：Laurent 展开到 Galois 局部化图的导出比较、编码 Kummer 像的局部扩模技巧、带锥上同调缺损项的局部行列式乘积公式。

#### 第 4 站：周期、高度、调节子与 $\mathbb{Q}$ 上强 BSD（论文 4 / SAC-III & 论文 5）

经典的 Cassels–Tate 定理告诉我们，如果两个阿贝尔簇在**基域** $\mathbb{Q}$ 上同源，那么它们的 BSD 算术常数 $\mathcal{B}$ 同步变化（因为基域同源会把有理点映到有理点，核与余核有限）。但如果两个阿贝尔簇只在**代数闭包** $\overline{\mathbb{Q}}$ 上同源（几何同源），这一机制彻底崩溃——几何同源甚至不一定把有理点映到有理点！

SAC-III 开篇举了一个极具视觉冲击力的例子：取导子 $389$ 的秩 $2$ 椭圆曲线

$$E\colon y^2 + y = x^3 + x^2 - 2x,$$

以及它按 $-2$ 扭转的秩 $0$ 曲线 $E_0$ 和按 $-1$ 扭转的秩 $1$ 曲线 $E_1$。两张阿贝尔曲面

$$E \times E_0 \qquad \text{与} \qquad E_1 \times E_1$$

在 $\overline{\mathbb{Q}}$ 上彼此同构、Mordell–Weil 秩均为 $2$，但在 $\mathbb{Q}$ 上彼此之间**只有零同态**！前者的调节子是 $E$ 上一个 $2\times 2$ 高度矩阵的行列式，后者的调节子是 $E_1$ 上单个高度的平方。

SAC-III 的破局手法极为优雅：把每个阿贝尔簇**用一个分裂环面做扩张**（semi-abelian 扩张），在这个扩张空间上，同时沿着**闭路（loops）**和**通向有理点的路径（paths to rational points）**做积分！由此拼出一张神奇的矩阵：

- 在**阿基米德位**：这张矩阵把实 Néron 周期 $\Omega(A)$ 和与对偶簇的 Néron–Tate 高度配对（从而调节子 $R_A$）**统一记录在一起**；
- 在**每个有限素点 $p$ 处**：同一组闭路与路径恰好充当计算严格 Selmer 复形整行列式所需的有理基！

借助 SAC-II 的整 Selmer 比较，SAC-III 证明了一个通用的**行列式体积比公式**：对任意两个秩相同、在 $\overline{\mathbb{Q}}$ 上同源的阿贝尔簇 $A_1, A_2 / \mathbb{Q}$，精确算出 $\mathcal{B}(A_1/\mathbb{Q}) / \mathcal{B}(A_2/\mathbb{Q})$。

紧接着，**论文 5** 把这个体积比公式用到了极致的 $\mathbb{Q}$ 上椭圆曲线强 BSD 上：对任意秩 $r$ 的 $E/\mathbb{Q}$，挑选秩 $0$ 与秩 $1$ 的二次扭转 $T_0, T_1$，构造商 $L$-函数

$$\frac{L(E, s)\, L(T_0, s)^{r-1}}{L(T_1, s)^r}.$$

注意分子与分母在 $s = 1$ 处的零点阶均为 $r + (r-1)\cdot 0 = r\cdot 1 = r$，正好全部抵消！作者利用高整数点处的精确采样，把该商函数在 $s = 1$ 处的中心值精确等同于 SAC-III 中的相对算术体积（从而等于 $\mathcal{B}(E)\mathcal{B}(T_0)^{r-1} / \mathcal{B}(T_1)^r$）。由于秩 $0$ 和秩 $1$ 扭转 $T_0, T_1$ 的强 BSD 公式已经知道（来自 Family 386 之前 10 月 7 日关于低 Selmer 余秩的精确 BSD 结果），两边一消去，任意秩 $E/\mathbb{Q}$ 的强 BSD 公式瞬间水落石出！顺带地，论文 5 还证明了不同 $\mathbb{Q}$-同源类椭圆曲线在整数 $m \ge 2$ 处的特殊值 $L(E, m)$ 在纯周期域上代数无关。

- **前置依赖**：Néron 模型与微分体积、对偶阿贝尔簇与双扩展/高度配对（[代数几何第 2 章](../../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md)、[第 9 章](../../algebraic-geometry/docs/09-complex-manifolds-sheaves-cohomology.md)）、模性与秩 $0, 1$ 强 BSD。
- **新东西**：分裂环面扩张上的闭路/路径积分矩阵（一举统一周期、高度与有限素点 Selmer 基），以及用二次扭转 $L$-商函数和相对体积比直接跨过任意秩 $r \ge 2$。

#### 第 5 站：一般数域阿贝尔簇的延拓、绝对值与正号锁死（论文 6 / SAC-IV & 论文 7）

为什么有了 SAC-III 还不能直接解决一般数域上的所有阿贝尔簇？论文 6（SAC-IV）点破了关键漏洞：**相对体积比较只能定出 $\log \mathcal{B}(A/K)$ 直到每个“单几何同源类的 Galois 轨道”上一个未知的加性常数！** 例如，就算你知道了全世界每一条椭圆曲线的精确系数，也依然定不出一张绝对单（非椭圆曲线乘积）阿贝尔曲面的常数。

SAC-IV 正面打通了**解析侧**并彻底消除了这个常数：

**1. 增删极点 $\longleftrightarrow$ 增删 Euler 因子**：构造依赖 $s$ 的综合算术复形——在有限个素点处规定局部 Laurent 展开，考察它们能否拼成单个整体截面，其障碍构成复形的项。像曲线上一样，**每多允许一个素点处出现极点，就精确对应着从 Euler 乘积中删去该素点的局部因子！** 因此在绝对收敛半平面 $\mathrm{Re}(s) \gt 3/2$ 上，复形的对数行列式与 $\log\lvert L(A/K, s)\rvert$ 精确对齐。

**2. 抵达分支与绝对值公式**：将上述恒等式从 $\mathrm{Re}(s) \gt 3/2$ 沿路径解析延拓到 $s = 1$ 附近的任意“抵达分支（arriving branch）”。在 $s = 1$ 附近，对数行列式又回到算术侧的周期、高度与格指标解释。

**3. 乘积公式把残留常数全部清零**：为了证明每个单几何同源类轨道的未知常数严格为 $0$，SAC-IV 在综合算术上同调中构造出一个**同时在所有素点处实现 Lie 代数坐标的单一全局同构**。对该同构的体积变化行列式施加数域的**乘积公式（product formula，见[数论第 6 章](../../number-theory/docs/06-p-adic-numbers-adeles-tate-thesis.md)）**，直接迫使每个轨道的残留常数严格等于 $0$！至此得到：在每一条抵达 $s = 1$ 的分支上，$L(A/K, s)$ 全纯，零点阶为 $\operatorname{rank} A(K)$，且首项系数的**绝对值**满足

$$\lvert L^*(A/K)\rvert = \mathcal{B}(A/K).$$

到这里只剩最后一公里：**不同抵达分支会不会给出不同函数？沿实轴从 $\mathrm{Re}(s) \gt 1$ 走过来，$L^*(A/K)$ 到底是不是正数？**

**论文 7**（数域强 BSD 主论文）用一个非常硬核的解析估计封死了这最后一道门：作者证明，把好约化素点处的 Frobenius 迹除以范数平方根之后，在范数与 $X$ 可比的平滑求和上满足平方根抵消界

$$O(X^{1/2 + \varepsilon}).$$

这一界直接保证 Euler 乘积的对数 $\log L(A/K, s)$ 在整片右半平面 $\mathrm{Re}(s) \gt 1$ 上保持全纯（对 Artin 扭转同样成立）。而对未扭转的 $L(A/K, s)$，该对数在实区间 $(1, \infty)$ 上显然取**实值**，因此 $L(A/K, s)$ 在实轴 $(1, \infty)$ 上严格为正！由此锁死从 $\mathrm{Re}(s) \gt 1$ 到 $s = 1$ 附近圆盘的单值全纯延拓，并且首项系数严格为正：$L^*(A/K) = \mathcal{B}(A/K) \gt 0$。

- **前置依赖**：数域局部域与分歧理论（[数论第 17 章](../../number-theory/docs/17-dedekind-domains-ramification-local-fields.md)）、adèle 与乘积公式（[数论第 6 章](../../number-theory/docs/06-p-adic-numbers-adeles-tate-thesis.md)）、$\ell$-进平展上同调（[代数几何第 6 章](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)）、Bloch–Kato 视角（[数论第 11 章](../../number-theory/docs/11-bloch-kato-tamagawa-number-conjecture.md)）。
- **新东西**：极点增删与 Euler 因子的对数行列式精确对应、全素点统一的 Lie 坐标全局同构 + 乘积公式清零同源轨道常数、Frobenius 迹平滑和的 $O(X^{1/2+\varepsilon})$ 界。

#### 第 6 站：Artin 扭转与等变 BSD 猜想（论文 8）

设 $F/K$ 是群为 $G$ 的有限 Galois 扩张，$A/K$ 为阿贝尔簇。在 $F$ 上，BSD 秩等式的两侧可以按 $G$ 的不可约复表示 $\tau \in \widehat{G}$ 同步拆解：记 $m_\tau$ 为 $\tau$ 在复化 Mordell–Weil 群 $A(F) \otimes_{\mathbb{Z}} \mathbb{C}$ 中的重数，则

$$\operatorname{rank} A(F) = \sum_{\tau \in \widehat{G}} m_\tau \dim \tau, \qquad L(A/F, s) = \prod_{\tau \in \widehat{G}} L(A/K, \tau, s)^{\dim \tau}.$$

单纯知道 $F$ 上的 BSD 秩等式只决定乘积在 $s = 1$ 的总阶数（特别是对素数次循环扩张没有真中间域时，无法拆开各个非平凡特征）。论文 8 证明了**扭转秩猜想**：对每个 $\tau \in \widehat{G}$，都有 $\operatorname{ord}_{s=1} L(A/K, \tau, s) = m_\tau$（并允许按 $A$ 的自同态环做进一步分解），同时用综合算术上同调行列式给出扭转首项系数的**模长**。

论文 8 还非常诚实地划出了目前**仍然开放**的边界：对一般复特征 $\tau$，扭转首项系数的**相位（phase）**尚无通用算术公式，**整系数等变 Tamagawa 数猜想（ETNC）依然开放**（仅对有理值特征可由中间域 BSD 不变量定出系数本身，以及在一个五次迹核例子中用高度配对与 Gauss 和算出了四个导数的相位）。

此外，论文 8 还顺手收获了三个极具分量的算术推论：

**1. 任意有限阿贝尔 $p$-群的 $\text{Ш}$ 实现**：对每个素数 $p$，任意有限阿贝尔 $p$-群都可以实现为某个阿贝尔簇 $Z/\mathbb{Q}$ 的 $\text{Ш}(Z/\mathbb{Q})[p^\infty]$。

**2. 同时非零扭转**：固定有限多个数域上的阿贝尔簇与足够大的素数 $\ell$，存在正密度的素数 $q \equiv 1 \pmod{\ell}$，使它们被全部导子为 $q$、$\ell$-幂次 Dirichlet 特征扭转后的中心值同时非零。

**3. Kato 分圆主猜想**：证明了 $\mathbb{Q}$ 上椭圆曲线在每个不含 $2$ 的高度 $1$ 素理想处的 Kato 分圆岩泽主猜想（对接[数论第 23 章](../../number-theory/docs/23-p-adic-l-functions-iwasawa-theory.md)）。

---

## 5. 结论、方法论定位与开放边界

为了避免在宏大的架构中迷失方向，下面把整个系列拆分成“经典算术几何底座”与“该系列的新构造”两栏：

- **经典标准底座**：Artin 分解与显式公式、曲线上的 Serre 相交公式与 Riemann–Roch、Arakelov 除子与 Connes–Consani 的 $\mathbb{F}_1$ 启发、连续 Galois 上同调与 Kummer/Selmer 群、Néron 模型与 Tamagawa 数、高度配对与调节子、Cassels–Tate 基域同源不变性、数域乘积公式与 Tate 强 BSD 表述。
- **该系列的新构造**：
  1. 支撑在单侧半直线、任意指数衰减且同步匹配 Artin 零点重数的**正插值定理**；
  2. 不建造 $\mathbb{F}_1$ 几何空间、直接以 $\mathfrak{Z}_I$ 与对角扭转 $D$ 定义的**综合算术上同调** $R\Gamma_{\mathrm{arith}}(\mathfrak{Z}_I, D)$、归一化对数长度 $\ell$ 及算术 Riemann–Roch；
  3. 双变量截面复形的 Laurent 展开到 Galois 局部化图与整 Selmer 复形的导出比较（以及编码 Kummer 像的局部扩模）；
  4. 分裂环面扩张上同时统一阿基米德周期、高度调节子与有限素点严格 Selmer 基的闭路/路径积分矩阵；
  5. 通过增删素点极点对接 Euler 因子、并用全素点统一的 Lie 坐标全局同构配合乘积公式消去同源轨道残留常数；
  6. 好约化素点 Frobenius 迹平滑和的 $O(X^{1/2+\varepsilon})$ 抵消界。

> **注记（审慎看待与开放边界）**：如第 2.1 节所述，这套路线完全绕开了传统 Euler 系统框架，跨度极其庞大，目前属于公开的原始研究预印本阶段，距离数学界逐篇完成独立核查与同行评议尚需时间。即便按该系列自身陈述，**一般 Artin 扭转首项系数的相位公式**以及**整系数等变 Tamagawa 数猜想（ETNC）**也仍明确标注为开放问题。

---

## 6. 前置知识清单对照表

| 论文模块 | 关键概念 | 本仓库对应章节链接 | 工科本科数学覆盖度 |
| :--- | :--- | :--- | :--- |
| Artin 与显式公式（论文 1） | 有限群复表示、Artin $L$-函数、Fourier/Mellin 正插值 | [抽代 06](../../abstract-algebra/docs/06-group-representations.md)、[数论 05](../../number-theory/docs/05-galois-representations-artin-l-functions.md)、[分析 04](../../analysis-pde/docs/04-advanced-complex-analysis-tools.md) | 复变函数与 Fourier 变换覆盖约 50% |
| 综合上同调骨架（论文 2） | 张量阿贝尔范畴、上同调复形、欧拉示性数、曲线 RR | [抽代 07](../../abstract-algebra/docs/07-modules-tensors-categories.md)、[拓扑 03](../../topology/docs/03-homology-and-cohomology.md)、[代几 04](../../algebraic-geometry/docs/04-point-counting-hasse-weil-zeta.md)、[代几 05](../../algebraic-geometry/docs/05-weil-conjectures.md) | 线性代数向量空间与对偶覆盖约 20% |
| Galois 比较（论文 3） | Galois 上同调、Kummer 序列、Selmer 群、$\text{Ш}$ 群 | [抽代 05](../../abstract-algebra/docs/05-galois-theory.md)、[数论 05s](../../number-theory/docs/05s-galois-cohomology-selmer-euler-systems.md)、[数论 22](../../number-theory/docs/22-elliptic-curves-arithmetic-advanced.md) | 几乎全新（可用线性方程组局部-整体解类比） |
| 周期与高度矩阵（论文 4–5） | 阿贝尔簇、复环面与周期积分、高度配对、模性与 BSD | [代几 02](../../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md)、[代几 09](../../algebraic-geometry/docs/09-complex-manifolds-sheaves-cohomology.md)、[数论 07](../../number-theory/docs/07-modular-forms-and-modularity.md)、[数论 10](../../number-theory/docs/10-elliptic-curves-bsd-conjecture.md) | 多元曲线积分与二次型行列式覆盖约 35% |
| 数域 $L$-函数与乘积公式（论文 6–7） | 局部域与分歧、adèle 乘积公式、平展上同调、动机视角 | [数论 04](../../number-theory/docs/04-number-fields-and-dedekind-zeta.md)、[数论 06](../../number-theory/docs/06-p-adic-numbers-adeles-tate-thesis.md)、[数论 17](../../number-theory/docs/17-dedekind-domains-ramification-local-fields.md)、[代几 03](../../algebraic-geometry/docs/03-schemes-and-functor-of-points.md)、[代几 06](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)、[代几 07](../../algebraic-geometry/docs/07-grothendieck-motives.md)、[代几 08](../../algebraic-geometry/docs/08-motivic-cohomology-beilinson-conjectures.md)、[数论 11](../../number-theory/docs/11-bloch-kato-tamagawa-number-conjecture.md) | 几乎全新（需按章节顺序搭建） |
| 等变 BSD 与岩泽（论文 8） | 群表示诱导分解、$p$-进 $L$-函数、Kato 主猜想 | [抽代 06](../../abstract-algebra/docs/06-group-representations.md)、[数论 23](../../number-theory/docs/23-p-adic-l-functions-iwasawa-theory.md) | 群特征标正交性类比约 15% |

---

## 7. 小结

整套八篇预印本的逻辑箭线可以压缩成一条连贯的主干：

$$\text{Artin 正插值} \;\xrightarrow{\;\text{SAC-I}\;}\; R\Gamma_{\mathrm{arith}}(\mathfrak{Z}_I, D)\text{ 与 RR} \;\xrightarrow{\;\text{SAC-II}\;}\; \text{Galois/Selmer 导出比较} \;\xrightarrow{\;\text{SAC-III}\;}\; \text{周期-高度矩阵与体积比} \;\xrightarrow{\;\text{SAC-IV}\;}\; \text{乘积公式消常数得 }\lvert L^*\rvert = \mathcal{B} \;\xrightarrow{\;O(X^{1/2+\varepsilon})\;}\; \text{单值延拓、}L^* \gt 0\text{ 与等变秩。}$$

记住这一个核心转念——**不造 $\overline{\operatorname{Spec}\mathbb{Z}} \times_{\mathbb{F}_1} \overline{\operatorname{Spec}\mathbb{Z}}$ 空间本身，只造它投影给出的上同调复形 $R\Gamma_{\mathrm{arith}}$，然后从代数和解析两侧对同一个复形族算对数行列式**——就抓住了整个系列的灵魂。

---

## 自检问题

**1.** 在有限域 $k$ 上亏格为 $g$ 的光滑射影曲线 $C$ 的乘积曲面 $S = C \times_k C$ 上，取闭点 $x, y \in C(k)$ 与除子 $D = a(\{x\} \times C) + b(C \times \{y\}) - \Delta$。请用短正合列与曲线 Riemann–Roch 完整推导 $\chi(C \times C, \mathcal{O}(D)) = (a - g)(b - g) - g$，并说明把 $\Delta$ 换成竖纤维加横纤维 $V + H$ 时欧拉示性数如何变化。

<details markdown="1"><summary>点击显示答案</summary>

考虑 $S = C \times_k C$ 上与对角线 $\Delta \cong C$ 关联的理想层短正合列，并张量上 $\mathcal{O}_S(D + \Delta)$：

$$0 \longrightarrow \mathcal{O}_S(D) \longrightarrow \mathcal{O}_S(D + \Delta) \longrightarrow \mathcal{O}_S(D + \Delta)\big\rvert_\Delta \longrightarrow 0.$$

先算中间项。因 $D + \Delta = \mathrm{pr}_1^*\bigl(a[x]\bigr) + \mathrm{pr}_2^*\bigl(b[y]\bigr)$ 是外部张量积，由 Künneth 公式与曲线 $C$ 上的 Riemann–Roch 定理 $\chi(C, \mathcal{O}_C(m[p])) = m + 1 - g$，得

$$\chi\bigl(S, \mathcal{O}_S(D + \Delta)\bigr) = \chi\bigl(C, \mathcal{O}_C(a[x])\bigr)\cdot \chi\bigl(C, \mathcal{O}_C(b[y])\bigr) = (a + 1 - g)(b + 1 - g).$$

再算右端项。把 $\mathcal{O}_S(D + \Delta)$ 限制到对角线 $\Delta = \{(t, t) : t \in C\}$ 上时，两个投影都退化为恒等映射，因此限制线丛同构于 $\mathcal{O}_C(a[x] + b[y])$，度数为 $a + b$。再由曲线 Riemann–Roch 得

$$\chi\bigl(\Delta, \mathcal{O}_S(D + \Delta)\big\rvert_\Delta\bigr) = a + b + 1 - g.$$

由欧拉示性数的可加性两式相减：

$$\begin{aligned}
\chi\bigl(S, \mathcal{O}_S(D)\bigr)
&= (a + 1 - g)(b + 1 - g) - (a + b + 1 - g) \\
&= (a - g)(b - g) + (a - g) + (b - g) + 1 - (a + b + 1 - g) \\
&= (a - g)(b - g) - g.
\end{aligned}$$

若将 $\Delta$ 替换为竖纤维加横纤维 $V + H = (\{x'\}\times C) + (C\times\{y'\})$（与 $\Delta$ 具有相同的双次数 $(1,1)$），则新除子 $D' = (a[x] - [x'])\boxtimes \mathcal{O}_C + \mathcal{O}_C \boxtimes (b[y] - [y'])$ 仍是纯外部张量积，Künneth 公式直接给出

$$\chi\bigl(S, \mathcal{O}_S(D')\bigr) = (a - 1 + 1 - g)(b - 1 + 1 - g) = (a - g)(b - g).$$

因此把 $\Delta$ 换成 $V + H$ 保持双次数不变，却使欧拉示性数精确增加了 $g = \frac{1}{2}\sum_\alpha 1$（恰好是对角线在曲线上自带的几何“零点能量”）。$\square$

</details>

**2.** 对单轴 Arakelov 除子 $B = A[\infty] - s[\ell]$（$\ell$ 为素数，$A \in \mathbb{R}$，$s \ge 0$），在尺度 $N \ge 1$ 下数满足 $\lvert n\rvert \le e^{NA}$ 且 $\lvert n\rvert_\ell \le e^{-Ns}$ 的整数 $n \in \mathbb{Z}$ 的个数。请严格推导 $\ell\Gamma_{\mathrm{arith}}(B) = \max(A - s, 0)$，并说明为何 $B = 0$ 时长度为 $0$。

<details markdown="1"><summary>点击显示答案</summary>

按标准 $\ell$-进绝对值约定 $\lvert \ell^k\rvert_\ell = \ell^{-k} = e^{-k\log \ell}$，条件 $\lvert n\rvert_\ell \le e^{-Ns}$ 等价于 $v_\ell(n)\log \ell \ge Ns$，由于 $v_\ell(n)$ 是整数，即等价于 $\ell^r \mid n$，其中

$$r = \left\lceil \frac{Ns}{\log \ell} \right\rceil.$$

写作 $n = \ell^r m$（$m \in \mathbb{Z}$），则阿基米德条件 $\lvert n\rvert \le e^{NA}$ 等价于 $\lvert m\rvert \le e^{NA} / \ell^r$。因此满足条件的整数个数精确为（包含 $m = 0$ 及正负各 $\lfloor e^{NA}/\ell^r\rfloor$ 个）：

$$M_N = 1 + 2\left\lfloor \frac{e^{NA}}{\ell^r} \right\rfloor.$$

分两种情形取 $\lim_{N\to\infty} \frac{1}{N}\log M_N$：

**情形一（$A \le s$）**：由 $r \ge Ns/\log \ell$ 得 $\ell^r \ge e^{Ns}$，故 $e^{NA}/\ell^r \le e^{N(A-s)} \le 1$。因此 $\lfloor e^{NA}/\ell^r\rfloor \in \{0, 1\}$，从而 $1 \le M_N \le 3$，于是

$$0 \le \frac{1}{N}\log M_N \le \frac{\log 3}{N} \longrightarrow 0.$$

**情形二（$A \gt s$）**：因 $\frac{Ns}{\log \ell} \le r \lt \frac{Ns}{\log \ell} + 1$，有 $e^{Ns} \le \ell^r \lt \ell\, e^{Ns}$，从而

$$\frac{1}{\ell}\, e^{N(A - s)} \lt \frac{e^{NA}}{\ell^r} \le e^{N(A - s)}.$$

当 $N$ 足够大时 $e^{N(A-s)} \gt \ell$，利用 $x - 1 \lt \lfloor x\rfloor \le x$ 得

$$\frac{2}{\ell}\, e^{N(A - s)} - 1 \lt M_N \le 1 + 2 e^{N(A - s)}.$$

取对数并除以 $N$，当 $N \to \infty$ 时两侧极限均为 $A - s$。综合两种情形，

$$\ell\Gamma_{\mathrm{arith}}(B) = \lim_{N \to \infty} \frac{1}{N}\log M_N = \max(A - s, 0).$$

特别当 $B = 0$（即 $A = s = 0$）时，对每个 $N$ 条件都是 $\lvert n\rvert \le 1$，整数只有 $\{-1, 0, 1\}$，$M_N \equiv 3$，故 $\lim_{N\to\infty} \frac{\log 3}{N} = 0$。这直观体现了长度刻画的是**指数增长率（体积密度）**而非有限生成元数目。$\square$

</details>

**3.** 在双轴综合算术 Riemann–Roch 公式 $\chi(D) = \bigl(a - P(0)\bigr)\bigl(b - P(1)\bigr) - \frac{1}{2}\sum_\rho \lvert P(\rho)\rvert^2$ 中，设 $p \in C_c^\infty(\mathbb{R})$ 非负，令 $P(s) = \int_{\mathbb{R}} p(t) e^{st}\,dt$。取双平移探针函数 $p_u(t) = p(t) + e^{-u/2} p(t - u)$（$u \in \mathbb{R}$），记其变换为 $P_u(s)$。请计算 $P_u(s)$、需要扣除的两轴宽度 $P_u(0)$ 与 $P_u(1)$，以及当 $\rho = 1/2 + i\gamma$ 位于临界线上时 $\lvert P_u(\rho)\rvert^2$ 相对于 $\lvert P(\rho)\rvert^2$ 的调制因子，并说明这如何帮助从 $H^1$ 长度反推零点虚部 $\gamma$。

<details markdown="1"><summary>点击显示答案</summary>

按定义直接积分并用变量代换 $\tau = t - u$：

$$\begin{aligned}
P_u(s)
&= \int_{\mathbb{R}} p(t) e^{st}\,dt + e^{-u/2}\int_{\mathbb{R}} p(t - u) e^{st}\,dt \\
&= P(s) + e^{-u/2}\int_{\mathbb{R}} p(\tau) e^{s(\tau + u)}\,d\tau \\
&= \bigl(1 + e^{(s - 1/2)u}\bigr) P(s).
\end{aligned}$$

令 $s = 0$ 与 $s = 1$，立刻得到两轴被扣除的新极点宽度：

$$P_u(0) = \bigl(1 + e^{-u/2}\bigr) P(0), \qquad P_u(1) = \bigl(1 + e^{u/2}\bigr) P(1).$$

（如果取 $a = P_u(0)$，则乘积项消失，复形只剩 $H^1$ 有贡献，于是 $\ell H^1_{\mathrm{arith}}(D_u) = \frac{1}{2}\sum_\rho \lvert P_u(\rho)\rvert^2$。）

现在设 $\rho = 1/2 + i\gamma$（$\gamma \in \mathbb{R}$）位于临界线上，则 $(s - 1/2)u = i\gamma u$。计算调制因子的模平方：

$$\begin{aligned}
\bigl\lvert 1 + e^{i\gamma u}\bigr\rvert^2
&= (1 + \cos\gamma u)^2 + \sin^2\gamma u \\
&= 2 + 2\cos(\gamma u) \\
&= 4\cos^2\!\left(\frac{\gamma u}{2}\right).
\end{aligned}$$

于是

$$\ell H^1_{\mathrm{arith}}(D_u) = \sum_\rho \bigl(1 + \cos(\gamma u)\bigr) \lvert P(\rho)\rvert^2 = \sum_\rho \lvert P(\rho)\rvert^2 + \sum_\rho \lvert P(\rho)\rvert^2 \cos(\gamma u).$$

注意第一项是与 $u$ 无关的常数 $\sum_\rho \lvert P(\rho)\rvert^2$，第二项是**关于平移参数 $u$ 的余弦 Fourier 级数（分布）**，其各个离散频率就是零点虚部 $\gamma$，而振幅系数恰为 $\lvert P(\rho)\rvert^2$（计重数）！因此无需事先知道任何零点位置，只要连续变化探针 $u$ 读取 $H^1$ 长度并对 $u$ 做频谱分析，就能逐个读出零点的虚部 $\gamma$ 与重数。$\square$

</details>

**4.** (a) 对 $\mathbb{Q}$ 上的椭圆曲线 $E$，验证在 Euler 乘积中漏掉一个好约化素数 $p$ 的局部因子会把 $s = 1$ 处的首项系数乘以 $\#E(\mathbb{F}_p)/p$；(b) 对 SAC-III 的示例曲线 $E$（秩 $2$）、$E_0$（按 $-2$ 扭转，秩 $0$）、$E_1$（按 $-1$ 扭转，秩 $1$），验证阿贝尔曲面 $E \times E_0$ 与 $E_1 \times E_1$ 具有相同的秩与相同的 $s = 1$ 极点/零点阶，并写出它们 $L$-函数商在 $s = 1$ 处的极限与 BSD 常数之比的关系。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 在好约化素数 $p$ 处，椭圆曲线 $E/\mathbb{Q}$ 的局部 Euler 因子为

$$L_p(E, s) = \bigl(1 - a_p p^{-s} + p^{1 - 2s}\bigr)^{-1}, \qquad a_p = p + 1 - \#E(\mathbb{F}_p).$$

令 $L^{(p)}(E, s) = L(E, s) / L_p(E, s)$ 表示漏掉素数 $p$ 的局部因子后的 $L$-函数。因 $L_p(E, s)^{-1}$ 在 $s = 1$ 处全纯且值为

$$L_p(E, 1)^{-1} = 1 - \frac{a_p}{p} + \frac{1}{p} = \frac{p + 1 - a_p}{p} = \frac{\#E(\mathbb{F}_p)}{p} \gt 0,$$

所以漏掉 $L_p(E, s)$ 既不改变 $s = 1$ 处的零点阶 $r$，又把首项系数精确乘以：

$$\lim_{s \to 1} \frac{L^{(p)}(E, s)}{(s - 1)^r} = L_p(E, 1)^{-1} \lim_{s \to 1} \frac{L(E, s)}{(s - 1)^r} = \frac{\#E(\mathbb{F}_p)}{p}\, L^*(E).$$

**(b)** 对于两张阿贝尔曲面 $A_1 = E \times E_0$ 与 $A_2 = E_1 \times E_1$，Mordell–Weil 群与 $L$-函数都按直积分解：

$$\operatorname{rank} A_1(\mathbb{Q}) = \operatorname{rank} E(\mathbb{Q}) + \operatorname{rank} E_0(\mathbb{Q}) = 2 + 0 = 2,$$

$$\operatorname{rank} A_2(\mathbb{Q}) = \operatorname{rank} E_1(\mathbb{Q}) + \operatorname{rank} E_1(\mathbb{Q}) = 1 + 1 = 2.$$

相应的 $L$-函数分解为 $L(A_1, s) = L(E, s) L(E_0, s)$ 与 $L(A_2, s) = L(E_1, s)^2$。因为两张曲面在 $s = 1$ 处的预计零点阶同为 $2$，因子 $(s - 1)^2$ 在商函数中精确抵消：

$$\lim_{s \to 1} \frac{L(A_1, s)}{L(A_2, s)} = \lim_{s \to 1} \frac{L(E, s) L(E_0, s)}{L(E_1, s)^2} = \frac{L^*(E) L^*(E_0)}{L^*(E_1)^2} \;\stackrel{\text{BSD}}{=}\; \frac{\mathcal{B}(A_1/\mathbb{Q})}{\mathcal{B}(A_2/\mathbb{Q})} = \frac{\mathcal{B}(E)\,\mathcal{B}(E_0)}{\mathcal{B}(E_1)^2}.$$

这正是论文 5 处理一般秩 $r$ 椭圆曲线时把 $E \times E_0^{r-1}$ 与 $E_1^r$ 做比较的雏形（当 $r = 2$ 时恰为 $E \times E_0$ 与 $E_1^2$）。$\square$

</details>

**5.** 从 SAC-III 到 SAC-IV 再到论文 7（数域强 BSD 主论文），作者接连填补了哪两道关键逻辑缺口？请说清每道缺口为什么会出现，以及论文分别用什么核心机制把它封死。

<details markdown="1"><summary>点击显示答案</summary>

**缺口一：相对体积比较遗留的“单几何同源类轨道加性常数”**

- *为什么会出现*：SAC-III 的行列式公式只能比较**同一几何同源类（同秩）**中两个阿贝尔簇 $A_1, A_2$ 的算术常数之比 $\log \mathcal{B}(A_1) - \log \mathcal{B}(A_2)$。如果把目标函数加上一个只依赖于“单几何同源类 Galois 轨道”的加性常数 $C_{[A]}$，所有比值公式完全察觉不到它！因此就算定死了全部椭圆曲线，也定不出一个绝对单阿贝尔曲面的常数。
- *如何封死（SAC-IV）*：在解析侧把增删素点极点对应到增删 Euler 因子，建立对数行列式与 $\log\lvert L(A/K, s)\rvert$ 的直接等式；然后在综合算术上同调里构造一个**同时在所有素点处实现 Lie 代数坐标的单一全局同构**。对该同构的体积变化行列式施加数域的**乘积公式** $\prod_v \lvert \det\rvert_v = 1$，迫使每个轨道的残留常数 $C_{[A]}$ 严格为 $0$，从而得到每一条抵达 $s = 1$ 分支上的精确绝对值公式 $\lvert L^*(A/K)\rvert = \mathcal{B}(A/K)$。

**缺口二：局部抵达分支的多值性以及首项系数的正负号**

- *为什么会出现*：SAC-IV 给出的是沿某条路径抵达 $s = 1$ 小去心圆盘的分支上的绝对值 $\lvert L^*(A/K)\rvert$，它既没有保证从 $\mathrm{Re}(s) \gt 1$ 出发存在单值全纯延拓，也没能排除 $L^*(A/K)$ 取负号甚至复相位（因为对数绝对值 $\log\lvert L\rvert$ 丢失了虚部相位信息）。
- *如何封死（论文 7）*：证明对好约化素点 Frobenius 迹除以范数平方根之后的平滑和满足平方根抵消界 $O(X^{1/2+\varepsilon})$。这一界保证 Euler 乘积的对数 $\log L(A/K, s)$ 在整个半平面 $\mathrm{Re}(s) \gt 1$ 上全纯（无零点、无分支）。对未扭转的 $L(A/K, s)$，该对数在实轴 $(1, \infty)$ 上严格取实值，因此 $L(A/K, s) \gt 0$ 对所有实数 $s \gt 1$ 成立。沿实轴逼近 $s = 1^+$，立刻锁死单值解析延拓并确定首项系数严格为正 $L^*(A/K) = \mathcal{B}(A/K) \gt 0$。$\square$

</details>

## 参考

- OpenAI Math Release (2026-12-25), Family 387 系列八篇预印本（均见 `https://github.com/openai/math`，*raw research data*）：
  1. *Artin holomorphy and positive interpolation*
  2. *Synthetic arithmetic cohomology I. Construction and Riemann–Roch*
  3. *Synthetic arithmetic cohomology II. Comparison to Galois cohomology*
  4. *Synthetic arithmetic cohomology III. Periods, heights and regulators*
  5. *The strong Birch and Swinnerton-Dyer conjecture for elliptic curves over $\mathbb{Q}$*
  6. *Synthetic arithmetic cohomology IV. $L$-functions of abelian varieties*
  7. *The Birch and Swinnerton-Dyer conjecture for abelian varieties over number fields*
  8. *Artin twists and the equivariant Birch and Swinnerton-Dyer conjecture*
- OpenAI Math Release (2026-12-19), Family 386 前置预印本：*On the Birch and Swinnerton-Dyer Conjecture for elliptic curves over $\mathbb{Q}$*；*Finiteness of Tate–Shafarevich groups of abelian varieties over number fields*（含 12 月 25 日勘误）。
- J. Tate (1966), *On the conjectures of Birch and Swinnerton-Dyer and a geometric analog*, Séminaire Bourbaki 306（强 BSD 与函数域几何类比的经典原始文献）.
- J.-P. Serre (1965), *Algèbre Locale · Multiplicités*, Chap. V, Part C, §1（交错欧拉示性数相交公式）.
- C. Deninger (1998/2001), *Some analogies between number theory and dynamical systems on foliated spaces*, ICM Berlin（$\overline{\operatorname{Spec}\mathbb{Z}}$ 与算术上同调愿景）.
- A. Connes & C. Consani (2016/2020), *Absolute algebra and Segal's $\Gamma$-rings* / *Riemann–Roch for the ring $\mathbb{Z}$*（$\overline{\operatorname{Spec}\mathbb{Z}}$ 绝对上同调对照）.
- 本仓库前置支撑：[数论第 5 章](../../number-theory/docs/05-galois-representations-artin-l-functions.md)、[第 5s 章](../../number-theory/docs/05s-galois-cohomology-selmer-euler-systems.md)、[第 6 章](../../number-theory/docs/06-p-adic-numbers-adeles-tate-thesis.md)、[第 10 章](../../number-theory/docs/10-elliptic-curves-bsd-conjecture.md)、[第 11 章](../../number-theory/docs/11-bloch-kato-tamagawa-number-conjecture.md)、[第 22 章](../../number-theory/docs/22-elliptic-curves-arithmetic-advanced.md)、[第 23 章](../../number-theory/docs/23-p-adic-l-functions-iwasawa-theory.md)；[代数几何第 2 章](../../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md)、[第 4 章](../../algebraic-geometry/docs/04-point-counting-hasse-weil-zeta.md)、[第 6 章](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)、[第 9 章](../../algebraic-geometry/docs/09-complex-manifolds-sheaves-cohomology.md)。
