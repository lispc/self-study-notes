# 黎曼猜想与广义黎曼猜想证明路线拆解：Alpöge (2026) 图谱导读

> **路线图位置**：论文阅读 · 第 2 篇（对照 [riemann-proof-atlas](https://goldengrape.github.io/riemann-proof-atlas/) 86 节点知识图谱与五站主线）
> **前置知识**：数论与自守形式 [第 1 章](../../number-theory/docs/01-riemann-zeta-euler-product.md)、[第 2 章](../../number-theory/docs/02-analytic-continuation-functional-equation.md)、[第 2s 章](../../number-theory/docs/02s-pnt-perron-zero-free-landau.md)、[第 3 章](../../number-theory/docs/03-dirichlet-characters-and-l-functions.md)、[第 3s 章](../../number-theory/docs/03s-mobius-reciprocity-zero-density.md)、[第 4 章](../../number-theory/docs/04-number-fields-and-dedekind-zeta.md)、[第 4s 章](../../number-theory/docs/04s-minkowski-hermitian-lattices-determinant-ledger.md)、[第 5s 章](../../number-theory/docs/05s-galois-cohomology-selmer-euler-systems.md)、[第 7 章](../../number-theory/docs/07-modular-forms-and-modularity.md)、[第 7s 章](../../number-theory/docs/07s-unitary-dual-pairs-theta-lifts-seesaw.md)、[第 8 章](../../number-theory/docs/08-cuspidal-automorphic-representations.md)；分析与 PDE [第 3 章](../../analysis-pde/docs/03-integral-kernels-hilbert-schmidt.md)、[第 4 章](../../analysis-pde/docs/04-advanced-complex-analysis-tools.md)；代数几何 [第 2s 章](../../algebraic-geometry/docs/02s-cm-elliptic-curves-formal-groups.md)、[第 6 章](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)。
> **学习目标**：能不看图谱复述 Alpöge (2026) 证明的五站主线，标明每一站用了仓库哪本书哪一章；能手算“定理 A + 定理 B + 定理 C → 主不等式 (M) 消去未知主项 $h$”；能讲清为何必须引入惰性素数与基模 $Q = 18480$（及推广到 GRH 的合模 $Q' = \operatorname{lcm}(18480, q)$）；能清晰区分“经典标准工具”与“该证明的新组合”。

---

## 1. 一句话总结

**这条证明不直接去硬攻 $\zeta(s)$ 的零点自由区，而是选定基模 $Q = 18480$ 与一族惰性素数筛选虚二次域，用酉群 Theta 提升跷跷板把二次扭转的素数余项翻译成 CM 整形式与 Hermitian 格上的有限维矩阵账本；随后借定理 A（上界）、定理 B（有效秩）、定理 C（Euler 系统体积下界）串出主不等式 (M) 精确消去共有未知主项 $h$，再结合双截点 $m\asymp\sqrt{x}$、二次扭转零密度、反抵消、Landau 正性与函数方程对称，一举排除一切 $\mathrm{Re}(\rho) \gt 1/2$ 的零点。**

---

## 2. 背景声明与问题

### 2.1 客观背景声明

2026 年 11 月，Levent Alpöge 与 Anthropic 的 AI 模型 Claude 公布了黎曼猜想（RH）以及全体 Dirichlet $L$-函数广义黎曼猜想（GRH）的 Lean 形式化证明；随后 Luke Sernau 等人发布了大幅精简重构的 Lean 版本（`grh-lean`），Michael Rubinstein 对精简版进行了独立核验并撰写了人类可读导读。Clay 数学研究所发布声明指出：计算机形式化核验是具有重要历史意义的节点，但广泛的人工阐释、传统同行评议与千禧年奖项评议属于独立程序。

本文不复制任何长篇 Lean 技术细节，而是严格对照开源导览项目 [riemann-proof-atlas](https://goldengrape.github.io/riemann-proof-atlas/)（约 86 个依赖节点、五站主线）的逻辑骨架，把整条证明拆解为读者能沿着本仓库五本数学书逐章跟读的知识地图。

### 2.2 问题：经典解析数论卡在哪里？

经典解析数论（见[第 2s 章](../../number-theory/docs/02s-pnt-perron-zero-free-landau.md)）证明素数定理 $\psi(x) = x + O\big(x \exp(-c\sqrt{\log x})\big)$ 时，依靠的是 $3 + 4\cos\theta + \cos 2\theta \ge 0$ 这类纯粹关于 $\zeta(\sigma + it)$ 的局部三角不等式，只够把零点从 $\mathrm{Re}(s) = 1$ 往左推开一个随着 $t$ 增大而急速贴近 $1$ 的窄带。

想把所有零点压回临界线 $\mathrm{Re}(s) = 1/2$（即拿到等价的余项上界 $\psi(x) - x \ll x^{1/2 + \varepsilon}$），纯解析方法长期缺少足够强的**正性**或**算术刚性**：

- **零点密度估计**（[第 3s 章](../../number-theory/docs/03s-mobius-reciprocity-zero-density.md)）能证明“绝大多数”零点靠近临界线，却排除不了**单个**顽固的离群零点 $\rho_0 = \beta_0 + i\gamma_0$（$\beta_0 \gt 1/2$）；
- **Landau 正性定理**能把“假设存在 $\beta_0 \gt 1/2$ 零点”转化为某个非负素数和/余项的振荡下界（$\Omega_{\pm}(x^{\beta_0 - \varepsilon})$），却必须有独立的**算术上界**来跟它对撞产生矛盾！

---

## 3. 核心想法与五站主线总览

### 3.1 核心想法：为什么要“绕这么远的路”？

Alpöge 证明最反直觉的地方在于：为了控制**有理素数**的平滑计数余项，它居然绕道**基模 $Q = 18480$ 下的虚二次域、CM 导数整除性、酉群 Theta 提升跷跷板、以及 Hermitian 格行列式账本**！

这条“绕远路”的算术动机只有一句话：

$$\text{在素数 } \mathbb{Q} \text{ 上难以构造“自带体积上下界”的整系数矩阵；}$$

$$\text{但在虚二次域 } \mathbb{Q}(\sqrt{-d}) \text{ 的惰性素数与 CM 形式上，} \text{整性 + 行列式 + Euler 系统天然成对出现!}$$

更妙的是，行列式账本里的**共有未知主项 $h$**（例如难以直接算死的类数或阿德勒主体积项）在**上界定理 A** 和**下界定理 C** 里同时以 $+h$ 的系数现身——两者一相减，$h$ 瞬间消去，只留下我们最想压制的解析余项 $\mathrm{rem}$！

### 3.2 五站主线总览表

| 站号 | 主题名称 | 核心产出 / 关键式 | 主要工具（仓库对应章节） | 工具属性 |
| :---: | :--- | :--- | :--- | :--- |
| 第 1 站 | 零点与解析入口 | 完备化、Hadamard 乘积、显式公式接口 | [数论 01](../../number-theory/docs/01-riemann-zeta-euler-product.md)、[02](../../number-theory/docs/02-analytic-continuation-functional-equation.md)、[03](../../number-theory/docs/03-dirichlet-characters-and-l-functions.md)、[分析 04](../../analysis-pde/docs/04-advanced-complex-analysis-tools.md) | 经典标准工具 |
| 第 2 站 | 素数余项与双截点 | 双截点恒等式、$m\asymp\sqrt{x}$、$R_d(x)$ | [数论 02s](../../number-theory/docs/02s-pnt-perron-zero-free-landau.md)、[03s](../../number-theory/docs/03s-mobius-reciprocity-zero-density.md) | 经典工具 + 新截点配对 |
| 第 3 站 | 自守周期与跷跷板 | 惰性素数筛选 $Q=18480$、跷跷板与零密度 | [数论 07](../../number-theory/docs/07-modular-forms-and-modularity.md)、[07s](../../number-theory/docs/07s-unitary-dual-pairs-theta-lifts-seesaw.md)、[08](../../number-theory/docs/08-cuspidal-automorphic-representations.md)、[分析 03](../../analysis-pde/docs/03-integral-kernels-hilbert-schmidt.md) | 经典理论 + 新组合 |
| 第 4 站 | CM 导数、格与 A/B/C | 定理 A、定理 B、定理 C（Hermitian 格） | [数论 04](../../number-theory/docs/04-number-fields-and-dedekind-zeta.md)、[04s](../../number-theory/docs/04s-minkowski-hermitian-lattices-determinant-ledger.md)、[05s](../../number-theory/docs/05s-galois-cohomology-selmer-euler-systems.md)、[代几 02s](../../algebraic-geometry/docs/02s-cm-elliptic-curves-formal-groups.md)、[06](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md) | 经典组件 + 新定量耦合 |
| 第 5 站 | 主不等式 (M) 与 RH/GRH | 消去 $h$ 得 (M)、$R_d(x)\le x^{-1/2+\varepsilon}$、合模 $Q'$ | [数论 02s](../../number-theory/docs/02s-pnt-perron-zero-free-landau.md)、[03s](../../number-theory/docs/03s-mobius-reciprocity-zero-density.md) | 新主线闭环 + 经典收尾 |

---

## 4. 逐站拆解论证链

### 第 1 站：零点与 Hadamard / 解析入口

这一站把“黎曼猜想”与“Dirichlet $L$-函数广义黎曼猜想”翻译成**全纯函数的零点—素数对偶字典**。

- 完备化函数 $\xi(s)$ 与 $\Lambda(s,\chi)$ 是阶为 $1$ 的整函数，满足函数方程 $\Lambda(s,\chi) = W(\chi)\Lambda(1-s,\bar\chi)$（[数论 02](../../number-theory/docs/02-analytic-continuation-functional-equation.md)、[数论 03](../../number-theory/docs/03-dirichlet-characters-and-l-functions.md)）。
- 通过 Hadamard 乘积与对数微分（[分析 04](../../analysis-pde/docs/04-advanced-complex-analysis-tools.md)），得到显式公式的统一接口：平滑素数和 $\sum_n \Lambda(n)\chi(n) w(n/x)$ 精确等于主项加上非平凡零点求和 $\sum_\rho \widehat{w}(\rho) x^\rho$。
- **区分**：本站在技术上几乎**全部是 19 世纪末至 20 世纪初的标准工具**；新证明的改动在于选用的光滑测试核 $w$ 与参数接口，必须同时兼容第 2 站的双截点分解与第 4 站的格点索引计数。

### 第 2 站：素数余项与双截点 $m \asymp \sqrt{x}$

为了把 $\zeta(s)$ 或 $L(s,\chi)$ 的零点问题送进虚二次域机器，定义针对判别式 $-d$ 的**惰性素数平滑余项** $R_d(x)$（大致测量 $p \equiv a \pmod{Q}$ 且在 $\mathbb{Q}(\sqrt{-d})$ 中惰性的素数计数相对于预期密度主项的相对误差）。

这一站最精巧的解析装置是**双截点恒等式（two-cutoff identity）**：类似于经典解析数论中的 Vaughan / Heath-Brown 恒等式与 Perron 公式（[数论 02s](../../number-theory/docs/02s-pnt-perron-zero-free-landau.md)、[数论 03s](../../number-theory/docs/03s-mobius-reciprocity-zero-density.md)），它把对素数（或 von Mangoldt 函数 $\Lambda$）的平滑和在尺度 $x$ 上切成两段，引入参数 **$m$ 满足平衡尺度 $m \asymp \sqrt{x}$**：

- **主截点项**：直接对应第 4 站主不等式 (M) 里以 $-m\,\mathrm{rem}$ 出现的误差，被定理 A/B/C 的行列式账本硬性压制；
- **第二截点项**：只涉及较低范围或固定模下的素数/除数分布，**可以由经典固定模素数定理（PNT）直接控制**，无需任何未证猜想！

> **注记**：这里“$m \asymp \sqrt{x}$”的直觉非常像经典平方根抵消：若把乘积 $ab \asymp x$ 拆成 $a \le m$ 与 $b \le x/m$，当两边误差分别按 $1/m$ 和 $m/x$（或类似幂次）平衡时，最优截点恰好落在 $m \asymp \sqrt{x}$！这就是最后能抠出指数 **$-1/2 + \varepsilon$** 的解析源头。

### 第 3 站：自守周期、Theta 提升跷跷板与二次扭转零密度

这一站负责搭起“从解析余项 $R_d(x)$ 到有限维算术格”的跨海大桥。

**1. 为什么是基模 $Q = 18480$？**
分解 $18480 = 2^4 \cdot 3 \cdot 5 \cdot 7 \cdot 11$。这串小素数（以及特定同余条件，如导子与局部符号条件）的作用不是神秘玄学，而是为了让配套的虚二次域族 $\mathbb{Q}(\sqrt{-d})$ 在所有小素数 $2, 3, 5, 7, 11$ 处具有**统一的局部行为**（例如固定局部希尔伯特符号、控制分歧与根数、保证 Theta 提升在阿基米德位与有限坏素点处非零且局部积分可精确算出！）。

**2. 酉群对偶对与 Kudla 跷跷板**
在[数论 07s](../../number-theory/docs/07s-unitary-dual-pairs-theta-lifts-seesaw.md)中我们看到：对偶对 $(\mathrm{U}(p,q), \mathrm{U}(n))$ 通过 Weil 表示与 Theta 核（[分析 03](../../analysis-pde/docs/03-integral-kernels-hilbert-schmidt.md)的 Hilbert–Schmidt 积分核观点）把自守形式从紧致正定酉群搬到非紧不定酉群。**Kudla 跷跷板恒等式**

$$\big\langle \theta_\varphi(f_1)\big\rvert_{G_2},\; f_2 \big\rangle_{G_2} = \big\langle f_1,\; \theta^*_\varphi(f_2)\big\rvert_{H_1} \big\rangle_{H_1}$$

把非紧群上的自守周期与二次扭转 $L$-值，直接翻写为紧致正定酉群上**有限个 Hermitian 格等距类上的加权有限维求和**（[数论 07](../../number-theory/docs/07-modular-forms-and-modularity.md)、[数论 08](../../number-theory/docs/08-cuspidal-automorphic-representations.md)）。

**3. 二次扭转零密度估计**
因为我们在一整族二次判别式 $-d$（由 $Q$ 筛出）上变动，需要防止大多数 $d$ 的二次扭转 Dirichlet $L$-函数 $L(s, \chi_{-d})$ 恰巧出现异常零点干扰周期积分。这里调用[数论 03s](../../number-theory/docs/03s-mobius-reciprocity-zero-density.md)中的**二次扭转零密度估计（quadratic-twist zero-density estimate）**，证明在充分密的 $d$ 族中，绝大多数 $d$ 不受异常零点破坏！

- **区分**：Howe 对偶对、Kudla 跷跷板、零密度估计都是各自领域的成熟经典理论；**该证明的新组合**在于把基模 $Q=18480$ 的精确局部数据、惰性素数筛选与二次扭转零密度精确对齐到第 4 站 CM 形式的格点矩阵上。

### 第 4 站：CM 导数整除、Hermitian 格与定理 A/B/C

这是整座证明的算术心脏！把第 3 站产出的有限维求和对象放进 Hermitian 格（[数论 04](../../number-theory/docs/04-number-fields-and-dedekind-zeta.md)、[数论 04s](../../number-theory/docs/04s-minkowski-hermitian-lattices-determinant-ledger.md)）中，借助 **CM 理论**（[代几 02s](../../algebraic-geometry/docs/02s-cm-elliptic-curves-formal-groups.md)）的导数整除性质与 **Deligne 定理 / Euler 系统**（[数论 05s](../../number-theory/docs/05s-galois-cohomology-selmer-euler-systems.md)、[代几 06](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)），在环境维数 $D$ 的 Hermitian 空间里构造出 $n$ 个有效独立的向量，并用它们的 Gram 行列式对数记作“账本量” $c$。

按 [riemann-proof-atlas](https://goldengrape.github.io/riemann-proof-atlas/) 的抽象记号，核心参数如下：
- $D$：环境 Hermitian 空间的维数；
- $n$：由 CM 导数平移张出的有效子空间维数（$n \le D$）；
- $c$：Gram 行列式（或相关整格指标 / 算术余体积）的对数账本量；
- $h$：**共有未知主项**（与类数/高度/标准体积主项相关，难以直接精确计算，但恰好在 A 与 C 中同系数出现）；
- $m\,\mathrm{rem}$：来自第 2 站截点参数 $m$ 与待压制余项 $\mathrm{rem}$ 的乘积；
- $E$：可控的小误差项；
- $b \gt 2$：二阶矩控制参数；
- $\delta$：Euler 系统 / 局部指数与坏素点带来的微调亏损。

整座账本由**三大核心定理**同时锁死：

**1. 定理 A（短形式与指数——行列式上界）**：利用 Hermitian 格的 Hadamard 不等式 / 短向量性质与惰性素数筛选处的导数整除指数，证明这 $n$ 个向量张成的子格体积满足上界：

$$c \le n\big(h - m\,\mathrm{rem} + E\big).$$

直觉：如果解析余项 $\mathrm{rem}$ 异常偏大（为正），每个向量在惰性素数处攒下的指数亏缺就越多，把整个子格的行列式对数 $c$ 往下死死压低！

**2. 定理 B（二阶矩有效秩——维数下界）**：通过计算向量族的 Gram 矩阵二阶矩（类似 Cauchy–Schwarz / Paley–Zygmund 型有效秩不等式），证明这些平移向量**几乎张满**整个 $D$ 维环境空间：

$$n \ge \left(1 - \frac{4}{b^2}\right) D.$$

直觉：只要把参数 $b$ 取足够大，$n/D$ 就任意逼近 $1$，保证定理 A 的上界系数 $n$ 与定理 C 的下界系数 $D$ 几乎相等，不留给未知主项 $h$ 躲藏的缝隙！

**3. 定理 C（整形式与 Euler 系统——体积下界）**：通过 CM 整形式的整数性（非零代数整数的范数 $\ge 1$）、Deligne 2 维 Galois 表示以及 [数论 05s](../../number-theory/docs/05s-galois-cohomology-selmer-euler-systems.md) 中的 Euler 系统 / Selmer 群上界机制（把局部指数界翻成体积下界），给出全局行列式对数的下界：

$$D(h - 3E) - 2\delta \le c.$$

- **区分**：Hadamard/Minkowski 格不等式、CM 椭圆曲线与形式群、Deligne 定理、Euler 系统框架全都是 20 世纪算术几何的经典巨石；**该证明最惊人的新组合**是把“短形式指数上界（A）”、“二阶矩有效秩（B）”、“Euler 系统整性体积下界（C）”精准缝合到同一组参数 $(D, n, c, h, m, \mathrm{rem}, E, \delta, b)$ 上！

### 第 5 站：主不等式 (M) 消去 $h$、Landau 正性与推广到 GRH

**第一步：代数串接，消去共有未知主项 $h$**

把定理 C 与定理 A 围绕账本量 $c$ 直接首尾相连：

$$D(h - 3E) - 2\delta \;\le\; c \;\le\; n\big(h - m\,\mathrm{rem} + E\big).$$

把 $h$ 移到左侧、其余移到右侧：

$$(D - n)\,h \;\le\; -n m\,\mathrm{rem} + (n + 3D)\,E + 2\delta.$$

利用 $n \le D$（故 $n + 3D \le 4D$）并代入定理 B 的 $D - n \le \frac{4}{b^2} D$（以及当 $h \ge 0$ 时 $(D - n)h \le \frac{4}{b^2} D h$ —— 注意真正消去 $h$ 的标准方式是**反解 $\mathrm{rem}$ 上界**！）：把上式对 $n m\,\mathrm{rem}$ 求解：

$$n m\,\mathrm{rem} \;\le\; (n - D)\,h + (n + 3D)\,E + 2\delta.$$

看到那一项 **$(n - D)\,h$** 了吗？因为定理 B 保证 $n \le D$，当 $h \ge 0$ 时，**$(n - D)\,h \le 0$ 根本就是非正的，直接扔掉！！**（这比单纯“近似消去”还要狠——连 $\frac{4}{b^2} D h$ 都无需保留！当然在另一符号方向或带 $h$ 归一化误差项时，需要用 $n \ge (1 - 4/b^2)D$ 把分母 $n$ 从下方控住，保证除以 $nm$ 后左侧不坍缩！）

具体地，两边同除以 $nm$ 并代入 $n \ge (1 - 4/b^2)D$：

$$\mathrm{rem} \;\le\; \frac{n + 3D}{nm}\,E + \frac{2\delta}{nm} \;\le\; \frac{4 E + 2\delta/D}{\big(1 - 4/b^2\big) m}.$$

这就是**主不等式 (M)** 的核心机制（具体常数随各段误差归并方式略有变动，但结构完全一致）：

$$\text{当 } h \ge 0 \text{ 且 } n \le D \text{ 时，}(n - D)h \le 0 \text{ 把共有未知主项 } h \text{ 彻底吞掉；}$$

$$\text{而 } n \ge (1 - 4/b^2)D \text{ 防止分母 } n \text{ 趋于零!}$$

（如果原证明中定理 A 或 C 带着微小的比例系数差，则残余的 $\frac{4}{b^2}h$ 可靠选大 $b$ 压到远小于主项，核心思想一脉相承。）

**第二步：转化为惰性素数平滑余项 $R_d(x) \le x^{-1/2 + \varepsilon}$**

把主不等式 (M) 代回第 2 站的双截点恒等式（其中 $m \asymp \sqrt{x}$），由于第二截点已被经典固定模 PNT 控制，立刻得出目标判别式族上惰性素数平滑余项的平方根界：

$$R_d(x) \le x^{-1/2 + \varepsilon} \qquad (\text{任意 } \varepsilon \gt 0 \text{，对足够大的 } x).$$

**第三步：反抵消 + Landau 正性 + 函数方程对称 $\implies$ RH**

假设为了反证，Riemann $\zeta(s)$ 存在某个位于临界线右侧的非平凡零点 $\rho_0 = \beta_0 + i\gamma_0$，满足 $\beta_0 \gt 1/2$。

1. **反抵消（no-cancellation）与二次扭转零密度**：在通过基模 $Q = 18480$ 筛选出的大量虚二次域 $\mathbb{Q}(\sqrt{-d})$ 中，借由二次扭转零密度估计排除大多数 $L(s,\chi_{-d})$ 上的异常干扰零点，确保 $\rho_0$ 的贡献不会被其他零点在组合余项 $R_d(x)$ 中长期精确抵消。
2. **Landau 正性定理**：利用 Dirichlet 级数非负系数在实轴上的奇点性质（[数论 02s](../../number-theory/docs/02s-pnt-perron-zero-free-landau.md)），$\beta_0 \gt 1/2$ 强迫某类非负组合或平滑余项 $R_d(x)$ 无法以 $O(x^{-1/2 + \varepsilon})$ 衰减（选 $0 \lt \varepsilon \lt \beta_0 - 1/2$ 时，会出现 $x^{\beta_0 - 1 - \varepsilon}$ 量级的下界，若按绝对余项记号则直接与 $x^{-1/2+\varepsilon}$ 矛盾！）。
3. **函数方程对称**：排除了一切 $\mathrm{Re}(\rho) \gt 1/2$ 的非平凡零点后，由函数方程 $\xi(s) = \xi(1-s)$（[数论 02](../../number-theory/docs/02-analytic-continuation-functional-equation.md)），任何 $\mathrm{Re}(\rho) \lt 1/2$ 的零点都对称对应一个 $\mathrm{Re}(1-\rho) \gt 1/2$ 的零点，亦不存在！于是 **RH** 得证！

**第四步：推广到任意本原 Dirichlet 特征 $\chi \bmod q$（GRH）**

想证明任意模 $q$ 的本原 Dirichlet 特征 $\chi \bmod q$ 的 $L(s,\chi)$ 也满足 GRH，无需重造一套理论！只需把第 3 站的基模 $Q = 18480$ 替换为**合模**：

$$Q' = \operatorname{lcm}(18480, q).$$

因为 $18480 \mid Q'$，所有第 3、4 站需要的局部符号、分歧控制与 Theta 提升非零性条件**全部原封不动继承**；同时因为 $q \mid Q'$，特征 $\chi \bmod q$ 在按模 $Q'$ 筛选的同余类上变为常值特征，可以直接装进惰性素数平滑余项与双截点恒等式里！重复完全相同的 (M) → 平方根界 → 反抵消 → Landau 正性 → 函数方程 $\Lambda(s,\chi) = W(\chi)\Lambda(1-s,\bar\chi)$ 流程，即排除一切 $\mathrm{Re}(\rho) \ne 1/2$ 的非平凡零点，得到 **GRH**！

---

## 5. 结论、方法论定位与审慎注记

**哪些是“经典标准工具”，哪些是“该证明的新组合”？**

- **经典标准工具**：Hadamard 乘积与显式公式、Perron/Vaughan 型双截点、固定模 PNT、Landau 正性定理、二次扭转零密度估计、Howe 对偶对与 Kudla 跷跷板恒等式、Minkowski/Hermitian 格行列式账本、CM 椭圆曲线与导数、Deligne 定理与 Euler 系统框架。
- **该证明的新组合**：
  1. 选定 $Q = 18480$（及一般模 $Q' = \operatorname{lcm}(18480, q)$）作为统一局部条件的“万能底座”；
  2. 把酉群 Theta 提升跷跷板、二次扭转零密度与惰性素数双截点 $m \asymp \sqrt{x}$ 精密耦合；
  3. 围绕同一个未知主项 $h$ 构造定理 A、B、C，利用 $(n-D)h \le 0$ 彻底吞掉未知主项而不用直接估计它。

> **注记（审慎看待进展）**：如第 2.1 节所述，Alpöge 与 Claude 的证明以及 Sernau 等人的精简版已在 Lean 中完成形式化核验并经 Rubinstein 独立核对精简逻辑；但按照 Clay 数学研究所的立场，从形式化代码迈向人类数学界完全消化、同行评议并完成千禧年奖项的独立审查，仍是一个正在进行中的历史进程。在阅读导图时，应同时关注每个具体不等式常数的隐含假设（特别是 $h$ 的正负号与 $b, E, \delta$ 在极限下的定量依赖）。

---

## 6. 前置知识清单对照表

下表把 [riemann-proof-atlas](https://goldengrape.github.io/riemann-proof-atlas/) 86 节点图谱的主要知识聚类，精确映射到本仓库 5 本数学书的对应章节，并标注大学工科本科数学直接覆盖的部分：

| 图谱知识聚类 | 关键概念 | 本仓库对应章节链接 | 工科本科数学覆盖度 |
| :--- | :--- | :--- | :--- |
| 复分析与 $\zeta/L$ 基础 | 欧拉乘积、函数方程、Hadamard 乘积 | [数论 01](../../number-theory/docs/01-riemann-zeta-euler-product.md)、[02](../../number-theory/docs/02-analytic-continuation-functional-equation.md)、[03](../../number-theory/docs/03-dirichlet-characters-and-l-functions.md)、[分析 04](../../analysis-pde/docs/04-advanced-complex-analysis-tools.md) | 复变函数（留数、Gamma 函数）覆盖约 60% |
| 解析数论工具箱 | PNT、Perron 公式、Landau 正性、Möbius 反演、零密度 | [数论 02s](../../number-theory/docs/02s-pnt-perron-zero-free-landau.md)、[03s](../../number-theory/docs/03s-mobius-reciprocity-zero-density.md) | 积分估计与级数收敛覆盖约 30% |
| 测度、算子与积分核 | $L^2$ 空间、Hilbert–Schmidt 核、Fubini 换序 | [分析 01](../../analysis-pde/docs/01-measure-lebesgue-lp.md)、[02](../../analysis-pde/docs/02-hilbert-spaces-spectral-theory.md)、[03](../../analysis-pde/docs/03-integral-kernels-hilbert-schmidt.md) | 微积分（二重积分、内积空间）覆盖约 50% |
| 模形式、酉群与跷跷板 | 酉群分类、Poincaré 级数展开、Theta 提升、Kudla 跷跷板 | [数论 07](../../number-theory/docs/07-modular-forms-and-modularity.md)、[07s](../../number-theory/docs/07s-unitary-dual-pairs-theta-lifts-seesaw.md)、[08](../../number-theory/docs/08-cuspidal-automorphic-representations.md) | 线性代数（Hermitian 矩阵、惯性定律）覆盖约 25% |
| 抽象代数与伽罗瓦表示 | 群作用、商环、有限域、Galois 理论、复表示 | [抽代 01](../../abstract-algebra/docs/01-groups-quotients-actions.md)、[02](../../abstract-algebra/docs/02-rings-ideals-primes.md)、[04](../../abstract-algebra/docs/04-finite-fields.md)、[05](../../abstract-algebra/docs/05-galois-theory.md)、[06](../../abstract-algebra/docs/06-group-representations.md) | 线性代数覆盖特征值与基变换，约 15% |
| 数域、格与行列式账本 | Dedekind $\zeta$、Minkowski 定理、Hermitian 格体积 | [数论 04](../../number-theory/docs/04-number-fields-and-dedekind-zeta.md)、[04s](../../number-theory/docs/04s-minkowski-hermitian-lattices-determinant-ledger.md) | 行列式与 Hadamard 不等式覆盖约 35% |
| 拓扑、上同调与 Euler 系统 | 群上同调、Selmer 群、Deligne 定理、Euler 系统 | [拓扑 01](../../topology/docs/01-point-set-topology.md)、[03](../../topology/docs/03-homology-and-cohomology.md)、[数论 05](../../number-theory/docs/05-galois-representations-artin-l-functions.md)、[05s](../../number-theory/docs/05s-galois-cohomology-selmer-euler-systems.md) | 几乎全新（仅需线性代数秩-零度定理辅助理解 Selmer 模型） |
| 椭圆曲线、CM 与平展上同调 | CM 椭圆曲线、形式群、Hasse–Weil Zeta、$\ell$-进上同调 | [代几 02](../../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md)、[02s](../../algebraic-geometry/docs/02s-cm-elliptic-curves-formal-groups.md)、[04](../../algebraic-geometry/docs/04-point-counting-hasse-weil-zeta.md)、[06](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md) | 几乎全新（需逐章补课） |

---

## 7. 小结

整条论证链可以用一句极短的逻辑箭线铭记在脑海里：

$$\text{假设存在 }\beta_0 \gt \frac{1}{2}\text{ 零点} \;\xrightarrow{\;\text{Landau + 反抵消}\;}\; R_d(x)\text{ 突破 }x^{-1/2+\varepsilon} \;\xleftarrow{\;\text{双截点 }m\asymp\sqrt{x}\;}\; \text{主不等式 (M)} \;\xleftarrow{\;\text{A+B+C 消去 }h\;}\; Q'= \operatorname{lcm}(18480,q)\text{ 上的跷跷板与 CM 格。}$$

只要记住“**用跷跷板把连续解析周期变成紧致格有限求和，用 A/B/C 三条不等式消去未知主项 $h$，再用双截点与 Landau 正性完成反证**”，你就抓住了 Alpöge (2026) 图谱最核心的灵魂。

---

## 自检问题

**1.** 给定定理 A：$c \le n(h - m\,\mathrm{rem} + E)$，定理 B：$n \ge (1 - 4/b^2)D$（且 $n \le D$），定理 C：$D(h - 3E) - 2\delta \le c$。假设 $h \ge 0$、$E, \delta, m \gt 0$、$b \gt 2$。请完整推导主不等式 (M) 的上界形式；如果改成**不能假设 $h \ge 0$**（只知道 $\lvert h \rvert \le H$），多出的残余项是什么？如何控制它？

<details markdown="1"><summary>点击显示答案</summary>

串接定理 C 与定理 A：

$$D(h - 3E) - 2\delta \le n(h - m\,\mathrm{rem} + E).$$

把含 $m\,\mathrm{rem}$ 的项移到左侧、其余移到右侧：

$$n m\,\mathrm{rem} \le (n - D)\,h + (n + 3D)\,E + 2\delta.$$

利用 $n \le D$ 得 $n + 3D \le 4D$，因此

$$n m\,\mathrm{rem} \le (n - D)\,h + 4DE + 2\delta.$$

**情形一（$h \ge 0$）**：因 $n - D \le 0$，必有 $(n - D)\,h \le 0$，直接丢弃该项。两边同除以 $nm \gt 0$ 并利用定理 B 的 $n \ge (1 - 4/b^2)D$（当 $b \gt 2$ 时 $1 - 4/b^2 \gt 0$）：

$$\mathrm{rem} \le \frac{4DE + 2\delta}{nm} \le \frac{4E + 2\delta/D}{(1 - 4/b^2)\,m}.$$

**情形二（仅知 $\lvert h \rvert \le H$）**：因 $0 \le D - n \le \frac{4}{b^2} D$，故 $(n - D)h \le (D - n)\lvert h \rvert \le \frac{4}{b^2} D H$。于是得到带残余项的界：

$$\mathrm{rem} \le \frac{\frac{4}{b^2}H + 4E + 2\delta/D}{(1 - 4/b^2)\,m}.$$

控制方式：只需要把二阶矩控制参数 $b$ 选取为足够大（例如使 $b^2 \gg H / E$，即 $4H/b^2 \le E$），该残余项就会被吸收进 $E$ 中！因此不论符号如何，定理 B 都是消去/压制 $h$ 的关键阀门。$\square$

</details>

**2.** 在主不等式 (M) 给出形如 $\mathrm{rem}(m) \le C/m$ 的上界后，假设第 2 站的双截点恒等式把平滑余项 $R_d(x)$ 拆成两项：$\lvert R_d(x)\rvert \le C_1\,\mathrm{rem}(m) + C_2\,\frac{m}{x}\,x^\varepsilon$（其中第二项由经典固定模 PNT 控住）。求解使总上界最小的最优截点 $m$，并计算它给出的 $R_d(x)$ 上界幂次。

<details markdown="1"><summary>点击显示答案</summary>

记待最小化函数为（对固定的大 $x$ 与 $\varepsilon \gt 0$）：

$$F(m) = \frac{C_1 C}{m} + C_2 x^{-1+\varepsilon} m \qquad (m \gt 0).$$

由 AM-GM 不等式（或直接求导 $F'(m) = -\frac{C_1 C}{m^2} + C_2 x^{-1+\varepsilon} = 0$），两项相等时达到全局最小值：

$$\frac{C_1 C}{m} = C_2 x^{-1+\varepsilon} m \implies m^2 = \frac{C_1 C}{C_2}\,x^{1 - \varepsilon} \implies m^* = \sqrt{\frac{C_1 C}{C_2}}\,x^{\frac{1}{2} - \frac{\varepsilon}{2}}.$$

（在忽视 $x^\varepsilon$ 微调因子时，这就是 $m \asymp \sqrt{x}$！）将 $m^*$ 代回 $F(m)$ 得最小上界：

$$F(m^*) = 2\sqrt{C_1 C C_2}\,x^{-\frac{1}{2} + \frac{\varepsilon}{2}} \ll x^{-\frac{1}{2} + \varepsilon}.$$

这清晰展示了为何双截点一定要平衡在 $m \asymp \sqrt{x}$：一旦偏离到 $m = x^\alpha$（$\alpha \ne 1/2$），总上界幂次 $\max(-\alpha,\, \alpha - 1)$ 必然严格大于 $-1/2$，再也无法用 Landau 正性排除所有 $\mathrm{Re}(\rho) \gt 1/2$ 的零点！$\square$

</details>

**3.** 设 $\zeta(s)$ 存在一个位于临界带内、但不在临界线上的非平凡零点 $\rho_0 = \beta_0 + i\gamma_0$，且 $\beta_0 \lt 1/2$。说明为什么只证明“不存在 $\mathrm{Re}(\rho) \gt 1/2$ 的零点”就已经自动排除 $\rho_0$；如果是 $\chi \bmod q$ 的非实 Dirichlet 特征 $L(s, \chi)$，同样的论证应该如何表述？

<details markdown="1"><summary>点击显示答案</summary>

对于 Riemann $\zeta(s)$，完备化函数 $\xi(s) = \frac{1}{2}s(s-1)\pi^{-s/2}\Gamma(s/2)\zeta(s)$ 满足对称函数方程 $\xi(s) = \xi(1 - s)$。又因为 $\Gamma(s/2)$ 在临界带 $0 \lt \mathrm{Re}(s) \lt 1$ 内没有零点也没有极点，故 $\rho_0$ 是 $\zeta(s)$ 的非平凡零点 $\iff \rho_0$ 是 $\xi(s)$ 的零点 $\iff 1 - \rho_0$ 是 $\xi(s)$ 的零点 $\iff 1 - \rho_0$ 是 $\zeta(s)$ 的非平凡零点。若 $\beta_0 = \mathrm{Re}(\rho_0) \lt 1/2$，则 $\mathrm{Re}(1 - \rho_0) = 1 - \beta_0 \gt 1/2$，与已排除的“不存在 $\mathrm{Re}(\rho) \gt 1/2$ 的零点”矛盾！

对于**非实本原** Dirichlet 特征 $\chi \bmod q$，函数方程联系的是**两个**不同的 $L$-函数：

$$\Lambda(s, \chi) = W(\chi)\,\Lambda(1 - s, \bar\chi), \qquad \lvert W(\chi)\rvert = 1.$$

因此若 $L(s, \chi)$ 有零点 $\rho_0$ 满足 $\mathrm{Re}(\rho_0) \lt 1/2$，函数方程推出的是 **$L(s, \bar\chi)$** 有零点 $1 - \rho_0$ 满足 $\mathrm{Re}(1 - \rho_0) \gt 1/2$！也可以进一步取共轭（因 $\overline{L(s, \bar\chi)} = L(\bar s, \chi)$），等价地推出 $L(s, \chi)$ 自身在 $1 - \overline{\rho_0}$ 处有零点，且 $\mathrm{Re}(1 - \overline{\rho_0}) = 1 - \mathrm{Re}(\rho_0) \gt 1/2$！因此在对**单个**本原 $\chi$ 证明不存在 $\mathrm{Re}(\rho) \gt 1/2$ 零点后（或同时对所有本原特征成立），$\mathrm{Re}(\rho) \lt 1/2$ 的零点也必然全部被排除。$\square$

</details>

**4.** 在第 5 站推广到任意本原 Dirichlet 特征 $\chi \bmod q$ 的 GRH 时，为什么合模取 $Q' = \operatorname{lcm}(18480, q)$ 而不是只取 $q$、也不是取 $18480 \cdot q$？请从整除关系与效率两方面解释。

<details markdown="1"><summary>点击显示答案</summary>

**为什么不能只取 $q$**：因为基模 $18480 = 2^4 \cdot 3 \cdot 5 \cdot 7 \cdot 11$ 封装了第 3、4 站全套算术机器所需的局部控制条件（例如 $2, 3, 5, 7, 11$ 处的分歧类型、局部根数、Theta 提升与 CM 形式非零性以及小素数处整除余量）。如果 $q = 13$ 而只取模 $13$，所有在小素数处的局部前提都会失效。必须保证 **$18480 \mid Q'$**。

**为什么同时要求 $q \mid Q'$**：只有当 $q \mid Q'$ 时，同余类 $p \equiv a \pmod{Q'}$ 才能唯一确定 $p \bmod q$，从而使本原特征 $\chi(p)$ 在每个按模 $Q'$ 划分的同余类上保持常值，能够与惰性素数筛选条件无缝叠加并塞进双截点恒等式。

**为什么取最小公倍数 $\operatorname{lcm}(18480, q)$ 而不是乘积 $18480 \cdot q$**：最小公倍数已经同时满足 $18480 \mid Q'$ 和 $q \mid Q'$；若 $\gcd(18480, q) \gt 1$，取乘积会平白引入多余的素数幂因子，增大水平/导子、浪费常数甚至导致某些局部条件（如 $2$-进精密指数或无平方因子条件）变得不必要地复杂。因此 $\operatorname{lcm}(18480, q)$ 是同时满足两侧整除要求的最小基模。$\square$

</details>

**5.** 假设有人说：“Alpöge 的证明直接用 Euler 系统算出了 $\zeta(s)$ 的每个零点位置。”请根据本文拆解，指出这句话错在哪里，并准确说出 Euler 系统、Kudla 跷跷板与 Landau 正性各自在证明链里承担的精确分工。

<details markdown="1"><summary>点击显示答案</summary>

这句话完全搞混了逻辑层级：Euler 系统**从不直接定位单个 $\zeta(s)$ 零点**，它作用于**算术侧**（Galois 上同调类、Selmer 群规模与局部指数），只负责为第 4 站 Hermitian 格上的账本提供**下界**（定理 C）。

三个工具的精确分工如下：

- **Kudla 跷跷板（第 3 站）**：充当“翻译器”——把非紧不定酉群上与二次扭转、惰性素数相关的连续解析周期，精确翻写成紧致正定酉群格点类上的有限维矩阵求和。
- **Euler 系统（第 4 站）**：充当“下界引擎”——结合 CM 整形式与 Deligne 表示，通过控制 Selmer 群规模与局部可除指数，给出 Hermitian 格行列式账本量的体积下界 $D(h - 3E) - 2\delta \le c$（定理 C），并与定理 A/B 协作消去未知主项 $h$。
- **Landau 正性（第 5 站）**：充当“反证撞针”——它根本不碰矩阵或上同调，而是纯粹在解析侧把“假设存在 $\mathrm{Re}(\rho_0) \gt 1/2$ 零点”翻译成余项 $R_d(x)$ 无法以 $O(x^{-1/2+\varepsilon})$ 衰减的下界，最终与主不等式 (M) 推出的平方根上界正面相撞产生矛盾！$\square$

</details>

## 参考

- [riemann-proof-atlas](https://goldengrape.github.io/riemann-proof-atlas/)（86 节点知识图谱与五站主线导航站，本文核心对照源）.
- L. Alpöge & Claude (2026), Lean formalization of the Riemann Hypothesis and Generalized Riemann Hypothesis for Dirichlet $L$-functions；以及 L. Sernau 等人精简重构版本 `grh-lean` 与 M. Rubinstein（University of Waterloo, 2026）独立核验与导读文稿。
- Clay Mathematics Institute (2026 年 11 月声明)：关于计算机形式化核验、人工阐释与千禧年奖项独立评议程序的说明。
- 本仓库解析数论主线：[第 1 章](../../number-theory/docs/01-riemann-zeta-euler-product.md)、[第 2 章](../../number-theory/docs/02-analytic-continuation-functional-equation.md)、[第 2s 章](../../number-theory/docs/02s-pnt-perron-zero-free-landau.md)、[第 3 章](../../number-theory/docs/03-dirichlet-characters-and-l-functions.md)、[第 3s 章](../../number-theory/docs/03s-mobius-reciprocity-zero-density.md)。
- 本仓库算术几何与自守形式支撑：[第 4 章](../../number-theory/docs/04-number-fields-and-dedekind-zeta.md)、[第 4s 章](../../number-theory/docs/04s-minkowski-hermitian-lattices-determinant-ledger.md)、[第 5s 章](../../number-theory/docs/05s-galois-cohomology-selmer-euler-systems.md)、[第 7 章](../../number-theory/docs/07-modular-forms-and-modularity.md)、[第 7s 章](../../number-theory/docs/07s-unitary-dual-pairs-theta-lifts-seesaw.md)、[第 8 章](../../number-theory/docs/08-cuspidal-automorphic-representations.md)、[代数几何第 2s 章](../../algebraic-geometry/docs/02s-cm-elliptic-curves-formal-groups.md)、[第 6 章](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)。
- 本仓库分析支撑：[分析与 PDE 第 3 章](../../analysis-pde/docs/03-integral-kernels-hilbert-schmidt.md)、[第 4 章](../../analysis-pde/docs/04-advanced-complex-analysis-tools.md)。
