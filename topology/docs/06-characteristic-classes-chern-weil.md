# 示性类：Chern 类、Euler 类与 Chern–Weil 理论

> **路线图位置**：拓扑学 · 第 6 章
> **前置知识**：[第 3 章 同调与上同调入门](./03-homology-and-cohomology.md)、[第 5 章 纤维丛、主丛、联络与规范场几何](./05-fiber-bundles-connections-gauge.md)、[广义相对论第 4 章 微分形式与积分](../../general-relativity/docs/04-differential-forms-and-integration.md)。
> **学习目标**：理解示性类如何用上同调类测量向量丛的全局扭曲；**完整掌握 Chern–Weil 定理的证明**（为何 $P(\frac{i}{2\pi}F)$ 的上同调类不依赖联络选取，并诞生 Chern–Simons 形式）；熟练使用全 Chern 类 $c(E)$、Chern 特征 $\operatorname{ch}(E)$ 与分裂原理；**亲手算出 $\mathbb{CP}^n$ 的全 Chern 类 $c(T\mathbb{CP}^n) = (1+H)^{n+1}$** 并预告五次 Calabi–Yau 超曲面的 $c_1 = 0$；掌握 Euler 类、Gauss–Bonnet–Chern 定理、瞬子数 $c_2 \in \mathbb{Z}$ 以及 Atiyah–Singer 指标定理直觉。

---

## 1. 一句话总结

**示性类（characteristic classes）是把一个“全局打结的向量丛”翻译成底流形上同调环中可计算多项式的机器：Chern–Weil 理论用微分几何里的曲率 $F$ 写下闭形式 $\det\!\big(I + \frac{i}{2\pi}F\big)$，却奇迹般地与联络选取完全无关，成为纯粹的拓扑不变量——它既是瞬子数、磁单极子荷与反常消除的根源，也是 Calabi–Yau 流形定义 $c_1(X) = 0$ 的数学起点！**

---

## 2. 什么是示性类？公理化视角

给定底流形 $M$ 上的秩 $k$ 复向量丛 $E \to M$，我们想给它分配一组偶次上同调类 $c_j(E) \in H^{2j}(M, \mathbb{Z})$（$j = 0, 1, \dots, k$），组成**全 Chern 类（total Chern class）**：

$$c(E) := 1 + c_1(E) + c_2(E) + \cdots + c_k(E) \in H^{\mathrm{even}}(M, \mathbb{Z}).$$

由 Grothendieck–Hirzebruch 公理化定理，**Chern 类是被以下四条公理唯一决定的**：
1. **平凡丛**：若 $E$ 平凡，则 $c(E) = 1$（即所有 $c_j(E) = 0$，$j \ge 1$）；
2. **自然性（拉回兼容）**：对任意连续映射 $f\colon N \to M$，有 $c(f^* E) = f^* c(E)$；
3. **Whitney 乘积公式**：对直和丛 $E \oplus F$，有 **$c(E \oplus F) = c(E) \smile c(F)$**！（例如 $c_1(E\oplus F) = c_1(E) + c_1(F)$，$c_2(E\oplus F) = c_2(E) + c_1(E)c_1(F) + c_2(F)$！）；
4. **归一化**：对于 $\mathbb{CP}^1$ 上的超平面线丛 $\mathcal{O}(1)$，有 $\int_{\mathbb{CP}^1} c_1(\mathcal{O}(1)) = +1$！（从而记 $H := c_1(\mathcal{O}(1)) \in H^2(\mathbb{CP}^n, \mathbb{Z})$ 是生成元，一般线丛满足 $c_1(\mathcal{O}(m)) = m H$！）

（如果存在短正合列 $0 \to E' \to E \to E'' \to 0$，由于光滑复向量丛的短正合列总能借 Hermitian 度规分裂为 $E \cong E'\oplus E''$，Whitney 乘积公式照样适用：**$c(E) = c(E')\, c(E'')$**！）

---

## 3. Chern–Weil 理论：曲率怎么就变成了拓扑？

公理告诉我们 Chern 类存在唯一；**Chern–Weil 理论**则直接给出了它的显式微积分公式！

设 $P$ 是 Lie 群 $G$（如 $\mathrm{U}(k)$）上的主丛，其 Lie 代数 $\mathfrak{g}$ 上取定一个**$\operatorname{Ad}$-不变齐次 $r$ 次多项式** $Q\colon \mathfrak{g} \to \mathbb{C}$（即满足 $Q(g X g^{-1}) = Q(X)$，最典型的例子就是特征多项式的系数：$\det(I + tX)$！）。

在底流形 $M$ 上任选一个联络 $A$ 及其曲率 2-形式 $F = \mathrm{d}A + A\wedge A$。由于 $F$ 是 $\mathfrak{g}$-值 2-形式（偶次形式彼此对易！），把 $F$ 代入 $Q$ 得到一个全局良定的 $2r$-形式 $Q(F) \in \Omega^{2r}(M, \mathbb{C})$（良定性来自规范变换 $F \mapsto g^{-1}Fg$ 与 $Q$ 的 $\operatorname{Ad}$-不变性！）。

### 3.1 Chern–Weil 核心定理的完整证明

**定理（Chern–Weil）**：
1. **$Q(F)$ 是闭形式**：$\mathrm{d}\big(Q(F)\big) = 0$；
2. **上同调类完全不依赖联络 $A$**：对任意两个联络 $A_0, A_1$，差值 $Q(F_1) - Q(F_0) = \mathrm{d}\,T(A_1, A_0)$ 是**精确形式**！

**完整证明（极度优美！）**：记 $Q(X_1, \dots, X_r)$ 为 $Q$ 极化后的对称 $r$-线性函数（故 $Q(X) = Q(X,\dots,X)$）。对 $\operatorname{Ad}$-不变性沿 $g(s) = e^{sY}$ 求导得无穷小不变性：

$$\sum_{j=1}^r Q(X_1, \dots, [Y, X_j], \dots, X_r) = 0.$$

1. **证闭性 $\mathrm{d}(Q(F)) = 0$**：由导数链式法则与第二 Bianchi 恒等式 $\mathrm{D}F = \mathrm{d}F + [A, F] = 0$（[第 5 章](./05-fiber-bundles-connections-gauge.md)）：

$$\mathrm{d}\big(Q(F, \dots, F)\big) = \sum_{j=1}^r Q(F, \dots, \mathrm{d}F, \dots, F) = -\sum_{j=1}^r Q(F, \dots, [A, F], \dots, F) = 0!$$

（最后一步直接调用了无穷小不变性，令 $Y = A$！）

2. **证与联络无关（并造出 Chern–Simons 形式！）**：由于任意两个联络之差 $\alpha := A_1 - A_0 \in \Omega^1(M, \operatorname{ad} P)$ 是**全球张量 1-形式**，在两者之间连一条直线 $A_t := A_0 + t\alpha$（$t\in[0,1]$）！算曲率对 $t$ 的导数：

$$\frac{\mathrm{d}}{\mathrm{d}t} F_t = \mathrm{d}\alpha + A_t\wedge\alpha + \alpha\wedge A_t = \mathrm{D}_t \alpha!$$

对 $Q(F_t)$ 求导，利用 Bianchi 恒等式 $\mathrm{D}_t F_t = 0$ 与无穷小不变性，把 $\mathrm{D}_t$ **整体提到最外面**：

$$\frac{\mathrm{d}}{\mathrm{d}t} Q(F_t) = r\, Q(\mathrm{D}_t \alpha, F_t, \dots, F_t) = r\,\mathrm{d}\Big(Q(\alpha, F_t, \dots, F_t)\Big)!$$

对 $t$ 从 $0$ 积分到 $1$，**一举证毕**：

$$\boxed{\;Q(F_1) - Q(F_0) = \mathrm{d}\!\left(r \int_0^1 Q(A_1 - A_0,\, F_t, \dots, F_t)\,\mathrm{d}t\right) =: \mathrm{d}\, T(A_1, A_0).\;}$$

（**顺带收获物理学大明星——Chern–Simons 形式！** 特别取局部平凡化 $A_0 = 0, A_1 = A$ 与 $Q(X) = \operatorname{Tr}(X^2)$，立刻算出著名的 **3 维 Chern–Simons 形式**：

$$\operatorname{Tr}(F\wedge F) = \mathrm{d}\left[\operatorname{Tr}\!\left(A\wedge\mathrm{d}A + \frac{2}{3} A\wedge A\wedge A\right)\right] =: \mathrm{d}\,\omega_{\mathrm{CS}}(A)!$$

它在三维拓扑量子场论、分数量子霍尔效应与弦论 Green–Schwarz 反常消除中大显身手！）

---

## 4. 全 Chern 类、Chern 特征与分裂原理

对于秩 $k$ 复向量丛 $E$（配备 Hermitian 联络，曲率 $F \in \Omega^2(M, \mathfrak{u}(k))$ 为反厄米矩阵），取不变多项式 $Q(X) = \det\!\left(I + \frac{i}{2\pi}X\right)$（注意乘上 $i$ 把反厄米矩阵变成厄米矩阵，特征值全为实数！）：

$$\boxed{\;c(E) := \left[\det\!\left(I + \frac{i}{2\pi} F\right)\right] = 1 + c_1(E) + c_2(E) + \cdots + c_k(E) \in H^{\mathrm{even}}(M, \mathbb{R}).\;}$$

展开前两项（利用 $\det(I + M) = 1 + \operatorname{Tr}(M) + \frac{1}{2}\big((\operatorname{Tr}M)^2 - \operatorname{Tr}(M^2)\big) + \cdots$）：

$$c_1(E) = \left[\frac{i}{2\pi}\,\operatorname{Tr}(F)\right], \qquad c_2(E) = \left[\frac{1}{8\pi^2}\Big(\operatorname{Tr}(F\wedge F) - \operatorname{Tr}(F)\wedge\operatorname{Tr}(F)\Big)\right].$$

（特别地，对 $\mathrm{SU}(k)$ 规范场，$\operatorname{Tr}(F) = 0$，故 **$c_1(E) = 0$**，且 $c_2(E) = \left[\frac{1}{8\pi^2}\operatorname{Tr}(F\wedge F)\right]$。因反厄米矩阵 $F = i F^a T^a$ 满足 $\operatorname{Tr}(F\wedge F) = -\frac{1}{2} F^a\wedge F^a$，故瞬子整数为 $\int_{S^4} c_2(E) = \frac{1}{8\pi^2}\int_{S^4}\operatorname{Tr}(F\wedge F) \in \mathbb{Z}$；物理文献若写成 $k = -\frac{1}{8\pi^2}\int\operatorname{Tr}(F\wedge F)$，仅对应于选择反定向/手性约定。）

### 4.1 分裂原理（Splitting Principle）：把所有示性类变成小学生代数！

**分裂原理**告诉我们：在推导任何示性类恒等式时，都可以假装任意秩 $k$ 复向量丛 $E$ 恰好分裂成 $k$ 条线丛之直和 $E = L_1 \oplus \cdots \oplus L_k$！（形式上总能拉回到一个旗流形使它真分裂，且上同调拉回是单射！）

记各线丛的第一 Chern 类 $x_j := c_1(L_j)$（称为 **Chern 根 / Chern roots**）。于是：
- **全 Chern 类**就是初等对称多项式：

$$c(E) = \prod_{j=1}^k (1 + x_j) \implies c_1 = \sum x_j,\quad c_2 = \sum_{i\lt j} x_i x_j,\quad c_k = x_1\cdots x_k;$$

- **Chern 特征（Chern character）** $\operatorname{ch}(E)$：

$$\boxed{\;\operatorname{ch}(E) := \left[\operatorname{Tr}\exp\!\left(\frac{i}{2\pi}F\right)\right] = \sum_{j=1}^k e^{x_j} = k + c_1(E) + \frac{1}{2}\big(c_1^2 - 2c_2\big) + \cdots.\;}$$

它的魔力在于把 Whitney 直和变加法、张量积变乘法：**$\operatorname{ch}(E\oplus F) = \operatorname{ch}(E)+\operatorname{ch}(F)$，$\operatorname{ch}(E\otimes F) = \operatorname{ch}(E)\operatorname{ch}(F)$**！（因此 $\operatorname{ch}$ 是 $K$-理论到上同调环的环同态，**D-膜的 Ramond–Ramond 荷正是用 $\operatorname{ch}$ 度量的**！）

- **Todd 类 $\operatorname{Td}(E)$**：

$$\operatorname{Td}(E) := \prod_{j=1}^k \frac{x_j}{1 - e^{-x_j}} = 1 + \frac{1}{2}c_1 + \frac{1}{12}(c_1^2 + c_2) + \frac{1}{24}c_1 c_2 + \cdots.$$

### 4.2 核心算例：$\mathbb{CP}^n$ 的全 Chern 类与 Calabi–Yau 预告

射影空间 $\mathbb{CP}^n$ 的切丛嵌入著名的 **Euler 正合列**：

$$0 \longrightarrow \mathcal{O} \longrightarrow \mathcal{O}(1)^{\oplus(n+1)} \longrightarrow T\mathbb{CP}^n \longrightarrow 0.$$

（几何直觉：$(n+1)$ 个全局齐次坐标矢量场 $\sum Z_j \partial/\partial Z_j$ 投影到 $\mathbb{CP}^n$ 切空间时，恰好被唯一的欧拉径向矢量场 $\mathcal{O}$ 湮灭！）

套用 Whitney 乘积公式 $c(\mathcal{O})\, c(T\mathbb{CP}^n) = c(\mathcal{O}(1))^{n+1}$，因 $c(\mathcal{O}) = 1$ 且 $c(\mathcal{O}(1)) = 1 + H$，**一行算出**：

$$\boxed{\;c(T\mathbb{CP}^n) = (1 + H)^{n+1} = \sum_{k=0}^n \binom{n+1}{k} H^k!}$$

**逐项验算拓扑欧拉示性数 $\chi(\mathbb{CP}^n) = \int_{\mathbb{CP}^n} c_n(T\mathbb{CP}^n)$**（利用 $\int_{\mathbb{CP}^n} H^n = 1$）：
- $n = 1$（$\mathbb{CP}^1 \cong S^2$）：$c_1 = 2H \implies \chi(S^2) = 2$！
- $n = 2$（$\mathbb{CP}^2$）：$c_1 = 3H,\; c_2 = 3H^2 \implies \chi(\mathbb{CP}^2) = 3$！
- 一般 $n$：$\chi(\mathbb{CP}^n) = \binom{n+1}{n} = n + 1$！（与 $\mathbb{CP}^n$ 的偶维胞腔分解 $b_{2k}=1$ 完美吻合！）

**惊鸿一瞥——Calabi–Yau 条件的诞生！** 取 $\mathbb{CP}^n$ 中一个光滑 $d$ 次超曲面 $X = \{F(Z_0,\dots,Z_n) = 0\}$，其法丛为 $N_{X/\mathbb{CP}^n} \cong \mathcal{O}(d)\rvert_X$。由正合列 $0 \to TX \to T\mathbb{CP}^n\rvert_X \to \mathcal{O}(d)\rvert_X \to 0$，立即得到**伴随公式（adjunction formula）**：

$$c(TX) = \frac{(1 + H)^{n+1}}{1 + dH} = 1 + (n + 1 - d) H + \cdots \implies c_1(TX) = (n + 1 - d)\, H!$$

只要取 **$d = n + 1$**，**$c_1(TX) = 0$**！
- $n = 2, d = 3$：$\mathbb{CP}^2[3]$（平面三次曲线 = **椭圆曲线** $T^2$！）；
- $n = 3, d = 4$：$\mathbb{CP}^3[4]$（**K3 曲面**！）；
- $n = 4, d = 5$：$\mathbb{CP}^4[5]$（**五次 Calabi–Yau 三维流形**——弦论紧化最经典的舞台，见[代数几何第 11 章](../../algebraic-geometry/docs/11-calabi-yau-manifolds-mirror-symmetry.md)！）。

---

## 5. Euler 类、Gauss–Bonnet–Chern 与 Atiyah–Singer 指标定理

对于实定向秩 $2m$ 向量丛（配备 $\mathrm{SO}(2m)$ 联络，曲率 $F$ 为反对称实矩阵），除了由 $c_k(E\otimes\mathbb{C})$ 给出的 **Pontryagin 类** $p_k(E) := (-1)^k c_{2k}(E\otimes\mathbb{C}) \in H^{4k}(M,\mathbb{Z})$ 外，还有一个只在偶维实丛出现的精妙示性类——**Euler 类 $e(E) \in H^{2m}(M, \mathbb{Z})$**：

$$e(E) := \left[\mathrm{Pf}\!\left(\frac{-F}{2\pi}\right)\right]$$

（其中 $\mathrm{Pf}$ 是反对称矩阵的 **Pfaffian**，满足 $\mathrm{Pf}(A)^2 = \det A$，故 $e(E)^2 = p_m(E)$！）。对复丛 $E$ 忘掉复结构看作实偶维丛时，**最高阶 Chern 类恰好等于 Euler 类**：$e(E_{\mathbb{R}}) = c_k(E)$！

### 5.1 Gauss–Bonnet–Chern 定理

将 Euler 类用于紧定向 $2m$ 维黎曼流形的切丛 $TM$，得到经典 Gauss–Bonnet 公式在任意偶维的宏伟推广：

$$\boxed{\;\int_M e(TM) = \chi(M)!}$$

（验算 2 维曲面：$F = \begin{pmatrix} 0 & K\,\mathrm{d}A \\ -K\,\mathrm{d}A & 0 \end{pmatrix}$，$\mathrm{Pf}(-F/2\pi) = \frac{K}{2\pi}\mathrm{d}A$（依符号约定），积分即 $\frac{1}{2\pi}\int_M K\,\mathrm{d}A = \chi(M) = 2 - 2g$！）

### 5.2 Atiyah–Singer 指标定理与物理学接口

把所有示性类推向巅峰的是 20 世纪最伟大的定理之一——**Atiyah–Singer 指标定理（1963）**：对于紧流形上耦合规范丛 $E$ 的椭圆算子（如 Dirac 算子 $\slashed{D}_E$ 或 $\bar\partial + \bar\partial^*$），其**解析指标**（零模个数之差：左手费米子减右手费米子！）精确等于纯粹拓扑示性类的积分：

- **Hirzebruch–Riemann–Roch 定理**（$\bar\partial$ 算子）：

$$\chi(X, E) = \sum_{q=0}^n (-1)^q \dim H^q(X, E) = \int_X \operatorname{ch}(E)\,\operatorname{Td}(TX);$$

- **Dirac 算子指标定理**（$\mathrm{Spin}$ 流形，偶维）：

$$\operatorname{ind}(\slashed{D}_E) = n_+ - n_- = \int_M \operatorname{ch}(E)\,\widehat{A}(TM)!$$

（在 4 维紧流形 $S^4$ 上，$\widehat{A} = 1 - \frac{1}{24}p_1$，且 $\operatorname{ch}(E) = r + c_1 + \frac{1}{2}c_1^2 - c_2$；对 $\mathrm{SU}(2)$ 瞬子丛积分，立刻得出零模净数 $n_+ - n_- = -c_2(E) = -k$——这正是 QCD 手性反常、Fujikawa 路径积分与弦论里 **Green–Schwarz 反常消除**的共同数学心脏！）

---

## 小结

- **示性类公理**：全 Chern 类 $c(E) = \sum c_j(E)$ 唯一由平凡性、自然性、Whitney 乘积 $c(E\oplus F)=c(E)c(F)$ 与 $\int_{\mathbb{CP}^1} c_1(\mathcal{O}(1))=1$ 确定。
- **Chern–Weil 定理**：对任意 $\operatorname{Ad}$-不变多项式 $Q$，$Q(F)$ 闭且其上同调类与联络选取无关，证明直接吐出 **Chern–Simons 形式** $T(A_1, A_0)$。
- **分裂原理与经典计算**：$\operatorname{ch}(E) = \sum e^{x_j}$ 将直和变加法、张量积变乘法；由 Euler 序列一行算出 $c(T\mathbb{CP}^n) = (1+H)^{n+1}$，并经伴随公式立刻看到 $d=n+1$ 超曲面的 **$c_1 = 0$（Calabi–Yau 条件！）**。
- **物理接口**：Dirac 磁单极子整数即 $\int_{S^2} c_1$；BPST 瞬子数即 $\int_{S^4} c_2$；$\int_M e(TM)=\chi(M)$；Atiyah–Singer 指标定理把费米子手性反常、Riemann–Roch 与 D-膜荷统一进示性类积分。

---

## 自检问题

1. **用 Chern 根与分裂原理完整验证：(a) $c_1(E\otimes F) = \operatorname{rk}(F)\, c_1(E) + \operatorname{rk}(E)\, c_1(F)$；(b) $\operatorname{ch}(E\otimes F) = \operatorname{ch}(E)\,\operatorname{ch}(F)$。**

<details markdown="1">
<summary>点击显示答案</summary>

设 $E$ 的 Chern 根为 $x_1, \dots, x_r$（$r = \operatorname{rk} E$），$F$ 的 Chern 根为 $y_1, \dots, y_s$（$s = \operatorname{rk} F$）。形式上 $E = \bigoplus_i L_i$，$F = \bigoplus_j M_j$，则张量积拆成 $r s$ 条线丛之直和：

$$E \otimes F = \bigoplus_{i=1}^r \bigoplus_{j=1}^s (L_i \otimes M_j).$$

因为两条线丛张量积的过渡函数相乘，第一 Chern 类相加：$c_1(L_i\otimes M_j) = x_i + y_j$！因此 $E\otimes F$ 的 Chern 根正是 $\{x_i + y_j\}_{1\le i\le r,\, 1\le j\le s}$。

**(a)** 对全部 Chern 根求和：

$$c_1(E\otimes F) = \sum_{i=1}^r \sum_{j=1}^s (x_i + y_j) = s\sum_{i=1}^r x_i + r\sum_{j=1}^s y_j = \operatorname{rk}(F)\, c_1(E) + \operatorname{rk}(E)\, c_1(F)!$$

**(b)** 代入 Chern 特征定义：

$$\operatorname{ch}(E\otimes F) = \sum_{i=1}^r \sum_{j=1}^s e^{x_i + y_j} = \left(\sum_{i=1}^r e^{x_i}\right)\!\left(\sum_{j=1}^s e^{y_j}\right) = \operatorname{ch}(E)\,\operatorname{ch}(F)!$$

</details>

2. **用伴随公式 $c(TX) = \frac{(1+H)^4}{1+4H}$ 精确算出 $\mathbb{CP}^3$ 中光滑四次曲面（K3 曲面）的 $c_1(TX)$、$c_2(TX)$ 及欧拉示性数 $\chi(\text{K3})$！**

<details markdown="1">
<summary>点击显示答案</summary>

注意到 $\dim_{\mathbb{C}} X = 2$，只需展开到 $H^2$ 项（$H^3 = 0$ on $X$）：

$$(1 + H)^4 = 1 + 4H + 6H^2 + \cdots, \qquad (1 + 4H)^{-1} = 1 - 4H + 16H^2 - \cdots.$$

逐次相乘：
- $H^0$ 项：$1$；
- $H^1$ 项：$4 - 4 = 0 \implies$ **$c_1(TX) = 0$**（确认是 Calabi–Yau 2-流形！）；
- $H^2$ 项：$6 - 4\cdot 4 + 16 = 6 - 16 + 16 = 6 \implies$ **$c_2(TX) = 6H^2$**！

由于 $X$ 是 $\mathbb{CP}^3$ 中的 $4$ 次超曲面，Bézout 定理知 $\int_X H^2 = \int_{\mathbb{CP}^3} H^2 \cdot (4H) = 4$！故：

$$\chi(\text{K3}) = \int_X c_2(TX) = 6 \cdot 4 = 24!$$

（这个神奇数字 $24$ 在弦论 K3 紧化、模形式 $\Delta(\tau) = q\prod(1-q^n)^{24}$ 与椭圆曲线算术中反复现身！）

</details>

3. **用 Chern–Weil 理论的插值公式直接推导出 3 维 Chern–Simons 3-形式：验证对 $Q(X) = \operatorname{Tr}(X^2)$、$A_0 = 0, A_1 = A$，确实有 $\operatorname{Tr}(F\wedge F) = \mathrm{d}\,\operatorname{Tr}\!\left(A\wedge\mathrm{d}A + \frac{2}{3}A\wedge A\wedge A\right)$。**

<details markdown="1">
<summary>点击显示答案</summary>

取 $A_t = tA$（$t\in[0,1]$），则 $F_t = t\,\mathrm{d}A + t^2 A\wedge A$，且 $A_1 - A_0 = A$。代入 Chern–Weil 公式（$r = 2$，$Q(X,Y) = \operatorname{Tr}(XY)$）：

$$\omega_{\mathrm{CS}}(A) = 2\int_0^1 \operatorname{Tr}\!\big(A\wedge (t\,\mathrm{d}A + t^2 A\wedge A)\big)\,\mathrm{d}t = 2\operatorname{Tr}\!\left(\frac{1}{2}A\wedge\mathrm{d}A + \frac{1}{3}A\wedge A\wedge A\right) = \operatorname{Tr}\!\left(A\wedge\mathrm{d}A + \frac{2}{3}A\wedge A\wedge A\right).$$

**直接求外微分验算**：
- $\mathrm{d}\operatorname{Tr}(A\wedge\mathrm{d}A) = \operatorname{Tr}(\mathrm{d}A\wedge\mathrm{d}A)$；
- $\mathrm{d}\operatorname{Tr}(A\wedge A\wedge A) = \operatorname{Tr}(\mathrm{d}A\wedge A\wedge A - A\wedge\mathrm{d}A\wedge A + A\wedge A\wedge\mathrm{d}A) = 3\operatorname{Tr}(\mathrm{d}A\wedge A\wedge A)$（利用迹的循环性与 $A$ 为 1-形式：$\operatorname{Tr}(A\wedge \mathrm{d}A\wedge A) = -\operatorname{Tr}(\mathrm{d}A\wedge A\wedge A)$！）。

于是：

$$\mathrm{d}\omega_{\mathrm{CS}}(A) = \operatorname{Tr}(\mathrm{d}A\wedge\mathrm{d}A + 2\mathrm{d}A\wedge A\wedge A).$$

另一方面展开 $\operatorname{Tr}(F\wedge F) = \operatorname{Tr}(\mathrm{d}A\wedge\mathrm{d}A + 2\mathrm{d}A\wedge A\wedge A + A^4)$，而由迹循环性 $\operatorname{Tr}(A^4) = \operatorname{Tr}(A\wedge A^3) = -\operatorname{Tr}(A^3\wedge A) = -\operatorname{Tr}(A^4) \implies \operatorname{Tr}(A^4) = 0$！两端精确相等！

</details>

4. **用第 2 节的 Hirzebruch–Riemann–Roch 公式计算 $\mathbb{CP}^1$ 上线丛 $\mathcal{O}(n)$ 的全纯欧拉示性数 $\chi(\mathbb{CP}^1, \mathcal{O}(n))$！**

<details markdown="1">
<summary>点击显示答案</summary>

代入公式 $\chi(\mathbb{CP}^1, \mathcal{O}(n)) = \int_{\mathbb{CP}^1} \operatorname{ch}(\mathcal{O}(n))\,\operatorname{Td}(T\mathbb{CP}^1)$，只需保留 $H^1$ 项（因 $\dim_{\mathbb{C}}\mathbb{CP}^1 = 1$）：
- $c_1(\mathcal{O}(n)) = nH \implies \operatorname{ch}(\mathcal{O}(n)) = 1 + nH$；
- 由 $c_1(T\mathbb{CP}^1) = 2H \implies \operatorname{Td}(T\mathbb{CP}^1) = 1 + \frac{1}{2}c_1(T\mathbb{CP}^1) = 1 + H$！

相乘取 $H^1$ 项并积分（$\int_{\mathbb{CP}^1} H = 1$）：

$$\chi(\mathbb{CP}^1, \mathcal{O}(n)) = \int_{\mathbb{CP}^1} (1 + nH)(1 + H) = \int_{\mathbb{CP}^1} (n + 1)H = n + 1!$$

（对比[代数几何第 9 章](../../algebraic-geometry/docs/09-complex-manifolds-sheaves-cohomology.md)手算的 Čech 上同调：$n\ge 0$ 时 $\dim H^0 - \dim H^1 = (n+1) - 0 = n+1$；$n=-1$ 时 $0-0=0$；$n\le -2$ 时 $0 - (-n-1) = n+1$——**全整数精确吻合！**）

</details>

5. **为什么任何存在全局处处非零切矢量场的紧定向偶数维流形 $M$ 的 Euler 示性数必为零（即 $S^2, S^4, \mathbb{CP}^{2k}$ 都不存在“无旋风的全球风场”——毛球定理）？**

<details markdown="1">
<summary>点击显示答案</summary>

如果切丛 $TM$ 存在处处非零光滑截面 $v$，则 $v$ 张成一条平凡实线子丛 $L \cong M \times \mathbb{R} \subset TM$。利用黎曼度规取正交补，切丛全局分裂为 $TM \cong L \oplus E$（其中 $\operatorname{rk} E = 2m - 1$）。

由 Euler 类的 Whitney 乘积公式 $e(E_1\oplus E_2) = e(E_1)\smile e(E_2)$，因为平凡线丛 $L$ 的 Euler 类 $e(L) = 0$（事实上任何奇秩实丛或含平凡直和项的实丛都允许构造曲率矩阵含零行零列，其 Pfaffian 恒为 $0$！），立即得出：

$$e(TM) = e(L) \smile e(E) = 0!$$

由 Gauss–Bonnet–Chern 定理，$\chi(M) = \int_M e(TM) = 0$！因此凡 $\chi(M) \ne 0$ 的流形（如 $\chi(S^{2m}) = 2$、$\chi(\mathbb{CP}^n) = n+1$）绝对不可能存在处处非零切矢量场！

</details>

---

## 参考

- M. Nakahara, *Geometry, Topology and Physics*, 2nd ed., Taylor & Francis (2003), Ch. 11–12（Chern–Weil 定理、Chern/Euler/Pontryagin 类与 Atiyah–Singer 指标定理物理入门首选）。
- J. Milnor & J. Stasheff, *Characteristic Classes*, Princeton University Press (1974), Ch. 14–16（示性类公理化与 Chern 类的永恒经典）。
- R. Bott & L. W. Tu, *Differential Forms in Algebraic Topology*, Springer GTM 82 (1982), Ch. IV（分裂原理与 Chern 类计算）。
