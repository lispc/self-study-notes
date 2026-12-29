# 函数域朗兰兹、Drinfeld 模与 Shtuka 入门

> **路线图位置**：数论与自守形式 · 第六篇（算术几何、特殊值与现代大猜想）· 第 27 章（紧接[第 26 章 $p$-进 Hodge 理论](./26-p-adic-hodge-fontaine-mazur-weight-monodromy.md)，正面揭示为什么全局朗兰兹互反律与推广 Ramanujan 猜想早在函数域上全线告破）
> **前置知识**：[第 4 章 代数数域与 Dedekind $\zeta$ 函数](./04-number-fields-and-dedekind-zeta.md)、[第 6 章 $p$-进数、阿代尔环与 Tate 论文](./06-p-adic-numbers-adeles-tate-thesis.md)、[第 8 章 $\mathrm{GL}_n$ 尖点自守表示](./08-cuspidal-automorphic-representations.md)、[第 8s 章 局部朗兰兹对应、Weil–Deligne 群与 Arthur 猜想](./08s-local-langlands-weil-deligne-arthur.md)、[第 9 章 朗兰兹互反律、大黎曼猜想与函子性](./09-langlands-reciprocity-and-grh.md)、[第 18 章 局部与全局类域论](./18-class-field-theory-chebotarev.md)、[第 26 章 $p$-进 Hodge 理论、Fontaine–Mazur 猜想与权单值猜想](./26-p-adic-hodge-fontaine-mazur-weight-monodromy.md)；[代数几何第 2 章 椭圆曲线与阿贝尔簇](../../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md)、[第 5 章 Weil 猜想](../../algebraic-geometry/docs/05-weil-conjectures.md)、[第 6 章 Weil 上同调与 étale 上同调](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)；[拓扑学第 4 章 Lefschetz 不动点定理](../../topology/docs/04-lefschetz-fixed-point-theorem.md)。
> **学习目标**：掌握数域与全局函数域的“罗塞塔石碑”对照，看透函数域独有的两大几何“作弊器”（全局 Frobenius 自同态与真二维曲面 $C \times_{\mathbb{F}_q} C$）；理解 Drinfeld 模的解析格构造（指数函数 $e_\Lambda(z)$）与扭多项式代数定义 $K\{\tau\}$，通过 Carlitz 模算例打通函数域显式类域论，理解 Drinfeld 如何证明 $\mathrm{GL}_2$ 全局朗兰兹对应及高秩的 $\infty$ 不对称瓶颈；掌握带两条“腿”的秩 $r$ Shtuka 定义、秩 $1$ 与 Lang 同源的等价、模叠 $\mathrm{Sht}_r \to C \times C$ 上同时承载 Hecke 作用与 $G_F \times G_F$ 作用并靠双迹公式与 Deligne 纯度定理证明 L. Lafforgue 定理和推广 Ramanujan 猜想的核心机制，以及 V. Lafforgue 的多腿 $G$-Shtuka 与游走算子（excursion operators）；理解为何这套引擎难以直接照搬至 $\operatorname{Spec}\mathbb{Z}$，以及 Fargues–Fontaine 曲线与 Fargues–Scholze 如何在局部 $p$-进世界重建 Shtuka 奇迹。

---

## 1. 一句话总结

**在全局函数域 $F = \mathbb{F}_q(C)$ 上，全局朗兰兹互反律与推广 Ramanujan 猜想之所以比数域早数十年便全线告破，是因为函数域天然握有两件数域欠缺的几何“作弊器”——全局 Frobenius 自同态 $\mathrm{Frob}_q$ 与真正的二维曲面 $C \times_{\mathbb{F}_q} C$：它们催生了 Drinfeld 模（攻克 $\mathrm{GL}_2$）与带自由移动“双腿”的向量丛 Shtuka（由 L. Lafforgue 攻克全部 $\mathrm{GL}_r$，由 V. Lafforgue 借助多腿 $G$-Shtuka 与游走算子打通全部约化群 $G$），使同一个 $\ell$-进上同调空间同时承载自守侧 Hecke 作用与伽罗瓦侧作用，并借 Deligne 纯度定理顺带秒杀 Ramanujan 猜想；而在局部 $p$-进世界，Fargues–Fontaine 曲线与 Fargues–Scholze（2021）奇迹般地把这套 Shtuka 引擎搬回了混合特征！**

---

## 2. 数域与函数域的罗塞塔石碑：为什么函数域有“作弊器”？

在[第 9 章](./09-langlands-reciprocity-and-grh.md)中，我们看到数域 $\mathbb{Q}$ 上的全局朗兰兹互反律与推广 Ramanujan 猜想至今仍是横亘在 21 世纪数论前沿的巍峨雪山（哪怕对 $\mathrm{GL}_2$ 的一般 Maass 波形，Ramanujan 猜想仍未解决；对一般 $\mathrm{GL}_n$ 更是遥遥无期）。然而，只要把基域从数域切换成**有限域 $\mathbb{F}_q$ 上光滑射影几何连通曲线 $C$ 的函数域 $F = \mathbb{F}_q(C)$**（最基本的例子是射影直线 $\mathbb{P}^1_{\mathbb{F}_q}$ 的有理函数域 $\mathbb{F}_q(T)$），两座大山早在 1974–2018 年间就被彻底夷平。

### 2.1 数域与函数域的罗塞塔石碑

从[第 4 章](./04-number-fields-and-dedekind-zeta.md)与[第 6 章](./06-p-adic-numbers-adeles-tate-thesis.md)的视角看，数域与全局函数域在代数、赋值与阿代尔层面几乎如出一辙：

| 算术层级 | 有理数域 / 一般数域 | 有理函数域 / 一般全局函数域 |
| --- | --- | --- |
| 全局域 | $\mathbb{Q}$（或有限扩张 $K/\mathbb{Q}$） | $F = \mathbb{F}_q(T)$（或曲线函数域 $\mathbb{F}_q(C)$） |
| 整数环（除去无穷远点） | $\mathbb{Z}$（或代数整数环 $\mathcal{O}_K$） | $A = \mathbb{F}_q[T]$（或 $H^0(C \setminus \{\infty\}, \mathcal{O}_C)$） |
| 有限素点 | 素数 $p \in \operatorname{Spec}\mathbb{Z}$ | 首一不可约多项式 $P \in \operatorname{Spec} A$（$C \setminus \{\infty\}$ 的闭点） |
| 无穷远素点 | 阿基米德绝对值 $\infty$（$\lvert n \rvert_\infty$） | 度数赋值 $\infty$（$\lvert a \rvert_\infty = q^{\deg a}$） |
| 无穷远完备化 | 实数域 $\mathbb{R}$ | 形式 Laurent 级数域 $F_\infty = \mathbb{F}_q((1/T))$ |
| 完备代数闭包 | 复数域 $\mathbb{C}$（$\dim_{\mathbb{R}} \mathbb{C} = 2$） | $\mathbb{C}_\infty := \widehat{\overline{F_\infty}}$（$\dim_{F_\infty} \mathbb{C}_\infty = \infty$） |
| 完备化空间几何 | Arakelov 紧化 $\overline{\operatorname{Spec}\mathbb{Z}}$ | 光滑射影曲线 $C / \mathbb{F}_q$ |
| 指数函数与 $\mathrm{GL}_1$ 显式类域论 | $e^{2\pi i z}$、单位根 $\mu_n$ 与 Kronecker–Weber | Carlitz 指数 $e_C(z)$、挠点 $C[a]$ 与 Carlitz–Hayes |
| “秩 $2$ 算术几何对象” | 椭圆曲线 $E \cong \mathbb{C}/\Lambda$ | 秩 $2$ Drinfeld 模 $\phi \leftrightarrow \mathbb{C}_\infty/\Lambda$ |
| 任意秩 $r$ 全局朗兰兹几何引擎 | **未知**（仅局部有 Shimura 簇覆盖部分情形） | **秩 $r$ Shtuka 模叠 $\mathrm{Sht}_r \to C \times_{\mathbb{F}_q} C$** |
| 全局朗兰兹互反律与 Ramanujan | **公开猜想**（$r \ge 2$ 一般情形） | **完全证明**（Drinfeld、L. Lafforgue、V. Lafforgue） |

### 2.2 函数域独有的两大几何“作弊器”

既然两侧的词典如此对称，凭什么函数域能提前几十年全线通关？根本差距不在局部（局部类域论、Tate 论文与阿代尔自守表示的框架在两侧高度平行），而在**全局几何结构**上函数域拥有两件数域根本没有的“作弊器”：

**作弊器一：全局 Frobenius 自同态 $\mathrm{Frob}_q$。**
在特征 $p \gt 0$ 中，任何 $\mathbb{F}_q$-概形 $X$ 都自带一个全局的绝对 Frobenius 态射 $\mathrm{Frob}_q \colon X \to X$（在结构层上为 $x \mapsto x^q$）。这使得我们可以把曲线上的向量丛 $\mathcal{E}$ 做 Frobenius 扭转得到 ${}^{\tau}\mathcal{E}$，进而提出“一个向量丛在除去有限个点后与自身的 Frobenius 扭转同构”这种方程——它本质上是有限域上的“差分/微分方程”。在数域上，$\mathbb{Z}$ 中没有任何非平凡全局环自同态：Frobenius $x \mapsto x^p$ 只各自孤立地活在每个剩余域 $\mathbb{F}_p$ 里，根本无法拼成一个作用在 $\operatorname{Spec}\mathbb{Z}$ 上的全局态射。

**作弊器二：真正的二维曲面 $C \times_{\mathbb{F}_q} C$（乃至任意重乘积 $C^I$）。**
曲线 $C$ 定义在共同的基域 $\mathbb{F}_q$ 上，因此我们可以把 $C$ 与自身做纤维积，得到一张真正的**光滑射影二维曲面** $C \times_{\mathbb{F}_q} C$！这一几何维度跃升带来了两个不可替代的威力：

**1.** 曲面 $C \times_{\mathbb{F}_q} C$ 上可以把“函数域所在的曲线轴”与“参数移动的底空间轴”分开，甚至同时放上两条（或 $n$ 条）各自独立在 $C$ 上移动的“腿”$(x_1, x_2) \in C \times C$，从而在同一个上同调空间上同时激发出**乘积伽罗瓦群 $G_F \times G_F$** 的交换作用。

**2.** 在有限域上的代数簇（及其模叠）上，[代数几何第 5 章](../../algebraic-geometry/docs/05-weil-conjectures.md)的 **Deligne 纯度定理（Weil II）**与[拓扑学第 4 章](../../topology/docs/04-lefschetz-fixed-point-theorem.md)、[代数几何第 6 章](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)的 **Grothendieck–Lefschetz 迹公式**可以直接把上同调迹变成不动点计数，并自动锁定 Frobenius 特征值的绝对值！

反观数域，$\mathbb{Z}$ 是交换环范畴的始对象，普通概形纤维积满足 $\operatorname{Spec}\mathbb{Z} \times_{\operatorname{Spec}\mathbb{Z}} \operatorname{Spec}\mathbb{Z} \cong \operatorname{Spec}\mathbb{Z}$——乘完之后仍然只是一维！下面缺少一个真正的“一元域 $\mathbb{F}_1$”把 $\operatorname{Spec}\mathbb{Z}$ 撑成二维曲面 $\operatorname{Spec}\mathbb{Z} \times_{\mathbb{F}_1} \operatorname{Spec}\mathbb{Z}$。正是这两件作弊器，支撑起了下面整套 Drinfeld 模与 Shtuka 理论。

---

## 3. Drinfeld 模：函数域上的“椭圆曲线”与 $\mathrm{GL}_2$ 朗兰兹

1974 年，年仅 20 岁的 Vladimir Drinfeld 发表了里程碑论文 *Elliptic modules*，用一种惊人的方式在函数域上重建了“椭圆曲线”甚至“任意秩 $r$ 的广义椭圆曲线”——后人称之为 **Drinfeld 模（Drinfeld modules）**。

### 3.1 解析动机：从复平面格 $\mathbb{C}/\Lambda$ 到 $\mathbb{F}_q$-线性整函数 $e_\Lambda(z)$

先回忆复数域上的椭圆曲线（[代数几何第 2 章](../../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md)）：在 $\mathbb{C}$ 中任取一个秩 $2$ 离散 $\mathbb{Z}$-格 $\Lambda = \mathbb{Z}\omega_1 \oplus \mathbb{Z}\omega_2$，Weierstrass 映射 $z \mapsto (\wp_\Lambda(z), \wp'_\Lambda(z))$ 把复环面 $\mathbb{C}/\Lambda$ 映成平面三次曲线 $E(\mathbb{C})$，整数乘法 $z \mapsto n z$ 诱导同源 $[n] \colon E \to E$（次数 $n^2$），其核 $E[n] \cong (\mathbb{Z}/n\mathbb{Z})^2$。注意在 $\mathbb{C}$ 上只能取秩 $2$ 的离散 $\mathbb{Z}$-格，因为 $\dim_{\mathbb{R}} \mathbb{C} = 2$。

现在换到函数域的复平面 $\mathbb{C}_\infty = \widehat{\overline{F_\infty}}$（其中 $A = \mathbb{F}_q[T]$，$F = \mathbb{F}_q(T)$，$F_\infty = \mathbb{F}_q((1/T))$，$\lvert a \rvert_\infty = q^{\deg a}$）。由于 $\mathbb{C}_\infty$ 在 $F_\infty$ 上是**无穷维**的，我们可以任取一个**任意有限秩 $r \ge 1$ 的离散 $A$-格** $\Lambda \subset \mathbb{C}_\infty$：即 $\Lambda$ 是自由秩 $r$ 的 $A$-模（$\Lambda \cong A^{\oplus r}$），且任何有界闭球 $\{z \in \mathbb{C}_\infty \colon \lvert z \rvert_\infty \le R\}$ 中仅含有限个 $\Lambda$ 的元素。

模仿正弦函数的无穷乘积 $\sin(\pi z) = \pi z \prod_{n \neq 0}(1 - z/n)$，构造与格 $\Lambda$ 关联的**格指数函数（lattice exponential function）**：

$$e_\Lambda(z) := z \prod_{\lambda \in \Lambda \setminus \{0\}} \left(1 - \frac{z}{\lambda}\right).$$

在非阿基米德分析与特征 $p$ 的双重魔法下，$e_\Lambda(z)$ 展现出三条惊人性质：

**1. 整函数与解析一致化。** 因为 $\Lambda$ 离散，当 $\lambda$ 跑遍 $\Lambda \setminus \{0\}$ 时 $z/\lambda \to 0$，由非阿基米德无穷乘积收敛准则，$e_\Lambda(z)$ 在整个 $\mathbb{C}_\infty$ 上局部一致收敛为整函数，其零点集恰为 $\Lambda$ 且全为单零点；再由非阿基米德 Newton 多边形理论，任何非常数整函数都在代数闭完备域 $\mathbb{C}_\infty$ 上取遍所有值，因此它诱导出满射解析同构 $\mathbb{C}_\infty/\Lambda \xrightarrow{\sim} \mathbb{C}_\infty$。

**2. $\mathbb{F}_q$-线性（可加性）！** 这是特征 $p$ 带来的核心奇迹：对任意 $z_1, z_2 \in \mathbb{C}_\infty$ 与 $c \in \mathbb{F}_q$，

$$e_\Lambda(z_1 + z_2) = e_\Lambda(z_1) + e_\Lambda(z_2), \qquad e_\Lambda(c z) = c\, e_\Lambda(z).$$

为什么无穷乘积居然满足加法分配律？取递增的有限 $\mathbb{F}_q$-子空间 $\Lambda_n := \{\lambda \in \Lambda \colon \lvert \lambda \rvert_\infty \le q^n\}$，其对应的截断多项式 $P_n(z) := z \prod_{0 \neq \lambda \in \Lambda_n}(1 - z/\lambda)$ 的零点集恰好是一个有限维 $\mathbb{F}_q$-向量空间 $\Lambda_n$。对 $\dim_{\mathbb{F}_q} V$ 做归纳（见第 7 节自检题 1）易知：任何以有限维 $\mathbb{F}_q$-子空间 $V$ 为单零点集的多项式 $\prod_{v \in V}(z - v)$ 都只含 $z^{q^i}$ 项，因而是**$\mathbb{F}_q$-线性的**！令 $n \to \infty$ 取极限，$e_\Lambda(z) = \sum_{i=0}^\infty \alpha_i z^{q^i}$ 便天然是 $\mathbb{F}_q$-线性整函数。

**3. 扭曲的 $A$-模结构 $\phi_a(X)$。** 商群 $\mathbb{C}_\infty/\Lambda$ 原本是一个 $A$-模（标量乘法 $z \mapsto a z$，对 $a \in A \setminus \{0\}$）。通过同构 $e_\Lambda \colon \mathbb{C}_\infty/\Lambda \xrightarrow{\sim} \mathbb{C}_\infty$ 把这个 $A$-作用搬运到目标空间 $\mathbb{C}_\infty$ 上，会发生什么？观察 $e_\Lambda(a z)$：它的零点集是 $a^{-1}\Lambda$，在 $e_\Lambda$ 下的像恰好是有限 $\mathbb{F}_q$-子空间 $e_\Lambda(a^{-1}\Lambda/\Lambda)$，基数为 $\#(A/aA)^r = q^{r \deg a}$。定义多项式

$$\phi_a(X) := a X \prod_{0 \neq \alpha \in a^{-1}\Lambda/\Lambda} \left(1 - \frac{X}{e_\Lambda(\alpha)}\right).$$

它同样以有限维 $\mathbb{F}_q$-子空间为单零点集，因此是一个**$\mathbb{F}_q$-线性多项式**（只含 $X^{q^i}$ 项），次数为 $q^{r \deg a}$。复合函数 $\phi_a(e_\Lambda(z))$ 与 $e_\Lambda(a z)$ 具有完全相同的单零点集 $a^{-1}\Lambda$ 以及在 $z=0$ 处相同的导数 $a$，由非阿基米德 Hadamard 乘积唯一性，它们恒等：

$$\boxed{\;e_\Lambda(a z) = \phi_a\bigl(e_\Lambda(z)\bigr), \qquad \deg_X \phi_a(X) = q^{r \deg a}.\;}$$

这个公式是整章第一个核心洞见：**不同于椭圆曲线把 $\mathbb{C}/\Lambda$ 变成几何上弯曲的亏格 $1$ 曲线，函数域上的商群 $\mathbb{C}_\infty/\Lambda$ 在底层代数群上依然只是平直的加法群 $\mathbb{G}_a$，全部格几何信息都被编码进了环同态 $a \mapsto \phi_a(X)$ 所定义的“扭曲 $A$-作用”之中！**

### 3.2 代数定义：扭多项式环 $K\{\tau\}$ 与秩 $r$ Drinfeld 模

摆脱复平面 $\mathbb{C}_\infty$，我们可以把上述结构纯代数地定义在任意特征 $p$ 的域上。设 $K$ 是含 $\mathbb{F}_q$ 的域，配备结构同态 $\gamma \colon A \to K$（称 $\ker\gamma$ 为 $K$ 的 **$A$-特征**：$\ker\gamma = (0)$ 称一般特征，$\ker\gamma = \mathfrak{p}$ 称特征 $\mathfrak{p}$）。

定义**扭多项式环（twisted polynomial ring / Ore 环）** $K\{\tau\}$：其元素为形如 $\sum_{i=0}^n c_i \tau^i$（$c_i \in K$）的有限和，加法逐项相加，乘法由非交换关系

$$\tau \cdot c = c^q \cdot \tau \qquad (\forall\, c \in K)$$

唯一确定。几何上，$\tau$ 就是加法群 $\mathbb{G}_a$ 上的 $q$ 次 Frobenius 自同态 $\tau(X) = X^q$，从而 $K\{\tau\}$ 恰好是 $\mathbb{G}_a/K$ 的全体 $\mathbb{F}_q$-线性自同态环，元素 $f = \sum c_i \tau^i$ 对应多项式 $f(X) = \sum c_i X^{q^i}$，而 $K\{\tau\}$ 的乘法精确对应多项式的**复合**（$(\tau \cdot c)(X) = (c X)^q = c^q X^q = (c^q \cdot \tau)(X)$）。

**定义（秩 $r$ Drinfeld $A$-模，此处取 $A = \mathbb{F}_q[T]$）**：设 $r \ge 1$ 为整数。$K$ 上的一个**秩 $r$ Drinfeld $A$-模**是一个环同态 $\phi \colon A \to K\{\tau\}$（$a \mapsto \phi_a$），满足：

**1.** 对每个 $a \in A$，$\phi_a$ 的常数项（$\tau^0$ 系数，即在 $0$ 处的微分 $D(\phi_a)$）等于 $\gamma(a)$；

**2.** 在生成元 $T$ 上具有精确的 $\tau$-次数 $r$：

$$\boxed{\;\phi_T = \gamma(T) + g_1 \tau + g_2 \tau^2 + \cdots + g_r \tau^r \in K\{\tau\}, \qquad g_r \neq 0.\;}$$

（注：因为 $A = \mathbb{F}_q[T]$ 是自由 $\mathbb{F}_q$-代数，只要给出 $\phi_T$ 就唯一决定了整个环同态 $\phi$，且对任意非零 $a \in A$ 自动有 $\deg_\tau(\phi_a) = r \deg_T(a)$。对于一般全局函数域 $F = \mathbb{F}_q(C)$ 与闭点 $\infty \in C$，取 $A = H^0(C \setminus \{\infty\}, \mathcal{O}_C)$，Drinfeld $A$-模同样定义为环同态 $\phi \colon A \to K\{\tau\}$，满足 $D(\phi_a) = \gamma(a)$ 且 $\deg_\tau(\phi_a) = r \log_q \#(A/aA)$。）

**定理（Drinfeld 解析一致化）**：当 $K = \mathbb{C}_\infty$ 时，格指数映射 $\Lambda \mapsto \phi^\Lambda$ 建立起“$\mathbb{C}_\infty$ 中秩 $r$ 离散 $A$-格的位似类（$\Lambda \sim c\Lambda$，$c \in \mathbb{C}_\infty^\times$）”与“$\mathbb{C}_\infty$ 上秩 $r$ Drinfeld $A$-模的同构类”之间的一一对应。

### 3.3 完整算例（秩 $r = 1$）：Carlitz 模与函数域显式类域论

早在 Drinfeld 之前近四十年，Leonard Carlitz（1935）就已经发现了最简单的秩 $1$ Drinfeld 模——**Carlitz 模（Carlitz module）**。取 $A = \mathbb{F}_q[T]$，$K = F = \mathbb{F}_q(T)$（$\gamma = \mathrm{id}$），定义：

$$C_T := T + \tau, \qquad \text{即 } C_T(X) = T X + X^q.$$

先手算 $C_{T^2}(X)$ 体会扭多项式的复合：

$$C_{T^2}(X) = C_T\bigl(C_T(X)\bigr) = T(T X + X^q) + (T X + X^q)^q = T^2 X + (T + T^q) X^q + X^{q^2}.$$

对任意首一非零多项式 $a \in A$，考察 Carlitz 模的 **$a$-挠点集**：

$$C[a] := \{\alpha \in \overline{F} \colon C_a(\alpha) = 0\}.$$

因为 $C_a(X)$ 的形式导数是常数 $C_a'(X) = a \neq 0$，所以 $C_a(X)$ 是可分多项式，无重根，恰有 $\deg_X C_a = q^{\deg a} = \#(A/aA)$ 个不同根。它们在 $C$ 所赋予的 $A$-模结构下恰好同构于循环 $A$-模 $A/aA$！

现在把这些挠点添到基域 $F = \mathbb{F}_q(T)$ 中，考察有限 Galois 扩张 $F(C[a]) / F$。任意 $\sigma \in \operatorname{Gal}(F(C[a])/F)$ 与 $C_b$（$b \in A$）交换，因此给出一个自然的单同态 $\operatorname{Gal}(F(C[a])/F) \hookrightarrow \operatorname{Aut}_A(A/aA) = (A/aA)^\times$。事实上它精确是满射：

$$\boxed{\;\operatorname{Gal}\bigl(F(C[a]) / F\bigr) \xrightarrow{\;\sim\;} (A/aA)^\times,\;}$$

并且对每一个不整除 $a$ 的首一素多项式 $P \in A$，Frobenius 元满足与分圆域 $\mathrm{Frob}_p(\zeta_n) = \zeta_n^p$ 如出一辙的显式互反律：

$$\mathrm{Frob}_P(\alpha) = C_P(\alpha) \qquad \bigl(\forall\, \alpha \in C[a]\bigr).$$

这背后的原因极其透明：若取 $P = T$，则 $C_T(X) = T X + X^q \equiv X^q \pmod T$；更一般地，对任意首一素多项式 $P \in A$，可以证明 $C_P(X) \equiv X^{q^{\deg P}} \pmod P$！由于 $P \nmid a$，$a$-挠点模 $P$ 两两互异，故模 $P$ 的同余 $\mathrm{Frob}_P(\alpha) \equiv \alpha^{q^{\deg P}} \equiv C_P(\alpha)$ 迫使二者精确相等！

这就是函数域上的 **Kronecker–Weber 定理**（Carlitz–Hayes 定理，对照[第 18 章](./18-class-field-theory-chebotarev.md)）：

**1.** 全体挠点域 $\bigcup_a F(C[a])$ 生成了 $F = \mathbb{F}_q(T)$ 在 $\infty$ 处**驯分歧且不含非平凡常域扩张**的最大阿贝尔扩张（更准确地说，在 $\infty$ 处惰性度为 $1$、分歧群为 $\mathbb{F}_q^\times$ 的“实分圆”对应物）。

**2.** 拼上常域扩张 $\overline{\mathbb{F}}_q \cdot F$ 与在 $\infty$ 处由局部 Lubin–Tate / Carlitz–Hayes 模生成的完全分歧部分，就显式构造出了整个 $F^{\mathrm{ab}}$！正如数域上用 $e^{2\pi i z}$ 的分点（$\mathbb{Q}$）与 CM 椭圆曲线的挠点（虚二次域）实现 Kronecker 青春之梦，函数域上由秩 $1$ Drinfeld 模一举为**所有全局函数域**彻底解决了希尔伯特第十二问题！

### 3.4 Tate 模、模空间与 $\mathrm{GL}_2$ 全局朗兰兹对应（Drinfeld 1974）

回到一般秩 $r \ge 1$ 的 Drinfeld $A$-模 $\phi / K$。任取与 $K$ 的 $A$-特征互素的素理想 $\mathfrak{p} \subset A$（即 $\mathfrak{p} \neq \ker\gamma$）。对每个 $n \ge 1$，$\mathfrak{p}^n$-挠点群 $\phi[\mathfrak{p}^n] := \{\alpha \in \overline{K} \colon \phi_a(\alpha) = 0,\; \forall\, a \in \mathfrak{p}^n\}$ 同构于 $(A/\mathfrak{p}^n)^{\oplus r}$。取逆极限得到 **$\mathfrak{p}$-进 Tate 模**：

$$T_{\mathfrak{p}}(\phi) := \varprojlim_n \phi[\mathfrak{p}^n] \cong A_{\mathfrak{p}}^{\oplus r}, \qquad V_{\mathfrak{p}}(\phi) := T_{\mathfrak{p}}(\phi) \otimes_{A_{\mathfrak{p}}} F_{\mathfrak{p}} \cong F_{\mathfrak{p}}^{\oplus r}.$$

当 $\phi$ 定义在全局函数域 $F$ 上时，绝对伽罗瓦群 $G_F = \operatorname{Gal}(F^{\mathrm{sep}}/F)$ 连续作用在 $V_{\mathfrak{p}}(\phi)$ 上，直接给出一个 **$r$ 维伽罗瓦表示**！

更重要的是，带水平结构 $N$（即附加 $A$-模同构 $(A/NA)^{\oplus r} \xrightarrow{\sim} \phi[N]$，要求 $N$ 至少被两个不同素理想整除从而消去自同构）的秩 $r$ Drinfeld $A$-模存在**精细模空间** $M_A^r(N)$——它是定义在 $\operatorname{Spec} A[1/N]$ 上相对维数为 $r - 1$ 的光滑仿射概形！

当 **$r = 2$** 时，奇迹发生：

**1.** 模空间 $M_A^2(N)$ 是一条**一维光滑曲线**（类比数域上的模曲线 $Y(N)$），其复点（$\mathbb{C}_\infty$-点）由 **Drinfeld 上半平面** $\Omega^2 := \mathbb{C}_\infty \setminus F_\infty$ 模去同余子群 $\Gamma(N) \subset \mathrm{GL}_2(A)$ 一致化！

**2.** 取其紧支 $\ell$-进上同调 $H^1_c\bigl(M_A^2(N)_{\overline{F}}, \overline{\mathbb{Q}}_\ell\bigr)$（其中 $\ell \neq p$）。它同时承载**阿代尔有限部分 $\mathrm{GL}_2(\mathbb{A}_F^\infty)$ 的 Hecke 算子作用**（改变水平结构 $N$）与**绝对伽罗瓦群 $G_F$ 的作用**！

**3.** 通过把该模曲线上的 Grothendieck–Lefschetz 迹公式与 $\mathrm{GL}_2(\mathbb{A}_F)$ 的 Selberg 迹公式逐项比较，再借助 Jacquet–Langlands 的 $\mathrm{GL}_2$ 逆定理，**Drinfeld（1974）**证明了函数域上（无穷远分量为 Steinberg / 特殊表示的）**$\mathrm{GL}_2$ 全局朗兰兹互反律**！

**然而，为什么 Drinfeld 模在 $r \ge 3$ 与一般 $\infty$ 分量处遭遇了瓶颈？**

原因直指两个结构硬伤：

**硬伤一：无穷远素点 $\infty$ 的先天不对称性。** 构造 Drinfeld 模的第一步就是从射影曲线 $C$ 上强行挖掉一个特殊闭点 $\infty$ 来得到仿射环 $A = H^0(C \setminus \{\infty\}, \mathcal{O}_C)$。结果导致模空间 $M_A^r(N)$ 的上同调只能捕捉到在 $\infty$ 处具有特定局部表示（Steinberg/特殊型）的自守表示，而无法处理在 $\infty$ 处任意（例如非分歧）的一般尖点自守表示！

**硬伤二：单腿刚性与高维上同调纠缠。** Drinfeld 模只记录了标量同态 $\gamma \colon A \to K$ 这一条“腿”，上同调上只有单份 $G_F$ 作用；对 $r \ge 3$，模空间 $M_A^r(N)$ 变成 $(r-1)$ 维高维簇，不仅边界紧化与高次上同调远比曲线复杂，更缺少一条独立移动的第二条腿来对称地分解特征空间。

为了彻底解放被钉死的 $\infty$、一次性对称打通所有秩 $r \ge 1$ 与全部素点，Drinfeld 在 1977–1987 年发明了函数域算术几何的终极引擎——**Shtuka**。

---

## 4. Shtuka（带腿向量丛）：对称打通所有 $\mathrm{GL}_r$ 的奇迹引擎

“Shtuka”源自俄语 *штука*（意为“玩意儿/物件”，借自德语 *Stück*），是 Drinfeld 给这个看似古怪却威力无穷的几何对象起的昵称。它的天才之处在于一句话：**不要先挖掉 $\infty$ 再造仿射代数，而是直接在整条光滑射影曲线 $C$ 上定义向量丛，同时让“零点”和“极点”两条腿在 $C$ 上完全对称地自由移动！**

### 4.1 秩 $r$ Shtuka 的精确定义

设 $C$ 是 $\mathbb{F}_q$ 上的光滑射影几何连通曲线，$F = \mathbb{F}_q(C)$。对任意 $\mathbb{F}_q$-概形 $S$，记 $\mathrm{Frob}_S \colon S \to S$ 为 $S$ 上的 $q$ 次绝对 Frobenius 态射。对乘积 $C \times_{\mathbb{F}_q} S$ 上的任意层 $\mathcal{E}$，定义其沿底空间 $S$ 的 **Frobenius 扭转**：

$${}^{\tau}\mathcal{E} := (\mathrm{id}_C \times \mathrm{Frob}_S)^*\mathcal{E}.$$

**定义（$S$ 上的秩 $r$ Shtuka）**：一个定义在底概形 $S$ 上的**秩 $r$ Shtuka（无水平结构版）**由以下数据组成：

**1. 两条自由移动的“腿”（legs）**：一对态射 $0, \infty \colon S \to C$，分别称为**零点腿（zero leg）**与**极点腿（pole leg）**，它们在 $C \times_{\mathbb{F}_q} S$ 中的图记作 $\Gamma_0, \Gamma_\infty$；

**2. 一对秩 $r$ 向量丛**：$C \times_{\mathbb{F}_q} S$ 上两个秩为 $r$ 的局部自由 $\mathcal{O}_{C \times S}$-模 $\mathcal{E}$ 与 $\mathcal{E}'$；

**3. 沿双腿的修改图（modification diagram）**：一对单射层态射

$$\boxed{\;\mathcal{E} \;\stackrel{\text{零点腿 } 0}{\hookrightarrow}\; \mathcal{E}' \;\stackrel{\text{极点腿 } \infty}{\hookleftarrow}\; {}^{\tau}\mathcal{E},\;}$$

满足如下长度 $1$ 条件：
- 上修改 $\mathcal{E} \hookrightarrow \mathcal{E}'$ 在远离 $\Gamma_0$ 处是同构，其余核 $\mathcal{E}'/\mathcal{E}$ 支在 $\Gamma_0$ 上且作为 $\mathcal{O}_{\Gamma_0}$-模是**长度 $1$（秩 $1$）的线丛**；
- 下修改 ${}^{\tau}\mathcal{E} \hookrightarrow \mathcal{E}'$ 在远离 $\Gamma_\infty$ 处是同构，其余核 $\mathcal{E}'/{}^{\tau}\mathcal{E}$ 支在 $\Gamma_\infty$ 上且作为 $\mathcal{O}_{\Gamma_\infty}$-模是**长度 $1$（秩 $1$）的线丛**。

几何上，这个图在远离 $\Gamma_0 \cup \Gamma_\infty$ 的开集上给出了一个同构 $\mathcal{E} \xrightarrow{\sim} {}^{\tau}\mathcal{E}$——也就是说，$\mathcal{E}$ 几乎是一个定义在 $\mathbb{F}_q$ 上的常向量丛，但允许在自由移动的零点腿 $0 \in C$ 处发生一次最简单的“向下跃迁”（零点修改），并在自由移动的极点腿 $\infty \in C$ 处发生一次最简单的“向上跃迁”（极点修改）！

由于零点腿 $0$ 与极点腿 $\infty$ 均是 $S \to C$ 的任意态射，所有秩 $r$ Shtuka 组成的模叠（moduli stack）$\mathrm{Sht}_r$ 天然带有一个到**真二维曲面** $C \times_{\mathbb{F}_q} C$ 的特征态射：

$$(0, \infty) \colon \mathrm{Sht}_r \longrightarrow C \times_{\mathbb{F}_q} C.$$

这个态射是光滑的，相对维数为 **$2(r - 1)$**（直观计数：在零点腿处选一个长度 $1$ 的上修改等价于在纤维 $\mathcal{E}\rvert_{\Gamma_0} \cong k^r$ 中选一条直线，贡献 $\mathbb{P}^{r-1}$ 即维数 $r - 1$；极点腿同样贡献维数 $r - 1$；而 ${}^{\tau}\mathcal{E} \cong \mathcal{E}''$ 的等式恰好切掉向量丛模叠 $\mathrm{Bun}_r(C)$ 自身的维数，留下精确的相对维数 $2(r - 1)$）。

（与 Drinfeld 模的联系：如果强行把极点腿 $\infty \colon S \to C$ **钉死在某个固定闭点 $\infty_0 \in C$**，再限定 $\mathcal{E}$ 在 $\infty_0$ 附近的特殊滤波行为，Shtuka 便退化回 Drinfeld 模！把 $\infty$ 从墙上拔下来放归曲线 $C$ 自由奔跑，正是 Drinfeld 的神来之笔。）

### 4.2 秩 $1$ 热身：Shtuka 一键复原 Lang 同源与全局几何类域论

取最简单的情况 $r = 1$：此时 $\mathcal{E} = \mathcal{L}$ 与 $\mathcal{E}' = \mathcal{L}'$ 都是 $C \times_{\mathbb{F}_q} S$ 上的**线丛**！

让我们逐行解开修改图 $\mathcal{L} \hookrightarrow \mathcal{L}' \hookleftarrow {}^{\tau}\mathcal{L}$：

**1.** $\mathcal{L} \hookrightarrow \mathcal{L}'$ 的余核是 $\Gamma_0$ 上的线丛，这在除子语言下精确等价于 $\mathcal{L}' \cong \mathcal{L}(\Gamma_0)$。

**2.** ${}^{\tau}\mathcal{L} \hookrightarrow \mathcal{L}'$ 的余核是 $\Gamma_\infty$ 上的线丛，精确等价于 $\mathcal{L}' \cong ({}^{\tau}\mathcal{L})(\Gamma_\infty)$。

消去中间线丛 $\mathcal{L}'$，立刻得到一个极其简洁的线丛方程：

$$\boxed{\;({}^{\tau}\mathcal{L}) \otimes \mathcal{L}^{-1} \;\cong\; \mathcal{O}_{C \times S}(\Gamma_0 - \Gamma_\infty).\;}$$

取几何点 $S = \operatorname{Spec}\overline{\mathbb{F}}_q$，考察这个方程在 Picard 簇 $\operatorname{Pic}(C)$ 中的含义：因为 ${}^{\tau}\mathcal{L} = (\mathrm{id}_C \times \mathrm{Frob}_S)^*\mathcal{L}$ 保持线丛次数不变，它在 $\operatorname{Pic}(C)$ 上恰为 Frobenius 自同态 $\mathrm{Frob}_{\mathrm{Pic}}([\mathcal{L}])$。因此上式正是定义在 Picard 簇上的 **Lang 同源（Lang isogeny）**：

$$\mathrm{Lang} \colon \operatorname{Pic}(C) \longrightarrow \operatorname{Pic}^0(C), \qquad [\mathcal{L}] \longmapsto \mathrm{Frob}_{\mathrm{Pic}}([\mathcal{L}]) - [\mathcal{L}] = [0] - [\infty]$$

（在乘法群 $\mathbb{G}_m$ 的类比记号下，它就是经典的 Lang 映射 $x \mapsto x^q x^{-1} = x^{q-1}$；注意在 $\operatorname{Pic}(C)$ 中，Frobenius 拉回 ${}^{\tau}\mathcal{L}$ 保次数而不同于 $q$ 次张量幂 $\mathcal{L}^{\otimes q}$，正是这一区别保证了 $\ker(\mathrm{Lang}) = \operatorname{Pic}^0(C)(\mathbb{F}_q)$ 恰是有限群——函数域的**未分歧类群**！）。

由上述方程，秩 $1$ Shtuka 模叠 $\mathrm{Sht}_1$（取定 $\mathcal{L}$ 的次数后）恰好是 Lang 同源沿 Abel–Jacobi 映射 $C \times C \to \operatorname{Pic}^0(C)$，$(0, \infty) \mapsto \mathcal{O}_C([0] - [\infty])$ 的拉回：它是一个以 $\operatorname{Pic}^0(C)(\mathbb{F}_q)$ 为伽罗瓦群的**有限 étale 阿贝尔覆盖**（相对维数 $2(1-1) = 0$）！固定极点腿 $\infty$ 并允许零点腿 $0$ 在 $C$ 上跑动，得到的正是曲线 $C$ 的最大几何未分歧阿贝尔覆盖；加上水平结构 $N$（允许腿避开除子 $N$ 并在 $N$ 上指定平凡化），就精准复原了射线类群与 **Rosenlicht–Lang 全局几何类域论**（$\mathrm{GL}_1$ 朗兰兹互反律）！

### 4.3 模叠 $\mathrm{Sht}_r \to C \times C$ 如何同时打通全局朗兰兹与推广 Ramanujan 猜想

现在转向一般秩 $r \ge 2$。为了构造出带水平结构 $N$（$N \subset C$ 为有限闭子概形）的精细对象，我们在 Shtuka 上附加一个 $\mathcal{E}\rvert_{N \times S} \xrightarrow{\sim} \mathcal{O}_{N \times S}^{\oplus r}$ 的水平平凡化（要求与修改相容，且腿 $0, \infty$ 落在开曲线 $U = C \setminus N$ 中），记为 $\mathrm{Sht}_{r, N} \to U \times U$。由于模叠 $\mathrm{Sht}_{r, N}$ 本身只是局部有限型的（$\mathcal{E}$ 的次数可任意大，且 Harder–Narasimhan 不稳定度无界），我们需要先对中心（固定一个度数非零的伊代尔 $a \in \mathbb{A}_F^\times$，商掉作用 $a^{\mathbb{Z}}$）取商，再做 **Laurent Lafforgue 的 Harder–Narasimhan 截断（truncation）** $\mathrm{Sht}_{r, N}^{\le p}$ 与光滑紧化。

一旦这座几何舞台搭好，一场震古烁今的三幕剧便顺理成章地上演：

**第一幕：同一个上同调空间，同时承载两组交换作用。**
取 $\mathrm{Sht}_{r, N} / a^{\mathbb{Z}} \to U \times U$ 通用纤维（相对维数 $2(r - 1)$）的中间维紧支 $\ell$-进 étale 上同调 $H^{2r-2}_c\bigl((\mathrm{Sht}_{r, N} / a^{\mathbb{Z}})_{\overline{\eta} \times \overline{\eta}}, \overline{\mathbb{Q}}_\ell\bigr)$（$\ell \neq p$；实际上在 Grothendieck 群中考察交替和 $\sum_i (-1)^i H^i_c$，而尖点部分集中在中间维 $2r - 2$；对 $r = 2$ 时中间维恰好是 $H^2_c$）。令水平 $N$ 趋于无穷取直极限，所得空间同时受到两组完全交换的对称群作用：

**1. 自守侧的 Hecke 作用**：改变水平结构 $N$ 诱导出整个阿代尔群 **$\mathrm{GL}_r(\mathbb{A}_F) / a^{\mathbb{Z}}$** 的光滑 Hecke 作用！

**2. 伽罗瓦侧的“双份”作用 $G_F \times G_F$**：因为两条腿 $(0, \infty)$ 在二维曲面 $U \times U$ 上**独立移动**，底空间的 étale 基本群 $\pi_1(U \times U)$（配合分别沿两条腿移动的**部分 Frobenius** $\mathrm{Frob}_1, \mathrm{Frob}_2$）通过 **Drinfeld 引理（Drinfeld's Lemma）**诱导出乘积群 **$G_F \times G_F$** 的作用！

（Drinfeld 引理是一条极深的算术几何事实：尽管几何上 $\pi_1(U \times_{\mathbb{F}_q} U) \neq \pi_1(U) \times \pi_1(U)$，但只要一个 $\ell$-进表示带有沿第一因子的部分 Frobenius 下降数据，它就必然等价于一个带有 $G_F \times G_F$（精确地说是 Weil 群乘积）作用的表示，从而其不可约直和项必分裂成外部张量积 $\sigma_1 \boxtimes \sigma_2$！）

**第二幕：双迹公式对撞（Grothendieck–Lefschetz vs Arthur–Selberg）。**
任取一条 Hecke 检验函数 $f \in \mathcal{H}\bigl(\mathrm{GL}_r(\mathbb{A}_F)\bigr)$ 以及两个未分歧闭点 $v_1, v_2 \in U$ 处的局部 Frobenius 幂 $\mathrm{Frob}_{v_1}^{m_1} \times \mathrm{Frob}_{v_2}^{m_2}$，计算算子 $f \times (\mathrm{Frob}_{v_1}^{m_1} \times \mathrm{Frob}_{v_2}^{m_2})$ 在截断模叠上同调交替和上的迹：

**1. 几何侧**：应用 **Grothendieck–Lefschetz 迹公式**（[代数几何第 6 章](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)），把上同调迹改写成被该对应固定的 Shtuka 不动点计数，进一步整理为 $\mathrm{GL}_r$ 的扭转轨道积分和。

**2. 自守侧**：将上述轨道积分与 **Arthur–Selberg 迹公式**（见[第 21 章](./21-maass-forms-spectral-theory-trace-formula.md)与[第 8s 章](./08s-local-langlands-weil-deligne-arthur.md)）中对应的截断几何展开项逐项对撞！（这正是 Laurent Lafforgue 耗费数年心血完成的最硬核部分：构造出与 Arthur 截断严格匹配的 Shtuka 模叠紧化与递归边界分析。）

双迹公式对撞的辉煌结局，是把尖点上同调空间彻底拆解成**自守与伽罗瓦严丝合缝的直和分解**（略去半整数 Tate 扭转归一化）：

$$\boxed{\;H^{2r-2}_{c, \mathrm{cusp}} \;\simeq\; \bigoplus_{\pi} \pi \;\boxtimes\; \bigl(\sigma_\pi \boxtimes \sigma_\pi^\vee\bigr),\;}$$

其中 $\pi$ 跑遍 $\mathrm{GL}_r(\mathbb{A}_F) / a^{\mathbb{Z}}$ 上全部尖点自守表示，而 $\sigma_\pi \colon G_F \to \mathrm{GL}_r(\overline{\mathbb{Q}}_\ell)$ 恰好是与之唯一匹配的不可约 $r$ 维 $\ell$-进伽罗瓦表示！之所以在伽罗瓦侧同时冒出 $\sigma_\pi$ 与对偶 $\sigma_\pi^\vee$，几何原因极其直观：**零点腿 $0$**（下修改，对应 $\mathrm{GL}_r$ 标准表示）捕获了 $\sigma_\pi$，而**极点腿 $\infty$**（上修改，对应对偶表示）恰好捕获了 $\sigma_\pi^\vee$！在每一个未分歧闭点 $v$ 处，二者的局部特征多项式精确匹配（即 **Eichler–Shimura / Satake 匹配关系**）：

$$\det\!\bigl(1 - q_v^{-s} \sigma_\pi(\mathrm{Frob}_v)\bigr) = \prod_{i=1}^r \bigl(1 - \alpha_{v, i}(\pi)\, q_v^{-s}\bigr).$$

**第三幕：一石二鸟的双重头奖（Laurent Lafforgue，2002 年菲尔兹奖）。**
上述分解一举摘下了数论界两颗最耀眼的皇冠明珠：

**头奖一：全体 $\mathrm{GL}_r(F)$ 的全局朗兰兹互反律（完全双射）。**
Shtuka 上同调直接实现了最难的“**自守 $\pi \Longrightarrow$ 伽罗瓦 $\sigma_\pi$**”构造。反方向的“**伽罗瓦 $\sigma \Longrightarrow$ 自守 $\pi$**”则借力函数域上的另一大便利：由 Grothendieck 与 Deligne 理论，任何不可约 $r$ 维 $\ell$-进伽罗瓦表示 $\sigma$ 的 $L$-函数 $L(s, \sigma)$（以及对任意更低秩 $r' \lt r$ 的自守表示 $\pi'$ 做扭转得到的 $L(s, \sigma \otimes \sigma_{\pi'})$）都是 $q^{-s}$ 的有理函数，自动满足解析延拓与函数方程！于是对秩 $r$ 做归纳，调用 **Cogdell–Piatetski-Shapiro 逆定理**，立刻把 $\sigma$ 拉回一个唯一的尖点自守表示 $\pi$！由此建立起完整双射：

$$\left\{\begin{array}{c} \mathrm{GL}_r(\mathbb{A}_F) \text{ 的尖点自守表示 } \pi \\ \text{（中心特征有限阶）} \end{array}\right\} \;\longleftrightarrow\; \left\{\begin{array}{c} \text{不可约连续 } r \text{ 维 } \ell\text{-进表示 } \sigma \colon G_F \to \mathrm{GL}_r(\overline{\mathbb{Q}}_\ell) \\ \text{（行列式有限阶，几乎处处未分歧）} \end{array}\right\}.$$

**头奖二：全体 $\mathrm{GL}_r(F)$ 的推广 Ramanujan 猜想（Generalized Ramanujan Conjecture）！**
为什么 Satake 参数 $\alpha_{v, i}(\pi)$ 必然全部落在单位圆上？因为 $\sigma_\pi$（作为 $\sigma_\pi \boxtimes \sigma_\pi^\vee$ 的因子）不是凭空捏出来的抽象群同态，而是**实打实地活在有限域光滑代数簇（紧化 Shtuka 模叠）的 $\ell$-进上同调空间里**！根据 **Deligne 的 Weil II 纯度定理**（[代数几何第 5 章](../../algebraic-geometry/docs/05-weil-conjectures.md)），每个 Frobenius 特征值都是纯权 Weil 数；归一化为单位中心特征后权恰好为 $0$，于是立即强制每个未分歧素点 $v$ 的全部 Satake 参数满足

$$\boxed{\;\lvert \alpha_{v, i}(\pi) \rvert = 1 \qquad (\forall\, i = 1, \dots, r).\;}$$

在数域上连 $\mathrm{GL}_2$ 的 Maass 波形至今都未证完的 Ramanujan 猜想，在全局函数域上就这样顺带着对**所有 $r \ge 1$ 的全部尖点自守表示**一网打尽！

### 4.4 Vincent Lafforgue（2018）：多腿 $G$-Shtuka 与游走算子攻克任意约化群 $G$

把 $\mathrm{GL}_r$ 推广到任意分裂（乃至拟分裂）约化群 $G$（如 $\mathrm{Sp}_{2n}$、$\mathrm{SO}_n$、$E_8$）时，原来的“两腿 Shtuka + 迹公式 + 逆定理”遇到了新障碍：一般群 $G$ 既没有现成的逆定理，单靠标准表示这一个表示也无法确定一个值落在 Langlands 对偶群 ${}^L G$（见[第 8s 章](./08s-local-langlands-weil-deligne-arthur.md)）中的完整参数。

Laurent 的弟弟 **Vincent Lafforgue（2018）**提出了一个极具创造力的全新范式，彻底绕开了迹公式与逆定理：

**1. 任意有限多条腿的 $G$-Shtuka（$C^I$ 上）。** 任取一个有限指标集 $I$ 以及对偶群乘积 $\widehat{G}^I$ 的一个有限维代数表示 $W \in \operatorname{Rep}(\widehat{G}^I)$。利用**几何 Satake 等价**（它把 $\widehat{G}$ 的表示等价为仿射 Grassmann 流形 $\mathrm{Gr}_G$ 上的等变反常层），可以构造出带 $\lvert I\rvert$ 条独立自由移动腿的 $G$-主丛修改模叠

$$\mathrm{Sht}_{G, I, W} \longrightarrow C^I,$$

并且当多条腿撞到对角线合并时，模叠上的反常层精确遵循表示的张量积分解（融合规则）。

**2. 游走算子（Excursion Operators）。** 给定 $n$ 个伽罗瓦群元素 $(\gamma_1, \dots, \gamma_n) \in G_F^n$、对偶群表示 $W \in \operatorname{Rep}(\widehat{G}^n)$，以及 $W$ 中的一个 $\widehat{G}$-不变向量 $x \in W^{\widehat{G}}$ 与不变余向量 $\xi \in (W^\vee)^{\widehat{G}}$（它们确定了一个共轭不变函数 $f(g_1, \dots, g_n) = \langle \xi, (g_1, \dots, g_n) x \rangle \in \mathcal{O}(\widehat{G}^n)^{\widehat{G}}$），V. Lafforgue 在尖点自守函数空间上定义了一条线性算子 $S_{I, W, x, \xi, (\gamma_i)}$，分三步执行：
- **创生（creation）**：利用 $x \in W^{\widehat{G}}$，从没有腿的 $G$-丛模叠（即尖点函数空间本身）“分裂”出 $n$ 条重合在一起的腿；
- **游走（excursion）**：把 $n$ 条腿拉开到 $C^n$ 的一般位置，让第 $i$ 条腿独自沿着伽罗瓦元素 $\gamma_i \in G_F$ 作用（由 Drinfeld 引理提供 $G_F^n$ 作用！）；
- **湮灭（annihilation）**：把 $n$ 条腿重新拉回对角线融合，用余向量 $\xi \in (W^\vee)^{\widehat{G}}$ 投影回无腿空间！

**3. 绕开迹公式，直接重构 Langlands 参数！** 神奇的是，这整族游走算子彼此完全交换且与所有 Hecke 算子交换！因此，在每一个尖点自守表示 $\pi$ 上，游走算子都以标量作用——这些标量本征值直接拼出了一个满足一切群关系的函数族 $(\gamma_1, \dots, \gamma_n) \mapsto f(\sigma_\pi(\gamma_1), \dots, \sigma_\pi(\gamma_n))$（称为 **Lafforgue 伪表示 / 伪特征**）。利用还原群不变理论（Richardson 定理），这族共轭不变函数唯一决定了一个半简化 Langlands 参数

$$\boxed{\;\sigma_\pi \colon G_F \longrightarrow {}^L G(\overline{\mathbb{Q}}_\ell),\;}$$

并在几乎所有未分歧素点处精确匹配 $\pi$ 的 Satake 参数！这一壮举无需依赖 Arthur–Selberg 迹公式，一举在全局函数域上为**所有约化群 $G$** 建立了“自守 $\longrightarrow$ 伽罗瓦”的朗兰兹对应。

---

## 5. 数域的世纪梦境：从 Fargues–Fontaine 曲线到“数域 Shtuka”的寻找

看完函数域上 Shtuka 的势如破竹，任何读者都会立刻追问：**能不能把这套引擎直接搬回数域 $\mathbb{Q}$，一口气攻克第 9 章的全局朗兰兹互反律与大黎曼猜想？**

### 5.1 为什么 Shtuka 无法直接照搬到 $\operatorname{Spec}\mathbb{Z}$？

答案干净而冷酷：回顾第 2.2 节的两大作弊器，构建 Shtuka 所需的两块地基在全局数域上同时缺失：

**1.** 要写 $\mathcal{E} \hookrightarrow \mathcal{E}' \hookleftarrow {}^{\tau}\mathcal{E}$，需要一个全局的 Frobenius 自同态 $\tau$；但 $\mathbb{Z}$ 上没有全局 Frobenius。

**2.** 要让两条腿（或 $n$ 条腿）各自自由移动并触发 Drinfeld 引理与游走算子，需要把基本“曲线”与自身做纤维积得到二维曲面 $\overline{\operatorname{Spec}\mathbb{Z}} \times_{\mathbb{F}_1} \overline{\operatorname{Spec}\mathbb{Z}}$（及高维乘积 $(\overline{\operatorname{Spec}\mathbb{Z}})^{\times_{\mathbb{F}_1} n}$）；但至今无人能在常规代数几何框架下构造出 $\mathbb{F}_1$ 上的这座算术曲面！

我们在[论文阅读第 3 篇](../../paper-reading/docs/03-openai-synthetic-arithmetic-cohomology-bsd.md)已经正面遭遇过这同一堵历史高墙：在攻克数域阿贝尔簇强 BSD 猜想的探索中，由于 $\overline{\operatorname{Spec}\mathbb{Z}} \times_{\mathbb{F}_1} \overline{\operatorname{Spec}\mathbb{Z}}$ 不存在，人们不得不绕开“先造曲面”的正面强攻，转而采用“综合（synthetic）”哲学直接构造模拟多轴乘积的函子化上同调复形。而在全局朗兰兹纲领中，如何为 $\operatorname{Spec}\mathbb{Z}$ 找到能运转 Shtuka 的几何舞台，仍是悬而未决的核心挑战。

### 5.2 局部 $p$-进世界的惊天奇迹：Fargues–Fontaine 曲线与 Fargues–Scholze（2021）

就在人们以为 Shtuka 与特征 $0$ 彻底绝缘之际，**局部 $p$-进世界**却在过去十五年爆发了算术几何史上最震撼的突破！

回忆[第 26 章](./26-p-adic-hodge-fontaine-mazur-weight-monodromy.md)中 Jean-Marc Fontaine 构造的晶体周期环 $B_{\mathrm{cris}}^+$、Frobenius 算子 $\varphi$ 与环 $B_e = (B_{\mathrm{cris}})^{\varphi = 1}$。**Laurent Fargues 与 Jean-Marc Fontaine（2011–2018）**做出了一个石破天惊的发现：固定一个局部 $p$-进域 $E$（例如 $\mathbb{Q}_p$，剩域大小 $q$）以及一个特征 $p$ 的代数闭完备完美域（perfectoid field）$C^\flat$（它是 $\mathbb{C}_p$ 通过“倾斜” $x \mapsto (x, x^{1/p}, x^{1/p^2}, \dots)$ 得到的特征 $p$ 镜像），把周期环按 Frobenius 特征值分次并取射影谱，竟然得到一条**货真价实的一维正则 Noether 概形——Fargues–Fontaine 曲线 $X_{\mathrm{FF}}$**：

$$\boxed{\;X_{\mathrm{FF}} := \operatorname{Proj}\!\left(\bigoplus_{d \ge 0} (B_{\mathrm{cris}}^+)^{\varphi = q^d}\right).\;}$$

这条曲线虽然定义在特征 $0$ 的局部域 $E$ 上，却奇迹般地拥有完备代数曲线 $\mathbb{P}^1$ 的全部灵魂：

**1. 闭点对应“反倾斜”（untilts）**：$X_{\mathrm{FF}}$ 的闭点 $\infty$ 对应特征 $0$ 完备域 $C = \mathbb{C}_p$，其完备局部环恰好是[第 26 章](./26-p-adic-hodge-fontaine-mazur-weight-monodromy.md)的 de Rham 周期环 $\widehat{\mathcal{O}}_{X_{\mathrm{FF}}, \infty} \cong B_{\mathrm{dR}}^+$，而挖掉 $\infty$ 后的仿射曲线正是 $X_{\mathrm{FF}} \setminus \{\infty\} = \operatorname{Spec} B_e$！

**2. 向量丛分类定理**：$X_{\mathrm{FF}}$ 上的向量丛像 Grothendieck 对 $\mathbb{P}^1$ 上向量丛的分类一样，完全分解为直和 $\bigoplus \mathcal{O}(\lambda_i)$（其中斜率 $\lambda_i \in \mathbb{Q}$ 跑遍所有有理数！），并精准统一了 $p$-进 Hodge 理论中的弱容许滤过 $\varphi$-模！

紧接着，**Peter Scholze（2014–2018）**借助完美空间与**钻石（diamonds）**的语言，在局部 $p$-进世界里奇迹般地复活了缺失的“作弊器”：因为完美空间可以被“倾斜（tilting）”到特征 $p$，我们可以把两个局部特征 $0$ 空间在共同的特征 $p$ 基 $\operatorname{Spd}\mathbb{F}_p$ 上做纤维积

$$\operatorname{Spd}\mathbb{Q}_p \times_{\operatorname{Spd}\mathbb{F}_p} \operatorname{Spd}\mathbb{Q}_p$$

（钻石版“$\operatorname{Spec}\mathbb{Q}_p \times_{\mathbb{F}_1} \operatorname{Spec}\mathbb{Q}_p$”！），并在其上定义**混合特征局部 Shtuka（mixed-characteristic local Shtukas）**——其“腿”恰好就是 Fargues–Fontaine 曲线 $X_{\mathrm{FF}}$ 上的自由移动闭点（各种反倾斜）！

最终，**Fargues 与 Scholze（2021）**在里程碑长文 *Geometrization of the local Langlands correspondence* 中完成了历史性合龙：他们考察 Fargues–Fontaine 曲线上 $G$-主丛的模叠 $\mathrm{Bun}_G$（其上的点正是 $G$-等斜率丛，包括原群 $G(E)$ 及其全部内形式），将 **Vincent Lafforgue 的多腿 $G$-Shtuka、几何 Satake 等价与游走算子完整移植到了 $X_{\mathrm{FF}}$ 上**！由此，他们无需借助任何全局 Shimura 簇或迹公式，一次性为**所有局部 $p$-进约化群 $G(E)$** 构造出了几何化的局部朗兰兹对应：

$$\pi \in \operatorname{Irr}\bigl(G(E)\bigr) \;\longmapsto\; \varphi_\pi^{\mathrm{ss}} \colon W_E \longrightarrow {}^L G(\overline{\mathbb{Q}}_\ell),$$

与[第 8s 章](./08s-local-langlands-weil-deligne-arthur.md)中的局部朗兰兹对应体系无缝对接！

### 5.3 全局数域的地平线：Shimura 簇的局限与终极之梦

回到全局数域 $K$（例如 $\mathbb{Q}$），我们目前手中能把自守表示放进代数簇上同调里的核心几何载体是 **Shimura 簇**：
- 当 $G = \mathrm{GL}_2$ 时，模曲线 $X(N)$ 为权 $k \ge 2$ 全纯模形式提供了二维伽罗瓦表示（Deligne 1969，见[第 7 章](./07-modular-forms-and-modularity.md)与[第 5s 章](./05s-galois-cohomology-selmer-euler-systems.md)）；
- 当 $G = \mathrm{GSp}_{2n}$ 或酉群 $\mathrm{U}(p, q)$ 时，高维 Shimura 簇通过局部-全局兼容与迹公式，由 Harris–Taylor、Shin、Scholze、Harris–Lan–Taylor–Thorne（HLTT）等一系列辉煌工作，为数域上的正则代数共轭自对偶（乃至一般正则代数）$\mathrm{GL}_n$ 尖点自守表示构造了伽罗瓦表示。

但是 Shimura 簇与函数域的 Shtuka 相比仍有本质局限：

**1.** 只有当实群 $G(\mathbb{R})$ 的对称空间带有 Hermitian 复结构时才存在 Shimura 簇；对于 **$n \ge 3$ 的 $\mathrm{GL}_n$**，对称空间 $\mathrm{GL}_n(\mathbb{R}) / \mathbb{R}_{\gt 0}\mathrm{SO}_n$ 甚至根本不是复流形，压根没有自己的 Shimura 簇（只能绕道借酉群边界上同调间接构造）。

**2.** Shimura 簇上同调只能捕到满足特殊阿基米德权条件（上同调型 / 正则代数）的自守表示，对一般非代数 Maass 波形（[第 21 章](./21-maass-forms-spectral-theory-trace-formula.md)）束手无策；而且对一般 $\mathrm{GL}_n$ 仍未彻底证完 Ramanujan 猜想。

因此，既然局部 $p$-进世界已经靠 Fargues–Fontaine 曲线 $X_{\mathrm{FF}}$ 与钻石把 Shtuka 引擎搬进了混合特征，能否进一步把所有素数 $p$ 以及无穷远位 $\infty$ 粘合在一起，在 $\overline{\operatorname{Spec}\mathbb{Z}}$ 上找到一条**全局的 Fargues–Fontaine 曲线**与真正的**全局数域 Shtuka**（或者在凝聚数学 / 综合算术几何框架中实现同样的多腿游走机制），从而在数域上重现 Drinfeld 与两代 Lafforgue 的奇迹——这依然是 21 世纪算术几何最摄人心魄的世纪梦境。

---

## 6. 小结

把整章脉络浓缩成四级火箭推进表：

| 进化阶段 | 核心几何对象 | 基底与“腿”的数量 | 攻克的朗兰兹里程碑 | 关键工具 |
| --- | --- | --- | --- | --- |
| **第一级（1935 / 1974）** | Carlitz 模 / 秩 $1$ Drinfeld 模 | 固定 $\infty$，单腿 | 函数域显式类域论（$\mathrm{GL}_1$）与希尔伯特第十二问题 | 格指数 $e_\Lambda(z)$、扭多项式环 $K\{\tau\}$ |
| **第二级（1974）** | 秩 $2$ Drinfeld 模模曲线 $M_A^2(N)$ | 固定 $\infty$，单腿（维数 $1$） | $\mathrm{GL}_2(F)$ 全局朗兰兹对应（$\infty$ 为 Steinberg） | Drinfeld 上半平面、Tate 模、迹公式 |
| **第三级（1987 / 2002）** | 秩 $r$ Shtuka 模叠 $\mathrm{Sht}_r$ | 真曲面 $C \times C$，双腿 $(0, \infty)$ | **全部 $\mathrm{GL}_r(F)$ 全局朗兰兹互反律 + 推广 Ramanujan 猜想**（L. Lafforgue） | Drinfeld 引理、HN 截断与紧化、双迹公式、Deligne Weil II、逆定理 |
| **第四级（2018 / 2021）** | 多腿 $G$-Shtuka / 混合特征局部 Shtuka | $C^I$ 或 Fargues–Fontaine 曲线 $X_{\mathrm{FF}}$，多腿 | 函数域**所有约化群 $G$**（V. Lafforgue）+ 局部 $p$-进域**所有约化群 $G$**（Fargues–Scholze） | 几何 Satake 等价、**游走算子（excursion operators）**、完美空间与钻石 |

一句话收束全章：**函数域之所以领先数域半个世纪，全靠全局 Frobenius 与 $C \times_{\mathbb{F}_q} C$ 催生的 Shtuka 引擎；而 Fargues–Fontaine 与 Fargues–Scholze 已经成功把这座引擎架进了局部 $p$-进世界，只待未来有人为全局数域点亮最后一把火。**

---

## 7. 自检问题

### 问题 1：$\mathbb{F}_q$-线性多项式与格指数函数 $e_\Lambda(z)$ 的可加性证明

设 $V \subset \mathbb{C}_\infty$ 是一个有限维 $\mathbb{F}_q$-向量空间，定义首一多项式 $P_V(z) := \prod_{v \in V}(z - v)$。请对 $d = \dim_{\mathbb{F}_q} V$ 做归纳证明 $P_V(z)$ 是 $\mathbb{F}_q$-线性的（即 $P_V(z_1 + z_2) = P_V(z_1) + P_V(z_2)$ 且 $P_V(c z) = c P_V(z)$，$\forall\, c \in \mathbb{F}_q$），并由此推导出格指数函数 $e_\Lambda(z)$ 的可加性及函数方程 $e_\Lambda(a z) = \phi_a(e_\Lambda(z))$。

<details markdown="1"><summary>点击显示答案</summary>

**第一步：归纳证明 $P_V(z)$ 的 $\mathbb{F}_q$-线性性。**
当 $d = 0$ 时，$V = \{0\}$，$P_V(z) = z$，显然 $\mathbb{F}_q$-线性。

设对维数为 $d - 1$ 的任意 $\mathbb{F}_q$-子空间结论成立。对维数为 $d$ 的 $V$，选取一个 $(d-1)$ 维子空间 $V' \subset V$ 与元素 $v_0 \in V \setminus V'$，使得 $V = V' \oplus \mathbb{F}_q v_0$。记 $f(z) := P_{V'}(z)$，由归纳假设 $f$ 是 $\mathbb{F}_q$-线性的。将乘积按陪集分解：

$$P_V(z) = \prod_{c \in \mathbb{F}_q} \prod_{v' \in V'} (z - c v_0 - v') = \prod_{c \in \mathbb{F}_q} f(z - c v_0).$$

利用 $f$ 的 $\mathbb{F}_q$-线性性，有 $f(z - c v_0) = f(z) - c f(v_0)$。回忆有限域恒等式 $\prod_{c \in \mathbb{F}_q}(Y - c) = Y^q - Y$，令 $Y = f(z)/f(v_0)$（因为 $v_0 \notin V'$，故 $f(v_0) \neq 0$）并同乘 $f(v_0)^q$，立刻得到：

$$P_V(z) = \prod_{c \in \mathbb{F}_q}\bigl(f(z) - c f(v_0)\bigr) = f(z)^q - f(v_0)^{q-1} f(z).$$

在特征 $p$（$q = p^m$）下，$(u_1 + u_2)^q = u_1^q + u_2^q$ 且对所有 $c \in \mathbb{F}_q$ 有 $c^q = c$，故 $f(z)^q$ 与 $f(z)$ 都是 $\mathbb{F}_q$-线性的，它们的线性组合 $P_V(z)$ 也是 $\mathbb{F}_q$-线性的！归纳完成。

**第二步：推出 $e_\Lambda(z)$ 的可加性。**
取 $\Lambda_n := \{\lambda \in \Lambda \colon \lvert \lambda \rvert_\infty \le q^n\}$。由超度量三角不等式 $\lvert \lambda_1 + \lambda_2 \rvert_\infty \le \max(\lvert \lambda_1 \rvert_\infty, \lvert \lambda_2 \rvert_\infty)$ 且 $\lvert c \lambda \rvert_\infty = \lvert \lambda \rvert_\infty$（$c \in \mathbb{F}_q^\times$），每个 $\Lambda_n$ 都是有限维 $\mathbb{F}_q$-子空间。因此截断乘积

$$e_n(z) := z \prod_{0 \neq \lambda \in \Lambda_n}\left(1 - \frac{z}{\lambda}\right) = \left(\prod_{0 \neq \lambda \in \Lambda_n} (-\lambda)^{-1}\right) P_{\Lambda_n}(z)$$

只是 $P_{\Lambda_n}(z)$ 的非零常数倍，从而对每个 $n$ 均是 $\mathbb{F}_q$-线性的。当 $n \to \infty$ 时 $e_n(z) \to e_\Lambda(z)$ 在 $\mathbb{C}_\infty$ 上逐点（且局部一致）收敛，于是极限函数 $e_\Lambda(z)$ 严格满足 $e_\Lambda(z_1 + z_2) = e_\Lambda(z_1) + e_\Lambda(z_2)$ 与 $e_\Lambda(c z) = c e_\Lambda(z)$。

**第三步：推出函数方程 $e_\Lambda(a z) = \phi_a(e_\Lambda(z))$。**
对任意非零 $a \in A$，有限商集 $W := e_\Lambda(a^{-1}\Lambda/\Lambda)$ 是 $\mathbb{C}_\infty$ 中的有限维 $\mathbb{F}_q$-子空间（因 $e_\Lambda$ 是 $\mathbb{F}_q$-线性同构），基数为 $q^{r \deg a}$。由第一步，$\phi_a(X) := a X \prod_{0 \neq w \in W}(1 - X/w)$ 是次数为 $q^{r \deg a}$ 的 $\mathbb{F}_q$-线性多项式。考察两个整函数 $F_1(z) := e_\Lambda(a z)$ 与 $F_2(z) := \phi_a(e_\Lambda(z))$：
- 它们的零点集均为 $a^{-1}\Lambda$，且全为单零点（因为 $e_\Lambda'(z) = 1$ 且 $\phi_a'(X) = a \neq 0$）；
- 商 $F_2(z)/F_1(z)$ 是无零点、无极点的非阿基米德整函数，由非阿基米德 Newton 多边形必为非零常数；
- 比较 $z \to 0$ 处的一次项系数：$F_1'(0) = a = \phi_a'(0) e_\Lambda'(0) = F_2'(0)$，故该常数恰为 $1$，即 $e_\Lambda(a z) = \phi_a(e_\Lambda(z))$。

</details>

### 问题 2：Carlitz 模在 $q = 2$ 与素多项式 $P = T^2 + T + 1$ 处的显式算术

取 $q = 2$，$A = \mathbb{F}_2[T]$，$F = \mathbb{F}_2(T)$，Carlitz 模为 $C_T(X) = T X + X^2$，首一素多项式 $P = T^2 + T + 1$。请：
**(1)** 显式展开 $C_{T^2}(X)$ 与 $C_P(X)$；
**(2)** 证明多项式 $f(X) := C_P(X)/X$ 在 $F$ 上不可约，并说明为什么 $F(C[P]) / F$ 是 Galois 扩张且 Galois 群同构于 $(A/PA)^\times \cong \mathbb{Z}/3\mathbb{Z}$；
**(3)** 设 $\alpha$ 是 $f(X) = 0$ 的一个根，显式验证 $C_{T^2}(\alpha) = C_{T+1}(\alpha)$，并写出 $\mathrm{Frob}_T(\alpha)$。

<details markdown="1"><summary>点击显示答案</summary>

**(1) 显式展开 $C_{T^2}(X)$ 与 $C_P(X)$。**
在特征 $2$ 下（加法与减法相同，$(u+v)^2 = u^2 + v^2$）：

$$C_{T^2}(X) = C_T\bigl(T X + X^2\bigr) = T(T X + X^2) + (T X + X^2)^2 = T^2 X + (T^2 + T) X^2 + X^4.$$

由于 $C$ 是 $\mathbb{F}_2$-线性环同态，对 $P = T^2 + T + 1$ 有：

$$C_P(X) = C_{T^2}(X) + C_T(X) + C_1(X) = \bigl(T^2 X + (T^2 + T) X^2 + X^4\bigr) + (T X + X^2) + X.$$

合并同类项（在 $\mathbb{F}_2[T]$ 中 $T^2 + T + 1 = P$）：

$$C_P(X) = (T^2 + T + 1) X + (T^2 + T + 1) X^2 + X^4 = X\bigl(X^3 + P X + P\bigr).$$

**(2) 不可约性与 Galois 群。**
于是 $f(X) = C_P(X)/X = X^3 + P X + P \in A[X]$。在素理想 $(P) \subset A$ 处：$f$ 是首一多项式，除首项外全部系数均被 $P$ 整除，且常数项 $P$ 不被 $P^2$ 整除。由 **Eisenstein 判别法**，$f(X)$ 在 $F = \mathbb{F}_2(T)$ 上**不可约**！

设 $\alpha$ 为 $f(X) = 0$ 的一个根，则 $[F(\alpha) \colon F] = 3$。观察 $C_P(C_T(\alpha)) = C_T(C_P(\alpha)) = 0$，且 $C_T(\alpha) = T\alpha + \alpha^2 \neq 0$（因为若 $\alpha = T$，代入得 $f(T) = T^3 + (T^2+T+1)T + (T^2+T+1) = 1 \neq 0$），又 $C_T(\alpha) \neq \alpha$（否则 $\alpha = T + 1$，但 $f(T+1) = (T+1)^3 + P(T+1) + P = T^3 + T^2 + T + 1 + T^3 + 1 = T^2 + T \neq 0$）。同理 $C_{T+1}(\alpha) = C_T(\alpha) + \alpha$ 是第三个互异非零根！因此 $f(X)$ 的全部三个根 $\alpha, C_T(\alpha), C_{T+1}(\alpha)$ 都落在 $F(\alpha)$ 内，故 $F(C[P]) = F(\alpha)$ 是 $3$ 次 Galois 扩张，而单射 $\operatorname{Gal}(F(C[P])/F) \hookrightarrow (A/PA)^\times \cong \mathbb{F}_4^\times \cong \mathbb{Z}/3\mathbb{Z}$ 比较阶数立得同构！

**(3) 显式验算 $C_{T^2}(\alpha) = C_{T+1}(\alpha)$ 与 $\mathrm{Frob}_T(\alpha)$。**
由 $C_P(\alpha) = 0$ 得 $\alpha^4 = P(\alpha + \alpha^2) = (T^2 + T + 1)(\alpha + \alpha^2)$。代入 $C_{T^2}(\alpha)$：

$$C_{T^2}(\alpha) = T^2 \alpha + (T^2 + T)\alpha^2 + (T^2 + T + 1)\alpha + (T^2 + T + 1)\alpha^2 = (T + 1)\alpha + \alpha^2 = C_{T+1}(\alpha).$$

这精确反映了模 $P$ 的算术关系 $T^2 \equiv T + 1 \pmod{T^2 + T + 1}$！最后，对不整除 $P$ 的素多项式 $T$，由显式互反律

$$\mathrm{Frob}_T(\alpha) = C_T(\alpha) = T\alpha + \alpha^2.$$

检查模 $T$ 约化：$\mathrm{Frob}_T(\alpha) = T\alpha + \alpha^2 \equiv \alpha^2 \pmod T$，恰好符合剩域 $\mathbb{F}_2$ 上 Frobenius 平方的定义，且 $\mathrm{Frob}_T^3(\alpha) = C_{T^3}(\alpha) = C_1(\alpha) = \alpha$（因 $T^3 \equiv 1 \pmod P$），验证完毕！

</details>

### 问题 3：秩 $1$ Shtuka 与 Lang 同源（以及为何不是 $\mathcal{L}^{\otimes(q-1)}$）

从秩 $1$ Shtuka 的定义 $\mathcal{L} \hookrightarrow \mathcal{L}' \hookleftarrow {}^{\tau}\mathcal{L}$ 出发，推导线丛方程 $({}^{\tau}\mathcal{L}) \otimes \mathcal{L}^{-1} \cong \mathcal{O}_{C \times S}(\Gamma_0 - \Gamma_\infty)$。取 $S = \operatorname{Spec}\overline{\mathbb{F}}_q$ 并固定 $\infty \in C(\overline{\mathbb{F}}_q)$，请解释为什么纤维的基数恰为 $\#\operatorname{Pic}^0(C)(\mathbb{F}_q)$，并说明 ${}^{\tau}\mathcal{L}$ 与张量幂 $\mathcal{L}^{\otimes q}$ 之间的本质几何区别。

<details markdown="1"><summary>点击显示答案</summary>

**第一步：推导线丛方程。**
在 $C \times_{\mathbb{F}_q} S$ 上，图 $\Gamma_0, \Gamma_\infty$ 是相对有效 Cartier 除子（因 $C$ 是光滑曲线）。单射 $\mathcal{L} \hookrightarrow \mathcal{L}'$ 在远离 $\Gamma_0$ 处为同构且余核为 $\Gamma_0$ 上秩 $1$ 线丛，等价于 $\mathcal{L}' \cong \mathcal{L} \otimes \mathcal{O}_{C \times S}(\Gamma_0) = \mathcal{L}(\Gamma_0)$。同理，${}^{\tau}\mathcal{L} \hookrightarrow \mathcal{L}'$ 给出 $\mathcal{L}' \cong ({}^{\tau}\mathcal{L})(\Gamma_\infty)$。联立两式并两边张量 $\mathcal{L}^{-1}(-\Gamma_\infty)$，即得

$$({}^{\tau}\mathcal{L}) \otimes \mathcal{L}^{-1} \;\cong\; \mathcal{O}_{C \times S}(\Gamma_0 - \Gamma_\infty).$$

**第二步：计算纤维基数与几何类域论。**
当 $S = \operatorname{Spec}\overline{\mathbb{F}}_q$ 时，固定 $\infty \in C(\overline{\mathbb{F}}_q)$，对任意 $0 \in C(\overline{\mathbb{F}}_q)$，方程要求线丛类 $[\mathcal{L}] \in \operatorname{Pic}(C)(\overline{\mathbb{F}}_q)$ 满足

$$\mathrm{Frob}_{\mathrm{Pic}}([\mathcal{L}]) - [\mathcal{L}] = [0] - [\infty] \in \operatorname{Pic}^0(C)(\overline{\mathbb{F}}_q).$$

如果先固定次数 $\deg \mathcal{L} = 0$（即限制到连通分量 $\operatorname{Pic}^0(C)$），上述左端正是定义在阿贝尔簇 $J := \operatorname{Pic}^0(C)$ 上的 **Lang 同源** $\mathrm{Lang} = \mathrm{Frob}_J - \mathrm{id}_J \colon J \to J$。由于 $d(\mathrm{Frob}_J) = 0$，其微分 $d(\mathrm{Lang}) = -\mathrm{id}$ 处处可逆，故 $\mathrm{Lang}$ 是**有限 étale 满射**！其核为

$$\ker(\mathrm{Lang}) = \{x \in J(\overline{\mathbb{F}}_q) \colon \mathrm{Frob}_J(x) = x\} = J(\mathbb{F}_q) = \operatorname{Pic}^0(C)(\mathbb{F}_q).$$

因此每个纤维的基数精确等于 $\#\operatorname{Pic}^0(C)(\mathbb{F}_q)$（曲线 $C$ 的有限类数）！把 Lang 覆盖沿 Abel–Jacobi 映射 $0 \mapsto [0] - [\infty]$ 拉回到 $C$，就得到以 $\operatorname{Pic}^0(C)(\mathbb{F}_q)$ 为伽罗瓦群的最大几何未分歧阿贝尔覆盖（全局几何类域论）。

**第三步：${}^{\tau}\mathcal{L}$ 与 $\mathcal{L}^{\otimes q}$ 的本质区别。**
在 $C \times_{\mathbb{F}_q} S$ 上，绝对 Frobenius 分解为两个可交换的部分 Frobenius 之积：

$$\mathrm{Frob}_{C \times S} = (\mathrm{Frob}_C \times \mathrm{id}_S) \circ (\mathrm{id}_C \times \mathrm{Frob}_S).$$

对任意 $\mathbb{F}_q$-概形上的线丛，绝对 Frobenius 拉回确实等于 $q$ 次张量幂 $\mathrm{Frob}_{C \times S}^* \mathcal{L} \cong \mathcal{L}^{\otimes q}$（它把除子次数乘以 $q$）；但在 Shtuka 定义中取的 ${}^{\tau}\mathcal{L} = (\mathrm{id}_C \times \mathrm{Frob}_S)^*\mathcal{L}$ 只是**沿底空间 $S$ 的部分 Frobenius 拉回**！若 $\mathcal{L} = \mathcal{O}_C(\sum n_i [P_i])$，则 ${}^{\tau}\mathcal{L}$ 仅把系数（即点 $P_i$ 的坐标）做 Frobenius 变换，**严格保持 $\deg({}^{\tau}\mathcal{L}) = \deg \mathcal{L}$**，因此在 $\operatorname{Pic}^0(C)$ 中给出 $\mathrm{Frob}_J$ 而非标量乘 $[q]$！若误用 $\mathcal{L}^{\otimes(q-1)} \cong \mathcal{O}_C([0]-[\infty])$，那将是阿贝尔簇上的 $[q-1]$-乘同源，核为 $J[q-1]$（阶为 $(q-1)^{2g}$），一般完全不等于真正的类群 $J(\mathbb{F}_q)$（其阶为 $\prod_{j=1}^{2g}(1 - \alpha_j) \approx q^g$）！只有在 1 维乘法群 $\mathbb{G}_m$ 上，$\mathrm{Frob}_{\mathbb{G}_m}$ 才恰好与 $q$ 次幂 $x \mapsto x^q$ 重合。

</details>

### 问题 4：Shtuka 相比 Drinfeld 模的决定性优势，以及 Ramanujan 猜想为何顺带得证

请从 **(1) $\infty$ 素点的对称性**、**(2) 模空间维度与 $G_F \times G_F$ 作用**、**(3) Deligne 纯度定理（Weil II）** 三个角度，严谨解释为什么秩 $r$ Shtuka 能彻底超越 Drinfeld 模，一次性证明全局函数域上所有 $\mathrm{GL}_r$ 的朗兰兹互反律与推广 Ramanujan 猜想。

<details markdown="1"><summary>点击显示答案</summary>

**(1) 消除 $\infty$ 的不对称性。**
Drinfeld $A$-模必须先从射影曲线 $C$ 上挖掉一个特殊点 $\infty$ 来定义仿射环 $A = H^0(C \setminus \{\infty\}, \mathcal{O}_C)$，导致其模空间 $M_A^r(N)$ 的上同调只能捕捉到在 $\infty$ 处具有特定分歧（Steinberg / 特殊表示）的自守表示。相反，Shtuka 直接定义在整条射影曲线 $C$ 上，极点腿 $\infty \colon S \to C$ 与零点腿 $0 \colon S \to C$ 地位完全对称、均可在 $C$ 上自由移动，因此 $\mathrm{Sht}_{r, N}$ 的上同调覆盖了在**所有素点均无偏袒**的全部尖点自守表示 $\pi$（中心特征有限阶）。

**(2) 真二维曲面 $C \times C$、相对维数 $2(r-1)$ 与 $G_F \times G_F$ 作用。**
秩 $r$ Shtuka 模叠配特征态射 $(0, \infty) \colon \mathrm{Sht}_{r, N} \to U \times U$，相对维数为 $2(r-1)$。由于两条腿独立移动，借助 Drinfeld 引理与部分 Frobenius，同一个尖点上同调空间 $H^{2r-2}_{c, \mathrm{cusp}}$ 同时承载了 $\mathrm{GL}_r(\mathbb{A}_F)$ 的 Hecke 作用与**双份伽罗瓦群 $G_F \times G_F$** 的作用，并在双迹公式（Grothendieck–Lefschetz 对比 Arthur–Selberg）对撞下精确分解为

$$H^{2r-2}_{c, \mathrm{cusp}} \;\simeq\; \bigoplus_{\pi} \pi \;\boxtimes\; \bigl(\sigma_\pi \boxtimes \sigma_\pi^\vee\bigr).$$

这里不仅一次性为所有 $r \ge 1$ 造出了 $r$ 维伽罗瓦表示 $\sigma_\pi$，而且由于对称地同时出现了 $\sigma_\pi$ 与 $\sigma_\pi^\vee$，配合 Grothendieck–Deligne 对函数域伽罗瓦 $L$-函数有理性的无条件证明与 Cogdell–Piatetski-Shapiro 逆定理，对秩 $r$ 做归纳即可建立完整双射。

**(3) Deligne 纯度定理（Weil II）秒杀推广 Ramanujan 猜想。**
对于任意中心特征有限阶的尖点自守表示 $\pi$，上式表明 $\sigma_\pi \boxtimes \sigma_\pi^\vee$ 是某个定义在有限域 $\mathbb{F}_q$ 上的代数对象（截断并紧化后的 Shtuka 模叠）的 $\ell$-进上同调的子商。根据 Deligne 的 Weil II 混合权/纯度定理，不可约光滑 $\ell$-进层 $\sigma_\pi$ 必然是纯权的（对中心特征有限阶的归一化表示，由行列式 $\det \sigma_\pi$ 为有限阶特征，推出纯权恰为 $0$！）。也就是说，对每一个未分歧闭点 $v$，$\sigma_\pi(\mathrm{Frob}_v)$ 的全部特征值在任一嵌入 $\overline{\mathbb{Q}}_\ell \hookrightarrow \mathbb{C}$ 下的模长严格等于 $q_v^{0/2} = 1$。再由局部 Satake 匹配 $\det(1 - q_v^{-s}\sigma_\pi(\mathrm{Frob}_v)) = \prod_{i=1}^r(1 - \alpha_{v,i}(\pi) q_v^{-s})$，立刻推出

$$\lvert \alpha_{v, i}(\pi) \rvert = 1 \qquad (\forall\, i = 1, \dots, r).$$

这正是全体 $\mathrm{GL}_r(F)$ 的推广 Ramanujan 猜想！

</details>

### 问题 5：为什么全局数域缺 Shtuka，而局部 $p$-进域却靠 Fargues–Fontaine 曲线实现了 Shtuka 移植？

请简明对比全局数域 $\operatorname{Spec}\mathbb{Z}$、局部 $p$-进域 $\mathbb{Q}_p$ 与全局函数域 $C/\mathbb{F}_q$ 三者在“曲线/曲面乘积”与“Shtuka 构造”上的差异，并说明 Vincent Lafforgue 的游走算子为什么是 Fargues–Scholze（2021）绕开迹公式与逆定理的关键。

<details markdown="1"><summary>点击显示答案</summary>

**1. 三者几何地基对比：**
- **全局函数域 $C/\mathbb{F}_q$**：同时拥有全局 Frobenius $\mathrm{Frob}_q$ 与真二维曲面 $C \times_{\mathbb{F}_q} C$（及任意 $C^I$），直接支持带任意多条腿的全局 $G$-Shtuka。
- **全局数域 $\operatorname{Spec}\mathbb{Z}$**：既无全局 Frobenius，又无底域 $\mathbb{F}_1$ 来撑出二维纤维积 $\overline{\operatorname{Spec}\mathbb{Z}} \times_{\mathbb{F}_1} \overline{\operatorname{Spec}\mathbb{Z}}$（$\operatorname{Spec}\mathbb{Z} \times_{\operatorname{Spec}\mathbb{Z}} \operatorname{Spec}\mathbb{Z} = \operatorname{Spec}\mathbb{Z}$ 仍是一维），因此常规代数几何中目前尚无全局数域 Shtuka（Shimura 簇仅能覆盖带 Hermitian 对称空间且满足上同调权条件的特例，无法触及 $n \ge 3$ 的 $\mathrm{GL}_n$ 或非代数 Maass 形式）。
- **局部 $p$-进域 $E = \mathbb{Q}_p$**：通过完美空间的**倾斜（tilting）** $C \mapsto C^\flat$，特征 $0$ 空间被忠实投影到特征 $p$ 世界！一方面，Fargues–Fontaine 利用晶体周期环 $B_{\mathrm{cris}}^+$ 上的 Frobenius $\varphi$ 造出了一条真正的曲线 $X_{\mathrm{FF}} = \operatorname{Proj}\bigl(\bigoplus_{d \ge 0} (B_{\mathrm{cris}}^+)^{\varphi = q^d}\bigr)$；另一方面，Scholze 的钻石理论把 $\operatorname{Spd}\mathbb{Q}_p$ 放在共同的特征 $p$ 基 $\operatorname{Spd}\mathbb{F}_p$ 上，从而能做任意重纤维积 $(\operatorname{Spd}\mathbb{Q}_p)^{\times_{\operatorname{Spd}\mathbb{F}_p} I}$，并在其上定义混合特征局部 $G$-Shtuka（腿对应 $X_{\mathrm{FF}}$ 上自由移动的闭点/反倾斜）！

**2. 游走算子如何绕开迹公式与逆定理：**
对于一般约化群 $G$（尤其是局部 $p$-进域上的 $\mathrm{Bun}_G$），既没有像 $\mathrm{GL}_r$ 那样方便的逆定理，也极难用经典迹公式对撞出非 $\mathrm{GL}_r$ 的完整 $L$-参数（因为对偶群 ${}^L G$ 的表示不止标准表示一个，而且 $L$-包里存在不可区分的内形式）。Vincent Lafforgue 发明的**游走算子（excursion operators）**完全依靠**范畴与几何的纯函子机制**：从任意有限个表示 $W \in \operatorname{Rep}(\widehat{G}^n)$ 借几何 Satake 等价创生 $n$ 条腿，利用 Drinfeld 引理让各条腿分别沿 $(\gamma_1, \dots, \gamma_n) \in W_E^n$ 游走，再融合湮灭。这族彼此交换的算子在每个不可约光滑表示 $\pi$ 上的本征值直接读出了 ${}^L G$ 上全部共轭不变函数的值 $f(\varphi_\pi(\gamma_1), \dots, \varphi_\pi(\gamma_n))$，靠还原群不变理论一步重构出半简化 $L$-参数 $\varphi_\pi^{\mathrm{ss}} \colon W_E \to {}^L G(\overline{\mathbb{Q}}_\ell)$！Fargues–Scholze 正是看中了这一机制只依赖“曲线 + 多腿修改 + 几何 Satake + Drinfeld 引理”而完全独立于全局迹公式，才得以在 $X_{\mathrm{FF}}$ 上将其原封不动地移植进局部 $p$-进世界。

</details>

---

## 8. 参考

- V. G. Drinfeld, *Elliptic modules*, Math. USSR-Sbornik **23** (1974), 561–592（奠基之作：提出 Drinfeld 模并证明函数域 $\mathrm{GL}_2$ 全局朗兰兹对应）.
- V. G. Drinfeld, *Moduli varieties of $F$-sheaves*, Funct. Anal. Appl. **21** (1987), 107–122（发明秩 $2$ Shtuka 并证明一般 $\mathrm{GL}_2$ 的全局朗兰兹互反律与 Ramanujan 猜想）.
- L. Lafforgue, *Chtoucas de Drinfeld et correspondance de Langlands*, Invent. Math. **147** (2002), 1–241（用 Harder–Narasimhan 截断紧化与双迹公式证明全体 $\mathrm{GL}_r(F)$ 的全局朗兰兹互反律与推广 Ramanujan 猜想；2002 年菲尔兹奖）.
- V. Lafforgue, *Chtoucas pour les groupes réductifs et paramétrisation de Langlands globale*, J. Amer. Math. Soc. **31** (2018), 719–891（多腿 $G$-Shtuka 与游走算子，打通函数域所有约化群的“自守 $\to$ 伽罗瓦”方向）.
- D. Goss, *Basic Structures of Function Field Arithmetic*, Springer, 1996（第 3–4 章系统讲授 Carlitz 模、Drinfeld 模、格指数函数 $e_\Lambda(z)$ 与显式类域论，最友好的入门教材）.
- Y. Varshavsky, *Moduli spaces of principal $F$-bundles*, Selecta Math. **10** (2004), 131–166（现代而清晰的 $G$-Shtuka 模叠入门文献）.
- L. Fargues & P. Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459 (2021)（在 Fargues–Fontaine 曲线 $X_{\mathrm{FF}}$ 上移植 V. Lafforgue 游走算子，建立全体局部 $p$-进约化群的几何化局部朗兰兹对应）.
- P. Scholze, *p-adic geometry*, Proceedings of the ICM 2018 (Rio de Janeiro), Vol. I, 899–933（综述完美空间、钻石、混合特征局部 Shtuka 与“寻找数域 Shtuka”的宏伟蓝图）.
