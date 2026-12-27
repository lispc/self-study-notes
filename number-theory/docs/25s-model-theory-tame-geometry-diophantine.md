# 模型论、温顺几何与丢番图应用：从量词消去到 o-极小性与 Pila–Wilkie

> **路线图位置**：数论与自守形式 · 第四篇（二次型、丢番图几何与可判定性）· 第 25s 章
> **前置知识**：[第 6 章 $p$-进数、阿代尔环与 Tate 论文直觉](./06-p-adic-numbers-adeles-tate-thesis.md)、[第 7 章 模形式、Hecke 算子与椭圆曲线的模性](./07-modular-forms-and-modularity.md)、[第 7s3 章 模函数、Hauptmodul 与格的 Theta 级数](./07s3-modular-functions-hauptmoduln-lattice-theta-series.md)、[第 16 章 Siegel 零点、Brauer–Siegel 定理与 Linnik 素数定理](./16-siegel-zeros-brauer-siegel-linnik.md)、[第 17 章 代数数论深化：Hensel 引理与局部域](./17-dedekind-domains-ramification-local-fields.md)、[第 20 章 丢番图逼近、超越数论与高亏格曲线](./20-diophantine-approximation-transcendence.md)、[第 24 章 丢番图几何进阶](./24-diophantine-geometry-brauer-manin-chabauty.md)、[第 25 章 希尔伯特第十问题与丢番图可判定性](./25-hilbert-tenth-problem-diophantine-decidability.md)、[代数几何第 1 章 仿射与射影簇](../../algebraic-geometry/docs/01-affine-and-projective-varieties.md)、[代数几何第 2 章 曲线、椭圆曲线与阿贝尔簇](../../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md)。
> **学习目标**：建立“逻辑即几何”的现代模型论视角（一阶语言、可定义集、存在量词即几何投影与**量词消去**）；彻底厘清[第 25 章](./25-hilbert-tenth-problem-diophantine-decidability.md)留下的核心对照——为何 $\mathbb{C}$、$\mathbb{R}$、$\mathbb{Q}_p$ 处于**温顺（tame）**一侧从而完全可判定（Chevalley、Tarski–Seidenberg、Macintyre 与 Ax–Kochen–Ershov 转移原理，含 **Ax–Grothendieck 定理**与 **Artin 猜想/Terjanian 反例**的完整推演），而 $(\mathbb{Z}, +, \cdot)$ 跨过了**狂野（wild）**边界；掌握 **o-极小性**公理、胞腔分解定理、$\mathbb{R}_{\mathrm{alg}} \subset \mathbb{R}_{\mathrm{an}}, \mathbb{R}_{\exp} \subset \mathbb{R}_{\mathrm{an},\exp}$ 动物园及 **Macintyre–Wilkie 定理**（Schanuel 猜想 $\implies$ Tarski 指数问题可判定）；精通 **Pila–Wilkie 计数定理**（Bombieri–Pila 行列式法 + Yomdin–Gromov 重参数化）与 **Pila–Zannier 策略**，看懂“温顺上界 $O(H^\varepsilon)$ 撞上伽罗瓦轨道下界 $H^\delta$”如何一举攻克 **Manin–Mumford 猜想**与 **André–Oort 猜想**。

---

## 1. 一句话总结

**在[第 25 章](./25-hilbert-tenth-problem-diophantine-decidability.md)中，我们看到整系数多项式方程在 $\mathbb{Z}$ 上狂野到能模拟任意图灵机，而在 $\mathbb{C}$、$\mathbb{R}$、$\mathbb{Q}_p$ 上却完全可判定——现代模型论把这道深渊翻译成几何：“存在量词 $\exists$ 就是坐标投影，量词消去就是投影不制造新怪物！”沿着这条主线发展出的 o-极小性（Grothendieck“温顺拓扑”的实现）不仅解释了为何 $\mathbb{R}_{\mathrm{an},\exp}$ 温顺而加上 $\sin x$ 就瞬间崩溃，更借 Pila–Wilkie 计数定理完成了一次震撼数学界的“温顺反杀狂野”：用无理超越集的极稀疏有理点上界 $O(H^\varepsilon)$ 去迎头撞击数论的伽罗瓦轨道下界 $H^\delta$，凭逻辑之力证明了 Manin–Mumford 与 André–Oort 等算术几何大猜想。**

---

## 2. 逻辑即几何：一阶语言、可定义集与量词消去

### 2.1 一阶语言、结构与“逻辑—几何词典”

在模型论中，研究一个数学对象前必须先明确**允许使用哪些符号**，即选定一个**一阶语言（first-order language）** $\mathcal{L}$：

- **环语言**：$\mathcal{L}_{\mathrm{ring}} = \{+, -, \cdot, 0, 1\}$，适用于 $\mathbb{Z}, \mathbb{Q}, \mathbb{C}, \overline{\mathbb{F}}_p$ 等交换环与域；
- **序环语言**：$\mathcal{L}_{\mathrm{or}} = \{+, -, \cdot, 0, 1, \lt\}$，适用于 $\mathbb{R}$ 与一般实闭域；
- **赋值域语言**：$\mathcal{L}_{\mathrm{val}}$（在环语言上添加整环谓词 $x \in \mathcal{O}_v$ 或整除关系 $v(x) \le v(y)$），或 **Macintyre 语言** $\mathcal{L}_{\mathrm{Mac}} = \mathcal{L}_{\mathrm{ring}} \cup \{P_n : n \ge 2\}$（其中一元谓词 $P_n(x)$ 表示“$x$ 是 $n$ 次幂”），适用于 $\mathbb{Q}_p$ 与 $\mathbb{F}_p((t))$。

给定一个 $\mathcal{L}$-**结构** $\mathcal{M} = (M; \dots)$（集合 $M$ 连同 $\mathcal{L}$ 中所有运算与关系的解释），任何带有自由变量 $x_1, \dots, x_n$ 的一阶公式 $\varphi(x_1, \dots, x_n)$（允许从 $M$ 中取有限个参数）都切出一个子集：

$$X = \varphi(\mathcal{M}) := \bigl\{\vec{a} \in M^n : \mathcal{M} \models \varphi(\vec{a})\bigr\},$$

称为 $\mathcal{M}$ 中的**可定义集（definable set）**。记 $\operatorname{Th}(\mathcal{M})$ 为在 $\mathcal{M}$ 中为真的全体一阶语句（无自由变量的公式）构成的**完备理论**；若两结构满足 $\operatorname{Th}(\mathcal{M}) = \operatorname{Th}(\mathcal{N})$，称它们**初等等价**，记作 $\mathcal{M} \equiv \mathcal{N}$。

现代模型论最核心的洞见，是一部精确的**逻辑—几何词典**（以 $\mathcal{L}_{\mathrm{ring}}$ 在域 $K$ 上为例）：

| 逻辑语法 | 几何对象（在 $K^n$ 中） |
| :--- | :--- |
| 原子公式 $P(x_1, \dots, x_n) = 0$ | 仿射超曲面（代数闭集） |
| 原子公式的有限合取 $\bigwedge_i P_i = 0$ | 仿射代数簇 $V \subseteq \mathbb{A}^n$ |
| 布尔组合（$\land, \lor, \neg$，即**无量词公式**） | **构筑集（constructible set）**（$\mathcal{L}_{\mathrm{or}}$ 下为**半代数集**） |
| 存在量词 $\exists y\,\varphi(\vec{x}, y)$ | **坐标投影** $\pi(X) \subseteq K^n$，其中 $\pi\colon K^{n+1} \to K^n$ |
| 正存在公式 $\exists \vec{y}\,\bigl(\bigwedge_i P_i(\vec{x}, \vec{y}) = 0\bigr)$ | 代数簇的投影 = **丢番图集** |
| 全称量词 $\forall y\,\varphi(\vec{x}, y) \equiv \neg\exists y\,\neg\varphi(\vec{x}, y)$ | 补集之投影之补集 |

请反复品味第四行：**加一个存在量词 $\exists y$，几何上不多不少，就是把高一维空间里的集合沿着 $y$ 轴拍扁投影到低维空间！**

### 2.2 量词消去（QE）与可判定性机制

称一个 $\mathcal{L}$-理论 $T$ 具有**量词消去（Quantifier Elimination, QE）**，如果对每一个一阶公式 $\varphi(\vec{x})$，都存在一个**不含任何量词**的公式 $\psi(\vec{x})$，使得

$$T \models \forall \vec{x}\,\bigl(\varphi(\vec{x}) \leftrightarrow \psi(\vec{x})\bigr).$$

由归约可知，要证明 $T$ 有 QE，只需对单个存在量词 $\exists y\,\theta(\vec{x}, y)$（$\theta$ 无量词）消去即可——翻译回几何就是一句话：**“无量词可定义集在坐标投影下封闭！”**

QE 为何与**可判定性**和**温顺性**直接挂钩？逻辑链条极其清晰：

**1. 从 QE 到完备性**：若 $T$ 有 QE，则每个无自由变量的语句 $\sigma$ 都 $T$-等价于某个无量词语句 $\psi$（由常量符号生成的原子语句的布尔组合，例如 $1 + 1 = 0$ 或 $0 \lt 1$）。只要 $T$ 能唯一确定所有无量词语句的真假（等价于 $T$ 有唯一的“素模型”嵌入所有模型），$T$ 就自动是**完备理论**（对任何语句 $\sigma$，要么 $T \models \sigma$，要么 $T \models \neg\sigma$）。

**2. 递归公理化 + 完备性 $\implies$ 可判定性**：由 Gödel 完备性定理，若 $T$ 的公理集是递归可枚举的（能由算法列出），则 $T$ 的所有定理也是递归可枚举的。于是给定任意语句 $\sigma$，同时启动对所有证明的穷举：因为 $T$ 完备，有限步内必然撞见 $T \vdash \sigma$ 或 $T \vdash \neg\sigma$ 之一并停机！更进一步，如果 QE 算法本身是**能行（effective）**的，我们甚至无需盲目搜寻证明，而是直接把任意公式机械化简为无量词命题并求值。

### 2.3 算术内部的刀锋分界：Presburger 算术 vs Peano 算术

别以为“离散的整数 $\mathbb{Z}$ 就必然狂野”！能否跨过温顺与狂野的边界，精准取决于语言里有没有**同时放进加法与乘法**：

**1. 温顺的一侧——Presburger 算术 $(\mathbb{Z}, +, -, 0, 1, \lt)$**：1929 年 Mojżesz Presburger 证明，如果只保留加法与序而**删掉乘法**，理论 $\operatorname{Th}(\mathbb{Z}, +, -, 0, 1, \lt)$ 是**完全可判定**的！其核心恰是量词消去：在语言里添上可数族同余谓词 $D_m(x) \iff m \mid x$（$m \ge 2$）后，Presburger 算术具有能行 QE（证明思路：对线性不等式组 $a_i x + t_i \lt b_i y$ 与同余式做公共倍数通分，类似 Fourier–Motzkin 消元结合中国剩余定理）。推论：Presburger 算术中 $\mathbb{Z}$ 的每个可定义子集都是**最终周期集**（有限集与有限个等差数列的并），拓扑与组合结构极其规整。

**2. 狂野的一侧——完整算术 $(\mathbb{Z}, +, \cdot, 0, 1)$**：一旦把乘法“$\cdot$”放回 $\mathbb{Z}$，一切温和秩序瞬间土崩瓦解！如[第 25 章](./25-hilbert-tenth-problem-diophantine-decidability.md)所证，借助 Pell 方程的指数编码，哪怕**只用一个存在量词块**（丢番图集）就已经能编码全体递归可枚举集（MRDP 定理），使得 $\exists$-理论不可判定；而允许交替使用 $\exists, \forall$ 量词时，可定义集构成永不坍塌的**算术分层（arithmetical hierarchy）**，并触发 Gödel 第一不完备定理与 Tarski 真理不可定义定理——绝不可能通过添入有限（甚至任何“简单”）谓词实现量词消去！

---

## 3. 三大温顺数域：$\mathbb{C}$、$\mathbb{R}$ 与 $\mathbb{Q}_p$

为什么[第 25 章](./25-hilbert-tenth-problem-diophantine-decidability.md)全景表中 $\mathbb{C}$、$\mathbb{R}$、$\mathbb{Q}_p$ 三个数域上的希尔伯特第十问题全都**可判定**——事实上，连它们的**完整一阶理论**（允许任意多交替的 $\forall, \exists$ 量词！）都全部可判定？答案正是三大经典量词消去定理。

### 3.1 $\mathbb{C}$ 与代数闭域 $\mathrm{ACF}_0$：Chevalley 定理、Lefschetz 原理与 Ax–Grothendieck 定理

在环语言 $\mathcal{L}_{\mathrm{ring}}$ 中，**代数闭域理论 $\mathrm{ACF}$** 由域公理加上无穷族存在根公理组成：对每个次数 $d \ge 1$，

$$\forall a_0 \dots \forall a_{d-1}\,\exists x\,\bigl(x^d + a_{d-1}x^{d-1} + \dots + a_0 = 0\bigr).$$

再添上特征公理：对素数 $p$ 添入 $\underbrace{1 + \dots + 1}_{p\text{ 次}} = 0$ 得 $\mathrm{ACF}_p$；添入无穷多条 $\underbrace{1 + \dots + 1}_{n\text{ 次}} \ne 0$（$n \ge 1$）得 $\mathrm{ACF}_0$。

**定理（Tarski / Chevalley，代数闭域量词消去）**：$\mathrm{ACF}$ 在 $\mathcal{L}_{\mathrm{ring}}$ 中具有能行量词消去！

- **几何等价表述（Chevalley 定理）**：回顾[代数几何第 1 章](../../algebraic-geometry/docs/01-affine-and-projective-varieties.md)，$\mathcal{L}_{\mathrm{ring}}$ 中的无量词可定义集恰好是**构筑集**（Zariski 闭集的有限布尔组合）。对单个存在量词 $\exists y\,\theta(\vec{x}, y)$ 消去，等价于 **Chevalley 定理**：*代数闭域上代数簇之间态射（特别是投影 $\mathbb{A}^{n+1} \to \mathbb{A}^n$）下，构筑集的像仍是构筑集！*
- **一元消元直觉**：把无量词公式写成析取范式后，核心是消去

$$\exists y\,\bigl(f_1(\vec{x}, y) = 0 \land \dots \land f_r(\vec{x}, y) = 0 \land g(\vec{x}, y) \ne 0\bigr).$$

对 $f_1, \dots, f_r$ 在参数 $\vec{x}$ 下分类讨论首项系数是否为零，用 Euclid 辗转相除归约为单个多项式 $f(\vec{x}, y) = 0$ 与 $g(\vec{x}, y) \ne 0$。在代数闭域中，$\exists y\,(f(y) = 0 \land g(y) \ne 0)$ 成立当且仅当 $f$ 不整除 $g^{\deg f}$（只要 $f \not\equiv 0$；这又等价于 $f$ 与 $g^{\deg f}$ 的带余除法余式不全为零——纯关于 $\vec{x}$ 的多项式等式与不等式！）。

- **完备性与可判定性**：任一 $\mathcal{L}_{\mathrm{ring}}$-无量词语句只是整数常量等式 $n \cdot 1 = 0$ 的布尔组合，其真假只取决于特征！故对每个素数 $p$，**$\mathrm{ACF}_p$ 与 $\mathrm{ACF}_0$ 皆完备且可判定**。特别地，$\operatorname{Th}(\mathbb{C}) = \mathrm{ACF}_0$ 是可判定的，且每个一维可定义集只能是有限集或余有限集（称为**强极小性，strong minimality**）。

模型论的**紧致性定理（Compactness Theorem）**——一阶理论 $T$ 有模型当且仅当 $T$ 的每个有限子集有模型——立刻把 $\mathrm{ACF}_0$ 与全体 $\mathrm{ACF}_p$ 串成了一把惊人的跨特征神兵：

**定理（一阶 Lefschetz 转移原理）**：对任意 $\mathcal{L}_{\mathrm{ring}}$-语句 $\sigma$，以下三者等价：
1. $\mathbb{C} \models \sigma$（即 $\mathrm{ACF}_0 \models \sigma$）；
2. 对无穷多个素数 $p$，有 $\overline{\mathbb{F}}_p \models \sigma$；
3. 存在 $p_0 = p_0(\sigma)$，使得对所有素数 $p \ge p_0$，皆有 $\overline{\mathbb{F}}_p \models \sigma$。

*证明*：若 $\mathrm{ACF}_0 \models \sigma$，则 $\mathrm{ACF}_0 \cup \{\neg\sigma\}$ 不可满足；由紧致性定理，它的某个有限子集不可满足，而该有限子集至多用到有限多条特征不为 $p_1, \dots, p_k$ 的公理。于是对一切 $p \gt \max(p_1, \dots, p_k)$，这批有限公理都在 $\overline{\mathbb{F}}_p$ 中成立，故 $\overline{\mathbb{F}}_p \models \sigma$！反之，若 $\mathbb{C} \not\models \sigma$，由 $\mathrm{ACF}_0$ 完备性知 $\mathbb{C} \models \neg\sigma$，同理对所有充分大的 $p$ 有 $\overline{\mathbb{F}}_p \models \neg\sigma$，不可能对无穷多 $p$ 成立 $\sigma$。$\square$

来看这一原理历史上最璀璨的 10 行奇迹：

**定理（Ax–Grothendieck，1966/1968）**：每一个**单射**多项式映射 $f\colon \mathbb{C}^n \to \mathbb{C}^n$ 都必定是**满射**！

**完整证明**：

**1. 写进一阶逻辑**：固定维数 $n \ge 1$ 与总次数上界 $d \ge 1$。任何次数 $\le d$ 的多项式映射 $f = (f_1, \dots, f_n)\colon K^n \to K^n$ 由固定个数 $N = n\binom{n+d}{d}$ 的系数 $\vec{c}$ 决定。命题 $\Phi_{n,d}$：“对任意系数 $\vec{c}$，若 $f_{\vec{c}}$ 单射，则 $f_{\vec{c}}$ 满射”可以写为单条 $\mathcal{L}_{\mathrm{ring}}$-语句：

$$\Phi_{n,d} \;:\;\; \forall \vec{c}\,\Bigl[\bigl(\forall \vec{x}\,\forall \vec{y}\,(f_{\vec{c}}(\vec{x}) = f_{\vec{c}}(\vec{y}) \to \vec{x} = \vec{y})\bigr) \;\longrightarrow\; \bigl(\forall \vec{z}\,\exists \vec{x}\,(f_{\vec{c}}(\vec{x}) = \vec{z})\bigr)\Bigr].$$

**2. 在 $\overline{\mathbb{F}}_p$ 上用抽屉原理秒杀**：任取素数 $p$，设 $f\colon \overline{\mathbb{F}}_p^n \to \overline{\mathbb{F}}_p^n$ 是次数 $\le d$ 的单射多项式映射，任取目标点 $\vec{z} \in \overline{\mathbb{F}}_p^n$。回顾[抽象代数第 4 章](../../abstract-algebra/docs/04-finite-fields.md)，$\overline{\mathbb{F}}_p = \bigcup_{m \ge 1} \mathbb{F}_{p^m}$ 是所有有限子域的并！因为 $f$ 的全部系数与 $\vec{z}$ 的全部坐标总共只有**有限多个**元素，它们必定全部落在同一个**有限域** $\mathbb{F}_q \subset \overline{\mathbb{F}}_p$ 中。于是 $f$ 限制为映射

$$f|_{\mathbb{F}_q^n}\colon \mathbb{F}_q^n \longrightarrow \mathbb{F}_q^n.$$

因为 $f$ 在整个 $\overline{\mathbb{F}}_p^n$ 上单射，所以它在**有限集** $\mathbb{F}_q^n$ 上的限制仍是单射——由**抽屉原理**，有限集到自身的单射必是满射！故存在 $\vec{x} \in \mathbb{F}_q^n \subseteq \overline{\mathbb{F}}_p^n$ 使 $f(\vec{x}) = \vec{z}$。这就证得对所有素数 $p$ 均有 $\overline{\mathbb{F}}_p \models \Phi_{n,d}$！

**3. 转移回 $\mathbb{C}$**：由 Lefschetz 转移原理，立刻得到 $\mathbb{C} \models \Phi_{n,d}$ 对一切 $n, d \ge 1$ 成立！证毕！$\square$

### 3.2 $\mathbb{R}$ 与实闭域 $\mathrm{RCF}$：Tarski–Seidenberg 定理与半代数几何

如果停留在纯环语言 $\mathcal{L}_{\mathrm{ring}}$，$\mathbb{R}$ **没有**量词消去！反例只需一行：公式

$$\varphi(x) \;:\;\; \exists y\,(y^2 = x)$$

在 $\mathbb{R}$ 中定义了非负半轴 $[0, +\infty)$。但 $\mathcal{L}_{\mathrm{ring}}$ 中任何无量词公式在 $\mathbb{R}$ 里只能切出有限集或余有限集（非零一元实多项式只有有限个根），绝不可能切出半轴 $[0, +\infty)$！

症结显而易见：**我们必须把序关系 $\lt$ 显式加进语言**，换到序环语言 $\mathcal{L}_{\mathrm{or}} = \{+, -, \cdot, 0, 1, \lt\}$。此时无量词可定义集称为**半代数集（semi-algebraic set）**——即形如 $\{P(\vec{x}) = 0\}$ 与 $\{Q(\vec{x}) \gt 0\}$ 的有限布尔组合。

**实闭域理论 $\mathrm{RCF}$** 由序域公理加上两条纯代数公理组成：(i) 每个正元都有平方根 $\forall x\,(x \gt 0 \to \exists y\,(y^2 = x))$；(ii) 每个奇数次首一多项式至少有一个实根（每条次数 $2k+1$ 对应一条公理）。

**定理（Tarski–Seidenberg，1948/1954）**：$\mathrm{RCF}$ 在 $\mathcal{L}_{\mathrm{or}}$ 中具有能行量词消去！几何上：**任意半代数集在坐标投影下的像仍是半代数集**。

**推论**：$\mathrm{RCF}$ 完备（因为无量词语句只涉及 $\mathbb{Q}$ 上的多项式符号，真假唯一确定），故 $\operatorname{Th}(\mathbb{R}, +, -, \cdot, 0, 1, \lt)$ **完全可判定**！借助笛卡尔解析几何，所有初等欧氏几何的一阶命题（关于点、直线、圆、距离、共线、垂直的任意有限次 $\forall/\exists$ 断言）都可翻译进 $\operatorname{Th}(\mathbb{R})$，因此**初等欧氏几何存在万能判定算法**！

**显式 QE 算例 1（二次方程有实根）**：消去 $\varphi(a, b, c) \equiv \exists x\,(ax^2 + bx + c = 0)$ 中的量词 $\exists x$。按首项系数退化情形分拆：
- $a \ne 0$：当且仅当判别式 $b^2 - 4ac \ge 0$；
- $a = 0 \land b \ne 0$：一次方程恒有实根 $x = -c/b$；
- $a = 0 \land b = 0$：当且仅当 $c = 0$。

合起来即得无量词等价公式：

$$\exists x\,(ax^2 + bx + c = 0) \;\longleftrightarrow\; \bigl(a \ne 0 \land b^2 - 4ac \ge 0\bigr) \;\lor\; \bigl(a = 0 \land b \ne 0\bigr) \;\lor\; \bigl(a = 0 \land b = 0 \land c = 0\bigr).$$

**显式 QE 算例 2（二次方程有正实根，韦达定理视角）**：若进一步要求 $\exists x\,(ax^2 + bx + c = 0 \land x \gt 0)$，当 $a \gt 0$ 时，有实根须 $b^2 - 4ac \ge 0$，两根 $x_1, x_2$ 至少有一个为正当且仅当“两根异号（$x_1 x_2 = c/a \lt 0$）”或“两根非负且和为正（$c \ge 0 \land -b/a \gt 0$）”，简化为

$$a \gt 0 \land b^2 - 4ac \ge 0 \land \bigl(c \lt 0 \lor b \lt 0\bigr).$$

（$a \lt 0$ 与 $a = 0$ 的完整讨论与合并见自检题 1！）

**Tarski–Seidenberg 背后的两大算法引擎**：

**1. Sturm–Tarski 定理（符号计数法）**：对任意多项式 $f(x), g(x) \in R[x]$（$f \not\equiv 0$），设 $c_+(f; g)$ 与 $c_-(f; g)$ 分别为 $f$ 的实根中满足 $g(x) \gt 0$ 与 $g(x) \lt 0$ 的根数。对 $(f, f'g)$ 运行带负余数的 Euclid 除法（广义 Sturm 序列），在 $-\infty$ 与 $+\infty$ 处序列的**变号数之差**恰好等于 $c_+(f; g) - c_-(f; g)$！利用 $(g^0, g^1, g^2)$ 联立线性方程组，可直接算出满足 $g \gt 0$、$g = 0$、$g \lt 0$ 的根数——而每一步变号数只取决于系数多项式（结式与子结式）的正负号，从而把带不等式约束的 $\exists x$ 彻底消成系数的半代数条件！

**2. 柱形代数分解（Cylindrical Algebraic Decomposition, CAD；Collins 1975）**：给定有限族多项式 $P_1, \dots, P_s \in \mathbb{R}[x_1, \dots, x_n]$，沿坐标依次投影其判别式、结式与首项系数，把 $\mathbb{R}^{n-1}$ 剖分成有限个半代数“柱基胞腔”，使每个胞腔上诸 $P_i(\vec{x}', x_n)$ 的实根个数不变且永不相交；于是在每个胞腔上方，诸实根画出一叠互不相交的连续图曲面，把柱体切成有限层“图”与“带”，每层内所有 $P_i$ 的符号恒定！——注意：**这正是第 4 节 o-极小胞腔分解定理的半代数原型！**

### 3.3 $\mathbb{Q}_p$ 与 Ax–Kochen–Ershov / Macintyre 定理

来到第三个温顺局部域 $\mathbb{Q}_p$（衔接[第 6 章](./06-p-adic-numbers-adeles-tate-thesis.md)与[第 17 章](./17-dedekind-domains-ramification-local-fields.md)）。同样地，$\mathbb{Q}_p$ 在纯环语言 $\mathcal{L}_{\mathrm{ring}}$ 中**没有**量词消去：$\exists y\,(y^2 = x)$ 切出的平方元集 $(\mathbb{Q}_p)^2$ 既不有限也不余有限。实际上，整数环 $\mathbb{Z}_p$ 本身在 $\mathbb{Q}_p$ 中是存在可定义的！

**引理（用 Hensel 引理定义 $\mathbb{Z}_p$）**：
- 对奇素数 $p \ne 2$：$x \in \mathbb{Z}_p \iff \exists y \in \mathbb{Q}_p,\; 1 + p x^2 = y^2$。
- 对 $p = 2$：$x \in \mathbb{Z}_2 \iff \exists y \in \mathbb{Q}_2,\; 1 + 2 x^3 = y^3$。

*验证*：当 $p \ne 2$ 时，若 $v_p(x) \ge 0$，则 $1 + px^2 \equiv 1 \pmod p$，而 $f(y) = y^2 - (1+px^2)$ 在 $y_0 = 1$ 处导数 $f'(1) = 2 \in \mathbb{Z}_p^\times$，由[第 17 章](./17-dedekind-domains-ramification-local-fields.md) **Hensel 引理**知其为 $\mathbb{Z}_p$ 中的平方；反之若 $v_p(x) = -k \le -1$，则 $v_p(px^2) = 1 - 2k \lt 0 = v_p(1)$，由超度量强三角不等式得 $v_p(1 + px^2) = 1 - 2k$ 为**奇数**，绝不可能是平方！$p = 2$ 时同理：$v_2(x) \ge 0$ 时 $y^3 - (1+2x^3)$ 在 $y_0 = 1$ 处导数为 $3 \in \mathbb{Z}_2^\times$，Hensel 提升出立方根；$v_2(x) = -k \le -1$ 时 $v_2(1 + 2x^3) = 1 - 3k \not\equiv 0 \pmod 3$，不可能是立方！$\square$

与 $\mathbb{R}$ 添加 $\lt$ 就能 QE 类似，在 $\mathbb{Q}_p$ 上我们需要添加全体 $n$ 次幂谓词 $P_n(x) \iff \exists y\,(y^n = x)$（$n \ge 2$），构成 **Macintyre 语言** $\mathcal{L}_{\mathrm{Mac}} = \mathcal{L}_{\mathrm{ring}} \cup \{P_n : n \ge 2\}$。

**定理（Macintyre，1976）**：对每个素数 $p$，$\operatorname{Th}(\mathbb{Q}_p)$ 在 $\mathcal{L}_{\mathrm{Mac}}$ 中具有**能行量词消去**！特别地，$\operatorname{Th}(\mathbb{Q}_p)$ 是**可判定**的。

*(几何注记：从 Macintyre QE 立即可推知 $p$-进半代数集的拓扑温顺性——每个 $\mathbb{Q}_p$-可定义子集的一维投影都只有有限个孤立点，且局部上是开的；Denef 在 1984 年正是利用 Macintyre QE 与 $p$-进胞腔分解证明了 Igusa 局部 $\zeta$ 函数的有理性！)*

紧接着是一段比 Ax–Grothendieck 更加戏剧化的模型论传奇——**比较 $\mathbb{Q}_p$（混合特征 $(0, p)$）与局部函数域 $\mathbb{F}_p((t))$（等特征 $(p, p)$）**！

**定理（Ax–Kochen–Ershov [AKE] 转移原理，1965）**：

**1. 抽象 AKE 定理**：设 $(K_1, v_1)$ 与 $(K_2, v_2)$ 是两个 **Henselian 赋值域**（满足 Hensel 引理），且剩余域特征均为 **$0$**（即等特征 $(0, 0)$ 情形）。则它们在赋值域语言 $\mathcal{L}_{\mathrm{val}}$ 中初等等价，当且仅当其剩余域与值群分别初等等价：

$$(K_1, v_1) \equiv (K_2, v_2) \iff k_{K_1} \equiv k_{K_2} \;\text{ 且 }\; \Gamma_{K_1} \equiv \Gamma_{K_2}.$$

**2. 经由超积与 Łoś 定理的素数转移**：取全体素数集 $\mathcal{P}$ 上的任意非主**超滤子（ultrafilter）** $\mathcal{U}$（含所有余有限集），构造两个**超积（ultraproduct）**

$$K := \prod_{p \in \mathcal{P}} \mathbb{Q}_p \big/ \mathcal{U}, \qquad L := \prod_{p \in \mathcal{P}} \mathbb{F}_p((t)) \big/ \mathcal{U}.$$

由 **Łoś 定理**（一阶语句在超积中为真 $\iff$ 使该语句为真的下标集合属于 $\mathcal{U}$）：
- $K$ 与 $L$ 都是 Henselian 赋值域（Hensel 引理可写成一阶公理模式）；
- 两者的**剩余域**都是 $\prod_{p} \mathbb{F}_p / \mathcal{U}$——由于对任意固定 $n \ge 1$ 仅有有限个素数满足 $n = 0 \in \mathbb{F}_p$，该剩余域的特征恰好是 **$0$**！
- 两者的**值群**都是 $\prod_{p} \mathbb{Z} / \mathcal{U}$（Presburger 算术的一个非标准模型），完全相同！

于是 $K$ 与 $L$ 均满足等特征 $(0, 0)$ 的 AKE 条件，从而 **$K \equiv L$**！因为这对**一切**非主超滤子 $\mathcal{U}$ 都成立，由 Łoś 定理立得惊人的渐近等价：

$$\boxed{\;\text{对任意固定一阶语句 }\varphi,\;\;\exists\, p_0(\varphi),\;\forall\, p \ge p_0(\varphi),\quad \mathbb{Q}_p \models \varphi \;\iff\; \mathbb{F}_p((t)) \models \varphi.\;}$$

**经典应用——Artin 猜想的“渐近证明”与 Terjanian 惊天反例**：

1936 年 Emil Artin 猜想：$\mathbb{Q}_p$ 满足 $C_2$ 性质，即对每个次数 $d \ge 1$，任意含 $n \gt d^2$ 个变量的 $d$ 次齐次多项式 $F(x_1, \dots, x_n) \in \mathbb{Q}_p[x_1, \dots, x_n]$ 都在 $\mathbb{Q}_p$ 中存在非平凡零点。
- 在有限域 $\mathbb{F}_p$ 上，经典的 **Chevalley–Warning 定理**（$n \gt d$ 时齐次方程有非平凡零点）表明 $\mathbb{F}_p$ 是 $C_1$ 域；
- 1952 年 **Serge Lang** 证明：若 $k$ 是 $C_1$ 域，则形式幂级数域 $k((t))$ 是 $C_2$ 域！因此对**所有** $d \ge 1$ 和**所有**素数 $p$，$\mathbb{F}_p((t))$ 皆满足 Artin 性质 $\varphi_d$！
- 对固定的 $d$，“一切 $d^2 + 1$ 元 $d$ 次齐次多项式皆有非平凡零点”是单条一阶语句 $\varphi_d$！套用 AKE 转移原理，立刻得到 **Ax–Kochen 定理（1965）**：*对每个次数 $d \ge 1$，存在阈值 $p_0(d)$，使 Artin 猜想在所有 $p \ge p_0(d)$ 的 $\mathbb{Q}_p$ 上成立！*

所有人都以为剩下只是把有限个小素数逐个扫平——然而仅仅一年后，**Guy Terjanian（1966）**抛出了震惊数论界的反例，证明阈值 $p_0(d)$ 竟是**货真价实不可消除的**：

**Terjanian 反例（$d = 4,\; n = 18 \gt 4^2 = 16,\; p = 2$）**：考虑三元四次型

$$G(x, y, z) := x^4 + y^4 + z^4 - (x^2 y^2 + y^2 z^2 + z^2 x^2) - xyz(x + y + z).$$

直接检验模 $4$ 性质（$(x, y, z) \in \mathbb{Z}_2^3$）：
- 若 $x, y, z$ 全为偶数，则 $G(x, y, z) \equiv 0 \pmod{16}$；
- 若不全为偶数：一奇二偶时明显 $G \equiv 1 \pmod 4$；二奇一偶时（设 $x, y$ 奇、$z$ 偶）$x+y+z$ 亦偶故 $4 \mid z(x+y+z)$，从而 $G \equiv 1 + 1 - 1 = 1 \pmod 4$；三者全奇时 $x^4+y^4+z^4 - (x^2y^2+y^2z^2+z^2x^2) \equiv 3 - 3 = 0 \pmod 4$，且检验 $(x,y,z) \bmod 4 \in \{\pm 1\}^3$ 知 $xyz(x+y+z) \equiv 3 \pmod 4$，故 $G \equiv -3 \equiv 1 \pmod 4$！

综上：**$G(x, y, z) \equiv 0 \pmod{16}$（全偶）或 $G(x, y, z) \equiv 1 \pmod 4$（不全偶）！** 现在构造 18 元 4 次型：

$$F(\vec{x}_1, \dots, \vec{x}_6) := G(\vec{x}_1) + G(\vec{x}_2) + G(\vec{x}_3) + 4\bigl(G(\vec{x}_4) + G(\vec{x}_5) + G(\vec{x}_6)\bigr).$$

若 $F = 0$ 在 $\mathbb{Q}_2$ 中有非平凡解，清分母并消去公因子 $2$ 得本原解 $\in \mathbb{Z}_2^{18}$（至少一个坐标为奇数）。模 $4$ 得 $G(\vec{x}_1) + G(\vec{x}_2) + G(\vec{x}_3) \equiv 0 \pmod 4$；因每项只取 $0$ 或 $1 \pmod 4$，必三项全为 $0 \pmod 4$，迫使 $\vec{x}_1, \vec{x}_2, \vec{x}_3$ 全偶！从而前三项之和被 $16$ 整除，方程除以 $4$ 后再模 $4$ 得 $G(\vec{x}_4) + G(\vec{x}_5) + G(\vec{x}_6) \equiv 0 \pmod 4$，迫使 $\vec{x}_4, \vec{x}_5, \vec{x}_6$ 亦全偶——与本原性矛盾！

模型论既给了 Artin 猜想的终极肯定（对所有充分大的 $p$），又精准划出了小素数 $p=2$ 处真实存在的算术裂隙！

---

## 4. o-极小性：Grothendieck “温顺拓扑”的实现

1984 年，Alexander Grothendieck 在著名的纲领性手稿《*Esquisse d'un Programme*》中抱怨：一般点集拓扑放进了太多病态怪物——康托尔集、Peano 空间填充曲线、$\sin(1/x)$ 的无限振荡——这些怪物在代数几何与解析几何中本不该存在；数学需要一套公理化的**“温顺拓扑（topologie modérée / tame topology）”**。几乎在同一时期，模型论学家 van den Dries、Pillay 与 Steinhorn 发现，**只需一条惊人简洁的一维逻辑公理，就能自动长出 Grothendieck 梦想中的整套温顺几何！**

### 4.1 公理定义与一维/高维几何奇迹

**定义（o-极小性，order-minimality）**：设 $\mathcal{R} = (R, \lt, \dots)$ 是一个无端点的稠密线性序结构的扩张（最核心的情形是实数域 $(\mathbb{R}, +, -, \cdot, 0, 1, \lt)$ 添上若干新函数/关系符号）。称 $\mathcal{R}$ 是 **o-极小（o-minimal）**的，如果**$R$ 的每一个（允许带参数的）$\mathcal{R}$-可定义子集 $A \subseteq R$ 都是有限个单点与有限个开区间 $(a, b)$（允许 $a = -\infty,\; b = +\infty$）的并**。

这条公理只约束了**一维直线 $R^1$**，却立竿见影地带来第一条杀手级推论：

**推论（封杀 $\mathbb{Z}$）**：任何 o-极小结构都不可能定义出整数集 $\mathbb{Z}$（或任何无限离散子集），因为 $\mathbb{Z}$ 包含无穷多个孤立点，无法写成有限个点与开区间的并！

令人难以置信的是，**一维的极简公理会通过归纳自动锁死任意高维 $R^n$ 中的全部可定义集与可定义函数**！

**定理（单调性定理，1D）**：设 $f\colon (a, b) \to R$ 是 o-极小结构 $\mathcal{R}$ 中的可定义函数。则存在有限个分点 $a = c_0 \lt c_1 \lt \dots \lt c_k = b$，使得在每个开子区间 $(c_i, c_{i+1})$ 上，$f$ 连续且**要么恒为常数，要么严格递增，要么严格递减**。（当 $\mathcal{R}$ 扩张实数域 $\mathbb{R}$ 时，对任意固定整数 $p \ge 1$，还可进一步细分为分片 $C^p$ 光滑！）

*直觉*：利用 o-极小性考察集合 $\{x : f\text{ 在 }x\text{ 处局部常值}\}$、$\{x : f\text{ 局部递增}\}$ 等——它们本身都是一阶可定义的，因此各自只能分裂成有限个区间！

为陈述高维主定理，归纳定义 $R^n$ 中的**胞腔（cell）**：
- $n = 1$：$0$-胞腔是单点 $\{c\}$，$1$-胞腔是开区间 $(a, b)$；
- 从 $R^m$ 升到 $R^{m+1}$：设 $C \subseteq R^m$ 是胞腔，$f, g\colon C \to R$ 是连续可定义函数且在 $C$ 上恒有 $f \lt g$（允许取 $-\infty, +\infty$）。则 $R^{m+1}$ 中位于 $C$ 上方的胞腔分为两类：
  1. **图胞腔**：$\Gamma(f) := \{(x, f(x)) : x \in C\}$；
  2. **带胞腔**：$(f, g)_C := \{(x, y) \in C \times R : f(x) \lt y \lt g(x)\}$。

显然每个胞腔都同胚于某个开立方体 $(0, 1)^d$（单点记为 $d = 0$）。

**定理（胞腔分解定理，Knight–Pillay–Steinhorn 1986）**：在任意 o-极小结构 $\mathcal{R}$ 中：
1. 对任意有限族可定义集 $A_1, \dots, A_k \subseteq R^n$，存在将 $R^n$ 剖分为**有限个**互不相交胞腔的分解 $\mathcal{D}$，使得每个 $A_j$ 都是 $\mathcal{D}$ 中若干胞腔的并；
2. 对任意可定义函数 $f\colon A \to R$，可选择与 $A$ 相容的胞腔分解，使 $f$ 限制在每个胞腔上都连续（在 $\mathbb{R}$ 扩张上，可使所有胞腔边界函数与 $f$ 皆为 $C^p$ 光滑！）。

**胞腔分解直接驱逐了全部拓扑怪物**：
- 每个可定义集 $X \subseteq \mathbb{R}^n$ 都只有**有限个连通分支**，且每个连通分支本身仍可定义；
- 康托尔集（不可数多连通分支）、$\sin(1/x)$ 的图像（与水平线 $y=0$ 有无穷多孤立交点）、Peano 空间填充曲线（违反可定义映射不增维性质）统统不可能是可定义集！
- **一致有限性（Uniform Finiteness）**：设 $\{X_t\}_{t \in T}$ 是一个可定义参数族（即 $\{(t, x) : x \in X_t\}$ 可定义）。由总空间的胞腔分解立得：存在仅依赖该族的常数 $M$，使得每个纤维 $X_t$ 的连通分支数 $\le M$；特别地，**凡是有限纤维 $X_t$，其基数一致满足 $\# X_t \le M$！**（这是第 5 节 Pila–Wilkie 定理的收尾关键！）
- 每个可定义集具有良定义的**欧拉示性数** $\chi(X) := \sum_{C \in \mathcal{D},\, C \subseteq X} (-1)^{\dim C}$，不依赖于胞腔分解的选取，且对不相交并可加、对笛卡尔积可乘！

### 4.2 o-极小结构的“动物园”与刀锋边界

实数域 $\mathbb{R}$ 到底可以添入哪些超越函数，同时**不破坏** o-极小性？经过半个世纪的探索，数学家建起了一座蔚为壮观的温顺动物园：

**1. $\mathbb{R}_{\mathrm{alg}} = (\mathbb{R}, +, -, \cdot, 0, 1, \lt)$**：由 Tarski–Seidenberg 定理，一维半代数集就是有限个点与开区间的并，故 $\mathbb{R}_{\mathrm{alg}}$ 是最基础的 o-极小结构。

**2. $\mathbb{R}_{\mathrm{an}}$（限制解析函数）**：对每个在闭立方体 $[0, 1]^n$ 的某个开邻域上实解析的函数 $f$，定义其**限制版本** $\tilde{f}\colon \mathbb{R}^n \to \mathbb{R}$（在 $[0, 1]^n$ 内等于 $f$，在外部取 $0$）。把所有这类 $\tilde{f}$ 全部添进 $\mathbb{R}_{\mathrm{alg}}$ 得到 $\mathbb{R}_{\mathrm{an}}$。借助 **Gabrielov 补集定理（1968）**（紧区域上次解析集的补仍是次解析集），van den Dries（1986）与 Denef–van den Dries（1988）证明：**$\mathbb{R}_{\mathrm{an}}$ 是 o-极小的！**（注意：像 $\sin|_{[0, 2\pi]}$、$\exp|_{[0, 1]}$、紧区间上的椭圆函数与模形式 $q$-展开都在 $\mathbb{R}_{\mathrm{an}}$ 里！）

**3. $\mathbb{R}_{\exp} = (\mathbb{R}, +, -, \cdot, 0, 1, \lt, \exp)$（全局实指数函数）**：**Alex Wilkie（1996）**的里程碑定理证明了 **$\mathbb{R}_{\exp}$ 是 o-极小的！**
- **一个精妙的陷阱**：与 $\mathbb{R}_{\mathrm{alg}}$ 不同，$\mathbb{R}_{\exp}$ 在语言 $\mathcal{L}_{\mathrm{or}}(\exp)$ 中**不具有**量词消去（van den Dries 证明：诸如 $e^{-1/x}$ 在 $x \to 0^+$ 处的平坦行为无法只靠无量词指数多项式刻画）！
- **Wilkie 的两步绝杀**：(a) Wilkie 证明了 $\mathbb{R}_{\exp}$ 是**模型完备（model complete）**的——即每一个公式都等价于一个**纯存在公式**（几何上：每个可定义集都是一组指数多项式方程 $P(\vec{x}, \vec{y}, e^{\vec{x}}, e^{\vec{y}}) = 0$ 解集的投影！）；(b) 早在 1980 年，**Askold Khovanskii** 在**少项式（fewnomial）与 Pfaffian 函数理论**中证明：任何由满足一阶三角微分方程组（如 $y' = y$）的 Pfaffian 方程组切出的集合，都只有**有限个连通分支**！把 Khovanskii 有限性套在投影前的高维解集上，投影不会增加连通分支数，故一维可定义集只能有有限个连通分支——即有限个点与开区间！o-极小性大功告成！

**4. $\mathbb{R}_{\mathrm{an},\exp}$**：把限制解析函数与全局指数函数**合二为一**！**van den Dries–Macintyre–Marker 与 van den Dries–Miller（1994）**证明：**$\mathbb{R}_{\mathrm{an},\exp}$ 仍是 o-极小的**（且添入对数 $\log$ 与限制除法后甚至拥有量词消去）！这正是后文处理模 $j$-函数在尖点 $i\infty$ 附近行为的终极舞台！

**5. 刀锋边界——加上全局 $\sin(x)$ 瞬间毁灭**：限制在 $[0, 2\pi]$ 上的 $\sin(x)$ 乖巧地住在 $\mathbb{R}_{\mathrm{an}}$ 里；可一旦把**全局周期函数 $\sin(x)$** 放进 $(\mathbb{R}, +, \cdot, \lt)$，集合 $\{x \in \mathbb{R} : \sin(\pi x) = 0\} = \mathbb{Z}$ 立即可定义（甚至无需参数 $\pi$，详见自检题 3）！o-极小性瞬间灰飞烟灭，连同整个 Peano 算术与射影集合的狂野深渊一并涌了进来！

### 4.3 Tarski 指数问题与 Macintyre–Wilkie 定理（1996）

1948 年 Tarski 在证明 $\operatorname{Th}(\mathbb{R}_{\mathrm{alg}})$ 可判定后顺手抛出一道名题：**添上指数函数后，$\operatorname{Th}(\mathbb{R}_{\exp})$ 是否仍然可判定？**

既然 Wilkie 已经证明 $\mathbb{R}_{\exp}$ 既模型完备又 o-极小，为什么可判定性没有自动落袋？

卡脖子之处在于**“指数常数的零判定预言机（zero-testing oracle）”**：要让算法递归列出 $\operatorname{Th}(\mathbb{R}_{\exp})$ 的完整公理并运行搜索，我们必须能判定任意有理系数指数多项式方程组（例如 $e^x + x = 2$ 与其它方程的相交）是否有实解、特别是是否有**非正则（奇异）零点**（即 Jacobian 退化的意外重合点）！如果没有超越数论排除意外的代数相关性，算法永远无法确信“一个逼近到小数点后 $10^{100}$ 位都等于 $0$ 的指数表达式究竟是真的等于 $0$，还是只是非常小”！

回看[第 20 章](./20-diophantine-approximation-transcendence.md)中超越数论的终极纲领——**Schanuel 猜想**：若 $z_1, \dots, z_n \in \mathbb{C}$ 在 $\mathbb{Q}$ 上线性无关，则

$$\operatorname{tr.deg}_{\mathbb{Q}}\,\mathbb{Q}\bigl(z_1, \dots, z_n, e^{z_1}, \dots, e^{z_n}\bigr) \ge n.$$

**定理（Macintyre–Wilkie，1996）**：**如果 Schanuel 猜想（甚至仅其实数版本）成立，那么 $\operatorname{Th}(\mathbb{R}_{\exp})$ 是可判定的！**

*核心直觉*：Schanuel 猜想强行压低了指数簇上非平凡代数关系的维度，保证实指数多项式方程组的孤立零点可以通过有效微分消除化归为**正则（非退化）零点**，从而可用区间算术 + Newton 迭代在有限步内验明存在性；配合 Wilkie 的模型完备性公理化，整个一阶理论的可判定算法得以闭合！

> **前沿注记**：在 2026 年 12 月 OpenAI 团队发布的算术张量几何预印本系列中（参见[论文阅读第 4 篇](../../paper-reading/docs/04-openai-arithmetic-tensor-geometry.md)），作者宣称给出了 Schanuel 猜想的证明；若该证明经受住数学界严格的同行评议检验，经由 Macintyre–Wilkie 定理，悬置近八十年的 **Tarski 实指数域可判定性问题**也将作为一个直接推论迎刃而解。

---

## 5. 温顺反杀狂野：Pila–Wilkie 计数定理与 Pila–Zannier 策略

如果说第 2–4 节的主题是“划分温顺与狂野的边界”，那么 2006 年之后的故事则是数学史上最意想不到的反转：**把温顺几何（o-极小性）当成武器，反过来攻破最狂野的丢番图方程与算术几何大猜想！**

### 5.1 高度函数与 Pila–Wilkie 计数定理（2006）

对既约有理数 $q = a/b \in \mathbb{Q}$（$\gcd(a, b) = 1,\; b \ge 1$），定义其**乘法高度（multiplicative height）**

$$H(a/b) := \max(\lvert a\rvert, b).$$

对有理点 $\vec{x} = (x_1, \dots, x_n) \in \mathbb{Q}^n$，记 $H(\vec{x}) := \max_{1 \le i \le n} H(x_i)$。更一般地，对次数 $d = [\mathbb{Q}(\alpha):\mathbb{Q}]$ 的代数数 $\alpha \in \overline{\mathbb{Q}}$，设其本原极小多项式为 $P(T) = a_d T^d + \dots + a_0 = a_d \prod_{j=1}^d (T - \alpha_j) \in \mathbb{Z}[T]$（$a_d \gt 0$），其**绝对乘法 Weil 高度**为

$$H(\alpha) := \left(a_d \prod_{j=1}^d \max(1, \lvert \alpha_j\rvert)\right)^{1/d}.$$

（当 $\alpha = a/b \in \mathbb{Q}$ 时，$P(T) = bT - a$，$H(\alpha) = b\max(1, \lvert a/b\rvert) = \max(\lvert a\rvert, b)$，与有理数高度完全一致！且对固定次数 $d \le k$，Weil 高度 $H(\alpha)^d$ 与多项式系数绝对值极大值 $H_{\mathrm{naive}}(\alpha) = \max_j \lvert a_j\rvert$ 在常数因子意义下多项式等价。）

设 $X \subseteq \mathbb{R}^n$ 是某个 o-极小扩张 $\mathcal{R}$ 中的可定义集。定义：
- **代数部分 $X^{\mathrm{alg}}$**：$X$ 中所含全部**连通正维（$\dim \ge 1$）半代数子集**的并（特别注意：孤立点不归入 $X^{\mathrm{alg}}$！）；
- **超越部分 $X^{\mathrm{trans}}$**：$X^{\mathrm{trans}} := X \setminus X^{\mathrm{alg}}$；
- **计数函数**：对 $H \ge 1$ 及整数 $k \ge 1$，记

$$N(X, H) := \#\bigl\{\vec{x} \in X \cap \mathbb{Q}^n : H(\vec{x}) \le H\bigr\},$$

$$N_k(X, H) := \#\bigl\{\vec{x} \in X \cap \overline{\mathbb{Q}}^n : \forall i,\; [\mathbb{Q}(x_i):\mathbb{Q}] \le k \text{ 且 } H(x_i) \le H\bigr\}.$$

**定理（Pila–Wilkie 计数定理，*Duke Math. J.* 2006；代数点推广：Pila 2009）**：设 $X \subseteq \mathbb{R}^n$ 在某 o-极小结构中可定义。则对任意 $\varepsilon \gt 0$ 与任意正整数 $k \ge 1$，存在常数 $c(X, k, \varepsilon) \gt 0$，使得对所有 $H \ge 1$，

$$\boxed{\;N_k\bigl(X^{\mathrm{trans}},\, H\bigr) \;\le\; c(X, k, \varepsilon)\, H^\varepsilon.\;}$$

特别取 $k = 1$ 得有理点版本：$N(X^{\mathrm{trans}}, H) \le c(X, \varepsilon)\, H^\varepsilon$！

**为什么必须剔除代数部分 $X^{\mathrm{alg}}$？三个一眼看透的对比算例**：

**1. 抛物线 $X_1 = \{(x, x^2) : x \in \mathbb{R}\}$**：整条曲线是代数的，故 $X_1^{\mathrm{alg}} = X_1,\; X_1^{\mathrm{trans}} = \emptyset$。若不剔除代数部分：单看整点 $(m, m^2)$（$\lvert m\rvert \le H^{1/2}$）就已有 $\asymp H^{1/2}$ 个；计入全部有理点 $(a/b, a^2/b^2)$（$\lvert a\rvert, b \le H^{1/2},\; \gcd(a,b)=1$）更有 $\asymp H$ 个——呈多项式级爆发，远大于 $O(H^\varepsilon)$！

**2. 指数曲线 $X_2 = \{(x, 2^x) : x \in \mathbb{R}\}$**（$\mathbb{R}_{\exp}$-可定义）：$2^x$ 是超越函数，$X_2$ 不含任何正维半代数曲线，故 $X_2^{\mathrm{trans}} = X_2$。何时 $(a/b, 2^{a/b}) \in \mathbb{Q}^2$？当且仅当 $2^{a/b} \in \mathbb{Q}$，由算术基本定理这迫使 $b = 1$！于是有理点只有 $(n, 2^n)$（$n \in \mathbb{Z}$），满足 $H(n, 2^n) \le H \iff \lvert n\rvert \le \log_2 H$，总计 **$O(\log H) \ll_\varepsilon H^\varepsilon$** 个！（且这说明 $O(H^\varepsilon)$ 绝不能把 $H^\varepsilon$ 换成有界常数 $O(1)$！）

**3. 自然指数曲线 $X_3 = \{(x, e^x) : x \in \mathbb{R}\}$**（$\mathbb{R}_{\exp}$-可定义）：由[第 20 章](./20-diophantine-approximation-transcendence.md)的 **Lindemann–Weierstrass 定理**，对任何非零代数数 $x$，$e^x$ 都是超越数！故 $X_3$ 上**唯一的**有理点（乃至代数点）只有 $(0, 1)$！

**4. 高维混合例 $X_4 = \{(x, y, z) \in [2, 3]^3 : z = x^y\}$**（$\mathbb{R}_{\exp}$-可定义，因为 $x^y = \exp(y\ln x)$）：当 $y = 2$ 时切片 $\{(x, 2, x^2)\}$ 是一条半代数曲线，属于 $X_4^{\mathrm{alg}}$；但剔除所有这类正维半代数片后，$X_4^{\mathrm{trans}}$ 上的有理点仍受 $O(H^\varepsilon)$ 压制！

### 5.2 Pila–Wilkie 的双柱证明骨架

这个看起来像黑魔法的定理，底层却由两根极其透明的分析与代数柱子撑起：

#### 柱子一：Bombieri–Pila 行列式法（1989）

先看最干净的一维情形：设 $\Gamma = \{(x, f(x)) : x \in [0, 1]\}$ 是一条 $C^D$ 光滑曲线，满足所有直到 $D$ 阶的导数有界 $\lvert f^{(s)}(x)\rvert \le 1$（$0 \le s \le D$）。

任选一个目标次数 $d \ge 1$，记次数 $\le d$ 的二元单项式 $x^i y^j$（$i + j \le d$）的个数为

$$D := \binom{d + 2}{2} = \frac{(d + 1)(d + 2)}{2}.$$

把 $[0, 1]$ 切成若干长度为 $\delta$ 的小区间 $I$。假设某个小区间 $I$ 内至少落进了 $D$ 个高度 $\le H$ 的有理点 $P_k = (x_k, y_k) = (a_k/q_k, b_k/r_k) \in \Gamma$（$k = 1, \dots, D$，其中 $q_k, r_k \le H$）。构造 $D \times D$ **插值矩阵** $M := \bigl(x_k^i y_k^j\bigr)_{1 \le k \le D,\; i+j \le d}$，并考察其行列式 $\Delta := \det M$：

**1. 算术下界（若 $\Delta \ne 0$）**：对矩阵第 $k$ 行的所有元素 $x_k^i y_k^j$（$i + j \le d$），同乘以 $(q_k r_k)^d$ 后全变为**整数**！因此 $\Delta \cdot \prod_{k=1}^D (q_k r_k)^d \in \mathbb{Z}$。如果 $\Delta \ne 0$，其绝对值至少为 $1$，故

$$\lvert \Delta \rvert \;\ge\; \prod_{k=1}^D (q_k r_k)^{-d} \;\ge\; H^{-2dD}.$$

**2. 解析上界（广义 Vandermonde / Taylor 展开）**：设 $x_0$ 为小区间 $I$ 的左端点，记 $\phi_m(x) := x^i f(x)^j$（$m = 1, \dots, D$ 编号所有单项式）。把每个 $\phi_m(x_k)$ 在 $x_0$ 处做 $D - 1$ 阶 Taylor 展开：

$$\phi_m(x_k) = \sum_{s=0}^{D-1} \frac{\phi_m^{(s)}(x_0)}{s!}(x_k - x_0)^s + O_d(\delta^D).$$

矩阵 $M$ 近似分解为 Vandermonde 矩阵 $\bigl((x_k - x_0)^s\bigr)_{k, s}$ 与 Taylor 系数矩阵的乘积！由于第 $s$ 列都挂着因子 $(x_k - x_0)^s = O(\delta^s)$（$s = 0, 1, \dots, D - 1$），展开行列式（或对行做差商消元）立得总幂次为 $\sum_{s=0}^{D-1} s = \binom{D}{2} = \frac{D(D-1)}{2}$：

$$\lvert \Delta \rvert \;\le\; C(d)\, \delta^{\frac{D(D-1)}{2}}.$$

**3. 上下界对撞迫使 $\Delta = 0$**：只要选取 $\delta$ 满足 $C(d)\, \delta^{D(D-1)/2} \lt H^{-2dD}$，即

$$\delta \;=\; c_1(d)\, H^{-\frac{4d}{D - 1}},$$

算术下界与解析上界就会矛盾，从而强行迫使 **$\Delta = 0$**！

**4. 几何归拢与指数趋零**：既然 $I$ 内任意 $D$ 个有理点的插值行列式都为零，这些点对应的单项式向量组 $\bigl(x_k^i y_k^j\bigr)_{i+j \le d}$ 线性相关——即 $I$ 内**全部**高度 $\le H$ 的有理点全都落在**同一条次数 $\le d$ 的代数曲线** $Q(x, y) = 0$ 上！

一共需要多少个长度为 $\delta$ 的小区间才能盖住 $[0, 1]$？所需区间数至多为 $\lceil 1/\delta \rceil = O_d\bigl(H^{\frac{4d}{D-1}}\bigr)$。代入 $D - 1 = \frac{(d+1)(d+2)}{2} - 1 = \frac{d(d+3)}{2}$，指数神奇地化简为

$$\frac{4d}{D - 1} = \frac{8}{d + 3} \;\xrightarrow{\;d \to \infty\;}\; 0!$$

给定任意 $\varepsilon \gt 0$，只需挑一个大次数 $d$ 使 $\frac{8}{d+3} \lt \varepsilon$，于是 $\Gamma$ 上全部高度 $\le H$ 的有理点就被包进了至多 $O_\varepsilon(H^\varepsilon)$ 条次数 $\le d$ 的代数曲线的并集里！

最后一步，**o-极小性登场收官**：如果 $\Gamma$ 是超越曲线（不含半代数弧段），那么 $\Gamma$ 与任意次数 $\le d$ 的代数曲线 $\{Q = 0\}$ 的交集必为有限集；由第 4.1 节的**一致有限性**，交点数被一个只依赖 $\Gamma$ 与 $d$、完全不依赖 $Q$ 系数的常数 $B(\Gamma, d)$ 统一封顶！两者相乘立得 $N(\Gamma, H) \le O_\varepsilon(H^\varepsilon) \cdot B(\Gamma, d) = c(\Gamma, \varepsilon)\, H^\varepsilon$！

#### 柱子二：Yomdin–Gromov $C^r$-重参数化引理

真实的可定义集 $X \subseteq \mathbb{R}^n$ 未必光滑、导数未必有界（例如 $y = \sqrt{x}$ 在 $x = 0$ 处导数爆到 $\infty$），而且维数 $m = \dim X$ 可以任意高！如何把一般 $X$ 喂进 Bombieri–Pila 行列式引擎？

**定理（Yomdin–Gromov $C^r$-重参数化引理，Pila–Wilkie o-极小版本）**：设 $X \subseteq [0, 1]^n$ 是在某 o-极小结构中可定义的 $m$ 维集合，$r \ge 1$ 为任意整数。则存在**有限个**可定义 $C^r$ 映射 $\phi_1, \dots, \phi_M\colon (0, 1)^m \to X$，使得：
1. 它们的像覆盖整个 $X$（在 $X$ 可被紧化或分片到 $[0,1]^n$ 之后）；
2. 对每个 $j$ 及一切阶数 $\lvert\alpha\rvert \le r$ 的偏导数，一致成立 **$\lvert D^\alpha \phi_j \rvert \le 1$**；
3. 覆盖片数 $M = M(X, r)$ 在可定义参数族中**一致有界**！

*(一维直观例：对 $y = \sqrt{x}$ ($x \in (0, 1)$)，换参 $x = t^2$ 即变为 $(t^2, t)$，各阶导数瞬间全被 $2$ 压平！)*

配合高维行列式法（将 $m$ 维参数片上的高度 $\le H$ 有理点全部收进 $O_\varepsilon(H^\varepsilon)$ 个代数超曲面中），再对交集 $X \cap \{Q = 0\}$ 按维数 $m$ 做归纳——若交集维数下降则归入归纳假设，若维数不降则该片落在代数超曲面内，迭代下去自然剥离出代数部分 $X^{\mathrm{alg}}$——整座 Pila–Wilkie 定理大厦就此完工！

### 5.3 Pila–Zannier 策略：当 $O(H^\varepsilon)$ 迎头撞上 $H^\delta$

2008 年，Jonathan Pila 与 Umberto Zannier 发明了一套横扫当代丢番图几何的四步引擎（**Pila–Zannier 策略**），将“温顺计数上界”与“数论伽罗瓦下界”对撞：

**1. 温顺单值化**：把算术几何空间 $S$（阿贝尔簇 $A(\mathbb{C})$ 或模曲线积 $Y(1)^n$）写成复解析覆盖 $\pi\colon \Omega \to S$，并限制到一个**基本域** $\mathcal{F} \subseteq \Omega$，使得 $\pi|_{\mathcal{F}}$ 在某个 o-极小结构（$\mathbb{R}_{\mathrm{an}}$ 或 $\mathbb{R}_{\mathrm{an},\exp}$）中**可定义**。

**2. 拉回与高度控制**：对代数子簇 $V \subseteq S$，考虑原像 $Z := (\pi|_{\mathcal{F}})^{-1}(V) \subseteq \mathcal{F}$——它自动是 o-极小可定义集！而且 $V$ 中的**特殊点**（挠点、CM 点）经 $\pi|_{\mathcal{F}}$ 拉回到 $Z$ 里，恰好变成有理点或有界次代数点，且其高度 $H$ 受特殊点算术复杂度多项式控制！

**3. 上下界对撞**：若 $V$ 定义在数域 $K$ 上，一个复杂度为 $N$ 的特殊点 $P \in V$ 绝不孤单——它的整个伽罗瓦轨道 $\operatorname{Gal}(\overline{K}/K) \cdot P$ 全都躺在 $V$ 里！由深层算术数论定理，轨道大小满足**多项式下界 $\gg N^\delta$**（$\delta \gt 0$）。而 Pila–Wilkie 给出 $Z^{\mathrm{trans}}$ 中高度 $\le N^C$ 的点数至多 **$O_\varepsilon(N^\varepsilon)$**！取 $\varepsilon \lt \delta$，当 $N$ 足够大时，$N^\delta \gg N^\varepsilon$ 强行把拉回点挤进**代数部分 $Z^{\mathrm{alg}}$**！

**4. 函数超越性（Ax–Lindemann 定理）**：问：“如果一个正维半代数集 $Y \subseteq Z$ 在超越映射 $\pi$ 下的像落在代数簇 $V$ 里，这可能发生吗？”答案只能是：**$\pi(Y)$ 的 Zariski 闭包必定是包含在 $V$ 里的“双代数/特殊子簇”！**

下面看这套引擎在两大世纪猜想上的巅峰实战！

#### 实战一：Manin–Mumford 猜想（Pila–Zannier 2008 新证明）

**定理（Raynaud 1983；Pila–Zannier 2008）**：设 $A$ 是定义在 $\mathbb{C}$ 上的阿贝尔簇（参见[代数几何第 2 章](../../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md)），$V \subseteq A$ 是代数子簇。则 $V$ 中全体挠点 $V \cap A_{\mathrm{tors}}$ 的 Zariski 闭包是有限个**挠陪集**（$p + B$，其中 $p \in A_{\mathrm{tors}}$，$B \subseteq A$ 为阿贝尔子簇）的并。

*（特别地，把亏格 $g \ge 2$ 的光滑曲线 $C$ 借 Abel–Jacobi 映射嵌入其雅可比簇 $J(C)$，因 $C$ 不包含正维阿贝尔子簇，立刻推出 **$C \cap J(C)_{\mathrm{tors}}$ 是有限集**！）*

**Pila–Zannier 证明主线（经专门化可设 $A, V$ 定义在数域 $K$ 上）**：
- **单值化与 $\mathbb{R}_{\mathrm{an}}$-可定义性**：复环面单值化 $\pi\colon \mathbb{C}^g \to A(\mathbb{C}) \cong \mathbb{C}^g / \Lambda$。选定格 $\Lambda \cong \mathbb{Z}^{2g}$ 的一组基，把 $\mathbb{C}^g$ 实线性等同为 $\mathbb{R}^{2g}$，取紧致基本域 $\mathcal{F} = [0, 1)^{2g}$。因为 $\pi$ 在紧盒 $[0, 1]^{2g}$ 的开邻域上全纯（实解析），**$\pi|_{\mathcal{F}}$ 直接在 $\mathbb{R}_{\mathrm{an}}$ 中可定义**！
- **挠点变有理点**：$A(\mathbb{C})$ 中阶数为 $N$ 的挠点 $P$，在 $\mathcal{F} = [0, 1)^{2g}$ 中的原像恰是有理向量 $\vec{q} \in \frac{1}{N}\mathbb{Z}^{2g} \cap [0, 1)^{2g}$，其乘法高度立即可见 **$H(\vec{q}) \le N$**！
- **伽罗瓦下界**：由 Masser（1984）定理（亦与 Serre 开像定理一脉相承），存在仅依赖 $A, K$ 的常数 $c, \delta \gt 0$，使每个精确阶为 $N$ 的挠点满足 $[K(P):K] \ge c\, N^\delta$。所有这 $\ge c N^\delta$ 个伽罗瓦共轭点都是 $V$ 上的 $N$-阶挠点，全部拉回为 $Z = (\pi|_{\mathcal{F}})^{-1}(V)$ 上高度 $\le N$ 的有理点！
- **对撞与收官**：由 Pila–Wilkie，$N(Z^{\mathrm{trans}}, N) \le c'(Z, \delta/2)\, N^{\delta/2}$。一旦 $N$ 大于某个阈值，$c N^\delta \gt c' N^{\delta/2}$ 迫使至少一个拉回点落入 $Z^{\mathrm{alg}}$——即 $Z$ 含有一条实代数曲线（进而由复结构知含有一条复直线段）！由阿贝尔簇上的 **Ax–Lindemann 定理**，复直线段在 $\pi$ 下的像的 Zariski 闭包必为某正维阿贝尔子簇的平移 $p + B \subseteq V$！按维数归纳（商掉 $B$），证毕！

#### 实战二：André–Oort 猜想（Pila 2011 与 Pila–Shankar–Tsimerman 2021–2023）

回顾[第 7 章](./07-modular-forms-and-modularity.md)与[第 7s3 章](./07s3-modular-functions-hauptmoduln-lattice-theta-series.md)：模曲线 $Y(1) = \mathrm{SL}_2(\mathbb{Z})\backslash\mathbb{H} \xrightarrow{\;j\;} \mathbb{C}$ 经由模不变量 $j(\tau)$ 参数化椭圆曲线同构类。当 $\tau \in \mathbb{H}$ 落在某个虚二次域 $\mathbb{Q}(\sqrt{D})$（判别式 $D \lt 0$）中时，对应椭圆曲线具有**复乘（CM）**，$j(\tau)$ 称为 **CM 点（奇异模，singular modulus）**。

**定理（André–Oort 猜想，$Y(1)^n$ 情形：Pila, *Annals of Math.* 2011；一般 Shimura 簇：Pila–Shankar–Tsimerman 2021–2023）**：设 $V \subseteq Y(1)^n \cong \mathbb{C}^n$ 是代数子簇。则 $V$ 中所有**特殊点**（各坐标皆为 CM 点的点 $(j(\tau_1), \dots, j(\tau_n))$）的 Zariski 闭包，是有限个**特殊子簇**的并（在 $Y(1)^n$ 中，特殊子簇恰由“把部分坐标固定为 CM 常数”与“对部分坐标对施加模多项式关系 $\Phi_N(x_a, x_b) = 0$”定义，其中 $\Phi_N$ 是 $N$-同源模多项式）。

*（特别地，对非水平、非竖直且不是任何模曲线 $Y_0(N)$ 的平面代数曲线 $C \subseteq \mathbb{C}^2$，$C$ 上只有**有限个** CM 点对 $(j(\tau_1), j(\tau_2))$——此前 André 1998 用迥异方法证出 $n=2$ 情形，而 Pila 2011 首次无条件攻克了任意维数 $Y(1)^n$！）*

请看 Pila–Zannier 四步曲在这里展现的极致精妙——**每一步都精准咬合本书前面各章的硬核定理！**

**1. 为什么 $j|_{\mathcal{F}}$ 是 $\mathbb{R}_{\mathrm{an},\exp}$-可定义的（而 $\mathbb{R}_{\mathrm{an}}$ 单独不够）？**

取标准基本域 $\mathcal{F} = \{\tau = x + iy \in \mathbb{H} : \lvert x\rvert \le 1/2,\; x^2 + y^2 \ge 1\}$（边界按常规取一半）。注意 $\mathcal{F}$ 在虚部 $y \to +\infty$ 方向是**无界的**（直通尖点 $i\infty$），因此 $\mathbb{R}_{\mathrm{an}}$ 的紧区域限制解析函数无法直接覆盖整条无穷高烟囱！

但放进 **$\mathbb{R}_{\mathrm{an},\exp}$** 后，魔术发生了：在 $\mathcal{F}$ 上，$x \in [-1/2, 1/2]$ 落在紧区间，故 $\cos(2\pi x)$ 与 $\sin(2\pi x)$ 是 **$\mathbb{R}_{\mathrm{an}}$-可定义**的；而 $y \ge \sqrt{3}/2$ 上 $e^{-2\pi y}$ 是 **$\mathbb{R}_{\exp}$-可定义**的！因此尖点坐标映射

$$\tau = x + iy \;\longmapsto\; q = e^{2\pi i \tau} = e^{-2\pi y}\bigl(\cos(2\pi x) + i\sin(2\pi x)\bigr)$$

是 **$\mathbb{R}_{\mathrm{an},\exp}$-可定义**的，且把整个无界基本域 $\mathcal{F}$ 压进了**紧闭圆盘** $\lvert q\rvert \le e^{-\pi\sqrt{3}} \lt 1$！而在此紧闭圆盘的开邻域（开单位圆盘 $\lvert q\rvert \lt 1$）上，

$$q \cdot j(\tau) = 1 + 744 q + 196884 q^2 + 21493760 q^3 + \cdots$$

是全纯（实解析）函数，因此在紧闭圆盘 $\lvert q\rvert \le e^{-\pi\sqrt{3}}$ 上是 **$\mathbb{R}_{\mathrm{an}}$-可定义**的！两步复合再除以非零的 $q$，瞬间证得：**$j|_{\mathcal{F}}$ 在 $\mathbb{R}_{\mathrm{an},\exp}$ 中可定义！**

**2. CM 点的高度估计**：若 $\tau \in \mathcal{F}$ 是判别式 $D \lt 0$ 的虚二次点，其本原整系数极小方程为 $a\tau^2 + b\tau + c = 0$（$a \gt 0,\; \gcd(a, b, c) = 1,\; b^2 - 4ac = D$）。因为 $\tau \in \mathcal{F}$ 满足 $\lvert\mathrm{Re}\,\tau\rvert = \frac{\lvert b\rvert}{2a} \le \frac{1}{2}$ 且 $\lvert\tau\rvert^2 = \frac{c}{a} \ge 1$，立得 $\lvert b\rvert \le a \le c$，从而

$$3ac \le 4ac - a^2 \le 4ac - b^2 = \lvert D\rvert \implies c \le \frac{\lvert D\rvert}{3a} \le \frac{\lvert D\rvert}{3}.$$

因为 $\lvert\tau\rvert = \lvert\bar\tau\rvert \ge 1$，其绝对乘法 Weil 高度精确等于

$$H(\tau) = \bigl(a \cdot \lvert\tau\rvert \cdot \lvert\bar\tau\rvert\bigr)^{1/2} = \left(a \cdot \frac{c}{a}\right)^{1/2} = \sqrt{c} \;\le\; \lvert D\rvert^{1/2}!$$

**3. Brauer–Siegel 伽罗瓦下界 vs Pila–Wilkie 上界**：由复乘理论与类域论（[第 18 章](./18-class-field-theory-chebotarev.md)及[代数几何第 2s 章](../../algebraic-geometry/docs/02s-cm-elliptic-curves-formal-groups.md)），奇异模 $j(\tau)$ 在 $\mathbb{Q}$ 上的次数恰好等于判别式为 $D$ 的虚二次序的类数 $h(D)$！而由[第 16 章](./16-siegel-zeros-brauer-siegel-linnik.md)的 **Brauer–Siegel 定理**（并推广至一般导体序），对任意 $\varepsilon \gt 0$ 存在非有效常数 $c_0(\varepsilon) \gt 0$ 使

$$[\mathbb{Q}(j(\tau)) : \mathbb{Q}] = h(D) \;\ge\; c_0(\varepsilon)\, \lvert D\rvert^{1/2 - \varepsilon}!$$

于是若 $V \subseteq Y(1)^n$ 上存在复杂度为 $D = \max_i \lvert D_i\rvert$ 的 CM 点，其伽罗瓦轨道在 $Z = (j|_{\mathcal{F}}^n)^{-1}(V)$ 中制造出 $\gg_\varepsilon D^{1/2 - \varepsilon}$ 个次数 $\le 2$、高度 $\le D^{1/2}$ 的代数点；而 Pila–Wilkie 定理（$k = 2$）把 $Z^{\mathrm{trans}}$ 中的此类点数死死按在 $O_\eta(D^{\eta/2})$ 以内！取 $\varepsilon = 1/8,\; \eta = 1/4$，$D^{3/8} \gg D^{1/8}$ 立刻迫使大判别式 CM 点落入 $Z^{\mathrm{alg}}$！（顺带一提：正因此处借用了非有效的 Brauer–Siegel 定理，Pila 的高维 André–Oort 证明也是**非有效**的——与[第 16 章](./16-siegel-zeros-brauer-siegel-linnik.md)的 Siegel 零点幽灵遥相呼应！）

**4. 双曲 Ax–Lindemann 定理与一般 Shimura 簇终局**：Pila（2011）同时证明了 $j$-函数的**双曲 Ax–Lindemann 定理**——任何包含在 $Z = (j|_{\mathcal{F}}^n)^{-1}(V)$ 中的正维实代数集，其在 $j^n$ 下的像的 Zariski 闭包必是 $V$ 内的特殊子簇（对应某些坐标固定或由 $\mathrm{GL}_2^+(\mathbb{Q})$ 作用即 Hecke 对应 $\Phi_N$ 锁死），从而完成 $Y(1)^n$ 的证明。此后经 Peterzil–Starchenko（一般周期映射的 $\mathbb{R}_{\mathrm{an},\exp}$-可定义性）、Klingler–Ullmo–Yafaev（一般双曲 Ax–Lindemann）、Tsimerman（2018，借平均 Colmez 猜想攻克 $\mathcal{A}_g$），最终由 **Pila–Shankar–Tsimerman（2021–2023，合作 Esnault–Groechenig 与 Binyamini–Schmidt–Yafaev）** 彻底证明了**所有 Shimura 簇上的 André–Oort 猜想**！

### 5.4 远景展望：Zilber–Pink 猜想与几何稳定性理论

**1. Zilber–Pink 猜想（非寻常交，Unlikely Intersections）**：Manin–Mumford 与 André–Oort 都是同一条宏大直觉的特例——在半阿贝尔簇或混合 Shimura 簇 $S$ 中，设 $V \subseteq S$ 是代数子簇。正常维数计算表明，$V$ 与余维数严格大于 $\dim V$ 的特殊子簇相交是“非寻常的”。**Zilber–Pink 猜想**断言：如果 $V$ 不包含于任何真特殊子簇，那么 $V$ 与所有余维数 $\gt \dim V$ 的特殊子簇之交的并集在 $V$ 中**不是 Zariski 稠密的**！它把 Manin–Mumford、Mordell–Lang 与 André–Oort 统合进同一框架，而 Pila–Zannier 策略（配合 **Ax–Schanuel 定理**——双曲与阿贝尔版的函数域 Schanuel 定理）正是当前推进 Zilber–Pink 的主力引擎。

**2. 几何稳定性理论与 Hrushovski 对函数域 Mordell–Lang 的证明**：与主攻实数序拓扑的 o-极小性并行，现代模型论还有另一条更加抽象的宏大主线——**几何稳定性理论**（源于 Saharon Shelah 的稳定性分类、Morley 秩与 Boris Zilber 的三分法猜想：任何强极小几何必在局部意义下归属于“平凡 / 局部模（阿贝尔群型） / 代数闭域”三类之一）。1996 年，**Ehud Hrushovski** 利用**微分闭域 $\mathrm{DCF}_0$**（以及正特征下的**可分闭域 $\mathrm{SCF}_p$**）的稳定模型论与 Zariski 几何，给出了**全特征函数域 Mordell–Lang 猜想**的划时代证明——特别是正特征情形当时用纯代数几何手段久攻不下，模型论凭空辟出一条通天大道！

---

## 6. 小结

从量词消去到 o-极小性再到 Pila–Wilkie，模型论为数论与几何画出了清晰的分水岭：

| 结构 | 典型语言 | 量词消去 / 模型完备 | 温顺类型 | 一阶理论可判定性 | 代表几何 / 数论应用 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $(\mathbb{Z}, +, \lt)$ | $\mathcal{L}_{\mathrm{Pres}} \cup \{D_m\}$ | **能行 QE** | 离散周期（Presburger） | **可判定** | 线性整数规划、$\mathbb{Q}_p$ 值群理论 |
| $(\mathbb{C}, +, \cdot)$ | $\mathcal{L}_{\mathrm{ring}}$ | **能行 QE**（Chevalley） | **强极小**（$\mathrm{ACF}_0$） | **可判定** | Lefschetz 原理、**Ax–Grothendieck 定理** |
| $(\mathbb{R}, +, \cdot, \lt)$ | $\mathcal{L}_{\mathrm{or}}$ | **能行 QE**（Tarski–Seidenberg） | **o-极小**（$\mathrm{RCF}$） | **可判定** | 半代数几何、CAD、欧氏几何可判定 |
| $(\mathbb{Q}_p, +, \cdot)$ | $\mathcal{L}_{\mathrm{Mac}} = \mathcal{L}_{\mathrm{ring}} \cup \{P_n\}$ | **能行 QE**（Macintyre） | **$p$-进极小** | **可判定** | **AKE 转移**、大 $p$ Artin 猜想、Igusa $\zeta$ |
| $\mathbb{R}_{\mathrm{an}}$ | $\mathcal{L}_{\mathrm{or}} \cup \{\text{限制解析}\}$ | 添除法后 QE | **o-极小** | 依赖常数预言机 | **Pila–Zannier 证 Manin–Mumford** |
| $\mathbb{R}_{\exp}$ | $\mathcal{L}_{\mathrm{or}} \cup \{\exp\}$ | **模型完备**（Wilkie；无 QE） | **o-极小** | **Schanuel $\implies$ 可判定** | Khovanskii 少项式、Macintyre–Wilkie |
| $\mathbb{R}_{\mathrm{an},\exp}$ | $\mathcal{L}_{\mathrm{or}} \cup \{\text{限制解析}, \exp\}$ | 添 $\log$ 与限制除法后 QE | **o-极小** | 依赖常数预言机 | $j\rvert_{\mathcal{F}}$ 可定义、**André–Oort 猜想** |
| $(\mathbb{Z}, +, \cdot)$ | $\mathcal{L}_{\mathrm{ring}}$ | 无 QE（算术分层不坍塌） | **狂野（wild）** | **不可判定**（Gödel/MRDP） | 停机问题、$\mathrm{H10}(\mathbb{Z})$ 与 $\mathrm{H10}(\mathcal{O}_K)$ |
| $(\mathbb{R}, +, \cdot, \sin)$ | $\mathcal{L}_{\mathrm{or}} \cup \{\sin\}$ | 无 QE（可定义 $\mathbb{Z}$！） | **狂野（wild）** | **不可判定** | 跨过刀锋边界、内嵌整个算术分层 |

---

## 7. 自检问题

1. **在序环语言 $\mathcal{L}_{\mathrm{or}} = \{+, -, \cdot, 0, 1, \lt\}$ 中，对实数域 $\mathbb{R}$ 上的公式 $\varphi(a, b, c) \equiv \exists x\,(ax^2 + bx + c = 0 \land x \gt 0)$ 进行完整量词消去：推导出对全部 $(a, b, c) \in \mathbb{R}^3$ 都严格等价的无量词公式 $\psi(a, b, c)$（务必处理 $a \gt 0$、$a \lt 0$ 与 $a = 0$ 三类情形），并在 $(1, -3, 2)$、$(1, 3, 2)$、$(-1, -2, 3)$ 与 $(0, -2, 4)$ 四组参数上逐一检验。**

<details markdown="1"><summary>点击显示答案</summary>

按首项系数 $a$ 的符号分成三种互斥情形：

**情形 1：$a \gt 0$**。方程有实根当且仅当判别式 $\Delta := b^2 - 4ac \ge 0$。此时两实根 $x_1 \le x_2$ 满足韦达定理 $x_1 + x_2 = -b/a,\; x_1 x_2 = c/a$。极大根 $x_2 \gt 0$ 成立当且仅当以下两者之一成立：
- 两根异号：$x_1 x_2 \lt 0 \iff c \lt 0$（注意此时自动有 $-4ac \gt 0 \implies \Delta \gt 0$！）；
- 两根同非负且至少一根为正：$x_1 x_2 \ge 0 \land x_1 + x_2 \gt 0 \iff c \ge 0 \land b \lt 0$（此时须附加 $\Delta \ge 0$）。

合并两小分支：在 $a \gt 0 \land b^2 - 4ac \ge 0$ 前提下，$(c \lt 0) \lor (c \ge 0 \land b \lt 0) \iff (c \lt 0 \lor b \lt 0)$！故情形 1 化简为：

$$\psi_+(a, b, c) \;:\;\; a \gt 0 \land b^2 - 4ac \ge 0 \land (c \lt 0 \lor b \lt 0).$$

**情形 2：$a \lt 0$**。把方程两边同乘 $-1$，化为 $(-a)x^2 + (-b)x + (-c) = 0$，其中 $-a \gt 0$！直接把情形 1 中的 $(a, b, c)$ 换为 $(-a, -b, -c)$ 即得：

$$\psi_-(a, b, c) \;:\;\; a \lt 0 \land b^2 - 4ac \ge 0 \land (c \gt 0 \lor b \gt 0).$$

**情形 3：$a = 0$**。方程退化为 $bx + c = 0$：
- 若 $b \ne 0$，唯一根 $x = -c/b \gt 0 \iff bc \lt 0$（即 $(b \gt 0 \land c \lt 0) \lor (b \lt 0 \land c \gt 0)$）；
- 若 $b = 0$，方程为 $c = 0$：当 $c = 0$ 时任意 $x \gt 0$ 都是解，当 $c \ne 0$ 时无解。

故情形 3 化简为：

$$\psi_0(a, b, c) \;:\;\; a = 0 \land \bigl(bc \lt 0 \lor (b = 0 \land c = 0)\bigr).$$

**最终无量词等价公式**：

$$\psi(a, b, c) \;:\;\; \psi_+(a, b, c) \;\lor\; \psi_-(a, b, c) \;\lor\; \psi_0(a, b, c).$$

**四组参数逐一检验**：
- $(1, -3, 2)$：$a = 1 \gt 0$，$\Delta = 9 - 8 = 1 \ge 0$，$b = -3 \lt 0$ $\implies \psi_+$ 为真。验证：$x^2 - 3x + 2 = (x-1)(x-2) = 0$ 有正根 $1, 2$，一致！
- $(1, 3, 2)$：$a = 1 \gt 0$，$\Delta = 1 \ge 0$，但 $c = 2 \ge 0$ 且 $b = 3 \ge 0$ $\implies \psi$ 为假。验证：两根为 $-1, -2$，无正根，一致！
- $(-1, -2, 3)$：$a = -1 \lt 0$，$\Delta = 4 + 12 = 16 \ge 0$，$c = 3 \gt 0$ $\implies \psi_-$ 为真。验证：$-x^2 - 2x + 3 = -(x+3)(x-1) = 0$ 有正根 $x = 1$，一致！
- $(0, -2, 4)$：$a = 0$，$bc = -8 \lt 0$ $\implies \psi_0$ 为真。验证：$-2x + 4 = 0$ 有正根 $x = 2$，一致！$\square$

</details>

2. **完整推演并辨析 Ax–Grothendieck 定理：(a) 对固定维数 $n$ 与次数上界 $d$，显式写出命题“每个次数 $\le d$ 的单射多项式映射 $f\colon K^n \to K^n$ 都是满射”的一阶 $\mathcal{L}_{\mathrm{ring}}$-语句 $\Phi_{n,d}$；(b) 严格证明对一切素数 $p$ 均有 $\overline{\mathbb{F}}_p \models \Phi_{n,d}$；(c) 详细写出如何由紧致性定理与 $\mathrm{ACF}_0$ 的完备性推出 $\mathbb{C} \models \Phi_{n,d}$；(d) 举出一个有理数域 $\mathbb{Q}$ 上的反例说明 Ax–Grothendieck 在 $\mathbb{Q}$ 上不成立，并指出上述证明在何处失效。**

<details markdown="1"><summary>点击显示答案</summary>

**(a) 一阶语句编码**：设 $I_d := \{\alpha = (\alpha_1, \dots, \alpha_n) \in \mathbb{N}^n : \alpha_1 + \dots + \alpha_n \le d\}$ 为所有次数 $\le d$ 的多指标集合，记 $M = \#I_d = \binom{n+d}{d}$。映射 $f = (f_1, \dots, f_n)$ 由 $nM$ 个系数变量 $\vec{c} = (c_{i, \alpha})_{1 \le i \le n,\, \alpha \in I_d}$ 决定，其中每个分量项 $f_i(\vec{c}; \vec{x}) := \sum_{\alpha \in I_d} c_{i, \alpha} x_1^{\alpha_1}\cdots x_n^{\alpha_n}$ 都是合法的 $\mathcal{L}_{\mathrm{ring}}$-项。于是 $\Phi_{n, d}$ 为：

$$\forall \vec{c}\,\Biggl[\biggl(\forall \vec{x}\,\forall \vec{y}\,\Bigl(\bigwedge_{i=1}^n f_i(\vec{c}; \vec{x}) = f_i(\vec{c}; \vec{y}) \to \bigwedge_{j=1}^n x_j = y_j\Bigr)\biggr) \;\longrightarrow\; \biggl(\forall \vec{z}\,\exists \vec{x}\,\bigwedge_{i=1}^n f_i(\vec{c}; \vec{x}) = z_i\biggr)\Biggr].$$

（注意：必须先固定 $n$ 与 $d$，才能把变量与系数写成有限长度的一阶公式！）

**(b) 证明 $\overline{\mathbb{F}}_p \models \Phi_{n, d}$**：任取满足前提的系数 $\vec{c} \in \overline{\mathbb{F}}_p^{nM}$（即 $f_{\vec{c}}\colon \overline{\mathbb{F}}_p^n \to \overline{\mathbb{F}}_p^n$ 单射），并任取目标点 $\vec{z} \in \overline{\mathbb{F}}_p^n$。考虑由 $\vec{c}$ 与 $\vec{z}$ 的全部坐标生成的子域 $F := \mathbb{F}_p(\vec{c}, \vec{z}) \subseteq \overline{\mathbb{F}}_p$。由于生成元只有有限个，且每个生成元在 $\mathbb{F}_p$ 上都是代数的，故 $[F : \mathbb{F}_p] \lt \infty$，从而 **$F$ 是有限域**（设 $\#F = q = p^m$）。

因为 $f_{\vec{c}}$ 的系数全在 $F$ 中，对任意 $\vec{x} \in F^n$ 必有 $f_{\vec{c}}(\vec{x}) \in F^n$，故 $f_{\vec{c}}$ 限制为映射 $g\colon F^n \to F^n$。又因为 $f_{\vec{c}}$ 在整个 $\overline{\mathbb{F}}_p^n$ 上单射，其限制 $g$ 必为单射。由于 $F^n$ 是有限集（基数 $q^n \lt \infty$），由抽屉原理，$g$ 必是满射！而 $\vec{z} \in F^n$，故存在 $\vec{x} \in F^n \subseteq \overline{\mathbb{F}}_p^n$ 使 $f_{\vec{c}}(\vec{x}) = \vec{z}$。因此 $f_{\vec{c}}$ 满射，即 $\overline{\mathbb{F}}_p \models \Phi_{n, d}$。

**(c) 紧致性 + 完备性推出 $\mathbb{C} \models \Phi_{n, d}$**：反设 $\mathbb{C} \not\models \Phi_{n, d}$。因 $\mathbb{C} \models \mathrm{ACF}_0$ 且 $\mathrm{ACF}_0$ 完备，必有 $\mathrm{ACF}_0 \models \neg\Phi_{n, d}$，也就是说理论 $\mathrm{ACF}_0 \cup \{\Phi_{n, d}\}$ 不可满足。由一阶逻辑的**紧致性定理**，存在有限子集 $\Sigma_0 \subseteq \mathrm{ACF}_0$ 使得 $\Sigma_0 \cup \{\Phi_{n, d}\}$ 不可满足。

在 $\mathrm{ACF}_0$ 的公理中，涉及特征的只有形如 $k \cdot 1 \ne 0$（$k \ge 1$）的公理；有限集 $\Sigma_0$ 至多包含有限多条此类公理，设其中出现的最大整数为 $K$。任取一个大于 $K$ 的素数 $p$：则 $\overline{\mathbb{F}}_p$ 是代数闭域且对所有 $1 \le k \le K$ 均有 $k \cdot 1 \ne 0$，故 $\overline{\mathbb{F}}_p \models \Sigma_0$；同时由 (b) 知 $\overline{\mathbb{F}}_p \models \Phi_{n, d}$！于是 $\overline{\mathbb{F}}_p$ 是 $\Sigma_0 \cup \{\Phi_{n, d}\}$ 的模型，与不可满足性矛盾！故 $\mathbb{C} \models \Phi_{n, d}$。

**(d) $\mathbb{Q}$ 上的反例与失效点**：取 $n = 1,\; d = 3$，$f(x) = x^3$。在 $\mathbb{Q}$ 上，$x \mapsto x^3$ 是严格递增的，故为**单射**；但 $2 \in \mathbb{Q}$ 没有有理立方根（$\sqrt[3]{2} \notin \mathbb{Q}$），故它**不是满射**！上述证明失效在第三步：$\mathbb{Q}$ **不是代数闭域**（$\mathbb{Q} \not\models \mathrm{ACF}_0$），因此 $\operatorname{Th}(\mathbb{Q})$ 既不等价于 $\mathrm{ACF}_0$，也不能从全体 $\overline{\mathbb{F}}_p$（甚至全体有限域 $\mathbb{F}_p$，因为 $\mathbb{F}_p$ 上 $x^3$ 在 $p \equiv 1 \pmod 3$ 时甚至不是单射！）转移得到。$\square$

</details>

3. **检验 o-极小性的边界与 $\mathbb{R}_{\mathrm{an},\exp}$ 的必要性：(a) 证明无需任何外部参数，整数集 $\mathbb{Z}$ 在结构 $(\mathbb{R}, +, -, \cdot, 0, 1, \lt, \sin)$ 中是一阶可定义的，从而该结构不是 o-极小的；(b) 详细证明标准基本域 $\mathcal{F} = \{\tau = x + iy : \lvert x\rvert \le 1/2,\; x^2 + y^2 \ge 1\}$ 上的模函数 $j|_{\mathcal{F}}\colon \mathcal{F} \to \mathbb{C}$ 是 $\mathbb{R}_{\mathrm{an},\exp}$-可定义的，并说明为何仅靠 $\mathbb{R}_{\mathrm{an}}$ 无法定义 $j|_{\mathcal{F}}$。**

<details markdown="1"><summary>点击显示答案</summary>

**(a) 无参数定义 $\mathbb{Z}$**：首先在 $(\mathbb{R}, +, -, \cdot, 0, 1, \lt, \sin)$ 中无需参数定义出常数 $\pi$——它是 $\sin$ 的最小正零点！写出公式：

$$\psi_\pi(t) \;:\;\; t \gt 0 \land \sin(t) = 0 \land \forall s\,\bigl((0 \lt s \land s \lt t) \to \sin(s) \ne 0\bigr).$$

显然在 $\mathbb{R}$ 中满足 $\psi_\pi(t)$ 的唯一实数就是 $t = \pi$！随后，利用乘法与 $\sin(\pi x) = 0 \iff x \in \mathbb{Z}$，写出无参数公式

$$\varphi_{\mathbb{Z}}(x) \;:\;\; \exists t\,\bigl(\psi_\pi(t) \land \sin(t \cdot x) = 0\bigr).$$

该公式精确定义出整数集 $\mathbb{Z}$！因为 $\mathbb{Z}$ 包含无穷多个孤立点，绝不可能是有限个点与开区间的并，所以 $(\mathbb{R}, +, -, \cdot, 0, 1, \lt, \sin)$ **不是** o-极小的。

**(b) 证明 $j|_{\mathcal{F}}$ 是 $\mathbb{R}_{\mathrm{an},\exp}$-可定义的**：把复数等同于 $\mathbb{R}^2$。

**1.** 基本域 $\mathcal{F} = \{(x, y) \in \mathbb{R}^2 : -1/2 \le x \le 1/2,\; y \gt 0,\; x^2 + y^2 \ge 1\}$（边界按常规取半）本身就是**半代数集**，故显然可定义。

**2.** 考察尖点坐标映射 $q(x, y) = e^{2\pi i(x + iy)} = e^{-2\pi y}\cos(2\pi x) + i\, e^{-2\pi y}\sin(2\pi x)$：
- 在紧区间 $x \in [-1/2, 1/2]$ 上，函数 $\cos(2\pi x)$ 与 $\sin(2\pi x)$ 分别是在开邻域 $(-1, 1)$ 上实解析的函数之限制（经过线性平移缩放到 $[0, 1]$），故均在 $\mathbb{R}_{\mathrm{an}}$ 中可定义；
- 对所有 $y \in \mathbb{R}$，函数 $y \mapsto e^{-2\pi y} = \exp(-2\pi y)$ 在 $\mathbb{R}_{\exp}$ 中可定义（参数 $2\pi$ 允许使用）；
- 因此，映射 $(x, y) \mapsto (u, v) := \bigl(\mathrm{Re}\,q, \mathrm{Im}\,q\bigr)$ 在 $\mathcal{F}$ 上是 $\mathbb{R}_{\mathrm{an},\exp}$-可定义的！

**3.** 在 $\mathcal{F}$ 上，由于 $x^2 + y^2 \ge 1$ 且 $\lvert x\rvert \le 1/2$，必有 $y \ge \sqrt{1 - 1/4} = \sqrt{3}/2$，从而

$$0 \lt \lvert q\rvert = e^{-2\pi y} \le e^{-\pi\sqrt{3}} =: r_0 \lt 1.$$

记紧闭圆盘 $B(0, r_0) = \{(u, v) \in \mathbb{R}^2 : u^2 + v^2 \le r_0^2\}$。因为模函数 $j(\tau)$ 的 $q$-展开为 $j(q) = q^{-1} + 744 + 196884 q + \cdots$ 且在去心单位圆盘 $0 \lt \lvert q\rvert \lt 1$ 上全纯，函数 $F(q) := q\, j(q) = 1 + 744 q + 196884 q^2 + \cdots$ 在整个开单位圆盘 $\lvert q\rvert \lt 1$ 上全纯！由于 $r_0 \lt 1$，开单位圆盘是紧正方形 $[-r_0, r_0]^2$（含 $B(0, r_0)$）的开邻域，因此 $\mathrm{Re}\,F(u, v)$ 与 $\mathrm{Im}\,F(u, v)$ 限制在 $B(0, r_0)$ 上都是 **$\mathbb{R}_{\mathrm{an}}$-可定义**的！

**4.** 复合映射 $j(x + iy) = F\bigl(q(x, y)\bigr) / q(x, y)$（在 $\mathcal{F}$ 上 $q(x, y) \ne 0$，复除法是有理函数）由 $\mathbb{R}_{\mathrm{an},\exp}$-可定义函数复合与有理运算得到，因此 **$j|_{\mathcal{F}}$ 是 $\mathbb{R}_{\mathrm{an},\exp}$-可定义的**！

**为何 $\mathbb{R}_{\mathrm{an}}$ 单独不够**：在 $\mathbb{R}_{\mathrm{an}}$ 中，每个在无穷远处有定义的单变量函数（由 van den Dries–Miller 的渐近理论 / Puiseux 级数展开）当 $y \to +\infty$ 时的增长速度至多是**多项式级**的（准确说满足 $f(y) \sim c\, y^\alpha$ 对某个有理数 $\alpha \in \mathbb{Q}$）！但沿虚轴 $\tau = iy$（$y \to +\infty$），

$$j(iy) = e^{2\pi y} + 744 + O(e^{-2\pi y})$$

以**指数级** $e^{2\pi y}$ 爆炸，绝不可能被任何多项式 $y^N$ 控制！因此 $j|_{\mathcal{F}}$ 不可能在 $\mathbb{R}_{\mathrm{an}}$ 中可定义，必须引入全局指数函数升级到 $\mathbb{R}_{\mathrm{an},\exp}$！$\square$

</details>

4. **在 Bombieri–Pila 行列式法中，设 $C^D$ 曲线 $\Gamma = \{(x, f(x)) : x \in [0, 1]\}$ 满足 $\lvert f^{(s)}(x)\rvert \le 1$（$0 \le s \le D$），取次数 $d \ge 1$ 与单项式个数 $D = \binom{d+2}{2}$。已知小区间 $I$（长度 $\delta$）内任意 $D$ 个坐标高度 $\le H$ 的有理点对应的 $D \times D$ 插值行列式 $\Delta$ 满足：若 $\Delta \ne 0$ 则 $\lvert\Delta\rvert \ge H^{-2dD}$，且解析上界为 $\lvert\Delta\rvert \le C(d)\, \delta^{D(D-1)/2}$。(a) 推导迫使 $\Delta = 0$ 的临界区间长度 $\delta$ 关于 $H$ 的精确幂次，并求出覆盖 $[0, 1]$ 所需区间数的增长指数；(b) 若目标上界为 $O(H^\varepsilon)$ 且要求 $\varepsilon = 1/10$，求所需的最小次数 $d$ 与对应行列式维数 $D$；(c) 指出若把这套行列式论证直接照搬到抛物线 $y = x^2$ 上，哪一步会卡住从而无法导出 $O(H^\varepsilon)$？**

<details markdown="1"><summary>点击显示答案</summary>

**(a) 临界区间长度与覆盖指数**：为了迫使 $\Delta = 0$，需要解析上界严格小于非零算术下界：

$$C(d)\, \delta^{\frac{D(D-1)}{2}} \lt H^{-2dD}.$$

取 $\delta = \bigl(2 C(d)\bigr)^{-\frac{2}{D(D-1)}}\, H^{-\alpha}$，则指数 $\alpha$ 需满足

$$\alpha \cdot \frac{D(D-1)}{2} = 2dD \implies \alpha = \frac{4d}{D - 1}.$$

代入 $D = \frac{(d+1)(d+2)}{2}$，算出分母：

$$D - 1 = \frac{d^2 + 3d + 2}{2} - 1 = \frac{d(d + 3)}{2}.$$

于是临界幂次精确化简为

$$\alpha = \frac{4d}{d(d+3)/2} = \frac{8}{d + 3}!$$

覆盖单位区间 $[0, 1]$ 所需的长度为 $\delta \asymp_d H^{-\frac{8}{d+3}}$ 的小区间总数至多为

$$\left\lceil \frac{1}{\delta} \right\rceil \;\ll_d\; H^{\frac{8}{d+3}}.$$

**(b) $\varepsilon = 1/10$ 时的最小次数 $d$ 与维数 $D$**：要求覆盖指数严格小于 $1/10$（或 $\le 1/10$）：
- 严格小于 $\frac{1}{10}$：$\frac{8}{d + 3} \lt \frac{1}{10} \iff d + 3 \gt 80 \iff d \ge 78$（此时最小 $d = 78$，覆盖指数 $\frac{8}{81} \lt \frac{1}{10}$，对应矩阵维数 $D = \binom{80}{2} = \frac{80 \times 79}{2} = 3160$！）。
- 若允许等于 $\frac{1}{10}$：则 $d = 77$ 恰好使 $\frac{8}{77+3} = \frac{1}{10}$，此时 $D = \binom{79}{2} = 3081$。

*(这个具体数值也很直观地展示了 Bombieri–Pila 方法的特点：次数 $d$ 与常数 $C(d)$ 随 $1/\varepsilon$ 增长很快，因此 Pila–Wilkie 的常数 $c(X, \varepsilon)$ 往往极大！)*

**(c) 为何在 $y = x^2$ 上卡住**：前半段的行列式步骤对 $y = x^2$ 实际上**完全成立**（甚至不用切区间！只要 $d \ge 2$，多项式 $Q(x, y) = y - x^2$ 就在所有点上恒为零，因此 $\Delta \equiv 0$ 对任何 $D$ 个点都自动成立！）。真正卡住的是**最后一步——数交点数**：行列式法只保证小区间里的有理点全都落在某条次数 $\le d$ 的代数曲线 $\{Q(x, y) = 0\}$ 上；当 $\Gamma$ 是超越曲线时，$\Gamma \cap \{Q = 0\}$ 必是有限集（由 o-极小性一致有界）；而对 $\Gamma = \{y = x^2\}$，取 $Q(x, y) = y - x^2$ 时，$\Gamma \cap \{Q = 0\} = \Gamma$ 是**整条曲线**，包含**无穷多个**交点（高度 $\le H$ 的有理点有 $\asymp H$ 个），交点数根本不再被常数 $B(\Gamma, d)$ 封顶！这正是 Pila–Wilkie 定理必须剔除代数部分 $X^{\mathrm{alg}}$ 的根本原因。$\square$

</details>

5. **完整走通 $Y(1)^2$ 上 André–Oort 猜想的 Pila–Zannier 证明核心：设 $C \subseteq Y(1)^2 \cong \mathbb{C}^2$ 是定义在 $\mathbb{Q}$ 上的不可约代数曲线，它既不是水平/竖直线，也不是任何模曲线 $Y_0(N)$。假设双曲 Ax–Lindemann 定理已经保证拉回集 $Z := (j|_{\mathcal{F}} \times j|_{\mathcal{F}})^{-1}(C) \subseteq \mathcal{F}^2$ 的代数部分为空（$Z^{\mathrm{alg}} = \emptyset$）。设 $(j(\tau_1), j(\tau_2)) \in C$ 是 $C$ 上的一个 CM 点（$\tau_i \in \mathcal{F}$，对应虚二次判别式 $D_i \lt 0$），令 $D := \max(\lvert D_1\rvert, \lvert D_2\rvert)$。(a) 利用 $\tau_i \in \mathcal{F}$ 严格证明其本原极小方程 $a_i \tau_i^2 + b_i \tau_i + c_i = 0$（$a_i \gt 0$）满足 $c_i \le \lvert D_i\rvert / 3$，并据此推导出 Weil 高度界 $H(\tau_i) \le D^{1/2}$；(b) 联合 Brauer–Siegel 定理与 Pila–Wilkie 定理证明 $D$ 必有一致上界，从而 $C$ 上至多只有有限个 CM 点。**

<details markdown="1"><summary>点击显示答案</summary>

**(a) 基本域内的高度精确估计**：对 $i \in \{1, 2\}$，因 $\tau_i \in \mathcal{F}$ 是判别式 $D_i = b_i^2 - 4a_i c_i \lt 0$ 的虚二次点（$a_i \gt 0,\; \gcd(a_i, b_i, c_i) = 1$），解二次方程得

$$\tau_i = \frac{-b_i + \sqrt{D_i}}{2a_i}, \qquad \bar{\tau}_i = \frac{-b_i - \sqrt{D_i}}{2a_i}.$$

由基本域条件 $\tau_i \in \mathcal{F}$：
1. $\lvert\mathrm{Re}\,\tau_i\rvert = \frac{\lvert b_i\rvert}{2a_i} \le \frac{1}{2} \implies \lvert b_i\rvert \le a_i$；
2. $\lvert\tau_i\rvert^2 = \tau_i \bar{\tau}_i = \frac{c_i}{a_i} \ge 1 \implies a_i \le c_i$。

把 $\lvert b_i\rvert \le a_i \le c_i$ 代入判别式等式 $\lvert D_i\rvert = 4a_i c_i - b_i^2$：

$$\lvert D_i\rvert = 4a_i c_i - b_i^2 \ge 4a_i c_i - a_i^2 \ge 4a_i c_i - a_i c_i = 3a_i c_i.$$

由于 $a_i \ge 1$ 是正整数，立得

$$c_i \le \frac{\lvert D_i\rvert}{3a_i} \le \frac{\lvert D_i\rvert}{3}.$$

最后计算 $\tau_i$ 的绝对乘法 Weil 高度：由于 $\lvert\tau_i\rvert = \lvert\bar{\tau}_i\rvert \ge 1$，极小多项式 $P_i(T) = a_i(T - \tau_i)(T - \bar{\tau}_i)$ 的 Mahler 测度为 $a_i \cdot \lvert\tau_i\rvert \cdot \lvert\bar{\tau}_i\rvert = a_i \cdot \frac{c_i}{a_i} = c_i$，因此

$$H(\tau_i) = \left(a_i \max(1, \lvert\tau_i\rvert)\max(1, \lvert\bar{\tau}_i\rvert)\right)^{1/2} = \sqrt{c_i} \le \sqrt{\frac{\lvert D_i\rvert}{3}} \le \lvert D_i\rvert^{1/2} \le D^{1/2}.$$

**(b) 上下界对撞证明 $D$ 有界与 CM 点有限**：

不妨设 $D = \lvert D_1\rvert \ge \lvert D_2\rvert$。

**1. 伽罗瓦轨道下界（Brauer–Siegel）**：因曲线 $C$ 定义在 $\mathbb{Q}$ 上，对任意 $\sigma \in \operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q})$，共轭点 $\bigl(\sigma(j(\tau_1)), \sigma(j(\tau_2))\bigr)$ 依然落在 $C$ 上，且每个分量仍是同一判别式 $D_1, D_2$ 对应的 CM 点！特别地，该伽罗瓦轨道中互异点的个数至少等于第一坐标的共轭个数：

$$\#\Bigl(\operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q}) \cdot \bigl(j(\tau_1), j(\tau_2)\bigr)\Bigr) \;\ge\; [\mathbb{Q}(j(\tau_1)) : \mathbb{Q}] = h(D_1).$$

由[第 16 章](./16-siegel-zeros-brauer-siegel-linnik.md)的 **Brauer–Siegel 定理**（取 $\varepsilon = 1/8$），存在仅依赖该 $\varepsilon$ 的常数 $c_1 \gt 0$，使

$$h(D_1) \;\ge\; c_1\, \lvert D_1\rvert^{1/2 - 1/8} = c_1\, D^{3/8}.$$

把轨道里的这至少 $c_1 D^{3/8}$ 个互异 CM 点全部拉回到基本域乘积 $\mathcal{F}^2$ 中（注意 $j|_{\mathcal{F}}$ 在 $\mathcal{F}$ 上是单射！），它们都是 $Z \subseteq \mathcal{F}^2$ 中的互异点 $(\tau_1', \tau_2')$，每个坐标仍是判别式为 $D_1$ 或 $D_2$ 的二次代数数（即次数 $k = 2$），且由 (a) 均满足高度界 $H(\tau_i') \le D^{1/2}$！

**2. 温顺计数上界（Pila–Wilkie）**：因为 $j|_{\mathcal{F}}$ 在 o-极小结构 $\mathbb{R}_{\mathrm{an},\exp}$ 中可定义且 $C$ 是代数曲线，故 $Z = (j|_{\mathcal{F}}^2)^{-1}(C)$ 是 $\mathbb{R}_{\mathrm{an},\exp}$-可定义集。由题设 $Z^{\mathrm{alg}} = \emptyset$，即 $Z^{\mathrm{trans}} = Z$。对 $Z$ 应用次数 $k = 2$、指数 $\eta = 1/4$ 的 Pila–Wilkie 定理，存在仅依赖 $C$ 的常数 $c_2 \gt 0$，使得

$$N_2\bigl(Z,\, D^{1/2}\bigr) \;\le\; c_2\, \bigl(D^{1/2}\bigr)^{1/4} = c_2\, D^{1/8}.$$

**3. 强制 $D$ 有界**：综合上下两界，必有

$$c_1\, D^{3/8} \;\le\; N_2\bigl(Z,\, D^{1/2}\bigr) \;\le\; c_2\, D^{1/8} \implies D^{1/4} \;\le\; \frac{c_2}{c_1} \implies D \;\le\; \left(\frac{c_2}{c_1}\right)^4!$$

既然 $D = \max(\lvert D_1\rvert, \lvert D_2\rvert)$ 被一个仅依赖曲线 $C$ 的常数统一封顶，而每个负判别式 $D_i$ 对应的类数 $h(D_i)$ 有限（即每个判别式只贡献有限个 CM 值 $j(\tau_i)$），因此 $C$ 上总共至多只有**有限个** CM 点！$\square$

</details>

---

## 8. 参考

- D. Marker, *Model Theory: An Introduction*, Graduate Texts in Mathematics 217, Springer (2002)（$\mathrm{ACF}$、$\mathrm{RCF}$、Presburger、量词消去与稳定性理论的标准入门教材）.
- L. van den Dries, *Tame Topology and O-minimal Structures*, London Mathematical Society Lecture Note Series 248, Cambridge University Press (1998)（o-极小性、单调性定理、胞腔分解与温顺拓扑的奠基专著）.
- K. Tent & M. Ziegler, *A Course in Model Theory*, Lecture Notes in Logic 40, Cambridge University Press (2012)（结构清晰、紧致涵盖超积、AKE 与几何稳定性理论的现代教材）.
- J. Pila, *Point-Counting and the Zilber–Pink Conjecture*, Cambridge Tracts in Mathematics 228, Cambridge University Press (2022)（Pila–Wilkie 定理、重参数化与 André–Oort / Zilber–Pink 策略的权威专著）.
- U. Zannier, *Some Problems of Unlikely Intersections in Arithmetic and Geometry*, Annals of Mathematics Studies 181, Princeton University Press (2012)（包含 Pila–Zannier 证明 Manin–Mumford 与非寻常交专题的极佳讲义）.
- T. Scanlon, *A proof of the André–Oort conjecture via mathematical logic [after Pila, Wilkie and Zannier]*, Séminaire Bourbaki 1037, Astérisque 348 (2012), 299–315（高度凝练的 Bourbaki 综述）.
- A. J. Wilkie, *Model completeness results for expansions of the ordered field of real numbers by restricted Pfaffian functions and the exponential function*, Journal of the AMS 9 (1996), 1051–1094；A. Macintyre & A. J. Wilkie, *On the decidability of the real exponential field*, in *Kreiseliana* (1996), 441–467.
- J. Pila & A. J. Wilkie, *The rational points of a definable set*, Duke Mathematical Journal 133 (2006), 591–616；J. Pila, *O-minimality and the André–Oort conjecture for $\mathbb{C}^n$*, Annals of Mathematics 173 (2011), 1779–1840；J. Pila, A. N. Shankar & J. Tsimerman, *Canonical heights on Shimura varieties and the André–Oort conjecture*, arXiv:2109.08788 (2021–2023).
