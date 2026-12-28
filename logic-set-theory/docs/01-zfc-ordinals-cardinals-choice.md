# 公理集合论 ZFC、序数、基数与选择公理光谱

> **路线图位置**：数理逻辑与公理集合论 · 第一部分（公理集合论、内模型与力迫法）· 第 1 章
> **前置知识**：朴素集合与函数概念、基础点集拓扑（[拓扑学第 1 章](../../topology/docs/01-point-set-topology.md)）、Lebesgue 测度直觉（[分析与偏微分方程第 1 章](../../analysis-pde/docs/01-measure-lebesgue-lp.md)）、环与素理想基础（[抽象代数第 2 章](../../abstract-algebra/docs/02-rings-ideals-primes.md)）。
> **学习目标**：理解 Zermelo–Fraenkel 公理系统（ZF）如何用迭代累积层次 $V_\alpha$ 取代产生罗素悖论的朴素概括原理；掌握 von Neumann 序数、超限递归、Cantor–Bernstein 定理的纯 ZF 证明、基数共尾性（正则 vs 奇异基数）以及闭无界集（club）、平稳集与 **Fodor 压低引理**；厘清选择公理（AC）与弱选择公理光谱（$\mathrm{BPI}$、$\mathrm{DC}$、$\mathrm{AC}_\omega$）的精确关系（含 Baire 纲定理等价于 $\mathrm{DC}$ 的完整双向证明）以及 AC 造出的经典病态（Vitali 不可测集、Bernstein 集、Hamel 基）；最后看清连续统假设（CH）在失去 AC 后的三重分裂（$\mathrm{CH}_1 \implies \mathrm{CH}_2 \iff \mathrm{CH}_3$）。

---

## 1. 一句话总结

**ZFC 把全部数学对象统一编码进由空集逐层取幂集生长出来的累积宇宙 $V = \bigcup_{\alpha \in \mathrm{Ord}} V_\alpha$：序数是宇宙的骨架标尺，共尾性与平稳集刻画了不可数基数的内部刚性，而选择公理（AC）则是决定宇宙究竟“处处可良序但充满病态集合”还是“正则温顺却失去阿列夫标尺”的根本分水岭。**

---

## 2. 从朴素集合论到 ZF 公理与累积层次 $V_\alpha$

### 2.1 罗素悖论与朴素概括的崩塌

19 世纪末 Cantor 创立朴素集合论时，隐含着一条看似天经地义的**无限制概括原理（Unrestricted Comprehension）**：对任意性质 $\varphi(x)$，都存在一个集合 $S = \{x \colon \varphi(x)\}$ 收纳所有满足 $\varphi$ 的对象。

1901 年 Bertrand Russell 只用一行就击穿了它：取性质 $\varphi(x)$ 为 $x \notin x$，假设集合

$$R := \{x \colon x \notin x\}$$

存在。追问“$R \in R$ 吗？”立刻导出自相矛盾：

$$R \in R \iff R \notin R.$$

罗素悖论揭示的病根并非“无限太大”，而是**自指的“一步吞下整个宇宙”**。Zermelo（1908）与 Fraenkel（1922）的解决策略极为干脆：废除无限制概括，改用**分层迭代构造**——你只能从**已经存在的集合**里按性质筛出子集（分离公理），并用配对、并集、幂集、替换等可控操作一步步向上搭建集合。

### 2.2 ZF 公理系统的八条公理

公理集合论 $\mathrm{ZF}$ 是只含一个二元关系符号 $\in$（“属于”）的一阶逻辑理论，宇宙中的所有个体都是集合（不存在非集合的“原子”）。八条公理如下：

| 公理名称 | 直观含义与形式化核心 | 为什么不可或缺 |
| :---: | :---: | :---: |
| **外延公理**（Extensionality） | $\forall x\,\forall y\,(\forall z\,(z\in x \leftrightarrow z\in y) \to x=y)$ | 集合完全由其元素决定，确立“集合相等”的标准 |
| **配对公理**（Pairing） | $\forall a\,\forall b\,\exists p\,\forall z\,(z\in p \leftrightarrow z=a \lor z=b)$ | 构造 $\{a,b\}$ 进而用 Kuratowski 有序对 $(a,b)=\{\{a\},\{a,b\}\}$ 编码关系与函数 |
| **并集公理**（Union） | $\forall \mathcal{F}\,\exists u\,\forall z\,(z\in u \leftrightarrow \exists y\in \mathcal{F}\,(z\in y))$ | 合并一族集合得到 $\bigcup \mathcal{F}$，是极限步构造的核心 |
| **幂集公理**（Power Set） | $\forall x\,\exists p\,\forall z\,(z\in p \leftrightarrow z\subseteq x)$ | 构造 $\mathcal{P}(x)$，跨越不同大小无穷的唯一阶梯 |
| **分离公理模式**（Separation） | 对每条公式 $\varphi(z,\vec{w})$ 与集合 $x$，存在 $\{z\in x \colon \varphi(z,\vec{w})\}$ | 取代朴素概括：只能在已知集合 $x$ 内做筛选，彻底封死罗素悖论 |
| **替换公理模式**（Replacement） | 若公式 $\varphi(u,v,\vec{w})$ 在集合 $a$ 上定义了类函数 $F$，则像 $\{F(u)\colon u\in a\}$ 是集合 | 支撑一般超限递归，允许构造高阶累积层 $V_{\omega+\omega}$ 与 $\aleph_\omega$ |
| **无穷公理**（Infinity） | 存在归纳集 $I$：$\emptyset\in I$ 且 $\forall x\in I\,(x\cup\{x\}\in I)$ | 保证自然数集 $\omega$ 存在；否则有限集合全体 $V_\omega$ 满足其余全部公理 |
| **基础/正则公理**（Foundation） | 每个非空集合 $x$ 都含一个与 $x$ 不交的元素：$x\neq\emptyset \to \exists y\in x\,(y\cap x=\emptyset)$ | 禁止 $x\in x$ 及无穷递降链 $x_0\ni x_1\ni x_2\ni\cdots$，保证 $V=\bigcup_\alpha V_\alpha$ |

需要特别点出**替换公理**与**基础公理**这两条常被初学者低估的支柱：

**1. 没有替换公理会怎样？** 去掉替换公理后的理论称为 Zermelo 集合论 $\mathrm{Z}$。在 $\mathrm{Z}$ 中，累积层次的第 $\omega+\omega$ 层 $V_{\omega+\omega}$ 自身就是 $\mathrm{Z}$ 的一个模型！这意味着在 $\mathrm{Z}$ 里，你甚至无法证明序列 $\omega, \mathcal{P}(\omega), \mathcal{P}(\mathcal{P}(\omega)), \dots$ 的并集存在，也无法构造序数 $\omega + \omega$、无法证明一般超限递归定理，更无法搭出[第 2 章](./02-constructible-universe-l-and-hod.md)的可构造宇宙 $L$。替换公理的实质是：**一个集合绝不会因为把每个元素“替换”成别的集合而胀成真类**。

**2. 没有基础公理会怎样？** 基础公理直接排除自属于集合（若 $x\in x$，取 $\{x\}$，其唯一元素 $x$ 满足 $x\cap\{x\}=\{x\}\neq\emptyset$，矛盾）以及任何无穷递降 $\in$-链 $x_0 \ni x_1 \ni x_2 \ni \cdots$（对集合 $\{x_n \colon n\in\omega\}$ 应用基础公理即矛盾）。等价地，基础公理允许我们在整个集合宇宙上做 **$\in$-归纳法**，并确保每一个集合都能在某个序数阶段从空集出发经由迭代幂集生成。

（注：由无穷公理得存在某集合 $I$，再由分离公理 $\{z\in I \colon z\neq z\}$ 自动推出空集 $\emptyset$ 存在，故空集公理不必单列。）

### 2.3 传递集、累积层次 $V_\alpha$ 与真类

**定义（传递集与传递闭包）**：称集合 $T$ 是**传递集（transitive set）**，如果 $T$ 的元素的元素仍是 $T$ 的元素，即

$$\forall y\,\forall z\,(z\in y \land y\in T \implies z\in T),$$

等价地 $\forall y\in T\,(y\subseteq T)$，也等价地 $\bigcup T \subseteq T$。对任意集合 $x$，用自然数递归令 $x_0 = x$、$x_{n+1} = \bigcup x_n$，则

$$\operatorname{TC}(x) := \bigcup_{n\in\omega} x_n$$

是包含 $x$ 的最小传递集，称为 $x$ 的**传递闭包（transitive closure）**。（验证：$\operatorname{TC}(x)$ 的存在性正是替换公理与并集公理的典型配合！）

有了序数 $\mathrm{Ord}$（将在第 3 节严格定义）与超限递归，我们可以定义 **von Neumann 累积层次（cumulative hierarchy）**：

$$V_0 := \emptyset, \qquad V_{\alpha+1} := \mathcal{P}(V_\alpha), \qquad V_\lambda := \bigcup_{\beta\lt\lambda} V_\beta \quad (\lambda \text{ 为极限序数}).$$

用超限归纳法立刻可以验证以下基本几何图像：

**1.** 每个 $V_\alpha$ 都是传递集，且 $\alpha \le \beta \implies V_\alpha \subseteq V_\beta$。

**2.** 有限阶段生长极其迅猛：$\lvert V_0\rvert = 0$，$\lvert V_1\rvert = 1$，$\lvert V_2\rvert = 2$，$\lvert V_3\rvert = 4$，$\lvert V_4\rvert = 16$，$\lvert V_5\rvert = 65536$；$V_\omega$ 恰好是全部**遗传有限集**的集合。

**3.** **基础公理的等价刻画**：在 $\mathrm{ZF}^-$（去掉基础公理的 ZF）上，基础公理完全等价于

$$V = \bigcup_{\alpha \in \mathrm{Ord}} V_\alpha,$$

即每个集合 $x$ 都落在某个 $V_\alpha$ 中！证明只需反证：若存在 $x \notin \bigcup_{\alpha\in\mathrm{Ord}} V_\alpha$，考察 $S = \{y \in \operatorname{TC}(\{x\}) \colon y \notin \bigcup_\alpha V_\alpha\}$；由基础公理 $S$ 有 $\in$-极小元 $y_0$，于是 $y_0$ 的每个元素 $z\in y_0$ 都属于某个 $V_{\alpha_z}$；由替换公理令 $\beta = \sup_{z\in y_0}(\alpha_z + 1)$，则 $y_0 \subseteq V_\beta$，故 $y_0 \in \mathcal{P}(V_\beta) = V_{\beta+1}$，矛盾！

于是每个集合 $x$ 都有良定义的**秩（rank）**：

$$\operatorname{rank}(x) := \min\{\alpha \in \mathrm{Ord} \colon x \in V_{\alpha+1}\} = \sup\{\operatorname{rank}(y) + 1 \colon y \in x\}.$$

**集合 vs 真类（Proper Class）**：像全宇宙 $V = \{x \colon x = x\}$、全部序数的汇集 $\mathrm{Ord}$ 这样的对象太大了，不能成为集合（否则由分离公理 $\{x\in V\colon x\notin x\}$ 立刻复活罗素悖论）。在 ZF 的正式语言里，**类（class）**不是独立的实体，而是公式 $\{x \colon \varphi(x, \vec{p})\}$ 的记法缩写：若存在集合 $a$ 使 $\forall x\,(x\in a \leftrightarrow \varphi(x,\vec{p}))$，称该类是集合；否则称为**真类**。真类绝不能出现在 $\in$ 号左侧。

---

## 3. 序数、基数、共尾性与平稳集

### 3.1 von Neumann 序数与超限递归

自然数的朴素构造 $0 = \emptyset,\; 1 = \{0\},\; 2 = \{0,1\},\; 3 = \{0,1,2\},\;\dots$ 藏着一个完美规律：每个数恰好等于全体比它小的数构成的集合！von Neumann 把这条规律推广到一切超限良序：

**定义（序数）**：称集合 $\alpha$ 是一个**序数（ordinal）**，如果 $\alpha$ 是传递集，且关系 $\in$ 严格良序化 $\alpha$（即 $\in$ 在 $\alpha$ 上反自反、传递、满足三歧性，且每个非空子集有 $\in$-极小元）。在基础公理下，这等价于“$\alpha$ 是传递集，且 $\alpha$ 的每个元素也都是传递集”。

由此直接推出序数的刚性结构：

**1.** 序数的元素仍是序数；若 $\alpha, \beta \in \mathrm{Ord}$，则 $\alpha \in \beta \iff \alpha \subsetneq \beta$，且必有且仅有 $\alpha \in \beta$、$\alpha = \beta$、$\beta \in \alpha$ 之一成立（记 $\alpha \lt \beta$ 即 $\alpha \in \beta$）。

**2.** 任意非空序数类都有最小元；对任意序数集合 $A \subseteq \mathrm{Ord}$，$\sup A := \bigcup A$ 仍是序数，且是 $A$ 的最小上界。

**3.** **Burali–Forti 悖论**：全体序数 $\mathrm{Ord}$ 必为**真类**。若 $\mathrm{Ord}$ 是集合，则 $\mathrm{Ord}$ 自身满足序数定义，从而 $\mathrm{Ord} \in \mathrm{Ord}$，矛盾！

**4.** 序数分为三类：零元 $0 = \emptyset$；**后继序数（successor ordinal）** $\alpha + 1 := \alpha \cup \{\alpha\}$；以及非零且非后继的**极限序数（limit ordinal）** $\lambda$（满足 $\lambda = \bigcup_{\beta\lt\lambda} \beta$）。最小的极限序数就是自然数集 $\omega = \{0, 1, 2, \dots\}$。

**超限归纳与超限递归**：设 $\varphi(\alpha)$ 是关于序数的性质。若对所有 $\alpha\in\mathrm{Ord}$，只要 $\forall\beta\lt\alpha\,\varphi(\beta)$ 就推出 $\varphi(\alpha)$，则 $\forall\alpha\,\varphi(\alpha)$（否则取反例的最小元立刻矛盾）。更强地，借助替换公理我们有**超限递归定理**：对任意给定的类函数 $G$（规则），存在**唯一**定义在 $\mathrm{Ord}$ 上的类函数 $F$ 满足

$$F(\alpha) = G(F \restriction \alpha) \qquad (\forall \alpha \in \mathrm{Ord}).$$

（证明要点：把满足局部递归条件的“$\beta$-逼近函数”收集起来；用超限归纳证明对每个 $\alpha$ 存在唯一的定义域为 $\alpha$ 的逼近函数，其中极限步用替换公理合并前面所有逼近函数并取并集！）

利用超限递归可以定义序数加法、乘法与幂运算（如 $\alpha + (\beta + 1) = (\alpha + \beta) + 1$，极限步取上确界）。注意序数算术**不可交换**：$1 + \omega = \omega \neq \omega + 1$，$2 \cdot \omega = \omega \neq \omega \cdot 2$。

### 3.2 基数、Cantor–Bernstein 定理与 Cantor 定理

序数刻画“排列的次序”，基数则忘掉次序、只问“元素有多少”。记 $A \approx B$ 表示存在双射 $f\colon A \xrightarrow{\sim} B$（等势），$A \preceq B$ 表示存在单射 $f\colon A \hookrightarrow B$，$A \prec B$ 表示 $A \preceq B$ 且 $A \not\approx B$。

**定理（Cantor–Bernstein 定理，纯 ZF 证明）**：若存在单射 $f\colon A \hookrightarrow B$ 与单射 $g\colon B \hookrightarrow A$，则 $A \approx B$。

*证明（零选择公理！）*：记 $C_0 := A \setminus g(B)$，递归定义 $C_{n+1} := g(f(C_n))$（$n \in \omega$），并令

$$C := \bigcup_{n \in \omega} C_n \subseteq A.$$

定义映射 $h\colon A \to B$：

$$h(x) := \begin{cases} f(x), & x \in C, \\ g^{-1}(x), & x \in A \setminus C. \end{cases}$$

检验 $h$ 良定义且为双射：

**1. 良定义**：若 $x \in A \setminus C$，因 $C_0 = A \setminus g(B) \subseteq C$，故 $x \in g(B)$；又 $g$ 是单射，故 $g^{-1}(x) \in B$ 唯一存在。

**2. 单射性**：$f$ 与 $g^{-1}$ 各自在 $C$ 和 $A \setminus C$ 上单射。唯一需要检查交叉情形：若存在 $x \in C$ 与 $y \in A \setminus C$ 使 $f(x) = g^{-1}(y)$，则 $y = g(f(x))$；因 $x \in C_n$ 对某 $n$ 成立，立刻得 $y \in g(f(C_n)) = C_{n+1} \subseteq C$，矛盾！

**3. 满射性**：任取 $b \in B$。若 $g(b) \in A \setminus C$，则 $h(g(b)) = g^{-1}(g(b)) = b$。若 $g(b) \in C$，因 $g(b) \notin C_0 = A \setminus g(B)$，必有 $n \ge 0$ 使 $g(b) \in C_{n+1} = g(f(C_n))$；由 $g$ 单射知 $b = f(x) = h(x)$ 对某 $x \in C_n \subseteq C$ 成立！证毕。$\square$

**定理（Cantor 定理，纯 ZF）**：对任意集合 $X$，有 $X \prec \mathcal{P}(X)$。

*证明*：单射 $x \mapsto \{x\}$ 给出 $X \preceq \mathcal{P}(X)$。若存在满射 $f\colon X \to \mathcal{P}(X)$，取对角集 $D := \{x \in X \colon x \notin f(x)\} \in \mathcal{P}(X)$；必有 $d \in X$ 使 $f(d) = D$，于是 $d \in D \iff d \notin f(d) = D$，矛盾！$\square$

**基数与阿列夫序列**：称一个序数 $\kappa$ 是**基数（初始序数，cardinal / initial ordinal）**，如果对所有 $\alpha \lt \kappa$ 都有 $\alpha \not\approx \kappa$。例如所有有限序数 $0, 1, 2, \dots$ 以及 $\omega$ 都是基数，而 $\omega + 1 \approx \omega$ 不是基数。

在纯 ZF 下，对任意集合 $X$ 都可以构造 **Hartogs 数** $\aleph(X)$：收集 $X$ 的所有子集上的良序关系所能实现的全部序数（由幂集、分离与替换公理，这是一个序数的集合，其上确界加一就是不能单射进 $X$ 的最小序数 $\aleph(X)$）。特别地，对任意基数 $\kappa$，存在严格大于 $\kappa$ 的最小基数，称为**后继基数** $\kappa^+$。由此用超限递归定义**阿列夫序列（Alephs）**：

$$\aleph_0 := \omega, \qquad \aleph_{\alpha+1} := (\aleph_\alpha)^+, \qquad \aleph_\lambda := \sup_{\beta\lt\lambda} \aleph_\beta \quad (\lambda \text{ 为极限序数}).$$

（集合论中常把同一基数作为序数使用时写作 $\omega_\alpha$，强调其大小时写作 $\aleph_\alpha$，两者是同一个集合：$\omega_1 = \aleph_1$ 是最小的不可数序数。）

形如 $\lambda^+$ 的无限基数称为**后继基数**，其余无限基数（如 $\aleph_0, \aleph_\omega, \aleph_{\omega_1}$）称为**极限基数**。在 $\mathrm{ZFC}$ 下，由良序定理每个集合 $X$ 都与唯一一个基数 $\lvert X\rvert$ 等势；而在**没有 AC 的 ZF 中**，存在不能良序化的集合，它们根本不对应任何 $\aleph_\alpha$！第 5 节和[第 5 章](./05-infinite-games-determinacy-descriptive-set-theory.md)将看到实数集 $\mathbb{R}$ 在 $\mathrm{AD}$ 下正是如此。

### 3.3 共尾性、正则基数与奇异基数

无穷基数之间并非铁板一块：有些无穷可以“被更短的梯子攀到顶”，有些则绝不可能。精确刻画这一现象的工具就是**共尾性（cofinality）**。

**定义（共尾集与共尾性）**：设 $\alpha$ 为非零极限序数。称子集 $A \subseteq \alpha$ 在 $\alpha$ 中**无界（共尾，cofinal）**，如果 $\sup A = \alpha$（即对每个 $\beta \lt \alpha$ 存在 $\gamma \in A$ 使 $\gamma \ge \beta$）。定义 $\alpha$ 的**共尾性**为：

$$\operatorname{cf}(\alpha) := \min\bigl\{\operatorname{otp}(A) \;\bigm|\; A \subseteq \alpha \text{ 在 } \alpha \text{ 中共尾}\bigr\},$$

其中 $\operatorname{otp}(A)$ 是良序集 $(A, \in)$ 的序型。等价地，$\operatorname{cf}(\alpha)$ 是存在无界映射 $f\colon \gamma \to \alpha$ 的最小序数 $\gamma$。

直接从定义可得：

**1.** $\operatorname{cf}(\alpha) \le \alpha$，且 $\operatorname{cf}(\operatorname{cf}(\alpha)) = \operatorname{cf}(\alpha)$（若 $g\colon \delta \to \operatorname{cf}(\alpha)$ 共尾且 $f\colon \operatorname{cf}(\alpha) \to \alpha$ 严格递增共尾，则 $f \circ g\colon \delta \to \alpha$ 共尾，故 $\delta \ge \operatorname{cf}(\alpha)$）。特别地，$\operatorname{cf}(\alpha)$ 永远是一个基数！

**2.** 称无限基数 $\kappa$ 为**正则基数（regular cardinal）**，如果 $\operatorname{cf}(\kappa) = \kappa$；否则（$\operatorname{cf}(\kappa) \lt \kappa$）称为**奇异基数（singular cardinal）**。

来看最核心的几类例子：

- **$\omega = \aleph_0$ 是正则基数**（纯 ZF）：自然数的任意有限子集都有最大元，不可能共尾于 $\omega$。
- **$\aleph_\omega = \sup_{n\lt\omega} \aleph_n$ 是最小的奇异基数**（纯 ZF）：映射 $n \mapsto \aleph_n$ 把 $\omega$ 共尾地映进 $\aleph_\omega$，所以 $\operatorname{cf}(\aleph_\omega) = \omega \lt \aleph_\omega$！同理 $\operatorname{cf}(\aleph_{\omega_1}) = \omega_1 \lt \aleph_{\omega_1}$。
- **在 ZFC 下，每个后继基数 $\lambda^+$ 都是正则基数**！证明：假设存在 $\gamma \lt \lambda^+$ 与共尾映射 $f\colon \gamma \to \lambda^+$，则 $\lambda^+ = \bigcup_{\xi\lt\gamma} f(\xi)$。每个 $f(\xi)$ 是小于 $\lambda^+$ 的序数，故 $\lvert f(\xi)\rvert \le \lambda$。**利用 AC 为每个 $\xi \lt \gamma$ 同时选定一个满射 $g_\xi\colon \lambda \to f(\xi)$**，便可拼出满射 $\gamma \times \lambda \to \lambda^+$；由于 $\lvert\gamma\rvert \le \lambda$，得 $\lvert\lambda^+\rvert \le \lvert\lambda \times \lambda\rvert = \lambda$，矛盾！

**极其关键的警示（无 AC 时的异象）**：上面的证明离不开选择公理（哪怕对 $\omega_1 = \omega^+$，也需要可数选择公理 $\mathrm{AC}_\omega$ 来同时给可数多个可数序数选定枚举）。事实上，在无 AC 的 $\mathrm{ZF}$ 中，**$\omega_1$ 可以是奇异的**（Feferman–Lévy 模型中 $\mathbb{R}$ 是可数个可数集的并，且 $\operatorname{cf}(\omega_1) = \omega$！）。这一现象将在[第 5 章](./05-infinite-games-determinacy-descriptive-set-theory.md)决定性公理 $\mathrm{AD}$ 的讨论中再度现身。

顺便提一条经典的基数算术推论——**König 定理**（在 ZFC 下，若 $\kappa_i \lt \lambda_i$ 对所有 $i \in I$ 成立，则 $\sum_{i\in I} \kappa_i \lt \prod_{i\in I} \lambda_i$）。取 $I = \operatorname{cf}(\kappa)$ 与共尾序列 $\kappa_i \lt \kappa$ 立刻得到 $\kappa \lt \kappa^{\operatorname{cf}(\kappa)}$，从而对 $\kappa = 2^{\aleph_0}$ 有

$$\operatorname{cf}(2^{\aleph_0}) \gt \aleph_0.$$

这意味着连续统的基数 $2^{\aleph_0}$ **绝不可能是 $\aleph_\omega$**（也不可能是任何共尾性为 $\omega$ 的基数），这是 ZFC 单独对 $2^{\aleph_0}$ 施加的极少数硬约束之一！

### 3.4 闭无界集（Club）、平稳集与 Fodor 压低引理

固定一个**不可数正则基数 $\kappa$**（最典型的例子是 $\kappa = \omega_1$）。在 $\kappa$ 上有一套极其强大的“大集合”语言，它是[第 4 章](./04-ultrafilters-elementary-embeddings-large-cardinals.md)正规超滤与[第 6 章](./06-inner-model-program-stationary-tower-pmax-hod.md)平稳塔力迫的共同地基。

**定义（闭无界集 / Club 与平稳集）**：设 $\kappa$ 为不可数正则基数，$C, S \subseteq \kappa$。

**1.** 称 $C$ 是 $\kappa$ 中的**闭无界集（closed unbounded set，简称 club）**，如果：
- **无界（unbounded）**：对任意 $\alpha \lt \kappa$，存在 $\beta \in C$ 满足 $\beta \ge \alpha$；
- **闭（closed）**：对任意非零极限序数 $\delta \lt \kappa$，只要 $C \cap \delta$ 在 $\delta$ 中无界（即 $\sup(C \cap \delta) = \delta$），就有 $\delta \in C$。

（例如，$\kappa$ 中全体极限序数构成最简单的 club。）

**2.** 称 $S \subseteq \kappa$ 是 $\kappa$ 中的**平稳集（stationary set）**，如果 $S$ 与 $\kappa$ 中的**每一个** club 都相交：

$$\forall C \subseteq \kappa \text{ club},\qquad S \cap C \neq \emptyset.$$

（直觉上，club 类似测度论里的“满测集 / 几乎处处”，非平稳集类似“零测集”，平稳集类似“正外测集”——只是它不可再被 $\lt\kappa$ 个零测集覆盖！）

**定理（Club 滤子的 $\kappa$-完备性与对角交封闭性）**：设 $\kappa$ 为不可数正则基数。

**1.（$\lt\kappa$-交仍为 club）** 若 $\gamma \lt \kappa$ 且 $\{C_\xi\}_{\xi\lt\gamma}$ 是一族 club，则 $C := \bigcap_{\xi\lt\gamma} C_\xi$ 仍是 $\kappa$ 中的 club。

**2.（对角交仍为 club）** 若 $\{C_\xi\}_{\xi\lt\kappa}$ 是一族长度为 $\kappa$ 的 club，定义其**对角交（diagonal intersection）**为

$$\triangle_{\xi\lt\kappa} C_\xi := \bigl\{\alpha \lt \kappa \;\bigm|\; \forall \xi \lt \alpha\; (\alpha \in C_\xi)\bigr\},$$

则 $D := \triangle_{\xi\lt\kappa} C_\xi$ 仍是 $\kappa$ 中的 club！

*证明*：

先证 **1**。闭性平凡：若 $\delta \lt \kappa$ 为极限序数且 $C \cap \delta$ 在 $\delta$ 中无界，则对每个 $\xi\lt\gamma$，$C_\xi \cap \delta \supseteq C \cap \delta$ 在 $\delta$ 中无界，由 $C_\xi$ 闭得 $\delta \in C_\xi$，故 $\delta \in C$。

证无界性：任给 $\alpha_0 \lt \kappa$，构造严格递增序列 $\alpha_0 \lt \alpha_1 \lt \alpha_2 \lt \cdots$ 如下。已知 $\alpha_n \lt \kappa$，对每个 $\xi \lt \gamma$，因 $C_\xi$ 无界，取 $\beta_{n,\xi} := \min(C_\xi \setminus (\alpha_n + 1)) \lt \kappa$（注意取最小元不需要 AC！）。由于 $\gamma \lt \kappa$ 且 **$\kappa$ 正则**，上确界

$$\alpha_{n+1} := \sup_{\xi\lt\gamma} \beta_{n,\xi} \lt \kappa$$

严格小于 $\kappa$！再因为 $\kappa$ 是**不可数**正则基数（$\operatorname{cf}(\kappa) = \kappa \gt \omega$），极限

$$\alpha := \sup_{n\lt\omega} \alpha_n \lt \kappa$$

也严格小于 $\kappa$。对每个 $\xi \lt \gamma$，序列 $\{\beta_{n,\xi}\}_{n\lt\omega} \subseteq C_\xi$ 满足 $\alpha_n \lt \beta_{n,\xi} \le \alpha_{n+1} \lt \alpha$，因此 $\sup(C_\xi \cap \alpha) = \alpha$；由 $C_\xi$ 闭知 $\alpha \in C_\xi$！故 $\alpha \in C$ 且 $\alpha \gt \alpha_0$。

再证 **2**。设 $D = \triangle_{\xi\lt\kappa} C_\xi$。
- **闭性**：设极限序数 $\delta \lt \kappa$ 满足 $\sup(D \cap \delta) = \delta$。任取 $\xi \lt \delta$，对所有满足 $\xi \lt \alpha \lt \delta$ 的 $\alpha \in D$，按对角交定义必有 $\alpha \in C_\xi$；这类 $\alpha$ 在 $\delta$ 中无界，故 $\sup(C_\xi \cap \delta) = \delta$，由 $C_\xi$ 闭得 $\delta \in C_\xi$。因 $\xi \lt \delta$ 任意，故 $\delta \in D$。
- **无界性**：任给 $\alpha_0 \lt \kappa$。已知 $\alpha_n \lt \kappa$，由结论 **1** 知 $E_n := \bigcap_{\xi\lt\alpha_n} C_\xi$ 是 club，于是可取 $\alpha_{n+1} := \min(E_n \setminus (\alpha_n + 1)) \lt \kappa$。令 $\alpha := \sup_{n\lt\omega} \alpha_n \lt \kappa$（再次用到 $\kappa$ 不可数正则）。任取 $\xi \lt \alpha$，必存在 $N$ 使 $\xi \lt \alpha_N$；于是对一切 $n \ge N$，有 $\xi \lt \alpha_N \le \alpha_n$，从而 $\alpha_{n+1} \in E_n \subseteq C_\xi$！因 $\sup_{n\ge N} \alpha_{n+1} = \alpha$ 且 $C_\xi$ 闭，得 $\alpha \in C_\xi$。故 $\alpha \in D$ 且 $\alpha \gt \alpha_0$。$\square$

由此一步即可证明集合论中最常用的组合利器之一：

**定理（Fodor 压低引理 / Pressing Down Lemma）**：设 $\kappa$ 为不可数正则基数，$S \subseteq \kappa$ 是平稳集。若函数 $f\colon S \to \kappa$ 是**回归的（regressive）**——即对所有 $\alpha \in S \setminus \{0\}$ 满足 $f(\alpha) \lt \alpha$——则存在某个固定的 $\gamma \lt \kappa$，使得原像 $f^{-1}(\{\gamma\}) = \{\alpha \in S \colon f(\alpha) = \gamma\}$ 仍是 $\kappa$ 中的**平稳集**！

*证明（反证法）*：假设对每一个 $\gamma \lt \kappa$，$f^{-1}(\{\gamma\})$ 都**非平稳**。那么对每个 $\gamma \lt \kappa$，存在一个 club $C_\gamma \subseteq \kappa$ 与 $f^{-1}(\{\gamma\})$ 不相交，即

$$\forall \alpha \in S \cap C_\gamma,\qquad f(\alpha) \neq \gamma.$$

（这里在无 AC 时需要为每个 $\gamma \lt \kappa$ 选出一个 $C_\gamma$，用 AC 即可。）取对角交 $D := \triangle_{\gamma\lt\kappa} C_\gamma$，由上一定理知 $D$ 是 club；于是 $D' := D \setminus \{0\}$ 也是 club。因为 $S$ 是平稳集，必存在 $\alpha \in S \cap D'$。由于 $\alpha \gt 0$ 且 $f$ 回归，令 $\gamma_0 := f(\alpha) \lt \alpha$。但 $\alpha \in D = \triangle_{\gamma\lt\kappa} C_\gamma$ 且 $\gamma_0 \lt \alpha$，按对角交定义必有 $\alpha \in C_{\gamma_0}$！这就与“$\alpha \in S \cap C_{\gamma_0} \implies f(\alpha) \neq \gamma_0$”直接矛盾！$\square$

（直观理解：Fodor 引理是不可数版的“鸽笼原理”——在平稳集上把每个点往回压，至少有一个靶点会被平稳多次击中！）

---

## 4. 选择公理（AC）的光谱与经典病态构造

### 4.1 AC、良序定理与 Zorn 引理的三角等价

**选择公理（Axiom of Choice, AC）**陈述极为朴素：对任意由非空集合构成的族 $\mathcal{F}$，存在**选择函数** $f\colon \mathcal{F} \to \bigcup\mathcal{F}$ 使得对每个 $A \in \mathcal{F}$ 都有 $f(A) \in A$。

在 ZF 上，以下三条命题两两等价：

**1. 选择公理（AC）**：任意一族非空集合的笛卡尔积非空。

**2. Zorn 引理（Zorn's Lemma）**：若非空偏序集 $(P, \le)$ 中每条全序链都有上界，则 $P$ 存在极大元。

**3. 良序定理（Well-Ordering Theorem）**：任意集合 $X$ 上都存在一个良序关系。

**逻辑闭环证明梗概**：
- **$\mathrm{AC} \implies \text{Zorn}$**：假设 $(P, \le)$ 每条链有上界却无极大元。用 AC 为每个非空子集 $S \subseteq P$ 预先指定一个代表元 $c(S) \in S$。由超限递归构造严格递增的序数索引链 $(p_\alpha)$：取 $p_0 = c(P)$；后继步因无极大元，$U_\alpha := \{q \in P \colon q \gt p_\alpha\}$ 非空，取 $p_{\alpha+1} = c(U_\alpha)$；极限步因 $\{p_\beta \colon \beta \lt \lambda\}$ 是链，由假设其严格上界集（先取上界 $u$，再取严格大于 $u$ 的元素）非空，用 $c$ 选出 $p_\lambda$。这样得到从真类 $\mathrm{Ord}$ 到集合 $P$ 的单射，矛盾！
- **$\text{Zorn} \implies \text{良序定理}$**：令 $\mathcal{W}$ 为 $X$ 上所有“部分良序”$(A, \prec)$（$A \subseteq X$）构成的集合，定义偏序 $(A_1, \prec_1) \sqsubseteq (A_2, \prec_2)$ 当且仅当 $A_1$ 是 $(A_2, \prec_2)$ 的初始段且序关系一致。任意链的并仍是部分良序（上界），由 Zorn 引理得极大元 $(M, \prec)$。若 $M \neq X$，取 $x_0 \in X \setminus M$ 放进 $M$ 顶端即可严格扩张，矛盾，故 $M = X$！
- **$\text{良序定理} \implies \mathrm{AC}$**：给 $\bigcup\mathcal{F}$ 赋予良序 $\prec$，定义 $f(A) := \min_\prec(A)$ 即可！

### 4.2 弱选择公理光谱与 Baire 纲定理

很多日常分析与代数定理其实**不需要完整的 AC**。把选择公理拆解成一条“强弱光谱”，不仅能看清数学不同分支的逻辑成本，更是理解[第 5 章](./05-infinite-games-determinacy-descriptive-set-theory.md)无选择宇宙（如 $\mathrm{ZF}+\mathrm{DC}+\mathrm{AD}$）的关键：

| 选择原理 | 精确表述 | 等价/代表性数学定理 | 强度关系（ZF 上均严格） |
| :---: | :---: | :---: | :---: |
| **$\mathrm{AC}$** | 任意非空集族有选择函数 | 良序定理、Zorn 引理、任意向量空间有基（Blass 1984）、一般 Tychonoff 定理 | 最强；推出以下全部 |
| **$\mathrm{BPI}$**（布尔素理想定理） | 每个非平凡布尔代数有素理想 | 超滤引理（[第 4 章](./04-ultrafilters-elementary-embeddings-large-cardinals.md)）、紧 Hausdorff 空间 Tychonoff 定理（[拓扑第 1 章](../../topology/docs/01-point-set-topology.md)）、一阶逻辑紧致性定理、Hahn–Banach（更弱） | 严格弱于 $\mathrm{AC}$；与 $\mathrm{DC}$ **不可比较**！ |
| **$\mathrm{DC}$**（依赖选择公理） | 若非空集 $X$ 上二元关系 $R$ 满足 $\forall x\exists y\,(xRy)$，则存在序列 $(x_n)_{n\lt\omega}$ 使 $x_n R x_{n+1}$ | **完备度量空间的 Baire 纲定理**（Blair 1977）、$\mathrm{ZF}+\mathrm{DC}$ 足以支撑绝大部分经典实分析与测度论 | 严格弱于 $\mathrm{AC}$；推出 $\mathrm{AC}_\omega$；与 $\mathrm{BPI}$ 不可比较 |
| **$\mathrm{AC}_\omega$**（可数选择公理） | 可数族非空集合有选择函数 | 可数个可数集的并仍可数、Lebesgue 测度可数可加性、$\omega_1$ 为正则基数、度量空间中连续 $\iff$ 序列连续 | 严格弱于 $\mathrm{DC}$；严格强于 $\mathrm{ZF}$ |
| **$\mathrm{ZF}$** | 无任何选择公理 | Cantor–Bernstein 定理、有限选择 | 底座理论 |

注意 $\mathrm{BPI}$ 与 $\mathrm{DC}$ 之间**没有任何单向蕴含关系**：在[第 5 章](./05-infinite-games-determinacy-descriptive-set-theory.md)将看到，Solovay 模型与 $\mathrm{ZF}+\mathrm{DC}+\mathrm{AD}$ 都满足 $\mathrm{DC}$，却**连 $\omega$ 上的非主超滤都不存在**（故 $\mathrm{BPI}$ 彻底失败）！

下面我们完整证明光谱中最漂亮的一条精确等价定理：

**定理（Blair 1977：Baire 纲定理 $\iff \mathrm{DC}$）**：在 $\mathrm{ZF}$ 上，依赖选择公理 $\mathrm{DC}$ 等价于“完备度量空间的 Baire 纲定理（每个非空完备度量空间中，可数个稠密开集的交仍稠密）”。

*证明*：

**（$\mathrm{DC} \implies \text{Baire 纲定理}$）**：设 $(X, d)$ 为非空完备度量空间，$(U_n)_{n\lt\omega}$ 为一列稠密开集，$V \subseteq X$ 为任意非空开集。欲证 $V \cap \bigcap_{n\lt\omega} U_n \neq \emptyset$。定义状态集 $S$ 为所有三元组 $(n, x, r) \in \omega \times X \times (0, +\infty)$，满足

$$r \lt 2^{-n} \qquad \text{且} \qquad \overline{B(x, r)} \subseteq V \cap \bigcap_{k \le n} U_k,$$

其中 $\overline{B(x, r)} = \{y \in X \colon d(x, y) \le r\}$。因 $U_0$ 稠密开，$V \cap U_0$ 是非空开集，故必存在 $x_0 \in V \cap U_0$ 与 $0 \lt r_0 \lt 1$ 使 $\overline{B(x_0, r_0)} \subseteq V \cap U_0$，于是 $S \neq \emptyset$。在 $S$ 上定义二元关系 $R$：$(n, x, r) R (m, y, s)$ 当且仅当 $m = n + 1$ 且 $\overline{B(y, s)} \subseteq B(x, r)$。对任意 $(n, x, r) \in S$，由于 $U_{n+1}$ 稠密开，开集 $B(x, r) \cap U_{n+1}$ 非空，故存在 $y \in B(x, r) \cap U_{n+1}$ 和 $0 \lt s \lt 2^{-(n+1)}$ 使 $\overline{B(y, s)} \subseteq B(x, r) \cap U_{n+1} \subseteq V \cap \bigcap_{k \le n+1} U_k$，从而 $(m, y, s) \in S$ 是它的 $R$-后继！

由 **$\mathrm{DC}$**，存在无穷序列 $\bigl((n_j, x_j, r_j)\bigr)_{j\lt\omega}$ 使每一步满足 $R$（可从 $n_0 = 0$ 出发，即 $n_j = j$）。对一切 $i \le j$，有 $x_j \in \overline{B(x_i, r_i)}$，故 $d(x_i, x_j) \le r_i \lt 2^{-i}$，因此 $(x_j)$ 是 Cauchy 序列。由完备性，存在极限 $x^* = \lim_{j\to\infty} x_j \in X$。对任意 $n \lt \omega$，由于 $x_j \in \overline{B(x_n, r_n)}$ 对所有 $j \ge n$ 成立且闭球是闭集，必有 $x^* \in \overline{B(x_n, r_n)} \subseteq V \cap U_n$。于是 $x^* \in V \cap \bigcap_{n\lt\omega} U_n$！

**（$\text{Baire 纲定理} \implies \mathrm{DC}$）**：设 $X \neq \emptyset$，$R \subseteq X \times X$ 满足 $\forall x\in X\,\exists y\in X\,(xRy)$。先用标准技巧消去环：令 $X' := X \times \omega$，定义 $(x, k) R' (y, m) \iff x R y \land m = k + 1$，则 $R'$ 仍无终点，且任何无穷 $R'$-链投影到第一分量即得无穷 $R$-链。

**反证**：假设不存在任何无穷 $R'$-链。考虑由所有**最终常值（eventually constant）**的“允许原地踏步的 $R'$-链”组成的空间：

$$M := \Bigl\{f\colon \omega \to X' \;\Bigm|\; \bigl(\exists N\,\forall i \ge N,\, f(i)=f(N)\bigr) \;\land\; \bigl(\forall i\in\omega,\, f(i+1)=f(i) \lor f(i) R' f(i+1)\bigr)\Bigr\}.$$

在 $M$ 上赋予 Baire 超度量：$d(f, f) = 0$，对 $f \neq g$ 令 $d(f, g) = 2^{-\min\{i \colon f(i)\neq g(i)\}}$。常值函数 $f \equiv (x_0, 0)$ 属于 $M$，故 $M \neq \emptyset$。

**1. 证明 $(M, d)$ 完备**：设 $(f_m)_{m\lt\omega}$ 是 $(M, d)$ 中的 Cauchy 序列。它必逐坐标稳定，从而逐点收敛到某个函数 $f\colon \omega \to X'$。对每个 $i$，取足够大的 $m$ 使 $f_m(i)=f(i)$ 且 $f_m(i+1)=f(i+1)$，便知 $f(i+1)=f(i)$ 或 $f(i) R' f(i+1)$。若 $f$ 不最终常值，则 $f$ 会跳变无穷多次，抽出跳变时刻便得一条无穷 $R'$-链，与反证假设矛盾！因此 $f$ 必最终常值，即 $f \in M$ 且 $d(f_m, f) \to 0$。故 $(M, d)$ 是**完备度量空间**！

**2. 构造交集为空的可数个稠密开集**：对每个 $n \in \omega$，令

$$U_n := \bigl\{f \in M \;\bigm|\; \exists i\in\omega,\; \pi_2(f(i)) \ge n\bigr\},$$

其中 $\pi_2(x, k) = k$ 取第二坐标。$U_n$ 显然是开集（若 $\pi_2(f(i))\ge n$，则 $B(f, 2^{-i}) \subseteq U_n$）。$U_n$ 也是稠密的：任给 $f \in M$ 与 $\varepsilon \gt 0$，取足够大的 $N$ 使 $2^{-N} \lt \varepsilon$ 且 $f$ 在 $i \ge N$ 上恒等于 $(x, k)$；若 $k \lt n$，只需做**有限步**（$n - k$ 步，零选择公理！）从 $x$ 沿 $R$ 走 $n-k$ 步到 $y_1, \dots, y_{n-k}$，构造 $g\in M$ 在 $i \le N$ 上与 $f$ 一致、在 $N+1 \le i \le N+n-k$ 依次取 $(y_j, k+j)$、之后恒取 $(y_{n-k}, n)$，便有 $g \in U_n$ 且 $d(f, g) \le 2^{-(N+1)} \lt \varepsilon$！

然而，由于每个 $f \in M$ 都最终常值，其第二坐标必有上界，故 $\bigcap_{n\lt\omega} U_n = \emptyset$，与 Baire 纲定理矛盾！因此必存在无穷 $R'$-链，证毕。$\square$

### 4.3 AC 造出的四大经典病态与代数等价

完整的选择公理允许我们对不可数个集合（甚至没有自然规则可循的商集）同时挑选代表，由此造出大量彻底违背几何直觉的对象：

**1. Vitali 不可测集**：在区间 $[0, 1)$ 上定义等价关系 $x \sim y \iff x - y \in \mathbb{Q}$。用 AC 从每个等价类中恰好挑出一个代表，组成集合 $E \subseteq [0, 1)$。把 $\mathbb{Q} \cap [0, 1)$ 枚举为 $\{q_n\}_{n\lt\omega}$，记模 $1$ 平移 $E_n := (E + q_n) \bmod 1$。容易验证 $\{E_n\}_{n\lt\omega}$ **两两不相交**且 $\bigcup_{n\lt\omega} E_n = [0, 1)$。若 $E$ 是 Lebesgue 可测集（见[分析与偏微分方程第 1 章](../../analysis-pde/docs/01-measure-lebesgue-lp.md)），由平移不变性与可数可加性得

$$1 = m([0, 1)) = \sum_{n=0}^\infty m(E_n) = \sum_{n=0}^\infty m(E).$$

若 $m(E) = 0$ 则右端为 $0$，若 $m(E) \gt 0$ 则右端为 $+\infty$，无论如何都不可能等于 $1$！因此 $E$ **不可能是 Lebesgue 可测集**。

**2. Bernstein 集（无完美子集的不可数集）**：回忆 $\mathbb{R}$ 的非空子集 $P$ 称为**完美集（perfect set）**，如果 $P$ 是闭集且不含孤立点（如闭区间 $[a, b]$ 与康托三分集）。任意非空完美集都包含一个康托树（反复找两个不交闭球继续分裂），故基数必为连续统 $\mathfrak{c} := 2^{\aleph_0}$；另一方面，每个闭集是可数个有理端点开区间之并的补集，故 $\mathbb{R}$ 中全体非空完美集的集合族 $\mathcal{P}_{\mathrm{perf}}$ 恰好有基数 $\mathfrak{c}$。

用 **AC（良序定理）**把所有非空完美集排成长度为 $\mathfrak{c}$ 的超限序列 $\{P_\alpha\}_{\alpha \lt \mathfrak{c}}$。做超限递归：在第 $\alpha \lt \mathfrak{c}$ 步，先前已经挑出的点集

$$S_\alpha := \{b_\beta \colon \beta \lt \alpha\} \cup \{c_\beta \colon \beta \lt \alpha\}$$

的基数至多为 $\lvert 2 \cdot \alpha \rvert \lt \mathfrak{c} = \lvert P_\alpha \rvert$，因此 $P_\alpha \setminus S_\alpha$ 至少有两个不同点，挑选其中两个记作 $b_\alpha \neq c_\alpha$。令

$$B := \{b_\alpha \colon \alpha \lt \mathfrak{c}\}.$$

对每一个非空完美集 $P_\alpha$，都有 $b_\alpha \in B \cap P_\alpha$ 且 $c_\alpha \in (\mathbb{R}\setminus B) \cap P_\alpha$！因此 **$B$ 与 $\mathbb{R}\setminus B$ 都既不含有任何非空完美子集，又都不可数**。这类集合称为 **Bernstein 集**。更惊人的是，Bernstein 集既**不可测**（任何正测度集都含正测度紧子集，而后者由 Cantor–Bendixson 定理含非空完美集），也**不具 Baire 性质**！在[第 5 章](./05-infinite-games-determinacy-descriptive-set-theory.md)中我们会看到，决定性公理 $\mathrm{AD}$ 保证所有实数集都满足“完美集性质”，从而彻底消灭 Bernstein 集！

**3. $\mathbb{R}$ 在 $\mathbb{Q}$ 上的 Hamel 基与处处不连续的 Cauchy 函数**：把 $\mathbb{R}$ 视作 $\mathbb{Q}$ 上的向量空间。全体 $\mathbb{Q}$-线性无关子集按包含关系构成偏序集，任意链之并仍线性无关；由 **Zorn 引理**存在极大线性无关集 $H$，即 **Hamel 基**（可预先把 $\{1, \sqrt{2}\}$ 放进基底，故 $1, \sqrt{2} \in H$）。定义映射 $f\colon H \to \mathbb{R}$：令 $f(1) = 1$，$f(\sqrt{2}) = 0$，对其余所有 $h \in H$ 令 $f(h) = 0$，并唯一 $\mathbb{Q}$-线性扩张为 $f\colon \mathbb{R} \to \mathbb{R}$。显然 $f$ 满足 **Cauchy 函数方程**

$$f(x + y) = f(x) + f(y) \qquad (\forall x, y \in \mathbb{R}).$$

然而 $f$ 在**每一点都不连续**！因为任何在哪怕一点连续的加性函数都必然是线性函数 $f(x) = c x$（先推到 $\mathbb{Q}$ 上 $f(q) = q f(1)$，再由稠密性与连续性推到 $\mathbb{R}$），那将要求 $f(\sqrt{2}) = \sqrt{2} f(1) = \sqrt{2}$，与 $f(\sqrt{2}) = 0$ 矛盾！反过来，在[第 5 章](./05-infinite-games-determinacy-descriptive-set-theory.md)的 $\mathrm{AD}$ 宇宙中，所有实数集自动可测，由 Steinhaus 定理立刻推出**任何满足 $f(x+y)=f(x)+f(y)$ 的函数自动连续**（从而 $\mathbb{R}$ 根本没有 Hamel 基！）。

**4. “每个向量空间都有基”等价于完整的 AC**：上面我们用 Zorn 引理（即 AC）造出了 Hamel 基；反过来，Andreas Blass（1984）证明了在 ZF 上，“任意域上的任意向量空间都有基底”这一看似纯粹的线性代数命题，反过来**严格等价于完整的选择公理 AC**（远比依赖 $\mathrm{BPI}$ 的紧致性定理更强）！

---

## 5. 连续统假设（CH）在 ZF 下的三重分裂

在 ZFC 教材里，人们把**连续统假设（Continuum Hypothesis, CH）**等价地写成三种形式：

- **$\mathrm{CH}_1$（阿列夫定位版）**：$\lvert\mathbb{R}\rvert = \aleph_1$，即存在双射 $\mathbb{R} \approx \omega_1$；
- **$\mathrm{CH}_2$（无中间基数版）**：不存在集合 $A$ 严格夹在 $\omega$ 与 $\mathbb{R}$ 之间，即不存在 $A$ 使 $\omega \prec A \prec \mathbb{R}$；
- **$\mathrm{CH}_3$（不可数子集版）**：$\mathbb{R}$ 的每一个不可数子集 $A$（即 $A \not\preceq \omega$）都与 $\mathbb{R}$ 等势（$A \approx \mathbb{R}$）。

在 ZFC 下，实数集 $\mathbb{R}$ 可良序化，故 $\lvert\mathbb{R}\rvert = \aleph_\alpha$ 对某 $\alpha \ge 1$ 成立，上述三条显然完全等价。**但是一旦撤掉选择公理 AC，回到纯 ZF，这三条立刻发生微妙而深刻的分裂！**

**定理（纯 ZF 中 CH 的逻辑关系）**：在纯 $\mathrm{ZF}$ 中，恒有

$$\mathrm{CH}_1 \implies \mathrm{CH}_2 \iff \mathrm{CH}_3,$$

而反向蕴含 $\mathrm{CH}_2 \implies \mathrm{CH}_1$ 在 ZF 中**不成立**！

在给出纯 ZF 证明之前，我们先注意一个极容易踩坑的陷阱：在没有 $\mathrm{AC}_\omega$ 的纯 ZF 里，一个不可数集合 $A \subseteq \mathbb{R}$ **未必包含可数无穷子集**（即未必满足 $\omega \preceq A$，这就是所谓“无限但 Dedekind 有限”的病态）！因此从 $\mathrm{CH}_2$ 推导 $\mathrm{CH}_3$ 时，绝不能草率地写“因为 $A$ 不可数，所以 $\omega \prec A$”。必须绕开这个坑！

我们先证一条极干净的纯 ZF 预备引理（在 ZF 中，借助二进制展开与 Cantor–Bernstein 定理易证 $\mathbb{R} \approx 2^\omega$，下面直接在康托空间 $2^\omega = \{x \colon \omega \to \{0, 1\}\}$ 中操作）：

**引理（纯 ZF 抠除可数集保势）**：若 $C \subseteq 2^\omega$ 至多可数（即 $C \preceq \omega$），则 $2^\omega \setminus C \approx 2^\omega$。

*证明（零选择公理！）*：若 $C = \emptyset$ 则平凡。若 $C \neq \emptyset$，由 $C \preceq \omega$ 存在满射 $n \mapsto c_n$（$\omega \to C$）：具体地，取单射 $e\colon C \hookrightarrow \omega$ 与某固定元素 $c^* \in C$，令 $c_n = e^{-1}(n)$（若 $n \in \operatorname{ran}(e)$）否则 $c_n = c^*$。现在构造显式映射 $\Phi\colon 2^\omega \to 2^\omega$：对每个 $x \in 2^\omega$ 与每个 $n \in \omega$，定义

$$\Phi(x)(2n) := 1 - c_n(2n), \qquad \Phi(x)(2n + 1) := x(n).$$

校验两条性质：
**1.** 对任意 $x \in 2^\omega$ 与任意 $n \in \omega$，$\Phi(x)$ 与 $c_n$ 在偶数位 $2n$ 上取值相反，故 $\Phi(x) \neq c_n$！因此 $\Phi$ 的像完全落在 $2^\omega \setminus C$ 内。
**2.** 若 $\Phi(x) = \Phi(y)$，比较奇数位 $2n+1$ 立刻得 $x(n) = y(n)$ 对一切 $n$ 成立，故 $\Phi$ 是单射！

因此 $2^\omega \preceq 2^\omega \setminus C \preceq 2^\omega$，由已证的纯 ZF 版 Cantor–Bernstein 定理立刻得 $2^\omega \setminus C \approx 2^\omega$！$\square$

现在完成主定理的**纯 ZF 证明**：

**（$\mathrm{CH}_1 \implies \mathrm{CH}_3$）**：假设存在双射 $g\colon \mathbb{R} \xrightarrow{\sim} \omega_1$。对任意不可数子集 $A \subseteq \mathbb{R}$，$g(A)$ 是良序集 $\omega_1$ 的子集，因此 $g(A)$ 自身良序且序型 $\alpha \le \omega_1$。若 $\alpha \lt \omega_1$，则 $g(A) \approx \alpha \preceq \omega$，与 $A$ 不可数矛盾；故 $\alpha = \omega_1$，即 $A \approx g(A) \approx \omega_1 \approx \mathbb{R}$！

**（$\mathrm{CH}_3 \implies \mathrm{CH}_2$）**：反证。若存在集合 $A$ 满足 $\omega \prec A \prec \mathbb{R}$，由 $A \preceq \mathbb{R}$ 可把 $A$ 视作 $\mathbb{R}$ 的子集；由 $\omega \prec A$ 知 $A \not\preceq \omega$（$A$ 不可数）；于是按 $\mathrm{CH}_3$ 必有 $A \approx \mathbb{R}$，与 $A \prec \mathbb{R}$ 矛盾！

**（$\mathrm{CH}_2 \implies \mathrm{CH}_3$，巧妙绕开 Dedekind 有限陷阱！）**：在 $2^\omega \approx \mathbb{R}$ 中取任一不可数子集 $A \subseteq 2^\omega$（即 $A \not\preceq \omega$）。另取一个**显式可数无穷子集** $Q \subseteq 2^\omega$（例如所有最终为 $0$ 的序列，它们无需任何选择即可显式枚举，相当于 $\mathbb{R}$ 中的 $\mathbb{Q}$），考虑并集

$$B := A \cup Q \subseteq 2^\omega.$$

检查 $B$ 的势：
**1.** 因为 $Q \subseteq B \subseteq 2^\omega$，立刻有 $\omega \approx Q \preceq B \preceq 2^\omega$（**$B$ 自动包含 $\omega$，绕开了 $A$ 可能不含 $\omega$ 的障碍！**）。
**2.** 不可能有 $B \approx \omega$，否则 $A \subseteq B \implies A \preceq \omega$，与 $A$ 不可数矛盾！因此 $\omega \prec B$。
**3.** 由 $\mathrm{CH}_2$，不存在严格介于 $\omega$ 与 $2^\omega$ 之间的势，故必有 $B \approx 2^\omega$！取双射 $f\colon B \xrightarrow{\sim} 2^\omega$。
**4.** 记 $C := f(Q \setminus A) \subseteq 2^\omega$。因 $Q \setminus A \subseteq Q \approx \omega$，故 $C \preceq \omega$ 至多可数。又 $A = B \setminus (Q \setminus A)$，因此 $f$ 限制在 $A$ 上给出双射 $A \approx 2^\omega \setminus C$。
**5.** 套用上面刚刚证好的纯 ZF 引理：$2^\omega \setminus C \approx 2^\omega$！从而 $A \approx 2^\omega \approx \mathbb{R}$！证毕。$\square$

**为什么 $\mathrm{CH}_2$ 推不出 $\mathrm{CH}_1$？** 答案将在[第 5 章](./05-infinite-games-determinacy-descriptive-set-theory.md)以最震撼的方式揭晓：在**决定性公理 $\mathrm{AD}$**（与 $\mathrm{ZF}+\mathrm{DC}$ 相容）下，实数集的每一个子集都具有**完美集性质**——要么至多可数，要么包含一个非空完美子集 $P \approx 2^\omega$！对任意不可数 $A \subseteq \mathbb{R}$，立刻有 $2^\omega \preceq A \preceq 2^\omega$，由 Cantor–Bernstein 得 $A \approx \mathbb{R}$，所以 **$\mathrm{CH}_3$ 与 $\mathrm{CH}_2$ 在 $\mathrm{AD}$ 下全部成立**！与此同时，$\mathrm{AD}$ 下实数集根本无法良序化（甚至连单射 $\omega_1 \hookrightarrow \mathbb{R}$ 都不存在），因此 **$\mathrm{CH}_1$ 彻底为假**！

---

## 6. 小结

- **ZF 与累积宇宙 $V_\alpha$**：分离公理挡住罗素悖论，替换公理支撑一般超限递归与高阶累积层，基础公理保证 $V = \bigcup_{\alpha\in\mathrm{Ord}} V_\alpha$ 与 $\in$-归纳；真类是公式缩写而非集合。
- **序数、基数与平稳集**：von Neumann 序数是良序的典范标尺；Cantor–Bernstein 定理与 Cantor 定理在纯 ZF 下成立；共尾性把基数划分为正则基数（如 $\omega$ 及 ZFC 下的后继基数 $\lambda^+$）与奇异基数（如 $\aleph_\omega$）；不可数正则基数上的 club 对 $\lt\kappa$-交与对角交封闭，直接导出 **Fodor 压低引理**。
- **选择公理光谱与病态**：$\mathrm{AC}$ 等价于良序定理、Zorn 引理及向量空间皆有基；其下方分化出互不可比的 $\mathrm{BPI}$ 与 $\mathrm{DC}$（精确等价于完备度量空间的 Baire 纲定理）以及更弱的 $\mathrm{AC}_\omega$。完整 AC 必然造出 Vitali 不可测集、Bernstein 集与不连续 Cauchy 加性函数。
- **CH 的三重分裂**：在纯 ZF 下 $\mathrm{CH}_1 \implies \mathrm{CH}_2 \iff \mathrm{CH}_3$（利用偶/奇位对角线抠除可数集保势与 $A \cup Q$ 技巧严格证明）；在无选择的 $\mathrm{AD}$ 宇宙中，$\mathrm{CH}_2, \mathrm{CH}_3$ 为真而 $\mathrm{CH}_1$ 为假。

下一章（[第 2 章 哥德尔可构造宇宙 $L$、$\mathrm{HOD}$ 与相对一致性](./02-constructible-universe-l-and-hod.md)）中，我们将把 $V_{\alpha+1} = \mathcal{P}(V_\alpha)$ 紧缩为可定义子集 $\operatorname{Def}(L_\alpha)$，构造哥德尔可构造宇宙 $L$ 与遗传序数可定义宇宙 $\mathrm{HOD}$，证明 $\mathrm{AC}$ 与 $\mathrm{GCH}$ 相对于 $\mathrm{ZF}$ 的一致性。

---

## 7. 自检问题

**1.** 证明 $\operatorname{cf}(\aleph_\omega) = \omega$；再证明在 $\mathrm{ZF} + \mathrm{AC}_\omega$ 下 $\omega_1$ 是正则基数，并精确指出证明中哪一步用到了 $\mathrm{AC}_\omega$。

<details markdown="1">
<summary>点击显示答案</summary>

**前半部分（$\operatorname{cf}(\aleph_\omega) = \omega$）**：
按定义 $\aleph_\omega = \sup_{n\lt\omega} \aleph_n$，映射 $f\colon \omega \to \aleph_\omega,\; f(n) = \aleph_n$ 的像在 $\aleph_\omega$ 中无界，故 $\operatorname{cf}(\aleph_\omega) \le \omega$。又因为 $\aleph_\omega$ 是非零极限序数，任何有限子集都有最大元（严格小于 $\aleph_\omega$），不可能共尾，故 $\operatorname{cf}(\aleph_\omega) \ge \omega$。因此 $\operatorname{cf}(\aleph_\omega) = \omega$。

**后半部分（$\mathrm{ZF} + \mathrm{AC}_\omega \vdash \omega_1$ 正则）**：
反证。假设 $\operatorname{cf}(\omega_1) \lt \omega_1$。由于 $\omega_1$ 是最小的不可数序数且为极限序数，其共尾性只能是 $\omega$。于是存在无界映射 $f\colon \omega \to \omega_1$，即

$$\omega_1 = \bigcup_{n\lt\omega} f(n).$$

对每个 $n \lt \omega$，$f(n)$ 是严格小于 $\omega_1$ 的序数，因此 $f(n)$ 至多可数，这意味着集合

$$E_n := \bigl\{g \colon \omega \to f(n) \;\bigm|\; g \text{ 为满射}\bigr\}$$

（若 $f(n) = 0$ 则略去该项，因 $f$ 无界可只保留 $f(n) \gt 0$）对每个 $n \lt \omega$ 都**非空**。

**用到 $\mathrm{AC}_\omega$ 的精确位置**：对这可数族非空集合 $\{E_n\}_{n\lt\omega}$ 应用 **$\mathrm{AC}_\omega$**，同时选出一列满射 $(g_n)_{n\lt\omega}$（$g_n\colon \omega \to f(n)$）。由此定义满射

$$G\colon \omega \times \omega \to \omega_1, \qquad G(n, m) := g_n(m).$$

因为 $\omega \times \omega \approx \omega$（例如配对函数 $(n, m) \mapsto 2^n(2m+1) - 1$，纯 ZF），我们得到从 $\omega$ 到 $\omega_1$ 的满射；进一步对每个 $\alpha \in \omega_1$ 取 $\min G^{-1}(\{\alpha\})$ 给出单射 $\omega_1 \hookrightarrow \omega$，与 $\omega_1$ 不可数矛盾！

（若没有 $\mathrm{AC}_\omega$，虽然每个 $E_n$ 都非空，但你无法从无穷多个 $E_n$ 中同时各挑一个 $g_n$ 拼成全局映射 $G$，此时 $\omega_1$ 在某些 ZF 模型中确实可以是可数个可数序数之并！）

</details>

**2.** 设 $\kappa$ 为不可数正则基数，$\{C_\xi\}_{\xi\lt\kappa}$ 为一族 club。试重新独立验证对角交 $D = \triangle_{\xi\lt\kappa} C_\xi$ 是 club，并用它完成 Fodor 压低引理的证明；若把“$\kappa$ 不可数”改为 $\kappa = \omega$，Fodor 引理还成立吗？

<details markdown="1">
<summary>点击显示答案</summary>

**对角交为 club 的验证**：
- 闭性：设 $\delta \lt \kappa$ 为极限序数且 $\sup(D\cap\delta) = \delta$。对任意 $\xi \lt \delta$，集合 $\{\alpha \in D \cap \delta \colon \alpha \gt \xi\}$ 仍在 $\delta$ 中无界，且其每个元素都落在 $C_\xi$ 中（由 $D$ 定义）。因 $C_\xi$ 闭，得 $\delta \in C_\xi$。由于 $\xi \lt \delta$ 任意，故 $\delta \in D$。
- 无界性：给定 $\alpha_0 \lt \kappa$，归纳构造 $\alpha_{n+1} := \min\bigl(\bigcap_{\xi\lt\alpha_n} C_\xi \setminus (\alpha_n + 1)\bigr)$。因为 $\alpha_n \lt \kappa$ 且 $\kappa$ 不可数正则，每次交 $\bigcap_{\xi\lt\alpha_n} C_\xi$ 都是 club，故 $\alpha_{n+1} \lt \kappa$ 良定义；最后取 $\alpha = \sup_{n\lt\omega} \alpha_n \lt \kappa$（用到 $\operatorname{cf}(\kappa) = \kappa \gt \omega$）。对任一 $\xi \lt \alpha$，存在 $N$ 使 $\xi \lt \alpha_N$，从而一切 $n \ge N$ 均有 $\alpha_{n+1} \in C_\xi$，由 $C_\xi$ 闭得 $\alpha \in C_\xi$，故 $\alpha \in D$ 且 $\alpha \gt \alpha_0$。

**Fodor 引理证明**：设 $S \subseteq \kappa$ 平稳，$f\colon S \to \kappa$ 回归（$\alpha \gt 0 \implies f(\alpha)\lt\alpha$）。反证：若对每个 $\gamma \lt \kappa$，$f^{-1}(\{\gamma\})$ 都非平稳，则存在 club $C_\gamma$ 满足 $f^{-1}(\{\gamma\}) \cap C_\gamma = \emptyset$。令 $D = \triangle_{\gamma\lt\kappa} C_\gamma$，则 $D \setminus \{0\}$ 是 club，故必有 $\alpha \in S \cap (D \setminus \{0\})$。记 $\gamma_0 = f(\alpha) \lt \alpha$；因 $\alpha \in D$ 且 $\gamma_0 \lt \alpha$，必有 $\alpha \in C_{\gamma_0}$，从而 $\alpha \in f^{-1}(\{\gamma_0\}) \cap C_{\gamma_0}$，矛盾！

**$\kappa = \omega$ 时的情形**：**不成立**！在 $\omega$ 中，任意非零极限序数小于 $\omega$ 的条件空真，因此“club”就是一切无限子集（任意两个无限子集交甚至可以为空，根本不构成滤子！）；即便只要求与所有余有限集相交（即 $S$ 无限），取 $S = \omega \setminus \{0\}$ 与回归函数 $f(n) = n - 1$，对每个靶点 $\gamma \in \omega$，原像 $f^{-1}(\{\gamma\}) = \{\gamma + 1\}$ 只是单点有限集，绝非无限！本质原因正是构造 $\alpha = \sup_{n\lt\omega}\alpha_n \lt \kappa$ 严格依赖 $\operatorname{cf}(\kappa) \gt \omega$。

</details>

**3.** 写出用 AC 构造 Bernstein 集 $B \subseteq \mathbb{R}$ 的关键步骤，并证明：(a) $B$ 和 $\mathbb{R}\setminus B$ 都不含任何非空完美子集；(b) $B$ 必不是 Lebesgue 可测集。

<details markdown="1">
<summary>点击显示答案</summary>

**构造步骤**：
1. 计数：$\mathbb{R}$ 中开集由可数拓扑基（有理端点开区间）生成，故闭集至多有 $2^{\aleph_0} = \mathfrak{c}$ 个；单闭区间 $[r, r+1]$ 给出至少 $\mathfrak{c}$ 个非空完美集，故非空完美集全体 $\mathcal{P}_{\mathrm{perf}}$ 基数为 $\mathfrak{c}$。又每个非空完美集不含孤立点且完备，可在其中递归构造 $2^{\lt\omega}$ 索引的不交闭球二叉树，推出每个 $P \in \mathcal{P}_{\mathrm{perf}}$ 都有 $\lvert P\rvert = \mathfrak{c}$。
2. 用 AC 将 $\mathcal{P}_{\mathrm{perf}}$ 良序为 $\{P_\alpha\}_{\alpha\lt\mathfrak{c}}$。
3. 超限递归：对 $\alpha \lt \mathfrak{c}$，前 $\alpha$ 步选出的点集 $S_\alpha = \{b_\beta, c_\beta \colon \beta \lt \alpha\}$ 满足 $\lvert S_\alpha\rvert \le \max(\aleph_0, \lvert\alpha\rvert) \lt \mathfrak{c} = \lvert P_\alpha\rvert$，故 $P_\alpha \setminus S_\alpha$ 至少有两个不同点，挑出 $b_\alpha \neq c_\alpha \in P_\alpha \setminus S_\alpha$。令 $B = \{b_\alpha \colon \alpha \lt \mathfrak{c}\}$。

**(a) 不含非空完美子集**：
若 $P \subseteq B$ 是非空完美集，则 $P = P_\alpha$ 对某 $\alpha \lt \mathfrak{c}$ 成立。按构造 $c_\alpha \in P_\alpha \subseteq B$；但对一切 $\beta \lt \mathfrak{c}$，构造保证了 $c_\alpha \neq b_\beta$（当 $\beta \le \alpha$ 时 $c_\alpha$ 避开了 $b_\beta$，当 $\beta \gt \alpha$ 时 $b_\beta$ 避开了 $c_\alpha$），故 $c_\alpha \notin B$，矛盾！对称地，$\mathbb{R}\setminus B$ 不含 $b_\alpha$，故也不含任何 $P_\alpha$。

**(b) $B$ 必非 Lebesgue 可测**：
回忆实分析基本事实：任意正 Lebesgue 测度的可测集 $E$ 都包含一个正测度紧子集 $K \subseteq E$（内正则性）；再由 Cantor–Bendixson 定理，$K = P \cup C$ 是完美集 $P$ 与至多可数集 $C$ 之并，因 $m(C) = 0$，必有 $m(P) = m(K) \gt 0$，故 $P$ 非空！

现假设 $B$ 是 Lebesgue 可测集。由 (a)，$B$ 不含任何非空完美集，故必有 $m(B) = 0$。但这样补集 $\mathbb{R} \setminus B$ 就也是可测集且满足 $m(\mathbb{R}\setminus B) = \infty \gt 0$，从而 $\mathbb{R}\setminus B$ 必包含一个非空完美集，再次与 (a) 矛盾！因此 $B$ 不可测。

</details>

**4.** 在**不借助任何选择公理（纯 ZF）**的前提下，证明：对任意至多可数子集 $C \subseteq 2^\omega$ 有 $2^\omega \setminus C \approx 2^\omega$，并完整补全 $\mathrm{CH}_2 \implies \mathrm{CH}_3$ 的论证。

<details markdown="1">
<summary>点击显示答案</summary>

**第一步：证明 $2^\omega \setminus C \approx 2^\omega$（纯 ZF）**。
若 $C = \emptyset$，取恒等映射即可。若 $C \neq \emptyset$，因为 $C$ 至多可数，存在单射 $e\colon C \hookrightarrow \omega$。任取一个元素 $c^* \in C$（单次实例化存在量词属于一阶逻辑，不需要选择公理），定义序列 $(c_n)_{n\lt\omega}$：

$$c_n := \begin{cases} e^{-1}(n), & n \in \operatorname{ran}(e), \\ c^*, & n \notin \operatorname{ran}(e). \end{cases}$$

则 $C = \{c_n \colon n \lt \omega\}$。定义映射 $\Phi\colon 2^\omega \to 2^\omega$：

$$\Phi(x)(2n) := 1 - c_n(2n), \qquad \Phi(x)(2n+1) := x(n) \qquad (\forall n\in\omega).$$

对任意 $x \in 2^\omega$ 与 $n \in \omega$，$\Phi(x)(2n) \neq c_n(2n)$，故 $\Phi(x) \notin C$，即 $\Phi\colon 2^\omega \to 2^\omega \setminus C$。又若 $\Phi(x) = \Phi(y)$，比较一切奇数坐标立即得 $x = y$，故 $\Phi$ 为单射。另一方面，包含映射 $\iota\colon 2^\omega \setminus C \hookrightarrow 2^\omega$ 是单射。应用纯 ZF 下成立的 Cantor–Bernstein 定理，即得 $2^\omega \setminus C \approx 2^\omega$。

**第二步：证明 $\mathrm{CH}_2 \implies \mathrm{CH}_3$（纯 ZF）**。
在纯 ZF 中，把实数编码进 $2^\omega$（利用二进制展开并由 Cantor–Bernstein 处理 dyadic 有理数的双重展开，得 $\mathbb{R} \approx 2^\omega$）。设 $A \subseteq 2^\omega$ 不可数，即 $A \not\preceq \omega$。定义显式可数无穷子集

$$Q := \bigl\{x \in 2^\omega \;\bigm|\; \exists N\,\forall n \ge N,\, x(n) = 0\bigr\} \approx \omega.$$

令 $B := A \cup Q$。于是：
1. $\omega \approx Q \preceq B \preceq 2^\omega$；
2. 若 $B \approx \omega$，则由 $A \subseteq B$ 得 $A \preceq \omega$，与 $A$ 不可数矛盾，因此 $\omega \prec B$；
3. 按 $\mathrm{CH}_2$（不存在严格介于 $\omega$ 与 $2^\omega$ 之间的势），必有 $B \approx 2^\omega$，记双射为 $f\colon B \xrightarrow{\sim} 2^\omega$；
4. 令 $C := f(Q \setminus A)$。因 $Q \setminus A \subseteq Q \approx \omega$，故 $C \subseteq 2^\omega$ 至多可数；同时 $f$ 把 $A = B \setminus (Q \setminus A)$ 双射到 $2^\omega \setminus C$；
5. 由第一步得 $A \approx 2^\omega \setminus C \approx 2^\omega \approx \mathbb{R}$。这就证明了 $\mathrm{CH}_3$！

</details>

**5.** 试由依赖选择公理 $\mathrm{DC}$ 完整推导完备度量空间的 Baire 纲定理，并简述为何把普通可数选择 $\mathrm{AC}_\omega$ 换成 $\mathrm{DC}$ 是关键所在（以及反向构造中“允许原地踏步的最终常值链空间 $M$”为何完备）。

<details markdown="1">
<summary>点击显示答案</summary>

**$\mathrm{DC} \implies \text{Baire 纲定理}$ 推导**：
设 $(X, d)$ 是非空完备度量空间，$(U_n)_{n\lt\omega}$ 是稠密开集列，$V \subseteq X$ 非空开。令状态集 $S$ 为所有满足 $r \lt 2^{-n}$ 且 $\overline{B(x, r)} \subseteq V \cap \bigcap_{k\le n} U_k$ 的三元组 $(n, x, r) \in \omega \times X \times (0, \infty)$。因 $U_0$ 稠密开，$V \cap U_0 \neq \emptyset$，存在 $(0, x_0, r_0) \in S$。定义 $S$ 上的关系 $R$：$(n, x, r) R (m, y, s) \iff m = n+1 \land \overline{B(y, s)} \subseteq B(x, r)$。对任意 $(n, x, r) \in S$，由 $U_{n+1}$ 稠密开，开集 $B(x, r) \cap U_{n+1}$ 非空，故必存在 $y \in B(x, r) \cap U_{n+1}$ 与 $0 \lt s \lt 2^{-(n+1)}$ 使 $\overline{B(y, s)} \subseteq B(x, r) \cap U_{n+1}$，从而 $(n+1, y, s) \in S$ 满足 $(n, x, r) R (n+1, y, s)$。

应用 $\mathrm{DC}$（从 $n=0$ 状态出发，或先用平移使起点为 $n=0$），得到无穷链 $\bigl((n, x_n, r_n)\bigr)_{n\lt\omega}$。于是嵌套闭球列 $\overline{B(x_0, r_0)} \supseteq \overline{B(x_1, r_1)} \supseteq \cdots$ 的半径 $r_n \lt 2^{-n} \to 0$，故 $(x_n)$ 为 Cauchy 序列。由完备性，存在极限 $x^* = \lim_{n\to\infty} x_n$；对每个 $n$，因闭球封闭且 $x_m \in \overline{B(x_n, r_n)}$（$m \ge n$），有 $x^* \in \overline{B(x_n, r_n)} \subseteq V \cap U_n$。因此 $x^* \in V \cap \bigcap_{n\lt\omega} U_n \neq \emptyset$。

**为何需要 $\mathrm{DC}$ 而非仅 $\mathrm{AC}_\omega$**：
在第 $n+1$ 步选球 $B(x_{n+1}, r_{n+1})$ 时，**可供选择的球集合取决于第 $n$ 步刚刚选出的球 $B(x_n, r_n)$**！这正是“依赖前一步结果做可数次选择”（$\mathrm{DC}$），而 $\mathrm{AC}_\omega$ 只能对**事先一次性固定好**的可数族集合各自独立挑选（在一般完备度量空间无自然良序时，无法预先把所有步的候选取样独立定死）。

**反向构造中 $M$ 为何完备**：
假设关系 $R'$（已通过 $X \times \omega$ 消去环）没有无穷链。$M$ 由所有最终常值的“允许原地踏步的 $R'$-链”构成，赋以 Baire 度量 $d(f,g) = 2^{-\min\{i \colon f(i)\neq g(i)\}}$。任何 Cauchy 序列 $(f_m)$ 在每个坐标 $i$ 上都会在有限步后永久冻结，从而收敛到某个函数 $f\colon \omega \to X'$，且每相邻两步仍满足 $f(i+1)=f(i)$ 或 $f(i) R' f(i+1)$。若 $f$ 不最终常值，则 $f$ 发生无穷多次沿 $R'$ 的跳变，抽出跳变值便是一条无穷 $R'$-链，与假设矛盾！故 $f$ 必最终常值，即 $f \in M$，因此 $(M, d)$ 完备。

</details>

---

## 8. 参考

1. **K. Kunen**, *Set Theory* (Studies in Logic, Vol. 34, College Publications, 2011) — Ch. I（ZF 公理、序数、基数、共尾性、AC 与 CH）.
2. **T. Jech**, *Set Theory* (The Third Millennium Edition, Springer, 2003) — Ch. 1–5（ZF、序数、基数算术、选择公理）、Ch. 8（Club、平稳集与 Fodor 引理）.
3. **H. B. Enderton**, *Elements of Set Theory* (Academic Press, 1977) — 极清晰的公理集合论入门（含 Cantor–Bernstein 与超限递归详证）.
4. **H. Herrlich**, *Axiom of Choice* (Lecture Notes in Mathematics 1876, Springer, 2006) — 选择公理弱光谱、$\mathrm{DC} \iff \text{Baire 纲定理}$（Blair 1977）与经典病态构造的百科式专著.
5. **A. Blass**, *Existence of bases implies the axiom of choice*, Contemporary Mathematics **31** (1984), 31–33.
