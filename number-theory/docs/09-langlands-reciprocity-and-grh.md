# 朗兰兹互反律、大黎曼猜想与函子性

> **路线图位置**：数论与自守形式 · 第三部分 · 第 9 章（四书合龙收官篇）
> **前置知识**：[第 1–8 章全系列](./08-cuspidal-automorphic-representations.md)、[代数几何第 4–7 章（Hasse–Weil $\zeta_X$、Weil 猜想、$\ell$-进上同调与 Grothendieck 动机）](../../algebraic-geometry/docs/07-grothendieck-motives.md)、[抽象代数第 6 章 群表示](../../abstract-algebra/docs/06-group-representations.md)
> **学习目标**：逐句读懂并精确掌握 John Baez 的 *Post-Millennium Problem 1*（朗兰兹互反律 + 大黎曼猜想）；彻底拆解 $L(M,s)=L(s-k/2,\pi)$ 中的 $-k/2$ 偏移；逐条推导五大推论（含 $\zeta_X$ 半整数零点与整数极点、任意亏格曲线模性、Artin 猜想、动机来源的朗兰兹函子性）；建立横跨四本书的全系列大一统对照表。

---

## 1. 一句话总结

**朗兰兹互反律断言，来自代数簇上同调的每一个不可约动机 $M\subset H^k(X)$ 的算术 $L$-函数，都恰好等于某个 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 幺正尖点自守表示 $\pi$ 的平移 $L$-函数 $L(s-k/2,\pi)$；大黎曼猜想则断言，每一个这样的 $\Lambda(s,\pi)$ 的全部零点都落在 $\mathrm{Re}(s)=\frac{1}{2}$ 上——两条猜想合璧，一举吞并了 RH、GRH、ERH、Artin 猜想、高亏格模性与动机朗兰兹函子性。**

---

## 2. 双核心猜想的精确陈述（*Post-Millennium Problem 1*）

2026 年 12 月 25 日，数学物理学家 John Baez 在其博客发表了 *Post-Millennium Problem 1*，提议把经典黎曼猜想升级为下面这座由两条猜想组成的双塔——只有把它们放在一起，才足以捕获现代数论与代数几何的核心愿景：

### 猜想 A：朗兰兹互反律（Langlands Reciprocity）

> 设 $X$ 是定义在 $\mathbb{Q}$ 上的光滑射影代数簇，$M$ 是出现于其第 $k$ 个上同调 $H^k(X)$（取 $\overline{\mathbb{Q}}$ 或 $\mathbb{C}$ 系数，见[代数几何第 7 章](../../algebraic-geometry/docs/07-grothendieck-motives.md)）中的**不可约动机（irreducible motive）**。那么存在一个 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 上的**尖点自守表示 $\pi$**（归一化为幺正的，见[第 8 章](./08-cuspidal-automorphic-representations.md)），使得
>
> $$\boxed{\;L(M, s) = L\!\left(s - \frac{k}{2},\, \pi\right)\;}$$
>
> （且在完备化层面同样成立：$\Lambda(M, s) = \Lambda(s - k/2, \pi)$，其中 $n = \dim M$ 是动机 $M$ 的秩/Betti 数）。

补充说明：上同调 $H^k(X)$ 本身可能是可约的，作为纯动机分解为不可约直和 $H^k(X) = \bigoplus_{j} M_j$，于是

$$L\bigl(H^k(X), s\bigr) = \prod_j L(M_j, s) = \prod_j L\!\left(s - \frac{k}{2},\, \pi_j\right)$$

（在自守侧即所谓"等压和" isobaric sum $\pi_1\boxplus\cdots\boxplus\pi_r$）。从伽罗瓦视角看（[第 5 章](./05-galois-representations-artin-l-functions.md)与[代数几何第 6 章](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)），$M$ 的 $\ell$-进实现给出一个不可约 $\ell$-进伽罗瓦表示 $\rho_{M,\ell}$，而互反律就是在说：**"几何/伽罗瓦侧的每个不可约 $n$ 维拼图，在自守/分析侧都有一个唯一的 $\mathrm{GL}_n$ 尖点原子与之严丝合缝地对应！"**

### 猜想 B：大黎曼猜想（Grand Riemann Hypothesis, GRH）

> 对任意整数 $n\ge 1$ 及 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 上**每一个**归一化为幺正的尖点自守表示 $\pi$，其完备自守 $L$-函数 $\Lambda(s,\pi)$ 的**全部零点**都位于临界线上：
>
> $$\boxed{\;\mathrm{Re}(s) = \frac{1}{2}.\;}$$

---

## 3. 核心拆解：为什么必须先有互反律？$-k/2$ 偏移从何而来？

### 3.1 为什么不能直接对动机陈述 GRH？

一个很自然的疑问是：既然我们关心的是 $L(M,s)$ 的零点，为什么不绕开阿代尔群和尖点自守表示，直接说"所有 $L(M,s)$ 的零点都在 $\mathrm{Re}(s)=(k+1)/2$ 上"？

答案非常冷酷：**对于一般的代数簇动机 $M$，我们甚至不知道 $L(M,s)$ 能否解析延拓到整个复平面！** 由有限域 Weil 猜想，定义 $L(M,s)$ 的欧拉乘积只在右半平面 $\mathrm{Re}(s) \gt \frac{k}{2} + 1$ 上绝对收敛。在不知道延拓与函数方程之前，"全部零点位于某条竖线上"这句话在逻辑上根本无从谈起！

朗兰兹互反律的作用，就是架起一座桥梁，把几何侧的 $L(M,s)$ 精确翻译成自守侧的 $L(s-k/2,\pi)$；而在自守侧，[第 8 章](./08-cuspidal-automorphic-representations.md)的 **Godement–Jacquet 定理**已经无条件地提供了全平面延拓与函数方程 $\Lambda(s,\pi) = \varepsilon(s,\pi)\Lambda(1-s,\tilde\pi)$！于是"所有零点落在哪条线上"才真正成为一个良定义的数学问题。

（此外，GRH 甚至还管辖了并非来自代数几何的 $\mathrm{GL}_n$ 尖点自守表示，例如一般的非代数 Maass 波形式。）

### 3.2 彻底拆解 $L(M,s) = L(s - k/2, \pi)$ 中的 $-k/2$ 偏移

把 GRH（$\Lambda(s,\pi)=0 \implies \mathrm{Re}(s)=\frac{1}{2}$）代入互反律 $\Lambda(M,s)=\Lambda(s-k/2,\pi)$：

$$\mathrm{Re}\!\left(s - \frac{k}{2}\right) = \frac{1}{2} \iff \boxed{\;\mathrm{Re}(s) = \frac{k + 1}{2}.\;}$$

这个 $-k/2$ 偏移有极其清晰的几何起源：
- 在有限域 $\mathbb{F}_p$（好约化素数）上，由 [Weil 猜想](../../algebraic-geometry/docs/05-weil-conjectures.md)，几何 Frobenius 作用在 $H^k_{\text{ét}}(X_{\overline{\mathbb{F}}_p},\mathbb{Q}_\ell)$ 上的每个本征值 $\alpha_{p,i}$ 都满足纯度条件 **$\lvert\alpha_{p,i}\rvert = p^{k/2}$**！
- 另一方面，在幺正尖点自守表示 $\pi$ 的局部因子中，Satake 参数预期满足 **$\lvert\tilde\alpha_{p,i}\rvert = 1$**。
- 把二者对齐只需令 $\tilde\alpha_{p,i} = \alpha_{p,i}\, p^{-k/2}$：

$$1 - \alpha_{p,i}\, p^{-s} = 1 - \tilde\alpha_{p,i}\, p^{-(s - k/2)}!$$

- 因此，在 $L(M,s)$ 与 $L(s,\pi)$ 之间恰好差一个变量平移 **$s \mapsto s - \frac{k}{2}$**！

同时，检查函数方程也严丝合缝：Poincaré 对偶将 $H^k(X)$ 与 $H^{2d-k}(X)$ 配对，使动机 $M$ 的对偶 $M^\vee$ 与 $M$ 的函数方程联系 $s \leftrightarrow (k+1) - s$；而在自守侧，$1 - \bigl(s - \frac{k}{2}\bigr) = (k + 1 - s) - \frac{k}{2}$，正好对应 $\Lambda(s-k/2,\pi) = \varepsilon(s-k/2,\pi)\,\Lambda((k+1-s)-k/2, \tilde\pi)$！

用 $k = 0, 1, 2$ 三个最基本的例子逐一验算：

1. **$k = 0$（点动机 / 黎曼 $\zeta$ 函数）**：
   取 $X = \mathrm{Spec}(\mathbb{Q})$（一个点），其上同调只在 $H^0(X) = \mathbf{1}$（秩 $n=1$ 的平凡动机）非零。$L(\mathbf{1}, s) = \zeta(s)$；自守侧是 $\mathrm{GL}_1(\mathbb{A}_{\mathbb{Q}})$ 上的平凡特征 $\pi = \mathbf{1}$。偏移 $-k/2 = 0$：

$$L(\mathbf{1}, s) = L(s - 0, \mathbf{1}) = \zeta(s), \qquad \text{临界线 } \mathrm{Re}(s) = \frac{0+1}{2} = \frac{1}{2}.$$

2. **$k = 1$（椭圆曲线 $E/\mathbb{Q}$）**：
   取 $X = E$，考察 $H^1(E)$（秩 $n=2$）。由[第 7 章](./07-modular-forms-and-modularity.md)模性定理，$L(E,s)=L(s,f)$（$f\in S_2^{\mathrm{new}}(\Gamma_0(N))$，模形式权重 $k_{\mathrm{mod}}=2$）；再由[第 8 章](./08-cuspidal-automorphic-representations.md)的幺正归一化，$L(s,f)=L(s-\frac{k_{\mathrm{mod}}-1}{2},\pi_f)=L(s-\frac{1}{2},\pi_f)$！恰好匹配上同调权重 $k=1 \implies -k/2 = -1/2$：

$$L\bigl(H^1(E), s\bigr) = L(E, s) = L\!\left(s - \frac{1}{2},\, \pi_f\right), \qquad \text{临界线 } \mathrm{Re}(s) = \frac{1+1}{2} = 1.$$

（**防混淆提示**：模形式权重 $k_{\mathrm{mod}}$ 与上同调权重 $k_{\mathrm{mot}}$ 相差 $1$：$k_{\mathrm{mod}} = k_{\mathrm{mot}} + 1$。例如权 $12$ 的 Ramanujan $\Delta$ 对应于权重 $k_{\mathrm{mot}}=11$ 的动机！）
3. **$k = 2$（Lefschetz 动机 $\mathbb{L} = H^2(\mathbb{P}^1)$）**：
   射影直线 $\mathbb{P}^1$ 在 $\mathbb{F}_p$ 上有 $p+1$ 个点，因此 $\zeta_{\mathbb{P}^1}(s) = \zeta(s)\zeta(s-1)$。其中 $H^0(\mathbb{P}^1)=\mathbf{1}$ 贡献 $\zeta(s)$，而 $H^2(\mathbb{P}^1) = \mathbb{L} = \mathbb{Q}(-1)$（秩 $n=1$ 的 Lefschetz 动机）贡献 $\zeta(s-1)$。偏移 $-k/2 = -1$：

$$L(\mathbb{L}, s) = \zeta(s - 1) = L(s - 1, \mathbf{1}), \qquad \text{临界线 } \mathrm{Re}(s) = \frac{2+1}{2} = \frac{3}{2}.$$

（注意 $\Lambda(s-1)$ 的单极点落在 $s=1, 2$，全部非平凡零点落在 $\mathrm{Re}(s)=\frac{3}{2}$！）

---

## 4. 逐条推演五大推论

假定猜想 A（朗兰兹互反律）与猜想 B（大黎曼猜想）同时成立，Baez 列出的五大惊人推论便顺理成章地全部落地：

### 推论 1：每个 $L(H^k(X), s)$ 的延拓、函数方程与临界线

将 $H^k(X)$ 分解为不可约动机 $H^k(X) = \bigoplus_j M_j$。由互反律，

$$\Lambda\bigl(H^k(X), s\bigr) = \prod_j \Lambda\!\left(s - \frac{k}{2},\, \pi_j\right).$$

- 由 **Godement–Jacquet 定理**，每个因子都亚纯延拓至全平面 $\mathbb{C}$ 并满足函数方程 $\Lambda(s-k/2,\pi_j) = \varepsilon(s-k/2,\pi_j)\Lambda((k+1-s)-k/2, \tilde\pi_j)$；把它们乘起来，整个 $\Lambda(H^k(X), s)$ 拥有全平面延拓与函数方程（对称映射 $s\leftrightarrow k+1-s$，因 $H^k(X)$ 具有有理结构而自对偶！）。
- 何时出现极点？仅当某个 $n=1$ 的 $\pi_j$ 是平凡特征 $\mathbf{1}$（这在动机侧对应 Tate 扭转 $\mathbb{Q}(-k/2)$，只在**偶数** $k=2r$ 处出现，对应于 $X$ 上的代数闭链类！），在 $s = r$ 与 $s = r+1$ 处产生单极点。**对于所有奇数 $k$**，Hodge 型 $(p,q)$ 满足 $p\neq q$，不存在一维 Tate 扭转，故 $\Lambda(H^k(X), s)$ 自动是**全平面整函数**！
- 由 **GRH**，每个因子的零点都满足 $\mathrm{Re}(s - k/2) = \frac{1}{2}$，因此 **$\Lambda(H^k(X), s)$ 的全部零点严格落在临界线 $\mathrm{Re}(s) = \frac{k+1}{2}$ 上**！

这正是有限域 Weil 猜想（"黎曼假设"部分）在全局数域 $\mathbb{Q}$ 上的终极推广。

### 推论 2：Hasse–Weil $\zeta_X(s)$ 的半整数零点与整数极点

回忆[代数几何第 4 章](../../algebraic-geometry/docs/04-point-counting-hasse-weil-zeta.md)：对于 $d$ 维光滑射影簇 $X/\mathbb{Q}$，其完备化 Hasse–Weil Zeta 函数由各阶上同调按**奇偶交替符号**拼装而成：

$$\widehat{\zeta}_X(s) = \prod_{k=0}^{2d} \Lambda\bigl(H^k(X), s\bigr)^{(-1)^k} = \frac{\Lambda(H^0, s)\,\Lambda(H^2, s)\cdots \Lambda(H^{2d}, s)}{\Lambda(H^1, s)\,\Lambda(H^3, s)\cdots \Lambda(H^{2d-1}, s)}.$$

立刻追踪每一个零点和极点的下落！

- **偶数阶 $k = 2r$（在分子）**：
  - 零点落在 $\mathrm{Re}(s) = \frac{2r+1}{2} = r + \frac{1}{2}$，即**半整数竖线** $\frac{1}{2}, \frac{3}{2}, \frac{5}{2}, \dots, d+\frac{1}{2}$；
  - 可能的极点（来自代数闭链 $\mathbb{Q}(-r)$ 对应的 $\Lambda(s-r)$）落在 $s = r$ 与 $s = r+1$，即**整数点** $0, 1, 2, \dots, d+1$！
- **奇数阶 $k = 2r+1$（在分母）**：
  - 无极点（由推论 1，$\Lambda(H^{2r+1},s)$ 整函数），因此不会给 $\widehat{\zeta}_X(s)$ 贡献额外零点；
  - 它的**零点**翻到分子变成 $\widehat{\zeta}_X(s)$ 的**极点**，位置在 $\mathrm{Re}(s) = \frac{(2r+1)+1}{2} = r + 1$，即**整数竖线** $1, 2, \dots, d$！

由于半整数竖线与整数竖线**互不相交**，分子零点绝不会与分母零点抵消！因此：

> **$\widehat{\zeta}_X(s)$ 亚纯延拓至全平面 $\mathbb{C}$：它的全部零点严格落在半整数竖线 $\mathrm{Re}(s) = \frac{1}{2}, \frac{3}{2}, \frac{5}{2}, \dots$ 上，全部极点严格落在整数竖线 $\mathrm{Re}(s) = 0, 1, 2, \dots$ 上！**

用椭圆曲线 $E$（$d=1$）直观核对：$\widehat{\zeta}_E(s) = \frac{\Lambda(s)\Lambda(s-1)}{\Lambda(E,s)}$。零点在 $\mathrm{Re}(s) = \frac{1}{2}, \frac{3}{2}$；极点在 $s=0,1,2$ 以及 $\Lambda(E,s)$ 的零点 $\mathrm{Re}(s) = 1$！分毫不差。

### 推论 3：任意亏格曲线与阿贝尔簇皆为"模的"

设 $A$ 是 $\mathbb{Q}$ 上任意 $g$ 维**阿贝尔簇**（见[代数几何第 2 章](../../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md)）。其第 $1$ 上同调 $H^1(A)$ 是一个秩为 $2g$、权重为 $k=1$ 的纯动机。

- 若 $H^1(A)$ 不可约，互反律直接给出 $\mathrm{GL}_{2g}(\mathbb{A}_{\mathbb{Q}})$ 的幺正尖点自守表示 $\pi$ 使 $L(A,s) = L(H^1(A),s) = L(s-\frac{1}{2}, \pi)$；
- 若 $H^1(A)$ 分解为若干不可约动机 $\bigoplus_j M_j$（如 $A$ 同源于低维阿贝尔簇之积或带复乘/额外自同态），则 $L(A,s)$ 是若干个 $\mathrm{GL}_{n_j}(\mathbb{A}_{\mathbb{Q}})$ 尖点自守 $L$-函数的乘积（$\sum n_j = 2g$）。

进一步，对 $\mathbb{Q}$ 上任意亏格 $g$ 的光滑射影曲线 $C$，它的 Jacobian 簇 $A = \mathrm{Jac}(C)$ 是 $g$ 维阿贝尔簇，且有规范同构 $H^1(C) \cong H^1(\mathrm{Jac}(C))$，从而 $L(C,s) = L(\mathrm{Jac}(C), s)$。因此：**$\mathbb{Q}$ 上所有阿贝尔簇和所有亏格的光滑射影曲线都是"模的"（自守的）！** 当 $g=1$ 时，这正是 [第 7 章](./07-modular-forms-and-modularity.md) 中 Wiles 等人的椭圆曲线模性定理。

### 推论 4：Artin 猜想成立

回忆[第 5 章](./05-galois-representations-artin-l-functions.md)：设 $\rho\colon\mathrm{Gal}(\overline{\mathbb{Q}}/\mathbb{Q}) \to \mathrm{GL}_n(\mathbb{C})$ 是一个**非平凡、不可约**的有限像连续伽罗瓦表示，经由某个有限 Galois 扩张 $K/\mathbb{Q}$ 的群 $G=\mathrm{Gal}(K/\mathbb{Q})$ 分解。**Artin 猜想**断言其 Artin $L$-函数 $L(s,\rho)$ 是全平面**整函数**。

利用有限簇 $X = \mathrm{Spec}(K)$（$0$ 维光滑射影簇！），$H^0(X)$（此时权重 **$k=0$**）带着自然的 $G$-作用，按表示分解（正则表示分解）恰好切出一个不可约的 **Artin 动机** $M_\rho \subset H^0(\mathrm{Spec}(K))$（取 $\overline{\mathbb{Q}}$ 或 $\mathbb{C}$ 系数），其 $L$-函数正是 $L(M_\rho, s) = L(s, \rho)$！

应用朗兰兹互反律（$k=0$），存在 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 的幺正尖点自守表示 $\pi$ 使得

$$\Lambda(s, \rho) = \Lambda(M_\rho, s) = \Lambda(s, \pi).$$

因为 $\rho$ 非平凡且不可约，要么 $n\ge 2$，要么 $n=1$ 且 $\pi$ 是非平凡的有限阶 Hecke（即 Dirichlet）特征。由 **Godement–Jacquet 定理**，$\Lambda(s,\pi)$ 是全平面整函数！又因为无穷远因子 $L_\infty(s,\rho)$ 是若干 $\Gamma$-函数与指数函数的乘积，而 **$\Gamma(s)$ 永不为零**（故 $1/L_\infty(s,\rho)$ 是整函数），所以

$$L(s, \rho) = \frac{\Lambda(s, \pi)}{L_\infty(s, \rho)}$$

必然是全平面整函数！Artin 猜想得证！（顺便一提：对 $n=1$ 这是 Artin 互反律；对 $n=2$ 的大部分情形已由 Langlands–Tunnell 与 Khare–Wintenberger 等解决；一般 $n\ge 3$ 仍广为开放。）

### 推论 5：来自纯动机的自守表示自动满足朗兰兹函子性

**什么是朗兰兹函子性（Langlands Functoriality）？** 它是朗兰兹纲领中比互反律更宏大的内部对称原理：给定两个约化群 $G, H$（如 $\mathrm{GL}_n$），以及它们朗兰兹对偶群之间的一个解析同态 $\phi\colon {}^L G \to {}^L H$（例如 $\mathrm{GL}_n$ 的对偶群就是 $\mathrm{GL}_n(\mathbb{C})$），应该存在一个"提升/搬运"映射 $\pi \mapsto \phi_*(\pi)$，把 $G(\mathbb{A}_{\mathbb{Q}})$ 上的自守表示映成 $H(\mathbb{A}_{\mathbb{Q}})$ 上的自守表示，使得在未分歧素数 $p$ 处 Satake 参数严格满足

$$A_{\phi_*(\pi)_p} = \phi(A_{\pi_p}).$$

最经典的例子包括：
- **对称幂提升**：$\phi = \operatorname{Sym}^m\colon \mathrm{GL}_2(\mathbb{C}) \to \mathrm{GL}_{m+1}(\mathbb{C})$，把 $\mathrm{GL}_2$ 的 $\pi_f$ 提升到 $\mathrm{GL}_{m+1}$ 的 $\operatorname{Sym}^m(\pi_f)$（[第 7 章](./07-modular-forms-and-modularity.md)的 Newton–Thorne 定理！）；
- **张量积 / Rankin–Selberg 提升**：$\phi = \otimes\colon \mathrm{GL}_n(\mathbb{C})\times\mathrm{GL}_m(\mathbb{C}) \to \mathrm{GL}_{nm}(\mathbb{C})$，把一对表示 $(\pi_1, \pi_2)$ 搬运到 $\mathrm{GL}_{nm}$ 上的自守表示 $\pi_1\boxtimes\pi_2$；
- **外幂提升**：$\wedge^r\colon \mathrm{GL}_n(\mathbb{C}) \to \mathrm{GL}_{\binom{n}{r}}(\mathbb{C})$。

**为什么互反律直接推出动机来源表示的函子性？** 因为在代数几何侧，由 Künneth 公式

$$H^{k_1}(X_1) \otimes H^{k_2}(X_2) \hookrightarrow H^{k_1+k_2}(X_1 \times X_2),$$

纯动机范畴自带**张量积 $\otimes$、对称幂 $\operatorname{Sym}^m$、外幂 $\wedge^r$、对偶 $M^\vee$ 与直和分解**（即所谓刚性对称幺半 / Tannakian 范畴）！

于是假设 $\pi_1, \pi_2$ 来自不可约动机 $M_1\subset H^{k_1}(X_1)$ 与 $M_2\subset H^{k_2}(X_2)$：
1. 在动机侧构造张量积 $M_1\otimes M_2$，它自然嵌在光滑射影簇 $X_1\times X_2$ 的第 $k_1+k_2$ 上同调中！
2. 把它分解为不可约动机直和：$M_1\otimes M_2 = \bigoplus_j N_j$；
3. 对每个 $N_j$ 应用**朗兰兹互反律**，得到尖点自守表示 $\sigma_j$（权重偏移 $-\frac{k_1+k_2}{2}$），于是它们的等压和 $\sigma = \boxplus_j \sigma_j$ 在每个未分歧素数处的 Satake 参数恰好等于 $A_{\pi_{1,p}}\otimes A_{\pi_{2,p}}$！

$$L(s, \pi_1\times\pi_2) = \prod_j L(s, \sigma_j)!$$

同理，对 $\operatorname{Sym}^m(M) \subset H^{mk}(X^m)$ 应用互反律，直接就得到 $\operatorname{Sym}^m(\pi)$ 的自守性！

> **一个诚实的边界**：这个推论只自动覆盖了**来自纯动机（代数类型）**的自守表示；至于非代数的 Maass 波形式之间的任意函子性，并不能仅靠代数簇的互反律直接导出，而需要更一般的朗兰兹群 $\mathcal{L}_{\mathbb{Q}}$ 与一般函子性猜想。

---

## 5. 全系列大一统对照表

下面这张总表把四本书中出场的所有核心几何/算术对象、权重、群、自守表示、临界线与数学界现状一次性收束在一起：

| 几何 / 算术对象 | 权重 $k$ | 对应 $L$-函数 | 群 $\mathrm{GL}_n$ | 自守表示 $\pi$（幺正） | 临界线 $\mathrm{Re}(s)$ | 现状（互反律 / GRH） |
| :--- | :---: | :--- | :---: | :--- | :---: | :--- |
| 点 $\mathrm{Spec}(\mathbb{Q})$ | $0$ | $\zeta(s)$ | $\mathrm{GL}_1$ | 平凡特征 $\mathbf{1}$ | $1/2$ | 延拓已证；RH 开放（见 §6） |
| 本原 Dirichlet 特征 $\chi_4$ | $0$ | $L(s,\chi_4)$ | $\mathrm{GL}_1$ | 有限阶 Hecke 特征 $\tilde\chi_4$ | $1/2$ | 延拓已证；GRH 开放（见 §6） |
| 数域 $K = \mathbb{Q}(i)$（可约） | $0$ | $\zeta_{\mathbb{Q}(i)}(s) = \zeta(s)L(s,\chi_4)$ | $\mathrm{GL}_1\boxplus\mathrm{GL}_1$ | $\mathbf{1}\boxplus\tilde\chi_4$ | $1/2$ | 分解与延拓已证；ERH 开放 |
| 光滑仿射圆 $C\colon x^2+y^2=1$ | $0, 2$ | $\zeta_C(s) = \zeta(s-1)/L(s,\chi_4)$ | $\mathrm{GL}_1$（各因子） | 含 $\mathbf{1}$ 与 $\tilde\chi_4$ | 零点 $3/2$；极点 $1/2, 1, 2$ | 延拓已证；零极点位置开放 |
| $S_3$ 二维不可约表示（$x^3-2$ 分裂域） | $0$ | Artin $L(s,\rho_2)$ | $\mathrm{GL}_2$ | 二面体型尖点 $\pi_{\rho_2}$ | $1/2$ | 互反律与延拓已证（Hecke）；GRH 开放 |
| 椭圆曲线 $E/\mathbb{Q}$（导子 $N$） | $1$ | $L(E,s) = L(s-1/2,\pi_f)$ | $\mathrm{GL}_2$ | 新形式 $f\in S_2(\Gamma_0(N))$ 诱导的 $\pi_f$ | $1$ | 互反律已证（BCDT 2001）；GRH 开放（见 §6） |
| 对称幂 $\operatorname{Sym}^m(H^1(E))$（非 CM） | $m$ | $L(s,\operatorname{Sym}^m E)$ | $\mathrm{GL}_{m+1}$ | $\operatorname{Sym}^m(\pi_f)$ | $(m+1)/2$ | 互反律已证（Newton–Thorne 2021）；GRH 开放（见 §6） |
| Lefschetz 动机 $\mathbb{L} = H^2(\mathbb{P}^1)$ | $2$ | $\zeta(s-1)$ | $\mathrm{GL}_1$ | 平凡特征 $\mathbf{1}$ | $3/2$ | 延拓已证；等价于 RH |
| Ramanujan 尖点形式 $\Delta$ | $11$ | $L(s,\Delta) = L(s-11/2,\pi_\Delta)$ | $\mathrm{GL}_2$ | 权 $12$ $\Delta$ 诱导的 $\pi_\Delta$ | $6$ | 自守侧已定义；GRH 开放 |
| 一般不可约动机 $M\subset H^k(X)$ | $k$ | $L(M,s) = L(s-k/2,\pi)$ | $\mathrm{GL}_n$ | 幺正尖点自守 $\pi$ | $(k+1)/2$ | 互反律与 GRH 均开放 |

*(注：关于仿射圆 $C\colon x^2+y^2=1$，它不是射影簇，去掉了无穷远处的两个共轭点 $\mathrm{Spec}\,\mathbb{Q}(i)$，所以它的点计数函数比 $\mathbb{P}^1$ 少了 $\zeta_{\mathbb{Q}(i)}(s)/\zeta(s) = L(s,\chi_4)$ 这一部分（严格说是 $\zeta_C(s) = \zeta_{\mathbb{P}^1}(s)/\zeta_{\mathbb{Q}(i)}(s) = \zeta(s-1)/L(s,\chi_4)$），因而 $L(s,\chi_4)$ 出现在分母、零点翻转成 $\mathrm{Re}(s)=1/2$ 上的极点！这恰好展示了光滑射影假设在推论 2 中的精准作用。)*

---

## 6. 收尾与展望

站在 2026 年底回望，围绕上述猜想出现了一波引人注目的最新动向（均在 Baez 的 *Post-Millennium Problem 1* 后续更新中被提及）：
- **Alpöge 与 Claude 的声明**：2026 年 12 月初宣称证明了经典黎曼猜想（RH）以及 Dirichlet $L$-函数的广义黎曼猜想（GRH）；
- **OpenAI 的声明**：2026 年 12 月 19 日宣称证明了数域 Dedekind $\zeta$ 函数的扩张黎曼猜想（ERH），以及椭圆曲线 $E/\mathbb{Q}$ 与其所有对称幂 $L(s,\operatorname{Sym}^m E)$ 的 GRH。

**必须冷静指出**：截至撰写本笔记时，上述声明均为**尚未完成正式同行评议、在数学界仍存重大争议的近期宣布**，绝不能当作已经确立的定理来引用。即使它们最终全部被核实，也只覆盖了上表中 $\mathrm{GL}_1$ 和源自 $\mathrm{GL}_2$ 对称幂的一部分行——**一般 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 的大黎曼猜想**与**一般代数簇动机的朗兰兹互反律**依然是高耸入云的未知高峰！

沿着 John Baez 的 *Post-Millennium Problems* 系列继续向前，两座紧密相连的姊妹山峰即将登场：
- ***Post-Millennium Problem 2*（广义 BSD / Beilinson–Bloch–Kato 猜想）**：GRH 关心所有零点**在哪里**（临界线 $\mathrm{Re}(s)=\frac{k+1}{2}$），而 BSD 升级版关心 $L(M,s)$ 在临界线正中心 $s = \frac{k+1}{2}$ 处的**零点阶数**与首项系数，将其与代数闭链群 / Abel–Jacobi 映射的秩精确挂钩！
- ***Post-Millennium Problem 3*（Hodge 猜想与动机理论）**：直面我们在此反复使用的核心词汇"动机 $M$"的本质——哪些上同调类真正来自代数子簇？纯动机范畴如何被严格构造出来？

至此，我们从微积分与线性代数出发，走过抽象代数、拓扑学、代数几何与数论四本书的全部阶梯，终于站在了当代数学最壮丽的山巅，清晰地看清了整片风景。

---

## 7. 小结

- **双核心猜想**：朗兰兹互反律（$L(M,s) = L(s-k/2,\pi)$）负责把未知延拓的动机 $L$-函数搬运到自守侧获取 Godement–Jacquet 延拓与函数方程；大黎曼猜想（GRH）断言所有 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 幺正尖点自守表示的 $\Lambda(s,\pi)$ 零点均在 $\mathrm{Re}(s)=\frac{1}{2}$。
- **$-k/2$ 偏移**：源于有限域 Weil 猜想的纯度 $\lvert\alpha_{p,i}\rvert = p^{k/2}$，归一化到幺正 Satake 参数 $\lvert\tilde\alpha_{p,i}\rvert=1$ 后临界线从 $(k+1)/2$ 平移至 $1/2$。
- **五大推论**：(1) 所有 $L(H^k(X),s)$ 延拓、函数方程与临界线 $(k+1)/2$；(2) $\widehat{\zeta}_X(s)$ 零点全在半整数线、极点全在整数线；(3) 任意亏格曲线与阿贝尔簇模性；(4) Artin 猜想成立；(5) 动机来源的自守表示满足朗兰兹函子性（如 Rankin–Selberg 与 $\operatorname{Sym}^m$）。

---

## 自检问题

**1.** 已知光滑射影簇 $X/\mathbb{Q}$ 满足 $H^k(X) = \bigoplus_j M_j$，每个 $M_j$ 满足 $\Lambda(M_j, s) = \Lambda(s-k/2, \pi_j)$。详细验证 $\Lambda(H^k(X), s)$ 满足对称中心为 $s = \frac{k+1}{2}$ 的函数方程，并说明为何当 $k$ 为奇数时 $\Lambda(H^k(X),s)$ 必无极点。

<details markdown="1"><summary>点击显示答案</summary>

对每个因子应用 Godement–Jacquet 函数方程 $\Lambda(w, \pi_j) = \varepsilon(w, \pi_j)\Lambda(1-w, \tilde\pi_j)$，代入 $w = s - \frac{k}{2}$：

$$1 - w = 1 - \left(s - \frac{k}{2}\right) = \left(k + 1 - s\right) - \frac{k}{2}.$$

于是

$$\Lambda(M_j, s) = \varepsilon\!\left(s - \frac{k}{2},\, \pi_j\right) \Lambda\!\left((k+1-s) - \frac{k}{2},\, \tilde\pi_j\right) = \varepsilon\!\left(s - \frac{k}{2},\, \pi_j\right) \Lambda(M_j^\vee, k + 1 - s).$$

（因对偶动机 $M_j^\vee$ 对应对偶表示 $\tilde\pi_j$。）对所有 $j$ 相乘，并利用有理系数的纯动机 $H^k(X)$ 的对偶关系（实上同调下 $H^k(X)^\vee \cong H^k(X)(k)$，等价于 $\bigoplus_j M_j^\vee$ 与 $\bigoplus_j M_j$ 给出相同的特征多项式），即得

$$\Lambda\bigl(H^k(X), s\bigr) = \varepsilon\bigl(H^k(X), s\bigr)\,\Lambda\bigl(H^k(X), k + 1 - s\bigr),$$

对称中心满足 $s = k + 1 - s \implies s = \frac{k+1}{2}$。

至于极点：按 Godement–Jacquet 定理，唯一可能产生极点的情形是 $n=1$ 且 $\pi_j = \lvert\cdot\rvert_{\mathbb{A}}^{it}$（对有理系数/代数动机，其无穷远位 Hodge 型为 $(p,q)$ 且满足 $p+q=k$；一维有理动机必须 $p=q$，故 $k=2p$ 必为**偶数**！）。因此当 $k$ 为奇数时，没有任何因子可能是 $\Lambda(s+it)$ 的形式，所有因子均为整函数，乘积 $\Lambda(H^k(X), s)$ 必为全平面整函数！

</details>

**2.** 设 $X$ 是一个 $2$ 维光滑射影曲面（如 $K3$ 曲面），假设它的 Betti 数为 $b_0=1, b_1=0, b_2=22, b_3=0, b_4=1$。根据推论 2，画出 $\widehat{\zeta}_X(s)$ 全部可能出现零点与极点的竖线位置。

<details markdown="1"><summary>点击显示答案</summary>

对于曲面 $d=2$，Hasse–Weil Zeta 函数为

$$\widehat{\zeta}_X(s) = \frac{\Lambda(H^0(X), s)\,\Lambda(H^2(X), s)\,\Lambda(H^4(X), s)}{\Lambda(H^1(X), s)\,\Lambda(H^3(X), s)} = \Lambda(H^0(X), s)\,\Lambda(H^2(X), s)\,\Lambda(H^4(X), s)$$

（因为 $b_1 = b_3 = 0$，分母为 $1$！）。逐项分析：
- $H^0(X) = \mathbf{1}$：$\Lambda(s)$，零点在 $\mathrm{Re}(s) = \frac{1}{2}$，单极点在 $s = 0, 1$；
- $H^2(X)$（维度 $22$，其中有若干个代数闭链对应的 $\mathbb{Q}(-1)$ 副本，设个数为 Picard 数 $\rho\ge 1$，因为射影曲面至少有超平面截面！）：每个 $\mathbb{Q}(-1)$ 贡献 $\Lambda(s-1)$（零点在 $\frac{3}{2}$，单极点在 $s=1,2$），其余超越动机贡献整函数（零点在 $\frac{3}{2}$）；
- $H^4(X) = \mathbb{Q}(-2)$：$\Lambda(s-2)$，零点在 $\mathrm{Re}(s) = \frac{5}{2}$，单极点在 $s = 2, 3$。

总结：
- **全部零点**落在三条半整数竖线：$\mathrm{Re}(s) = \frac{1}{2},\ \frac{3}{2},\ \frac{5}{2}$；
- **全部极点**落在四个整数点：$s = 0$（$1$ 阶），$s = 1$（$\rho+1$ 阶），$s = 2$（$\rho+1$ 阶），$s = 3$（$1$ 阶）！

（注意：当 $b_1$ 或 $b_3$ 不为零时，例如阿贝尔曲面，还会在竖线 $\mathrm{Re}(s) = 1$ 与 $\mathrm{Re}(s) = 2$ 上出现来自 $\Lambda(H^1)^{-1}$ 与 $\Lambda(H^3)^{-1}$ 的无限多个极点！）

</details>

**3.** 设 $E_1, E_2$ 是 $\mathbb{Q}$ 上两条非同源的无 CM 椭圆曲线，分别对应 $\mathrm{GL}_2(\mathbb{A}_{\mathbb{Q}})$ 的幺正尖点自守表示 $\pi_1, \pi_2$。利用推论 5 的朗兰兹函子性思路，说明 $E_1\times E_2$ 的哪一阶上同调给出了 Rankin–Selberg 乘积 $L(s, \pi_1\times\pi_2)$，以及它的临界线是什么。

<details markdown="1"><summary>点击显示答案</summary>

考察光滑射影曲面 $X = E_1 \times E_2$。由 Künneth 公式，它的第 $2$ 上同调包含张量积直和项：

$$H^1(E_1) \otimes H^1(E_2) \hookrightarrow H^2(E_1 \times E_2).$$

它的秩为 $2\times 2 = 4$，上同调权重为 **$k = 1 + 1 = 2$**！在好约化素数 $p$ 处，若 $H^1(E_1)$ 的 Frobenius 本征值为 $\{\alpha_p,\beta_p\}$，$H^1(E_2)$ 为 $\{\gamma_p,\delta_p\}$，则 $H^1(E_1)\otimes H^1(E_2)$ 的本征值为四个乘积 $\{\alpha_p\gamma_p, \alpha_p\delta_p, \beta_p\gamma_p, \beta_p\delta_p\}$。

将其归一化（各自除以 $\sqrt{p}$）正好是 $\pi_{1,p}$ 与 $\pi_{2,p}$ 的 Satake 参数两两相乘，因此

$$L\bigl(H^1(E_1)\otimes H^1(E_2),\, s\bigr) = L(s - 1,\, \pi_1\times\pi_2)!$$

（注意偏移为 $-k/2 = -2/2 = -1$。）由于 $E_1, E_2$ 非同源且无 CM，$H^1(E_1)\otimes H^1(E_2)$ 通常不可约，朗兰兹互反律直接给出 $\mathrm{GL}_4(\mathbb{A}_{\mathbb{Q}})$ 上的幺正尖点自守表示 $\pi_1\boxtimes\pi_2$（这实际上已由 Ramakrishnan 于 2000 年无条件证明！）。由 GRH，其临界线在 $\mathrm{Re}(s-1) = \frac{1}{2} \iff \mathrm{Re}(s) = \frac{3}{2}$。

</details>

**4.** 在推论 4（Artin 猜想）中，为什么需要特别强调 $\rho$ 是**非平凡的**？若去掉"非平凡"假设，结论会如何失效？

<details markdown="1"><summary>点击显示答案</summary>

当 $\rho = \mathbf{1}$ 是 $1$ 维平凡表示时，其对应的 Artin $L$-函数就是黎曼 $\zeta$ 函数 $L(s,\mathbf{1}) = \zeta(s)$，完备化后是 $\Lambda(s,\mathbf{1}) = \Lambda(s) = \pi^{-s/2}\Gamma(s/2)\zeta(s)$。

- $\zeta(s)$ 在 $s = 1$ 处有一个**单极点**，因此**不是**整函数！（这正好对应 Godement–Jacquet 定理中 $n=1$ 且 $\pi=\mathbf{1}$ 的唯一例外情形！）
- （在 $s=0$ 处，$\Lambda(s)$ 有单极点，被 $\Gamma(s/2)$ 在 $s=0$ 处的单极点吸收，所以 $\zeta(0) = -1/2$ 有限非零。）

而只要 $\rho$ 是非平凡不可约表示，要么 $n=\dim\rho\ge 2$，要么 $n=1$ 且 $\rho$ 是非平凡 Dirichlet 特征，Godement–Jacquet 定理无例外地保证 $\Lambda(s,\pi)$ 整函数；再除以无零点的 $L_\infty(s,\rho)$，即保证 $L(s,\rho)$ 是全平面整函数。

</details>

**5.** 结合第 7 章与本章内容，验证权 $k_{\mathrm{mod}}=12$ 的 Ramanujan 尖点形式 $\Delta(\tau)$ 在两种不同写法中的临界线是否完全一致：先用经典 Hecke $L$-函数 $L(s,\Delta)$ 的函数方程算出对称中心，再用本章的动机写法 $L(M_\Delta, s) = L(s - k_{\mathrm{mot}}/2, \pi_\Delta)$（其中 $k_{\mathrm{mot}} = k_{\mathrm{mod}} - 1$）验算！

<details markdown="1"><summary>点击显示答案</summary>

1. **经典 Hecke $L$-函数视角**（[第 7 章](./07-modular-forms-and-modularity.md)）：
   $\Lambda(s,\Delta) = (2\pi)^{-s}\Gamma(s)L(s,\Delta)$ 满足 $\Lambda(s,\Delta) = (-1)^{12/2}\Lambda(12-s,\Delta) = \Lambda(12-s,\Delta)$。对称中心满足 $s = 12 - s \implies \mathrm{Re}(s) = 6$。

2. **动机与幺正自守表示视角**（本章）：
   模形式权重 $k_{\mathrm{mod}} = 12$ 对应的上同调权重是 $k_{\mathrm{mot}} = k_{\mathrm{mod}} - 1 = 11$（事实上 $M_\Delta$ 出现在某 $11$ 维光滑射影簇 Kuga–Sato 簇的 $H^{11}$ 中！）。代入朗兰兹互反律：

$$L(M_\Delta, s) = L\!\left(s - \frac{11}{2},\, \pi_\Delta\right).$$

由 GRH，$\Lambda(s - \frac{11}{2}, \pi_\Delta)$ 的全部零点满足

$$\mathrm{Re}\!\left(s - \frac{11}{2}\right) = \frac{1}{2} \iff \mathrm{Re}(s) = \frac{11}{2} + \frac{1}{2} = 6!$$

同时检查 Deligne 界：归一化 Satake 参数满足 $\alpha_p + \beta_p = \tau(p) p^{-11/2}$，$\lvert\alpha_p\rvert=\lvert\beta_p\rvert=1 \iff \lvert\tau(p)\rvert\le 2p^{11/2}$，与 Ramanujan–Deligne 定理及纯度 $\lvert\alpha_p^{\mathrm{geom}}\rvert = p^{k_{\mathrm{mot}}/2} = p^{11/2}$ 全部严丝合缝！

</details>

---

## 参考

- **J. C. Baez**, *Post-Millennium Problem 1*（*Azimuth* 博客，2026-12-25，含后续更新）。
- **J. W. Cogdell**, *L-functions and Functoriality*（IAS/Park City Lectures, *Automorphic Forms and Applications*, AMS 2007）, Lecture 1–3（互反律、函子性、Godement–Jacquet 与 Rankin–Selberg 的全面综述）。
- **R. P. Langlands**, *Problems in the theory of automorphic forms* (Springer LNM 170, 1970)（朗兰兹函子性纲领的奠基文献）。
- **S. S. Gelbart**, *An elementary introduction to the Langlands program*, Bull. Amer. Math. Soc. 10 (1984), 177–219（面向非专攻读者的最佳全景导读）。
- **J.-P. Serre**, *Motives*, in *Motives* (AMS Proc. Symp. Pure Math. 55, Part 1, 1994)（纯动机、$L(M,s)$ 与 $\zeta_X(s)$ 的经典框架）。
