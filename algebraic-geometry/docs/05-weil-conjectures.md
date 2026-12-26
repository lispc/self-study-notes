# Weil 猜想：从有限域到全局临界线

> 路线图位置：代数几何第 5 章  
> 前置知识：[有限域点计数与 Hasse–Weil Zeta 函数](./04-point-counting-hasse-weil-zeta.md)、[同调与上同调](../../topology/docs/03-homology-and-cohomology.md)、[黎曼 Zeta 函数与欧拉乘积](../../number-theory/docs/01-riemann-zeta-euler-product.md)  
> 学习目标：掌握光滑射影簇上 Weil 四大猜想的精确陈述与历史脉络；打通从**局部**零点线 $\mathrm{Re}(s) = k/2$ 到**全局** $L(H^k(X), s)$ 临界线 $\mathrm{Re}(s) = (k+1)/2$ 的关键桥梁；准确理解 $\zeta_X(s)$ 的零点与极点分布为何落在半整数线与整数线上。

---

## 1. 一句话总结

Weil 猜想把单个有限域上 $d$ 维光滑射影簇的局部 Zeta 函数锁定在“有理函数 + 函数方程 + 倒数根模长 $q^{k/2}$ + 复拓扑 Betti 数”四大铁律之中；把这些局部因子乘成全局 $L(H^k(X), s)$ 后，绝对收敛边界与函数方程共同把临界线从 $k/2$ 抬升到 $(k+1)/2$——由此推出大黎曼猜想把 $\zeta_X(s)$ 的零点锁在 $\frac{1}{2}, \frac{3}{2}, \frac{5}{2}, \dots$，把极点锁在 $0, 1, 2, \dots$。

---

## 2. Weil 四大猜想的精确陈述

1949 年，André Weil 在研究有限域上曲线与超曲面解数时，写下了 20 世纪代数几何最具指引力的纲领——**Weil 猜想**。

设 $X$ 是有限域 $\mathbb{F}_q$（$q = p^r$）上的一个**几何连通、光滑、射影的 $d$ 维代数簇**。回忆[第 4 章](./04-point-counting-hasse-weil-zeta.md)，它的局部 Zeta 函数为

$$Z(X, T) = \exp\!\left(\sum_{n \ge 1} \frac{\lvert X(\mathbb{F}_{q^n}) \rvert}{n} T^n\right).$$

> **Weil 猜想（现已全部成为定理）**包含以下四条：
>
> 1. **有理性（Rationality）**：$Z(X, T)$ 是 $T$ 的**有理函数**，并且可写成
>
> $$\boxed{\;Z(X, T) = \frac{P_1(T)\, P_3(T) \cdots P_{2d-1}(T)}{P_0(T)\, P_2(T) \cdots P_{2d}(T)},\;}$$
>
>    其中每个 $P_k(T) \in \mathbb{Z}[T]$ 是常数为 $1$ 的整系数多项式，且两头固定为 $P_0(T) = 1 - T$ 与 $P_{2d}(T) = 1 - q^d T$。
>
> 2. **函数方程（Functional Equation）**：令 $\chi := \sum_{k=0}^{2d} (-1)^k \deg P_k$（拓扑欧拉示性数），则
>
> $$\boxed{\;Z\!\left(X, \frac{1}{q^d T}\right) = \pm\, q^{d\chi / 2}\, T^\chi\, Z(X, T).\;}$$
>
>    （更精确地，存在根的配对 $\alpha \mapsto q^d / \alpha$ 将 $P_k$ 的倒数根与 $P_{2d-k}$ 的倒数根一一对应！）
>
> 3. **有限域上的黎曼猜想（Riemann Hypothesis over finite fields）**：在 $\mathbb{C}[T]$ 中分解
>
> $$P_k(T) = \prod_{i=1}^{b_k} (1 - \alpha_{k,i} T),$$
>
>    则对所有 $k = 0, \dots, 2d$ 与所有 $i = 1, \dots, b_k$，每个倒数根 $\alpha_{k,i}$ 都是代数整数，且其复模长精确等于
>
> $$\boxed{\;\lvert \alpha_{k,i} \rvert = q^{k/2}.\;}$$
>
>    等价地，把变量换成 $T = q^{-s}$ 后，**$P_k(q^{-s})$ 的全部零点严格落在竖直线 $\mathrm{Re}(s) = \dfrac{k}{2}$ 上！**
>
> 4. **Betti 数比较（Betti numbers）**：若 $X$ 是某个特征 $0$ 光滑射影簇 $\widetilde{X}$（例如定义在 $\mathbb{Q}$ 或数域上）模 $p$ 好约化得到的，则每个多项式 $P_k$ 的次数等于复流形 $\widetilde{X}(\mathbb{C})$ 的第 $k$ 个拓扑 Betti 数：
>
> $$\boxed{\;\deg P_k = b_k(\widetilde{X}(\mathbb{C})) = \dim_\mathbb{Q} H^k_{\mathrm{sing}}(\widetilde{X}(\mathbb{C}), \mathbb{Q}).\;}$$

### 2.1 用上章实例核对四大猜想

1. **射影直线 $\mathbb{P}^1_{\mathbb{F}_q}$**（$d = 1, \chi = 2$）：$Z(T) = \frac{1}{(1-T)(1-qT)}$，即 $P_0 = 1-T, P_1 = 1, P_2 = 1-qT$。
   - 次数 $(b_0, b_1, b_2) = (1, 0, 1)$，与复球面 $S^2 = \mathbb{P}^1(\mathbb{C})$ 的 Betti 数分毫不差！
   - 函数方程：$Z(1/(qT)) = \frac{1}{(1 - 1/(qT))(1 - 1/T)} = \frac{qT^2}{(qT-1)(T-1)} = q T^2 Z(T)$，恰好是 $q^{1\cdot 2/2} T^2 Z(T)$。
   - 倒数根：$P_0$ 的根是 $1$（模长 $q^0 = 1$）；$P_2$ 的根是 $q$（模长 $q^{2/2} = q$）。
2. **椭圆曲线 $E_{\mathbb{F}_q}$**（$d = 1, \chi = 0$）：$Z(T) = \frac{1 - aT + qT^2}{(1-T)(1-qT)}$。
   - 次数 $(b_0, b_1, b_2) = (1, 2, 1)$，与复环面 $T^2 = E(\mathbb{C})$ 的 Betti 数完全一致！
   - 函数方程：$Z(1/(qT)) = \frac{1 - a/(qT) + 1/(qT^2)}{(1 - 1/(qT))(1 - 1/T)} = \frac{qT^2 - aT + 1}{(qT-1)(T-1)} = Z(T)$，恰好是 $q^0 T^0 Z(T)$。
   - 倒数根：$P_1$ 的两个根满足 $\lvert \alpha \rvert = \lvert \bar{\alpha} \rvert = q^{1/2}$！

### 2.2 历史里程碑

| 年份 | 数学家 | 关键突破 |
| :--- | :--- | :--- |
| 1949 | A. Weil | 提出四大猜想（并证明曲线与阿贝尔簇情形），预言应存在类似奇异上同调的代数上同调 |
| 1960 | B. Dwork | 用 $p$-进分析率先证明了猜想 1（有理性），甚至不要求 $X$ 光滑 |
| 1960s | A. Grothendieck & M. Artin 等 | 创立平展上同调（$\ell$-进上同调），证明猜想 1、2、4（以及比较定理） |
| 1974 | P. Deligne | 在不依赖 Grothendieck 标准猜想的情况下，用巧妙的张量幂与 Lefschetz 铅笔论证攻克猜想 3（有限域上的黎曼猜想），获 1978 年菲尔兹奖 |

注意，第 3 条在**局部**意义下是**已经证明的定理**！而它与**全局**大黎曼猜想的关系，正是下面我们要彻底推通的桥梁。

---

## 3. 从局部 $P_k(p^{-s})$ 到全局 $L(H^k(X), s)$

现在设 $X$ 是 $\mathbb{Q}$ 上的光滑射影 $d$ 维簇（取一个 $\mathbb{Z}$ 上有限型模型）。对于几乎所有素数 $p$（所有好约化素数），纤维 $X_p$ 是 $\mathbb{F}_p$ 上的光滑射影 $d$ 维簇。由 Weil 猜想，它在 $T = p^{-s}$ 处的局部 Zeta 函数为：

$$Z(X_p, p^{-s}) = \frac{P_{1,p}(p^{-s})\, P_{3,p}(p^{-s}) \cdots P_{2d-1,p}(p^{-s})}{P_{0,p}(p^{-s})\, P_{2,p}(p^{-s}) \cdots P_{2d,p}(p^{-s})} = \prod_{k=0}^{2d} P_{k,p}(p^{-s})^{(-1)^{k+1}}.$$

把同一维度 $k$ 的多项式**跨所有素数收集在一起**，定义第 $k$ 个 **Hasse–Weil $L$-函数**（好素数部分；坏素数的精确定义见[第 6 章](./06-weil-cohomology-and-etale-cohomology.md)）：

$$\boxed{\;L(H^k(X), s) := \prod_{p} \frac{1}{P_{k,p}(p^{-s})} = \prod_{p} \prod_{i=1}^{b_k} \frac{1}{1 - \alpha_{k,i}(p)\, p^{-s}}.\;}$$

于是整个簇的 Hasse–Weil Zeta 函数优雅地分解为所有 $L(H^k(X), s)$ 的**交错乘积**：

$$\boxed{\;\zeta_X(s) = \prod_{k=0}^{2d} L(H^k(X), s)^{(-1)^k} = \frac{L(H^0(X), s)\, L(H^2(X), s) \cdots L(H^{2d}(X), s)}{L(H^1(X), s)\, L(H^3(X), s) \cdots L(H^{2d-1}(X), s)}.\;}$$

请务必盯紧这里的**正负号（分子与分母）**：
- **$k$ 为偶数**（$0, 2, 4, \dots$）：$L(H^k(X), s)$ 在**分子**上；
- **$k$ 为奇数**（$1, 3, 5, \dots$）：$L(H^k(X), s)$ 在**分母**上。

核对[第 4 章](./04-point-counting-hasse-weil-zeta.md)的椭圆曲线 $E$：$L(H^0) = \zeta(s)$，$L(H^1) = L(E, s)$，$L(H^2) = \zeta(s - 1)$，于是 $\zeta_E(s) = \frac{\zeta(s)\zeta(s - 1)}{L(E, s)}$，丝毫不差！

---

## 4. 关键桥梁：为何局部 $\mathrm{Re}(s) = \frac{k}{2}$ 变成全局临界线 $\mathrm{Re}(s) = \frac{k+1}{2}$？

这是读懂 *Post-Millennium Problem 1* 时最容易绊倒人的地方：
> 局部因子 $P_{k,p}(p^{-s}) = 0$ 的根在 $\mathrm{Re}(s) = \dfrac{k}{2}$ 上，**为什么全局 $L(H^k(X), s)$ 的临界线却向右移动了 $\dfrac{1}{2}$，落在 $\mathrm{Re}(s) = \dfrac{k+1}{2}$ 上？**

用两步完全初等的推导就能彻底看透！

### 第一步：由 Deligne 界算出绝对收敛半平面

记 $s = \sigma + it$（$\sigma = \mathrm{Re}(s)$）。欧拉乘积

$$L(H^k(X), s) = \prod_{p} \prod_{i=1}^{b_k} \left(1 - \alpha_{k,i}(p)\, p^{-s}\right)^{-1}$$

绝对收敛的充要条件是级数 $\sum_p \sum_{i=1}^{b_k} \lvert \alpha_{k,i}(p)\, p^{-s} \rvert$ 收敛。

现在代入 **Deligne 定理（Weil 猜想 3）**：对所有好素数 $p$ 和所有 $i$，都有 $\lvert \alpha_{k,i}(p) \rvert = p^{k/2}$！因此：

$$\sum_{p} \sum_{i=1}^{b_k} \lvert \alpha_{k,i}(p)\, p^{-s} \rvert = b_k \sum_{p} p^{k/2 - \sigma}.$$

回忆黎曼 $\zeta$ 函数的基本结论（与 $\sum_n n^{-u}$ 比较）：素数和 $\sum_p p^{-u}$ 当且仅当 **$u \gt 1$** 时收敛！因此绝对收敛条件是：

$$\sigma - \frac{k}{2} \gt 1 \iff \boxed{\;\sigma \gt \frac{k}{2} + 1.\;}$$

由于绝对收敛的欧拉乘积中每一个因子 $(1 - \alpha_{k,i}(p) p^{-s})^{-1}$ 都不为零，所以在半平面 $\mathrm{Re}(s) \gt \frac{k}{2} + 1$ 内，$L(H^k(X), s)$ **既无零点也无极点**！

### 第二步：由函数方程把右半平面镜像反射，夹出宽度为 $1$ 的临界带

虽然局部的 $P_{k,p}(p^{-s})$ 的零点落在 $\sigma = \frac{k}{2}$，但在乘积形成全局函数 $L(H^k(X), s)$ 后，单个素数的极点在无穷乘积中被集体重新组织。经过补上坏素数与无穷远 $\Gamma$-因子得到完备化函数 $\Lambda(H^k(X), s)$，预期（由 Langlands 纲领 / Hasse–Weil 猜想给出，对已知所有模性/自守例子均成立！）它满足函数方程：

$$\boxed{\;\Lambda(H^k(X), s) = \varepsilon\, \Lambda(H^k(X), k + 1 - s).\;}$$

（直观检查：对 $\mathbb{Q}$ 上定义的簇，$H^k(X)$ 的倒数根集合对复共轭封闭，由 $\lvert \alpha \rvert = p^{k/2}$ 得 $\bar{\alpha} = p^k / \alpha$；反射中心恰好是使 $\sigma$ 与 $k + 1 - \sigma$ 相等的直线！）

函数方程把无零点的右半平面 $\sigma \gt \frac{k}{2} + 1$ 精确映射到左半平面：

$$k + 1 - \sigma \gt \frac{k}{2} + 1 \iff \sigma \lt \frac{k}{2}.$$

于是，**全部非平凡零点都被夹在宽度恰好为 $1$ 的临界带（critical strip）里**：

$$\frac{k}{2} \le \mathrm{Re}(s) \le \frac{k}{2} + 1.$$

这条临界带的**正中对称轴（临界线）**正是：

$$\boxed{\;\mathrm{Re}(s) = \frac{\frac{k}{2} + \left(\frac{k}{2} + 1\right)}{2} = \frac{k + 1}{2}.\;}$$

> **注记** · **一句话记住这个"加 $\frac{1}{2}$"的魔法**：  
> 单个局部因子的 $\lvert \alpha \rvert = p^{k/2}$ 给出的是临界带的**左边界** $\frac{k}{2}$；但欧拉乘积对素数 $p$ 求和还需要多留出一个 $p^{-1}$ 的衰减余量（类似 $\sum_p p^{-1} = \infty$），于是绝对收敛的**右边界**在 $\frac{k}{2} + 1$！左边界 $\frac{k}{2}$ 与右边界 $\frac{k}{2} + 1$ 的中点，正好就是 **$\dfrac{k+1}{2}$**！

### 4.1 用三个熟面孔彻底核对

| 上同调次数 $k$ | 典型 $L$-函数 | 倒数根模长 $\lvert \alpha \rvert$ | 绝对收敛域 | 临界带 | 函数方程 | 临界线 $\frac{k+1}{2}$ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| $k = 0$ | $\zeta(s)$ | $1 = p^0$ | $\sigma \gt 1$ | $0 \le \sigma \le 1$ | $s \leftrightarrow 1 - s$ | $\mathbf{\frac{1}{2}}$ |
| $k = 1$ | $L(E, s)$ | $\sqrt{p} = p^{1/2}$ | $\sigma \gt \frac{3}{2}$ | $\frac{1}{2} \le \sigma \le \frac{3}{2}$ | $s \leftrightarrow 2 - s$ | $\mathbf{1}$ |
| $k = 2$ | $\zeta(s - 1)$ | $p = p^1$ | $\sigma \gt 2$ | $1 \le \sigma \le 2$ | $s \leftrightarrow 3 - s$ | $\mathbf{\frac{3}{2}}$ |
| $k = 3$ | $L(H^3(\text{CY}_3), s)$ | $p^{3/2}$ | $\sigma \gt \frac{5}{2}$ | $\frac{3}{2} \le \sigma \le \frac{5}{2}$ | $s \leftrightarrow 4 - s$ | $\mathbf{2}$ |
| 一般 $k$ | $L(H^k(X), s)$ | $p^{k/2}$ | $\sigma \gt \frac{k}{2} + 1$ | $\frac{k}{2} \le \sigma \le \frac{k}{2} + 1$ | $s \leftrightarrow k + 1 - s$ | $\mathbf{\frac{k+1}{2}}$ |

再看一眼这与[数论第 9 章](../../number-theory/docs/09-langlands-reciprocity-and-grh.md)朗兰兹互反律的接口：自守表示 $\pi$ 的标准 $L$-函数 $L(s, \pi)$ 通常被**解析归一化**为临界线在 $\mathrm{Re}(s) = \frac{1}{2}$。要让临界线对齐，只需要把 $L(H^k(X), s)$ 向左平移 $\frac{k}{2}$：

$$L(H^k(X), s) = L\!\left(s - \frac{k}{2},\; \pi\right).$$

验证：$\mathrm{Re}(s - \frac{k}{2}) = \frac{1}{2} \iff \mathrm{Re}(s) = \frac{k + 1}{2}$！

---

## 5. $\zeta_X(s)$ 的零点与极点分布在哪些竖直线上？

现在把所有 $L(H^k(X), s)$ 按公式

$$\zeta_X(s) = \prod_{k=0}^{2d} L(H^k(X), s)^{(-1)^k}$$

拼回全局 Zeta 函数 $\zeta_X(s)$，假设大黎曼猜想（GRH）成立——即每个 $L(H^k(X), s)$ 的全部非平凡零点都落在它的临界线 $\mathrm{Re}(s) = \frac{k+1}{2}$ 上。逐层观察：

- **$k = 0$（偶数，在分子）**：$L(H^0(X), s)$ 的零点在 $\mathrm{Re}(s) = \mathbf{\frac{1}{2}}$，成为 $\zeta_X(s)$ 的**零点**。对于几何连通簇，$L(H^0(X), s) = \zeta(s)$，它在 **$s = 1$** 处有一个简单极点（而在完备化函数 $\Lambda(H^0) = \xi(s)$ 中，由函数方程 $s \leftrightarrow 1 - s$，它在 **$s = 0$** 和 **$s = 1$** 处各有一个极点！）。
- **$k = 1$（奇数，在分母）**：$L(H^1(X), s)$ 的零点在 $\mathrm{Re}(s) = \mathbf{1}$。因为它在**分母**上，这些零点反转成 $\zeta_X(s)$ 的**极点**！
- **$k = 2$（偶数，在分子）**：$L(H^2(X), s)$ 的零点在 $\mathrm{Re}(s) = \mathbf{\frac{3}{2}}$，成为 $\zeta_X(s)$ 的**零点**。（若有代数曲线类等贡献的 $\zeta(s - 1)$ 因子，则在 $s = 2$ 处有极点；完备化后在 $s = 1, 2$ 处有极点。）
- **$k = 3$（奇数，在分母）**：$L(H^3(X), s)$ 的零点在 $\mathrm{Re}(s) = \mathbf{2}$，因为它在分母上，成为 $\zeta_X(s)$ 的**极点**！
- **一般规律**：
  - 偶数 $k = 2m$（分子）：非平凡零点落在 **$\mathrm{Re}(s) = m + \frac{1}{2} \in \left\{\frac{1}{2},\; \frac{3}{2},\; \frac{5}{2},\; \dots\right\}$**；
  - 奇数 $k = 2m + 1$（分母）：因 $L(H^{2m+1})$ 取倒数，其非平凡零点变成 $\zeta_X(s)$ 的极点，落在 **$\mathrm{Re}(s) = m + 1 \in \{1,\; 2,\; 3,\; \dots\}$**；
  - **为什么 John Baez 博客里说“极点在 $0, 1, 2, \dots$”？** 要特别注意区分“零点变成的极点”和“边缘极点”：非平凡零点贡献的极点确实从 $\mathrm{Re}(s) = 1$ 开始（$1, 2, 3, \dots$）；而 **$s = 0$** 来自 $k = 0$ 的完备化函数 $\Lambda(H^0(X), s) = \xi(s)$（其简单极点位于 $s = 1$ 及函数方程对称点 **$s = 0$**）！对于一般的光滑射影簇 $\zeta_X(s)$，非平凡的零点落在半整数竖直线 $\frac{1}{2}, \frac{3}{2}, \frac{5}{2}, \dots$ 上，极点落在整数竖直线 $0, 1, 2, \dots$（含 $s = 0$ 处的完备化/对称极点以及高维偶次因子在 $s = m + 1$ 处的极点）上！

> **提示** · **意外的 bonus**：在 GRH 下，不同次数 $k$ 对应的临界线 $\frac{1}{2}, 1, \frac{3}{2}, 2, \frac{5}{2}, \dots$ **两两互不相交**！因此分子里的零点（半整数线）与分母里的零点（整数线）永远不会互相抵消。唯一能重叠在整数线 $s = m + 1$ 上的，是偶数 $k = 2m$ 处的极点（如 $\zeta(s)$ 在 $s = 1$ 的极点）与奇数 $k = 2m + 1$ 处的零点（如 $L(E, s)$ 在 $s = 1$ 的零点）——但因为前者在分子上贡献极点、后者在分母上也贡献极点，**它们反而同向叠加**！例如对椭圆曲线 $E$，若 BSD 猜想成立，则 $\zeta_E(s) = \frac{\zeta(s)\zeta(s-1)}{L(E,s)}$ 在 $s = 1$ 处的极点阶数恰好是 $1 + \operatorname{rank} E(\mathbb{Q})$！

---

## 6. 小结

1. **Weil 四大猜想**（针对 $\mathbb{F}_q$ 上 $d$ 维光滑射影簇，现已全部证明）：有理性 $Z = \prod_{k=0}^{2d} P_k^{(-1)^{k+1}}$、函数方程 $Z(1/(q^d T)) = \pm q^{d\chi/2} T^\chi Z(T)$、倒数根模长 $\lvert \alpha_{k,i} \rvert = q^{k/2}$（Deligne 1974）、次数等于特征 $0$ 复流形的 Betti 数 $b_k$。
2. **Hasse–Weil 分解**：$\zeta_X(s) = \prod_{k=0}^{2d} L(H^k(X), s)^{(-1)^k}$，偶数 $k$ 在分子，奇数 $k$ 在分母。
3. **关键平移 $\frac{k}{2} \to \frac{k+1}{2}$**：Deligne 界 $\lvert \alpha_{k,i}(p) \rvert = p^{k/2}$ 给出欧拉乘积的绝对收敛域 $\mathrm{Re}(s) \gt \frac{k}{2} + 1$，与函数方程 $s \leftrightarrow k + 1 - s$ 共同挟持出临界带 $\left[\frac{k}{2},\; \frac{k}{2} + 1\right]$，其中线正是 $\mathrm{Re}(s) = \frac{k+1}{2}$。
4. **$\zeta_X(s)$ 的大黎曼猜想图景**：零点落在 $\mathrm{Re}(s) = \frac{1}{2}, \frac{3}{2}, \frac{5}{2}, \dots$，极点落在 $\mathrm{Re}(s) = 0, 1, 2, \dots$（其中 $s=0$ 来自 $\Lambda(H^0) = \xi(s)$ 的函数方程对称极点）。

---

## 自检问题

**1.** 设 $C$ 是 $\mathbb{F}_q$ 上亏格为 $g$ 的光滑射影曲线（$d = 1$）。写出它的局部 Zeta 函数 $Z(C, T)$ 的一般形式与欧拉示性数 $\chi$，并直接利用 $\alpha_i \mapsto q/\alpha_i$ 的配对验证函数方程 $Z(C, 1/(qT)) = q^{1-g} T^{2-2g} Z(C, T)$。

<details markdown="1"><summary>点击显示答案</summary>

曲线是 $1$ 维光滑射影簇，复拓扑上为 $g$ 个环面的连通和，Betti 数为 $(b_0, b_1, b_2) = (1, 2g, 1)$，故欧拉示性数 $\chi = 1 - 2g + 1 = 2 - 2g$。局部 Zeta 函数为：

$$Z(C, T) = \frac{P_1(T)}{(1 - T)(1 - qT)}, \qquad P_1(T) = \prod_{i=1}^{2g} (1 - \alpha_i T).$$

将 $T$ 替换为 $1/(qT)$：
- 分母：$\left(1 - \frac{1}{qT}\right)\left(1 - \frac{1}{T}\right) = \frac{(qT - 1)(T - 1)}{q T^2} = q^{-1} T^{-2} (1 - T)(1 - qT)$；
- 分子：$P_1\!\left(\frac{1}{qT}\right) = \prod_{i=1}^{2g} \left(1 - \frac{\alpha_i}{qT}\right) = \prod_{i=1}^{2g} \frac{-\alpha_i}{qT}\left(1 - \frac{q}{\alpha_i} T\right) = \frac{\prod_{i=1}^{2g} \alpha_i}{q^{2g} T^{2g}} \prod_{i=1}^{2g}\left(1 - \frac{q}{\alpha_i} T\right)$。

因为配对 $\alpha_i \mapsto q/\alpha_i$ 保持倒数根集合不变（记 $2g$ 个根分为 $g$ 对，每对乘积为 $q$），所以 $\prod_{i=1}^{2g} \alpha_i = q^g$，且最后一个乘积正是 $P_1(T)$！因此

$$P_1\!\left(\frac{1}{qT}\right) = \frac{q^g}{q^{2g} T^{2g}} P_1(T) = q^{-g} T^{-2g} P_1(T).$$

分子除以分母：

$$Z\!\left(C, \frac{1}{qT}\right) = \frac{q^{-g} T^{-2g}}{q^{-1} T^{-2}} Z(C, T) = q^{1 - g} T^{2 - 2g} Z(C, T) = q^{d\chi / 2} T^\chi Z(C, T).$$

（符号为 $+$。）

</details>

**2.** 对 $d$ 维射影空间 $\mathbb{P}^d_{\mathbb{F}_q}$，其局部 Zeta 函数为 $Z(\mathbb{P}^d, T) = \prod_{m=0}^d (1 - q^m T)^{-1}$。读出所有 $P_k(T)$（注意区分奇偶 $k$），验证所有四条 Weil 猜想（包括函数方程中的指数 $d\chi/2$ 和 $\chi$）。

<details markdown="1"><summary>点击显示答案</summary>

1. **有理性**：偶数 $k = 2m$（$0 \le m \le d$）时 $P_{2m}(T) = 1 - q^m T$；奇数 $k$ 时 $P_k(T) = 1$。特别地 $P_0 = 1 - T$，$P_{2d} = 1 - q^d T$。
2. **Betti 数**：$\deg P_{2m} = 1$（$0 \le m \le d$），其余为 $0$，与复射影空间 $\mathbb{C}\mathbb{P}^d$ 的奇异上同调完全相同。欧拉示性数 $\chi = \sum_{m=0}^d 1 = d + 1$。
3. **倒数根模长**：$P_{2m}$ 唯一的倒数根是 $\alpha = q^m = q^{(2m)/2}$，模长严格等于 $q^{k/2}$！
4. **函数方程**：

$$\begin{aligned}
   Z\!\left(\mathbb{P}^d, \frac{1}{q^d T}\right)
   &= \prod_{m=0}^d \frac{1}{1 - q^{m - d} T^{-1}}
   = \prod_{m=0}^d \frac{-q^{d-m} T}{1 - q^{d-m} T}.
   \end{aligned}$$

   做指标替换 $j = d - m$（仍遍历 $0, \dots, d$）：分母变成 $\prod_{j=0}^d (1 - q^j T) = Z(\mathbb{P}^d, T)^{-1}$；分子为

$$(-1)^{d+1} T^{d+1} q^{\sum_{j=0}^d j} = (-1)^{d+1} q^{d(d+1)/2} T^{d+1} = (-1)^\chi q^{d\chi/2} T^\chi.$$

   （顺便看到：当 $d$ 为偶数时函数方程里的符号确实可以是 **$-$**！）

</details>

**3.** 设 $X$ 是定义在 $\mathbb{Q}$ 上的一个光滑射影 **K3 曲面**（$d = 2$，其复 Betti 数为 $b_0 = 1, b_1 = 0, b_2 = 22, b_3 = 0, b_4 = 1$）。写出 $L(H^k(X), s)$ 的绝对收敛半平面、预期函数方程、临界线，以及在 GRH 下 $\zeta_X(s)$ 的非平凡零点落在哪些竖直线上。

<details markdown="1"><summary>点击显示答案</summary>

由于 $b_1 = b_3 = 0$，所以 $L(H^1(X), s) = L(H^3(X), s) = 1$。仅剩下：

$$\zeta_X(s) = L(H^0(X), s)\, L(H^2(X), s)\, L(H^4(X), s) = \zeta(s)\, L(H^2(X), s)\, \zeta(s - 2).$$

逐个列出：
- $k = 0$（$b_0 = 1$）：$L(H^0) = \zeta(s)$，绝对收敛于 $\mathrm{Re}(s) \gt 1$，函数方程 $s \leftrightarrow 1 - s$，临界线 $\mathrm{Re}(s) = \frac{1}{2}$；
- $k = 2$（$b_2 = 22$）：$L(H^2(X), s)$ 的局部倒数根模长为 $p^{2/2} = p$，绝对收敛于 $\mathrm{Re}(s) \gt 2$，预期函数方程 $s \leftrightarrow 3 - s$，临界线 $\mathrm{Re}(s) = \frac{3}{2}$；
- $k = 4$（$b_4 = 1$）：$L(H^4) = \zeta(s - 2)$，绝对收敛于 $\mathrm{Re}(s) \gt 3$，函数方程 $s \leftrightarrow 5 - s$，临界线 $\mathrm{Re}(s) = \frac{5}{2}$。

因为在 $\zeta_X(s)$ 中全部三个因子都在**分子**上，GRH 下 $\zeta_X(s)$ 的非平凡零点落在 $\mathrm{Re}(s) = \frac{1}{2}, \frac{3}{2}, \frac{5}{2}$ 这三条竖直线上！

</details>

**4.** 有人问：“既然 Deligne 已经证明了对每个素数 $p$，椭圆曲线局部因子 $P_{1,p}(p^{-s}) = 1 - a_p p^{-s} + p^{1 - 2s}$ 的零点全都在 $\mathrm{Re}(s) = \frac{1}{2}$ 上，那把它们乘起来得到的 $L(E, s) = \prod_p P_{1,p}(p^{-s})^{-1}$ 难道不应该是把零点放在 $\frac{1}{2}$ 上、极点放在 $\frac{1}{2}$ 上吗？为什么 $L(E, s)$ 的临界线在 $\mathrm{Re}(s) = 1$？” 请写一段清晰的反驳与解释。

<details markdown="1"><summary>点击显示答案</summary>

这个错误在于混淆了**有限乘积**与**无穷欧拉乘积**的收敛性：

1. 对任意固定素数 $p$，$P_{1,p}(p^{-s})^{-1}$ 确实在 $\mathrm{Re}(s) = \frac{1}{2}$ 上有极点；但欧拉乘积 $\prod_p P_{1,p}(p^{-s})^{-1}$ **只在 $\mathrm{Re}(s) \gt \frac{3}{2}$ 上才收敛**！因为 $\lvert \alpha_p \rvert = p^{1/2}$，要使 $\sum_p \lvert \alpha_p p^{-s} \rvert = \sum_p p^{1/2 - \sigma}$ 收敛，必须有 $\sigma - \frac{1}{2} \gt 1 \iff \sigma \gt \frac{3}{2}$。
2. 在 $\mathrm{Re}(s) = \frac{1}{2}$ 附近，欧拉乘积根本不收敛，因此你不能把某个单独因子的极点当成全局函数的极点！最简单的反例就是黎曼 $\zeta$ 函数本身（$k = 0$）：每个局部因子 $(1 - p^{-s})^{-1}$ 的极点全在 $\mathrm{Re}(s) = 0$ 上，但 $\zeta(s)$ 在 $\mathrm{Re}(s) = 0$ 上根本没有极点，它的临界线在 $\mathrm{Re}(s) = \frac{1}{2}$！
3. 经过解析延拓后，$L(E, s)$ 是整个复平面上的整函数，满足函数方程 $\Lambda(E, s) = \pm \Lambda(E, 2 - s)$，把无零点的右半平面 $\mathrm{Re}(s) \gt \frac{3}{2}$ 映到无零点的左半平面 $\mathrm{Re}(s) \lt \frac{1}{2}$，因此临界带是 $[\frac{1}{2}, \frac{3}{2}]$，临界线恰好是它的中线 $\mathrm{Re}(s) = 1$。

</details>

**5.** 已知某 $d$ 维光滑射影簇 $X/\mathbb{F}_q$ 上 $P_k(T) = \prod_{i=1}^{b_k}(1 - \alpha_{k,i} T)$ 满足 Deligne 定理 $\lvert \alpha_{k,i} \rvert = q^{k/2}$（且 $P_0 = 1 - T$，$P_{2d} = 1 - q^d T$）。证明对任意 $n \ge 1$，有上界估计

$$\left\lvert \lvert X(\mathbb{F}_{q^n}) \rvert - (q^{dn} + 1) \right\rvert \le \sum_{k=1}^{2d-1} b_k\, q^{kn/2}.$$

<details markdown="1"><summary>点击显示答案</summary>

对有理性公式 $Z(X, T) = \prod_{k=0}^{2d} P_k(T)^{(-1)^{k+1}}$ 取对数：

$$\sum_{n \ge 1} \frac{\lvert X(\mathbb{F}_{q^n}) \rvert}{n} T^n = \sum_{k=0}^{2d} (-1)^k \sum_{i=1}^{b_k} \left(-\ln(1 - \alpha_{k,i} T)\right) = \sum_{n \ge 1} \left(\sum_{k=0}^{2d} (-1)^k \sum_{i=1}^{b_k} \alpha_{k,i}^n\right) \frac{T^n}{n}.$$

比较 $T^n / n$ 的系数，得到精确的点计数公式：

$$\lvert X(\mathbb{F}_{q^n}) \rvert = \sum_{k=0}^{2d} (-1)^k \sum_{i=1}^{b_k} \alpha_{k,i}^n.$$

把两头的 $k = 0$（$\alpha_{0,1} = 1$）与 $k = 2d$（$\alpha_{2d,1} = q^d$）分离出来（注意 $k = 0, 2d$ 均为偶数，符号都为 $+$）：

$$\lvert X(\mathbb{F}_{q^n}) \rvert - (q^{dn} + 1) = \sum_{k=1}^{2d-1} (-1)^k \sum_{i=1}^{b_k} \alpha_{k,i}^n.$$

两端取绝对值并使用三角不等式与 Deligne 定理 $\lvert \alpha_{k,i} \rvert = q^{k/2}$：

$$\left\lvert \lvert X(\mathbb{F}_{q^n}) \rvert - (q^{dn} + 1) \right\rvert \le \sum_{k=1}^{2d-1} \sum_{i=1}^{b_k} \lvert \alpha_{k,i} \rvert^n = \sum_{k=1}^{2d-1} b_k\, q^{kn/2}.$$

特别地，当 $d = 1$（亏格为 $g$ 的光滑曲线，$b_1 = 2g$）时，这就还原了著名的 **Hasse–Weil 界**：

$$\left\lvert \lvert C(\mathbb{F}_{q^n}) \rvert - (q^n + 1) \right\rvert \le 2g\, q^{n/2}!$$

</details>

---

## 参考

- Hartshorne, *Algebraic Geometry*, Appendix C（Weil 猜想的经典综述）。
- Ireland & Rosen, *A Classical Introduction to Modern Number Theory*, Chapter 11（曲线、对角超曲面与 Weil 猜想引言）。
- Silverman, *The Arithmetic of Elliptic Curves*, Chapter V §2（椭圆曲线的 Weil 猜想验证与 Hasse 界）。
- Deligne, *La conjecture de Weil. I*, Publ. Math. IHÉS 43 (1974), 273–307（猜想 3 的历史性证明）。
