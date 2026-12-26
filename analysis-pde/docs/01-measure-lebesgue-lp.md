# 测度、Lebesgue 积分与 $L^p$ 空间

> 路线图位置：分析与偏微分方程 · 第 1 章
> 前置知识：微积分（定积分、反常积分、级数收敛判别）、[点集拓扑第 1 章](../../topology/docs/01-point-set-topology.md)（开集、闭集、可数集与紧致性的基本概念）。
> 学习目标：理解 Riemann 积分在极限换序上的根本局限，掌握 $\sigma$-代数、测度与可测函数的框架，通过简单函数逼近建立 Lebesgue 积分，掌握并证明三大收敛定理（MCT、Fatou、DCT）与 Fubini–Tonelli 双重积分换序，最后建立 $L^p$ 空间并完整证明 Hölder、Minkowski 不等式与 Riesz–Fischer 完备性。

---

## 1. 一句话总结

**Lebesgue 积分把"切定义域"换成"切值域"，配合可数可加的测度，使"逐点极限与积分换序"和"双重积分换序"变成有清晰条件的日常工具，并让 $L^p$ 函数空间首次变得像实数 $\mathbb{R}$ 一样完备。**

---

## 2. 为什么 Riemann 积分不够用？

在大学微积分里，Riemann 积分把定义域 $[a,b]$ 切成越来越多的小区间 $\Delta x_k$，然后用每个小区间上的函数值乘以长度求和。对连续函数和分段连续函数，这非常管用；但一旦涉及**极限**，它很快就会卡死。

### 瓶颈一：高度震荡的指示函数

考虑 $[0,1]$ 上的 **Dirichlet 函数**：

$$D(x) = \begin{cases} 1, & x \in \mathbb{Q} \cap [0,1], \\ 0, & x \in [0,1] \setminus \mathbb{Q}. \end{cases}$$

由于有理数和无理数在 $[0,1]$ 上都稠密，无论把 $[0,1]$ 切得多细，每个小区间内既有有理点也有无理点。因此对任意分划 $P$：

- 上 Darboux 和 $U(D,P) = 1$；
- 下 Darboux 和 $L(D,P) = 0$。

上下积分不相等，$D(x)$ **不是 Riemann 可积函数**。但从直觉上看，有理数只有可数多个，"总长度"应当是 $0$，所以 $D$ 的积分"理应"等于 $0$。

### 瓶颈二：逐点极限不能随便换序

更致命的问题在于完备性。把 $[0,1] \cap \mathbb{Q}$ 排成一个序列 $\{r_1, r_2, \dots\}$，令 $f_n = \mathbf{1}_{\{r_1, \dots, r_n\}}$。每个 $f_n$ 只有有限个不连续点，因而是 Riemann 可积的，且 $\int_0^1 f_n(x)\,\mathrm{d}x = 0$。但当 $n\to\infty$ 时，$0 \le f_1 \le f_2 \le \dots$ 逐点递增收敛到 $D(x)$——**一列单调有界的 Riemann 可积函数，其极限竟然不在 Riemann 可积类里！**

另一方面，即便极限函数本身可积，极限与积分也不一定能交换。例如"高瘦尖峰"函数列：

$$g_n(x) = n\,\mathbf{1}_{(0,\, 1/n)}(x), \qquad x \in [0,1].$$

对每个固定 $x \in [0,1]$，只要 $n \gt 1/x$ 就有 $g_n(x) = 0$（$x=0$ 时恒为 $0$），故 $\lim_{n\to\infty} g_n(x) = 0$ 处处成立；然而

$$\int_0^1 g_n(x)\,\mathrm{d}x = n \cdot \frac{1}{n} = 1 \not\to 0 = \int_0^1 \lim_{n\to\infty} g_n(x)\,\mathrm{d}x.$$

### 核心反转：横切变竖切

常被用来比喻二者区别的是"数钞票"：

- **Riemann 积分（横切）**：按钱包里钞票排布的顺序一张张拿出来加——面额乱跳时很容易算糊涂；
- **Lebesgue 积分（竖切）**：先把所有面额归类，数出 $1$ 元有几张、$10$ 元有几张、$100$ 元有几张，再算 $\sum \text{面额} \times \text{该面额所在集合的测度}$。

对于 Dirichlet 函数 $D$，值域只有 $0$ 和 $1$ 两个取值："值为 $1$ 的集合"是可数集 $\mathbb{Q}\cap[0,1]$，测度为 $0$；"值为 $0$ 的集合"测度为 $1$。于是 $\int D = 1\cdot 0 + 0\cdot 1 = 0$，干净利落。

---

## 3. $\sigma$-代数、测度与可测函数

要把"集合的大小"推广到更一般的集合，先得划清哪些集合允许被测量——不是 $\mathbb{R}$ 的所有子集都能赋予平移不变且可数可加的长度（Vitali 不可测集反例）。

### 3.1 $\sigma$-代数与测度空间

设 $X$ 是非空集合。其子集族 $\mathcal{F} \subseteq \mathcal{P}(X)$ 称为一个 **$\sigma$-代数**，如果满足：

1. $\varnothing \in \mathcal{F}$；
2. **补集封闭**：若 $A \in \mathcal{F}$，则 $A^c = X\setminus A \in \mathcal{F}$；
3. **可数并封闭**：若 $\{A_n\}_{n=1}^\infty \subseteq \mathcal{F}$，则 $\bigcup_{n=1}^\infty A_n \in \mathcal{F}$。

由 De Morgan 定律，$\mathcal{F}$ 对可数交和集合差也自动封闭。$(X, \mathcal{F})$ 称为**可测空间**。在拓扑空间 $X$（如 $\mathbb{R}^d$）上，由所有开集生成的最小 $\sigma$-代数称为 **Borel $\sigma$-代数** $\mathcal{B}(X)$；它包含所有开集、闭集以及它们的各种可数并交（见[点集拓扑第 1 章](../../topology/docs/01-point-set-topology.md)）。

一个函数 $\mu\colon \mathcal{F} \to [0, \infty]$ 称为 **测度**，如果满足：

1. $\mu(\varnothing) = 0$；
2. **可数可加性**：对任意两两不交的 $\{A_n\}_{n=1}^\infty \subseteq \mathcal{F}$，有

$$\mu\!\left(\bigcup_{n=1}^\infty A_n\right) = \sum_{n=1}^\infty \mu(A_n).$$

三元组 $(X, \mathcal{F}, \mu)$ 称为**测度空间**。如果 $X$ 能写成可数个有限测度集之并（$X = \bigcup_{n=1}^\infty X_n$ 且 $\mu(X_n) \lt \infty$），则称 $\mu$ 是 **$\sigma$-有限的**。

从两条公理立即推出测度的三条基本性质（非常常用）：

- **单调性**：若 $A \subseteq B$，则 $\mu(A) \le \mu(B)$（因 $B = A \sqcup (B\setminus A)$ 且 $\mu(B\setminus A)\ge 0$）。
- **可数次可加性**：对任意 $\{A_n\}\subseteq\mathcal{F}$，$\mu\!\left(\bigcup_{n=1}^\infty A_n\right) \le \sum_{n=1}^\infty \mu(A_n)$。证明只需不交化：令 $B_1 = A_1$，$B_n = A_n \setminus \bigcup_{k=1}^{n-1} A_k \subseteq A_n$，则 $\bigcup B_n = \bigcup A_n$ 且 $B_n$ 两两不交，故 $\mu(\bigcup A_n) = \sum \mu(B_n) \le \sum \mu(A_n)$。
- **自下连续性**：若 $A_1 \subseteq A_2 \subseteq \cdots$ 且 $A = \bigcup_{n=1}^\infty A_n$，则 $\mu(A) = \lim_{n\to\infty} \mu(A_n)$。证明：令 $B_1 = A_1$，$B_n = A_n\setminus A_{n-1}$，则 $A = \bigsqcup_{n=1}^\infty B_n$，故 $\mu(A) = \sum_{n=1}^\infty \mu(B_n) = \lim_{N\to\infty}\sum_{n=1}^N \mu(B_n) = \lim_{N\to\infty}\mu(A_N)$。
- **自上连续性**：若 $A_1 \supseteq A_2 \supseteq \cdots$ 且 **$\mu(A_1) \lt \infty$**，则 $\mu(\bigcap_{n=1}^\infty A_n) = \lim_{n\to\infty} \mu(A_n)$（对 $A_1 \setminus A_n$ 递增套用自下连续性即得）。

### 3.2 Lebesgue 测度与零测集

在 $\mathbb{R}$ 上，任意子集 $E$ 的 **Lebesgue 外测度**定义为用可数个开区间覆盖 $E$ 的总长度下确界：

$$m^*(E) = \inf\left\{\sum_{k=1}^\infty \lvert I_k\rvert \colon E \subseteq \bigcup_{k=1}^\infty I_k,\; I_k \text{ 为开区间}\right\}.$$

满足 **Carathéodory 条件**（对任意 $A\subseteq\mathbb{R}$，$m^*(A) = m^*(A\cap E) + m^*(A\cap E^c)$）的集合 $E$ 构成 Lebesgue $\sigma$-代数 $\mathcal{L}(\mathbb{R}) \supseteq \mathcal{B}(\mathbb{R})$，限制于其上的 $m$ 即为 **Lebesgue 测度**。它平移不变，且对区间 $[a,b]$ 给出 $m([a,b]) = b - a$。

测度为 $0$ 的集合称为**零测集（null set）**：

- 任何单点集 $\{x\}$ 都是零测集（可被 $(x-\varepsilon, x+\varepsilon)$ 覆盖，长度 $2\varepsilon\to 0$）。
- 由可数次可加性，任何可数集（如 $\mathbb{Q}$）都是零测集。
- 存在不可数的零测集（如标准三分 Cantor 集，每次去掉中间 $1/3$，剩下总长度 $(2/3)^n \to 0$）。

若某个性质仅在一个零测集外成立，我们称它**几乎处处（almost everywhere，简写 a.e.）**成立。

### 3.3 可测函数

设 $(X, \mathcal{F})$ 是可测空间。广义实值函数 $f\colon X \to [-\infty, +\infty]$ 称为**可测函数**，如果对每个 $a \in \mathbb{R}$，集合 $\{x \in X \colon f(x) \gt a\} \in \mathcal{F}$。复值函数 $f = u + iv$ 可测当且仅当其实部 $u$ 和虚部 $v$ 都可测。

可测函数构成一个极其稳定的"运算闭世界"：

- 若 $f, g$ 可测，则 $f+g$、$fg$、$cf$、$\lvert f\rvert$、$\max(f,g)$、$\min(f,g)$ 都可测；
- 若 $\{f_n\}$ 是一列可测函数，则 $\sup_n f_n$、$\inf_n f_n$、$\limsup_{n\to\infty} f_n$、$\liminf_{n\to\infty} f_n$ 都可测；
- 特别地，可测函数列的逐点极限（若存在）仍然可测——这直接修补了 Riemann 积分的致命短板。

---

## 4. Lebesgue 积分的构造

Lebesgue 积分分三步从最简单的积木搭起来。

### 第一步：简单函数

取值只有有限多个的非负可测函数称为**简单函数**，可写成标准形式

$$\phi(x) = \sum_{j=1}^m c_j\,\mathbf{1}_{E_j}(x), \qquad c_j \ge 0,\; E_j \in \mathcal{F} \text{ 两两不交}.$$

定义其积分为（约定 $0 \cdot \infty = 0$）

$$\int_X \phi\,\mathrm{d}\mu = \sum_{j=1}^m c_j\,\mu(E_j) \in [0, \infty].$$

容易验证，即便 $\phi$ 有多种线性组合表示，只要把参与的所有集合细分到两两不交的基本块，由有限可加性即可知积分值与表示方式无关（良定义），且满足正线性性与单调性。

### 第二步：非负可测函数

对任意可测函数 $f\colon X \to [0, \infty]$，定义其 Lebesgue 积分为所有不超过它的简单函数积分的上确界：

$$\boxed{\;\int_X f\,\mathrm{d}\mu = \sup\left\{\int_X \phi\,\mathrm{d}\mu \colon 0 \le \phi \le f,\;\phi \text{ 为简单函数}\right\} \in [0, \infty].\;}$$

为什么每个非负可测函数都能被简单函数递增逼近？我们可以写出一个**完全显式的二进制阶梯构造**：对每个 $n \ge 1$，把值域 $[0, n)$ 等分成 $n\cdot 2^n$ 个高度为 $2^{-n}$ 的小台阶，定义

$$\phi_n(x) = \sum_{k=0}^{n 2^n - 1} \frac{k}{2^n}\,\mathbf{1}_{\{k 2^{-n} \le f \lt (k+1) 2^{-n}\}}(x) + n\,\mathbf{1}_{\{f \ge n\}}(x).$$

显然每个 $\phi_n$ 都是非负简单函数（各集合由 $f$ 的可测性保证在 $\mathcal{F}$ 中）；因为把台阶再二等分只会让取下端点的值保持或增大，所以 $0 \le \phi_1 \le \phi_2 \le \cdots \le f$；而且对任意 $x$，若 $f(x) \lt \infty$，当 $n \gt f(x)$ 时 $0 \le f(x) - \phi_n(x) \lt 2^{-n}\to 0$，若 $f(x) = \infty$ 则 $\phi_n(x) = n \to \infty$。因此 $\phi_n(x) \uparrow f(x)$ 处处成立！

### 第三步：一般实值与复值可测函数

对实值可测函数 $f$，分解为正负部 $f = f^+ - f^-$，其中 $f^+ = \max(f, 0) \ge 0$，$f^- = \max(-f, 0) \ge 0$，且 $\lvert f\rvert = f^+ + f^-$。若 $\int_X \lvert f\rvert\,\mathrm{d}\mu \lt \infty$（即 $\int f^+\,\mathrm{d}\mu$ 与 $\int f^-\,\mathrm{d}\mu$ 均有限），称 $f$ **Lebesgue 可积**，并定义

$$\int_X f\,\mathrm{d}\mu = \int_X f^+\,\mathrm{d}\mu - \int_X f^-\,\mathrm{d}\mu.$$

对复值可测函数 $f = u + iv$，可积条件同样是 $\int_X \lvert f\rvert\,\mathrm{d}\mu \lt \infty$（等价于 $u, v$ 都可积），定义 $\int_X f\,\mathrm{d}\mu = \int_X u\,\mathrm{d}\mu + i\int_X v\,\mathrm{d}\mu$。记全体可积函数（按 a.e. 相等归类）为 $L^1(X, \mu)$。

> **注记**：在 Lebesgue 框架下，"可积"自动意味着"**绝对可积**"（$\int \lvert f\rvert\,\mathrm{d}\mu \lt \infty$）。例如广义 Riemann 积分 $\int_0^\infty \frac{\sin x}{x}\,\mathrm{d}x = \frac{\pi}{2}$ 收敛，但因为 $\int_0^\infty \frac{\lvert\sin x\rvert}{x}\,\mathrm{d}x = \infty$，函数 $\frac{\sin x}{x}$ 并不属于 $L^1([0,\infty))$。

| 对比维度 | Riemann 积分 | Lebesgue 积分 |
| --- | --- | --- |
| 剖分对象 | 定义域（横轴区间） | 值域（纵轴面额） |
| 适用空间 | 主要是 $\mathbb{R}^d$ 上有界区间 | 任意抽象测度空间 $(X, \mathcal{F}, \mu)$ |
| 可积函数类 | 几乎处处连续的有界函数 | 绝对可积的可测函数（含高度震荡函数） |
| 极限换序条件 | 需一致收敛（很强） | 单调收敛或有可积控制函数即可 |
| 与广义积分关系 | $\int_0^\infty \frac{\sin x}{x}\,\mathrm{d}x$ 存在 | $\frac{\sin x}{x} \notin L^1([0,\infty))$ |

若 $f$ 在 $[a,b]$ 上 Riemann 可积，则它必 Lebesgue 可积且两种积分值相等；反之则不然（如 Dirichlet 函数）。

---

## 5. 三大收敛定理

这是 Lebesgue 积分最核心的回报：告诉我们什么时候可以放心地把 $\lim$ 推进 $\int$ 里面。

### 5.1 单调收敛定理（MCT / Beppo Levi）

> **定理（MCT）**：设 $\{f_n\}_{n=1}^\infty$ 是 $(X, \mathcal{F}, \mu)$ 上的一列非负可测函数，满足 $0 \le f_1(x) \le f_2(x) \le \cdots$，且 $f_n(x) \uparrow f(x)$（对每个 $x \in X$）。则 $f$ 可测，且

$$\boxed{\;\lim_{n\to\infty} \int_X f_n\,\mathrm{d}\mu = \int_X f\,\mathrm{d}\mu.\;}$$

**证明**：因为 $f_n \le f_{n+1} \le f$，积分单调，所以极限 $L = \lim_{n\to\infty}\int_X f_n\,\mathrm{d}\mu$ 存在（可在 $[0,\infty]$ 中）且 $L \le \int_X f\,\mathrm{d}\mu$。

关键在证反向不等式 $\int_X f\,\mathrm{d}\mu \le L$。任取简单函数 $\phi$ 满足 $0 \le \phi \le f$，再任取常数 $c \in (0, 1)$。定义集合

$$E_n = \{x \in X \colon f_n(x) \ge c\,\phi(x)\}.$$

由于 $f_n$ 单调递增且 $c\,\phi \le \phi \le f$（注意当 $\phi(x) = 0$ 时 $f_n(x) \ge 0$ 显然成立；当 $\phi(x) \gt 0$ 时 $c\,\phi(x) \lt \phi(x) \le f(x) = \lim f_n(x)$，必有某个 $n$ 使 $f_n(x) \ge c\,\phi(x)$），故

$$E_1 \subseteq E_2 \subseteq \cdots \qquad \text{且} \qquad \bigcup_{n=1}^\infty E_n = X.$$

在 $E_n$ 上有 $f_n \ge c\,\phi$，于是

$$\int_X f_n\,\mathrm{d}\mu \ge \int_{E_n} f_n\,\mathrm{d}\mu \ge c \int_{E_n} \phi\,\mathrm{d}\mu.$$

把 $\phi$ 写成 $\sum_{j=1}^m c_j \mathbf{1}_{A_j}$，则 $\int_{E_n} \phi\,\mathrm{d}\mu = \sum_{j=1}^m c_j\,\mu(A_j \cap E_n)$。因为 $A_j \cap E_n \uparrow A_j$，由测度的**自下连续性**，$\mu(A_j \cap E_n) \to \mu(A_j)$，于是（约定 $0\cdot\infty = 0$）

$$\lim_{n\to\infty} \int_{E_n} \phi\,\mathrm{d}\mu = \int_X \phi\,\mathrm{d}\mu.$$

从而 $L \ge c \int_X \phi\,\mathrm{d}\mu$。先令 $c \to 1^-$ 得 $L \ge \int_X \phi\,\mathrm{d}\mu$；再对所有满足 $0 \le \phi \le f$ 的简单函数取上确界，即得 $L \ge \int_X f\,\mathrm{d}\mu$。证毕。

**直接推论（非负级数逐项积分）**：若 $u_k \ge 0$ 可测，对部分和 $f_n = \sum_{k=1}^n u_k$ 用 MCT 即得

$$\int_X \left(\sum_{k=1}^\infty u_k(x)\right)\mathrm{d}\mu(x) = \sum_{k=1}^\infty \int_X u_k(x)\,\mathrm{d}\mu(x).$$

（同时，这也立刻证明了一般非负可测函数积分的线性性 $\int(f+g) = \int f + \int g$：只需分别取简单函数 $\phi_n \uparrow f$ 和 $\psi_n \uparrow g$，对 $\phi_n + \psi_n \uparrow f+g$ 用 MCT！）

### 5.2 Fatou 引理

当非负函数列不单调时（如前面"高瘦尖峰" $g_n = n\,\mathbf{1}_{(0,1/n)}$），质量可能在极限过程中"逃走"或"压缩到零测集"，导致积分严格变小，但不会无中生有变大：

> **引理（Fatou）**：设 $\{f_n\}_{n=1}^\infty$ 是非负可测函数列，则

$$\boxed{\;\int_X \liminf_{n\to\infty} f_n\,\mathrm{d}\mu \le \liminf_{n\to\infty} \int_X f_n\,\mathrm{d}\mu.\;}$$

**证明**：对每个 $n \ge 1$，令 $h_n(x) = \inf_{k \ge n} f_k(x)$。则 $h_n$ 是非负可测函数，满足 $0 \le h_1 \le h_2 \le \cdots$，且按定义 $h_n(x) \uparrow \liminf_{k\to\infty} f_k(x)$。另外对任意 $k \ge n$ 都有 $h_n \le f_k$，故 $\int_X h_n\,\mathrm{d}\mu \le \inf_{k\ge n}\int_X f_k\,\mathrm{d}\mu$。由 MCT：

$$\int_X \liminf_{n\to\infty} f_n\,\mathrm{d}\mu = \lim_{n\to\infty}\int_X h_n\,\mathrm{d}\mu \le \lim_{n\to\infty}\inf_{k\ge n}\int_X f_k\,\mathrm{d}\mu = \liminf_{n\to\infty}\int_X f_n\,\mathrm{d}\mu.$$

证毕。（回头看 $g_n = n\,\mathbf{1}_{(0,1/n)}$：左边 $= 0$，右边 $= 1$，正好体现了严格不等号 $0 \lt 1$！）

### 5.3 控制收敛定理（DCT）

> **定理（DCT / Lebesgue）**：设 $\{f_n\}_{n=1}^\infty$ 是可测函数列（实或复值），满足 $f_n(x) \to f(x)$ 几乎处处成立。若存在一个非负**可积**函数 $g \in L^1(X,\mu)$（称为"控制函数"），使得对所有 $n$ 都有 $\lvert f_n(x)\rvert \le g(x)$ a.e.，则 $f \in L^1(X,\mu)$，且

$$\boxed{\;\lim_{n\to\infty} \int_X \lvert f_n - f\rvert\,\mathrm{d}\mu = 0, \qquad \text{从而} \qquad \lim_{n\to\infty} \int_X f_n\,\mathrm{d}\mu = \int_X f\,\mathrm{d}\mu.\;}$$

**证明**：把例外零测集（可数个零测集之并仍为零测）去掉后，可设处处收敛且 $\lvert f_n\rvert \le g$。取极限得 $\lvert f\rvert \le g$，故 $f \in L^1$。对非负函数列 $h_n = 2g - \lvert f_n - f\rvert \ge 0$（因为 $\lvert f_n - f\rvert \le \lvert f_n\rvert + \lvert f\rvert \le 2g$）应用 Fatou 引理：

$$\int_X 2g\,\mathrm{d}\mu = \int_X \liminf_{n\to\infty} (2g - \lvert f_n - f\rvert)\,\mathrm{d}\mu \le \liminf_{n\to\infty} \int_X (2g - \lvert f_n - f\rvert)\,\mathrm{d}\mu = \int_X 2g\,\mathrm{d}\mu - \limsup_{n\to\infty} \int_X \lvert f_n - f\rvert\,\mathrm{d}\mu.$$

由于 $\int_X 2g\,\mathrm{d}\mu \lt \infty$，两边放心减去这一有限数，得

$$\limsup_{n\to\infty} \int_X \lvert f_n - f\rvert\,\mathrm{d}\mu \le 0,$$

从而 $\lim_{n\to\infty} \int_X \lvert f_n - f\rvert\,\mathrm{d}\mu = 0$。最后由三角不等式 $\left\lvert \int f_n - \int f\right\rvert \le \int \lvert f_n - f\rvert \to 0$ 即得。证毕。

（若是实值情形，也可以直接对 $g + f_n \ge 0$ 和 $g - f_n \ge 0$ 分别套用 Fatou 引理，同样得到 $\int f \le \liminf \int f_n \le \limsup \int f_n \le \int f$。）

**典型应用**：求 $\lim_{n\to\infty} \int_0^\infty \frac{n\sin(x/n)}{x(1+x^2)}\,\mathrm{d}x$。被积函数逐点收敛到 $\frac{1}{1+x^2}$，且由 $\lvert\sin u\rvert \le \lvert u\rvert$ 有统一控制 $\left\lvert \frac{n\sin(x/n)}{x(1+x^2)}\right\rvert \le \frac{1}{1+x^2} \in L^1([0,\infty))$，由 DCT 立即得极限为 $\int_0^\infty \frac{\mathrm{d}x}{1+x^2} = \frac{\pi}{2}$！

---

## 6. Fubini–Tonelli 双重积分换序定理

在微积分里我们常把 $\iint f(x,y)\,\mathrm{d}x\,\mathrm{d}y$ 随意交换次序，但并非总是合法。设 $(X, \mathcal{F}, \mu)$ 与 $(Y, \mathcal{G}, \nu)$ 是两个 **$\sigma$-有限**测度空间，在 $X \times Y$ 上配备由可测矩形 $A\times B$（$A\in\mathcal{F}, B\in\mathcal{G}$）生成的乘积 $\sigma$-代数 $\mathcal{F}\otimes\mathcal{G}$ 与唯一满足 $(\mu\times\nu)(A\times B) = \mu(A)\nu(B)$ 的**乘积测度** $\mu\times\nu$。

> **定理（Tonelli，非负版）**：若 $f\colon X\times Y \to [0, \infty]$ 是 $\mathcal{F}\otimes\mathcal{G}$-可测的**非负**函数，则无需任何可积性检查，两个累次积分与二重积分永远相等（允许等于 $+\infty$）：

$$\int_{X\times Y} f\,\mathrm{d}(\mu\times\nu) = \int_X \left(\int_Y f(x,y)\,\mathrm{d}\nu(y)\right)\mathrm{d}\mu(x) = \int_Y \left(\int_X f(x,y)\,\mathrm{d}\mu(x)\right)\mathrm{d}\nu(y).$$

> **定理（Fubini，可积版）**：若 $f \in L^1(X\times Y, \mu\times\nu)$（实或复值），则几乎所有 $x$ 对应的切片 $y\mapsto f(x,y)$ 属于 $L^1(Y,\nu)$，且积分函数 $x\mapsto \int_Y f(x,y)\,\mathrm{d}\nu(y)$ 属于 $L^1(X,\mu)$，同样对 $y$ 对称成立，并且

$$\boxed{\;\int_{X\times Y} f\,\mathrm{d}(\mu\times\nu) = \int_X \left(\int_Y f(x,y)\,\mathrm{d}\nu(y)\right)\mathrm{d}\mu(x) = \int_Y \left(\int_X f(x,y)\,\mathrm{d}\mu(x)\right)\mathrm{d}\nu(y).\;}$$

**黄金工作流**：实战中永远是"**先 Tonelli，后 Fubini**"——想交换 $\iint f(x,y)\,\mathrm{d}x\,\mathrm{d}y$，先对非负的 $\lvert f(x,y)\rvert$ 用 Tonelli 算某个方便方向的累次积分；只要发现它有限，就证明了 $f \in L^1(X\times Y)$，于是可以放心地调用 Fubini 换序！

### 经典反例警告

考虑 $[0,1]^2$ 上的函数 $f(x,y) = \frac{x^2 - y^2}{(x^2 + y^2)^2}$。利用 $\frac{\partial}{\partial y}\!\left(\frac{y}{x^2+y^2}\right) = \frac{x^2 - y^2}{(x^2+y^2)^2}$，直接计算两个累次积分：

$$\int_0^1 \left(\int_0^1 \frac{x^2 - y^2}{(x^2+y^2)^2}\,\mathrm{d}y\right)\mathrm{d}x = \int_0^1 \frac{1}{1+x^2}\,\mathrm{d}x = \frac{\pi}{4}.$$

由于 $f(y,x) = -f(x,y)$，交换积分次序后结果反号：

$$\int_0^1 \left(\int_0^1 \frac{x^2 - y^2}{(x^2+y^2)^2}\,\mathrm{d}x\right)\mathrm{d}y = -\frac{\pi}{4} \neq \frac{\pi}{4}.$$

失败原因正是违反了绝对可积条件：在极坐标下 $\lvert f\rvert = \frac{\lvert\cos 2\theta\rvert}{r^2}$，而 $\int_0^1 \frac{1}{r^2}\cdot r\,\mathrm{d}r = \int_0^1 \frac{\mathrm{d}r}{r} = \infty$。

> **注记（与后续章节的接口）**：Fubini–Tonelli 定理是整套分析与数论工具链的"静音发动机"——[第 3 章](./03-integral-kernels-hilbert-schmidt.md)中积分算子的伴随核配对 $\langle Kf, g\rangle = \langle f, K^*g\rangle$、[第 4 章](./04-advanced-complex-analysis-tools.md)中 Mellin 变换与 Dirichlet 级数的换序、Poisson 求和以及[数论 07s 酉群对偶对与 Theta 提升跷跷板](../../number-theory/docs/07s-unitary-dual-pairs-theta-lifts-seesaw.md)中的双自守空间积分换序，全都建立在它之上。

---

## 7. $L^p$ 空间：Hölder、Minkowski 与完备性

设 $(X, \mathcal{F}, \mu)$ 为测度空间，$1 \le p \lt \infty$。定义 **$L^p(X, \mu)$** 为所有满足 $\int_X \lvert f\rvert^p\,\mathrm{d}\mu \lt \infty$ 的复值可测函数组成的空间（若 $f = g$ a.e.，则视为同一元素，严格说是商空间），并配备范数

$$\lVert f\rVert_p = \left(\int_X \lvert f(x)\rvert^p\,\mathrm{d}\mu(x)\right)^{1/p}.$$

对于 $p = \infty$，定义**本质上确界** $\lVert f\rVert_\infty = \inf\{M \ge 0 \colon \lvert f(x)\rvert \le M \text{ a.e.}\}$，$L^\infty(X,\mu) = \{f \colon \lVert f\rVert_\infty \lt \infty\}$。

两个指数 $p, q \in [1, \infty]$ 若满足 $\frac{1}{p} + \frac{1}{q} = 1$（约定 $1/\infty = 0$），称为**共轭指数**（如 $p=q=2$ 自共轭，$p=1$ 与 $q=\infty$ 共轭）。

### 7.1 Young 不等式与 Hölder 不等式

**Young 不等式**：设 $1 \lt p, q \lt \infty$ 且 $\frac{1}{p} + \frac{1}{q} = 1$。对任意 $a, b \ge 0$，有

$$ab \le \frac{a^p}{p} + \frac{b^q}{q}.$$

**证明**：若 $a=0$ 或 $b=0$ 显然。若 $a, b \gt 0$，因为对数函数 $\ln$ 是严格凹函数（二阶导 $-1/t^2 \lt 0$），由权重 $\frac{1}{p} + \frac{1}{q} = 1$ 的凹性不等式得

$$\ln\!\left(\frac{a^p}{p} + \frac{b^q}{q}\right) \ge \frac{1}{p}\ln(a^p) + \frac{1}{q}\ln(b^q) = \ln a + \ln b = \ln(ab).$$

两边取指数即得（等号成立当且仅当 $a^p = b^q$）。

> **定理（Hölder 不等式）**：设 $p, q \in [1,\infty]$ 为共轭指数，$f \in L^p(X,\mu)$，$g \in L^q(X,\mu)$，则 $fg \in L^1(X,\mu)$ 且

$$\boxed{\;\lVert fg\rVert_1 = \int_X \lvert f(x)g(x)\rvert\,\mathrm{d}\mu(x) \le \lVert f\rVert_p\,\lVert g\rVert_q.\;}$$

**证明**：$p=1, q=\infty$ 的情形直接由 $\lvert fg\rvert \le \lvert f\rvert \lVert g\rVert_\infty$ a.e. 积分得到。现设 $1 \lt p, q \lt \infty$。若 $\lVert f\rVert_p = 0$ 或 $\lVert g\rVert_q = 0$，则 $f=0$ a.e. 或 $g=0$ a.e.，不等式两边皆为 $0$。否则做归一化：在 Young 不等式中代入 $a = \frac{\lvert f(x)\rvert}{\lVert f\rVert_p}$ 与 $b = \frac{\lvert g(x)\rvert}{\lVert g\rVert_q}$，得

$$\frac{\lvert f(x)g(x)\rvert}{\lVert f\rVert_p\,\lVert g\rVert_q} \le \frac{\lvert f(x)\rvert^p}{p\,\lVert f\rVert_p^p} + \frac{\lvert g(x)\rvert^q}{q\,\lVert g\rVert_q^q}.$$

两边对 $X$ 积分，右端恰好等于 $\frac{1}{p} + \frac{1}{q} = 1$。乘回 $\lVert f\rVert_p\,\lVert g\rVert_q$ 即得证！（当 $p=q=2$ 时，这就是著名的 **Cauchy–Schwarz 不等式**。）

### 7.2 Minkowski 不等式（三角不等式）

> **定理（Minkowski 不等式）**：设 $1 \le p \le \infty$，$f, g \in L^p(X,\mu)$，则 $f+g \in L^p(X,\mu)$ 且

$$\lVert f + g\rVert_p \le \lVert f\rVert_p + \lVert g\rVert_p.$$

**证明**：$p=1$ 与 $p=\infty$ 直接由标量三角不等式得。设 $1 \lt p \lt \infty$，共轭指数 $q = \frac{p}{p-1}$（从而 $(p-1)q = p$）。首先由 $(u+v)^p \le 2^p(u^p+v^p)$ 可知 $f+g \in L^p$，因此 $\lVert f+g\rVert_p \lt \infty$。若 $\lVert f+g\rVert_p = 0$ 结论平凡；否则利用 $\lvert f+g\rvert^p = \lvert f+g\rvert\cdot\lvert f+g\rvert^{p-1} \le (\lvert f\rvert + \lvert g\rvert)\lvert f+g\rvert^{p-1}$，两边积分后对两项分别应用 Hölder 不等式：

$$\lVert f+g\rVert_p^p \le \int_X \lvert f\rvert\,\lvert f+g\rvert^{p-1}\,\mathrm{d}\mu + \int_X \lvert g\rvert\,\lvert f+g\rvert^{p-1}\,\mathrm{d}\mu \le (\lVert f\rVert_p + \lVert g\rVert_p)\,\lVert \lvert f+g\rvert^{p-1}\rVert_q.$$

注意到 $\lVert \lvert f+g\rvert^{p-1}\rVert_q = \left(\int_X \lvert f+g\rvert^{(p-1)q}\,\mathrm{d}\mu\right)^{1/q} = \left(\int_X \lvert f+g\rvert^p\,\mathrm{d}\mu\right)^{(p-1)/p} = \lVert f+g\rVert_p^{p-1}$。两边同时除以有限正数 $\lVert f+g\rVert_p^{p-1}$，即得 $\lVert f+g\rVert_p \le \lVert f\rVert_p + \lVert g\rVert_p$！证毕。

结合正齐次性 $\lVert cf\rVert_p = \lvert c\rvert\lVert f\rVert_p$ 与正定性（$\lVert f\rVert_p = 0 \iff f = 0$ a.e.），$\lVert\cdot\rVert_p$ 是 $L^p(X,\mu)$ 上的真正范数。

### 7.3 Riesz–Fischer 完备性定理

> **定理（Riesz–Fischer）**：对任意 $1 \le p \le \infty$，$L^p(X, \mu)$ 是**完备的**赋范线性空间（即 **Banach 空间**）：每个 Cauchy 列 $\{f_n\}$ 都在 $L^p$ 范数意义下收敛到某个 $f \in L^p(X,\mu)$。

**证明**（这里完整证明 $1 \le p \lt \infty$；$p=\infty$ 更简单，留作自检题）：

**第 1 步（挑出快速收敛子列）**：由于 $\{f_n\}$ 是 Cauchy 列，可归纳选取严格递增下标 $n_1 \lt n_2 \lt \cdots$，使得

$$\lVert f_{n_{k+1}} - f_{n_k}\rVert_p \le 2^{-k} \qquad (k = 1, 2, \dots).$$

**第 2 步（构造绝对控制级数并证有限）**：定义非负函数

$$g_K(x) = \lvert f_{n_1}(x)\rvert + \sum_{k=1}^K \lvert f_{n_{k+1}}(x) - f_{n_k}(x)\rvert, \qquad g(x) = \lim_{K\to\infty} g_K(x) \in [0, \infty].$$

由 Minkowski 不等式，$\lVert g_K\rVert_p \le \lVert f_{n_1}\rVert_p + \sum_{k=1}^K 2^{-k} \le \lVert f_{n_1}\rVert_p + 1$。由于 $g_K^p \uparrow g^p$，由 **MCT** 得

$$\int_X g(x)^p\,\mathrm{d}\mu(x) = \lim_{K\to\infty} \int_X g_K(x)^p\,\mathrm{d}\mu(x) \le (\lVert f_{n_1}\rVert_p + 1)^p \lt \infty.$$

因此 $g \in L^p$，从而 $g(x) \lt \infty$ **几乎处处**成立！

**第 3 步（得到候选极限函数 $f$）**：在 $g(x) \lt \infty$ 的点上，望远镜级数 $f_{n_1}(x) + \sum_{k=1}^\infty (f_{n_{k+1}}(x) - f_{n_k}(x))$ 绝对收敛，故子列 $\{f_{n_k}(x)\}$ 逐点收敛到一个有限值，记为 $f(x)$（在零测集 $\{g=\infty\}$ 上令 $f(x) = 0$）。则 $f$ 可测，且对每个 $k$ 有 $\lvert f_{n_k}\rvert \le g$ a.e.，取极限得 $\lvert f\rvert \le g$ a.e.，故 $f \in L^p$。

**第 4 步（证明 $L^p$ 范数收敛）**：对任意 $k$ 与任意 $m \ge k$，有 $\lVert f_{n_m} - f_{n_k}\rVert_p \le \sum_{j=k}^{m-1} 2^{-j} \le 2^{1-k}$。固定 $k$，令 $m\to\infty$ 并对非负函数列 $\lvert f_{n_m} - f_{n_k}\rvert^p \to \lvert f - f_{n_k}\rvert^p$ 应用 **Fatou 引理**：

$$\int_X \lvert f - f_{n_k}\rvert^p\,\mathrm{d}\mu \le \liminf_{m\to\infty} \int_X \lvert f_{n_m} - f_{n_k}\rvert^p\,\mathrm{d}\mu \le 2^{(1-k)p}.$$

故 $\lVert f - f_{n_k}\rVert_p \le 2^{1-k} \to 0$。最后由 $\{f_n\}$ 是 Cauchy 列与三角不等式 $\lVert f_n - f\rVert_p \le \lVert f_n - f_{n_k}\rVert_p + \lVert f_{n_k} - f\rVert_p$，知**整个序列** $\{f_n\}$ 在 $L^p$ 中收敛到 $f$！证毕。

（同时记下证明中附赠的宝石：**任何 $L^p$ 收敛列必有子列几乎处处收敛！**）

### 7.4 不同 $L^p$ 空间的包含关系

| 测度空间 | 包含关系（设 $1 \le p \lt r \le \infty$） | 直观原因 |
| --- | --- | --- |
| 有限测度空间（如 $[0,1]$） | $L^r \subseteq L^p$，且 $\lVert f\rVert_p \le \mu(X)^{\frac{1}{p}-\frac{1}{r}}\lVert f\rVert_r$ | 由 Hölder 不等式配常数 $1$ 得；有限区间上大 $p$ 更管束局部奇点 |
| 计数测度 $\ell^p(\mathbb{N})$ | $\ell^p \subseteq \ell^r$，且 $\lVert a\rVert_r \le \lVert a\rVert_p$ | 序列收敛到 $0$ 后，高次幂衰减更快 |
| 全实轴 $(\mathbb{R}, m)$ | 互不包含 | $x^{-1/2}\mathbf{1}_{(0,1)} \in L^1\setminus L^2$；$(1+x)^{-1}\mathbf{1}_{(0,\infty)} \in L^2\setminus L^1$ |

---

## 8. 小结

- Lebesgue 积分通过划分值域与引入可数可加测度，把 Dirichlet 这类高度震荡函数纳入可积范围，并让可测函数类在逐点极限下封闭。
- 三大收敛定理是环环相扣的一条链：**MCT**（自下连续性推出） $\to$ **Fatou 引理**（下确界套 MCT） $\to$ **DCT**（$2g - \lvert f_n - f\rvert$ 套 Fatou）。
- **Fubini–Tonelli** 的实用口诀：先用 Tonelli 检验 $\lvert f\rvert$ 的累次积分是否有限，再放心用 Fubini 交换积分顺序。
- **Hölder** 与 **Minkowski** 确立了 $L^p$ 的范数结构，**Riesz–Fischer** 确立了完备性；其中 $p=2$ 的 $L^2$ 空间将是我们下一章的主角——[Hilbert 空间](./02-hilbert-spaces-spectral-theory.md)。

---

## 自检问题

**1.** 在 $[0,1]$ 上定义 $f_n(x) = \frac{n x}{1 + n^2 x^2}$。判断 $\lim_{n\to\infty} \int_0^1 f_n(x)\,\mathrm{d}x$ 能否直接用控制收敛定理计算？请同时用直接积分验证结果。

<details markdown="1"><summary>点击显示答案</summary>

先看逐点极限：$x=0$ 时 $f_n(0)=0$；$x \in (0,1]$ 时 $f_n(x) \sim \frac{1}{nx} \to 0$。因此 $f_n \to 0$ 处处成立。

再看控制函数：由均值不等式 $1 + n^2 x^2 \ge 2nx$，有 $0 \le f_n(x) \le \frac{1}{2}$ 对所有 $n$ 和所有 $x\in[0,1]$ 统一成立！在**有限测度**区间 $[0,1]$ 上常数函数 $g(x) = \frac{1}{2}$ 是可积的（$\int_0^1 \frac{1}{2}\,\mathrm{d}x = \frac{1}{2} \lt \infty$）。因此可以直接应用 DCT，得到

$$\lim_{n\to\infty} \int_0^1 f_n(x)\,\mathrm{d}x = \int_0^1 0\,\mathrm{d}x = 0.$$

直接积分验证：作代换 $u = 1 + n^2 x^2$（$\mathrm{d}u = 2n^2 x\,\mathrm{d}x$），

$$\int_0^1 \frac{nx}{1+n^2x^2}\,\mathrm{d}x = \frac{1}{2n}\int_1^{1+n^2} \frac{\mathrm{d}u}{u} = \frac{\ln(1+n^2)}{2n} \xrightarrow{n\to\infty} 0.$$

与 DCT 结论完全一致。（注意：若换成无界区间 $[0,\infty)$，常数 $1/2$ 不可积，而实际积分 $\lim_{n\to\infty}\int_0^\infty f_n = \infty$。）

</details>

**2.** 举一个具体例子说明 Fatou 引理中的严格不等号可以成立，并且说明为什么它不违反 DCT。

<details markdown="1"><summary>点击显示答案</summary>

取 $([0,1], m)$ 上的函数列 $f_n(x) = n\,\mathbf{1}_{(0,\, 1/n)}(x)$（或者取 $(\mathbb{R}, m)$ 上的滑动方块 $f_n(x) = \mathbf{1}_{[n,\, n+1]}(x)$）。

以滑动方块为例：每个 $f_n \ge 0$ 可测，对任意固定 $x\in\mathbb{R}$，当 $n \gt x$ 时 $f_n(x) = 0$，所以 $\liminf_{n\to\infty} f_n(x) = 0$ 处处成立。于是

$$\int_{\mathbb{R}} \liminf_{n\to\infty} f_n(x)\,\mathrm{d}x = 0 \lt 1 = \liminf_{n\to\infty} \int_{\mathbb{R}} f_n(x)\,\mathrm{d}x.$$

不违反 DCT 的原因在于不存在可积控制函数：任何满足 $g(x) \ge f_n(x)$（对所有 $n$）的非负函数都必须在每个区间 $[n, n+1]$ 上满足 $g(x) \ge 1$，从而 $\int_{\mathbb{R}} g(x)\,\mathrm{d}x \ge \sum_{n=1}^\infty 1 = \infty$。

</details>

**3.** 利用 Tonelli 定理与 Fubini 定理证明：对任意 $s \gt 0$，双曲积分关系 $\int_0^\infty \frac{x}{e^x - 1}\,\mathrm{d}x = \sum_{n=1}^\infty \frac{1}{n^2}$ 严格成立（假设已知 $\sum_{n=1}^\infty \frac{1}{n^2} = \frac{\pi^2}{6}$）。

<details markdown="1"><summary>点击显示答案</summary>

对每个 $x \gt 0$，因为 $0 \lt e^{-x} \lt 1$，几何级数展开给出

$$\frac{x}{e^x - 1} = \frac{x e^{-x}}{1 - e^{-x}} = \sum_{n=1}^\infty x e^{-nx}.$$

考虑乘积空间 $(0,\infty) \times \mathbb{N}$（配备 Lebesgue 测度与计数测度）上的函数 $F(x, n) = x e^{-nx}$。由于 $F(x,n) \gt 0$ **处处非负**，无需事先检查可积性即可直接应用 **Tonelli 定理**（这里退化为非负级数逐项积分）：

$$\int_0^\infty \frac{x}{e^x - 1}\,\mathrm{d}x = \int_0^\infty \left(\sum_{n=1}^\infty x e^{-nx}\right)\mathrm{d}x = \sum_{n=1}^\infty \int_0^\infty x e^{-nx}\,\mathrm{d}x.$$

对每一项作代换 $u = nx$（$\mathrm{d}x = \mathrm{d}u/n$），由分部积分 $\int_0^\infty u e^{-u}\,\mathrm{d}u = \Gamma(2) = 1$ 得

$$\int_0^\infty x e^{-nx}\,\mathrm{d}x = \frac{1}{n^2}\int_0^\infty u e^{-u}\,\mathrm{d}u = \frac{1}{n^2}.$$

求和即得 $\int_0^\infty \frac{x}{e^x - 1}\,\mathrm{d}x = \sum_{n=1}^\infty \frac{1}{n^2} = \frac{\pi^2}{6}$。（推广到 $x^{s-1}/(e^x-1)$ 就得到著名的 $\Gamma(s)\zeta(s) = \int_0^\infty \frac{x^{s-1}}{e^x-1}\,\mathrm{d}x$，正是 [第 4 章](./04-advanced-complex-analysis-tools.md) Mellin 变换的经典范例！）

</details>

**4.** 证明：若 $\mu(X) \lt \infty$ 且 $1 \le p \lt r \lt \infty$，则 $L^r(X,\mu) \subseteq L^p(X,\mu)$，并推导定量不等式 $\lVert f\rVert_p \le \mu(X)^{\frac{1}{p}-\frac{1}{r}}\lVert f\rVert_r$。

<details markdown="1"><summary>点击显示答案</summary>

设 $f \in L^r(X,\mu)$。令指数 $\alpha = \frac{r}{p} \gt 1$，其共轭指数 $\beta = \frac{\alpha}{\alpha - 1} = \frac{r}{r - p}$。对函数 $\lvert f\rvert^p$ 与常数函数 $1$ 应用 Hölder 不等式：

$$\int_X \lvert f\rvert^p \cdot 1\,\mathrm{d}\mu \le \left(\int_X (\lvert f\rvert^p)^{r/p}\,\mathrm{d}\mu\right)^{p/r} \left(\int_X 1^{r/(r-p)}\,\mathrm{d}\mu\right)^{(r-p)/r} = \left(\int_X \lvert f\rvert^r\,\mathrm{d}\mu\right)^{p/r} \mu(X)^{1 - p/r}.$$

因为右边有限（$\mu(X) \lt \infty$ 且 $f\in L^r$），故 $f \in L^p(X,\mu)$。两边同时取 $1/p$ 次幂即得

$$\lVert f\rVert_p \le \lVert f\rVert_r\,\mu(X)^{\frac{1}{p}-\frac{1}{r}}.$$

</details>

**5.** 补全 Riesz–Fischer 定理在 $p = \infty$ 时的证明：$L^\infty(X,\mu)$ 是完备的。

<details markdown="1"><summary>点击显示答案</summary>

设 $\{f_n\}$ 是 $L^\infty(X,\mu)$ 中的 Cauchy 列。对每个正整数 $k$，定义例外零测集：

- $A_n = \{x \colon \lvert f_n(x)\rvert \gt \lVert f_n\rVert_\infty\}$，有 $\mu(A_n) = 0$；
- $B_{m,n} = \{x \colon \lvert f_m(x) - f_n(x)\rvert \gt \lVert f_m - f_n\rVert_\infty\}$，有 $\mu(B_{m,n}) = 0$。

令 $E = \left(\bigcup_{n=1}^\infty A_n\right) \cup \left(\bigcup_{m,n=1}^\infty B_{m,n}\right)$。因为是**可数个**零测集之并，由可数次可加性得 $\mu(E) = 0$！

在好集合 $X \setminus E$ 上，对所有 $m, n$ 都有 $\lvert f_m(x) - f_n(x)\rvert \le \lVert f_m - f_n\rVert_\infty$。因为 $\{f_n\}$ 是 $L^\infty$ 中的 Cauchy 列，对任意 $\varepsilon \gt 0$ 存在 $N$ 使当 $m, n \ge N$ 时 $\lVert f_m - f_n\rVert_\infty \lt \varepsilon$，从而 $\{f_n(x)\}$ 在 $X\setminus E$ 上**一致 Cauchy**。

由 $\mathbb{C}$ 的完备性，存在可测函数 $f$（在 $E$ 上定义为 $0$）使 $f_n(x) \to f(x)$ 在 $X\setminus E$ 上一致成立。在 $\lvert f_m(x) - f_n(x)\rvert \le \varepsilon$ 中固定 $n \ge N$ 并令 $m\to\infty$，得在 $X\setminus E$ 上处处有 $\lvert f(x) - f_n(x)\rvert \le \varepsilon$，即 $\lVert f - f_n\rVert_\infty \le \varepsilon$。同时 $\lvert f\rvert \le \lvert f_N\rvert + \varepsilon$ a.e. 保证了 $f \in L^\infty(X,\mu)$。故 $f_n \to f$ 于 $L^\infty$。证毕。

</details>

---

## 参考

- E. M. Stein & R. Shakarchi, *Real Analysis: Measure Theory, Integration, and Hilbert Spaces*（Princeton Lectures in Analysis III）, Ch. 1–2（Lebesgue 测度与积分、收敛定理、Fubini–Tonelli）与 Ch. 4（$L^p$ 空间与完备性）
- G. B. Folland, *Real Analysis: Modern Techniques and Their Applications*, Ch. 1–2 & Ch. 6
- W. Rudin, *Real and Complex Analysis*, Ch. 1–3 & Ch. 8
